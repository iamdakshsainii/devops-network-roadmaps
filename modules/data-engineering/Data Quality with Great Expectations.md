---
title: "Data Quality with Great Expectations"
slug: "data-quality-great-expectations"
tags: "GREAT-EXPECTATIONS,DATA-QUALITY,DATA-VALIDATION,AIRFLOW,DATA-ENGINEERING"
description: "Learn to catch bad data before it reaches your warehouse using Great Expectations - expectation suites, checkpoints, and Airflow quality gates."
primaryKeyword: "great expectations data quality"
---

## Understanding Why a Successful Pipeline Can Still Fail You

The Airflow DAG for Flipkart's daily orders pipeline finished at 4:03 AM. Every
task shows green. The dashboard says SUCCESS. Nobody gets paged.

But that morning, 15% of `customer_id` values in the orders table are null.
A handful of `payment_status` values now say `"cancled"` instead of
`"cancelled"`, because a source system shipped a typo three days ago. Revenue
for a few hundred rows is negative because of a refund-handling bug upstream.
None of this crashed anything. The pipeline ran exactly as designed - it
extracted, transformed, and loaded data, and every one of those steps
technically succeeded.

By 9 AM, a merchandising analyst is building a report on top of that data.
By 10 AM, someone in a leadership meeting is looking at a revenue number that
is quietly wrong.

> 📌 **Remember:** A successful pipeline run means the code executed without
> crashing. It says nothing about whether the data it produced is actually
> correct. These are two different guarantees, and most pipelines only check
> the first one.

Think of it like airport security. A flight can take off exactly on schedule,
with a fully fueled plane and a qualified crew - and none of that tells you
whether anything dangerous made it through the gate. Operational success and
safety are checked separately, on purpose, because one does not imply the
other. Data quality checks are your data's security checkpoint - a deliberate,
separate gate that data passes through before you trust it downstream.

As covered in the Airflow module, an orchestrator tracks whether tasks ran and
whether they threw an error. It has no idea whether the CSV your API pulled in
today has a null rate that jumped from 2% to 40%. That is a different kind of
failure, and it needs a different kind of tool.

### What this module builds toward

By the end of this module you will be able to define **expectation suites**
that codify what "correct" means for a dataset, wire them into a pipeline as
**checkpoints**, and make deliberate decisions about which failures should
stop a pipeline versus which should just raise a warning.

> **Note:** This module is written against the Great Expectations **1.x
> fluent API** (`gx.get_context()`, `context.suites`, `context.checkpoints`,
> and so on) - the modern, code-first approach. If you find an older
> tutorial online using `BatchRequest` objects or a `great_expectations.yml`
> CLI scaffold, that syntax belongs to an earlier major version and is not
> what current documentation recommends. Minor releases within 1.x can still
> shift small details, so pin the exact version you install (`pip install
> "great_expectations==1.3.*"` or similar) for your project and check the
> official docs if a method name has moved by the time you're reading this.

### A quick self-check before moving on

* In your own words, what is the difference between "the pipeline succeeded"
  and "the data is correct"?
* Why doesn't Airflow's task-success status catch a null-rate spike?

---

## The Four Dimensions of Data Quality

"Bad data" is not one problem - it is at least four different questions, and
each one needs a different kind of check. Treating them as one blob is how
teams end up with a pile of ad-hoc `if` statements that don't actually cover
the failure modes that matter.

| Dimension | Question it answers | Example failure | Example check |
|:---|:---|:---|:---|
| Accuracy | Is the value actually correct? | PhonePe transaction amount does not match the source ledger | Reconcile source vs target sums within a tolerance |
| Completeness | Is anything missing? | Swiggy order row has a null `restaurant_id` | `expect_column_values_to_not_be_null` |
| Consistency | Does it agree with itself and its rules? | Flipkart order status uses `"cancled"` in some rows, `"cancelled"` in others | `expect_column_values_to_be_in_set` |
| Timeliness | Did it arrive when expected? | Yesterday's sales data lands 8 hours late | Freshness check on max `event_time` vs now |

> **Note:** These four are not academic categories to memorize for their own
> sake - they are a diagnostic tool. When you're deciding what to check on a
> new dataset, running through accuracy, completeness, consistency, and
> timeliness in order is a fast way to make sure you haven't left an obvious
> gap.

### Concept check

* A payments table has zero nulls in `amount`, but 3% of rows have the same
  `transaction_id` appearing twice. Which dimension does that failure belong
  to?
* A dataset lands in S3 on time, has no nulls, and has no duplicates - but
  `amount` is stored as the wrong currency for 500 rows. Which dimension is
  that?

---

