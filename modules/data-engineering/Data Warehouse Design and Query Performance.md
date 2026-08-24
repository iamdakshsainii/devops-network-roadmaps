---
title: "Data Warehouse Design and Query Performance"
slug: "data-warehouse-design"
tags: "DATA-WAREHOUSE,COLUMNAR-STORAGE,PARTITIONING,QUERY-PERFORMANCE,OLAP"
description: "Learn how warehouses store and query data fast, and how to design tables that scan less and cost less."
primaryKeyword: "data warehouse design for data engineers"
---

## Understanding Why the Same Query Costs 100x Less on One Table Than Another

A Flipkart-style analytics team runs the same query every morning: total revenue by
city for the last 7 days. On one warehouse table, it scans 40GB, finishes in four
seconds, and costs a few rupees. On a different table holding the exact same data,
the same query scans 2TB, takes six minutes, and the monthly bill for this one report
alone crosses six figures.

Nothing about the SQL changed. Nothing about the data changed. What changed is how
the table was physically laid out before the query ever ran - whether the engine
could prove that large sections of data could not possibly match the filter, or
whether it had to read everything to find out.

* A **data warehouse** is a database optimised for reading and analysing large
  volumes of historical data - built for the query pattern "scan millions of rows,
  aggregate them," not "look up and update one row."
* This matters because the physical design decisions in this module are the
  difference between a query that costs rupees and a query that costs lakhs, on
  identical data.
* You reach for these decisions any time you are loading a new table, seeing a query
  scan far more data than the question requires, or reviewing a bill that grew for
  no obvious reason.

> 📌 **Remember:** In a data warehouse, "how much work did the engine prove was
> unnecessary" usually matters more than "how clever is the SQL." A well-designed
> table makes a simple query fast. A poorly designed one makes even clever SQL slow.

> **Note:** Warehouse products differ a lot in their internals - Snowflake,
> BigQuery, Redshift, and Databricks SQL each implement these ideas differently. This
> module teaches the underlying principles that hold across all of them. Exact
> syntax and vendor-specific behaviour are covered in the Modern Warehousing and
> Lakehouse module later in this roadmap.

---

## Placing the Warehouse Among Storage Options

| | Operational Database | Data Lake | Data Warehouse |
|:---|:---|:---|:---|
| Optimised for | Fast small transactional writes | Cheap, flexible raw storage of any format | Fast large-scale reads and aggregation |
| Schema | Required upfront | Schema-on-read, structure applied later | Required upfront, structured for querying |
| Typical user | The application itself | Data engineers, data scientists | Analysts, BI tools, dashboards |

A **data lake** stores data cheaply and flexibly in its original format without
requiring a schema before you write to it. A warehouse takes data that has already
been cleaned and modeled - often using the star schema patterns from the Data
Modeling module - and stores it in a form built specifically for fast querying.

**Concept check:** Why might a company keep both a data lake and a data warehouse,
instead of just picking one?

---

## Separating Storage and Compute

Older warehouse architectures bundled storage and compute together on the same
fixed hardware - if you needed more query power, you also had to buy more disk,
whether you needed it or not.

Most modern cloud warehouses separate the two:

    Traditional warehouse:        Modern cloud warehouse:

    +-------------------+         +----------------+
    | storage + compute |         | object storage |
    |     (bundled)     |         +----------------+
    +-------------------+                 |
                                   +----------------+
                                   | compute cluster|
                                   |  (independent) |
                                   +----------------+

Data lives in cheap, durable object storage. Compute is a separate resource that
reads from that storage on demand and can scale up, scale down, or pause entirely
without touching the data itself. This is why modern warehouses can run several
independent workloads against the same stored data, pause compute to save cost while
keeping data intact, and scale query power up or down without ever copying data.

> **Note:** This separation is also what makes "pay per query" tools like Athena
> possible - the compute that answers your query is provisioned just for that query,
> against data that was never tied to any particular compute cluster in the first
> place.

---

## Understanding Columnar Storage

