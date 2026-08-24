---
title: "Real-Time Stream Processing with Apache Flink"
slug: "flink-stream-processing-lite"
tags: "FLINK,STREAM-PROCESSING,FLINK-SQL,WATERMARKS,KAFKA"
description: "Learn Flink SQL to process Kafka streams in real time with windows, watermarks, and checkpoints - a working understanding, not operational mastery."
primaryKeyword: "apache flink data engineering"
---

## Understanding Why Stream Processing Engines Exist

It is 2:14 AM at a company like PhonePe. A UPI payment lands. The payer's balance
has to update, the payee has to get notified, and a fraud check has to run - all
inside 500 milliseconds. Your nightly Airflow DAG that processes yesterday's
transactions in a neat batch job cannot help here. The payment has already been
approved or declined by the time that DAG even wakes up.

This is the gap Flink fills. It does not replace your batch pipelines - it handles
the class of problems where "wait until tonight" is not an acceptable answer.

**Apache Flink** is a distributed engine built to process data as an endless
stream of events, computing results continuously instead of waiting for a batch
window to close. Think of a batch job like a photograph - it captures one moment
and processes everything up to that point. Flink is closer to a live video feed -
it keeps producing results as new events arrive, forever, without a defined end.

> 📌 **Remember:** Streaming is not "batch, but faster." It is a different
> processing model - results appear continuously as data flows in, not as one
> big compute pass over a fixed dataset.

As covered in the Kafka module, Kafka's job is durable, ordered delivery of
events. Flink's job is different - it reads those events and actually computes
something over them: running totals, fraud scores, alerts, aggregated windows.
Kafka moves the data. Flink does the thinking.

### What this module covers, and what it deliberately does not

This module gives you a **working understanding** of stream processing through
Flink SQL - enough to read a Flink job, reason about what it is doing, and write
a simple windowed aggregation yourself. It is not Flink operational mastery.

Out of scope, named on purpose so you know they exist as a later step: the
low-level DataStream API, custom operators, deep state backend tuning, advanced
checkpoint configuration, production cluster deployment, and the full connector
catalog. If you end up owning a Flink cluster in production, you will learn
those on the job, or in a dedicated deep-dive later in your career.

### A quick self-check before moving on

* In one sentence, why can't a nightly batch job power real-time fraud detection?
* What is the core difference between what Kafka does and what Flink does?

---

## Choosing Flink SQL Over the DataStream API

Flink actually gives you three ways to write jobs: the low-level **DataStream
API** (Java/Scala/Python, full control over every operator), the **Table API**
(a DataFrame-style API), and **Flink SQL** (plain SQL over streaming tables).

> 📌 **Engineering Decision:** For most data engineering ETL-style streaming
> jobs - windowed aggregations, filtering, simple joins, writing results to a
> sink - Flink SQL is the right tool, not the DataStream API. It is far easier
> to read, easier for a teammate to maintain six months later, and it is what
> this module deliberately focuses on. Reach for the DataStream API only when
> you need custom logic that genuinely cannot be expressed as SQL - complex
> per-event state machines, custom timers, or non-relational processing. Most
> data engineers will never need to open that door.

This mirrors a pattern you already know: just like you would rather write a dbt
model in SQL than a hand-rolled Python transformation when SQL can express the
same logic clearly, Flink SQL should be your default, with the DataStream API
as the escape hatch.

```sql
-- Flink SQL: read from a Kafka topic and count events per merchant every 5 minutes
SELECT
    window_start,
    window_end,
    merchant_id,
    COUNT(*) AS transaction_count
FROM TABLE(
    TUMBLE(TABLE upi_transactions, DESCRIPTOR(event_time), INTERVAL '5' MINUTES)
)
GROUP BY window_start, window_end, merchant_id;
```

> **Note:** `TABLE(TUMBLE(...))` is a table-valued function - it takes the
> stream and a window definition and returns a table you can `GROUP BY` just
> like any other SQL table. You do not need to memorize the syntax right now,
> just recognize the shape: it looks like ordinary SQL with one extra function.

---

## Reading From Kafka and Writing a Windowed Aggregation

