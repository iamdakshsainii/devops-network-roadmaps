---
title: "Apache Spark for Batch Processing"
slug: "apache-spark-batch"
tags: "SPARK,PYSPARK,DISTRIBUTED-COMPUTING,BIG-DATA,BATCH-PROCESSING"
description: "Learn distributed batch processing with PySpark - DataFrames, partitions, shuffles, joins, and the optimisations that separate a slow Spark job from a fast one."
primaryKeyword: "apache spark batch processing"
---

## Understanding Why Spark Exists

A pipeline at a company like Flipkart needs to process hundreds of gigabytes
of yesterday's transaction logs. On a single machine, that workload can take
longer than the available processing window allows, or simply exceed the
memory available to a tool like pandas. Spark addresses this by splitting
the data into partitions and processing those partitions across many
machines at the same time, instead of one machine working through
everything sequentially.

That difference is not a smarter algorithm. It is **distributed
computing** - splitting data across many machines and processing the pieces
in parallel. **Apache Spark** is the tool most data engineers reach for to
do this kind of large-scale batch processing.

> **Note:** The exact speedup from adding more machines is not a clean,
> predictable ratio. It depends heavily on the workload, how the data is
> laid out, how much shuffling between machines the job requires, network
> bandwidth, and cluster configuration. Distributed computing buys you real
> headroom on large workloads, but "add more machines, get proportionally
> faster" is a simplification worth unlearning early.

> 📌 **Remember:** Spark is not a long-term system of record. It reads
> persistent data from systems like S3, HDFS, or a warehouse, processes it
> across a cluster, and can temporarily hold intermediate or cached data in
> executor memory or on local disk along the way - but the durable copy of
> your data still lives in whatever system you read from and eventually
> write results back to.

### What Spark is not

* Not a place to store data permanently - any data it holds in memory or on
  local disk during a job is temporary, not a durable copy
* Not a replacement for a database - it does not serve low-latency point
  lookups
* Not always the right tool - a workload that runs comfortably on one
  machine rarely needs a cluster

> 📌 **Engineering Decision:** Reach for Spark once the *workload* - not
> just the raw file size - genuinely benefits from distributed execution.
> Warning signs: the data does not comfortably fit in memory on one machine,
> a job takes hours instead of minutes and needs to run inside a tighter
> window, a transformation is expensive enough that parallelism meaningfully
> helps, or the data already lives on a distributed platform your pipeline
> reads from anyway. A junior engineer's instinct is often "this file is big,
> let's use Spark." The senior engineer's question is "does this workload
> actually not fit on one machine anymore?" A 100GB Parquet scan can be
> trivial for a single-node engine like DuckDB or a cloud warehouse; a 5GB
> job with several expensive joins can strain a laptop. Size alone is a weak
> signal - most data engineering workloads in a typical company never
> genuinely need a cluster, and pandas or plain SQL in the warehouse stays
> the better choice.

> 💡 **Practice:** Think of a dataset you have worked with recently, or one
> from an earlier module in this roadmap. Would it comfortably fit in memory
> on a single laptop, and would its transformations run quickly there? If
> yes to both, Spark would be the wrong tool for it - keep that instinct in
> mind as you read the rest of this module.

**Concept check:** A teammate wants to use Spark to process a 2GB CSV file
that easily fits in memory on their laptop. What would you tell them, and
why?

---

## Understanding Spark Architecture

Every Spark job runs across a small set of cooperating roles. Understanding
what each one does is what makes the rest of this module - partitions,
shuffles, the Spark UI - actually make sense, rather than feeling like
disconnected trivia.

    Driver
      |
      | (splits work, sends tasks)
      v
    Executor 1   Executor 2   Executor 3   ...
    (partition)  (partition)  (partition)

* **Driver** - the coordinator process. It runs your Spark application's
  `main` code, builds an execution plan, and hands out work to executors.
  There is exactly one driver per Spark application.
* **Executors** - the worker processes that actually process data, one
  partition at a time, in parallel across the cluster.
* **Cluster Manager** - the system responsible for allocating machines and
  resources to a Spark application (Spark's own Standalone manager, YARN, or
  Kubernetes). This module treats the cluster manager as infrastructure you
  configure once, not something you interact with directly in day-to-day
  PySpark code.

### Jobs, stages, and tasks - how Spark breaks down work

Spark does not execute your code line by line the way a Python script does.
It builds a plan first.

* **Job** - triggered by an action (like writing output or calling
  `.count()`); one job can contain many stages
