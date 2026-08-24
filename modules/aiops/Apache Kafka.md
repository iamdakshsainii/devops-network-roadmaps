---
title: "Apache Kafka"
slug: "apache-kafka-event-streaming"
tags: "KAFKA, EVENT-STREAMING, MESSAGE-QUEUE, PRODUCER-CONSUMER, TOPICS-PARTITIONS, DISTRIBUTED-SYSTEMS"
description: "Master Apache Kafka - producers, consumers, topics, partitions, consumer groups, and building event-driven architectures at scale."
primaryKeyword: "apache kafka"
---

## Apache Kafka - From Zero to Production Ready

### Introduction

> 📌 **Remember:** This module is written to take you from zero knowledge to confidently working with Kafka. Every concept builds on the one before it. Read in order, run every command yourself, and do not skip the hands-on labs.

### What You Will Learn

* Why Kafka exists and what problem it actually solves
* How Kafka is structured — brokers, topics, partitions, offsets
* How producers send messages and how consumers read them
* How consumer groups share work and handle failures
* How data is serialised and deserialised in Kafka
* How to install Kafka in modern KRaft mode (no ZooKeeper)
* How to run every important CLI command with confidence
* How to connect Python to Kafka and build a working producer and consumer
* How Kafka fits into larger systems like Apache Storm and Apache Spark
* How to set up a full hands-on project simulating a real microservices system
* How to answer the most common Kafka interview questions

### Why This Matters for DevOps Engineers

In any modern system, services need to talk to each other constantly. An order placed on an e-commerce platform needs to trigger inventory updates, send a notification, log the event, and update analytics — all at the same time. If you wire these services together directly, one slow or crashed service brings everything down.

Kafka sits in the middle. Services drop messages into Kafka and move on immediately. Other services pick up those messages whenever they are ready. The sender and receiver never need to know about each other. This is what makes large-scale systems reliable, fast, and easy to scale.

As a DevOps engineer you will deploy Kafka clusters, monitor consumer lag, tune producer settings, manage topics, and debug pipeline failures. This module covers everything you need.

---

## Introduction & Why Kafka

### The Problem Kafka Solves

Picture a growing platform — an order service, an inventory service, a notification service, and a logging service all need to communicate with each other. The naive approach is direct connections: Order calls Inventory, Inventory calls Notification, and so on.

    Direct connections — what breaks:

    Order Service ──► Inventory Service
         │                   │
         └──► Notification   └──► Logging
         └──► Analytics

    If Inventory is slow → Order waits
    If Notification crashes → Order fails
    If traffic spikes → everything falls over

Every service is tightly dependent on every other service. One failure cascades into a full outage.

**The two core problems are:**

* How do you move large volumes of data between services reliably and quickly?
* What happens to messages when a service goes down — are they lost?

### What is a Messaging System

A messaging system sits between services and handles communication on their behalf. A service drops a message into the system and moves on — it does not wait. Another service picks that message up when it is ready. The two services never talk directly.

Two patterns exist in messaging systems:

| Pattern | How it Works | Key Behaviour |
|---|---|---|
| Point-to-point | Message goes into a queue, one consumer reads it and it's removed | Each message consumed once |
| Publish-subscribe | Message goes into a topic, every subscriber gets a copy | Many consumers, same message |

Kafka follows the **publish-subscribe** pattern, but it is also flexible enough to behave like a queue through consumer groups, which you will see in Topic 07.

### What is Kafka

Apache Kafka is a distributed, fault-tolerant, high-throughput data streaming platform. It was built at LinkedIn to handle their massive activity data and open-sourced in 2011. Today it is one of the most widely used data infrastructure tools in the world.

At its core, Kafka is a **distributed log**. When a service sends a message, Kafka writes it to disk and keeps it for a configurable period. Unlike a traditional queue where a message disappears after it is read, Kafka keeps messages around. Consumers can re-read old messages, catch up after downtime, or replay historical data entirely.

    How Kafka fits in:

    Service A (Producer) ──► Kafka ──► Service B (Consumer)
                                  └──► Service C (Consumer)
                                  └──► Service D (Consumer)

    Service A sends once. Every consumer gets the message independently.
    If Service C is down, it catches up when it comes back — no data lost.

### Why Kafka is Faster Than Traditional Systems

| Problem | Traditional Queue | Kafka |
|---|---|---|
| Multiple consumers | One message reaches one consumer | All consumer groups get every message independently |
| Consumer is slow | Queue backs up, blocks everything | Consumer reads at its own pace, no blocking |
| Service crashes | Messages in flight may be lost | Messages replicated across brokers, nothing lost |
| Replay old data | Not possible once consumed | Possible — reset the offset and re-read |
| High traffic | Performance degrades quickly | Built for millions of messages per second |

Kafka achieves this speed through four design decisions:

**Sequential disk writes** — Kafka only appends new data to the end of a log file. It never modifies existing data. Sequential writes on modern disks are extremely fast, nearly as fast as writing to memory.

**Zero-copy transfer** — Instead of reading data from disk into memory and then copying it to the network, Kafka tells the operating system to move data from disk directly to the network socket. This removes multiple unnecessary copy steps.

**Batching** — Producers group many messages into one batch before sending. Fewer network trips means far higher throughput.

**Partitioning** — Topics are split into partitions spread across many machines. More machines means more parallel throughput, and you can always add more.

### Real-World Use Cases

| Company | How They Use Kafka |
|---|---|
| LinkedIn | Activity feeds, newsfeed ranking, metrics |
| Netflix | Real-time monitoring, error alerting, event processing |
| Uber | Location tracking, ride events, surge pricing calculations |
| Banks | Fraud detection, real-time transaction alerts |
| Zomato/Swiggy | Order events, delivery tracking, notifications |

General categories where Kafka is used:

* **Activity tracking** — every user action (click, login, purchase) sent as an event
* **Log aggregation** — collecting logs from many services into one central stream
* **Metrics pipelines** — streaming stats from distributed systems into dashboards
* **Real-time data pipelines** — moving data between systems reliably at scale
* **Event-driven microservices** — services that react to events rather than calling each other

---

## Core Concepts & Terminology

### Broker

A **broker** is a single Kafka server process. It receives messages from producers, writes them to disk, and serves them to consumers. Every broker in a cluster can handle hundreds of thousands of reads and writes per second and store terabytes of data without slowing down.

One important thing: brokers are **stateless** — they do not track what each consumer has read. That responsibility belongs to the consumer itself.

When you start Kafka, you are starting a broker. In production, you run multiple brokers together as a cluster.

### Topic

A **topic** is a named category where messages are stored. Think of it as a named stream of data. Producers write to a topic, consumers read from a topic.

Examples of topic names in real systems:

```bash
## Topic names from a real platform
orders
payments
user-logins
ride-location-updates
inventory-alerts
```

Topics are not limited to one machine. They are split into partitions distributed across multiple brokers, which is what makes them scalable.

### Log

Internally, every topic partition is stored as a **log** — an append-only file on disk. New messages are always added to the end. Existing messages are never overwritten or modified.

    Log structure (append-only):

    [msg 0] [msg 1] [msg 2] [msg 3] [msg 4]  ← new messages go here

This is why Kafka calls itself a distributed log — the log is the fundamental unit of storage.

### Partition

A **partition** is a subdivision of a topic. Instead of storing all messages for a topic in one log on one machine, the topic is split into N partitions, each stored on a different broker.

    Topic: ride-location-updates (3 partitions)

    Partition 0: [msg0] [msg3] [msg6] ...   → Broker 1
    Partition 1: [msg1] [msg4] [msg7] ...   → Broker 2
    Partition 2: [msg2] [msg5] [msg8] ...   → Broker 3

Partitions give Kafka two critical properties:

* **Parallelism** — multiple consumers can read from different partitions at the same time
* **Scalability** — data is spread across machines so you can handle far more load

| | Log | Partition |
|---|---|---|
| What it is | Physical file on disk | Logical division of a topic |
| Visible on disk | Yes — you can see the files | No — managed by Kafka internally |
| Purpose | Where data is actually stored | How topics scale across machines |

### Offset

Every message written to a partition gets a unique sequential integer called an **offset**. Offsets start at 0 and increase by one for every new message.

    Partition 0:  [offset 0] [offset 1] [offset 2] [offset 3] [offset 4]

Consumers use offsets to track where they are in the log. If a consumer crashes and restarts, it reads its last committed offset and picks up exactly where it left off. No messages are skipped, no messages are read twice.

### Message Structure

Every message Kafka stores is called a **record**. Each record contains:

| Field | Description |
|---|---|
| Topic | Which topic this record belongs to |
| Partition | Which partition it was written to |
| Offset | Its position within that partition |
| Key | Optional — used to route to a specific partition |
| Value | The actual payload — stored as raw bytes |
| Timestamp | When the message was produced |

### Producer

A **producer** is any application or service that writes messages to a Kafka topic. Producers send messages as fast as the broker can accept them. By default, messages are spread evenly across all partitions. If a key is included with the message, Kafka uses the key to decide which partition gets it — guaranteeing that all messages with the same key always land in the same partition and stay in order.

### Consumer

A **consumer** is any application or service that reads messages from a Kafka topic. Consumers **pull** data from brokers — they request messages themselves rather than having Kafka push messages to them. Each consumer keeps track of its own offset, so it decides exactly where in the log to read from and at what pace.

### Leader and Follower

Every partition has one **leader** and one or more **followers** (also called replicas):

* All reads and writes for a partition go through the **leader**
* **Followers** silently copy data from the leader and stay in sync
* If the leader broker crashes, one of the followers is automatically promoted as the new leader

    Partition 0 with replication factor 3:

      Leader   → Broker 1  ← all reads and writes go here
      Follower → Broker 2  (copying from leader silently)
      Follower → Broker 3  (copying from leader silently)

    If Broker 1 goes down → Broker 2 or 3 becomes the new leader automatically

> 📌 **Remember:** A topic is the category. A partition is how that category is split for scale. An offset is how a consumer tracks its position. These three concepts are the foundation everything else builds on.

---

## Cluster Architecture & Replication

### How a Kafka Cluster Works

A **cluster** is a group of brokers working together. Data is distributed and replicated across them. If one broker fails, the others already have copies of the data and keep serving producers and consumers without interruption.

    Kafka Cluster — 3 brokers, 1 topic, 3 partitions, replication factor 3:

    Broker 1:  P0-leader,   P1-follower, P2-follower
    Broker 2:  P0-follower, P1-leader,   P2-follower
    Broker 3:  P0-follower, P1-follower, P2-leader

Every broker holds some partition leaders and some followers. The load is shared evenly across the cluster.

When a client connects to any one broker, that broker automatically returns the addresses of all other brokers in the cluster. The client only needs to know one address to discover the whole cluster — this is called the **bootstrap server**.

### Cluster Controller

One broker in the cluster is elected as the **cluster controller**. In addition to its normal broker duties, the controller:

* Assigns partitions to brokers when new topics are created
* Monitors for broker failures
* Triggers leader election when a broker goes down

Only one controller exists at any time. If it fails, the remaining brokers elect a new one automatically.

### Replication Factor and ISR

**Replication factor** is how many copies of each partition exist across the cluster.

| Replication Factor | Meaning | Brokers That Can Fail Safely |
|---|---|---|
| 1 | No replication | 0 — any failure means data loss |
| 2 | One copy | 1 |
| 3 | Two copies | 2 |

> 📌 **Remember:** Always use replication factor 3 in production. It lets two brokers go down without losing any data or service.