A Flink SQL job that reads from Kafka and writes results somewhere follows the
same three-step shape every time: declare a source table, declare a sink table,
then run a query that reads from one and writes to the other.

    +-------------+      +--------------+      +-------------+
    |   Kafka     | ---> |  Flink SQL   | ---> |  Sink table |
    |   topic     |      |  windowed    |      |  (S3/Delta) |
    |  (source)   |      |  aggregation |      |             |
    +-------------+      +--------------+      +-------------+

This is the same shape you saw in the Kafka module's Kafka Connect section -
data moves from one system to another - except here, real computation happens
in the middle instead of a pass-through copy.

```sql
-- Step 1: declare the Kafka topic as a source table
CREATE TABLE upi_transactions (
    transaction_id STRING,
    merchant_id STRING,
    amount DECIMAL(10, 2),
    event_time TIMESTAMP(3),
    -- tells Flink which column is the event's real-world timestamp
    WATERMARK FOR event_time AS event_time - INTERVAL '10' SECONDS
) WITH (
    'connector' = 'kafka',
    'topic' = 'upi-transactions',
    'properties.bootstrap.servers' = 'kafka-broker-mumbai:9092',
    'format' = 'avro-confluent'
);

-- Step 2: declare where results should land
CREATE TABLE merchant_volume_5min (
    window_start TIMESTAMP(3),
    window_end TIMESTAMP(3),
    merchant_id STRING,
    total_amount DECIMAL(12, 2)
) WITH (
    'connector' = 'filesystem',
    'path' = 's3://prod-mumbai-lake/gold/merchant_volume_5min',
    'format' = 'parquet'
);

-- Step 3: run the windowed aggregation
INSERT INTO merchant_volume_5min
SELECT
    window_start,
    window_end,
    merchant_id,
    SUM(amount) AS total_amount
FROM TABLE(
    TUMBLE(TABLE upi_transactions, DESCRIPTOR(event_time), INTERVAL '5' MINUTES)
)
GROUP BY window_start, window_end, merchant_id;
```

> **Note:** The `avro-confluent` format connects this job to the Schema Registry
> from the Kafka module - Flink reads the same Avro schema your producers
> registered, so a field rename upstream breaks this job the same way it would
> break any other consumer.

> 💡 **Practice:** Using the query above as a template, change the window from
> 5 minutes to 1 hour and rename the output table to `merchant_volume_hourly`.
> What do you expect to happen to the row count in the output compared to the
> 5-minute version, and why?

---

## Understanding Windowing at a Conceptual Level

A stream never ends, so "give me the total" is a meaningless question on its
own - total of what, up to when? **Windows** are how you carve an infinite
stream into finite, computable chunks. Flink supports several window types;
this module covers the three you will actually reach for.

**Tumbling windows** are fixed-size, back-to-back, non-overlapping slices of
time. Every event belongs to exactly one window. This is what the query above
uses - a clean 5-minute bucket, then the next 5-minute bucket, with no overlap
and no gaps. Use tumbling windows for periodic reports: hourly transaction
counts, daily active users, five-minute merchant volume.

    Tumbling windows (5 min each, no overlap)
    |--- 00:00-00:05 ---|--- 00:05-00:10 ---|--- 00:10-00:15 ---|
         window 1              window 2             window 3

**Sliding windows** overlap on purpose. A 10-minute sliding window that
advances every 1 minute means every event can appear in up to 10 different
windows. Use sliding windows when you want a smoothed trend line instead of
discrete buckets - a rolling 10-minute average that updates every minute, the
way a dashboard "last 15 minutes" widget usually works.

**Session windows** group events by activity, not by a fixed clock. A session
closes after a gap of inactivity - say, 30 minutes with no events for that key -
then a new session starts on the next event. Use session windows for user
behavior analysis: how long did a customer's browsing session last on the
Swiggy app before they either ordered or gave up.

| Window type | Boundary rule | Good for |
|:---|:---|:---|
| Tumbling | Fixed size, no overlap | Periodic reports (hourly, daily) |
| Sliding | Fixed size, overlapping | Rolling/trend metrics |
| Session | Gap of inactivity | User activity/behavior analysis |

> 🔴 **Common Mistake:** Reaching for a sliding window when a tumbling window
> would do. Sliding windows are more expensive - Flink keeps more overlapping
> state alive per key - because every event lives in multiple windows at once.
> If you just need "totals per hour," a tumbling window is simpler, cheaper,
> and easier to reason about. Save sliding windows for when you genuinely need
> a rolling trend.