* **Stage** - a group of work that can run without moving data between
  machines; a new stage begins whenever data has to be shuffled (see below)
* **Task** - the smallest unit of work - one stage's computation applied to
  one partition, run on one executor

    Job
     |
     +-- Stage 1 (read + filter, no shuffle needed)
     |     +-- Task (partition 1)
     |     +-- Task (partition 2)
     |     +-- Task (partition 3)
     |
     +-- Stage 2 (after a shuffle, e.g. a groupBy)
           +-- Task (partition 1)
           +-- Task (partition 2)

> **Note:** A "stage boundary" is not an arbitrary label - it exists
> specifically because moving data between machines (a shuffle) is expensive
> and requires the previous stage's output to be fully ready first. Reading
> the Spark UI later in this module means reading this exact
> job -> stage -> task breakdown to find out where time is actually going.

**Concept check:** In one sentence, what triggers a new Spark stage?

---

## PySpark DataFrames - the Main API

**PySpark** is Spark's Python API, and DataFrames are the primary way data
engineers interact with it - a table-like structure similar in spirit to a
pandas DataFrame, except its rows are split across partitions and processed
by multiple executors at once rather than living in the memory of a single
process.

### Creating a SparkSession

Every PySpark application starts by creating a **SparkSession** - the entry
point for reading data, running SQL, and building DataFrames.

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("flipkart_daily_orders")
    .getOrCreate()
)
```

> **Note:** `getOrCreate()` reuses an existing SparkSession if one is
> already running in this process, rather than creating a second one - this
> matters in interactive environments like notebooks, where re-running a
> cell should not spin up a duplicate session.

### Reading data

```python
# Reading with an explicit schema avoids an expensive full-file scan
# that Spark would otherwise perform just to infer column types
from pyspark.sql.types import StructType, StructField, StringType, DoubleType, TimestampType

orders_schema = StructType([
    StructField("order_id", StringType(), nullable=False),
    StructField("customer_id", StringType(), nullable=False),
    StructField("amount_inr", DoubleType(), nullable=True),
    StructField("order_ts", TimestampType(), nullable=True),
])

orders_df = (
    spark.read
    .schema(orders_schema)
    .parquet("s3a://flipkart-lake/raw/orders/")
)
```

> 🔴 **Common Mistake:** Relying on schema inference for a recurring
> production pipeline. Schema inference behavior and cost vary by source and
> format, but for CSV and JSON in particular, `inferSchema=True` typically
> forces Spark to scan some or all of the file just to guess column types
> before real work starts. For any pipeline where you already know the
> shape of the data - which, for a recurring job, you almost always do -
> define the schema explicitly, as shown above.

### Transformations

```python
from pyspark.sql import functions as F

# select - keep only the columns you need
trimmed = orders_df.select("order_id", "customer_id", "amount_inr", "order_ts")

# filter - keep only rows matching a condition
high_value = trimmed.filter(F.col("amount_inr") > 500)

# withColumn - add or replace a column
with_flag = high_value.withColumn(
    "is_premium_order", F.col("amount_inr") > 5000
)