**ISR — In-Sync Replicas** is the set of follower replicas that are fully caught up with the leader. A follower is in the ISR only if it has replicated all messages the leader currently has.

    Partition 0, replication factor 3:

    Leader:    Broker 1 ✓  (always in ISR)
    Follower:  Broker 2 ✓  (fully caught up — in ISR)
    Follower:  Broker 3 ✗  (behind — temporarily out of ISR)

    ISR = [Broker 1, Broker 2]

Only ISR members can become the new leader on failover. This guarantees no data loss — a replica that is behind cannot become the leader and serve stale data.

### What Happens When a Broker Goes Down

```bash
## Scenario: Broker 2 goes down

## Step 1 — Controller detects the failure
## Step 2 — For every partition where Broker 2 was the leader,
##           controller picks a new leader from the ISR
## Step 3 — Producers and consumers are redirected to the new leader
## Step 4 — When Broker 2 comes back online,
##           it catches up as a follower before rejoining the ISR
```

From a producer and consumer perspective, this failover is automatic and typically takes only a few seconds.

### ZooKeeper — The Old Way (Deprecated)

> 📌 **Remember:** ZooKeeper is kept here so you understand what it did and why KRaft was built to replace it. You will still see ZooKeeper mentioned in older documentation and job descriptions, so knowing it matters.

Originally, Kafka required a separate **ZooKeeper** cluster running alongside it. ZooKeeper was a distributed coordination service that handled:

* Tracking which brokers were alive
* Storing topic and partition metadata
* Managing leader elections between brokers
* Tracking consumer group offsets (in older versions)

This meant running two completely separate systems — Kafka and ZooKeeper — and keeping both healthy. ZooKeeper also had a hard limit on how many partitions a cluster could support, which became a problem as clusters grew.

    Old architecture (ZooKeeper mode):

    ZooKeeper Cluster ← all metadata stored here
          ↓
    Kafka Cluster ← brokers check ZooKeeper for everything

    Problems:
    * Two systems to deploy and maintain
    * ZooKeeper partition limit: ~200,000
    * Slower startup — Kafka had to wait for ZooKeeper
    * Failure of ZooKeeper could affect the entire Kafka cluster

### KRaft — The Modern Way

From Kafka 3.x, **KRaft** (Kafka Raft) replaced ZooKeeper entirely. In KRaft mode, Kafka manages its own metadata internally using the Raft consensus algorithm — the same algorithm used in many modern distributed systems.

Some brokers are designated as **controllers**. They use Raft to elect a leader among themselves and store all cluster metadata in an internal Kafka topic called `__cluster_metadata`. No external system needed.

    KRaft architecture:

    Broker + Controller 1  ← metadata leader (elected)
    Broker + Controller 2  ← follower (ready to take over)
    Broker + Controller 3  ← follower

    All metadata lives inside Kafka itself — no ZooKeeper needed

| | ZooKeeper Mode | KRaft Mode |
|---|---|---|
| External dependency | Yes — ZooKeeper cluster required | No |
| Partition limit | ~200,000 | Millions |
| Startup | Slow — waits for ZooKeeper | Fast |
| Maintenance overhead | Two systems | One system |
| Production status | Deprecated — do not use for new setups | Recommended for all new clusters |

> 🔴 **Common Mistake:** Setting up new Kafka clusters with ZooKeeper mode. Always use KRaft for any new installation.

---

## Partitions, Offsets & Ordering

### How Partitions Increase Throughput

Without partitions, a topic is a single log on one server. Every producer write and every consumer read competes for that one file on that one machine. With partitions, the load is distributed:

    Without partitions:            With 3 partitions:

    Producer → [single log]        Producer → Partition 0 → Broker 1
    Consumer ← [single log]        Producer → Partition 1 → Broker 2
                                   Producer → Partition 2 → Broker 3

                                   3 parallel writes, 3 parallel reads

More partitions means more parallelism. More parallelism means higher throughput. However, more partitions also means more file handles and more leader elections to manage, so do not create unnecessarily large numbers of partitions.

### Partition Count Guidelines

| Cluster Size | Recommended Partitions Per Topic |
|---|---|
| Small — fewer than 6 brokers | 2 × number of brokers |
| Large — more than 12 brokers | 1 × number of brokers |

Start conservatively and increase if needed. You can always add more partitions but you can never reduce them.

### Key-Based Partition Assignment

When a producer sends a message **with a key**, Kafka determines the partition using:

```bash
## How Kafka assigns partitions when a key is present
target_partition = hash(key) % number_of_partitions
```

Same key always produces the same hash, which means the same partition. This guarantees that all messages sharing the same key land in the same partition and are read in order.

Example: all ride events for driver `driver-7821` always go to the same partition, so the consumer always sees those events in the correct sequence.

When a producer sends **without a key**, Kafka distributes messages across partitions in round-robin — maximises throughput but provides no ordering guarantee across partitions.

### Offset Tracking and Message Replay

Kafka stores committed consumer offsets in an internal topic called `__consumer_offsets`. When a consumer commits an offset, it records: "I have successfully processed everything up to this point."

    Partition 0:  [0] [1] [2] [3] [4] [5]
                              ↑
                  consumer committed offset = 3
                  next read will start from offset 4

A powerful feature of Kafka that traditional queues cannot offer: consumers can **rewind** their offset to re-read old messages. This is useful for replaying events after a bug fix or reprocessing historical data without any changes to the producer side.

### Ordering Guarantees

Kafka guarantees message order **within a partition** — messages are always delivered in the exact order they were written.

There is no ordering guarantee **across** different partitions.

    Partition 0: event-A → event-B → event-C   (order guaranteed)
    Partition 1: event-X → event-Y → event-Z   (order guaranteed)

    A consumer reading both partitions may see: A, X, B, Y, C, Z
    The order across partitions is not guaranteed

**Rule:** If ordering matters for a set of related messages, always use the same key so they always land in the same partition.

> 📌 **Remember:** Key → same partition → ordering guaranteed. No key → round-robin → no ordering guarantee across partitions.

---

## Producers - How Sending Works

### The Full Flow of Sending a Message

When a producer sends a message, this is exactly what happens step by step:

    1. Producer creates a record (topic, value, optional key)
          ↓
    2. Key and value are serialised to bytes
          ↓
    3. Partitioner decides which partition:
       - If partition specified directly → use it
       - If key provided → hash(key) % total partitions
       - If no key → round-robin across partitions
          ↓
    4. Record is added to an in-memory batch for that partition
          ↓
    5. Batch is sent to the broker when full or linger.ms is reached
          ↓
    6. Broker responds: success (with offset) or error
          ↓
    7. On error → producer retries if retries > 0

### acks — Acknowledgement Settings

`acks` controls when the producer considers a write successful:

| acks Value | Meaning | Risk | Speed |
|---|---|---|---|
| `0` | Do not wait for any acknowledgement | Data loss possible | Fastest |
| `1` | Wait for the leader broker to confirm the write | Lost if leader crashes before replication | Fast |
| `all` | Wait for all ISR replicas to confirm | No data loss | Slowest |

```python
## Producer with acks=all — safest setting for critical data
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    acks='all'
)
```

`acks=all` must be used together with `min.insync.replicas`. If replication factor is 3 and `min.insync.replicas=2`, at least 2 brokers must confirm the write before the producer gets a success response.

```bash
## What this means in practice:
## replication.factor = 3
## min.insync.replicas = 2
## acks = all

## → At least 2 of 3 brokers must have the message before success is returned
## → Can tolerate 1 broker going down with zero data loss
## → If only 1 broker is alive, producer gets NotEnoughReplicasException
```

### Idempotent Producer

**The problem:** when a network error causes the producer to retry, the broker may have already written the message. The retry creates a duplicate.

    Producer sends msg → broker writes it → network drops → producer retries → duplicate!

**The solution:** an idempotent producer. Kafka assigns each producer session a unique ID and tracks sequence numbers per partition. If a retry arrives with a sequence number the broker has already seen, the duplicate is silently dropped.

```python
## Enable idempotent producer in Python
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    enable_idempotence=True   ## handles duplicates from retries automatically
)
```

### Batching and linger.ms

By default, Kafka tries to send records immediately. Increasing `linger.ms` tells the producer to wait a short time for more messages to arrive before sending, forming a larger batch.

```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    batch_size=32768,    ## 32KB batch size (default is 16KB)
    linger_ms=10         ## wait 10ms for more messages before sending
)
```

Larger batches mean fewer network requests, which means higher throughput. The tradeoff is a small increase in latency.

### Compression

Compression reduces the size of batches before they go over the network:

```python
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    compression_type='snappy'   ## options: 'snappy', 'lz4', 'gzip', 'zstd'
)
```

| Format | Speed | Compression | Best For |
|---|---|---|---|
| none | Fastest | None | Development only |
| snappy | Fast | Good | General production use |
| lz4 | Very fast | Good | High-throughput pipelines |
| gzip | Slow | Best ratio | When bandwidth is the bottleneck |

Compression is applied at the batch level. Bigger batches compress much better than small ones — another reason to increase `linger.ms` in high-throughput setups.

### Producer Configuration Reference

| Config | Default | What it Does |
|---|---|---|
| `bootstrap_servers` | — | Comma-separated list of broker addresses. Include at least 2 for resilience |
| `acks` | `1` | Acknowledgement level — `0`, `1`, or `all` |
| `retries` | `2147483647` | How many times to retry on failure |
| `batch_size` | `16384` (16KB) | Max batch size per partition in bytes |
| `linger_ms` | `0` | How long to wait for more messages before sending |
| `buffer_memory` | `33554432` (32MB) | Total memory for buffering messages before sending |
| `compression_type` | `none` | Compression — `snappy`, `lz4`, `gzip`, `zstd` |
| `enable_idempotence` | `False` | Prevent duplicates from retries |

> 💡 **Tip:** For production systems handling critical data use `acks=all`, `enable_idempotence=True`, and `compression_type='snappy'` as your starting configuration. Tune `linger_ms` and `batch_size` based on your throughput requirements.

---

## Consumers - How Reading Works

### The Pull Model

Consumers **pull** data from brokers — they request messages in a loop rather than having Kafka push messages to them. This gives consumers full control over their own pace.

```python
from kafka import KafkaConsumer
import json

consumer = KafkaConsumer(
    'orders',
    bootstrap_servers='localhost:9092',
    group_id='order-processor',
    value_deserializer=lambda v: json.loads(v.decode('utf-8'))
)

## Consumer runs in a loop pulling messages continuously
for message in consumer:
    print(f"Topic: {message.topic}")
    print(f"Partition: {message.partition}")
    print(f"Offset: {message.offset}")
    print(f"Value: {message.value}")
```

A consumer subscribes to one or more topics and reads from assigned partitions in order, tracking where it is using offsets.

### Offset Tracking

Kafka stores committed consumer offsets in the internal topic `__consumer_offsets`. When a consumer commits an offset, it is recording: "I have successfully processed up to this point."

    Partition 0:  [0] [1] [2] [3] [4]
                          ↑
              committed offset = 2
              next read starts from offset 3

If the consumer crashes and restarts, it reads its last committed offset from `__consumer_offsets` and picks up from there — no messages are lost or skipped.

### auto.offset.reset

What happens when a consumer joins for the very first time and there is no committed offset yet?

| Setting | Behaviour |
|---|---|
| `earliest` | Start reading from the very beginning of the topic — reads all existing messages |
| `latest` | Start reading only new messages — skips everything written before joining |
| `none` | Throw an exception if no offset is found — forces explicit handling |

```python
consumer = KafkaConsumer(
    'orders',
    bootstrap_servers='localhost:9092',
    group_id='order-processor',
    auto_offset_reset='earliest'   ## start from the beginning on first run
)
```

