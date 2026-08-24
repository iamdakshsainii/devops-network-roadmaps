---
title: "ETL Pipelines with Apache Airflow"
slug: "etl-pipelines-airflow"
tags: "AIRFLOW,ETL,CDC,DEBEZIUM,DATA-INGESTION"
description: "Build production Airflow DAGs, master idempotent and safe-rerun pipeline design, and progress through ingestion patterns from full load through incremental watermarks to advanced CDC with Debezium."
primaryKeyword: "airflow etl pipeline"
---

## Understanding Why Pipelines Need an Orchestrator

It is 3 AM at a company like Swiggy. A cron job that pulls yesterday's orders from Postgres into the warehouse silently failed four hours ago because the database connection timed out. Nobody knows. No retry happened. No alert fired. By the time an analyst opens the morning dashboard and asks why GMV looks 40% lower than yesterday, the team has already lost half a day chasing a problem that a five-second retry would have fixed on its own.

This is the problem every data engineer eventually runs into with plain scripts and cron. A cron job knows how to start a script at a fixed time. It does not know if the script actually finished. It does not know if the script failed halfway through. It does not know that task B depends on task A completing successfully first. It has no history, no dashboard, and no way to alert anyone.

An **orchestrator** is a system that schedules, runs, monitors, and retries pipeline tasks, and keeps a full history of every run so you can see exactly what happened and when. **Apache Airflow** is the industry-standard orchestrator for batch data pipelines, used at Flipkart, Swiggy, and most Indian data teams running anything beyond a handful of scripts.

> 📌 **Remember:** Airflow does not move or transform your data itself. It tells your code when to run, watches whether it succeeded, and retries or alerts when it does not. The actual extraction, transformation, and loading logic still lives in your Python functions, SQL, or Spark jobs.

### What breaks without an orchestrator

* No retries - a transient network blip kills the whole pipeline for the day
* No dependency management - task B might start before task A's output exists
* No visibility - nobody knows a pipeline failed until a stakeholder complains
* No history - you cannot answer "did yesterday's load actually run, and when"
* No backfilling - reprocessing three months of historical data means writing a new one-off script

### Why Airflow specifically

Airflow represents a pipeline as a **DAG** - a graph of tasks with defined dependencies, written in Python. That Python definition is version-controlled, testable, and reviewable in a pull request, the same way application code is. This is a large part of why Airflow became the default: a data engineer already comfortable with Python does not need to learn a separate proprietary scheduling language.

> 💡 **Practice:** Before continuing, write down (on paper or in a text file) the last time a script you wrote failed silently, or ran successfully but produced wrong output because of a race condition with another script. What would have caught it sooner - a retry, an alert, or a dependency check? Keep that answer in mind as you read the rest of this module.

**Concept check:** What is the difference between what cron does and what an orchestrator like Airflow does? If you cannot answer this in one sentence, reread the section above before moving on.

---

## Understanding Airflow Architecture

Before writing a single DAG, it helps to know what is actually running when you use Airflow, because most beginner confusion (a task that "should have run" but did not) traces back to a misunderstanding of these pieces. The diagram below separates the two things that actually execute your tasks (Scheduler, Executor, Worker) from the two things that just read and write state (Webserver, Metadata DB) - the Webserver never sits in the execution path, it only displays what the database already says happened.

    EXECUTION PATH:
    Scheduler -> Executor -> Worker(s) -> runs your task code

    CONTROL / STATE PLANE:
    Scheduler <-> Metadata DB <-> Webserver (Airflow UI)

    Triggerer (separate process):
    handles deferrable sensors/operators while they wait,
    without occupying a Worker slot

> **Note:** A typical Airflow deployment includes these core components, though the exact execution architecture depends on the executor and deployment model you choose. The Scheduler is the brain - it reads your DAG files, decides what should run based on the schedule, and hands tasks to the Executor, which decides how and where they actually run. The Webserver only reads from and writes to the Metadata Database - it is not part of the execution path, so the UI going down does not stop your pipelines.

* **Scheduler** - the process that continuously reads your DAG files, evaluates schedules, and decides which task instances are ready to run
* **Webserver** - serves the Airflow UI where you view DAG status, read logs, and manually trigger runs
* **Metadata Database** - stores every DAG run, task state, and log reference; this is the actual source of truth, not the UI
* **Executor** - determines how and where task code actually runs; see the next section
* **Worker(s)** - the processes, used by distributed executors, that execute the actual task code (a PythonOperator function, a Bash command, and so on)
* **Triggerer** (in newer Airflow versions) - a separate process that efficiently handles deferrable operators and sensors without occupying a full worker slot while waiting

### Understanding the Executor

The **Executor** is the piece that decides how and where your task code actually runs once the Scheduler says a task is ready. This matters because it directly affects assumptions you can safely make about your task code - most importantly, whether two tasks in the same DAG run are guaranteed to execute on the same machine.

* **LocalExecutor** - runs tasks as local processes on the same machine as the Scheduler; common for small deployments and local development
* **CeleryExecutor** - distributes tasks across a pool of separate Worker machines; common in production at scale
* **KubernetesExecutor** - launches a new, isolated pod per task on a Kubernetes cluster

> 📌 **Remember:** With CeleryExecutor or KubernetesExecutor, two tasks in the same DAG run can execute on entirely different machines with entirely separate local filesystems. Any pipeline design that assumes "task A wrote a file, so task B can just read it from the same local path" is only safe under LocalExecutor - it silently breaks the moment a team moves to a distributed executor. Always pass data between tasks through shared storage (S3, a database, a shared volume), not a local file path.

### The three core concepts

* **DAG (Directed Acyclic Graph)** - your pipeline defined as a graph of tasks with dependencies; "acyclic" means no task can depend on itself, directly or through a loop
* **Task** - a single unit of work inside a DAG (extract, transform, load, validate) defined using an Operator
* **Connection** - a stored, reusable credential set for a database, API, or cloud service, configured once in the Airflow UI or via environment variables, never hardcoded in DAG code

> 🔴 **Common Mistake:** Assuming the Airflow UI is where task state lives. If the Webserver is down, your DAGs keep running exactly on schedule - the Scheduler and Workers do not depend on the Webserver at all. Beginners sometimes panic when the UI is slow or unreachable and assume pipelines have stopped, when in fact only the dashboard is affected.

**Concept check:** If the Airflow Webserver crashes at 2 AM, does your nightly DAG still run on schedule? Why or why not?

---

## Writing Your First Production DAG

Every DAG file is a Python script that Airflow's Scheduler reads and parses. Getting the DAG definition right - the arguments that control scheduling behavior - matters more than most beginners expect, because a wrong setting here can trigger hundreds of unwanted historical runs the moment you deploy.

> **Note:** Newer Airflow versions accept `schedule` as the DAG argument name (`schedule="0 2 * * *"`), while `schedule_interval` is the older name for the same thing and still works widely in the wild. This module uses `schedule_interval` in most examples since it remains extremely common in production codebases and documentation, but check which your specific Airflow version and team convention expects, and prefer `schedule` on a fresh Airflow installation if it is available.

```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator


def extract_orders(**context):
    """Pull the previous day's Swiggy order data using the logical
    date Airflow passes in via context - never use datetime.now()
    here, since that breaks backfilling for past dates."""
    logical_date = context["ds"]  # e.g. "2026-08-15"
    print(f"Extracting orders for {logical_date}")
    # actual extraction logic goes here


default_args = {
    "owner": "data-engineering",
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
}

with DAG(
    dag_id="swiggy_daily_orders_etl",
    schedule_interval="0 2 * * *",   # 02:00 UTC every day
    start_date=datetime(2026, 1, 1),
    catchup=False,                   # do NOT backfill on deploy
    default_args=default_args,
    tags=["orders", "daily"],
) as dag:

    extract = PythonOperator(
        task_id="extract_orders",
        python_callable=extract_orders,
    )

    transform = BashOperator(
        task_id="transform_orders",
        bash_command="python /opt/scripts/transform_orders.py {{ ds }}",
    )

    load = BashOperator(
        task_id="load_orders",
        bash_command="python /opt/scripts/load_orders.py {{ ds }}",
    )

    extract >> transform >> load
```