## The Quality Architecture, End to End

Before looking at any code, here's the full shape of how these pieces fit
together - source, validation, severity decision, and destination:

    Source
       |
       v
    Raw Validation
       |
       +------------------+
       |                  |
    Critical          Non-critical
       |                  |
      STOP           Quarantine / Warning
       |                  |
       v                  v
     Alert            Transform
                           |
                           v
                 Transformed Validation
                           |
                           v
                     Trusted Data

Keep this picture in mind through the rest of the module - every section
below fills in one piece of it: how validation actually runs (Great
Expectations Fundamentals), what to check for (Writing Expectations), how
severity gets decided (Validation Result vs Enforcement Policy), and how it
plugs into a real DAG (Great Expectations Inside an Airflow DAG).

---

## Data Quality Checks as Pipeline Gates

Validation only earns its keep if it happens at the right point in a
pipeline - after data lands, before anything downstream trusts it.

    Raw source
        |
        v
    Validation
        |
      PASS / FAIL
      /        \
     v          v
    Transform  Quarantine
     |
     v
    Warehouse / Lakehouse

Not every failed check deserves the same response. A `transaction_id` that
suddenly allows nulls is a **critical** failure - stop the pipeline, because
downstream joins and financial reconciliation will silently produce garbage
if this data proceeds. A slight day-over-day increase in null `promo_code`
values might be a **warning** - worth a Slack message, not worth blocking
today's revenue numbers from loading.

> 📌 **Engineering Decision:** Fail the pipeline immediately vs quarantine bad
> records. Fail immediately when the violation would corrupt something
> downstream that many other things depend on - a broken primary key, a
> schema that no longer matches what every downstream model assumes. Quarantine
> when the violation affects only a subset of rows and the rest of the batch
> is still valuable - route the bad 200 rows to a `quarantine` table or
> prefix, load the other 1.8 million, and alert someone to fix the source.
> Blocking an entire day's pipeline because 0.01% of rows are malformed is
> usually the wrong trade - but blocking it because your primary key is no
> longer unique usually is the right one.

> 💡 **Practice:** For each of these, decide whether it should block the
> pipeline or just quarantine the affected rows and continue: (1)
> `transaction_id` is no longer unique, (2) 12 out of 2 million rows have a
> null `city`, (3) `payment_status` contains a value that isn't in your
> known set of statuses.

---

## Great Expectations Fundamentals

Before any syntax, the mental model:

    Dataset
       |
       v
    Expectations  (the rules you define)
       |
       v
    Validation    (running the rules against real data)
       |
    +--------+
    |        |
   PASS     FAIL
    |        |
    v        v
  Continue  Stop / Alert / Quarantine

**Great Expectations** (GX) is a Python library purpose-built for exactly
this loop. Instead of writing scattered `assert` statements or manual
`df.isnull().sum()` checks buried inside a pipeline script, GX gives you a
structured, reusable way to declare rules and get a clear pass/fail result
you can act on.

The core vocabulary, in the order you'll actually use it:

* **Expectation** - a single, specific rule about your data, like "this
  column must never be null" or "this column's values must be positive."
* **Expectation Suite** - a named, reusable collection of expectations for
  one dataset, stored so it can be version-controlled like code.
* **Validation** - the act of running a suite against real data and getting a
  result back.
* **Checkpoint** - the object that ties a suite to a specific batch of data
  and runs the validation, producing a `success` flag your pipeline can
  branch on.
* **Data Docs** - an auto-generated HTML report showing what passed, what
  failed, and why, for every validation run.

```python
import great_expectations as gx

## get_context() is the entry point to everything GX does in this session
context = gx.get_context()

## point GX at a pandas DataFrame you already loaded - GX also supports
## Postgres, Snowflake, Spark, and other backends the same way
data_source = context.data_sources.add_pandas(name="payments_source")
data_asset = data_source.add_dataframe_asset(name="payments_df")
batch_definition = data_asset.add_batch_definition_whole_dataframe("payments_batch")
```

> **Note:** `context` is your session's connection to GX - it tracks every
> suite, data source, and checkpoint you define. You typically create it
> once per script or notebook and reuse it throughout.

---

## A Framework for Deciding What to Check

Before writing a single expectation, it helps to ask the same seven
questions for any new dataset. This is more durable knowledge than
memorizing GX's expectation classes - it's the checklist you'll run through
mentally for every table you're ever handed, in any tool:

1. **Schema** - are the columns you expect actually present?
2. **Completeness** - which fields must never be null?
3. **Uniqueness** - what identifies one record, and can it repeat?
4. **Validity** - what ranges or allowed values are legitimate?
5. **Relationships** - does this data correctly reference other entities?
6. **Volume** - is today's row count plausible compared to history?
7. **Business invariants** - what combinations of values should never occur?