### Delivery Semantics

How and when you commit the offset determines what guarantee your consumer provides:

**At-most-once** — commit the offset before processing the message. If processing crashes, the message is gone. It will not be re-read. Risk of data loss.

```python
## At-most-once — commit before processing
for message in consumer:
    consumer.commit()      ## commit first
    process(message)       ## if this crashes, message is lost
```

**At-least-once** — commit the offset after processing. If processing crashes before the commit, the message is re-read on restart. Risk of duplicates — make sure your processing logic handles duplicates gracefully.

```python
## At-least-once — commit after processing (recommended for most systems)
for message in consumer:
    process(message)       ## process first
    consumer.commit()      ## commit only after success
```

**Exactly-once** — each message is processed exactly once with no duplicates and no loss. Kafka supports this only for Kafka-to-Kafka pipelines using the transactional API. Complex to implement and only needed for specific use cases.

> 📌 **Remember:** At-least-once with idempotent processing is the practical choice for most production systems. It is simpler to implement than exactly-once and safer than at-most-once.

### Auto Commit vs Manual Commit

**Auto commit** — Kafka commits the offset automatically every `auto_commit_interval_ms` milliseconds:

```python
consumer = KafkaConsumer(
    'orders',
    bootstrap_servers='localhost:9092',
    group_id='order-processor',
    enable_auto_commit=True,
    auto_commit_interval_ms=5000   ## commit every 5 seconds automatically
)
```

Risk: if the consumer crashes between auto-commits, messages processed since the last commit will be re-read on restart. In the worst case, if a crash happens right after reading but before the 5-second auto-commit, you reprocess those messages.

**Manual commit** — you control exactly when to commit:

```python
consumer = KafkaConsumer(
    'orders',
    bootstrap_servers='localhost:9092',
    group_id='order-processor',
    enable_auto_commit=False,        ## disable auto-commit
    auto_offset_reset='earliest',
    value_deserializer=lambda v: json.loads(v.decode('utf-8'))
)

for message in consumer:
    try:
        process(message.value)   ## do your work
        consumer.commit()        ## only commit after successful processing
    except Exception as e:
        print(f"Processing failed: {e}")
        ## do not commit — message will be re-read on next restart
```

Use manual commit for any production system where processing failures should result in a retry rather than silent data loss.

### Consumer Configuration Reference

| Config | Default | What it Does |
|---|---|---|
| `bootstrap_servers` | — | Broker addresses |
| `group_id` | — | Consumer group name — required for offset tracking |
| `enable_auto_commit` | `True` | Auto-commit offsets periodically |
| `auto_commit_interval_ms` | `5000` | How often auto-commit runs in milliseconds |
| `auto_offset_reset` | `latest` | What to do when no committed offset exists |
| `session_timeout_ms` | `10000` | Time before a consumer with no heartbeat is declared dead |
| `heartbeat_interval_ms` | `3000` | How often the consumer sends heartbeats — should be ≤ 1/3 of session timeout |
| `max_poll_records` | `500` | Maximum number of records returned per poll call |

> 🔴 **Common Mistake:** Leaving `enable_auto_commit=True` in production and assuming it is safe. If your processing takes longer than `auto_commit_interval_ms`, or if a crash happens between commits, you will either lose messages or reprocess them without realising. Always use manual commit for critical workloads.

## Consumer Groups & Rebalancing

### The Problem One Consumer Cannot Solve

If a single consumer reads a topic with 6 partitions, it processes all 6 partitions sequentially one at a time. As message volume grows, that one consumer falls behind. The solution is to share the work across multiple consumers — and that is exactly what consumer groups do.

### How Consumer Groups Work

A **consumer group** is a set of consumers that share the same `group_id`. Kafka automatically assigns partitions to consumers in the group so that each partition is read by exactly one consumer at a time. No two consumers in the same group read the same partition simultaneously.

    Topic: orders (6 partitions)
    Consumer Group: order-processor-group

    Partition 0 ──► Consumer A
    Partition 1 ──► Consumer A
    Partition 2 ──► Consumer B
    Partition 3 ──► Consumer B
    Partition 4 ──► Consumer C
    Partition 5 ──► Consumer C

    3 consumers sharing 6 partitions — each handles 2 partitions in parallel

```python
from kafka import KafkaConsumer
import json

## All instances of this service use the same group_id
## Kafka automatically distributes partitions between them
consumer = KafkaConsumer(
    'orders',
    bootstrap_servers='localhost:9092',
    group_id='order-processor-group',
    auto_offset_reset='earliest',
    value_deserializer=lambda v: json.loads(v.decode('utf-8'))
)

for message in consumer:
    print(f"Partition {message.partition} | Offset {message.offset} | {message.value}")
```

### Partition Assignment Rules

The number of active consumers in a group is limited by the number of partitions:

    1 consumer, 3 partitions:
      P0, P1, P2 → Consumer A     (one consumer handles all — no parallelism)

    3 consumers, 3 partitions (ideal):
      P0 → Consumer A
      P1 → Consumer B
      P2 → Consumer C             (perfect balance — maximum parallelism)

    4 consumers, 3 partitions:
      P0 → Consumer A
      P1 → Consumer B
      P2 → Consumer C
      Consumer D → idle           (no partition available — waiting as standby)

The idle consumer is not wasted — it acts as a hot standby. If Consumer B crashes, Consumer D immediately takes over its partition.

> 📌 **Remember:** You can never have more active consumers than partitions. Design your partition count with your expected consumer count in mind.

### Independent Consumer Groups

Different consumer groups read the same topic completely independently. Each group gets every message — they do not share messages between groups.

    Topic: payments

    Group "billing-service":    reads all messages → processes invoices
    Group "fraud-service":      reads all messages → runs fraud detection
    Group "analytics-service":  reads all messages → updates dashboards

    Each group maintains its own offset independently.
    billing-service at offset 500 does not affect fraud-service at offset 312.

This is one of Kafka's most powerful features — you can add a new consumer group at any time and it starts reading from the beginning or latest without affecting any existing group.

### Rebalancing

**Rebalancing** is when Kafka reassigns partitions among consumers in a group. It is triggered when:

* A new consumer joins the group
* A consumer leaves or crashes
* Partitions are added to the topic

During a rebalance, **all consumers in the group pause reading** until the reassignment is complete. The group coordinator (a designated Kafka broker) handles the reassignment.

    Before: Consumer B crashes
      P0 → Consumer A
      P1 → Consumer B   ← crashes
      P2 → Consumer C

    Rebalance triggered → all consumers pause

    After: Partitions reassigned
      P0 → Consumer A
      P1 → Consumer A   ← Consumer A takes over P1
      P2 → Consumer C

### Group Coordinator and Heartbeats

Every consumer group has a **group coordinator** — a Kafka broker elected to manage that group. Consumers prove they are alive by sending heartbeats to the coordinator regularly.

| Config | Default | Meaning |
|---|---|---|
| `heartbeat_interval_ms` | 3000ms | How often the consumer sends a heartbeat |
| `session_timeout_ms` | 10000ms | If no heartbeat received within this time, consumer is declared dead |

```python
consumer = KafkaConsumer(
    'orders',
    bootstrap_servers='localhost:9092',
    group_id='order-processor-group',
    heartbeat_interval_ms=3000,
    session_timeout_ms=10000
)
```

> 💡 **Tip:** Keep `heartbeat_interval_ms` at roughly one third of `session_timeout_ms`. Setting `session_timeout_ms` too low causes false rebalances triggered by normal application pauses. Setting it too high means a real crash takes longer to detect.

> 🔴 **Common Mistake:** Running fewer consumers than partitions and wondering why throughput does not improve. Adding more consumers only helps if there are partitions available. Always set partition count at topic creation with your scale requirements in mind.

---

## Serialization & Schema Registry

### Why Kafka Only Stores Bytes

Kafka is completely language-agnostic. It does not understand Python dictionaries, JSON objects, or any structured data type. Everything stored in Kafka is raw bytes. The producer converts data into bytes before sending. The consumer converts bytes back into data after reading.

    Producer side:
      Python dict → serialise → bytes → Kafka

    Consumer side:
      Kafka → bytes → deserialise → Python dict

This byte-based design is what allows a Python producer and a Java consumer to share the same topic — as long as both sides agree on the format and serialisation logic.

### Common Serialisation Formats

| Format | When to Use | Notes |
|---|---|---|
| String | Simple text, log lines | Human readable, easy to debug |
| JSON | Most common general choice | Flexible and readable, no schema enforcement |
| Avro | Production at scale | Schema-enforced, compact binary, requires Schema Registry |
| Protobuf | Performance-critical systems | Very fast and compact, strong typing |

### Python Examples

```python
from kafka import KafkaProducer, KafkaConsumer
import json

## Producer — convert Python dict to bytes
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    key_serializer=lambda k: k.encode('utf-8') if k else None
)

producer.send(
    'user-events',
    key='user-8821',
    value={'event': 'login', 'platform': 'mobile', 'region': 'south'}
)
producer.flush()
producer.close()

## Consumer — convert bytes back to Python dict
consumer = KafkaConsumer(
    'user-events',
    bootstrap_servers='localhost:9092',
    group_id='analytics-group',
    auto_offset_reset='earliest',
    value_deserializer=lambda v: json.loads(v.decode('utf-8')),
    key_deserializer=lambda k: k.decode('utf-8') if k else None
)

for message in consumer:
    print(f"Key: {message.key} | Value: {message.value}")
```

### Schema Registry

**The problem without a schema:** a producer can change its message structure at any time — rename a field, remove a field, change a type. Consumers that rely on the old structure crash without warning.

**The solution:** a **Schema Registry** is a separate service that stores and versions the structure of messages. Before sending, the producer registers its schema. Before reading, the consumer fetches and validates the schema. If a producer tries to send a message that breaks the agreed schema, it is rejected before it even reaches Kafka.

    Producer → register schema → Schema Registry
         ↓
    Producer → send (schema ID + message bytes) → Kafka
         ↓
    Consumer → fetch schema by ID ← Schema Registry
         ↓
    Consumer → validate and deserialise ← Kafka

> 💡 **Tip:** JSON is fine for getting started and for internal tools. For any production system where multiple teams own producers and consumers, use Avro with Schema Registry. It catches breaking changes before they reach production.

---

## Setup & Installation (KRaft Mode)

### Prerequisites — Java

Kafka runs on the JVM. Verify Java is installed first:

```bash
java -version
## Expected: openjdk version "17.x.x"
```

If Java is not installed:

```bash
## Ubuntu or Debian
sudo apt update
sudo apt install -y openjdk-17-jdk

## Verify
java -version
```

Kafka requires Java 11 minimum. Java 17 is recommended for Kafka 3.x.

### Download and Extract Kafka

```bash
## Download Kafka — check kafka.apache.org for the latest version
wget https://downloads.apache.org/kafka/3.7.0/kafka_2.13-3.7.0.tgz

## Extract
tar -xzf kafka_2.13-3.7.0.tgz

## Move into the directory
cd kafka_2.13-3.7.0

## Verify the folder structure
ls
## Expected: bin/  config/  libs/  logs/
```

### KRaft One-Time Setup

These three steps are done **once only** when setting up a fresh cluster. Do not run the format step again on an existing cluster — it wipes all data.

```bash
## Step 1 — Generate a unique cluster ID
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
echo $KAFKA_CLUSTER_ID
## Output: something like r4sG2kLmNpQxYz01AbCdEf

## Step 2 — Format the storage directory
bin/kafka-storage.sh format \
    -t $KAFKA_CLUSTER_ID \
    -c config/kraft/server.properties
## Expected: Formatting /tmp/kraft-combined-logs

## Step 3 — Start the broker
bin/kafka-server-start.sh config/kraft/server.properties
## Kafka is now running on localhost:9092
```