> **Note:** `{{ ds }}` is a Jinja template variable Airflow substitutes with the DAG run's **logical date** (for example `2026-08-15`) at execution time. "Logical date" is the term worth learning over the older "execution date" - it is deliberately not the wall-clock time the task actually ran. A DAG scheduled `@daily` that runs at 02:00 UTC on August 16th has a logical date of August 15th, because that run is processing the **data interval** for August 15th (the full day that just completed). Airflow exposes this data interval directly as `context["data_interval_start"]` and `context["data_interval_end"]`, which is more precise than `ds` alone when your pipeline cares about the exact window of data being processed, not just a single date label. Using the logical date (via `{{ ds }}` or the data interval) instead of hardcoding today's date is what makes a DAG safely backfillable - rerunning for any past date processes that date's data, not whatever `datetime.now()` happens to return when the task executes.

### Operators - the building blocks of tasks

* **PythonOperator** - runs a Python function as a task; the most flexible and most commonly used operator
* **BashOperator** - runs a shell command or script; useful for calling existing CLI tools or scripts in other languages
* **Sensors** (a special operator subclass) - wait for a condition before letting downstream tasks proceed (see the next section)
* Cloud-specific operators exist for most AWS/GCP services (S3, Glue, BigQuery), but the two above cover most beginner and intermediate pipelines

### The TaskFlow API - a cleaner way to write Python-heavy DAGs

Everything above uses `PythonOperator` explicitly, which is the classic and still entirely valid way to write Airflow DAGs. Modern Airflow also offers the **TaskFlow API**, which uses a `@task` decorator to turn a plain Python function into a task, and lets you pass data between tasks by simply calling one function's output as another's input - Airflow handles the XCom push and pull underneath automatically.

```python
from airflow.decorators import dag, task
from datetime import datetime


@dag(
    dag_id="swiggy_daily_orders_etl_taskflow",
    schedule_interval="0 2 * * *",
    start_date=datetime(2026, 1, 1),
    catchup=False,
    tags=["orders", "daily", "taskflow"],
)
def orders_pipeline():

    @task
    def extract(**context):
        logical_date = context["ds"]
        print(f"Extracting orders for {logical_date}")
        return {"row_count": 12_835}   # returned value is auto-pushed to XCom

    @task
    def transform(extracted: dict):
        # extracted is auto-pulled from XCom - no manual xcom_pull needed
        print(f"Transforming {extracted['row_count']} rows")
        return extracted

    @task
    def load(transformed: dict):
        print(f"Loading {transformed['row_count']} rows")

    load(transform(extract()))


orders_pipeline()
```

> **Note:** This produces the exact same DAG structure as the `PythonOperator` version - three tasks, `extract >> transform >> load` - but the dependency and data-passing wiring is implicit in how you call the functions, rather than written out with `>>` and manual `xcom_push`/`xcom_pull` calls. Both styles are correct Airflow and you will see both in production codebases; `PythonOperator` is more explicit and often clearer for beginners learning what XCom actually does under the hood (which is why this module leads with it), while TaskFlow reduces boilerplate once you already understand that mechanism. Non-Python tasks (BashOperator, sensors, cloud operators) still look the same in either style.

### Task dependencies

The `>>` operator declares "runs after." `extract >> transform >> load` means transform will not start until extract succeeds, and load will not start until transform succeeds. You can also write `load << transform << extract`, though `>>` reads more naturally left to right.

> 📌 **Engineering Decision:** Reach for Airflow, not a simple cron job, the moment any of these are true: a task depends on another task's success, you need automatic retries with backoff, you need to backfill historical date ranges, or more than one person needs visibility into whether a pipeline ran. If you have one standalone script with no dependencies and nobody besides you needs to know if it failed, a cron job with a basic exit-code check is genuinely simpler and Airflow would be overkill. Most pipelines that start as "just one cron job" grow a second and third step within weeks - that is usually the point to migrate.

> 💡 **Practice:** Take the DAG above and add a fourth task, `validate_load`, that runs after `load` and checks that the target table has more than zero rows for the given date, raising an exception if not. Wire it in with `>>` so it only runs after `load` succeeds.

**Concept check:** Why does `extract_orders` read the execution date from `context["ds"]` instead of calling `datetime.now()`?

---

## Passing Data and Configuration Between Tasks

Tasks in a DAG frequently need to share small values - a row count, a file path, a boolean flag - with each other. Airflow has a specific, limited-purpose mechanism for this called XCom, and knowing its limits is more important than knowing its syntax.

* **XCom ("cross-communication")** - a small key-value store in the Metadata Database that lets one task push a value and another task pull it
* **Variables** - configuration values (like an API base URL or a threshold) stored once in Airflow and reused across many DAGs, changeable without redeploying code
* **Connections** - stored credentials for databases and APIs, referenced by a connection ID in your task code rather than typed directly into it

```python
from airflow.operators.python import PythonOperator


def check_row_count(**context):
    """Push the extracted row count so downstream tasks can use it."""
    row_count = 12_835  # result of a real query in production
    context["ti"].xcom_push(key="row_count", value=row_count)


def alert_if_low(**context):
    """Pull the row count pushed by the upstream task."""
    row_count = context["ti"].xcom_pull(
        task_ids="check_row_count", key="row_count"
    )
    if row_count < 1000:
        raise ValueError(f"Row count too low: {row_count}")
```

> 🔴 **Common Mistake:** Using XCom to pass an entire DataFrame or file's worth of data between tasks. XCom values are stored as rows in the Airflow metadata database, which is not built to hold megabytes of data - doing this slows down the whole Airflow instance and can crash the scheduler. Pass a **path** through XCom (an S3 key, a local file path) and let the downstream task read the actual data from there.

**Concept check:** You need to pass a 500 MB Parquet file's contents from your extract task to your transform task. Should you use XCom directly? What should you do instead?

---

## Sensors and Cross-DAG Dependencies

Not every dependency lives inside a single DAG. Sometimes a pipeline needs to wait for a file that another team drops into S3, or wait for a completely separate DAG to finish before it starts. This is what **sensors** are for.

    DAG A: upstream_ingestion
    +------------------+
    | extract -> load  |
    +--------+---------+
             |  (success)
             v
    DAG B: downstream_reporting
    +----------------------------+
    | ExternalTaskSensor          |
    | (waits for DAG A to finish) |
    +--------------+-------------+
                   |
                   v
             build_report

* **FileSensor** - waits for a file to appear on a filesystem accessible to the Airflow task; it does not check S3 or other object storage
* **S3KeySensor** - the S3-specific equivalent; waits for an object/key to appear in an S3 bucket, which is what you actually want for the "wait for a file dropped in S3" scenario, not FileSensor
* **ExternalTaskSensor** - waits for a specific task in a different DAG to reach a successful state before continuing
* Sensors have a `poke_interval` (how often to check) and a `timeout` (how long to wait before failing) - always set a timeout, or a sensor can hang indefinitely and quietly consume a worker slot

```python
from airflow.sensors.external_task import ExternalTaskSensor

wait_for_ingestion = ExternalTaskSensor(
    task_id="wait_for_ingestion",
    external_dag_id="swiggy_daily_orders_etl",
    external_task_id="load_orders",
    timeout=3600,          # give up after 1 hour
    poke_interval=60,      # check every 60 seconds
    mode="reschedule",     # free the worker slot between checks
)
```

> 💡 **Tip:** Set `mode="reschedule"` on long-running sensors instead of the default `mode="poke"`. Poke mode holds a worker slot the entire time it waits, which can starve other tasks in a busy Airflow instance. Reschedule mode releases the slot between checks and only reclaims one when it is time to check again. There is a third option worth knowing about: some operators and sensors support **deferring**, which hands the entire wait off to the Triggerer process introduced earlier, freeing the worker slot completely rather than just releasing it between polls. The progression is poke (worker occupied the whole time) -> reschedule (worker released between checks, reclaimed to poll) -> deferrable (worker released entirely, Triggerer handles the wait) - each step frees up more capacity for other tasks to run.

**Concept check:** Why does a sensor need a `timeout`, and what happens to a worker slot if you forget to set one in `poke` mode?

---

## Making Pipelines Reliable

A pipeline that runs correctly once is easy. A pipeline that runs correctly every single day, including the days something upstream breaks, is the actual job. Three properties separate a reliable pipeline from a fragile one: retries, idempotency, and alerting.

### Retries

```python
default_args = {
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
}
```

This configuration means a failed task gets three *additional* attempts after its first try, for a maximum of four attempts total, waiting five minutes between each one. Most production failures - a database connection timeout, a rate-limited API call, a brief network partition - resolve themselves within a retry or two. Airflow's built-in retry logic turns what would have been a 3 AM page into a non-event.