# drop / rename
cleaned = with_flag.drop("order_ts").withColumnRenamed("amount_inr", "amount")
```

### Aggregations

```python
# groupBy + agg - total and average order value per customer
customer_summary = (
    orders_df
    .groupBy("customer_id")
    .agg(
        F.sum("amount_inr").alias("total_spent"),
        F.avg("amount_inr").alias("avg_order_value"),
        F.count("order_id").alias("order_count"),
    )
)
```

### Joins

```python
# Joining the orders fact data to a customer dimension - the same
# star-schema concept from the Data Modeling module, now at scale
enriched = orders_df.join(
    customers_df,
    on="customer_id",
    how="left",
)
```

> 📌 **Remember:** Joins are usually the single most expensive operation in
> a Spark job, because matching rows across two DataFrames typically
> requires moving data between executors so that rows with the same join
> key land on the same machine. The Understanding Shuffles section below
> explains exactly why, and the Optimisation section shows the main
> technique for avoiding that cost when one side of the join is small.

### Writing data

```python
(
    enriched
    .write
    .mode("overwrite")
    .partitionBy("order_date")
    .parquet("s3a://flipkart-lake/curated/orders_enriched/")
)
```

> 💡 **Practice:** Using the `orders_df` schema shown above, write a PySpark
> transformation that filters for orders placed in the last 30 days, adds a
> column classifying each order as `"small"` (under Rs 500), `"medium"`
> (Rs 500-5000), or `"large"` (over Rs 5000) using `F.when()`, and groups by
> that classification to count orders in each bucket.

**Concept check:** Why is `.join()` typically more expensive than
`.filter()` or `.withColumn()` in a Spark job?

---

## Understanding Spark Internals - What Makes Jobs Fast or Slow

This is where Spark stops being "pandas but distributed" and starts
requiring a different mental model. A handful of ideas explain almost every
performance problem you will encounter: partitions, shuffling, lazy
evaluation, the query plan underneath your code, and how to actually see
what your job is doing.

### Partitions - the unit of parallelism

A **partition** is a chunk of a DataFrame's rows, and it is the smallest
unit of work Spark assigns to an executor. If a DataFrame has 200
partitions and your cluster has 20 executor cores, Spark can process 20
partitions at a time, cycling through the remaining 180 as cores free up.

    DataFrame (600 million rows)
       |
       +-- Partition 1  (3M rows) --> Executor core
       +-- Partition 2  (3M rows) --> Executor core
       +-- Partition 3  (3M rows) --> Executor core
       ...
       +-- Partition 200 (3M rows) --> Executor core

Too few partitions means some executor cores sit idle with nothing to do,
wasting cluster capacity you are paying for. Too many tiny partitions means
Spark spends more time scheduling and coordinating tasks than actually
processing data. Neither extreme is efficient - the right partition count
generally scales with how much data you have and how many cores are
available to process it.

### Shuffling - the most expensive operation

A **shuffle** is Spark physically moving data between executors across the
network, so that rows sharing the same key end up on the same machine. It
happens whenever an operation needs data grouped or matched in a way the
current partitioning does not already provide - most commonly `groupBy`,
`join`, and `orderBy`.

    Before shuffle (data partitioned arbitrarily):
    Executor A: [cust_1, cust_5, cust_1, cust_9]
    Executor B: [cust_1, cust_2, cust_5, cust_9]

    After shuffle (data repartitioned by customer_id):
    Executor A: [cust_1, cust_1, cust_1]
    Executor B: [cust_2]
    Executor C: [cust_5, cust_5]
    Executor D: [cust_9, cust_9]

Shuffles are expensive because they involve writing intermediate data to
disk, transferring it over the network, and reading it back in on the
receiving executor - all before the actual `groupBy` or `join` computation
can even begin. A job that looks simple in code can still be slow if it
triggers a large shuffle.

> 🔴 **Common Mistake:** Assuming that because a `groupBy` or `join` is
> "just one line of code," it is cheap to run. The line of code is short;
> the shuffle it triggers underneath can move hundreds of gigabytes across a
> cluster network. Always ask what shuffle a transformation will cause, not
> just how many characters it took to write.

### Lazy evaluation

Spark does not execute a transformation the moment you write it. `.filter()`,
`.select()`, `.groupBy()`, and `.join()` all just build up a plan - nothing
actually runs until an **action** is called, such as `.write()`, `.count()`,
or `.show()`.

```python
# Nothing has executed yet after these three lines - Spark has only
# recorded the plan
filtered = orders_df.filter(F.col("amount_inr") > 500)
joined = filtered.join(customers_df, on="customer_id")
aggregated = joined.groupBy("city").agg(F.sum("amount_inr"))