Stop the broker when done:

```bash
bin/kafka-server-stop.sh
```

### Verify the Broker is Running

Open a second terminal and create a test topic:

```bash
bin/kafka-topics.sh \
    --create \
    --topic test-topic \
    --partitions 1 \
    --replication-factor 1 \
    --bootstrap-server localhost:9092

## Expected: Created topic test-topic.
```

### Common Installation Mistakes

| Mistake | Fix |
|---|---|
| Running format more than once | Only run format once — running again wipes all data |
| Using `--zookeeper` flag | Deprecated — always use `--bootstrap-server` for KRaft |
| Wrong Java version | Install OpenJDK 17 — Kafka 3.x needs Java 11 minimum |
| Port 9092 already in use | Check with `lsof -i :9092` and stop the process using it |
| Kafka stops immediately | Check `logs/server.log` — usually a storage format issue |

> 📌 **Remember:** Always use `config/kraft/server.properties` for KRaft mode. The standard `config/server.properties` is the old ZooKeeper mode config — do not use it for new setups.

---

## CLI Commands & Kafka UI

### Topics

```bash
## Create a topic
bin/kafka-topics.sh \
    --create \
    --topic order-events \
    --partitions 3 \
    --replication-factor 1 \
    --bootstrap-server localhost:9092

## List all topics
bin/kafka-topics.sh --list --bootstrap-server localhost:9092

## Describe a topic — shows partitions, leaders, replicas, ISR
bin/kafka-topics.sh \
    --describe \
    --topic order-events \
    --bootstrap-server localhost:9092

## Increase partition count — can only increase, never decrease
bin/kafka-topics.sh \
    --alter \
    --topic order-events \
    --partitions 6 \
    --bootstrap-server localhost:9092

## Delete a topic
bin/kafka-topics.sh \
    --delete \
    --topic order-events \
    --bootstrap-server localhost:9092
```

### Console Producer

```bash
## Send messages interactively
bin/kafka-console-producer.sh \
    --topic order-events \
    --bootstrap-server localhost:9092

## Send with keys — key:value separated by colon
bin/kafka-console-producer.sh \
    --topic order-events \
    --bootstrap-server localhost:9092 \
    --property parse.key=true \
    --property key.separator=:
```

### Console Consumer

```bash
## Read only new messages
bin/kafka-console-consumer.sh \
    --topic order-events \
    --bootstrap-server localhost:9092

## Read from the very beginning
bin/kafka-console-consumer.sh \
    --topic order-events \
    --bootstrap-server localhost:9092 \
    --from-beginning

## Read as part of a named consumer group
bin/kafka-console-consumer.sh \
    --topic order-events \
    --bootstrap-server localhost:9092 \
    --group order-processor-group \
    --from-beginning

## Show key alongside value
bin/kafka-console-consumer.sh \
    --topic order-events \
    --bootstrap-server localhost:9092 \
    --from-beginning \
    --property print.key=true \
    --property key.separator=" | "
```

### Consumer Groups

```bash
## List all consumer groups
bin/kafka-consumer-groups.sh \
    --list \
    --bootstrap-server localhost:9092

## Describe a group — shows offsets and lag per partition
bin/kafka-consumer-groups.sh \
    --describe \
    --group order-processor-group \
    --bootstrap-server localhost:9092

## Output:
## GROUP                  TOPIC        PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
## order-processor-group  order-events  0          450             450             0
## order-processor-group  order-events  1          448             450             2  ← behind

## Reset offsets — replay all messages from the beginning
bin/kafka-consumer-groups.sh \
    --group order-processor-group \
    --topic order-events \
    --reset-offsets \
    --to-earliest \
    --execute \
    --bootstrap-server localhost:9092
```

The **LAG** column is the most important metric to monitor. It shows how many messages the group has not yet processed. High lag means the consumer is falling behind the producer — either it is too slow or producer volume has spiked.

### Quick Command Reference

| Command | What it Does |
|---|---|
| `kafka-topics.sh --create` | Create a new topic |
| `kafka-topics.sh --list` | List all topics |
| `kafka-topics.sh --describe --topic name` | Show partition details |
| `kafka-topics.sh --alter --partitions N` | Increase partition count |
| `kafka-topics.sh --delete --topic name` | Delete a topic |
| `kafka-console-producer.sh --topic name` | Send messages interactively |
| `kafka-console-consumer.sh --from-beginning` | Read all messages from start |
| `kafka-consumer-groups.sh --list` | List all consumer groups |
| `kafka-consumer-groups.sh --describe --group name` | Show offsets and lag |
| `kafka-consumer-groups.sh --reset-offsets --to-earliest` | Replay from beginning |

### Kafka UI with Docker

For day-to-day monitoring, a web UI is much more practical than CLI commands. **Kafka UI** is a free open-source dashboard showing topics, partitions, consumer groups, offsets, lag, and messages in the browser.

**Why `advertised.listeners` matters first:** By default Kafka listens on `localhost`. Docker containers cannot reach the host's `localhost` — they need the machine's actual IP address.

```bash
## Step 1 — Find your machine IP
hostname -I
## Example: 10.0.2.15

## Step 2 — Edit the Kafka config
nano config/kraft/server.properties
## Find and update:
## advertised.listeners=PLAINTEXT://10.0.2.15:9092,CONTROLLER://localhost:9093

## Step 3 — Restart Kafka
bin/kafka-server-stop.sh
bin/kafka-server-start.sh config/kraft/server.properties

## Step 4 — Run Kafka UI
docker run --rm -d \
    -p 8080:8080 \
    -e KAFKA_CLUSTERS_0_NAME=devops-network-cluster \
    -e KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=10.0.2.15:9092 \
    --name kafka-ui \
    provectuslabs/kafka-ui

## Step 5 — Open browser: http://localhost:8080

## Stop when done
docker stop kafka-ui
```

| Mistake | Fix |
|---|---|
| Used `localhost` in Docker command | Docker cannot reach host localhost — use actual machine IP |
| Kafka not restarted after config change | Config changes require a restart |
| Docker not running | `sudo systemctl start docker` |

---

## Python + Kafka - Complete Code & Configuration

### Setup

```bash
pip install kafka-python
```

### Complete Producer Example

```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    key_serializer=lambda k: k.encode('utf-8') if k else None,
    acks='all',
    enable_idempotence=True,
    compression_type='snappy',
    linger_ms=10,
    batch_size=32768
)

future = producer.send(
    topic='order-events',
    key='user-5521',
    value={
        'order_id': 'ORD-98712',
        'user_id': 'user-5521',
        'item': 'laptop-stand',
        'quantity': 2,
        'total': 49.99
    }
)

## Block until confirmed — returns partition and offset
record_metadata = future.get(timeout=10)
print(f"Sent to partition {record_metadata.partition} at offset {record_metadata.offset}")

producer.flush()
producer.close()
```

### Complete Consumer Example with Manual Commit

```python
from kafka import KafkaConsumer
import json

consumer = KafkaConsumer(
    'order-events',
    bootstrap_servers='localhost:9092',
    group_id='order-processor-group',
    auto_offset_reset='earliest',
    enable_auto_commit=False,
    value_deserializer=lambda v: json.loads(v.decode('utf-8')),
    key_deserializer=lambda k: k.decode('utf-8') if k else None,
    session_timeout_ms=10000,
    heartbeat_interval_ms=3000
)

for message in consumer:
    try:
        print(f"Partition : {message.partition}")
        print(f"Offset    : {message.offset}")
        print(f"Key       : {message.key}")
        print(f"Value     : {message.value}")

        ## Do your processing here
        process_order(message.value)

        ## Only commit after successful processing
        consumer.commit()

    except Exception as e:
        print(f"Processing failed: {e}")
        ## Do not commit — message will be re-read on restart

def process_order(order):
    print(f"Processing order {order['order_id']} for {order['user_id']}")
```

### Producer Configuration Reference

| Config | Default | Description |
|---|---|---|
| `bootstrap_servers` | — | Broker addresses — include at least 2 in production |
| `acks` | `1` | `0` = no ack, `1` = leader ack, `all` = all ISR ack |
| `retries` | `2147483647` | How many times to retry on failure |
| `batch_size` | `16384` | Max batch size per partition in bytes |
| `linger_ms` | `0` | Wait this long for more records before sending |
| `buffer_memory` | `33554432` | Total memory for buffering records |
| `compression_type` | `none` | `snappy`, `lz4`, `gzip`, or `zstd` |
| `enable_idempotence` | `False` | Prevent duplicates from retries |

### Consumer Configuration Reference

| Config | Default | Description |
|---|---|---|
| `bootstrap_servers` | — | Broker addresses |
| `group_id` | — | Consumer group name |
| `enable_auto_commit` | `True` | Auto-commit offsets periodically |
| `auto_commit_interval_ms` | `5000` | How often auto-commit runs |
| `auto_offset_reset` | `latest` | `earliest` or `latest` when no offset exists |
| `session_timeout_ms` | `10000` | Time before consumer declared dead |
| `heartbeat_interval_ms` | `3000` | How often heartbeat is sent |
| `max_poll_records` | `500` | Max records per poll call |

---

## Topic Configuration & Internals

### Retention Policies

Kafka does not delete messages after they are read. Messages are kept based on a configured retention policy.

**Delete policy (default)** — delete messages older than a threshold or when the log exceeds a size:

```bash
## Keep messages for 7 days (default)
log.cleanup.policy=delete
log.retention.hours=168
log.retention.bytes=-1          ## -1 means no size limit

## Shorter retention for high-volume topics
log.retention.hours=24
log.retention.bytes=10737418240 ## keep only last 10GB
```

**Compact policy** — keep only the latest message per key, delete older ones:

```bash
log.cleanup.policy=compact
```

Use compaction for topics representing current state — for example, user preferences where you only need the latest value, not every historical change.

### Segments

Partitions are not stored as one giant file. They are split into smaller **segment** files:

    Partition 0 on disk:
      segment-000000000000.log   (old, closed — eligible for deletion)
      segment-000000000500.log   (old, closed)
      segment-000000001100.log   ← active segment (being written to now)

| Config | Default | Meaning |
|---|---|---|
| `log.segment.bytes` | 1GB | Max size of one segment before a new one starts |
| `log.segment.ms` | 7 days | Max time before closing a segment even if not full |

Only closed segments can be deleted or compacted. The active segment is always kept regardless of retention settings.

### When to Use Each Retention Setting

| Use Case | Recommended Policy |
|---|---|
| Event streams — orders, clicks, logins | Delete — 7 days or last 50GB |
| Current state — user settings, config | Compact — keep latest per key |
| Audit logs — compliance, security | Delete — 90 days or longer |
| High-volume metrics pipeline | Delete — 24 hours |

---

## Integrations - Storm, Spark & Real-World Pipelines

### The Kafka Integration Pattern

Kafka acts as the central hub in most data pipelines. Other systems connect as producers or consumers. The two most common processing frameworks you will encounter are Apache Storm and Apache Spark Streaming.

    Data Source → Producer → Kafka → Consumer → Processing → Output

    Examples:
    App events    → Kafka → Spark Streaming → Database / Dashboard
    IoT sensors   → Kafka → Storm Topology  → Real-time alerts
    DB changes    → Kafka → Consumer        → Search index update

### Apache Storm Integration

**Apache Storm** processes data as it arrives — one message at a time — with very low latency. Storm topologies have two components:

* **Spout** — reads from a source. A Kafka spout reads from a Kafka topic and feeds messages into the topology.
* **Bolt** — processes a message and optionally passes it to the next bolt.

    Kafka + Storm flow:

    Kafka Topic
        ↓
    KafkaSpout (reads messages, emits as tuples)
        ↓
    SplitBolt (splits text into words)
        ↓
    CountBolt (counts word occurrences)
        ↓
    Output (database, alert, dashboard)

Kafka guarantees message durability. Storm guarantees processing — if a bolt fails, Storm automatically replays the message.

**Use Storm when:**

* You need sub-second latency processing individual events
* You need complex multi-stage processing pipelines
* You are processing one message at a time, not in batches

### Apache Spark Streaming Integration

**Apache Spark Streaming** collects messages over a short time window (micro-batches) and processes them as a group rather than one at a time.

    Kafka + Spark Streaming flow:

    Kafka Topic
        ↓
    Spark Streaming (batches every 2 seconds)
        ↓
    Processing (map, filter, reduce, window operations)
        ↓
    Output (HDFS, database, another Kafka topic, dashboard)

Spark reads from Kafka using `createDirectStream` — pulling directly from brokers without a receiver, guaranteeing each message is in exactly one batch.

**Use Spark Streaming when:**

* You need analytics and aggregations on streaming data
* You are already using Spark for batch processing and want to extend to streaming
* Latency of a few seconds is acceptable

### Storm vs Spark Streaming

| | Apache Storm | Apache Spark Streaming |
|---|---|---|
| Processing model | One message at a time | Micro-batches every N seconds |
| Latency | Milliseconds | Seconds |
| Best for | Real-time alerts, fraud detection | Analytics, aggregations, ML pipelines |
| Complexity | Higher | Lower — familiar Spark API |

### Real-World Pipeline Example

Here is how Kafka connects multiple systems in a production platform:

    User posts content
          ↓
    Post Service → Kafka topic: user-posts
          ↓
    ┌─────────────────────────────────────────────┐
    │ Group: moderation-service  → AI content check│
    │ Group: feed-ranking-service → update feeds   │
    │ Group: analytics-service   → update counters │
    │ Group: search-service      → update index    │
    └─────────────────────────────────────────────┘

    All four services receive every event independently.
    If search-service is slow, it falls behind but catches up without losing data.
    If moderation-service crashes, it restarts and replays from its last offset.

---

## Hands-On Lab - DevOps Network Event Platform

> 📌 **Remember:** This lab is the most important section in the module. You will build a real working system — four services communicating through Kafka — the same event-driven pattern used in production microservices. Work through every step yourself.

### What You Are Building

You will simulate the **DevOps Network** platform where services communicate through Kafka topics. When a student enrolls in a course, that event flows through Kafka to the inventory service (track seat availability), the notification service (send confirmation), and the logging service (record every action).

    Services:
    * Enrollment Service   → Producer → writes enrollment events to Kafka
    * Inventory Service    → Consumer → tracks available seats per course
    * Notification Service → Consumer → sends confirmation and full-course alerts
    * Logging Service      → Consumer → records all platform actions

    Topics:
    * course-enrollment  → new student enrollment events
    * seats-full         → course has no seats remaining
    * platform-logs      → every action from every service

### Prerequisites

* Node.js 18 or higher — check with `node -v`
* Docker installed and running — check with `docker ps`
* Kafka running on `localhost:9092` from the setup section

### Project Setup

```bash
## Create the project
mkdir devops-network-kafka
cd devops-network-kafka

npm init -y
npm install kafkajs

## Edit package.json — add these two lines:
## "type": "module",
## "scripts": { "start": "node src/index.js" }

## Create the folder structure
mkdir -p src/services src/lib src/db
touch src/index.js
touch src/lib/kafka-client.js
touch src/db/course-inventory.js
touch src/services/enrollment-service.js
touch src/services/inventory-service.js
touch src/services/notification-service.js
touch src/services/logging-service.js
```

Project structure:

    devops-network-kafka/
    ├── src/
    │   ├── db/
    │   │   └── course-inventory.js
    │   ├── lib/
    │   │   └── kafka-client.js
    │   ├── services/
    │   │   ├── enrollment-service.js
    │   │   ├── inventory-service.js
    │   │   ├── notification-service.js
    │   │   └── logging-service.js
    │   └── index.js
    ├── package.json
    └── package-lock.json

### Create the Topics

```bash
bin/kafka-topics.sh --create --topic course-enrollment \
    --partitions 3 --replication-factor 1 \
    --bootstrap-server localhost:9092

bin/kafka-topics.sh --create --topic seats-full \
    --partitions 3 --replication-factor 1 \
    --bootstrap-server localhost:9092

bin/kafka-topics.sh --create --topic platform-logs \
    --partitions 3 --replication-factor 1 \
    --bootstrap-server localhost:9092

## Verify
bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```

### Kafka Client Module

```javascript
// src/lib/kafka-client.js
import { Kafka } from 'kafkajs';

const CLIENT_ID = 'devops-network-platform';
const BROKERS = ['localhost:9092'];

export const TOPIC_COURSE_ENROLLMENT = 'course-enrollment';
export const TOPIC_SEATS_FULL = 'seats-full';
export const TOPIC_PLATFORM_LOGS = 'platform-logs';

const kafkaClient = new Kafka({ clientId: CLIENT_ID, brokers: BROKERS });

export default kafkaClient;
```

### Course Inventory

```javascript
// src/db/course-inventory.js
class CourseInventory {
    #courses;

    constructor() {
        this.#courses = new Map();
        this.#courses.set('COURSE-K8S-101', 30);
        this.#courses.set('COURSE-DOCKER-202', 25);
        this.#courses.set('COURSE-CICD-303', 20);
    }

    getSeats(courseId) {
        return this.#courses.get(courseId) ?? 0;
    }

    setSeats(courseId, count) {
        this.#courses.set(courseId, count);
    }
}

export default new CourseInventory();
```

### Enrollment Service — Producer

```javascript
// src/services/enrollment-service.js
import kafkaClient, {
    TOPIC_COURSE_ENROLLMENT,
    TOPIC_PLATFORM_LOGS
} from '../lib/kafka-client.js';

const producer = kafkaClient.producer();

const enrollStudent = async (enrollmentData) => {
    try {
        await producer.connect();

        // Send enrollment event — keyed by courseId so same course goes to same partition
        await producer.send({
            topic: TOPIC_COURSE_ENROLLMENT,
            messages: [{
                key: enrollmentData.courseId,
                value: JSON.stringify(enrollmentData)
            }]
        });

        // Log the action
        await producer.send({
            topic: TOPIC_PLATFORM_LOGS,
            messages: [{
                value: JSON.stringify({
                    service: 'enrollment-service',
                    action: 'student-enrolled',
                    courseId: enrollmentData.courseId,
                    studentId: enrollmentData.studentId
                })
            }]
        });

    } catch (err) {
        console.error('Enrollment error:', err.message);
    } finally {
        await producer.disconnect();
    }
};

export default enrollStudent;
```

### Inventory Service — Consumer and Producer

```javascript
// src/services/inventory-service.js
import kafkaClient, {
    TOPIC_COURSE_ENROLLMENT,
    TOPIC_SEATS_FULL,
    TOPIC_PLATFORM_LOGS
} from '../lib/kafka-client.js';
import courseInventory from '../db/course-inventory.js';

const consumer = kafkaClient.consumer({ groupId: 'inventory-service-group' });
const producer = kafkaClient.producer();

(async () => {
    await consumer.connect();
    await producer.connect();

    await consumer.subscribe({ topics: [TOPIC_COURSE_ENROLLMENT], fromBeginning: true });

    await consumer.run({
        eachMessage: async ({ message }) => {
            const { courseId, studentId } = JSON.parse(message.value);

            const currentSeats = courseInventory.getSeats(courseId);
            const updatedSeats = currentSeats - 1;
            courseInventory.setSeats(courseId, updatedSeats);

            // Log seat update
            await producer.send({
                topic: TOPIC_PLATFORM_LOGS,
                messages: [{
                    value: JSON.stringify({
                        service: 'inventory-service',
                        action: 'seat-decremented',
                        courseId,
                        seatsRemaining: updatedSeats
                    })
                }]
            });

            // Course is full — notify other services
            if (updatedSeats <= 0) {
                await producer.send({
                    topic: TOPIC_SEATS_FULL,
                    messages: [{ key: courseId, value: JSON.stringify({ courseId }) }]
                });

                courseInventory.setSeats(courseId, 30); // reset for demo

                await producer.send({
                    topic: TOPIC_PLATFORM_LOGS,
                    messages: [{
                        value: JSON.stringify({
                            service: 'inventory-service',
                            action: 'course-seats-full',
                            courseId
                        })
                    }]
                });
            }
        }
    });
})();
```

### Notification Service — Consumer

```javascript
// src/services/notification-service.js
import kafkaClient, {
    TOPIC_COURSE_ENROLLMENT,
    TOPIC_SEATS_FULL
} from '../lib/kafka-client.js';

const consumer = kafkaClient.consumer({ groupId: 'notification-service-group' });

const handlers = {
    'course-enrollment': ({ studentId, courseId }) =>
        console.log(`\n[Notification] Student ${studentId} enrolled in ${courseId} — confirmation sent`),

    'seats-full': ({ courseId }) =>
        console.log(`\n[Notification] Course ${courseId} is now full — waitlist email sent`)
};

(async () => {
    await consumer.connect();
    await consumer.subscribe({
        topics: [TOPIC_COURSE_ENROLLMENT, TOPIC_SEATS_FULL],
        fromBeginning: true
    });

    await consumer.run({
        eachMessage: async ({ topic, message }) => {
            const data = JSON.parse(message.value);
            handlers[topic]?.(data);
        }
    });
})();
```

### Logging Service — Consumer

```javascript
// src/services/logging-service.js
import kafkaClient, { TOPIC_PLATFORM_LOGS } from '../lib/kafka-client.js';

const consumer = kafkaClient.consumer({ groupId: 'logging-service-group' });

(async () => {
    await consumer.connect();
    await consumer.subscribe({ topics: [TOPIC_PLATFORM_LOGS], fromBeginning: true });

    await consumer.run({
        eachMessage: async ({ message }) => {
            const log = JSON.parse(message.value);
            const courseInfo = log.courseId ? ` | Course: ${log.courseId}` : '';
            console.log(`\n[Log] Service: ${log.service} | Action: ${log.action}${courseInfo}`);
        }
    });
})();
```

### Application Entry Point

```javascript
// src/index.js
import './services/inventory-service.js';
import './services/logging-service.js';
import './services/notification-service.js';

import enrollStudent from './services/enrollment-service.js';

const firstEnrollment = {
    enrollmentId: 'ENR-10021',
    studentId:    'STU-88341',
    courseId:     'COURSE-K8S-101',
    enrolledAt:   new Date().toISOString()
};

(async () => {
    await enrollStudent(firstEnrollment);
    setInterval(() => enrollStudent(firstEnrollment), 5000);
})();
```

### Running the Application

```bash
## Kafka must be running on localhost:9092
## All three topics must be created (done in the topics step above)

npm start
```

Expected terminal output:

    [Log] Service: enrollment-service | Action: student-enrolled | Course: COURSE-K8S-101
    [Log] Service: inventory-service  | Action: seat-decremented  | Course: COURSE-K8S-101
    [Notification] Student STU-88341 enrolled in COURSE-K8S-101 — confirmation sent

After enough enrollments the course fills up:

    [Log] Service: inventory-service  | Action: course-seats-full | Course: COURSE-K8S-101
    [Notification] Course COURSE-K8S-101 is now full — waitlist email sent