> 🔴 **Common Mistake:** Reading `"retries": 3` as "the task runs three times total." It actually means one initial attempt plus three retries, so up to four attempts run before the task is marked failed. This trips people up when they are counting log entries or trying to reason about total wall-clock time before a final failure alert fires.

Retries protect against a task *failing*, but they do nothing if a task simply hangs and never finishes or fails on its own - a query stuck waiting on a lock, an API call with no response. For that, set an explicit **task timeout**:

```python
default_args = {
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
    "execution_timeout": timedelta(minutes=30),
}
```

`execution_timeout` forces Airflow to mark a task as failed (triggering retries, if configured) once it has been running longer than the given duration. Without it, a stuck task can occupy a worker slot indefinitely, silently blocking every other task waiting behind it - retrying is not the same as timing out, and production pipelines need both.

### Idempotency

**Idempotent** means running a task twice produces the exact same result as running it once. This property is what makes retries and backfills safe rather than dangerous.

Consider a task that appends new rows to a table every time it runs:

```sql
-- NOT idempotent - running this twice doubles every row
INSERT INTO silver.orders
SELECT * FROM bronze.orders WHERE ingest_date = '2026-08-15';
```

If this task fails halfway through and Airflow retries it, or if someone accidentally triggers a manual rerun, the table now has duplicate rows for that date - and nobody notices until a revenue report is double-counted.

```sql
-- Idempotent - reruns produce the same end state every time
DELETE FROM silver.orders WHERE ingest_date = '2026-08-15';
INSERT INTO silver.orders
SELECT * FROM bronze.orders WHERE ingest_date = '2026-08-15';
```

Delete-then-insert is a common, easy-to-reason-about way to make a date-partitioned load idempotent, but it is one option among several, not the universal answer. Depending on the destination and the workload, an `INSERT ... ON CONFLICT` upsert (or a `MERGE` statement), a full partition-replace operation, or a transactional staging-table-then-swap pattern may be a better fit - the property you are always aiming for is the same regardless of which mechanism you pick: rerunning the task for the same date leaves the table in the same end state every time.

> 📌 **Remember:** Idempotency is not optional polish - it is what makes retries, backfills, and manual reruns safe instead of dangerous. Every task you write for Airflow should be designed so that running it twice for the same date is harmless.

### Alerting

```python
def notify_failure(context):
    task_id = context["task_instance"].task_id
    execution_date = context["ds"]
    # send to Slack, PagerDuty, or email here
    print(f"ALERT: {task_id} failed for {execution_date}")


default_args = {
    "on_failure_callback": notify_failure,
    "retries": 3,
}
```

`on_failure_callback` fires after all retries are exhausted, so it signals a genuine problem rather than a transient blip that already resolved itself.

> 💡 **Practice:** Modify the `notify_failure` function above to also log which upstream task, if any, the failed task depended on. This is the first piece of information an on-call engineer needs when debugging at 3 AM.

**Concept check:** A task appends rows without checking for existing data for that date, and Airflow retries it after a partial failure. What goes wrong, and how would you rewrite the task to prevent it?

---

## Backfilling and Airflow Best Practices

**Backfilling** means running a DAG for a range of past dates - useful when you deploy a new pipeline and want three months of history, or when you fix a bug and need to reprocess affected dates.

Beginners frequently confuse backfilling with catchup and manual triggers, since all three can result in a DAG processing a date it did not originally run for. They are distinct mechanisms with different intent:

| Mechanism | Purpose | Triggered by |
| :--- | :--- | :--- |
| Scheduled run | Normal, expected pipeline execution on its defined schedule | The Scheduler, automatically |
| Catchup | Automatically creates every missed historical run between `start_date` and now | Deploying a DAG with `catchup=True` (or the version default) |
| Manual trigger | Runs the DAG right now, for the current logical date | A person, via the UI "play" button or the CLI |
| Backfill | Deliberately (re)processes a specific, chosen range of past dates | A person, explicitly, via `airflow dags backfill -s ... -e ...` |

Catchup is something that happens *to* you if you are not careful with `catchup=False`; backfill is something you *choose* to do, on purpose, for a specific range. Confusing the two is exactly how the "hundreds of runs fired on deploy" mistake covered later in this section happens.

```bash
## Backfill the swiggy_daily_orders_etl DAG for the first week of August
airflow dags backfill \
    -s 2026-08-01 \
    -e 2026-08-07 \
    swiggy_daily_orders_etl
```

> **Note:** Backfilling only works cleanly if every task in the DAG is idempotent and uses the templated logical date (`{{ ds }}`) rather than `datetime.now()`. This is why idempotency was introduced earlier as a required property, not an optional best practice - without it, backfills either fail or corrupt your data.

### Practices that matter in production

* **Small, focused tasks** - one task does one thing (extract, or transform, or load), so a failure tells you exactly where to look instead of somewhere inside a 200-line monolith
* **No heavy computation in the scheduler** - the DAG file itself should only *define* tasks, never execute business logic at parse time; the Scheduler re-parses every DAG file repeatedly, and slow top-level code in a DAG file slows down scheduling for every DAG on the instance
* **`catchup=False` on new DAGs** - without it, Airflow will trigger a run for every day between `start_date` and today the moment you deploy

```python
# WRONG - this runs on every DAG parse, not once per task run
import pandas as pd
df = pd.read_csv("s3://lake/raw/orders.csv")  # top-level code - bad

with DAG(...) as dag:
    ...
```

```python
# CORRECT - the read happens inside the task, only when the task runs
def extract_orders(**context):
    import pandas as pd
    df = pd.read_csv("s3://lake/raw/orders.csv")

with DAG(...) as dag:
    extract = PythonOperator(task_id="extract_orders", python_callable=extract_orders)
```

> 🔴 **Common Mistake:** Deploying a brand-new DAG with a `start_date` from months ago without explicitly setting `catchup=False`. If catchup is not disabled, Airflow schedules a run for every single day between `start_date` and today the moment you deploy - potentially hundreds of runs firing at once, hammering your source systems and warehouse. Rather than memorizing what the current default happens to be, treat `catchup=False` as a setting you always write explicitly on new DAGs, so the behavior does not depend on a default that could vary by version or configuration. Use backfilling deliberately, via the CLI command above, only when you actually want historical runs.

**Concept check:** You deploy a new DAG with `start_date=datetime(2025, 1, 1)` and forget to set `catchup`. It is now August 2026. What happens the moment the Scheduler picks up this DAG?

---

## Data Ingestion Patterns - Full Load, Incremental, and CDC

Everything so far has been about *orchestrating* a pipeline. This section is about the actual *ingestion strategy* the tasks inside that pipeline use - and the choice here shapes how the whole DAG is built. Airflow and ingestion patterns are taught together deliberately, because the pattern you choose determines what your extract task actually does.

### Full load vs incremental load

A **full load** pulls the entire source table every run. It is simple and guarantees completeness, but becomes expensive as tables grow - reprocessing 50 million historical rows every night to catch a few thousand new ones wastes both time and source-database load.

An **incremental load** pulls only the rows that changed since the last run, using a stored **watermark** - typically the maximum `updated_at` timestamp processed so far.

    Full load (every run):
    [==================== entire table ====================]
                       reprocessed every time

    Incremental load (using a watermark):
    [======= already loaded =======][== new since watermark ==]
                                      ^
                                 watermark: 2026-08-14 23:59:59