### Concept check

* You need "orders per 10-minute block, no overlap, for a daily report."
  Which window type fits?
* You need "how long did each user stay active in the app before going idle
  for 20 minutes." Which window type fits?

---

## Event Time vs Processing Time, and Why Watermarks Exist

Every event has two possible timestamps: **event time**, when it actually
happened in the real world, and **processing time**, when Flink happens to see
it. These are rarely the same moment. A mobile payment made on a Bengaluru
metro with patchy connectivity might reach your Kafka topic three minutes after
it actually occurred.

> 📌 **Remember:** Always use event time for business-meaningful windows like
> "revenue per hour." If you use processing time instead, a spike in network
> latency silently shifts transactions into the wrong hour's total, and nobody
> notices until a monthly reconciliation report doesn't add up.

So how does Flink know when a 5-minute window is "done," if events for that
window can still be arriving late? This is exactly what a **watermark**
answers. A watermark is Flink's running estimate of how far event time has
progressed - not a hard promise about lateness, but a signal that says "events
older than this point are increasingly unlikely to still show up."

In the source table above, this line does the work:

```sql
WATERMARK FOR event_time AS event_time - INTERVAL '10' SECONDS
```

This tells Flink to generate its watermark 10 seconds behind the most advanced
event time it has observed so far. Once the watermark passes a window's end
time, Flink treats that window as complete enough to close and emit - anything
that arrives after the watermark has already passed is considered late.

> **Note:** Resist the mental model of "10 seconds = the maximum lateness
> Flink allows, guaranteed." The watermark tracks event-time progress, and
> that progress depends on what events Flink has actually seen. If a Kafka
> partition goes quiet, the watermark on that partition stops advancing too -
> see the troubleshooting scenario below for exactly this case.

    Watermark example - 5 min tumbling window, 10s allowed lateness

    Window [00:00 - 00:05) closes when the watermark passes 00:05:00
    An event timestamped 00:04:58 arriving at processing time 00:05:03
    still lands inside the window correctly, because the watermark
    has only reached 00:04:53 at that point (10s behind real time)

    An event timestamped 00:04:58 arriving at processing time 00:05:12
    arrives AFTER the watermark has passed 00:05:00 - it is late,
    and by default it is dropped from that window's result

> 🔴 **Common Mistake:** Assuming events always arrive in order and skipping
> the watermark configuration entirely. Real networks, retries, and mobile
> clients guarantee some events arrive late. Without a watermark, Flink has no
> way to know a window is "done" - either it waits forever and never emits a
> result, or (with a default strategy) it uses only processing time and quietly
> miscounts events that arrived out of order.

### Worked example: a late event

Say your window is `[00:00, 00:05)` with a 10-second watermark delay. A
transaction actually happened at `00:04:58` (event time) but reached Kafka late,
arriving at `00:05:15` (processing time) because of a mobile network retry.

With the watermark configured, Flink is still willing to accept events up to 10
seconds behind its watermark - so as long as the watermark itself hasn't yet
advanced past `00:05:08`, this event still lands correctly in the `[00:00,
00:05)` window's total. Without any watermark strategy, Flink has no rule to
apply lateness tolerance at all, and correctness depends entirely on ordering
you cannot guarantee.

> 💡 **Practice:** Using the source table definition above, change the
> watermark delay from 10 seconds to 2 minutes. What trade-off did you just
> make? (Hint: think about how long Flink now waits before it is willing to
> close and emit a window.)

---

## Troubleshooting Scenario: A Window That Stops Emitting Results

The job below was working fine for weeks. It has a properly configured
watermark. But this morning, one merchant's windows have simply stopped
appearing in the output, while every other merchant's windows still emit
normally. Find the problem.