The six GX expectation categories below map directly onto the first four of
these questions. Relationships and volume get their own treatment shortly
after. Business invariants - the most valuable and least generic category -
get a full section of their own later in this module.

## Writing Expectations - The Patterns You'll Actually Use

Real data quality work leans on a handful of recurring patterns, not an
exhaustive catalog of every possible rule. Learn these six categories and you
can cover almost anything you'll meet in production.

```python
suite = context.suites.add(
    gx.core.expectation_suite.ExpectationSuite(name="payments_raw_suite")
)

## Schema validation - the column has to exist and be the right type
suite.add_expectation(
    gx.expectations.ExpectColumnToExist(column="transaction_id")
)

## Value validation - amount must be a positive, sensible number
suite.add_expectation(
    gx.expectations.ExpectColumnValuesToBeBetween(
        column="amount", min_value=1, max_value=500000
    )
)

## Completeness - a merchant_id is required on every row
suite.add_expectation(
    gx.expectations.ExpectColumnValuesToNotBeNull(column="merchant_id")
)

## Uniqueness - no transaction should appear twice
suite.add_expectation(
    gx.expectations.ExpectColumnValuesToBeUnique(column="transaction_id")
)

## Consistency - payment_status must be one of a known, closed set
suite.add_expectation(
    gx.expectations.ExpectColumnValuesToBeInSet(
        column="payment_status",
        value_set=["success", "failed", "pending", "refunded"]
    )
)

## Volume/anomaly check - today's row count shouldn't collapse
suite.add_expectation(
    gx.expectations.ExpectTableRowCountToBeBetween(min_value=1_000_000)
)
```

> **Note:** `ExpectColumnValuesToBeInSet` is doing consistency work here - it
> won't catch a typo you've never seen before, but it will catch exactly the
> `"cancled"` vs `"cancelled"` problem from this module's opening, because
> `"cancled"` simply isn't in the allowed set.

Two categories worth naming even though they need more setup than a single
expectation:

* **Referential integrity** - does every `merchant_id` in `payments` actually
  exist in `merchants`? The shape of the check: `payments.merchant_id ⊆
  merchants.merchant_id` - every value on one side must appear on the other.
  In GX this is usually a SQL-backed query expectation (an anti-join that
  should return zero rows) rather than a single built-in expectation class.
* **Freshness** - has data arrived within the expected window? The shape of
  the check: `MAX(event_time) >= CURRENT_TIMESTAMP - INTERVAL 'SLA'` - if the
  most recent event is older than your SLA allows, the data is stale even
  though it exists and passes every other check.

Both are covered hands-on in the capstone lab.

> 💡 **Practice:** Using the six categories above, write expectations for a
> `swiggy_orders` table with columns `order_id`, `restaurant_id`,
> `delivery_status`, and `order_amount`. You need at least one schema check,
> one completeness check, and one consistency check.

---

## Why Expectations Belong in a Suite, Not Scattered If-Statements

Picture the alternative: a pipeline script sprinkled with `if row['amount']
<= 0: raise ValueError(...)` in five different places, written by three
different engineers over two years. Nobody can look at one file and see every
rule that applies to `payments_raw`. Nobody can run "just the data quality
checks" without running the whole pipeline. And nothing stops one engineer's
rule from silently contradicting another's.

An **expectation suite** fixes this by giving every dataset one
version-controlled, reviewable file that says, in full, what "valid" means
for that data - the same discipline you already apply to schema migrations or
dbt models.

    payments_raw_suite
      |- transaction_id must exist, be unique, not null
      |- amount must be positive
      |- payment_status must be in {success, failed, pending, refunded}
      |- row count must not collapse below 1,000,000

> 📌 **Remember:** Think of an expectation suite as the validation layer of a
> lightweight data contract - it documents and tests what a dataset is
> expected to look like. A full data contract can also define ownership,
> SLAs, versioning, and producer/consumer agreements; an expectation suite is
> the testable subset of that idea, not the whole thing.

Don't over-invest here: a full data contracts platform (schema registries,
cross-team contract negotiation, breaking-change enforcement) is a much
bigger topic than this module covers. An expectation suite is the practical,
engineering-level version of that idea, scoped to validation you actually run.

---

## Checkpoints - Running Validation as Part of a Real Pipeline

An expectation suite by itself doesn't do anything until you run it against
real data. That's the checkpoint's job - it bundles a suite with a specific
batch of data and produces a result your pipeline can act on.

    Extract
       |
       v
    Validate raw data      <- checkpoint #1
       |
       v
    Transform
       |
       v
    Validate transformed   <- checkpoint #2
       |
       v
    Load trusted data