# THIS line triggers everything above to actually run
aggregated.write.parquet("s3a://flipkart-lake/curated/city_revenue/")
```

> **Note:** Lazy evaluation exists so Spark can look at the *entire* chain
> of transformations before running any of them, and optimise the whole
> plan at once - for example, pushing a filter earlier so less data is
> shuffled later. This is also why a typo in a transformation sometimes only
> surfaces as an error when you finally call `.write()` or `.show()`, not
> when you wrote the line that actually contains the mistake. The next
> section shows exactly what Spark does with that recorded plan before any
> data actually moves.

### Catalyst, physical plans, and why `explain()` matters

Between "you wrote a chain of transformations" and "tasks are actually
running on executors," Spark passes your plan through an optimiser called
**Catalyst**, and its output through an execution engine called
**Tungsten**. You do not need to understand their internals to use Spark
well, but knowing this step exists - and how to look inside it - is what
separates guessing at optimisations from actually diagnosing a slow job.

    Your DataFrame code
           |
           v
      Logical plan        (what computation should happen)
           |
           v
    Catalyst optimizer     (rewrites the plan - e.g. pushes filters earlier)
           |
           v
      Physical plan        (how Spark will actually execute it)
           |
           v
    Stages and tasks       (what you see in the Spark UI)

`.explain()` shows you that physical plan directly, in plain text:

```python
enriched = orders_df.join(customers_df, on="customer_id", how="left")
enriched.explain(mode="formatted")
```

Reading the output tells you things the Spark UI alone does not make
obvious - most usefully, which join strategy Spark actually chose:

* `BroadcastHashJoin` - Spark decided one side was small enough to
  broadcast, no shuffle needed for that join
* `SortMergeJoin` - both sides are being shuffled and sorted to match keys,
  the more expensive default for large-to-large joins
* `Exchange` - this line in the plan is a shuffle boundary

> 💡 **Tip:** When a join feels slower than expected, running `.explain()`
> before touching the Spark UI takes seconds and often tells you immediately
> whether Spark chose a `SortMergeJoin` when you expected a broadcast - which
> points straight at the fix from the Optimisation section below, before you
> spend time digging through stage metrics.

The practical debugging workflow this unlocks: check the Spark UI for which
stage is slow, check that stage's shuffle bytes to confirm data movement is
the problem, then run `.explain()` to see what physical strategy Spark
picked and why - before deciding on a fix.

### The Spark UI - reading what actually happened

The Spark UI shows the real job -> stage -> task breakdown introduced
earlier, with timing and data volume for each stage. The two numbers worth
learning to read first: **stage duration** (which stage is actually slow)
and **shuffle read/write bytes** (how much data a stage moved across the
network). A stage with a long duration and large shuffle bytes is almost
always a `groupBy` or `join` that needs the optimisation techniques in the
next section - or, as covered next, a sign of skewed data rather than a
missing optimisation at all.

**Concept check:** You write five chained `.filter()` and `.withColumn()`
calls followed by `.write()`. At what point does Spark actually start
processing data?

---

## Data Skew - When One Partition Holds Everyone Else Back

Distributed processing is only fast when the work is reasonably balanced
across partitions. You can apply every optimisation in this module
correctly and still watch a job crawl, because of a different problem:
**skew** - one partition holding far more data than the others.

    Task 1:  2 seconds
    Task 2:  3 seconds
    Task 3:  2 seconds
    Task 4:  47 minutes   <- everyone else is waiting on this one

A stage does not finish until its slowest task finishes. If 199 tasks
process a normal slice of data in seconds each, but one task lands with 40%
of the total rows because of a skewed key, the entire stage - and everything
downstream of it - waits for that single task.

Common causes: a join or groupBy key where one value is dramatically more
common than the rest - a `customer_id` of `"guest"` covering millions of
unpaired orders, or one wildly popular product or city dominating the
dataset while every other key has an ordinary volume.

> 📌 **Remember:** Adding more executors does not fix skew. If one partition
> holds most of the data, one executor still ends up doing most of the
> work, no matter how many idle executors are sitting around waiting for it
> to finish.

**Diagnosing skew:** in the Spark UI, look at task duration and input size
*within* a single stage - not just stage-level totals. A stage where most
tasks finish quickly but one or two run dramatically longer, or show a much
larger input size, is the signature of skew.

**Options, depending on the situation:**

* If the skewed side of a join is actually small enough overall, a
  broadcast join sidesteps the shuffle - and the skew - entirely.
* Repartitioning on a different, better-distributed key can spread the load
  more evenly, at the cost of another shuffle.
* **Adaptive Query Execution (AQE)**, covered next, can automatically split
  Spark's largest skewed partitions in supported situations, without you
  rewriting the query.
* For severely skewed joins that AQE doesn't fully resolve, **salting** -
  artificially splitting a hot key into several sub-keys to spread its rows
  across more partitions - is the advanced technique to reach for. It adds
  real complexity, so treat it as a last resort after the simpler options
  above, not a default.

---

## Adaptive Query Execution (AQE)

Everything covered so far - partition counts, join strategy, shuffle
behavior - is decided by Catalyst before the job runs, based on estimates.
**Adaptive Query Execution (AQE)** lets Spark revisit some of those
decisions *during* execution, using real statistics gathered from the data
it has already processed, rather than only the estimates it started with.

In supported situations, AQE can:

* adjust the number of shuffle partitions after seeing actual data volume,
  instead of using a fixed number decided in advance
* switch a join to a broadcast join at runtime if a table turns out to be
  smaller than expected
* automatically split some skewed partitions into smaller pieces, reducing
  the "one task takes 47 minutes" problem from the previous section

> **Note:** AQE is a genuinely useful safety net, not a substitute for
> understanding partitions, shuffles, joins, and physical plans. It smooths
> over some cases where Spark's initial estimates were wrong, but it does
> not turn a fundamentally bad transformation into a good one, and it will
> not rescue every skew scenario. Know it exists, know roughly what it can
> help with, and keep diagnosing with the Spark UI and `.explain()` as your
> primary tools - treat AQE as a second line of defense, not the first.

---

## Spark Optimisation

Once you can read a Spark UI and physical plan, and know that a shuffle or
skew is the likely bottleneck, these techniques are the standard toolkit for
actually fixing it.

### Broadcast joins - avoiding a shuffle entirely for small tables

If one side of a join is small enough that its serialized size fits
comfortably in memory on every executor (a dimension table with a few
thousand rows, for example), Spark can send a full copy of that small table
to every executor instead of shuffling both sides across the network to
match keys.

```python
from pyspark.sql.functions import broadcast