```sql
CREATE TABLE upi_transactions (
    transaction_id STRING,
    merchant_id STRING,
    amount DECIMAL(10, 2),
    event_time TIMESTAMP(3),
    WATERMARK FOR event_time AS event_time - INTERVAL '10' SECONDS
) WITH (
    'connector' = 'kafka',
    'topic' = 'upi-transactions',
    'properties.bootstrap.servers' = 'kafka-broker-mumbai:9092',
    'format' = 'avro-confluent'
);

INSERT INTO merchant_volume_5min
SELECT window_start, window_end, merchant_id, SUM(amount)
FROM TABLE(
    TUMBLE(TABLE upi_transactions, DESCRIPTOR(event_time), INTERVAL '5' MINUTES)
)
GROUP BY window_start, window_end, merchant_id;
```

**What's wrong:** The Kafka topic has multiple partitions, and Flink computes
a single overall watermark by taking the *minimum* watermark across every
partition it reads from. One partition - say the one this quiet merchant's
events happen to land on - has gone idle. No new events means no new
timestamps means that partition's watermark stops advancing entirely. Because
the overall watermark can only be as fresh as its slowest partition, an idle
partition silently holds back window results for every key, not just the one
on that partition, once it stalls for long enough.

    Partition 0: events keep flowing -> watermark keeps advancing
    Partition 1: goes idle -> watermark frozen at last seen event

    Overall watermark = MIN(partition 0 watermark, partition 1 watermark)
    Frozen partition 1 holds the whole job's watermark back

This is a real, well-known Flink behavior called **watermark idleness**, and
it is a far more common production issue than a missing watermark clause -
a missing watermark would typically surface as a planner error at deployment
time, not a silent runtime stall.

**The fix:** configure an idle-source timeout so Flink stops waiting on
partitions that have gone quiet, and lets the watermark advance based on the
partitions that are still active:

```sql
CREATE TABLE upi_transactions (
    transaction_id STRING,
    merchant_id STRING,
    amount DECIMAL(10, 2),
    event_time TIMESTAMP(3),
    WATERMARK FOR event_time AS event_time - INTERVAL '10' SECONDS
) WITH (
    'connector' = 'kafka',
    'topic' = 'upi-transactions',
    'properties.bootstrap.servers' = 'kafka-broker-mumbai:9092',
    'format' = 'avro-confluent',
    -- treat a partition with no new events for 60s as idle,
    -- so it stops holding back the overall watermark
    'scan.watermark.idle-timeout' = '60s'
);
```

> 🔴 **Common Mistake:** Assuming every stalled window is caused by a missing
> or misconfigured watermark clause. Just as often, the watermark is
> configured correctly but a source partition has gone idle. Check consumer
> lag and per-partition activity before assuming the SQL itself is wrong.

---

## Understanding State - Why Flink Needs to Remember Anything

Every windowed aggregation you've written so far implies Flink is remembering
something between events. When a new transaction arrives for a merchant whose
5-minute window is still open, Flink doesn't recompute the whole window from
scratch - it takes the running total it already had and adds the new amount
to it.

    Merchant A running total (window still open)
    Current total = Rs 10,000
    New event arrives: Rs 500
    Updated total = Rs 10,500  <- this running total is "state"

This running total, held in memory per merchant while a window is still open,
is **state**. Anything that requires remembering something across events -
window aggregations, running counts, deduplication, joins - is stateful
processing. A job that only filters or reshapes each event independently,
with no memory of what came before, is stateless.

Flink tracks state per key - in this module's examples, per `merchant_id`.
Each merchant gets its own independent running total, tracked separately.
This is why windows and aggregations need state, and why that state needs to
be protected from loss: it represents real, uncommitted work.

> 📌 **Remember:** The chain to hold onto is windows and aggregations create
> state, state lives in memory while a job runs, and checkpointing is what
> protects that state from disappearing when something crashes. The next
> section explains exactly how.

---

## Checkpointing at a Conceptual Level

Your Flink job has been running for six hours, holding partial window totals in
memory. Then the machine it's running on crashes. Without any protection, all
six hours of accumulated state is gone, and the job would have to reprocess
everything from the start of the Kafka topic to rebuild it.

**Checkpointing** is Flink's answer to this. Periodically - say every 60
seconds - Flink takes a consistent snapshot of everything it's currently
tracking (window totals, Kafka offsets it has read up to) and writes that
snapshot to durable storage like S3. If the job crashes, Flink restarts from
the most recent checkpoint instead of from zero, replaying only the small
amount of Kafka data between that checkpoint and the crash.