```python
## a validation definition pairs a suite with a specific batch of data
validation_definition = context.validation_definitions.add(
    gx.core.validation_definition.ValidationDefinition(
        name="payments_raw_validation",
        data=batch_definition,
        suite=suite,
    )
)

## the checkpoint runs the validation and gives you a pass/fail result
checkpoint = context.checkpoints.add(
    gx.checkpoint.checkpoint.Checkpoint(
        name="payments_raw_checkpoint",
        validation_definitions=[validation_definition],
    )
)

result = checkpoint.run()

if result.success:
    print("Validation passed - safe to proceed")
else:
    print("Validation failed - inspect result.run_results for details")
```

> **Note:** `result.success` is a single boolean covering the whole suite.
> For per-expectation detail - which specific rule failed and on how many
> rows - you inspect `result.run_results`, which is exactly what you'll do in
> the troubleshooting scenario later in this module.

Notice that validating raw data and validating transformed data are two
separate checkpoints with two separate suites. Raw data validation catches
problems at the source. Transformed data validation catches problems your own
transformation logic introduced - a join that unexpectedly duplicated rows,
an aggregation that produced a negative total. Skipping the second one means
your own code becomes an unvalidated data quality risk.

### Concept check

* What's the difference between a validation definition and a checkpoint in
  this API?
* Why validate both raw and transformed data instead of just one or the
  other?

---

## Validation Result vs Enforcement Policy

It's tempting to think an expectation like `ExpectColumnValuesToBeInSet`
somehow "knows" whether its failure should be critical or just a warning. It
doesn't. GX's job stops at telling you whether a rule passed or failed. What
your pipeline does with that result - stop everything, quarantine some rows,
log a warning and continue - is a decision you make in your orchestration
code, not something the expectation itself carries.

    Expectation
        |
        v
    Validation result (pass/fail, from GX)
        |
        v
    Severity policy (decided by YOUR pipeline code)
        |
        +---- CRITICAL   -> fail the pipeline
        |
        +---- WARNING    -> alert, continue
        |
        +---- QUARANTINE -> separate invalid rows, load the rest

A practical way to implement this: tag expectations with metadata your
pipeline code checks after the run, rather than hardcoding severity into the
checkpoint call itself.

```python
suite.add_expectation(
    gx.expectations.ExpectColumnValuesToBeUnique(column="transaction_id"),
    meta={"severity": "critical"},
)
suite.add_expectation(
    gx.expectations.ExpectColumnValuesToBeBetween(
        column="amount", min_value=1, max_value=500000
    ),
    meta={"severity": "warning"},
)

result = checkpoint.run()

## walk each individual expectation result and apply YOUR severity policy -
## GX only tells you pass/fail, not what that failure should mean to you
for expectation_result in result.run_results[list(result.run_results.keys())[0]]["validation_result"]["results"]:
    if not expectation_result["success"]:
        severity = expectation_result["expectation_config"]["meta"].get("severity", "warning")
        if severity == "critical":
            raise ValueError(f"CRITICAL expectation failed: {expectation_result['expectation_config']['type']}")
        else:
            print(f"WARNING - non-critical expectation failed: {expectation_result['expectation_config']['type']}")
```

> 📌 **Remember:** GX answers "did this rule pass?" Your pipeline code
> answers "what should happen now that it didn't?" Keep these two
> responsibilities separate in your head, and in your code - it's what lets
> the same suite support both critical rules and warnings without needing
> two different tools.

The quarantine pattern from earlier works the same way - GX identifies which
specific rows failed an expectation, but writing those rows to a separate
`quarantine` table or prefix is pipeline logic you implement yourself, using
the row-level detail available in `result.run_results`. A checkpoint doesn't
automatically move bad rows anywhere; it tells you which ones failed and lets
your code decide where they go.

    Raw batch
       |
       v
    Validation (which rows failed which expectations)
       |
       +------------------+
       |                  |
    Valid rows         Invalid rows
       |                  |
       v                  v
    Trusted table      Quarantine table

Both destination tables are written by your own pipeline code, using the
row-level pass/fail detail GX gives you - not by GX itself.

---

## Great Expectations Inside an Airflow DAG

As covered in the Airflow module, a DAG is a graph of tasks with
dependencies. Data quality checks are just another task in that graph - one
whose job is to gate what happens next. There are two common ways to
implement that gate, and it's worth being explicit about which one a given
piece of code is doing.