A traditional OLTP database stores data **row-oriented** - every column of one row
together on disk, because OLTP workloads mostly fetch or update one whole row at a
time. A warehouse stores data **column-oriented** instead - values from the same
column organised so they can be read and compressed together, because analytical
workloads mostly touch a handful of columns across millions of rows.

    Row storage (OLTP):              Columnar storage (warehouse):
    row1: [cust_id, city, amount]    col_cust_id: [1, 2, 3, ...]
    row2: [cust_id, city, amount]    col_city:    [Pune, Delhi, ...]
    row3: [cust_id, city, amount]    col_amount:  [500, 1200, ...]

If a query only needs `SUM(amount_rs)`, a columnar engine only has to read the
`amount_rs` column. In a typical full scan, row-oriented storage often reads
substantially more irrelevant data than a query actually needs, because every
column of a row is stored together - though indexes and other techniques can reduce
this in specific cases. Columnar storage removes the problem at the root by
organising data so a query only ever has to touch the columns it actually
references.

Values in a column also tend to have lower structural variety than a complete row -
a `city` column repeats a small set of values, a `status` column even fewer - which
lets columnar formats apply efficient encodings and compression that a row full of
mixed, unrelated types cannot use nearly as well. Exactly how much compression you
get depends on the specific encoding and how the data is distributed, but the
general pattern holds broadly across columnar formats.

> **Note:** A wide table is not automatically slow in a columnar warehouse, because
> unused columns are simply never read for a query that does not reference them. The
> real cost of unnecessary columns is storage, schema complexity, and the risk of an
> accidental `SELECT *` pulling in far more than a query needs - not query speed by
> itself.

> 💡 **Practice:** You have a `fct_orders` table with 60 columns, but the daily
> revenue dashboard only ever queries `order_date`, `city`, and `amount_rs`. In a
> row-oriented database, does adding those extra 57 columns slow this dashboard
> query down? In a columnar warehouse, does it? Explain the difference.

---

## Understanding Massively Parallel Processing

For large analytical workloads, warehouse engines commonly use **Massively Parallel
Processing (MPP)** - splitting a scan, join, or aggregation across many compute
workers at once and combining the partial results. Small queries, serverless
execution stages, and certain configurations may not meaningfully spread across many
workers, but for the large scans this module is concerned with, parallel execution
across nodes is the default assumption.

    Large query
        |
        v
    Warehouse distributes work

    Node 1 -> scans part of the data
    Node 2 -> scans part of the data
    Node 3 -> scans part of the data
    Node 4 -> scans part of the data

        |
        v
    Partial results combined -> final answer

This is a large part of why a warehouse can aggregate billions of rows in seconds -
the scan and the aggregation both happen in parallel, not sequentially on one
machine. It is also why warehouse sizing matters: a query against a larger compute
allocation has more workers to split the work across.

### Data movement during joins

MPP works cleanly when each worker can process its slice of data independently.
Joins complicate this: if two large tables are distributed across workers
differently, matching rows may sit on different workers, and the engine has to move
data between them before it can complete the join.

> 📌 **Engineering Decision:** Large joins become expensive specifically when
> matching rows have to move between compute workers before they can be joined, not
> just because the tables are large. Different warehouses manage this differently -
> some let you declare a distribution or clustering key so commonly-joined tables are
> co-located, others handle this automatically. The underlying principle to carry
> forward is one you will meet again in the Spark module: moving data between
> workers to complete a join is expensive, and designing tables so related data sits
> close together reduces how much movement a join requires.

### Data skew (Good to Know)

If work is distributed unevenly across workers - say, 80% of orders come from Delhi
and the engine splits work by city - the worker handling Delhi does far more work
than the others, and the whole query waits on that one overloaded worker to finish.
This is called **skew**, worth recognising when a query's slowness does not match
how much total data it touches.

**Concept check:** Two workers are each assigned an equal number of rows, but one
finishes in 2 seconds and the other takes 40 seconds. What might explain that,
beyond simply "one worker has more data"?

---

## Understanding How the Engine Knows What It Can Skip

This is the idea that connects everything else in this module. Warehouses and
modern file formats maintain **metadata and statistics** about the data they hold -
typically, at minimum, the minimum and maximum value of key columns within each
file, partition, or storage block.

    File / partition metadata
    +----------------------------+
    | min(order_date) = 2024-01-01|
    | max(order_date) = 2024-03-01|
    | row_count = 480,000         |
    +----------------------------+