Think of it like an autosave that records a consistent snapshot of both the
job's state and its source progress together. After a failure, Flink restores
that snapshot and resumes reading from the matching Kafka position - so you
don't lose your last six hours of work, you lose at most the interval since
the last completed checkpoint, and only if the source and sink are also
configured to support clean replay.

    Job running ---[checkpoint]---[checkpoint]---X crash
                       t=60s          t=120s      t=145s

    On restart: Flink resumes from the t=120s checkpoint,
    replaying only 25 seconds of Kafka data, not 145 seconds.

> 📌 **Remember:** Checkpointing is not optional for any job you actually care
> about. Without it, Flink has no coordinated recovery point for both its
> internal state and its source progress - what actually happens after a
> crash then depends on the source and sink configuration, and can mean lost
> state, reprocessed data, or both. Enable checkpointing before a job goes
> anywhere near production, even if you never need to tune it further than
> the default.

**Out of scope here, deliberately:** choosing between state backends, tuning
checkpoint intervals for high-throughput jobs, unaligned checkpoints, and
savepoint-based version upgrades. These matter to whoever operates a Flink
cluster in production long-term - if that becomes your job, you will learn them
then. For now, know that checkpointing exists, know what problem it solves, and
know to enable it.

### Processing guarantees - what checkpointing does and doesn't promise

Checkpointing on its own only protects Flink's internal state. Whether your
*entire pipeline*, source to sink, avoids data loss or duplication depends on
three things lining up together: checkpointing, a source that supports
replaying from an offset (Kafka does), and a sink that supports transactional
or idempotent writes.

* **At-most-once** - on failure, some events may simply be lost. No one
  chooses this on purpose; it's what you get with no replay and no
  checkpointing.
* **At-least-once** - on failure, every event is eventually processed, but
  some may be processed twice, so downstream aggregations can double-count
  unless the sink can deduplicate.
* **Exactly-once** - each event affects the result exactly once, achieved
  only when checkpointing, a replayable source, and a transactional or
  idempotent sink are all correctly configured together.

> 📌 **Engineering Decision:** Don't assume "I enabled checkpointing" means
> "my pipeline is exactly-once end to end." Checkpointing is one of three
> required pieces. Before promising exactly-once semantics to a stakeholder,
> confirm the source and sink actually support it too.

---

## Kafka Partitions and Flink Parallelism

As covered in the Kafka module, a topic's partitions are what let multiple
consumers read it in parallel. Flink is one of those consumers, and this
directly caps how much parallel work your Flink job can actually do on that
source.

**Parallelism** is how many parallel subtasks Flink runs for a piece of your
job. But a Kafka source can only usefully split work across as many parallel
subtasks as the topic has partitions - one partition can only be actively read
by one subtask at a time.

    Kafka topic: 4 partitions
    Flink source parallelism configured: 8

    Only 4 subtasks can actively consume - the other 4 sit idle,
    since there is no fifth partition left to assign them

> 🔴 **Common Mistake:** Setting Flink's parallelism higher than the source
> topic's partition count and expecting more throughput. The extra parallel
> subtasks simply have nothing to read. If you need more read parallelism,
> the fix is adding partitions to the Kafka topic, not raising Flink's
> parallelism setting alone.

### Concept check

* A Kafka topic has 6 partitions. If you set Flink source parallelism to 3,
  how many partitions does each subtask end up reading, roughly?

---

## Streaming Joins - Why They're Harder Than Batch Joins

In the Data Modeling module, a batch JOIN is straightforward - both tables
already fully exist, so the database can just match rows. In streaming,
neither side of a join is ever "finished." A transaction event might arrive
before the merchant profile it needs to join against has been loaded, or long
after. Flink has to hold state and wait for a match that might come from
either direction, which is why streaming joins are meaningfully more
expensive than their batch equivalents.

You don't need to implement these yet, but recognize the vocabulary:

* **Stream-stream joins** - joining two genuinely unbounded streams against
  each other, each side buffered in state waiting for a match.
* **Lookup joins** - enriching a stream against a slower-changing reference
  table (like a merchant dimension), fetched from an external system per
  event.
* **Temporal joins** - joining a stream against a table as it existed at a
  specific point in event time, useful for correctly-versioned enrichment.