# customers_df is small (a dimension table) - broadcasting it avoids
# shuffling the much larger orders_df at all
enriched = orders_df.join(
    broadcast(customers_df),
    on="customer_id",
    how="left",
)
```

    Regular join (both sides shuffled):
    orders (500M rows)  --shuffle-->  matched by customer_id
    customers (5K rows) --shuffle-->

    Broadcast join (only the small side moves, once, to every executor):
    customers (5K rows) --broadcast (full copy to every executor)-->
    orders (500M rows)  --stays where it is, no shuffle-->

> 📌 **Engineering Decision:** Broadcast the smaller side of a join whenever
> its serialized size safely fits in executor memory - Spark also has a
> configurable size threshold for deciding this automatically, so don't
> treat any fixed number as a universal rule of thumb. In practice: inspect
> your executor memory configuration and the actual size of the candidate
> table, run `.explain()` to confirm Spark chose `BroadcastHashJoin`, and
> explicitly wrap the small side in `broadcast()` whenever you already know
> one side is a small dimension table, rather than relying on automatic
> detection to guess correctly every time.

### Repartitioning

* **`repartition(n)`** - shuffles data to create exactly `n` partitions,
  useful when you need to *increase* partition count or rebalance skewed
  partitions
* **`repartition(n, column)`** - shuffles data and redistributes it
  according to the specified column's values, which is what actually lets
  you fix an imbalance tied to a specific key - this still triggers a full
  shuffle, so it is a genuine cost, not a free rebalancing operation
* **`coalesce(n)`** - reduces partition count *without* a full shuffle by
  merging existing partitions, useful right before a write when you want
  fewer, larger output files

```python
# Increasing partitions for more parallelism before a heavy join,
# redistributed by customer_id - this triggers a shuffle
orders_df.repartition(200, "customer_id")

# Reducing partitions before writing, to avoid producing thousands
# of tiny output files - coalesce avoids the cost of a full shuffle
final_output.coalesce(10).write.parquet("s3a://flipkart-lake/curated/orders/")
```

> **Note:** `coalesce()` is worth reaching for once you've actually observed
> an excessive number of small output files and understand the parallelism
> tradeoff of merging them - it is not a number to apply by default. The
> right output file count and size depend on your total data volume, the
> number of upstream partitions, how the data will be queried downstream,
> and compression. Pick a starting point based on your actual data volume,
> then verify file sizes after writing rather than assuming any fixed number
> generalises across jobs.

### Caching

If a DataFrame is used more than once in a job - for example, feeding into
two separate downstream aggregations - Spark recomputes it from scratch each
time by default, because of lazy evaluation. **Caching** keeps a computed
DataFrame in memory (or spilled to disk if it does not fit) so later actions
reuse it instead of recomputing the entire chain.

```python
filtered_orders = orders_df.filter(F.col("amount_inr") > 0).cache()

# Both of these reuse the cached result instead of re-reading and
# re-filtering the raw data from scratch
by_city = filtered_orders.groupBy("city").agg(F.sum("amount_inr"))
by_customer = filtered_orders.groupBy("customer_id").agg(F.sum("amount_inr"))
```

> 💡 **Tip:** Only cache a DataFrame that is genuinely reused multiple times
> downstream. Caching something used exactly once adds memory pressure for
> no benefit, since Spark would only compute it once regardless.

### Predicate pushdown

When reading columnar formats like Parquet, filtering as early as possible
lets Spark skip reading data it does not need at the file level, rather than
reading everything and filtering afterward in memory.

```python
# Spark can push this filter down into the Parquet read itself,
# skipping entire files/row-groups that cannot match
recent_high_value = (
    spark.read.parquet("s3a://flipkart-lake/raw/orders/")
    .filter(F.col("order_date") >= "2026-08-01")
    .filter(F.col("amount_inr") > 5000)
)
```

### Avoiding UDFs

A Python **UDF** (user-defined function) forces Spark to move data out of
its optimised JVM execution engine, into a separate Python process, row by
row, and back again - which defeats most of Spark's internal optimisation.

```python
# SLOWER - a Python UDF processes row by row across a JVM-Python boundary
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