### Monitor in Kafka UI

Open `http://localhost:8080` if Kafka UI is running:

* **Topics** — see all three topics with message counts growing in real time
* **Consumer Groups** — see all three groups with LAG = 0 meaning they are keeping up

### What You Just Built

* A **producer** writing to multiple topics with keyed messages for partition ordering
* Three **independent consumer groups** each reading the same events without affecting each other
* A **consumer that also produces** — inventory service reads enrollments then writes to seats-full
* Full **event-driven architecture** — no service calls another service directly
* The same pattern used by real platforms at scale

> 💡 **Tip:** Try stopping the notification service and sending more enrollments. When you restart it, it will catch up from where it left off — Kafka's offset tracking working exactly as designed. Try adding a fourth service with a new `group_id` — it receives every enrollment independently without affecting any existing consumer.

---

## Interview Questions & Answers

## Apache Kafka — Interview Questions & Answers

> 📌 **Remember:** These questions cover beginner to advanced level. Work through the full Kafka module first — the answers here will make complete sense once the core concepts are clear. Each answer is written the way you should explain it in an interview: clear, direct, and with the right level of depth.

---

## Beginner Level Questions

### Q1. What is Apache Kafka and why was it created?

Apache Kafka is an open-source distributed event streaming platform. It was originally built by the engineering team at a large professional networking company to solve a real internal problem — their infrastructure was generating enormous amounts of event data from user activity, and existing messaging tools could not handle the volume or provide the low latency required for real-time processing.

The core idea was simple: create a system where event data could be published to a central log, and any number of consumers could read from that log independently and at their own pace. What started as an internal messaging layer evolved into a full streaming platform used across thousands of production systems worldwide.

Key properties Kafka was designed for:

* High throughput — handle millions of messages per second
* Low latency — process events in near real-time
* Fault tolerance — replicate data so no single failure causes data loss
* Scalability — grow horizontally by adding brokers and partitions

---

### Q2. What are the main components of Kafka?

    Kafka Architecture Overview

    Producer → writes messages
         ↓
    [ Broker Cluster ]
         ↓
    Topics → split into Partitions → stored as logs
         ↓
    Consumer ← reads messages by offset

**Broker** — a Kafka server. Stores messages in topic partitions. A cluster is a group of brokers working together. Each broker has a unique ID.

**Topic** — a named category where messages are published. Think of it as a named log. Producers write to topics. Consumers read from topics.

**Partition** — each topic is split into one or more partitions. Partitions enable parallelism — multiple consumers can read from the same topic simultaneously by each reading a different partition.

**Offset** — a sequential number that identifies each message's position within a partition. Consumers track which offset they have read up to.

**Producer** — any application that publishes messages to a Kafka topic.

**Consumer** — any application that reads messages from a Kafka topic by subscribing and tracking its offset.

**ZooKeeper / KRaft** — coordination layer that manages broker metadata, leader elections, and cluster state. ZooKeeper is the legacy approach. KRaft (Kafka Raft) is the modern built-in replacement.

---

### Q3. What is the difference between a topic, a partition, and an offset?

These three concepts form the storage model of Kafka:

    Topic: order-events
    ├── Partition 0: [msg@0] [msg@1] [msg@2] [msg@3] ...
    ├── Partition 1: [msg@0] [msg@1] [msg@2] ...
    └── Partition 2: [msg@0] [msg@1] ...

* A **topic** is the name — the logical category for a stream of messages
* A **partition** is a physical ordered log stored on disk — one topic has one or more partitions
* An **offset** is the position number of a message within a partition — it starts at 0 and increases with every new message

Each message is uniquely identified by three things: `topic + partition + offset`. A consumer tracks its position by storing its last-read offset per partition.

---

### Q4. What is a producer and what is a consumer in Kafka?

A **producer** is any application that writes data into Kafka. It connects to a broker, picks a topic, and sends messages. The producer decides which partition to send each message to — either randomly (round-robin) or by key (deterministic hashing).

A **consumer** is any application that reads data from Kafka. It subscribes to one or more topics, connects to the broker, and pulls messages by polling. The consumer tracks its own position using offsets — Kafka does not push data to consumers.

This pull model is important: the consumer controls the pace. If a consumer is slow, it simply reads behind without blocking or affecting the producer or other consumers.

---

### Q5. What is a consumer group and how does it work?

A consumer group is a set of consumer instances that share the same `group_id`. Kafka automatically divides partitions among the consumers in a group so that each partition is read by exactly one consumer at a time.

    Topic: platform-events (6 partitions)
    Consumer Group: analytics-group (3 consumers)

    Partition 0 ──► Consumer A
    Partition 1 ──► Consumer A
    Partition 2 ──► Consumer B
    Partition 3 ──► Consumer B
    Partition 4 ──► Consumer C
    Partition 5 ──► Consumer C

This gives horizontal scaling — add more consumers to read faster. The limit is the partition count: you can never have more active consumers than partitions in a group.

Different groups are completely independent. Two groups reading the same topic each receive every message — they do not share or split messages between groups.

---

### Q6. What is the default maximum message size in Kafka and can it be changed?

The default maximum message size is **1MB**. This is set by the broker property `message.max.bytes`.

It can be changed, but three settings must be updated together or messages will silently fail:

| Property | Side | Controls |
|---|---|---|
| `message.max.bytes` | Broker | Max message size the broker accepts from producers |
| `replica.fetch.max.bytes` | Broker | Max message size replicated between brokers |
| `fetch.message.max.bytes` | Consumer | Max message size the consumer can receive |

If only one is changed and not the others, either the message is rejected by the broker, replication fails, or the consumer cannot read it.

---

### Q7. Is Kafka synchronous or asynchronous by default?

Kafka is **asynchronous by default**. When a producer sends a message, it does not wait for the broker to confirm receipt before continuing. This is what gives Kafka its high throughput.

The behaviour is controlled by the `acks` setting:

| acks value | Behaviour | Use case |
|---|---|---|
| `0` | No acknowledgment — fire and forget | Metrics, non-critical data |
| `1` (default) | Wait for leader partition to write | Balanced — most use cases |
| `all` or `-1` | Wait for all ISR replicas to write | Financial data, audit logs |

Setting `acks=all` makes the producer behave synchronously (from a durability perspective) — it waits until all replicas confirm before moving on.

---

### Q8. What is geo-replication in Kafka and how is it done?

Geo-replication means copying data from one Kafka cluster to another cluster in a different data centre or cloud region. This is different from normal replication, which happens within a single cluster.

It is used for:

* Disaster recovery — if one region goes down, another region has a full copy
* Data localisation — serving consumers from the nearest region
* Cross-team or cross-organisation data sharing

Kafka provides a built-in tool called **MirrorMaker** for this purpose. MirrorMaker runs as a consumer on the source cluster and a producer on the destination cluster — it reads every message from the source and writes it to the destination. Topic names must match between source and destination clusters.

---

### Q9. What is the retention period in Kafka and what is its purpose?

The retention period defines how long Kafka keeps messages in a topic regardless of whether they have been consumed.

By default, messages are kept for **7 days** (168 hours). After the retention period, messages are deleted automatically to free up disk space.

This means:

* A consumer that was offline for 3 days can still catch up — all messages are still there
* A consumer that was offline for 10 days (longer than 7-day retention) will miss some messages
* Kafka is not a permanent database — it is a time-bounded buffer

Retention can be configured per topic by time (`log.retention.hours`) or by size (`log.retention.bytes`). Setting `log.retention.bytes=-1` means no size limit.

---

### Q10. What are the advantages of using a Kafka cluster over a single broker?

A single broker is a single point of failure. A cluster of brokers provides:

* **High availability** — if one broker goes down, other brokers still hold replicas of its partitions and continue serving requests
* **Load distribution** — partition leaders are spread across brokers so no single machine handles all reads and writes
* **Scalability** — add more brokers to increase total storage and throughput capacity
* **Replication** — each partition is copied to multiple brokers, so hardware failure does not cause data loss

The minimum recommended cluster size is **3 brokers**. With 3 brokers and a replication factor of 3, one broker can fail completely and the cluster continues without interruption.

---

## Intermediate Level Questions

### Q11. Explain the concept of Leader and Follower in Kafka.

Every partition has exactly one **leader** and zero or more **followers** (replicas).

    Partition 0 — Replication Factor 3

    Broker 1: [ Leader   ] ← All reads and writes go here
    Broker 2: [ Follower ] ← Replicates from leader
    Broker 3: [ Follower ] ← Replicates from leader

* The **leader** handles all produce and consume requests for that partition
* **Followers** passively replicate the leader — they do not serve client requests
* If the leader fails, one follower is automatically elected as the new leader
* This election is managed by the cluster controller (previously ZooKeeper, now KRaft)

This design means reads and writes are always fast (single broker contact per partition) while replication provides fault tolerance behind the scenes.

---

### Q12. What is ISR in Kafka? When does a broker leave the ISR?

**ISR stands for In-Sync Replica.** It is the set of replicas that are fully caught up with the leader's partition log.

    Leader offset: 500

    ISR:
      Broker 1 (Leader) — offset 500 ✓
      Broker 2 (Follower) — offset 500 ✓  ← in ISR
      Broker 3 (Follower) — offset 498 ✓  ← still in ISR (within tolerance)

    Non-ISR (lagging too far):
      Broker 4 (Follower) — offset 350 ✗  ← removed from ISR

A broker is removed from the ISR when it falls too far behind the leader — controlled by `replica.lag.time.max.ms`. If a follower has not fetched from the leader within this time window, it is considered out of sync and removed.

Why ISR matters: when `acks=all` is set, the producer only gets an acknowledgment once all replicas **in the ISR** have written the message. If a slow replica is removed from ISR, it does not block acknowledgment — only healthy, synced replicas count.

---

### Q13. What is the role of ZooKeeper in Kafka?

ZooKeeper was the external coordination service that Kafka relied on before version 2.8. It handled:

* **Leader election** — choosing which broker is the leader for each partition
* **Cluster membership** — tracking which brokers are alive
* **Topic configuration** — storing topic and partition metadata
* **Consumer offset storage** — in very old versions, offsets were stored in ZooKeeper (now stored in Kafka itself)

> ⚠️ **Security:** ZooKeeper is now deprecated. Kafka 3.x and above uses KRaft (Kafka Raft), which is built into Kafka itself. New deployments should always use KRaft mode. ZooKeeper knowledge is still relevant for maintaining legacy systems.

KRaft removes the external dependency entirely — Kafka manages its own metadata through an internal Raft consensus protocol, making the system simpler to operate and scale.

---

### Q14. What are the four core APIs in Kafka?

**Producer API** — allows an application to publish messages to one or more Kafka topics. Handles serialisation, partitioning, batching, and retry logic.

**Consumer API** — allows an application to subscribe to topics and consume the stream of messages. Handles offset tracking, group coordination, and rebalancing.

**Streams API** — allows an application to act as both a consumer and a producer simultaneously. It reads from input topics, processes the data (filter, aggregate, join), and writes results to output topics. This is the Kafka-native stream processing library.

**Connect API** — a framework for building reusable connectors that import data into Kafka from external systems (databases, file systems, cloud services) or export data from Kafka to external systems. Connectors are configurable without writing code.

---

### Q15. What is load balancing in Kafka and how does it work?

Load balancing in Kafka happens at the partition level in two ways:

**Producer side** — when a message has no key, the producer distributes messages across partitions using round-robin or a sticky partition strategy. This spreads write load evenly across all partition leaders.

**Consumer side** — partition assignment within a consumer group distributes read load across consumer instances. Each consumer handles a subset of partitions.