**Design A - fail-fast.** The validation task raises an exception on
failure, which Airflow marks as a task failure. Downstream tasks that depend
on it are skipped, and a separate failure callback or alerting task handles
notification. This is the simpler default and what the code example below
implements:

    extract_orders
          |
          v
    validate_orders
          |
       (fails)
          |
          v
    on_failure_callback -> alert

```python
from airflow.decorators import task

@task
def validate_orders():
    context = gx.get_context()
    checkpoint = context.checkpoints.get("orders_raw_checkpoint")
    result = checkpoint.run()
    if not result.success:
        raise ValueError("orders_raw_checkpoint failed - see Data Docs for detail")
    return result.success
```

> **Note:** Raising an exception is what makes Airflow mark `validate_orders`
> as a failed task. `transform`, downstream of it, is automatically skipped
> because its upstream dependency failed - Airflow's ordinary failure
> propagation, the same mechanism you'd rely on for any other task. Whether
> `alert_team` runs depends on how you've wired it - typically via an
> `on_failure_callback` on `validate_orders`, or as a separate task with
> trigger rule `TriggerRule.ONE_FAILED`.

**Design B - explicit branching.** If you want a single task to actively
choose between two different downstream paths - not just fail one branch and
skip it - Airflow's `BranchPythonOperator` or `@task.branch` decorator
returns the task ID to run next:

    extract_orders
          |
          v
    branch_on_quality
       /            \
    transform      alert_team

This is more code, but it's the right tool when "PASS" and "FAIL" both need
to actively run something, rather than one side simply not running. The
example above uses Design A because a validation failure that should stop a
pipeline is exactly the situation task failure already models correctly -
reach for Design B when you need the failure branch to actively do
something more elaborate than an alert.

> 🔴 **Common Mistake:** Applying the same `retries=3` policy to a data
> quality task that you'd apply to an API extraction task. A network timeout
> is transient - retrying often fixes it. A column containing invalid values
> because of a bad source deploy is not transient - retrying the same
> validation five times against the same bad data wastes time and delays the
> alert that would actually get it fixed. Set data quality tasks to fail fast
> with zero or one retry, and route the failure straight to an alert.

The alert itself matters as much as the failure. "validate_orders failed"
tells an on-call engineer nothing at 3 AM. "validate_orders failed:
`transaction_id` uniqueness check failed on 340 rows, `payment_status` set
check failed on 12 rows, checkpoint run at 2026-08-16 03:00 UTC" tells them
exactly where to start looking.

> 💡 **Practice:** Sketch (in words, not code) what your alert message should
> contain if `validate_orders` fails specifically because `payment_status`
> now includes a value your suite doesn't recognize.

---

## Great Expectations vs dbt Tests

You already know dbt tests from the Analytics Engineering module - `not_null`,
`unique`, `accepted_values`, `relationships`, running inside `dbt build`.
Great Expectations can express similar rules. So which one do you actually
reach for?

> 📌 **Engineering Decision:** Don't treat these as competitors - treat them
> as covering different stages of the pipeline. Use **Great Expectations**
> for anything before or outside the warehouse: raw files landing in S3,
> API responses, Python-native pipelines, Spark DataFrames, anything you need
> to validate before it even reaches a place dbt can query it. Use **dbt
> tests** for anything already modeled in the warehouse: schema tests on
> marts, `relationships` tests between fact and dimension tables, business
> logic expressed as SQL. If a check can be written as one line in a
> `schema.yml` file and the data's already in the warehouse, dbt is simpler
> and keeps the rule next to the model it protects. If the data doesn't exist
> in the warehouse yet, or you need a Python-native check, GX is the tool
> that can actually reach it.

| Situation | Reach for |
|:---|:---|
| Validating a raw CSV or API response before load | Great Expectations |
| Validating a Spark DataFrame mid-pipeline | Great Expectations |
| Schema/not-null/unique checks on a warehouse model | dbt tests |
| `relationships` test between fact and dimension tables | dbt tests |
| Business rule requiring custom Python logic | Great Expectations |
| Quick check colocated with a dbt model definition | dbt tests |

> 💡 **Practice:** For each of these, decide dbt tests or Great Expectations:
> (1) validating a nightly S3 CSV drop before it's loaded anywhere, (2)
> checking that every `order_id` in `fct_orders` has a matching row in
> `dim_customers`, (3) checking a Spark DataFrame's schema mid-transformation.

---

## Custom Business-Specific Rules

The generic checks so far - not null, unique, in a set - catch a lot. The
checks that actually prevent real incidents usually come from someone who
understands the business, not from a generic rule library.

* A UPI transaction cannot be marked `"success"` if `settlement_amount` is
  zero.