@udf(returnType=StringType())
def classify_order(amount):
    return "large" if amount > 5000 else "small"

df.withColumn("size_class", classify_order(F.col("amount_inr")))

# FASTER - a native Spark function stays inside the optimised engine
df.withColumn(
    "size_class",
    F.when(F.col("amount_inr") > 5000, "large").otherwise("small"),
)
```

> 🔴 **Common Mistake:** Reaching for a Python UDF out of familiarity when a
> native Spark function (`F.when`, `F.regexp_extract`, `F.date_add`, and
> dozens of others in `pyspark.sql.functions`) already does the same job.
> Native functions run inside Spark's optimised engine; UDFs do not. Check
> `pyspark.sql.functions` before writing a UDF - it covers far more than
> most engineers expect.

**Concept check:** You are joining a 400-million-row orders table to a
2,000-row city lookup table. What optimisation from this section applies,
and why does it avoid a shuffle on the large table?

---

## Running Spark in Production

Running Spark yourself means managing a cluster. Several managed options
remove that burden at different levels of control, which is worth knowing
about even though this module does not require operating any of them
directly.

* **AWS Glue** - serverless Spark; no cluster to provision or manage, billed
  per DPU-hour, good fit for scheduled ETL jobs that do not need a
  long-running cluster
* **Amazon EMR** - fully managed Spark clusters with more configuration
  control than Glue, better suited to long-running or highly customised
  workloads
* **Databricks** - a managed Spark platform with collaborative notebooks,
  commonly used for both data engineering and data science workloads on the
  same underlying clusters

Deep cluster tuning (executor memory and core sizing at a fine-grained
level, garbage collection tuning, YARN/Kubernetes resource configuration)
and JVM internals are real skills, but they sit outside this module's
scope. Knowing they exist as a next step - and that this module deliberately
stops short of them - is enough for now; a working data engineer typically
grows into that depth through hands-on production experience, not a single
module.

---

## Real-World Troubleshooting Scenario

A teammate hands you this job and says "it worked fine in testing on a
sample, but it's been running for two hours on the full dataset and hasn't
finished."

```python
customers_df = spark.read.parquet("s3a://flipkart-lake/dim/customers/")
orders_df = spark.read.parquet("s3a://flipkart-lake/raw/orders/")

# customers_df has 8,000 rows. orders_df has 400 million rows.
result = orders_df.join(customers_df, on="customer_id", how="left")
result.write.parquet("s3a://flipkart-lake/curated/orders_enriched/")
```

Walk through the diagnosis before reading the fix below.

**Diagnosis steps:**

1. Check the Spark UI for the job - look for a stage with a long duration
and large shuffle read/write bytes. A `join` between two DataFrames of very
different sizes is the first thing to suspect.
2. Confirm the size mismatch - `customers_df` has 8,000 rows, small enough
to comfortably fit in memory on every executor. `orders_df` has 400 million
rows.
3. Run `.explain(mode="formatted")` on the join and check the physical
plan - if it shows a `SortMergeJoin` with an `Exchange` on both sides
rather than a `BroadcastHashJoin`, that confirms Spark shuffled the entire
400-million-row `orders_df` even though only the tiny `customers_df`
actually needed to move.

**The fix:**

```python
from pyspark.sql.functions import broadcast

customers_df = spark.read.parquet("s3a://flipkart-lake/dim/customers/")
orders_df = spark.read.parquet("s3a://flipkart-lake/raw/orders/")

# Broadcasting the small side means only the 8,000-row customers_df
# moves across the network (once, to every executor) - orders_df
# never gets shuffled at all
result = orders_df.join(broadcast(customers_df), on="customer_id", how="left")
result.write.parquet("s3a://flipkart-lake/curated/orders_enriched/")
```

Running `.explain()` again after this change should now show a
`BroadcastHashJoin` in place of the `SortMergeJoin`. This turns a full
shuffle join between a 400-million-row table and an 8,000-row table into a
broadcast join, where only the small table moves across the network. On a
real cluster this is frequently the difference between a job that finishes
in minutes versus one that runs for hours or never completes.

---

## Hands-On Lab

**Prerequisites:** Python and PySpark installed locally (or access to a
Spark cluster / AWS Glue), basic familiarity with SQL and pandas from
earlier modules in this roadmap, and an AWS account with S3 access for
steps 3 and 4.

### Step 1: Read, filter, join, and write a large partitioned dataset

```bash
## Install PySpark locally for this lab if not already available
pip install pyspark --break-system-packages
```

```python
## save as spark_lab_step1.py
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
import time