Deep join implementation is outside this module's scope - the goal here is
recognizing these terms and knowing which situation calls for which, not
writing them from scratch.

---

## A Note on Streaming Into a Data Lake

The examples in this module write results to an S3/filesystem sink, which is
genuinely useful for learning and for some real data-lake use cases. But
treat it as a starting point, not automatically production-ready.

A streaming job that commits a new small file every few seconds, continuously,
adds up fast - thousands of tiny files that slow down every downstream query
that has to open them all. This is the classic **small file problem**, and
it's a very real Data Engineering concern once a streaming sink runs for
weeks. Production streaming sinks typically write into a table format that
handles checkpoint-aware, compacted commits - Delta Lake or Iceberg, covered
in the Modern Warehousing and Lakehouse module - rather than raw files
directly.

---

## Where Flink Fits Next to Everything Else You've Learned

You now have three tools that look similar on the surface but solve different
problems:

* **Airflow** orchestrates scheduled batch work - "run this pipeline every
  night at 2 AM."
* **Spark** processes large bounded datasets in batch - "compute this
  aggregation over 500GB of yesterday's logs."
* **Flink** processes unbounded streams continuously - "keep this fraud score
  updated as transactions happen, forever."

> 📌 **Engineering Decision:** Don't reach for Flink by default. If "the
> answer can wait until tomorrow's batch run" is actually true for your use
> case, Airflow and Spark are simpler to operate, debug, and hire for. Reach
> for Flink specifically when the business requirement itself demands
> sub-second or single-digit-second freshness - fraud detection, real-time
> personalization, live dashboards - not because streaming sounds more
> impressive on a resume.

If you'd rather not run Flink yourself at all, **Amazon Kinesis Data
Analytics** offers managed Flink - AWS runs the cluster, you submit the SQL or
application code. It costs more per unit of compute than self-managed Flink,
but removes the operational burden of cluster management, checkpoint storage
configuration, and version upgrades. For a small team without dedicated
platform engineers, that trade is often worth it.

---

## What's Happening in This Lab, Before You Touch Docker

Before diving into setup commands, here is the full shape of what you're about
to build:

    Kafka topic (upi-transactions)
          |
          | JSON transaction events
          v
    Flink source table
          |
          | event_time column + WATERMARK FOR clause
          v
    30-second tumbling window
          |
          | state stores each merchant's running total
          v
    Filesystem sink
          |
          v
    CSV files in ./output

| Component | What it teaches |
|:---|:---|
| Kafka topic | The unbounded event source |
| `event_time` column | When the event actually happened, not when Flink saw it |
| `WATERMARK FOR ...` | When Flink is willing to say event-time has progressed |
| `TUMBLE()` | How an infinite stream becomes finite, closeable windows |
| `SUM(amount)` | A stateful aggregation - Flink remembers a running total per key |
| Filesystem sink | Where the closed window's result lands |

Keep this diagram in mind as you work through the steps below - each one maps
to a box in this picture.

## Hands-On Lab

**Prerequisites:** Docker and Docker Compose installed. Completion of the
Kafka module's local Kafka cluster lab. This lab deliberately uses plain JSON
instead of Avro and Schema Registry, to keep the focus on windows and
watermarks rather than connector dependency setup.

1. Create a working folder with a `Dockerfile` that bakes the Kafka SQL
connector directly into the Flink image. Building a custom image, rather than
downloading the JAR into a running container, means the connector survives
container restarts and recreations, and both Flink services get it
consistently:

```dockerfile
## Dockerfile - builds a Flink image with the Kafka SQL connector baked in,
## so it survives restarts and doesn't depend on a runtime download step
FROM flink:1.18-scala_2.12

RUN curl -L \
  -o /opt/flink/lib/flink-sql-connector-kafka-3.1.0-1.18.jar \
  https://repo.maven.apache.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.1.0-1.18/flink-sql-connector-kafka-3.1.0-1.18.jar
```

Then reference this Dockerfile from both Flink services in your
`docker-compose.yml`, so the jobmanager and taskmanager stay in sync on which
connectors are available:

```yaml
## docker-compose.yml
## versions pinned deliberately - newer Flink/Kafka images may need
## different connector JAR versions than this lab uses
version: "3.8"
services:
  kafka:
    image: bitnami/kafka:3.7
    ports:
      - "9092:9092"
    environment:
      - KAFKA_CFG_NODE_ID=0
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka:9092
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka:9093
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER

  flink-jobmanager:
    build: .
    ports:
      - "8081:8081"
    command: jobmanager
    environment:
      - JOB_MANAGER_RPC_ADDRESS=flink-jobmanager
    volumes:
      - ./output:/tmp/merchant_volume_output

  flink-taskmanager:
    build: .
    command: taskmanager
    environment:
      - JOB_MANAGER_RPC_ADDRESS=flink-jobmanager
    depends_on:
      - flink-jobmanager
    volumes:
      - ./output:/tmp/merchant_volume_output
```

```bash
## create the mounted output folder, then build the custom image and
## start everything - the first build downloads the connector once
mkdir -p output
docker compose up -d --build

## verify the Flink web UI is reachable
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081
```

Expected output: `200`

2. Open the Flink SQL client and create the Kafka source table using JSON
(no Schema Registry needed for this lab):

```bash
## opens an interactive Flink SQL shell inside the running jobmanager container
docker exec -it flink-jobmanager ./bin/sql-client.sh
```

```sql
-- run inside the SQL client
CREATE TABLE upi_transactions (
    transaction_id STRING,
    merchant_id STRING,
    amount DECIMAL(10, 2),
    event_time TIMESTAMP(3),
    WATERMARK FOR event_time AS event_time - INTERVAL '10' SECONDS
) WITH (
    'connector' = 'kafka',
    'topic' = 'upi-transactions',
    'properties.bootstrap.servers' = 'kafka:9092',
    'properties.group.id' = 'flink-lab-consumer',
    'scan.startup.mode' = 'earliest-offset',
    'format' = 'json'
);
```

3. Create a filesystem sink table and run a short tumbling window
aggregation - 30 seconds instead of 5 minutes, so you get fast feedback
without waiting around during learning:

```sql
CREATE TABLE merchant_volume_30s (
    window_start TIMESTAMP(3),
    window_end TIMESTAMP(3),
    merchant_id STRING,
    total_amount DECIMAL(12, 2)
) WITH (
    'connector' = 'filesystem',
    'path' = 'file:///tmp/merchant_volume_output',
    'format' = 'csv'
);

INSERT INTO merchant_volume_30s
SELECT window_start, window_end, merchant_id, SUM(amount)
FROM TABLE(
    TUMBLE(TABLE upi_transactions, DESCRIPTOR(event_time), INTERVAL '30' SECONDS)
)
GROUP BY window_start, window_end, merchant_id;
```

> **Note:** In production you'd use a window size that matches the real
> reporting need - 5 minutes, an hour, a day. 30 seconds here is purely so
> you can see results without a long wait while you're still learning the
> concept.

4. In a separate terminal, open a producer console on the topic:

```bash
docker exec -it kafka kafka-console-producer.sh \
  --broker-list localhost:9092 --topic upi-transactions
```

> **Note:** Remember from the watermark section - the watermark only advances
> when Flink observes a *new, later* event time, not simply because wall-clock
> time passes. Waiting 30 seconds with no new events sent will not close a
> window on its own. The steps below use a deliberate later event to trigger
> that advancement, instead of asking you to guess how long to wait.

Send the first two events, both landing inside the `[10:00:00, 10:00:30)`
window:

```json
{"transaction_id": "txn-001", "merchant_id": "swiggy-koramangala", "amount": 450.00, "event_time": "2026-08-16 10:00:05"}
{"transaction_id": "txn-002", "merchant_id": "swiggy-koramangala", "amount": 220.50, "event_time": "2026-08-16 10:00:12"}
```

Now send one event with a **later** event time, in the next window. This
event's job is mainly to advance the watermark past `10:00:30` so the first
window is forced to close and emit - its own amount lands in the next
window's total:

```json
{"transaction_id": "txn-003", "merchant_id": "swiggy-koramangala", "amount": 100.00, "event_time": "2026-08-16 10:00:45"}
```

5. Check the output from your host machine, thanks to the mounted volume:

```bash
## the mounted ./output folder makes this readable directly from the host,
## no docker exec needed
cat ./output/*.csv
```