* A Swiggy order marked `"delivered"` must have a non-null delivery
  timestamp.
* A Razorpay-style payment cannot have both `payment_status = "success"` and a
  populated `failure_reason` at the same time.
* Daily revenue cannot drop by more than 30% day-over-day without triggering
  an alert - a legitimate business event, but one a human should confirm.

> **Note:** This particular rule spans two columns, and checking it means
> querying the data directly rather than validating one column at a time. If
> your `payments_raw_suite` above is running against a pandas DataFrame, a
> SQL-backed expectation like this one needs a SQL data source instead - for
> example, the same table already loaded into Postgres or your warehouse.
> Don't silently mix engines mid-suite; either keep this rule in a separate
> suite that targets the SQL-backed copy of the data, or express the same
> check in pandas terms (`((df["payment_status"] == "success") &
> (df["settlement_amount"] == 0)).sum() == 0`) if you want to stay in the
> DataFrame you already have.

```python
## example assumes payments_raw already exists as a table your GX SQL
## data source can query - not the same pandas DataFrame used earlier
sql_data_source = context.data_sources.add_postgres(
    name="payments_sql_source", connection_string="postgresql://..."
)

suite.add_expectation(
    gx.expectations.ExpectQueryResultsToBeEqualToExpected(
        query="""
            SELECT COUNT(*) AS bad_rows
            FROM payments_raw
            WHERE payment_status = 'success' AND settlement_amount = 0
        """,
        expected_result=0,
    )
)
```

> **Note:** Generic expectations validate one column against a rule.
> Business rules often span multiple columns or encode something only a
> domain expert would know - that's usually your signal to reach for a
> SQL-backed or custom expectation instead of forcing it into a single
> built-in one.

> 📌 **Remember:** The highest-value data quality checks in a real company
> rarely come from a library's default rule set. They come from asking
> "what combination of values would mean something already went wrong?" and
> encoding the answer.

---

## Troubleshooting Scenario: The Pipeline That Said SUCCESS

A Flipkart-style daily orders pipeline normally processes 2 million rows.
This morning:

* Only 200,000 rows arrived.
* `transaction_id` duplicates jumped from near-zero to 4% of rows.
* A new `payment_status` value, `"reversed"`, appears for the first time -
  never seen before, not in your expectation suite's allowed set.
* The Airflow DAG shows every task green. SUCCESS.

Work through this before reading the analysis below:

1. Which specific expectations, if they existed, would have caught each of
   the three problems?
2. Which of these three should block the pipeline outright, and which could
   be a warning?
3. Where should the invalid rows go while the source issue gets fixed?
4. What should the alert actually say?
5. Once the source system is fixed, how do you safely rerun this pipeline
   without double-loading the rows that already made it through?

**Walking through it:**

The row-count collapse is caught by `ExpectTableRowCountToBeBetween` with a
sensible `min_value` - 200,000 against an expected ~2,000,000 is an obvious,
severe anomaly, and this should **block** the pipeline. Loading 10% of a
day's orders as if it were a complete day would corrupt every downstream
revenue and inventory calculation.

The duplicate `transaction_id` spike is caught by
`ExpectColumnValuesToBeUnique`. This should also **block** - a payments table
where a transaction can silently appear twice is not safe to build anything
on top of, financial or otherwise.

The new `"reversed"` status is caught by `ExpectColumnValuesToBeInSet`
failing. This one is more of a judgment call - a new payment status might be
a legitimate new business state or might be a source bug. Reasonable default:
treat it as a **warning** the first time (don't lose the whole day's data
over one new enum value), route those specific rows to quarantine, and
require someone to explicitly decide whether `"reversed"` should be added to
the known set or is itself a bug.

The alert should name the specific checkpoint, the specific expectations that
failed, the affected row counts, and a link to the Data Docs report - not
just "orders pipeline failed." And critically: this is not a retry-and-hope
situation. As covered above, retrying a task against a source that is still
producing 200,000 rows just wastes time. The fix is upstream, and the safe
rerun depends on your load pattern - if the pipeline uses an idempotent,
date-partitioned load (as covered in the Airflow/Python modules), rerunning
for that date after the source is fixed simply overwrites the bad partition
rather than duplicating it.

> 🔴 **Common Mistake:** Treating a data quality failure as a task to retry
> rather than a signal to investigate. Retries exist for transient
> infrastructure problems - a flaky API, a momentary network blip. A dataset
> that violates your expectations will violate them again on retry unless
> the underlying source data changes. Fail fast and alert instead.

---

## Data Quality Monitoring Over Time