spark = SparkSession.builder.appName("spark_lab").getOrCreate()

start = time.time()

orders_df = spark.read.parquet("s3a://flipkart-lake/raw/orders/")   # ~100M rows
customers_df = spark.read.parquet("s3a://flipkart-lake/dim/customers/")

# Filter for orders above Rs 500
high_value = orders_df.filter(F.col("amount_inr") > 500)

# Join with the customer dimension table
enriched = high_value.join(customers_df, on="customer_id", how="left")

# Write the result, partitioned by order date
enriched.write.mode("overwrite").partitionBy("order_date").parquet(
    "s3a://flipkart-lake/curated/orders_enriched_lab/"
)

elapsed = time.time() - start
print(f"Job completed in {elapsed:.1f} seconds")
```

Expected output: a printed elapsed time, and a partitioned Parquet dataset
written to the target path, with one subdirectory per `order_date`.

### Step 2: Inspect the plan, then optimise

Before changing anything, run `.explain(mode="formatted")` on the join from
Step 1 and confirm it shows a `SortMergeJoin` rather than a
`BroadcastHashJoin` - this is your evidence for what to fix next, not just
an assumption.

```python
## save as spark_lab_step2.py
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.functions import broadcast
import time

spark = SparkSession.builder.appName("spark_lab_optimised").getOrCreate()

start = time.time()

orders_df = spark.read.parquet("s3a://flipkart-lake/raw/orders/")
customers_df = spark.read.parquet("s3a://flipkart-lake/dim/customers/")  # small dimension table

high_value = orders_df.filter(F.col("amount_inr") > 500)

# Broadcast the small customers table to avoid shuffling the large one
enriched = high_value.join(broadcast(customers_df), on="customer_id", how="left")

# Confirm the plan actually changed before writing
enriched.explain(mode="formatted")

# Coalesce before writing only after checking output file counts in Step 1 -
# 20 here is a starting point for this dataset's volume, not a fixed rule
(
    enriched
    .coalesce(20)
    .write.mode("overwrite")
    .partitionBy("order_date")
    .parquet("s3a://flipkart-lake/curated/orders_enriched_lab_optimised/")
)

elapsed = time.time() - start
print(f"Optimised job completed in {elapsed:.1f} seconds")
```

Run both scripts and compare the printed elapsed times, and compare the
`.explain()` output from Step 1's join against Step 2's.

**Expected outcome:** Step 2's plan should show `BroadcastHashJoin` where
Step 1 showed `SortMergeJoin`. Step 2 should also complete noticeably faster
than Step 1 on a real multi-node cluster with a genuinely large `orders_df`
- the timing gap may be small or even negligible on a single-machine local
Spark setup with small sample data, since there is no real network shuffle
cost to save in that environment. The optimisation matters most exactly
where it was introduced: a large table joined to a small one, running on a
real cluster.

### Step 3: Read the Spark UI

While Step 1's job is running (or immediately after, if your setup retains
the history), open the Spark UI (typically `http://localhost:4040` for a
local run, or your cluster's UI endpoint) and:

1. Find the stage with the longest duration
2. Note its shuffle read and shuffle write byte counts
3. Within that stage, check whether task durations are roughly even across
   all tasks, or whether one or two tasks take dramatically longer than the
   rest - the signature of data skew covered earlier in this module
4. Identify which line of code caused that stage - it should correspond to
   the `join` in Step 1

Expected output: a stage summary showing significantly higher shuffle bytes
for the unoptimised join in Step 1 compared to the broadcast join in Step 2,
where shuffle bytes for the join stage should be dramatically lower or
absent entirely.

### Step 4: Run the same job on AWS Glue