Expected output: one row for the `[10:00:00, 10:00:30)` window showing
`merchant_id = swiggy-koramangala` and `total_amount = 670.50` (the sum of
txn-001 and txn-002 only - txn-003 belongs to the next window and won't show
here until that window also closes).

6. Now demonstrate the watermark dropping a genuinely late event. Send one
more event whose event time falls back inside the window that has *already
closed* above:

```json
{"transaction_id": "txn-004", "merchant_id": "swiggy-koramangala", "amount": 999.00, "event_time": "2026-08-16 10:00:10"}
```

Re-check the output:

```bash
## the already-closed [10:00:00, 10:00:30) window's total should be
## unchanged at 670.50 - txn-004 arrived after the watermark had already
## passed this window's end, so it is dropped, not added
cat ./output/*.csv
```

You are done when you can point to the `[10:00:00, 10:00:30)` row and explain,
using the watermark configuration, exactly why txn-001 and txn-002 are
included, why txn-003 triggered the window to close but landed in the next
window instead, and why txn-004 was dropped.

---

## Quick Reference

| Concept | What it means | Where you'll use it |
|:---|:---|:---|
| Flink SQL | SQL over streaming tables | Default choice for ETL-style streaming jobs |
| `TUMBLE()` | Fixed, non-overlapping windows | Periodic reports (hourly, 5-min) |
| Sliding window | Fixed, overlapping windows | Rolling trend metrics |
| Session window | Gap-of-inactivity grouping | User activity analysis |
| `WATERMARK FOR ... AS ...` | Declares event-time watermark generation | Any windowed aggregation |
| Watermark idleness | Idle partitions can stall the whole watermark | Diagnosing stalled windows |
| State | Data Flink remembers between events, per key | Windows, aggregations, joins |
| Checkpointing | Periodic durable state snapshot | Any production streaming job |
| Exactly-once | Requires checkpointing + replayable source + transactional sink | Financial/critical pipelines |
| Source parallelism | Capped by Kafka partition count | Sizing a Flink job's throughput |
| Kinesis Data Analytics | Managed Flink on AWS | Teams without dedicated Flink ops |

## Common Mistakes

Reaching for the DataStream API before trying Flink SQL is the most common
over-engineering mistake beginners make with Flink. Most real ETL-style
streaming jobs - filtering, windowed aggregation, writing to a sink - are fully
expressible in SQL, and SQL is far easier for a teammate to read and maintain
six months later. Save the DataStream API for genuinely custom per-event logic
that SQL cannot express.

Not setting a watermark and assuming events always arrive in order is a common
beginner gap. Depending on the Flink version and query, this can surface as a
planning error at deployment time or as windows that behave unpredictably
around out-of-order events. Real networks, mobile clients, and retries
guarantee some events arrive late - always declare a `WATERMARK FOR` clause on
your event-time column, even a generous one, rather than skipping it.

Treating checkpointing as optional "because the job works fine in testing" is
a production incident waiting to happen. Without it, Flink has no coordinated
recovery point for state or source progress, so what actually happens after a
crash depends on the source and sink configuration - it can mean lost state,
reprocessed data, or both. Enable checkpointing before any job goes near
production traffic, and don't assume it alone guarantees exactly-once results
without a replayable source and a transactional or idempotent sink too.

Assuming a stalled window always means a missing or broken watermark clause.
Just as often the watermark is configured correctly but one Kafka partition
has gone idle, which silently freezes the overall watermark since Flink takes
the minimum across all partitions. Check per-partition activity and consumer
lag before assuming the SQL itself is wrong.

Confusing Flink with Spark Structured Streaming and assuming Spark syntax or
mental models transfer directly. They solve overlapping problems but are
different engines - Flink is designed around continuous, event-at-a-time
streaming execution, while Spark Structured Streaming is most commonly run
with a micro-batch execution model underneath. Do not assume a Spark pattern
you know will behave identically in Flink.

Reaching for a sliding window when a tumbling window would answer the question
just as well wastes cluster resources. Sliding windows keep more state alive
per key because each event can belong to several overlapping windows at once -
only choose sliding windows when you specifically need a rolling, smoothed
trend rather than discrete periodic totals.