A single pass or fail is a snapshot. The more useful signal is the trend -
watching whether validation health is degrading before it becomes an
incident. Track over time:

* Validation pass rate per checkpoint
* Which specific expectations fail most often
* Null percentage per critical column
* Duplicate percentage on your primary key
* Day-over-day row count changes
* Freshness delay (how late did data actually arrive, relative to SLA)

A team that only looks at pass/fail on the day something breaks is always
reacting. A team tracking null percentage on `merchant_id` week over week
catches a slow creep from 0.5% to 8% long before it becomes a 40% null crisis.

Keep this practical: this is about a few tracked metrics feeding a simple
dashboard or a scheduled report, not a full observability platform build -
that's a much larger topic than this module covers.

---

## How This Connects to the Rest of the Roadmap

* **Python** - the custom validation logic and SQL-backed expectations you
  write here are ordinary Python, using the same skills from the Python
  module.
* **SQL** - null checks, duplicate checks, and reconciliation queries are the
  same SQL validation patterns from the SQL module, now wrapped in GX's
  structure.
* **Data modeling** - a `NOT NULL` or `UNIQUE` constraint at the database
  level is enforcement; an expectation suite is validation that can run
  before data even reaches a table with those constraints.
* **Airflow** - checkpoints become tasks and gates in the DAGs you already
  know how to build.
* **dbt** - dbt tests and GX suites divide the pipeline between them, as
  covered in the Engineering Decision above.
* **Spark** - GX validates Spark DataFrames using the same suite and
  checkpoint pattern shown here, just pointed at a different execution
  engine.
* **Lakehouse** - schema enforcement in Delta Lake or Iceberg is one layer of
  defense; GX expectation suites are a complementary, more expressive layer
  on top.
* **Kafka/Flink** - streaming data can be validated in micro-batches using
  the same suite-and-checkpoint pattern, checking each batch as it lands.

---

## Hands-On Lab: Razorpay-Style Payments Quality Pipeline

**Prerequisites:** Python environment from the Python module, `pip install
great_expectations`, and a sample CSV of payment transactions (columns:
`transaction_id`, `merchant_id`, `amount`, `settlement_amount`,
`payment_status`, `created_at`).

Set up the project with this structure before writing any code - it keeps
expectations, validation logic, and orchestration cleanly separated, the
same way you'd organize a real pipeline repo:

    data-quality-project/
    |-- data/
    |   `-- payments.csv
    |-- expectations/
    |   `-- payments_raw.py
    |-- validation/
    |   `-- validate_payments.py
    |-- dags/
    |   `-- payments_quality_dag.py
    |-- output/
    |   |-- validation_results/
    |   `-- data_docs/
    `-- requirements.txt

### Stage 1 - Baseline: validate clean data

1. Confirm your installed version and pin it in `requirements.txt`:

```bash
## confirm the library is installed and check the version you're on
pip show great_expectations
```

2. In `expectations/payments_raw.py`, load the sample payments CSV into a
pandas DataFrame, create a GX data source pointed at it, and build an
expectation suite named `payments_raw_suite` covering: schema existence for
`transaction_id`, uniqueness of `transaction_id`, non-null `merchant_id` and
`amount`, `amount` between 1 and 500000, and `payment_status` restricted to a
known set of five values.

3. In `validation/validate_payments.py`, create a validation definition and
checkpoint, then run it against the clean sample data. Confirm the checkpoint
reports `success: True`.

### Stage 2 - Controlled corruption

4. Deliberately corrupt a copy of the sample CSV: duplicate five
`transaction_id` values, set ten `amount` values to zero, introduce one new
`payment_status` value not in your suite's set, and drop the row count by
80% relative to the clean file. Rerun the checkpoint against this corrupted
copy.

Expected output: `result.success` is `False`, and inspecting
`result.run_results` shows exactly which expectations failed and on how many
rows.

5. Add the row-count expectation (`ExpectTableRowCountToBeBetween`) and the
custom business rule from earlier in this module - `payment_status =
"success"` and `settlement_amount = 0` should never co-occur - and confirm
both correctly flag the corrupted data.

### Stage 3 - Assign a severity policy

6. Using the `meta={"severity": ...}` pattern from the Validation Result vs
Enforcement Policy section, tag each expectation in your suite as
`critical`, `warning`, or `quarantine`. At minimum: uniqueness and row-count
failures are `critical`; a new, unrecognized `payment_status` value is
`quarantine`; a smaller `amount` range violation on a handful of rows is
`warning`.

### Stage 4 - Pipeline integration