1. Upload `spark_lab_step2.py` as a Glue job script through the AWS Glue
console or CLI
2. Configure the job with an appropriate number of DPUs (start with the
Glue console's default recommendation)
3. Run the job and note the total run time and cost shown in the Glue
console
4. Compare the development experience - no cluster provisioning or
teardown - against running the same script on a self-managed cluster

**Expected outcome:** the job completes successfully with output written to
the same S3 target, and you can articulate at least one concrete tradeoff
between the serverless Glue experience and managing your own cluster (setup
effort versus cost predictability and configuration control).

---

## Quick Reference

| Concept | What it does | Key syntax |
| :--- | :--- | :--- |
| SparkSession | Entry point for all Spark operations | `SparkSession.builder.appName(...).getOrCreate()` |
| Partition | Unit of parallelism - a chunk of a DataFrame | `df.rdd.getNumPartitions()` to inspect |
| Shuffle | Moving data across executors for groupBy/join/orderBy | triggered implicitly; watch Spark UI shuffle bytes |
| Lazy evaluation | Transformations build a plan; actions trigger execution | `.filter()/.select()` = lazy, `.write()/.count()` = action |
| Catalyst / physical plan | Optimises and chooses how to execute your plan | `df.explain(mode="formatted")` |
| Data skew | One partition holds far more data, one task holds up the stage | compare task durations within a stage in the Spark UI |
| AQE | Adjusts shuffle partitions, join strategy, and some skew at runtime | on by default in modern Spark; a safety net, not a fix-all |
| Broadcast join | Sends a small table to every executor, avoids shuffling the large side | `df.join(broadcast(small_df), on=...)` |
| repartition vs coalesce | Increase/rebalance partitions (shuffle) vs reduce them cheaply (no full shuffle) | `df.repartition(n, col)` / `df.coalesce(n)` |
| Caching | Keeps a reused DataFrame in memory instead of recomputing | `df.cache()` |
| Predicate pushdown | Filters at the file-read level in columnar formats | `.filter()` before/at the read, works best with Parquet |
| UDF | Row-by-row Python function - breaks JVM optimisation | prefer `pyspark.sql.functions` over `@udf` |

**Tier summary:** Must Know - DataFrames, transformations vs actions, lazy
evaluation, partitions, shuffle, joins, basic optimisation. Good to Know -
broadcast joins, caching, predicate pushdown, reading the Spark UI,
Catalyst/`.explain()`, data skew, AQE at an awareness level. Optional/
Awareness - deep cluster tuning, JVM internals, advanced executor
configuration, salting for severe skew.

## Common Mistakes

Relying on schema inference for a recurring production pipeline instead of
defining an explicit schema. This happens because `inferSchema=True` feels
convenient during quick exploration and the habit carries over into
production code, where the cost of scanning the file just to guess types
adds up on every run. The fix is to define an explicit `StructType` schema
for any file format that requires one, especially where the schema is
already known and stable.

Calling `.collect()` on a large DataFrame pulls every row back into the
driver's memory, which can crash the driver entirely if the DataFrame does
not comfortably fit there. This happens because `.collect()` works fine and
feels harmless during testing on a small sample. The fix is to reserve
`.collect()` for genuinely small results (a handful of rows, a summary
aggregate) and use `.write()` or `.show(n)` for anything at real data scale.

Using a Python UDF instead of an available native Spark function forces
every row to cross the boundary between Spark's optimised JVM engine and a
separate Python process, which is dramatically slower than staying inside
native Spark operations. This happens because UDFs feel more familiar to
engineers coming from a pure Python or pandas background. The fix is to
check `pyspark.sql.functions` for an equivalent native function before
writing a UDF - functions like `F.when`, `F.regexp_extract`, and `F.date_add`
cover the large majority of common transformation needs.

Treating a fixed `coalesce(n)` value as a universal setting rather than a
number tied to a specific job's data volume. This happens because a number
that worked once feels safe to copy into the next pipeline. The fix is to
choose the coalesce target based on observed output file counts and sizes
for that specific dataset, and verify the result after writing rather than
assuming one number generalises.

Ignoring the Spark UI and `.explain()` output and treating a slow job as a
black box - debugging by guesswork, trying random optimisations without
knowing which stage is actually slow or which join strategy Spark actually
chose. This happens because neither is part of the code you write, so both
are easy to forget exist. The fix is to make checking the Spark UI's stage
durations and shuffle byte counts, followed by `.explain()` on any
suspicious join, the first diagnostic step for any slow job - exactly as
demonstrated in this module's troubleshooting scenario.

Assuming that adding more executors or more partitions automatically fixes
a slow stage. This happens because "throw more compute at it" is often the
right instinct for genuinely parallel problems. The fix is to first check
whether the slowdown is caused by skew - one oversized partition that no
amount of additional idle executors will speed up - before assuming the
problem is a lack of raw compute.