**Broker side** — partition leaders are distributed across brokers by Kafka's partition reassignment mechanism. If one broker is heavily loaded, partition leaders can be moved to other brokers.

    5 partitions across 3 brokers (balanced assignment):

    Broker 1: Leader P0, Leader P3, Follower P1
    Broker 2: Leader P1, Leader P4, Follower P0
    Broker 3: Leader P2, Follower P3, Follower P4

If a leader broker fails, its followers on other brokers take over as leaders — this is the automatic failover mechanism.

---

### Q16. What is exactly-once delivery in Kafka and how is it achieved?

Kafka supports three delivery guarantees:

| Guarantee | Meaning | Risk |
|---|---|---|
| At-most-once | Message delivered zero or one time | Data loss possible |
| At-least-once | Message delivered one or more times | Duplicates possible |
| Exactly-once | Message delivered exactly one time | No data loss, no duplicates |

Exactly-once is the hardest to achieve. Kafka supports it through two mechanisms:

**Idempotent producer** — set `enable.idempotence=True`. The broker assigns each producer a unique ID and a sequence number to each message. If a retry sends a duplicate, the broker detects it and discards it.

**Transactions** — for end-to-end exactly-once across multiple topics (read-process-write), use Kafka transactions. The producer wraps all writes in a transaction. Either all succeed or all are rolled back — no partial state reaches consumers.

```python
## Idempotent producer setup
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    enable_idempotence=True,
    acks='all'
)
```

---

### Q17. What is consumer lag and how is it monitored?

Consumer lag is the gap between the latest message in a partition and the last message the consumer has processed.

    Partition 0:
    Producer offset (latest): 1000
    Consumer offset (current): 850
    Lag = 150

Lag of 0 means the consumer is fully caught up. Lag growing over time means the consumer is processing slower than the producer is writing — this will eventually cause the consumer to fall very far behind.

Lag is the primary metric to watch in production. To check it from the CLI:

```bash
bin/kafka-consumer-groups.sh \
    --describe \
    --group my-service-group \
    --bootstrap-server localhost:9092

## Output shows:
## PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
## 0          850             1000            150  ← falling behind
## 1          920             921             1    ← healthy
```

In production, consumer lag is tracked using monitoring tools that alert when lag crosses a threshold.

---

### Q18. What is MirrorMaker in Kafka?

MirrorMaker is a tool included with Kafka for replicating data between two separate Kafka clusters. It is used when a single cluster is not enough — for example, when data must be copied to another data centre for disaster recovery, or to another team's cluster for data sharing.

    Source Cluster (Region A)          Destination Cluster (Region B)
    ─────────────────────────          ───────────────────────────────
    Topic: user-events                 Topic: user-events (mirrored copy)
         ↓                                  ↑
    MirrorMaker Consumer ──────────► MirrorMaker Producer

MirrorMaker runs as a Kafka consumer on the source and a Kafka producer on the destination. It reads every message from the source topic and writes it to the same-named topic on the destination. Partition keys are preserved so ordering within partitions is maintained.

---

### Q19. What are the disadvantages of Kafka?

* **Message tweaking degrades performance** — Kafka is optimised for append-only writes. Any logic that modifies messages after writing (like updating a record) is inefficient and not Kafka's intended use case.
* **No wildcard topic subscriptions** — a consumer must specify exact topic names. There is no pattern matching like `orders-*` without custom tooling.
* **Large messages hurt throughput** — compressing and decompressing large messages on both the broker and consumer sides reduces the throughput advantage that Kafka is known for.
* **No built-in request-reply pattern** — Kafka is designed for one-directional streaming. Implementing a request-reply (ask a question, wait for an answer) pattern requires significant extra work.
* **Operational complexity** — configuring, tuning, and monitoring a Kafka cluster requires solid understanding of its internals. Default settings are not always correct for every workload.
* **No native monitoring UI** — Kafka ships with CLI tools only. A web UI for monitoring requires third-party tools.

---

### Q20. What are some use cases where Kafka is not a good fit?

* **Simple queues with low volume** — if you only need to pass a few messages between two services and do not need durability or replay, a lightweight message broker is simpler.
* **Request-reply communication** — Kafka is not designed for the ask-a-question, wait-for-an-answer pattern. A synchronous HTTP call or a dedicated RPC framework is more appropriate.
* **Long-term data storage** — Kafka's retention is time or size bounded. It is not a database or an archival system. Use a database or object storage for permanent records.
* **Small teams with limited operational experience** — Kafka requires proper setup, tuning, and monitoring. For teams without the capacity to manage it, a managed cloud queue service may be more practical.
* **Highly complex message routing logic** — if routing rules are intricate and change frequently, a purpose-built message broker with rule engines may be easier to manage.

---

## Advanced Level Questions

### Q21. What is a Kafka controller and what does it do?

The controller is one elected broker in the cluster that takes on extra responsibilities beyond storing messages. There is exactly one active controller at any time.

The controller is responsible for:

* **Leader election** — when a partition's leader broker fails, the controller selects a new leader from the ISR and notifies all other brokers
* **Partition reassignment** — when new brokers are added or topics are altered, the controller coordinates moving partition replicas
* **Broker monitoring** — the controller watches for brokers joining or leaving the cluster and reacts accordingly
* **Metadata management** — the controller maintains the authoritative view of cluster state and propagates updates to other brokers

In KRaft mode, a group of brokers act as a Raft quorum to elect the active controller, making the controller itself fault tolerant without ZooKeeper.

---

### Q22. How does Kafka achieve exactly-once messaging during stream processing?

For stream processing (read from one topic, process, write to another topic), exactly-once requires transactions.

```python
## Producer with transactions enabled
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    transactional_id='payment-processor-1',
    enable_idempotence=True,
    acks='all'
)

producer.init_transactions()

try:
    producer.begin_transaction()

    ## Read from input topic (outside this block)
    ## Process message
    ## Write result
    producer.send('processed-payments', key=b'user-5521', value=b'payment-confirmed')

    producer.commit_transaction()
except Exception as e:
    producer.abort_transaction()
```

The key guarantee: consumers reading the output topic with `isolation.level=read_committed` will only see messages from committed transactions. Messages from aborted transactions are invisible to them.

    Flow:
    Input topic → Consumer reads msg
         ↓
    Producer begins transaction
         ↓
    Producer writes result to output topic
         ↓
    Producer commits offset + transaction atomically
         ↓
    Output topic shows committed message only

---

### Q23. How does partition assignment work inside a consumer group?

When consumers in a group join, the **group coordinator** broker runs an assignment algorithm to distribute partitions. The default strategy is **RangeAssignor**, but others exist:

| Strategy | How it works | Best for |
|---|---|---|
| RangeAssignor | Partitions assigned by range per topic | Simple setups |
| RoundRobinAssignor | Partitions spread evenly across all consumers | Even load distribution |
| StickyAssignor | Minimises partition movement during rebalance | Stateful consumers |
| CooperativeStickyAssignor | Non-blocking rebalance — consumers keep reading during reassignment | Low-latency requirements |

The assignment happens during a **rebalance**. In a standard rebalance, all consumers stop reading until the new assignment is published. CooperativeStickyAssignor avoids this full stop by reassigning only the partitions that actually need to move.

---

### Q24. What are the different ways Kafka stores data and what is log compaction?

Kafka stores data in two modes, configured per topic:

**Delete policy (default)** — messages older than the retention period or beyond the size limit are permanently deleted. Old data is gone. Used for event streams where historical data beyond a certain age has no value.

**Compact policy** — Kafka keeps only the latest message for each unique key. Older messages with the same key are deleted. The log is compacted periodically in the background.

    Before compaction:
    key=user-501 value={"plan":"free"}
    key=user-501 value={"plan":"pro"}
    key=user-501 value={"plan":"enterprise"}   ← latest

    After compaction:
    key=user-501 value={"plan":"enterprise"}   ← only this survives

Use compaction when the topic represents **current state** — for example, the current settings for each user, or the current inventory count for each product. A consumer starting fresh can replay the compacted topic and get a complete view of the latest state for every key without processing every historical change.

---

### Q25. What is the role of `acks`, `retries`, and `idempotence` in producer reliability?

These three settings work together to control producer reliability:

**`acks`** — how many brokers must confirm a write before the producer considers it done:
* `acks=0` — send and forget, maximum speed, no guarantee
* `acks=1` — leader confirms, fast, leader failure before replication = data loss
* `acks=all` — all ISR replicas confirm, safest, slightly slower

**`retries`** — how many times the producer retries a failed send. Default is effectively unlimited in modern Kafka. Without idempotence, retries can create duplicate messages if the broker received the message but the ack was lost in transit.

**`enable_idempotence=True`** — assigns each producer a unique ID and each message a sequence number. The broker detects and discards duplicates from retries. Must be used with `acks=all` and `retries > 0`. This is the recommended setting for any data where duplicates would cause problems.

```python
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    acks='all',
    enable_idempotence=True,
    retries=5
)
```

---

### Q26. How does Kafka handle large messages?

By default Kafka is designed for small messages — 1MB or under. Sending large messages requires changing multiple settings in sync:

```bash
## broker config (server.properties)
message.max.bytes=10485760          ## 10MB — max from producer
replica.fetch.max.bytes=10485760    ## 10MB — max during replication
```

```python
## consumer config
consumer = KafkaConsumer(
    'large-files-topic',
    bootstrap_servers='localhost:9092',
    fetch_max_bytes=10485760,         ## 10MB — max consumer fetch
    max_partition_fetch_bytes=10485760
)
```

> 💡 **Tip:** The better approach for truly large payloads (images, videos, documents) is the **claim check pattern** — store the large payload in object storage (S3, MinIO) and send only the reference URL as the Kafka message. The consumer fetches the actual payload from storage. This keeps Kafka fast and avoids the performance penalty of compressing and replicating large binary blobs through every broker.

---

### Q27. How is multi-tenancy achieved in Kafka?

Multi-tenancy means multiple teams or applications sharing the same Kafka cluster safely — without one team's traffic affecting another.

Kafka supports multi-tenancy through:

**Authentication** — who is allowed to connect. Kafka supports SASL/PLAIN, SASL/SCRAM, and mTLS (mutual TLS) to verify identity before any broker access is granted.

**Authorisation (ACLs)** — what each authenticated identity is allowed to do. ACL rules control which users can read or write to which topics.

```bash
## Grant team-alpha write access to orders topic only
bin/kafka-acls.sh \
    --add \
    --allow-principal User:team-alpha \
    --operation Write \
    --topic orders \
    --bootstrap-server localhost:9092
```

**Quotas** — how much bandwidth each client can use. Without quotas, one high-volume producer can saturate the broker and slow down every other tenant.

```bash
## Limit team-alpha to 10MB/s produce rate
bin/kafka-configs.sh \
    --alter \
    --add-config 'producer_byte_rate=10485760' \
    --entity-type users \
    --entity-name team-alpha \
    --bootstrap-server localhost:9092
```

---

### Q28. How can FIFO (first-in, first-out) ordering be guaranteed in Kafka?

Kafka guarantees ordering **within a single partition** — messages written to a partition are always read in the exact order they were written. There is no ordering guarantee across partitions.

To achieve FIFO for a specific set of messages:

* Use a **message key** — all messages with the same key always go to the same partition due to key hashing. This ensures strict ordering per key.
* Set `max.in.flight.requests.per.connection=1` on the producer — ensures messages are sent one at a time, preventing out-of-order delivery from parallel in-flight requests (without idempotence enabled)
* Enable `enable_idempotence=True` — allows up to 5 in-flight requests while still guaranteeing order, which gives better throughput

