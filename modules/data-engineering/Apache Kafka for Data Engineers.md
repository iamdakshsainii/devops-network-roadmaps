---
title: "Apache Kafka for Data Engineers"
slug: "kafka-streaming"
tags: "KAFKA,STREAMING,CDC,DEBEZIUM,SCHEMA-REGISTRY"
description: "Learn Kafka for data engineering - topics, partitions, consumer groups, Kafka Connect, CDC with Debezium, and Schema Registry."
primaryKeyword: "apache kafka for data engineers"
---

## Understanding Why Streaming Exists

A customer taps "Pay" on PhonePe. Their bank balance must update, the merchant must get notified, and a fraud-detection system must approve or block the transaction - all within a few hundred milliseconds. A nightly batch pipeline that processes yesterday's transactions at 2 AM cannot do any of this. The business event has already happened and money has already moved by the time a batch job would even start.

This is the gap that streaming systems close. Instead of collecting data and processing it later on a schedule, a streaming system reacts to each event the moment it happens.

**Apache Kafka** is one of the most widely used platforms for building this kind of high-throughput event streaming architecture. It is a distributed event streaming platform - a durable, high-throughput log that producers write events into and consumers read events from, independently and in real time.

> 💡 **Tip:** Kafka was originally built at LinkedIn to handle the flood of activity data - clicks, views, messages - flowing between dozens of internal systems that all needed the same events without querying each other's databases directly. That original problem, one event needed by many independent consumers, is still exactly what Kafka is best at.

### Message Queues vs Event Streaming Platforms

Before Kafka, systems like RabbitMQ or Amazon SQS handled inter-service messaging. Kafka is often lumped in with them, but the two solve different problems.

| | Message Queue (RabbitMQ, SQS) | Event Streaming Platform (Kafka) |
|---|---|---|
| Message lifecycle | Deleted once consumed | Retained for a configured period regardless of consumption |
| Replay | Generally not possible | Any consumer can re-read from an earlier offset |
| Multiple independent readers | Awkward - typically one consumer per message | Natural - many consumer groups read the same data independently |
| Best for | Task distribution, one-time work items | Shared event history, multiple downstream systems |

> 📌 **Engineering Decision:** Reach for Kafka when the same event needs to reach multiple independent systems - a payment event that a fraud service, a notification service, and an analytics pipeline all need to see, each at their own pace. Reach for a simpler queue like SQS or RabbitMQ when you have one task that needs to be done exactly once by exactly one worker, like sending a single email. Using Kafka for simple one-consumer task queues is usually more operational overhead than the problem calls for; using a queue for shared event distribution means losing replay and multiple independent readers.

### Batch vs Streaming - When Each Is Right

Not every pipeline needs to be real time, and building streaming infrastructure for a problem that batch already solves well is wasted effort.

* **Batch** fits a daily sales dashboard, a monthly billing run, or any report where "as of last night" is genuinely good enough.
* **Streaming** fits fraud detection, live inventory counts, real-time personalization, or anything where a decision must be made within seconds of the event occurring.

### Concept Check

* A retailer wants a dashboard showing yesterday's total revenue by city, refreshed once a day. Would you reach for Kafka here? Why or why not?
* Why does a message queue struggle when three completely different systems all need to independently process the same event?

---

## Kafka Core Concepts

### Topics - Named Streams of Events

A **topic** is a named category that events are published to - think of it like a named log file that many producers can write to and many consumers can read from. A UPI payments system might have a topic called `payment-events`, and every payment anywhere in the system gets written there.

Topics are logical - Kafka does not care what is inside a message. It is just bytes to Kafka. What those bytes mean is a decision made by producers and consumers, not by Kafka itself.

### Partitions - How Topics Scale

A topic is split into **partitions** - ordered, independent logs that together make up the full topic. Splitting a topic into partitions is what lets Kafka handle far more throughput than a single machine could manage, because different partitions can be written to and read from in parallel, potentially on different brokers.

    Topic: payment-events  (3 partitions)

    Partition 0:  [msg0] [msg1] [msg2] [msg3] ...
    Partition 1:  [msg0] [msg1] [msg2] ...
    Partition 2:  [msg0] [msg1] [msg2] [msg3] [msg4] ...

    Order is guaranteed WITHIN a partition, never ACROSS partitions.