7. In `dags/payments_quality_dag.py`, wire the checkpoint into a minimal
Airflow DAG using Design A (fail-fast) from this module: `extract` ->
`validate_payments` -> `transform` (skipped on failure) -> `alert_team` (runs
via `on_failure_callback`). Trigger a run against the corrupted data and
confirm the DAG correctly skips `transform` and runs `alert_team`.

8. Implement the quarantine split for rows tagged with `quarantine`
severity: write valid rows to a `trusted_payments` output and rows that only
fail `quarantine`-tagged expectations to a `quarantine_payments` output,
rather than blocking the whole batch on those specific failures.

### Stage 5 - Recovery

9. Fix your corrupted CSV (restore it to the clean version) and rerun the
pipeline for the same date. Confirm the rerun is idempotent - rerunning
against the same date doesn't create duplicate rows in `trusted_payments`,
using the partition-overwrite or upsert pattern from the Airflow module.

### Stage 6 - Observability

10. Generate and open the Data Docs HTML report for your latest checkpoint
run and confirm you can identify, from the report alone, which expectations
failed and why.

11. Write a short script that reads your last five checkpoint run results
and prints validation pass rate, null percentage on `merchant_id`, and
duplicate percentage on `transaction_id` - the same trend metrics from the
Data Quality Monitoring section, applied to your own lab data.

You are done when you can point to a failed validation run, explain from the
Data Docs report exactly which rule caught which problem, show which of your
failures blocked the pipeline versus which were quarantined, and confirm a
rerun after fixing the source data does not duplicate any trusted rows.

---

## Quick Reference

| Term / Concept | What it means |
|:---|:---|
| Expectation | A single rule about a dataset |
| Expectation Suite | A named, reusable, version-controlled set of expectations |
| Validation Definition | Pairs a suite with a specific batch of data |
| Checkpoint | Runs a validation definition and returns a pass/fail result |
| Data Docs | Auto-generated HTML report of validation results |
| Severity policy | Your pipeline's decision (critical/warning/quarantine), not GX's |
| Critical vs warning rule | Blocks the pipeline vs alerts but continues |
| Quarantine pattern | Route invalid rows aside; load the rest - implemented in your pipeline, not automatic |
| Referential integrity check | Anti-join query confirming foreign keys exist on the other side |
| Freshness check | `MAX(event_time) >= now - SLA` |
| GX vs dbt tests | GX for pre-warehouse/raw/Python data; dbt for warehouse models |

## Common Mistakes

Retrying a failed data validation task multiple times even though the source
file genuinely contains invalid values. Retries solve transient infrastructure
failures, not deterministic bad data - the same bad rows will fail the same
check every time. Fail the task immediately, quarantine or block as
appropriate, and alert the data owner instead of burning retry budget.

Checking only for null values and assuming a dataset is otherwise valid. A
column can have zero nulls and still be full of duplicates, out-of-range
values, or stale records from three days ago. Cover completeness,
uniqueness, validity, and freshness as separate, deliberate checks rather
than treating "no nulls" as "clean."

Writing one giant expectation suite that mixes raw source validation with
business logic validation with warehouse-model checks. This makes it
impossible to tell at a glance what layer failed. Keep raw-data suites
separate from transformed-data suites, and let dbt tests own warehouse-model
checks rather than duplicating them inside GX.

Treating every failed expectation as equally severe and blocking the whole
pipeline on any single failure. A 0.01% out-of-range rate on a non-critical
column does not deserve the same response as a broken primary key. Decide in
advance which expectations are critical and which are warnings, and route
accordingly.

Validating only the raw extracted data and skipping validation on the
transformed output. A join, a groupby, or an aggregation you wrote can
introduce duplicates or bad values just as easily as a messy source system
can - transformation logic is a data quality risk too, and it needs its own
checkpoint.

Assuming Great Expectations is meant to replace dbt tests entirely, or vice
versa, and trying to force one tool to cover the whole pipeline. This leads
to either awkward SQL-only validation of raw files, or Python-heavy checks
duplicated as dbt tests. Split responsibility by pipeline stage instead, as
covered in the Engineering Decision section.

Assuming an expectation itself knows whether its failure is critical or just
a warning. `ExpectColumnValuesToBeInSet` and every other expectation only
report pass or fail - severity is a policy your pipeline code applies
afterward, typically via `meta` tags checked against `result.run_results`.
Without that explicit mapping, every failure ends up treated the same way by
default, usually as either "ignore everything" or "block on everything."

Expecting a checkpoint to automatically route failing rows into a quarantine
table. GX identifies which rows failed which expectations - it does not move
data anywhere on its own. Quarantine is pipeline logic you write yourself,
using the row-level detail in the validation result to split valid and
invalid rows into separate outputs.