When a query filters `WHERE order_date >= '2026-08-09'`, the engine checks this
metadata before reading any actual data. A file whose `max(order_date)` is
`2024-03-01` cannot possibly contain a matching row, so it is skipped entirely. A
file whose range overlaps the filter has to actually be read.

This single mechanism shows up under several different names depending on the
system and the granularity involved:

* **Partition pruning** - skipping entire partitions (directories, or a managed
  warehouse's internal partition structures) based on their statistics.
* **Row-group or block skipping** - the same idea applied at a finer grain, inside
  a single file, on the storage blocks Parquet and similar formats organise data
  into.
* **Predicate pushdown** - applying the query's filter as close to the data source
  as possible, at scan time, rather than reading everything and filtering
  afterward in a later stage of the query. Pruning and skipping are effectively
  predicate pushdown applied at the partition and block levels.

> 📌 **Remember:** Partitioning divides a table into logical or physical segments
> based on a key, so the engine can eliminate segments that cannot satisfy a filter.
> In file-based systems those boundaries often correspond directly to directories or
> files; in managed warehouses the same idea is usually implemented as internal
> storage partitions you never see directly. Either way, the engine is doing the
> same thing: checking statistics first, reading data only where the statistics say
> it might be needed.

**Concept check:** A table is fully columnar and well compressed, but its `order_date`
column was written in random order across files instead of roughly sorted by date.
Would partition pruning based on min/max statistics still work well here? Why not?

---

## Applying Partitioning and Clustering for Query Performance

### Choosing a partition key

> 📌 **Engineering Decision:** Choose the partition key based on how the table is
> actually filtered in real, everyday queries, not on which column feels most
> important. Date is the overwhelming default, because almost every analytical query
> filters to a recent time window. A column your queries rarely filter on buys you
> nothing, no matter how central it seems to the business.

```sql
SELECT city, SUM(order_total_rs)
FROM fct_orders
WHERE order_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY city;
```

With a physical layout organised around `order_date`, the engine's min/max
statistics let it rule out everything older than 7 days before reading a single row
of actual data.

### Clustering within partitions

A second, frequently-filtered column - like `city` in a Flipkart-style orders table
filtered by both date range and city - benefits from clustering: physically grouping
rows with the same value near each other, so the same statistics-based skipping can
also apply to `city` within the surviving date range.

```text
-- LOGICAL DESIGN, not executable SQL - exact syntax is vendor-specific and covered
-- in the Modern Warehousing and Lakehouse module

Partition key:            order_date
Clustering / ordering key: city
```

> 🔴 **Common Mistake:** Partitioning by a high-cardinality column like
> `customer_id` instead of date. A scheme with millions of tiny partitions, one per
> customer, adds overhead and defeats the purpose, since most queries filter by a
> date range, not a single customer. Partition by what queries filter on in bulk -
> almost always date - and use clustering for a secondary filter like city.

**Concept check:** A table's physical layout is built around `signup_date`, but every
analytical query filters by `order_date` instead. Will that layout help these
queries? Why not?

---

## Loading Data Into a Warehouse

### Bulk load vs incremental load

A **bulk load** loads an entire dataset at once - typical for an initial historical
backfill or a small reference table cheap to fully reload every run. An
**incremental load** loads only new or changed records since the last run, using a
watermark or change tracking - what almost every production pipeline uses day to
day, because reprocessing a multi-year fact table nightly is slow and expensive.

```text
-- CONCEPTUAL PATTERN: most warehouses support a bulk-loading command that reads
-- compressed, columnar files directly from cloud storage and loads them in
-- parallel, instead of issuing millions of individual INSERT statements.
-- Exact command names (COPY INTO, LOAD DATA, bq load, etc.) are vendor-specific.

BULK LOAD fct_orders_staging
FROM 's3://flipkart-data-lake/processed/orders/2026-08-16/'
FORMAT PARQUET
```

### Table maintenance

Depending on the warehouse, frequent updates and deletes may degrade a table's
physical organisation, leave behind stale storage versions, or increase maintenance
work over time. Some systems handle this automatically in the background; others
expose explicit operations such as vacuuming, compaction, or reclustering that a
data engineer needs to run or schedule. The concept to hold onto is that a table's
physical layout can degrade under heavy write patterns - whether you have to act on
that yourself depends entirely on the platform, and is covered with specifics in the
Modern Warehousing and Lakehouse module.

---

## Understanding Query Cost

Warehouse performance and cost usually come down to at least two important
dimensions: **how much data the query reads**, and **how much compute work the
engine performs** to process it. Exactly how those two dimensions map onto your
actual bill depends heavily on the platform - some price primarily by data scanned,
some by compute credits or reserved capacity, some by a mix - but the two dimensions
themselves are useful for diagnosing performance everywhere.

A query that reads very little data but performs an expensive multi-way join with
data movement and a large sort can still be slow and costly on the compute
dimension even though it barely touches the data-scanned dimension. Conversely, a
simple `COUNT(*)` on a poorly organised multi-terabyte table can be cheap on compute
but very costly on data scanned.

> 📌 **Engineering Decision:** Diagnose a slow or expensive query by checking which
> dimension is actually the problem, rather than guessing. If the query reads far
> more data than the question needed, look at partitioning, clustering, and
> statistics-based skipping first. If data scanned looks reasonable but the query is
> still slow, look at the query itself - unnecessary joins, data movement between
> workers, sorting a huge intermediate result, or skew. Optimising layout when the
> real problem is an expensive join wastes effort, and the reverse is just as true.

> 💡 **Practice:** A team reports their warehouse bill tripled this month with no
> change in data volume. What two dimensions would you check first, and what
> questions would you ask about each?

**Real-world troubleshooting scenario:** A Flipkart-style `fct_orders` table has a
physical layout built around `order_date`. Yet a dashboard query filtering
`WHERE order_date >= '2026-08-09'` is reading far more data than it should every
morning. On inspection, `order_date` was loaded as a string, with some rows written
as `'14-08-2026'` and others as `'2026-08-14'`. What is going wrong? *(Two separate
problems compound here. First, a plain string comparison does not sort
chronologically - `'31-01-2026' > '01-12-2026'` as text, even though January comes
before December, so a filter comparing strings directly can silently return the
wrong rows rather than merely a slow query. Second, once the data is cast to a real
date to fix that - `CAST(order_date AS DATE)` - applying a function to the filtered
column can itself prevent some engines from using stored min/max statistics for
skipping, since the engine would have to evaluate the cast on every row's stored
value to know whether it matches. Depending on the engine and exactly how mixed the
formats are, the outcome can be a wrong result, a failed cast, or an expensive full
scan - the specific symptom varies by platform, but the fix is the same either way:
normalise the column to a consistent native `DATE` or `TIMESTAMP` type at load time,
before any partitioning or clustering strategy is applied, so both correctness and
statistics-based skipping work as designed.)*

---

## Recognising When a Warehouse Is the Right Tool

You do not need to master every option here - this is about recognising the shape of
the decision, revisited with concrete cost comparisons once Athena is covered in the
Cloud Platforms module.

* A **provisioned warehouse** commits compute resources you pay for on a fixed or
  reserved basis.
* **Query-on-storage tools** (like Athena, covered later) charge per query based on
  data scanned, with no cluster to manage.
* **Spark** (its own module) fits very large-scale distributed transformations,
  complex non-SQL processing, or custom libraries that a SQL engine is not built to
  run.

> 📌 **Engineering Decision:** The real decision depends on query frequency,
> concurrency, latency needs, and the platform's specific pricing model - not a
> simple "frequent equals provisioned, occasional equals pay-per-query" rule, since
> modern warehouses increasingly offer serverless and auto-suspending options that
> blur that line. As a starting instinct: predictable, high-frequency,
> low-latency-sensitive workloads tend to favour committed compute, while genuinely
> occasional or exploratory queries tend to favour pay-per-query. Do not assume a
> complex SQL transformation automatically needs Spark, either - modern warehouses
> handle surprisingly large and sophisticated SQL workloads efficiently. Reach for
> Spark when the computation itself is not naturally expressible in SQL, or when you
> need a general-purpose compute engine, not just because a query looks complicated.

---

## Hands-On Lab: Diagnose and Fix a Slow Warehouse Table

**Prerequisites:** [DuckDB](https://duckdb.org) installed locally (`pip install
duckdb --break-system-packages`). This lab generates and writes data using DuckDB
itself, not pandas, so partition-writing behaviour is deterministic and does not
depend on your installed pandas/pyarrow version. It uses partitioned Parquet files
on disk, which demonstrates the same physical-pruning principles taught above in a
fully vendor-neutral, reproducible way. Production syntax for a specific managed
warehouse is covered in the Modern Warehousing and Lakehouse module.

**Business scenario:** A Flipkart-style orders table has grown large. Analysts
complain every "last N days" report is slow. You will generate the data, lay it out
two different ways on disk, and prove the difference with real scan statistics.

### Task 1: Generate 2 million synthetic rows and write them two ways

```bash
duckdb
```

```sql
-- 2 million rows keeps this lab runnable on a laptop; if your machine has more
-- RAM to spare, changing 2000000 to a larger number does not change the lesson
CREATE TABLE orders AS
SELECT
    i AS order_id,
    DATE '2024-08-01' + (i % 730) AS order_date,   -- spreads rows across ~2 years
    ['Mumbai','Delhi','Bengaluru','Hyderabad','Pune','Chennai','Kolkata','Ahmedabad']
        [1 + (i % 8)] AS city,
    ROUND(50 + (RANDOM() * 4950), 2) AS order_total_rs
FROM range(1, 2000000) AS t(i);

-- version A: one flat, unpartitioned Parquet file
COPY orders TO 'orders_unpartitioned.parquet' (FORMAT PARQUET);

-- version B: partitioned by order_date, one directory per date - DuckDB's native
-- PARTITION_BY writes real directory boundaries the engine can prune against
COPY orders TO 'orders_partitioned' (FORMAT PARQUET, PARTITION_BY order_date);
```

**Expected output:** `orders_unpartitioned.parquet` as one file, and an
`orders_partitioned/` directory containing roughly 730 subdirectories, one per date,
each named `order_date=YYYY-MM-DD`.

### Task 2: Run the identical query against both layouts

Use a fixed reference date rather than `CURRENT_DATE`, so the result is identical no
matter when you run this lab.

```sql
-- version A: unpartitioned
EXPLAIN ANALYZE
SELECT city, SUM(order_total_rs) AS revenue_rs
FROM 'orders_unpartitioned.parquet'
WHERE order_date >= DATE '2026-08-09' AND order_date < DATE '2026-08-16'
GROUP BY city;

-- version B: partitioned directory
EXPLAIN ANALYZE
SELECT city, SUM(order_total_rs) AS revenue_rs
FROM 'orders_partitioned/*/*.parquet'
WHERE order_date >= DATE '2026-08-09' AND order_date < DATE '2026-08-16'
GROUP BY city;
```

> **Note:** Read the `EXPLAIN ANALYZE` output for each query, not wall-clock time
> alone. Look for how many Parquet files or row groups were actually scanned versus
> how many exist in total - that count, not a specific millisecond figure, is the
> evidence that physical layout mattered, and it is unaffected by caching or
> momentary machine load the way timing can be.

**Expected output:** the query against `orders_partitioned/` reports scanning a
small number of the roughly 730 date directories - proportional to the 7-day window
- while the unpartitioned query's plan shows it examining the entire file. Both
queries return identical revenue numbers; only the amount of work behind that answer
differs.

### Task 3: Design the partitioning and clustering strategy, then justify it

Given that Flipkart's real query pattern filters by date range *and* city, write out
in your own words the partition key and clustering key you would choose, and justify
it using the Engineering Decision principle above - partition by what queries filter
on in bulk, cluster by the frequent secondary filter.

### Task 4: Diagnose a broken layout

```sql
-- write order_date as inconsistently formatted text instead of a native date
CREATE TABLE orders_bad_dates AS
SELECT
    order_id,
    CASE WHEN i % 2 = 0
        THEN strftime(order_date, '%d-%m-%Y')   -- half the rows: '14-08-2026'
        ELSE strftime(order_date, '%Y-%m-%d')   -- other half: '2026-08-14'
    END AS order_date_text,
    city,
    order_total_rs
FROM orders;

-- compare a direct string filter against the correct typed comparison
SELECT COUNT(*) FROM orders_bad_dates
WHERE order_date_text >= '2026-08-09';   -- lexical comparison on mixed formats

SELECT COUNT(*) FROM orders_bad_dates
WHERE STRPTIME(order_date_text, '%d-%m-%Y') >= DATE '2026-08-09'
   OR STRPTIME(order_date_text, '%Y-%m-%d') >= DATE '2026-08-09';
```

**Expected output:** the two counts do not match, and neither reliably represents
"orders from the last 7 days" - the first because lexical comparison does not
respect chronological order across two different formats, the second because every
row now requires per-row parsing that defeats statistics-based skipping entirely.
Using the troubleshooting scenario earlier in this module as your guide, explain
what specifically went wrong and why the fix has to happen at load time, not in the
query.

---

## Quick Reference

| Concept | What it does | When it matters most |
|:---|:---|:---|
| Storage/compute separation | Lets compute scale independently of stored data | Modern cloud warehouses generally |
| Columnar storage | Reads and compresses only the columns a query needs | Any wide table with aggregation-heavy queries |
| MPP | Splits large scans and aggregations across many workers | Any large analytical scan or aggregation |
| Data movement in joins | Rows move between workers when join keys are not co-located | Large joins across distributed tables |
| Data skew | Uneven work distribution slows the whole query | Highly imbalanced group-by or join keys |
| Metadata / statistics | Min/max and row-count info the engine checks before reading data | The mechanism behind all pruning and skipping |
| Partition pruning | Skips entire partitions based on their statistics | Any fact table queried with a recurring date filter |
| Row-group / block skipping | The same idea at a finer grain, inside one file | Large single files with sorted or clustered data |
| Predicate pushdown | Applies filters at scan time, as close to the data as possible | General principle behind pruning and skipping |
| Clustering | Groups data within partitions by a secondary key | A frequent second filter column, like city |
| Bulk load | Loads compressed files in parallel, not row by row | Initial backfills, large incremental batches |
| Incremental load | Loads only new or changed data since last run | Standard for ongoing production pipelines |
| Data scanned | One cost dimension - how much data the query read | Diagnose with layout, partitioning, columnar design |
| Compute work | The other cost dimension - how much processing ran | Diagnose with query structure, joins, skew |

## Common Mistakes

Assuming that no explicit partitioning always means a full table scan happens
because a beginner reads "partitioning helps" as "partitioning is the only way to
avoid scanning everything." The fix is understanding the underlying mechanism -
engines skip data by checking statistics like min/max values, and partitioning is
the most common, but not the only, way to organise data so those statistics are
useful.

Partitioning by a high-cardinality column like `customer_id` instead of date happens
because it feels like the most important business dimension, but it creates
excessive overhead and does not match how queries actually filter. The fix is to
partition by what queries filter on in bulk - almost always date - and use
clustering for a secondary filter like city.

Loading a date column as inconsistently formatted text breaks both correctness and
performance at once, not just performance, because lexical string comparison does
not match chronological order, and later casting every row at query time defeats
statistics-based skipping entirely. The fix is to normalise to a native date or
timestamp type, consistently, at load time - before any partitioning strategy is
applied.

Treating "data scanned plus compute time" as a universal billing formula, when
actual pricing models vary significantly by platform - some price primarily on data
scanned, others on compute credits or reserved capacity. The fix is to use the two
dimensions as a performance diagnosis framework always, but check your specific
platform's actual pricing model before making cost claims.

Assuming a wide table with many columns is automatically slow in a columnar
warehouse, carried over from OLTP intuition where every column adds write and
storage overhead on every operation. The fix is remembering that a columnar engine
only reads the columns a query actually references - the real cost of unnecessary
columns is storage and schema complexity, not automatic query slowness.