A watermark needs to persist reliably across separate DAG runs, so it belongs in durable state, not in XCom - XCom values are scoped to a single DAG run and are not designed as a cross-run state store. An Airflow **Variable** (as used in this module's hands-on lab) or a small control table in the warehouse are both good homes for a watermark; the example below uses a Variable.

```python
from airflow.models import Variable
from sqlalchemy import text


def extract_incremental(**context):
    """Pull only orders updated since the last stored watermark."""
    last_watermark = Variable.get(
        "orders_watermark", default_var="1970-01-01 00:00:00"
    )

    query = text("""
        SELECT order_id, customer_id, amount, updated_at
        FROM orders
        WHERE updated_at > :last_watermark
        ORDER BY updated_at
    """)
    with source_engine.connect() as conn:
        rows = conn.execute(query, {"last_watermark": last_watermark}).fetchall()
    # write rows to the destination...

    # advance the watermark ONLY after the write is confirmed successful
    if rows:
        new_watermark = str(max(row.updated_at for row in rows))
        Variable.set("orders_watermark", new_watermark)
```

> **Note:** The query uses a parameterized `:last_watermark` placeholder instead of an f-string building the SQL directly. Even when a value is internally generated rather than user-supplied, building SQL through string interpolation is a habit worth avoiding entirely - parameterized queries protect against SQL injection and are the pattern you want muscle memory for once your queries do take external input.

> 🔴 **Common Mistake:** Advancing the watermark before confirming the write to the destination succeeded. If the load step fails after the watermark has already moved forward, those rows are silently skipped forever - they fall into the gap between the old watermark and the new one, and no future run will ever pick them up. Always update the stored watermark as the last step, only after the destination write is confirmed.

### Watermark edge case - timestamp ties and late-arriving records

The watermark pattern shown above has a subtle gap: `WHERE updated_at > :last_watermark` combined with `max(updated_at)` as the new watermark can silently miss rows when multiple records share the exact same timestamp, or when a source commits a row with a slightly earlier timestamp a moment after a later-timestamped row was already read.

    order 101 -> updated_at 10:00:00   (read in this batch)
    order 102 -> updated_at 10:00:00   (read in this batch)
    order 103 -> updated_at 10:00:01   (read in this batch, becomes new watermark)
    order 104 -> updated_at 10:00:00   (commits late, arrives AFTER this batch ran)

If the watermark advances to `10:00:01`, order 104 - timestamped `10:00:00`, at or before the old watermark - is now permanently invisible to `WHERE updated_at > '10:00:01'`, even though it had not been loaded yet.

Two common ways to close this gap:

* **A tie-breaker column** - order by `(updated_at, order_id)` instead of `updated_at` alone, so rows sharing a timestamp are still processed in a deterministic, complete order
* **A small overlap window** - subtract a safety margin from the watermark on each run, for example `WHERE updated_at >= :last_watermark - INTERVAL '5 minutes'`, deliberately re-reading a small window of already-processed data. This only works safely if the load step is idempotent (covered earlier in this module) - reprocessing a few already-loaded rows via an upsert is harmless, but reprocessing them via a plain append would create duplicates.

> 🔴 **Common Mistake:** Treating `MAX(updated_at)` from a single batch as a perfectly precise cutoff. Timestamp columns almost always have collisions or clock-skew edge cases at scale, and a watermark strategy that assumes otherwise will lose rows quietly - usually discovered weeks later when someone notices a handful of orders that were never loaded. Combine a tie-breaker or overlap window with idempotent loading rather than trusting a bare timestamp comparison.

### Change Data Capture (CDC)

Both full and incremental loads run a query *against* the source table, which adds load to a system that is usually serving live production traffic. **Change Data Capture** takes a different approach: instead of querying the table, it reads the database's own transaction log (the write-ahead log in Postgres, the binlog in MySQL) to capture every insert, update, and delete as it happens.

> A useful analogy: querying a table for changes is like repeatedly asking a shopkeeper "what changed since I last asked?" CDC is like reading the shopkeeper's own transaction ledger directly - you see every event exactly as it happened, with no risk of missing something between your visits.

CDC beats query-based incremental loading for high-write-rate sources for two reasons: it avoids repeatedly scanning or querying the application table, which reduces additional query load on the source database compared to polling - though the CDC connector itself still consumes database and infrastructure resources, so it is not free - and it captures deletes, which a timestamp-based `WHERE updated_at > ...` query cannot see at all (a deleted row simply is not there to query).

**Debezium** is the standard open-source tool for CDC. For PostgreSQL specifically, Debezium uses **logical decoding** - a Postgres feature that lets an external tool consume a readable stream of row-level changes derived from the write-ahead log, without directly reading raw WAL bytes. It publishes each of these change events, typically to Kafka, for downstream consumers to process.

    Postgres source DB
          |
          | (reads WAL - write-ahead log)
          v
      Debezium
          |
          | (publishes change events)
          v
       Kafka topic: orders.public.orders
          |
          v
    Consumer writes to S3 landing zone

### What a CDC event actually looks like

A Debezium change event is not just "row 42 changed." It carries the full before-and-after picture plus metadata that a consumer needs to process changes correctly:

```json
{
  "op": "u",
  "before": {"order_id": 42, "status": "placed", "amount": 500},
  "after":  {"order_id": 42, "status": "delivered", "amount": 500},
  "source": {
    "table": "orders",
    "lsn": 24361792,
    "ts_ms": 1755280800000
  }
}
```

* **`op`** - the operation type: `c` (create), `u` (update), `d` (delete), or `r` (read, used during an initial snapshot)
* **`before` / `after`** - the full row state before and after the change; `before` is null for inserts, `after` is null for deletes
* **`source.lsn`** - the log sequence number the event came from, which gives events a strict, replayable order within the source database
* **`source.ts_ms`** - when the change happened at the source, distinct from when the consumer processes it

* **Snapshot vs streaming phase** - when Debezium first connects to a table, it takes an initial snapshot (a full read, marked with `op: "r"`) to establish a starting state, then switches to streaming live changes from the log from that point forward. A consumer needs to handle both phases correctly, not just the streaming events.
* **Ordering** - events for a single row arrive in the order they happened, thanks to the LSN, but events across different tables or partitions are not guaranteed to interleave in a single global order.
* **Duplicates and consumer idempotency** - Kafka delivery is typically "at least once," meaning a consumer can see the same event more than once after a restart or rebalance. A CDC consumer must therefore be idempotent in the same sense as the Airflow tasks earlier in this module - applying the same event twice (for example, via an upsert keyed on `order_id` and `lsn`) should leave the destination in the same state as applying it once.
* **Schema evolution in CDC streams** - Debezium can include schema information in each event, and Schema Registry (covered in the Streaming Data Engineering module later in this roadmap) is the standard way to manage compatibility as the source table's schema changes over time.

> 📌 **Engineering Decision:** Reach for CDC with Debezium when the source table has a high write rate, when you need to capture deletes, or when even a small query load on the source database is unacceptable (a busy OLTP system serving live checkout traffic, for example). Reach for simple timestamp-based incremental loading when the source is lower-traffic, deletes do not matter for your use case, and you want to avoid the operational overhead of running Debezium and Kafka. CDC is more powerful but is also a heavier piece of infrastructure to own - do not reach for it by default just because it is the more "advanced" option.

### API ingestion patterns

Pulling from a REST API adds its own set of concerns on top of full/incremental/CDC:

* **Pagination** - looping through pages using a cursor or `next` link until the API signals no more data
* **Rate limiting** - sleeping between requests, and backing off further when the API returns a 429 status
* **Authentication** - API keys or OAuth tokens read from environment variables or an Airflow Connection, never hardcoded
* **Incremental extraction with a watermark** - passing a `since` or `updated_after` parameter so the API itself only returns new records, avoiding a full re-download every run

```python
import requests
import time


def extract_api_page(cursor=None, max_attempts=5):
    """Fetch one page, retrying transient failures with exponential
    backoff instead of recursing indefinitely."""
    params = {"limit": 100}
    if cursor:
        params["starting_after"] = cursor

    for attempt in range(1, max_attempts + 1):
        try:
            response = requests.get(
                "https://api.example.com/v1/orders",
                params=params,
                timeout=30,  # connection + read timeout, in seconds
            )
        except requests.exceptions.RequestException:
            if attempt == max_attempts:
                raise
            time.sleep(2 ** attempt)  # exponential backoff: 2s, 4s, 8s, ...
            continue

        if response.status_code == 429 or response.status_code >= 500:
            if attempt == max_attempts:
                response.raise_for_status()
            wait = int(response.headers.get("Retry-After", 2 ** attempt))
            time.sleep(wait)
            continue

        response.raise_for_status()
        data = response.json()
        return data["results"], data.get("next_cursor")

    raise RuntimeError(f"Exhausted {max_attempts} attempts fetching page")
```

> **Note:** This version fixes two problems with a naive retry-by-recursion approach: it caps the total number of attempts instead of recursing indefinitely under sustained rate limiting, and it backs off exponentially (2s, 4s, 8s...) rather than waiting a fixed interval every time, which is gentler on an API that is already struggling. It also treats 5xx server errors the same as a 429, since both are usually transient, and sets an explicit request `timeout` so a hung connection cannot block the task forever.

Not every failure deserves a retry. Retrying an error that will never succeed just wastes time and delays the failure alert that should have fired immediately:

* **429 (rate limited)** - retry, respecting `Retry-After` if present
* **500 / 502 / 503 / 504 (server errors)** - usually retry; these are typically transient infrastructure issues on the API's side
* **400 (bad request)** - do not retry; the request itself is malformed, and retrying sends the same broken request again
* **401 / 403 (auth failures)** - do not retry by default; an expired token needs to be refreshed first, not silently retried against the same bad credential
* **404 (not found)** - usually do not retry; the resource is not there, and it is not likely to appear moments later

`response.raise_for_status()` in the example above already handles this distinction correctly for the non-retried cases - it only runs (and raises immediately) once the retryable branch (429 or 5xx) has been ruled out, so a 400 or 404 fails fast on the first attempt rather than burning through the retry budget.

### File-based ingestion

Despite the rise of APIs and CDC, plain file drops - a partner uploading a CSV to SFTP, a vendor exporting a nightly file to an S3 bucket - remain one of the most common data delivery mechanisms in real pipelines, especially for cross-company data exchange. A `FileSensor` (covered earlier) waits for these drops on a local or mounted filesystem; for a file landing in S3 specifically, use `S3KeySensor` instead.

### Schema evolution

Source systems change their schema without warning - a column gets renamed, a new field is added, a type changes from integer to string. **Schema evolution** handling means detecting these changes and reacting deliberately rather than letting a silent schema mismatch write nulls or crash a pipeline downstream. Not every change is equally dangerous, and treating them all the same way - either alerting on everything or silently absorbing everything - is itself a mistake.

* **Additive change** (a new nullable column appears) - usually safe to absorb automatically; existing pipeline logic keeps working, the new column simply is not used until someone updates the transform
* **Type change** (a column changes from integer to string, or widens/narrows precision) - potentially dangerous; downstream casts, joins, or aggregations built against the old type can silently produce wrong results or fail
* **Rename** (`customer_id` becomes `user_id`) - often breaking; from the pipeline's perspective this looks identical to "the old column disappeared and an unrelated new column appeared," and it will not be treated as the same field unless someone tells it to be
* **Removal** (a column the pipeline depends on disappears) - breaking for any downstream consumer that reads it; this needs to fail loudly, not be silently backfilled with nulls

A simple, general strategy handles most of this without needing a different bespoke check for every table: **detect** the drift by comparing the incoming schema against a stored baseline, **classify** the type of change (additive, type change, rename, removal), **alert** so a human sees it, and **migrate or adapt** deliberately rather than letting the pipeline guess.

```python
def validate_schema(df, expected_columns):
    """Fail loudly if expected columns are missing - do not silently
    proceed with a partial or renamed schema."""
    missing = set(expected_columns) - set(df.columns)
    new_columns = set(df.columns) - set(expected_columns)

    if missing:
        # Removal or rename - both look identical from this side, and
        # both are breaking. Fail loudly rather than guess which one it is.
        raise ValueError(f"Source schema missing expected columns: {missing}")

    if new_columns:
        # Additive change - log it so a human notices and can decide
        # whether to add the column to expected_columns deliberately.
        print(f"WARNING: unexpected new columns present: {new_columns}")
```

> 💡 **Practice:** Take the `validate_schema` function above and extend it to also compare column *types*, not just names - raising an error if an existing column's dtype has changed from what was expected. This catches the "integer silently became string" case that a names-only check misses entirely.

### ELT vs ETL decision framework

This module's title mentions ETL, but the ingestion patterns above (and the dbt module that follows this one) lean heavily toward ELT - it is worth being explicit about why, since the two patterns move the same work to different places.

    ETL:  Source -> Transform (Python/Spark) -> Warehouse (curated data lands last)

    ELT:  Source -> Warehouse (raw data lands first) -> Transform (SQL, e.g. dbt)

* **ETL** (transform before loading) fits when you have privacy or compliance requirements that mean raw, unmasked data should never land in the warehouse at all, or when transform logic needs a non-SQL runtime like Python
* **ELT** (load raw first, transform inside the warehouse with SQL, typically via dbt) fits when you want speed and flexibility, and the warehouse has the compute to absorb transformation workloads

Modern cloud warehouses (Snowflake, BigQuery, Redshift) have pushed most analytical pipelines toward ELT, because warehouse compute has become cheap and elastic enough that running transformations there - in well-tested, version-controlled SQL - is usually simpler than maintaining a separate transformation service upstream. This choice connects directly to what comes in the next module - dbt is built specifically around the ELT pattern, transforming data that has already landed in the warehouse.

**Concept check:** A source database serves live checkout traffic for a payments app and cannot tolerate any extra query load. Deletes must also be captured for compliance reasons. Which ingestion pattern fits, and why do the other two not?

---

## Data Quality Gates

Everything up to this point ensures a pipeline *runs* reliably. None of it guarantees the data it moves is actually *correct*. A pipeline can retry successfully, run exactly on schedule, and be perfectly idempotent while still loading a table full of nulls because an upstream source quietly broke. Data quality checks are a deliberate gate between load and use - Load, then Validate, then only proceed (to a backfill, a downstream DAG, a dashboard refresh) if validation passes.

* **Row count sanity** - did today's load produce roughly the expected number of rows, or is it suspiciously zero, or 100x normal?
* **Null percentage** - has the proportion of nulls in a critical column jumped compared to a normal baseline?
* **Duplicate primary keys** - does every row have a unique key, or did something upstream produce duplicates?
* **Referential integrity** - does every foreign key (a `customer_id` on an order, for example) actually exist in the table it references?
* **Freshness** - is the most recent timestamp in the loaded data as recent as it should be, or is the source silently stalled?
* **Accepted ranges** - are values inside sane bounds (an order amount is not negative, a percentage is not above 100)?

```python
def validate_orders_load(**context):
    """A simple quality gate - run after load, before this data is
    considered safe for downstream consumers."""
    with warehouse_engine.connect() as conn:
        row_count = conn.execute(
            "SELECT COUNT(*) FROM orders WHERE order_date = %s",
            (context["ds"],),
        ).scalar()

        duplicate_ids = conn.execute("""
            SELECT COUNT(*) FROM (
                SELECT order_id FROM orders
                WHERE order_date = %s
                GROUP BY order_id HAVING COUNT(*) > 1
            ) dupes
        """, (context["ds"],)).scalar()

        null_customer_pct = conn.execute("""
            SELECT 100.0 * SUM(CASE WHEN customer_id IS NULL THEN 1 ELSE 0 END)
                   / NULLIF(COUNT(*), 0)
            FROM orders WHERE order_date = %s
        """, (context["ds"],)).scalar()

    print(f"orders loaded: {row_count:,}")
    print(f"duplicate order_id: {duplicate_ids}")
    print(f"null customer_id: {null_customer_pct or 0:.2f}%")

    if row_count == 0:
        raise ValueError("Zero rows loaded - halting before downstream tasks run")
    if duplicate_ids > 0:
        raise ValueError(f"{duplicate_ids} duplicate order_id values found")
    if (null_customer_pct or 0) > 1.0:
        raise ValueError(f"Null customer_id rate too high: {null_customer_pct:.2f}%")
```

Wire this in as its own task, after load and before anything downstream depends on the data:

```python
    load = PythonOperator(task_id="load_orders", python_callable=load_orders)
    validate = PythonOperator(task_id="validate_orders_load", python_callable=validate_orders_load)

    load >> validate
```

> 📌 **Remember:** A quality gate that only logs a warning is not actually a gate - it is a note nobody reads until after the bad data has already reached a dashboard. Raise an exception on a failed check, the same way any other task failure would, so Airflow's retry and alerting behavior applies to data problems exactly as it does to infrastructure problems. This module's `data-quality-great-expectations` module, later in this roadmap, covers a dedicated framework for expressing and running checks like these at scale - the pattern above is the same idea done by hand.

**Concept check:** Why does raising an exception inside a validation task matter more than just printing a warning message?

---

## Controlling Concurrency So Pipelines Do Not Overwhelm Their Sources

Airflow can run many tasks in parallel, across many DAGs, without any extra configuration - and that is exactly the problem the first time fifty backfill tasks fire simultaneously against a source database that was never sized for fifty concurrent connections. Reliability is not just about single-task retries; it is also about not letting the orchestrator's own parallelism become an outage you cause yourself.

* **`max_active_runs`** - the maximum number of *runs* of a single DAG allowed to execute at the same time; caps concurrent backfill or manual-trigger pile-ups for one DAG
* **`max_active_tasks`** (DAG-level) - the maximum number of *tasks* from a single DAG allowed to run concurrently
* **Pools** - a shared capacity limit you define once (for example, `postgres_source_pool` with 5 slots) and assign to tasks across *any* DAG that queries the same source, so no combination of DAGs can collectively open more than 5 connections to that database at once
* **`priority_weight`** - when multiple tasks are competing for limited slots, higher-priority tasks are scheduled first
* **Executor parallelism** - a global ceiling on how many tasks the whole Airflow instance runs at once, set at the executor/deployment level, independent of any single DAG's settings

```python
extract = PythonOperator(
    task_id="extract_orders",
    python_callable=extract_orders,
    pool="postgres_source_pool",   # shared across every DAG that hits this DB
    priority_weight=10,
)

with DAG(
    dag_id="swiggy_daily_orders_etl",
    max_active_runs=1,       # never run two instances of this DAG at once
    ...
) as dag:
    ...
```

> 🔴 **Common Mistake:** Backfilling three months of a daily DAG and assuming Airflow will politely run it one day at a time. Without `max_active_runs` set, Airflow will happily launch many days' worth of runs in parallel, each opening its own connections to the same source database - turning a routine backfill into a self-inflicted denial-of-service against a production system. Setting `max_active_runs=1` on ingestion DAGs, or assigning source-touching tasks to a shared pool with a small number of slots, are the two most common fixes.

---

## Observability Beyond Alerting

Alerting (covered earlier) tells you when something has already broken. **Observability** is the broader practice of being able to answer questions about pipeline health *before* something breaks, and to diagnose *why* quickly once it does. Alerting is a subset of observability, not a replacement for it.

* **Logs** - every task's `stdout`/`stderr`, viewable per task instance in the Airflow UI; the first place to look during any incident
* **Task and DAG duration** - tracking how long tasks normally take lets you notice a task that is running 3x slower than usual *before* it hits a timeout and fails outright
* **Data freshness** - the gap between "now" and the most recent timestamp your pipeline has actually loaded; a pipeline can report "success" while quietly processing stale or empty data if the source itself has stalled upstream
* **Row counts over time** - graphing daily row counts surfaces silent partial failures (a load that "succeeds" with 200 rows instead of the usual 12,000) that a simple success/failure status would never catch
* **Failure rate** - tracking what fraction of runs fail over time distinguishes a DAG with a one-off transient issue from one with a systemic, worsening problem
* **SLAs** - Airflow supports declaring an expected completion time for a task (`sla=timedelta(hours=2)`); missing it triggers a distinct SLA-miss notification, separate from an outright failure, which is useful for catching "technically succeeded, but three hours later than the dashboard needed it"

> 💡 **Tip:** The data quality checks from the previous section and the observability metrics here work together - row counts and freshness are exactly the kind of signal you want tracked over time, not just checked once per run. A quality gate that fails loudly *and* a dashboard that shows the row-count trend over the last 30 days will catch both sudden breaks and slow, creeping degradation that a single pass/fail check would miss.

---

## Real-World Troubleshooting Scenarios

Airflow debugging is a skill in its own right, separate from knowing the concepts. The four scenarios below cover the most common categories of "something is wrong" a data engineer actually encounters, each worked as a diagnosis walkthrough rather than just an answer.

### Scenario 1: duplicate rows on retry

A teammate hands you this DAG and says "it keeps creating duplicate rows every time it retries, and I don't know why."

```python
def load_orders(**context):
    execution_date = context["ds"]
    orders_df = extract_from_source(execution_date)

    # writes to the warehouse
    orders_df.to_sql(
        "orders",
        con=warehouse_engine,
        if_exists="append",   # <-- the bug lives here
    )
```

Walk through the diagnosis before reading the fix below.

**Diagnosis steps:**

1. Check whether this task is idempotent - does running it twice for the same `execution_date` produce the same row count? Here, `if_exists="append"` means no: every call adds new rows on top of whatever is already there.
2. Check the retry configuration - `default_args` sets `retries: 3`. If the write partially succeeds and then the task fails for an unrelated reason (a network blip after 8,000 of 10,000 rows wrote successfully), Airflow retries the whole task, and the append re-adds all 10,000 rows on top of the partial 8,000 that already landed.
3. Confirm this in the logs - look for a task instance with more than one "started" event for the same `execution_date` in the Airflow UI's task instance history.

**The fix:**

```python
from sqlalchemy import text


def load_orders(**context):
    execution_date = context["ds"]
    orders_df = extract_from_source(execution_date)

    # delete any existing rows for this date first, making the
    # task safe to retry or rerun without creating duplicates
    with warehouse_engine.begin() as conn:
        conn.execute(
            text("DELETE FROM orders WHERE order_date = :execution_date"),
            {"execution_date": execution_date},
        )
        orders_df.to_sql("orders", con=conn, if_exists="append")
```

This makes the task idempotent: a retry, a manual rerun, or a backfill for that date now always ends at the same correct row count, regardless of how many times it executes. Note the parameterized `:execution_date` placeholder rather than an f-string - building SQL by directly interpolating a value into the query string is a habit worth avoiding even when the value happens to come from Airflow's own context rather than an external user.

### Scenario 2: the DAG did not run at all

A stakeholder asks why yesterday's dashboard was not updated. You open Airflow and `swiggy_daily_orders_etl` shows no run for that date at all - not failed, not skipped, simply absent. Work through this diagnosis top to bottom; each step rules out one common cause before moving to the next.

1. **Is the DAG paused?** New and existing DAGs can be toggled off from the Airflow UI's DAG list. A paused DAG is silently skipped by the Scheduler - no error, no log, it just never runs. This is the single most common cause of "the DAG didn't run."
2. **Does the schedule actually cover that date?** Check `schedule_interval` and `start_date`. A DAG with `start_date=datetime(2026, 8, 10)` will never produce a run for August 5th - that date is simply before the DAG's start, not a failure.
3. **Is `catchup=False` hiding a run you expected?** If the DAG was deployed *after* the date in question and `catchup=False`, Airflow deliberately will not backfill that date automatically - you would need to trigger it manually or run a CLI backfill.
4. **Is there an unmet dependency?** If this DAG has a `TriggerRule` other than the default, or an `ExternalTaskSensor` waiting on another DAG that itself did not run or is still in progress, the run may be sitting queued rather than absent - check the DAG's task-level status, not just whether a DAG run exists.
5. **Is the Scheduler itself healthy?** In a real deployment, check the Scheduler process is actually running (via `airflow jobs check` or your deployment's monitoring). A crashed or overloaded Scheduler stops picking up *any* DAG, which looks identical to a single DAG being paused until you check broadly enough.

The fix depends on which step surfaced the cause: unpause the DAG, correct the `start_date`/schedule, trigger a manual run or targeted backfill, fix the upstream dependency, or restart the Scheduler - but the diagnosis order matters, because jumping straight to "restart the Scheduler" when the real cause is "DAG was paused" wastes time and does not fix anything.

### Scenario 3: a task has been stuck "running" for four hours

A task that normally finishes in ten minutes has shown a running state for four hours, and nothing downstream has started.

1. **Check whether it is a sensor.** If the task is a `FileSensor`, `S3KeySensor`, or `ExternalTaskSensor` in `mode="poke"`, it may simply be waiting for a condition that has not been met yet - a file that never arrived, an upstream DAG that itself is stuck. This is not a bug in the sensor; it is doing exactly what it was told.
2. **Check whether a `timeout` was set.** A sensor with no `timeout` will wait indefinitely by design. If four hours have passed with no timeout configured, this may be working as configured, just configured wrong - add a `timeout` so it fails (and alerts) instead of hanging forever.
3. **Check the sensor's `mode`.** If it is `mode="poke"`, it has been occupying a worker slot for the entire four hours, which may also explain why *other* tasks across the Airflow instance look delayed or queued - a stuck poke-mode sensor can starve unrelated pipelines of worker capacity, not just its own DAG.
4. **If it is not a sensor**, check for an `execution_timeout`. Without one, a genuinely hung task (a query stuck on a lock, a connection that never times out) has no ceiling and will run until manually killed.
5. **Check the external dependency directly.** If it is an `ExternalTaskSensor`, go look at the upstream DAG it is waiting on - the real problem may live there, not in this task at all.

The fix is almost always some combination of: add a `timeout` to the sensor, switch `mode="poke"` to `mode="reschedule"` (or a deferrable version, if available) so it stops monopolizing a worker slot while it waits, and add `execution_timeout` to any non-sensor task that could plausibly hang.

### Scenario 4: an incremental pipeline is missing records

A finance analyst reports that a handful of orders from three weeks ago never made it into the warehouse, even though the pipeline has been running successfully every day since.

1. **Rule out an obvious load failure first.** Check the Airflow UI for that date - if the DAG run shows success, the problem is not a crash, it is something the pipeline did not know to look for.
2. **Check the watermark logic for the timestamp-tie edge case covered earlier in this module.** Did multiple records share the exact same `updated_at` value around the boundary of that day's watermark, with one of them landing on the wrong side of a `>` versus `>=` comparison?
3. **Check for late-arriving records.** Did the missing order's `updated_at` get set to an earlier time than when it was actually committed to the source database - for example, a batch job that backdates a timestamp - causing it to fall before a watermark that had already advanced past that point?
4. **Check whether the watermark advanced before a write was confirmed.** If a partial failure happened on a prior run and the watermark was (incorrectly) already advanced before that failure was noticed, the specific rows in that failed batch may be permanently stuck in the gap between the old and new watermark values.
5. **Confirm the fix with a manual backfill.** Once the root cause is identified, a targeted, idempotent reprocessing of that specific date range (using `airflow dags backfill` for that range, relying on the load task's idempotency to avoid creating duplicates for records that *did* load correctly) recovers the missing rows without disturbing anything else.

This scenario is exactly why the watermark tie-breaker and overlap-window techniques were introduced earlier - they exist specifically to prevent this class of quiet, delayed-discovery data loss.

---

## Hands-On Lab: Building a Reliable End-to-End Pipeline

**Prerequisites:** Docker and Docker Compose installed, basic familiarity with Python and SQL from the earlier modules in this roadmap, and the `python-data-engineering` and `sql-data-engineering` modules completed.

### Step 1: Run Airflow locally with Docker Compose

> **Note:** This lab pins to Airflow `2.9.0` for reproducibility - the exact commands and file paths below are verified against that version. If you are running a newer Airflow release, the overall flow (download the compose file, init, start, visit the UI) stays the same, but check the version-specific compose file at `https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml` (which always points at the current stable release) if something here does not match what you see.

```bash
## Create a project directory and download the official Airflow compose file
mkdir -p ~/airflow-lab && cd ~/airflow-lab
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.9.0/docker-compose.yaml'

## Create the required local directories Airflow expects
mkdir -p ./dags ./logs ./plugins ./config
echo -e "AIRFLOW_UID=$(id -u)" > .env

## Initialise the metadata database
docker compose up airflow-init
```

Expected output ends with a line similar to:

```text
airflow-init_1  | User "airflow" created with role "Admin"
airflow-init_1  | 2.9.0
start_airflow-init_1 exited with code 0
```

```bash
## Start all Airflow services
docker compose up -d
```

Visit `http://localhost:8080` in a browser and log in with username `airflow`, password `airflow`. You should see the Airflow UI with no DAGs listed yet.

### Step 2: Write a DAG that extracts, transforms, and loads weather data into Postgres

This lab uses the Postgres instance already running inside the Docker Compose stack (the same one that backs Airflow's own metadata) as a real destination table, rather than a local file. This matters for a reason covered earlier in this module: under executors like Celery or Kubernetes, two tasks in the same DAG run can execute on entirely different machines, so passing data between tasks via a local path like `/tmp/weather.json` is not safe in general - the file may simply not exist on the worker that runs the next task. Writing to shared storage (here, Postgres; in production, often S3 or a warehouse) avoids that trap entirely, and also turns this into an actual ETL exercise with a real transform and a real destination, not just an API-to-print script.

> 📌 **Remember:** This lab writes the weather table into the *same* Postgres instance that stores Airflow's own metadata, purely for convenience so the lab needs no extra infrastructure. Do not carry that shortcut into production. A real deployment keeps Airflow's metadata database (DAG runs, task state, connection secrets) completely separate from any analytical or destination database - mixing them means a heavy analytical query could degrade Airflow's own scheduling performance, and it blurs a security boundary that should stay firm between "infrastructure that runs the orchestrator" and "data the orchestrator moves."

```python
## Save as ./dags/mumbai_weather_etl.py
from datetime import datetime, timedelta
import requests
from airflow import DAG
from airflow.operators.python import PythonOperator
import psycopg2


PG_CONN = dict(
    host="postgres", dbname="airflow", user="airflow", password="airflow"
)


def extract_weather(**context):
    """Pull the last 7 days of Mumbai weather from the free Open-Meteo API
    and push the small resulting list through XCom - this is a handful
    of rows, well within what XCom is meant for."""
    url = "https://api.open-meteo.com/v1/forecast"
    params = {
        "latitude": 19.076,
        "longitude": 72.8777,
        "daily": "temperature_2m_max,temperature_2m_min",
        "past_days": 7,
        "timezone": "Asia/Kolkata",
    }
    response = requests.get(url, params=params, timeout=30)
    response.raise_for_status()
    data = response.json()

    raw_rows = list(zip(
        data["daily"]["time"],
        data["daily"]["temperature_2m_max"],
        data["daily"]["temperature_2m_min"],
    ))
    context["ti"].xcom_push(key="raw_rows", value=raw_rows)


def transform_weather(**context):
    """Clean and reshape the raw API rows - round values, compute the
    daily temperature swing, and drop any day with a missing reading."""
    raw_rows = context["ti"].xcom_pull(task_ids="extract_weather", key="raw_rows")

    transformed = []
    for day, high, low in raw_rows:
        if high is None or low is None:
            continue  # skip incomplete readings rather than load bad data
        transformed.append({
            "day": day,
            "temp_high_c": round(high, 1),
            "temp_low_c": round(low, 1),
            "temp_swing_c": round(high - low, 1),
        })

    context["ti"].xcom_push(key="transformed_rows", value=transformed)


def load_weather(**context):
    """Write the transformed rows into a Postgres table, idempotently -
    reruns for the same days do not create duplicates."""
    rows = context["ti"].xcom_pull(task_ids="transform_weather", key="transformed_rows")

    conn = psycopg2.connect(**PG_CONN)
    with conn, conn.cursor() as cur:
        cur.execute("""
            CREATE TABLE IF NOT EXISTS mumbai_weather (
                day DATE PRIMARY KEY,
                temp_high_c NUMERIC,
                temp_low_c NUMERIC,
                temp_swing_c NUMERIC
            )
        """)
        for row in rows:
            cur.execute("""
                INSERT INTO mumbai_weather (day, temp_high_c, temp_low_c, temp_swing_c)
                VALUES (%(day)s, %(temp_high_c)s, %(temp_low_c)s, %(temp_swing_c)s)
                ON CONFLICT (day) DO UPDATE SET
                    temp_high_c = EXCLUDED.temp_high_c,
                    temp_low_c = EXCLUDED.temp_low_c,
                    temp_swing_c = EXCLUDED.temp_swing_c
            """, row)
    conn.close()
    print(f"Loaded {len(rows)} days of Mumbai weather into Postgres")


default_args = {
    "retries": 3,
    "retry_delay": timedelta(minutes=2),
    "execution_timeout": timedelta(minutes=10),
}

with DAG(
    dag_id="mumbai_weather_etl",
    schedule_interval="@daily",
    start_date=datetime(2026, 8, 1),
    catchup=False,
    default_args=default_args,
    tags=["weather", "lab"],
) as dag:

    extract = PythonOperator(task_id="extract_weather", python_callable=extract_weather)
    transform = PythonOperator(task_id="transform_weather", python_callable=transform_weather)
    load = PythonOperator(task_id="load_weather", python_callable=load_weather)

    extract >> transform >> load
```

> **Note:** `ON CONFLICT (day) DO UPDATE` is an upsert - it inserts a new row if that date is not already present, or updates the existing row if it is. This is one of the idempotency mechanisms mentioned earlier: rerunning this task for the same week overwrites the same rows with the same values instead of creating duplicates.

In the Airflow UI, unpause `mumbai_weather_etl` and click the play button to trigger a manual run. Once all three tasks are green, verify the data actually landed by querying Postgres directly:

```bash
## Query the destination table directly to confirm the load worked
docker compose exec postgres psql -U airflow -d airflow \
    -c "SELECT * FROM mumbai_weather ORDER BY day;"
```

Expected output: a table with up to seven rows, one per day, showing `temp_high_c`, `temp_low_c`, and `temp_swing_c` columns with real numeric values.

### Step 3: Add failure handling and prove the retry works

```python
## Add this near the top of mumbai_weather_etl.py
def notify_failure(context):
    task_id = context["task_instance"].task_id
    execution_date = context["ds"]
    print(f"ALERT: task {task_id} failed after exhausting all retries for {execution_date}")
```

Add `"on_failure_callback": notify_failure` to `default_args`. Then temporarily break the URL in `extract_weather` (add a typo) and trigger a run. In the task's logs, confirm you see three retry attempts (four total attempts, since `"retries": 3` means three retries *in addition to* the first try) roughly two minutes apart, followed by the `ALERT:` message once all retries are exhausted. Fix the URL back before continuing.

### Step 4: Build an incremental load DAG with a stored watermark

```python
## Save as ./dags/incremental_orders_etl.py
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.models import Variable

## Simulated source data - a list of (order_id, updated_at) tuples
SOURCE_ORDERS = [
    (1, "2026-08-10 09:00:00"), (2, "2026-08-11 14:30:00"),
    (3, "2026-08-12 08:15:00"), (4, "2026-08-13 19:45:00"),
]


def extract_incremental(**context):
    last_watermark = Variable.get("orders_watermark", default_var="1970-01-01 00:00:00")
    new_rows = [row for row in SOURCE_ORDERS if row[1] > last_watermark]
    print(f"Watermark was {last_watermark}, found {len(new_rows)} new rows")
    context["ti"].xcom_push(key="new_rows", value=new_rows)


def load_incremental(**context):
    new_rows = context["ti"].xcom_pull(task_ids="extract_incremental", key="new_rows")
    if not new_rows:
        print("No new rows to load")
        return
    for order_id, updated_at in new_rows:
        print(f"Loading order {order_id} (updated {updated_at})")

    # advance the watermark ONLY now that the load succeeded
    max_watermark = max(row[1] for row in new_rows)
    Variable.set("orders_watermark", max_watermark)
    print(f"Watermark advanced to {max_watermark}")


with DAG(
    dag_id="incremental_orders_etl",
    schedule_interval="@daily",
    start_date=datetime(2026, 8, 1),
    catchup=False,
    tags=["orders", "lab"],
) as dag:

    extract = PythonOperator(task_id="extract_incremental", python_callable=extract_incremental)
    load = PythonOperator(task_id="load_incremental", python_callable=load_incremental)
    extract >> load
```

Trigger this DAG twice in a row from the UI. Check the logs of the second run's `extract_incremental` task - it should report `found 0 new rows`, proving the watermark correctly prevented reprocessing the same data.

### Step 5: Verify success

```bash
## Confirm both DAGs show green (success) task instances in the UI,
## re-run mumbai_weather_etl a second time, and verify no duplicate
## rows were created before tearing down the lab environment
docker compose exec postgres psql -U airflow -d airflow \
    -c "SELECT COUNT(*) FROM mumbai_weather;"

docker compose down
```

Expected end state: `mumbai_weather_etl` has at least one successful run, and querying `mumbai_weather` in Postgres shows one row per day with no duplicates even after rerunning the DAG - proof the `ON CONFLICT` upsert is working as an idempotency mechanism. `incremental_orders_etl` shows the stored watermark correctly preventing duplicate processing on its second run. Both DAGs are idempotent - rerunning either one for the same date does not create duplicate downstream data.

---

## Quick Reference

| Concept | What it does | Common syntax / setting |
| :--- | :--- | :--- |
| DAG definition | Declares a pipeline's schedule and tasks | `schedule_interval` / `schedule`, `start_date`, `catchup=False` |
| Executor | Decides how/where task code actually runs | LocalExecutor, CeleryExecutor, KubernetesExecutor |
| PythonOperator | Runs a Python function as a task | `python_callable=my_func` |
| TaskFlow API | Decorator-based way to write Python tasks | `@task`, implicit XCom via function calls |
| BashOperator | Runs a shell command as a task | `bash_command="python script.py {{ ds }}"` |
| Task dependency | Declares execution order | `task_a >> task_b >> task_c` |
| Logical date / data interval | The date/window a run processes, not wall-clock time | `context["ds"]`, `context["data_interval_start"]` |
| XCom | Passes small values between tasks | `xcom_push(key=...)`, `xcom_pull(task_ids=...)` |
| FileSensor | Waits for a file on a filesystem | `mode="reschedule"`, `timeout=...` |
| S3KeySensor | Waits for an object to appear in S3 | `bucket_key`, `bucket_name` |
| ExternalTaskSensor | Waits for another DAG's task | `external_dag_id`, `external_task_id` |
| Deferrable operator | Frees the worker slot entirely while waiting | Handled by the Triggerer process |
| Retries | Auto-retry on failure | `"retries": 3` (= 3 retries after the first try, 4 attempts total) |
| Task timeout | Fails a task that hangs too long | `"execution_timeout": timedelta(minutes=30)` |
| Backfill | Rerun a DAG for past dates | `airflow dags backfill -s ... -e ... dag_id` |
| Watermark | Tracks the last processed point | Stored in a Variable or control table, with a tie-breaker column or overlap window |
| CDC | Reads transaction log for changes | Debezium (Postgres: via logical decoding) + Kafka |
| Data quality gate | Fails the pipeline on bad data, not just bad infra | Row count, null %, duplicate keys, freshness checks |
| Pools | Shared capacity limit across DAGs for one resource | `pool="postgres_source_pool"` |
| `max_active_runs` | Caps concurrent runs of a single DAG | `max_active_runs=1` |

## Common Mistakes

Deploying a new DAG without explicitly setting `catchup=False` can cause Airflow to trigger a historical run for every day between `start_date` and today the instant the DAG is deployed. Beginners hit this because the danger is not obvious until hundreds of runs flood the scheduler and hammer source systems simultaneously. The fix is to always set `catchup=False` explicitly on new DAGs regardless of what the current default behavior is, and only backfill deliberately via the CLI when historical runs are actually wanted.

Putting heavy computation - a database query, a large file read, an API call - directly at the top level of a DAG file, outside any task function, slows down the entire Airflow instance. This happens because the Scheduler re-parses every DAG file repeatedly to check for changes, so any slow code sitting outside a task runs on every parse cycle, not once per scheduled run. The fix is to keep all real work inside task functions (PythonOperator callables or equivalent) and leave only DAG and task *definitions* at the top level.

Using XCom to pass a large DataFrame or file's worth of data between tasks overloads the Airflow metadata database, which is built for small key-value pairs, not bulk data transfer. Beginners do this because it feels like the "Airflow way" to move data between tasks. The fix is to write the data to S3 or a database from the upstream task, then pass only the *path* to that data through XCom for the downstream task to read.

Writing a load task that appends data without first checking for or deleting existing rows for that date means a single Airflow retry after a partial failure creates duplicate rows. This happens because engineers write the happy-path logic first and forget that Airflow's automatic retries will call the same function again exactly as written. The fix is to make every load task idempotent - typically with a delete-then-insert pattern, an `INSERT ... ON CONFLICT` upsert, or a full partition overwrite - so reruns always land at the same correct end state.

Hardcoding dates in pipeline code, such as writing `WHERE order_date = '2026-08-15'` directly instead of using the templated `{{ ds }}` value, means the pipeline only works correctly for that one date and silently does the wrong thing (or nothing) every other day it runs. This happens because it is the fastest way to get a first version working during development. The fix is to always pull the execution date from Airflow's context (`context["ds"]` in Python, `{{ ds }}` in templated Bash or SQL) so the same code correctly handles today's run, a backfill, and a manual rerun for any past date.

Advancing a stored watermark before the destination write for that batch is confirmed successful creates a silent, permanent data gap. This happens because it feels natural to update the watermark as soon as the new data is read, before writing it anywhere. The fix is to always update the watermark as the last step in the task, only after the write to the destination has been confirmed to succeed - if the write fails, the watermark should not move, so the next run naturally retries the same range of data.