```python
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    enable_idempotence=True          ## maintains ordering with retries
)

## All messages for order-8821 go to the same partition
producer.send('order-events', key=b'order-8821', value=b'{"status":"created"}')
producer.send('order-events', key=b'order-8821', value=b'{"status":"paid"}')
producer.send('order-events', key=b'order-8821', value=b'{"status":"shipped"}')
```

The consumer reading that partition will always see: created → paid → shipped.

---

### Q29. What happens when the group coordinator detects a consumer has failed?

When a consumer in a group stops sending heartbeats for longer than `session.timeout.ms`, the group coordinator declares it dead and triggers a rebalance.

    Step 1: Consumer C stops sending heartbeats
    Step 2: session.timeout.ms (10 seconds default) elapses
    Step 3: Group coordinator marks Consumer C as dead
    Step 4: Rebalance triggered — all consumers pause
    Step 5: Group coordinator reassigns Consumer C's partitions to remaining consumers
    Step 6: All consumers receive new assignment and resume reading

During the rebalance pause, no messages are consumed. This is why keeping `session.timeout.ms` at a reasonable value matters — too low means false positives causing unnecessary rebalances; too high means a real failure takes a long time to recover from.

> 🔴 **Common Mistake:** Setting `session.timeout.ms` too low (under 6 seconds) causes rebalances triggered by normal GC pauses or momentary slowdowns in the consumer application. This makes the group unstable. The recommended ratio is: `heartbeat.interval.ms` = one third of `session.timeout.ms`.

---

### Q30. What is Kafka's pub-sub model and how does it compare to a traditional message queue?

**Traditional message queue (point-to-point):**

    Producer → Queue → Consumer A   (message removed after delivery)

* Message is destroyed once consumed
* Only one consumer receives each message
* No replay — once consumed, gone

**Kafka pub-sub model:**

    Producer → Topic → Consumer Group A (reads independently)
                    → Consumer Group B (reads independently)
                    → Consumer Group C (reads independently)

* Message is kept for the retention period regardless of who has read it
* Multiple consumer groups each receive every message independently
* Replay is possible — consumers can reset their offset to re-read past messages

The practical difference: with a traditional queue, adding a new downstream system means the producer must send to a new queue. With Kafka, a new consumer group simply subscribes and starts reading — the producer does not change at all.

---

### Q31. What are the different Kafka delivery guarantees and when would you use each?

**At-most-once** — messages may be lost but will never be duplicated. The consumer commits the offset before processing. If the consumer crashes mid-processing, the message is marked as consumed even though it was never fully processed.

* Use when: loss is acceptable — metrics, non-critical telemetry, analytics approximations

**At-least-once** — messages are never lost but may be processed more than once. The consumer commits only after successful processing. If it crashes and restarts, it re-reads and re-processes some messages.

* Use when: loss is unacceptable but duplicates can be handled — most logging, event tracking, notifications (with idempotent processing logic)

**Exactly-once** — messages are processed exactly one time, no loss, no duplicates. Requires idempotent producers and Kafka transactions.

* Use when: correctness is critical — payment processing, inventory updates, financial records

> 📌 **Remember:** Exactly-once is the most expensive in terms of latency and complexity. Choose at-least-once with idempotent consumer logic as the pragmatic default for most systems.

---

### Q32. How does Kafka's replication work and what is the replication factor?

When a topic is created with a replication factor of N, every partition in that topic is copied to N different brokers.

    Topic: transactions — Replication Factor 3, 3 Partitions

    Partition 0: Leader on Broker 1, Replica on Broker 2, Replica on Broker 3
    Partition 1: Leader on Broker 2, Replica on Broker 3, Replica on Broker 1
    Partition 2: Leader on Broker 3, Replica on Broker 1, Replica on Broker 2

How replication works:
* All writes go to the partition leader
* Followers continuously fetch new messages from the leader and store them locally
* Once a follower has written a message, it is counted in the ISR
* Only ISR replicas count toward `acks=all` acknowledgment

If Broker 1 fails, the partition 0 leader role immediately transfers to either Broker 2 or Broker 3 — whichever is in the ISR. Clients reconnect transparently.

The formula for fault tolerance: with a replication factor of N, the cluster can survive N-1 broker failures without any data loss.

---

### Q33. What is the difference between Kafka and a traditional relational database for storing events?

| | Kafka | Relational Database |
|---|---|---|
| Write model | Append-only log | Update in place |
| Read model | Sequential by offset | Random access by index |
| History | All events preserved (within retention) | Current state only (unless audit table built separately) |
| Throughput | Millions of writes per second | Thousands of writes per second |
| Consumers | Unlimited — each group reads independently | Single reader bottleneck |
| Replay | Yes — reset consumer offset | No — past state is overwritten |
| Use case | Event streams, pipelines, messaging | Structured queries, transactions, current state |

Kafka and databases serve different purposes and are often used together: Kafka captures and streams every event; a database stores the current derived state that the consumer has computed from those events.

---

### Q34. What is serialisation in Kafka and why does it matter?

Kafka stores every message as raw bytes. It has no knowledge of whether the content is a string, a number, a JSON document, or any other structure. Serialisation is the process of converting your data into bytes before writing to Kafka. Deserialisation is the reverse — converting bytes back into usable data when reading.

    Python dict → serialise (JSON encoder) → bytes → Kafka broker
    Kafka broker → bytes → deserialise (JSON decoder) → Python dict

If the producer serialises as JSON and the consumer tries to deserialise as Avro, the consumer crashes. Producer and consumer must agree on the format.

Common formats and when to use them:

| Format | Readable | Schema Enforced | Size | Recommended For |
|---|---|---|---|---|
| String | Yes | No | Large | Simple text, debugging |
| JSON | Yes | No | Large | General use, APIs |
| Avro | No | Yes | Small | Production at scale |
| Protobuf | No | Yes | Very small | Performance-critical systems |

Schema Registry solves the format agreement problem at scale — producers register their schema, consumers validate against it, and breaking changes are caught before they reach production.

---

### Q35. What are the core Kafka tools available from the command line?

Kafka ships with a set of shell scripts in the `bin/` directory:

| Tool | What it does |
|---|---|
| `kafka-topics.sh` | Create, list, describe, alter, and delete topics |
| `kafka-console-producer.sh` | Send messages to a topic interactively |
| `kafka-console-consumer.sh` | Read messages from a topic |
| `kafka-consumer-groups.sh` | List groups, show offsets and lag, reset offsets |
| `kafka-configs.sh` | View and update broker and topic configuration |
| `kafka-acls.sh` | Manage access control rules |
| `kafka-log-dirs.sh` | Check disk usage per topic and partition |
| `kafka-producer-perf-test.sh` | Benchmark producer throughput |
| `kafka-consumer-perf-test.sh` | Benchmark consumer throughput |
| `kafka-storage.sh` | Initialise KRaft storage (one-time setup) |
| `kafka-server-start.sh` | Start a Kafka broker |
| `kafka-server-stop.sh` | Stop a Kafka broker |

---

### Q36. How does Kafka integrate with stream processing frameworks?

Kafka is often the input source and output destination for stream processing systems. Two common frameworks:

**Apache Storm** — processes one message at a time with very low latency (milliseconds). A Kafka spout reads messages and feeds them into a topology of bolts that process and route data.

    Kafka Topic → KafkaSpout → Bolt (parse) → Bolt (enrich) → Bolt (alert) → Output

Best for: real-time fraud detection, live alerting, per-event processing.

**Apache Spark Streaming** — collects messages over a short window (seconds) and processes them as a micro-batch. More familiar API for teams already using Spark.

    Kafka Topic → Spark Streaming → Batch (every 5s) → Aggregate → Database / Dashboard

Best for: windowed analytics, aggregations, feeding ML models, joining streams with batch data.

Both frameworks read from Kafka using consumer groups, so they benefit from all of Kafka's durability and replay capabilities.

---

### Q37. What is the difference between `auto.offset.reset=earliest` and `auto.offset.reset=latest`?

This setting controls where a consumer starts reading when it has no previously committed offset — either because it is a brand new consumer group or because its old offsets have expired.

| Value | Behaviour |
|---|---|
| `earliest` | Start reading from the very first message available in the partition |
| `latest` | Start reading only from new messages arriving after the consumer connects |

    Partition 0 messages: [0][1][2][3][4][5][6][7][8][9] ← 10 messages exist

    New consumer group connects:
    earliest → starts at offset 0 (reads all 10 existing messages)
    latest   → starts at offset 10 (reads only messages arriving from now on)

When to use each:

* `earliest` — when you want to process historical data, rebuild state, or catch up from the beginning. Safe default for new services.
* `latest` — when historical data is irrelevant and you only care about live events. Use for real-time dashboards or live alerting.

---

### Q38. What is the Kafka Connect framework and when would you use it?

Kafka Connect is a framework for moving data between Kafka and external systems without writing custom producer or consumer code. It runs connectors — pre-built, configurable plugins — that handle the integration logic.

    External System → Source Connector → Kafka Topic
    Kafka Topic → Sink Connector → External System

**Source connectors** pull data into Kafka:
* Database CDC (change data capture) — every row insert, update, delete becomes a Kafka message
* File system — new lines in a log file become messages
* Cloud storage — new objects trigger events

**Sink connectors** push data from Kafka to external systems:
* Database — write every message into a table row
* Search index — index every message for full-text search
* Object storage — archive all messages to files

When to use Connect: when you need a standard integration (database to Kafka, Kafka to database) and do not want to maintain custom code. The connector handles schema discovery, error handling, offset tracking, and restart recovery automatically.

---

### Q39. What is the role of the consumer in a Kafka architecture?

The consumer is the downstream half of every Kafka-based system. Its responsibilities are:

* **Subscribe** to one or more topics
* **Poll** the broker at regular intervals to fetch available messages
* **Track position** via offsets — knowing which messages have been processed
* **Commit offsets** — recording progress so a restart does not reprocess already-handled messages
* **Process messages** — applying business logic to each message
* **Handle failures** — deciding whether to retry, skip, or dead-letter failed messages

A consumer belongs to a consumer group. The group determines which partitions this consumer instance reads. Adding more consumer instances to a group scales read throughput up to the partition count limit.

The consumer's offset management is the key to Kafka's flexibility: by resetting or moving offsets, a consumer can replay events, skip ahead, or process from any arbitrary point in history.

---

### Q40. What are real-world production systems that use Kafka?

Kafka is used across industries wherever high-volume event streaming is needed:

**Social and content platforms** — activity streams such as post views, clicks, follows, and comments. Each action is a Kafka event consumed by feed ranking, notification, and analytics services independently.

**Financial services** — payment events, transaction records, and fraud signals. The durability and exactly-once guarantees make it appropriate for systems where data loss is not acceptable.

**E-commerce and logistics** — order events, inventory updates, shipment tracking. Consumer groups allow order management, warehouse, notification, and analytics systems to each read the same order event without coupling.

**Streaming media platforms** — playback events, watch history, recommendation model updates. High-throughput consumer behaviour data drives real-time recommendation engines.

**IoT and telemetry** — sensors, devices, and infrastructure components publishing metrics. Kafka acts as the ingest layer before data is processed and stored.

**DevOps and monitoring** — deployment events, application logs, infrastructure metrics. Kafka feeds monitoring dashboards, alert systems, and log archives from a single stream.

> 💡 **Tip:** In an interview, link Kafka's features to the specific use case. High throughput → social activity streams. Durability → financial records. Consumer groups → multiple independent downstream services. Replay → rebuilding a search index or ML training dataset.

---