Each message is assigned to a partition based on its **key**. Every message with the same key always lands in the same partition, which is what gives you ordering guarantees for that key - every event for `merchant_id=RAZORPAY_042` arrives in the exact order it was produced, because they all land in the same partition.

> **Note:** More partitions means more consumers can read a topic in parallel, since each partition can only be actively read by one consumer within a given consumer group at a time. But more partitions also means more file handles for the broker to manage and slower consumer group rebalances - partition count is a real capacity-planning decision, not something to maximize blindly.

### Replication - What Happens When a Broker Fails

Partitions give you parallelism, but a single copy of a partition sitting on one broker is a single point of failure. **Replication** is how Kafka protects against a broker going down - each partition is copied across multiple brokers, not just stored once.

    Topic: payment-events   Replication factor: 3

    Partition 0:
      Broker 1  ->  Leader     (producers write here, consumers read here)
      Broker 2  ->  Follower   (replicates the leader's data)
      Broker 3  ->  Follower   (replicates the leader's data)

Every partition has one **leader** - the broker producers actually write to and consumers actually read from - and one or more **followers**, which continuously replicate the leader's data. A follower that is fully caught up with the leader is called an **in-sync replica (ISR)**. If the leader's broker fails, Kafka promotes one of the in-sync replicas to become the new leader automatically, and producers and consumers keep working with no data loss.

This is what `min.insync.replicas` and `acks` actually protect. `min.insync.replicas` sets the minimum number of replicas (including the leader) that must be in sync for a write to be allowed at all. Combined with `acks="all"`, this is what determines how durable a write really is - not `acks` alone.

> 📌 **Engineering Decision:** Replication is not free - a replication factor of 3 means every byte written is stored three times and replicated over the network three times, which costs both disk and bandwidth. For most production topics carrying data you cannot afford to lose, replication factor 3 with `min.insync.replicas=2` is the standard, battle-tested starting point. Dropping to replication factor 1, as this module's local lab does, is reasonable for local development only - never for anything resembling production.

### Offsets - Your Position in the Log

An **offset** is simply the position of a message within its partition - a sequential number starting at 0. A consumer tracks which offset it has read up to, and that number is how Kafka knows "you have already seen everything up through here."

```text
Partition 0:
  offset 0: {"payment_id": "PAY001", "amount": 499}
  offset 1: {"payment_id": "PAY002", "amount": 1200}
  offset 2: {"payment_id": "PAY003", "amount": 89}
              ^
              consumer has committed offset 1 - it will resume from offset 2 next
```

### Kafka's Retention Model - Why It Is Not "Just a Queue"

This is the single biggest conceptual difference from a traditional queue. In RabbitMQ, once a consumer acknowledges a message, it is gone. In Kafka, a message stays in its partition for a configured **retention period** - commonly days - regardless of whether anyone has read it yet.

This means a brand-new consumer, added to the system three days after an event happened, can still read that event from the beginning if it wants to. It also means the same event can be read independently by five completely different consumer groups, each tracking its own separate offset, without any of them affecting the others.

### Concept Check

* Two messages have the same key. Are they guaranteed to arrive in order relative to each other? What about two messages with different keys?
* A new analytics team joins your company and wants to backfill three days of `payment-events` history into their warehouse. Why does Kafka's retention model make this straightforward, where a traditional queue would not?

---

## Producers and Consumers

### Producers - Writing Events Into Kafka

A **producer** is any application that publishes events to a Kafka topic. Producers choose which topic to write to, and optionally which key to attach to each message - the key is what determines the partition, as covered above.

```python
from confluent_kafka import Producer

## acks="all" requires the leader to wait until min.insync.replicas replicas have
## acknowledged the write before it is considered successful - durability depends
## on acks together with replication.factor and min.insync.replicas, not acks alone
## enable.idempotence prevents duplicate messages if the producer has to retry a send
conf = {
    "bootstrap.servers": "broker-1:9092,broker-2:9092",
    "acks": "all",
    "enable.idempotence": True,
}
producer = Producer(conf)

def delivery_report(err, msg):
    if err is not None:
        print(f"Delivery failed: {err}")
    else:
        print(f"Delivered to {msg.topic()}[{msg.partition()}] @ offset {msg.offset()}")

## key="merchant_042" ensures every event for this merchant lands in the same partition
producer.produce(
    "payment-events",
    key="merchant_042",
    value='{"payment_id": "PAY001", "amount": 499, "status": "success"}',
    on_delivery=delivery_report,
)
producer.flush(5)   ## wait up to 5 seconds for all pending messages to be delivered
```

> **Note:** `acks="all"` (equivalent to `acks=-1`) is a durability setting, not a speed one - the producer waits for the leader to confirm the write has reached the number of in-sync replicas set by `min.insync.replicas`. It trades a little latency for a strong guarantee, but the actual durability guarantee comes from `acks`, `replication.factor`, and `min.insync.replicas` working together, not from `acks` in isolation. See the Replication section above for how these settings connect.

### Consumers and Consumer Groups - Parallel Reading

A **consumer** reads events from one or more partitions. A **consumer group** is a set of consumers cooperating to read a topic together - Kafka spreads the topic's partitions across the consumers in the group so that each partition is read by exactly one consumer in that group at a time.

    Topic: payment-events  (3 partitions)   Consumer Group: fraud-detector

    Partition 0  ---->  Consumer A
    Partition 1  ---->  Consumer B
    Partition 2  ---->  Consumer C

    Add a 4th consumer with only 3 partitions?
    It sits idle - a partition can only be read by ONE consumer per group.

```python
from confluent_kafka import Consumer

conf = {
    "bootstrap.servers": "broker-1:9092,broker-2:9092",
    "group.id": "fraud-detector",
    "auto.offset.reset": "earliest",   ## if no committed offset exists, start from the beginning
    "enable.auto.commit": False,        ## commit manually, only after processing succeeds
}
consumer = Consumer(conf)
consumer.subscribe(["payment-events"])

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        print(f"Consumer error: {msg.error()}")
        continue

    process_payment(msg.value())   ## your actual business logic
    consumer.commit(msg)           ## only commit after processing succeeds
```

> 🔴 **Common Mistake:** Leaving `enable.auto.commit` at its default of `True` for anything where losing a message matters. Auto-commit advances the offset on a timer, regardless of whether your code actually finished processing that message - if your consumer crashes mid-processing, the offset may already have advanced past a message you never actually handled, and it is gone from this consumer's perspective. Commit manually, after processing succeeds, whenever correctness matters more than raw simplicity.

### Multiple Independent Consumer Groups

Two different consumer groups reading the same topic never interfere with each other - each group tracks its own offsets entirely independently.

    Topic: payment-events

    Consumer Group "fraud-detector"   ---->  reads independently, its own offsets
    Consumer Group "warehouse-sink"   ---->  reads independently, its own offsets

    Both groups can read the SAME events at completely different paces
    without coordinating or blocking each other in any way.

> 📌 **Engineering Decision:** When multiple systems need the same event stream - a fraud service, a warehouse loader, a real-time dashboard - give each one its own consumer group rather than trying to fan a single consumer's output out to multiple downstream systems in application code. Separate consumer groups is what Kafka is built for; it costs nothing extra and each system can fail, restart, or fall behind independently without affecting the others.

### Consumer Rebalancing

A **rebalance** is what Kafka does whenever the set of consumers in a group changes - a consumer joins, a consumer leaves cleanly, or a consumer crashes. Kafka redistributes the group's partitions across whichever consumers remain, so every partition still has exactly one owner in the group.

    Before:                          Consumer B crashes
    Consumer A -> Partition 0                              After rebalance:
    Consumer B -> Partition 1        ------------------->   Consumer A -> Partition 0, 1
    Consumer C -> Partition 2                                Consumer C -> Partition 2

During a rebalance, consumption from the affected partitions briefly pauses while ownership is reassigned - this is normal, expected behavior, not a bug. If you ever see log lines mentioning `rebalance`, `partition revoked`, or `partition assigned`, this is exactly what is happening: the group is adjusting to a consumer joining or leaving.

> **Note:** Frequent, repeated rebalancing is a real operational problem, though - it usually means consumers are crashing, restarting, or being killed by orchestration tooling too often. A healthy consumer group rebalances rarely, typically only during deliberate scaling or deployment events.

### Concept Check

* A consumer group has 3 consumers and the topic has 3 partitions. You add a 4th consumer to the group. What happens to it?
* Why is committing an offset only after processing succeeds safer than auto-committing on a timer?

> 💡 **Practice:** Using the producer and consumer code above as a starting point, write a small Python producer that sends 20 simulated order events with a shared key for the same `restaurant_id`, then write a consumer that prints each event along with its partition and offset. Confirm every event for that key lands in the same partition.

---

## Kafka Connect - Moving Data Without Writing Code

Writing a custom producer or consumer for every single system you need to connect to Kafka does not scale - you would be maintaining dozens of small, similar programs. **Kafka Connect** is a framework specifically for moving data in and out of Kafka using pre-built, configuration-driven connectors instead of custom code.

### Source and Sink Connectors

A **source connector** reads from an external system and writes into a Kafka topic. A **sink connector** reads from a Kafka topic and writes into an external system.

    Source Connector                                    Sink Connector
    (external system -> Kafka)                          (Kafka -> external system)

    PostgreSQL  ---->  [Debezium]  ---->  Kafka topic  ---->  [S3 Sink]  ---->  S3 bucket

### Standalone vs Distributed Mode

Kafka Connect runs as one or more **worker** processes. In **standalone mode**, a single worker runs with no fault tolerance - fine for local development, not for production. In **distributed mode**, multiple workers form a group, and Connect automatically spreads connector tasks across them - if one worker dies, its tasks are reassigned to the survivors.

> 📌 **Engineering Decision:** Use Kafka Connect instead of hand-writing a producer or consumer whenever a pre-built connector already exists for the system you are integrating with - a JDBC source, an S3 sink, a Debezium CDC source. Kafka Connect is excellent for reliably moving data between systems, but it is not the right tool once the pipeline needs complex enrichment, joins across streams, branching logic, or stateful processing - that is a job for a stream-processing framework or an application-level consumer instead. Not every Kafka problem is a Kafka Connect problem; it solves data movement specifically, not business logic.

### Concept Check

* You need to continuously stream every row change from a production PostgreSQL database into Kafka. Would you write a custom Python producer, or reach for Kafka Connect? Why?
* What is the practical risk of running Kafka Connect in standalone mode for a production pipeline?

---

## Change Data Capture with Debezium

### The Problem with Query-Based Extraction

A common but flawed approach to getting data out of a database and into Kafka is to periodically query it - "give me every row where `updated_at > last_run_time`." This has real problems: it misses deletes entirely, it puts repeated load on the source database, and if a row changes twice between polls, you only ever see the final state, never the intermediate change.

### How CDC and Debezium Actually Work

**Change Data Capture (CDC)** solves this by reading the database's own internal transaction log - the same log the database uses internally to guarantee durability - instead of querying tables directly. Every insert, update, and delete that the database commits is captured as a change event, in the order it was committed to that log, with zero extra load placed on the tables themselves.

**Debezium** is the standard open-source CDC tool, and it ships as a Kafka Connect source connector.

    PostgreSQL write-ahead log (WAL)
              |
              v
        Debezium connector  (reads the WAL, not the tables)
              |
              v
        Kafka topic: orders.public.orders
              |
        {"before": {...}, "after": {...}, "op": "u", "ts_ms": ...}

> **Note:** Debezium emits one JSON (or Avro) message per row change, containing both the `before` and `after` state of the row and an `op` field - `c` for create, `u` for update, `d` for delete. Downstream consumers get the full picture of exactly what changed, not just the final row state. Ordering is guaranteed relative to the source database's own log and the Kafka partitioning strategy used - once events for different rows land in different partitions, there is no single global order across the whole topic, only ordering within each partition, exactly as covered in the Partitions section above.

### Concept Check

* Why does query-based polling for changes miss deletes entirely, while CDC does not?
* Two updates happen to the same row within one second, between two polling cycles of a query-based approach. What does the query-based approach see? What does CDC see?

---

## Schema Registry - Keeping Producers and Consumers in Agreement

### The Problem Schemas Solve

Kafka does not look inside your messages - to Kafka, every message is just an opaque array of bytes. This is flexible, but it means nothing stops a producer from silently changing the shape of its data. If a producer renames a field or removes one, every consumer expecting the old shape breaks - often with no clear error until something downstream quietly starts failing.

> 💡 **Tip:** In production, every Kafka topic functions like an API contract between whoever produces to it and everyone who consumes from it. Treat a breaking schema change on a shared topic with the same seriousness as a breaking change to a public API endpoint.

### How Schema Registry Works

**Schema Registry** is a separate service that stores every version of every schema used on your topics. Producers register a schema before publishing; consumers fetch the matching schema to correctly decode messages. Critically, Schema Registry can enforce **compatibility rules**, rejecting a schema change that would break existing consumers before it ever reaches production.

* **Backward compatible** - new schema can read data written with the old schema
* **Forward compatible** - old schema can read data written with the new schema
* **Full compatible** - both directions hold at once

**Avro** is a common schema format in Kafka ecosystems, alongside Protobuf and JSON Schema - each with different trade-offs.

| Format | Trade-off |
|---|---|
| Avro | Compact binary, strong schema evolution support, deep Kafka ecosystem integration |
| Protobuf | Common in application/service ecosystems, strongly typed, cross-language |
| JSON Schema | Easiest to read and debug, natural fit for JSON-centric systems, more overhead on the wire |

```text
## Registering a schema (conceptually - via the Registry's REST API)
POST /subjects/payment-events-value/versions
{
  "schema": "{\"type\":\"record\",\"name\":\"Payment\",\"fields\":[{\"name\":\"payment_id\",\"type\":\"string\"},{\"name\":\"amount\",\"type\":\"double\"}]}"
}
```

> 🔴 **Common Mistake:** Treating Schema Registry as optional in the early stages of a project and only adding it once something has already broken. Schema drift causes silent consumer failures - a producer's small, well-intentioned change quietly breaks a downstream consumer that nobody was watching, and it is often discovered only when a report looks wrong days later. Enforcing schema compatibility in CI, before code reaches production, is what prevents this - not monitoring after the fact.

### Concept Check

* A producer wants to add a new required field with no default value to an existing topic's schema. Would this pass a backward-compatibility check? Why or why not?
* Why is a schema change on a shared Kafka topic comparable to a breaking change on a public API?

---

## Log Compaction (Good to Know)

### Retention by Age vs Retention by Key

Standard Kafka retention deletes messages after a configured time period regardless of their content. **Log compaction** is a different retention strategy: instead of deleting by age, Kafka keeps only the *latest* message for each key, discarding older messages with the same key as newer ones arrive.

    Normal retention (time-based):
    event1, event2, event3, event4, ... -> all deleted after retention period

    Compacted topic (key-based):
    customer_1 -> latest value only
    customer_2 -> latest value only
    customer_3 -> latest value only

### Where Compaction Fits with CDC

This fits naturally with CDC. A Debezium topic tracking `customers` table changes does not need every historical update forever - it often only needs to answer "what does this customer's row look like right now?" A compacted topic keyed by `customer_id` gives you exactly that: the current state of every row, without unbounded growth over time.

> **Note:** Compacted topics are commonly used for CDC-derived current-state topics, rebuilding a stateful consumer's internal state after a restart, or serving as a changelog backing a materialized view. This is a Good to Know concept for this module - you do not need to configure compaction yourself yet, just recognize the pattern when you see a topic with `cleanup.policy=compact` instead of the default `delete`.

---

## Kafka in Production - Reliability and Monitoring

### Delivery Semantics

* **At-least-once** - a message may be delivered more than once (for example, after a producer retry) but is never silently lost. This is the default, practical choice for most pipelines, as long as downstream processing is idempotent.
* **Exactly-once** - achievable for read-process-write workflows that stay entirely within Kafka, using idempotent producers, transactions, and coordinated offset commits. This guarantee does not automatically extend to external systems - a Kafka producer being idempotent does not make a write into Postgres, S3, or a REST API exactly-once on its own. Once processing crosses into an external sink, exactly-once behavior usually requires additional support from that sink itself (such as an upsert-based write) or application-level idempotency, not just idempotent Kafka settings.

> 📌 **Engineering Decision:** Default to at-least-once delivery with idempotent producers (`enable.idempotence: True`) and design your consumers to handle occasional duplicate messages safely - for example, using the message's unique ID to upsert rather than blindly insert. Reach for full exactly-once semantics only for Kafka-to-Kafka workflows where duplicates would cause genuine harm, and treat any pipeline that writes out to an external system as at-least-once by default unless that specific sink is verified to support idempotent writes.

### Consumer Lag - The Metric That Matters Most

**Consumer lag** is the difference between the latest offset written to a partition and the offset a consumer group has actually committed - in plain terms, how far behind the consumer is. This is the single most important Kafka health metric to monitor, because a topic and its brokers can look completely healthy from the outside while a specific consumer group silently falls further and further behind.

```bash
## Check consumer lag for a specific group from the command line
kafka-consumer-groups --bootstrap-server broker-1:9092 \
    --describe --group fraud-detector
```

```text
GROUP           TOPIC            PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
fraud-detector  payment-events   0          48210           48347           137
fraud-detector  payment-events   1          48198           48198             0
fraud-detector  payment-events   2          48310           48355            45
```

> 🔴 **Common Mistake:** Watching only broker-level dashboards - CPU, disk, throughput - and assuming the pipeline is healthy because the cluster itself looks fine. A team can discover a six-hour processing backlog only when someone downstream complains that data looks stale, because nobody was watching consumer lag specifically. Broker health and data freshness are two different things; monitor both.

### Concept Check

* A consumer group's lag is climbing steadily hour over hour, even though the broker's own CPU and disk metrics look completely normal. What does this tell you, and what would you check next?
* Why is at-least-once delivery combined with an idempotent consumer usually a better default than reaching straight for exactly-once semantics?

---

## Hands-on Lab - Kafka Event Pipeline and CDC with Debezium

This lab has two parts. Part 1 builds a Kafka event pipeline from scratch and checks consumer lag. Part 2 adds a real CDC pipeline with PostgreSQL and Debezium, so you see actual `c`/`u`/`d` change events flow into Kafka, not just simulated events from a script.

### Part 1 - A Kafka Event Pipeline (KRaft Mode)

1. Start a local Kafka cluster with Docker Compose, using **KRaft mode** - Kafka's modern cluster metadata management, which does not require a separate ZooKeeper service.

```bash
mkdir kafka-de-lab && cd kafka-de-lab
cat > docker-compose.yml << 'EOF'
services:
  kafka:
    image: confluentinc/cp-kafka:7.6.0
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://kafka:9092,CONTROLLER://kafka:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
    ports:
      - "9092:9092"

  schema-registry:
    image: confluentinc/cp-schema-registry:7.6.0
    depends_on:
      - kafka
    environment:
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: kafka:9092
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
    ports:
      - "8081:8081"
EOF

docker compose up -d
```

> **Note:** `KAFKA_PROCESS_ROLES: broker,controller` is what puts this broker in KRaft mode - it manages its own cluster metadata internally instead of relying on an external ZooKeeper ensemble, which is how modern Kafka deployments are built. Older Kafka deployments you may encounter in existing production systems still commonly run on ZooKeeper - it still works and you may see it in legacy environments - but KRaft is the current default going forward, so it is what this lab uses.

2. Create a topic with 3 partitions and replication factor 1 - a single-broker local cluster cannot support replication above 1, but the naming here is deliberate so you connect this to the Replication section above.

```bash
docker compose exec kafka kafka-topics --create \
    --bootstrap-server localhost:9092 \
    --topic upi-transactions \
    --partitions 3 \
    --replication-factor 1
```

3. Write a Python producer with production-like reliability settings, sending 10,000 simulated UPI transaction events keyed by merchant ID.

```bash
cat > producer.py << 'EOF'
import json
import random
from confluent_kafka import Producer

## acks="all" and enable.idempotence are the same reliability settings covered
## in the Producers section above - use them here too, not just in the explanation
producer = Producer({
    "bootstrap.servers": "localhost:9092",
    "acks": "all",
    "enable.idempotence": True,
})
merchants = [f"merchant_{i:03d}" for i in range(20)]

for i in range(10000):
    event = {
        "txn_id": f"TXN{i:06d}",
        "merchant_id": random.choice(merchants),
        "amount": round(random.uniform(50, 5000), 2),
    }
    producer.produce("upi-transactions", key=event["merchant_id"], value=json.dumps(event))

producer.flush()
print("Sent 10,000 events")
EOF

python producer.py
```

4. Write a consumer that commits offsets manually, only after processing - matching the module's own guidance rather than contradicting it with auto-commit.

```bash
cat > consumer.py << 'EOF'
from confluent_kafka import Consumer

consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "upi-reader",
    "auto.offset.reset": "earliest",
    "enable.auto.commit": False,   ## commit manually, matching the Producers/Consumers section
})
consumer.subscribe(["upi-transactions"])

count = 0
while count < 20:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    print(f"partition={msg.partition()} offset={msg.offset()} key={msg.key().decode()}")
    consumer.commit(msg)   ## commit only after this message has actually been handled
    count += 1
EOF

python consumer.py
```

Expected output shows events spread across partitions 0, 1, and 2 - and every event for the same `merchant_id` always lands in the same partition number.

5. Check consumer lag after the consumer has processed only part of the topic.

```bash
docker compose exec kafka kafka-consumer-groups \
    --bootstrap-server localhost:9092 \
    --describe --group upi-reader
```

```text
GROUP        TOPIC             PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
upi-reader   upi-transactions  0          7                3340              3333
upi-reader   upi-transactions  1          6                3312              3306
upi-reader   upi-transactions  2          7                3348              3341
```

You are done with Part 1 when you can point to the LAG column and explain, in your own words, exactly what those numbers mean and why they matter more than the broker's CPU graph.

### Part 2 - Real CDC with PostgreSQL and Debezium

Part 1 used a Python script to simulate events. This part wires up an actual CDC pipeline - a real PostgreSQL table, a real Debezium connector reading its transaction log, and real change events landing in Kafka.

6. Add PostgreSQL (with logical replication enabled) and Kafka Connect with Debezium to the stack.

```bash
cat >> docker-compose.yml << 'EOF'

  postgres:
    image: debezium/postgres:16
    environment:
      POSTGRES_USER: pipeline
      POSTGRES_PASSWORD: pipeline
      POSTGRES_DB: pipeline
    ports:
      - "5432:5432"

  connect:
    image: debezium/connect:2.6
    depends_on:
      - kafka
      - postgres
    environment:
      BOOTSTRAP_SERVERS: kafka:9092
      GROUP_ID: 1
      CONFIG_STORAGE_TOPIC: connect_configs
      OFFSET_STORAGE_TOPIC: connect_offsets
      STATUS_STORAGE_TOPIC: connect_statuses
    ports:
      - "8083:8083"
EOF

docker compose up -d
```

7. Create an `orders` table, then register a Debezium connector pointed at it.

```bash
docker compose exec postgres psql -U pipeline -d pipeline -c \
    "CREATE TABLE orders (id SERIAL PRIMARY KEY, restaurant TEXT, amount NUMERIC);"

curl -X POST localhost:8083/connectors -H "Content-Type: application/json" -d '{
  "name": "orders-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "pipeline",
    "database.password": "pipeline",
    "database.dbname": "pipeline",
    "topic.prefix": "orders",
    "plugin.name": "pgoutput"
  }
}'
```

8. Insert, update, and delete a row, then watch the corresponding `c`, `u`, and `d` events appear in the Kafka topic Debezium created.

```bash
docker compose exec postgres psql -U pipeline -d pipeline -c \
    "INSERT INTO orders (restaurant, amount) VALUES ('Swiggy - Koramangala', 487.50);"
docker compose exec postgres psql -U pipeline -d pipeline -c \
    "UPDATE orders SET amount = 520.00 WHERE id = 1;"
docker compose exec postgres psql -U pipeline -d pipeline -c \
    "DELETE FROM orders WHERE id = 1;"

docker compose exec kafka kafka-console-consumer \
    --bootstrap-server localhost:9092 \
    --topic orders.public.orders \
    --from-beginning
```

```text
{"before":null,"after":{"id":1,"restaurant":"Swiggy - Koramangala","amount":487.50},"op":"c", ...}
{"before":{"id":1,...,"amount":487.50},"after":{"id":1,...,"amount":520.00},"op":"u", ...}
{"before":{"id":1,...,"amount":520.00},"after":null,"op":"d", ...}
```

You are done with Part 2 when you can identify the `op` field on each of the three events and explain, without looking back at the module text, why the delete event has `"after":null` and the insert event has `"before":null`.

---

## Quick Reference

| Term / Command | What it Means |
|---|---|
| Topic | Named stream of events |
| Partition | Ordered sub-log of a topic; unit of parallelism |
| Replication factor | Number of copies of each partition kept across brokers |
| Leader / Follower / ISR | Leader handles reads/writes; followers replicate it; an in-sync replica (ISR) is fully caught up |
| `min.insync.replicas` | Minimum in-sync replicas required for a write to succeed, used together with `acks` |
| Offset | A message's position within its partition |
| Consumer group | Set of consumers sharing partitions of a topic, each partition read by one consumer at a time |
| Rebalance | Kafka reassigning partitions across a consumer group when membership changes |
| `acks="all"` | Producer waits for `min.insync.replicas` replicas to acknowledge before considering a send successful |
| `enable.idempotence` | Prevents duplicate messages on producer retry |
| Kafka Connect | Framework for moving data in/out of Kafka via configured connectors, no custom code |
| Debezium | CDC source connector reading a database's transaction log |
| Schema Registry | Stores and enforces compatibility of message schemas across producers and consumers |
| Log compaction | Retention strategy keeping only the latest message per key, instead of deleting by age |
| Consumer lag | How far behind a consumer group is from the latest offset - the primary Kafka health metric |
| `kafka-consumer-groups --describe` | CLI command to check a consumer group's lag per partition |

### Common Mistakes

Creating a topic with only one partition caps throughput at whatever a single consumer can handle, since only one consumer per group can ever read a single partition - always size partition count to the parallelism you actually expect to need, not just one.

Leaving `enable.auto.commit` at its default `True` for anything where losing a message matters causes silent data loss on consumer crashes, because the offset can advance past a message that was never actually finished processing - commit manually, only after processing succeeds, whenever correctness matters.

Relying on query-based polling instead of CDC to detect database changes misses deletes entirely and collapses multiple rapid updates into just the final state - Debezium reading the transaction log directly captures every single change, in order, with no extra load on the source tables.

Skipping Schema Registry until after something breaks lets schema drift cause silent consumer failures that nobody notices until a downstream report looks wrong days later - enforce schema compatibility in CI before changes reach production, not as an afterthought once an incident happens.

Monitoring only broker-level metrics like CPU and disk gives a false sense of health, because a cluster can look perfectly fine while a specific consumer group quietly falls hours behind - consumer lag, watched per consumer group and per partition, is the metric that actually tells you whether data is fresh.

