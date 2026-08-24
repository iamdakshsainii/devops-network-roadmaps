---
title: "AWS Databases for Cloud Engineers"
slug: "aws-databases-for-cloud-engineers"
tags: "RDS,AURORA,DYNAMODB,ELASTICACHE,DATABASE-SELECTION,AWS-DATABASES"
description: "Learn RDS, Aurora, DynamoDB, ElastiCache, DocumentDB, and Neptune - and how to pick the right AWS database for any workload."
primaryKeyword: "aws databases"
---

## Understanding How to Choose the Right AWS Database

### Why picking the wrong database is an expensive mistake

It is 3 AM at a fintech startup in Bengaluru. The on-call engineer gets paged. The trading ledger table has grown to 40 million rows and every SELECT with a JOIN across three tables now takes 8 seconds. The team chose DynamoDB two years ago because "NoSQL scales better." Nobody asked whether the access pattern needed joins and transactions in the first place. It did. Now a migration that should have taken a week at the start takes a quarter, live, under load.

This is not a rare story. Database selection mistakes are some of the most expensive mistakes in system design because they surface late, after the schema is baked into every service that touches it.

* Wrong choice at design time -> works fine at low scale -> breaks at real scale
* Fixing it later means a live migration, not a config change
* The fix always costs more the longer you wait to make it

> 📌 **Remember:** The question is never "which database is best." It is "what is the shape of my data, and how will it be accessed."

### The three questions that decide your database

Before opening the AWS console, answer these for your workload:

* **Does the data have relationships that need joins?** A trading ledger, an orders-to-line-items structure, anything with foreign keys pointing at other tables -> relational.
* **What is the access pattern?** Single-key lookups at massive scale (get user by ID) behave completely differently from ad-hoc reporting queries (sum revenue by region by month).
* **What are the consistency and latency requirements?** A bank balance needs strong consistency. A social media like-counter can be eventually consistent and nobody notices.

    Data has joins + needs transactions?
      -> RDS or Aurora

    Key-value or JSON, single-key lookups, massive scale?
      -> DynamoDB

    Need to reduce load on an existing database with caching?
      -> ElastiCache

    MongoDB-compatible documents, complex nested queries?
      -> DocumentDB

    Relationships between entities matter more than the entities themselves?
      -> Neptune

Every service covered in this module maps to one of these five answers. Get the answer right and the rest of your architecture gets simpler. Get it wrong and every layer above the database inherits the pain.

The single question underneath all of this: **what are the application's access patterns?** Everything else - schema design, index choices, which service to pick - flows from that answer.

| Requirement | Likely choice |
|:---|:---|
| SQL, joins, ACID transactions | RDS or Aurora |
| Managed relational, higher performance, less ops overhead | Aurora |
| Key-value or JSON, massive scale, single-key lookups | DynamoDB |
| Shared cache or session store in front of an existing database | ElastiCache |
| DynamoDB-specific item and query caching, no code changes | DAX |
| MongoDB-compatible document workload | DocumentDB |
| Deep relationship or graph traversal | Neptune |

### How this connects to the bigger picture

A production system rarely uses just one database. A Swiggy-style food delivery platform might run RDS for the orders and billing ledger (needs transactions), DynamoDB for real-time delivery partner location updates (needs massive write throughput at low latency), and ElastiCache for the restaurant menu cache (needs microsecond reads on data that barely changes). Choosing per-workload, not per-company, is the senior engineer mindset this module builds toward.

---

## Configuring Amazon RDS for Production Workloads

### What RDS actually manages for you

A team spins up PostgreSQL directly on an EC2 instance. Six months in, the engineer who set it up has left. Nobody knows the backup schedule, the failover has never been tested, and a disk-full error at 2 AM takes the whole app down because there was no standby.

**RDS (Relational Database Service)** is a managed service for standard SQL databases. AWS handles provisioning, OS patching, backups, monitoring, and failover. You manage the schema and the queries. You cannot SSH into an RDS instance - that boundary is the whole point.

* **Supported engines:** PostgreSQL, MySQL, MariaDB, Oracle, Microsoft SQL Server, IBM DB2, and Aurora
* Storage Auto Scaling grows your volume automatically when free space runs low
* Automated backups with point-in-time restore up to 35 days
* Encryption at rest with KMS; TLS/SSL is available and recommended for connections in transit, not automatically enforced on every connection by default
* IAM Authentication and integration with Secrets Manager for credential rotation

> 📌 **Remember:** RDS gives up OS-level access in exchange for AWS managing patching, backups, and failover. If you need OS access on Oracle or SQL Server specifically, RDS Custom exists for that narrow case.

### Why Read Replicas and Multi-AZ solve different problems

This is the single most confused pair of concepts in RDS, and it shows up constantly in interviews.

A **Read Replica** is an asynchronous copy of your primary database. It exists to take read traffic off the primary so writes stay fast.

* Up to 15 Read Replicas per instance, same AZ, different AZ, or different Region
* Replication is ASYNC - there is a small lag, replicas are eventually consistent
* Replicas serve SELECT only, never INSERT, UPDATE, or DELETE
* Same-region replicas have no data transfer cost; cross-region replicas do

**Multi-AZ** is a synchronous standby in a different Availability Zone that exists purely for disaster recovery. It serves no traffic during normal operation.

    Read Replicas -> scale READ performance (ASYNC, up to 15 replicas)
    Multi-AZ      -> disaster recovery and failover (SYNC, standby only)

> 🔴 **Common Mistake:** Engineers assume Multi-AZ improves read performance because there is a "second instance sitting there." It does not serve any traffic under normal conditions - it exists only to fail over to. If you need both read scaling and disaster recovery, you need Read Replicas AND Multi-AZ together, not one instead of the other.

### Backups - automated versus manual

    Automated backups:
      Daily full backup during the maintenance window
      Transaction logs backed up every 5 minutes
      Restore to any point in time from 5 minutes ago to 35 days back
      Retention: 1 to 35 days (0 disables PITR entirely)

    Manual snapshots:
      Triggered by you, retained until you delete them
      Take one before any schema migration - if it fails, restore and retry

> ⚠️ **Security:** Setting backup retention to 0 does not just skip daily backups - it disables point-in-time recovery completely. For production, choose a retention period based on your recovery point and recovery time objectives (RPO/RTO); 7 days is a reasonable starting point for many workloads, not a universal rule.

### Managing connections at scale with RDS Proxy

A team moves their backend to Lambda. Traffic spikes and Lambda scales from 0 to a thousand concurrent executions in seconds. Each invocation opens its own database connection. A `db.t3.micro` supports roughly 85 concurrent connections. The database starts rejecting connections and the app goes down - not because the database is overloaded on queries, but because it ran out of connection slots.

**RDS Proxy** sits between your application and the database and pools connections, so many application-side connections share a much smaller number of actual database connections.

```text
Without RDS Proxy:
  1,000 Lambda invocations -> 1,000 DB connections -> limit exceeded -> failures

With RDS Proxy:
  1,000 Lambda invocations -> connect to Proxy -> Proxy holds ~20 DB connections
  -> database is never overwhelmed
```

* Reduces failover impact - the Proxy can keep serving already-pooled connections while the database fails over behind it
* Enforces IAM authentication and pulls credentials from Secrets Manager instead of hardcoding them in application code
* Never publicly accessible - only reachable from inside the VPC
* Supports MySQL, PostgreSQL, MariaDB, and SQL Server on RDS, plus MySQL and PostgreSQL on Aurora

> 📌 **Remember:** RDS Proxy solves a connection-count problem, not a query-performance problem. If your database is slow because of bad queries or undersized instances, adding a Proxy will not fix that - it only helps when the bottleneck is too many simultaneous connections, which is exactly the pattern Lambda and other serverless compute produce.

---

## Building with Amazon Aurora

### Why Aurora exists when RDS already works

A team is running PostgreSQL on RDS. It works, but failover takes almost two minutes during an incident, and replica lag under load stretches into seconds - long enough that a user who just placed an order does not see it on the confirmation page. **Aurora** is AWS's own database engine, built from scratch for the cloud, compatible with PostgreSQL and MySQL wire protocols so existing drivers and queries work unchanged.

    Aurora vs Standard RDS:
      AWS benchmarks claim up to 5x MySQL throughput and 3x PostgreSQL
        throughput versus standard RDS under specific tested workloads
      Typically lower replica lag and faster failover than standard
        RDS Multi-AZ, though exact numbers depend on workload and configuration
      Storage auto-grows 10 GB at a time up to 128 TB
      6 copies of data across 3 AZs, self-healing at the storage layer
      Up to 15 Read Replicas
      Typically priced higher than equivalent standard RDS instances

AWS positions Aurora as offering higher performance and faster failover than many comparable standard RDS deployments, but actual results depend heavily on instance size, query design, concurrency, and region - treat any specific multiplier as a benchmark claim under a specific workload, not a guarantee for your workload.

**Aurora's storage architecture** is what makes this possible: 6 copies spread across 3 AZs, where only 4 of 6 copies are needed to confirm a write and 3 of 6 are needed to serve a read. That means Aurora tolerates losing entire AZs' worth of copies and keeps running.

### Writer and Reader Endpoints - why connection strings never change

Aurora gives every cluster two stable DNS endpoints that your application connects to once and never has to update, even after a failover.

    Writer Endpoint -> always points to the current master
      After failover, the SAME DNS name resolves to the new master
      Your app writes here - always

    Reader Endpoint -> load balances across all Read Replicas
      Your app reads here - always
      Add more replicas -> Reader Endpoint automatically includes them

> 💡 **Tip:** If your cluster has replicas of very different sizes - small ones for app traffic, large ones for a nightly analytics job - define a Custom Endpoint pointing only at the large replicas. This isolates the analytics team's heavy queries from your production read path completely.

### Aurora Serverless, Global Aurora, and cloning

**Aurora Serverless v2** removes instance sizing entirely. It automatically adjusts capacity based on demand and bills per second, and can use auto-pause to reduce capacity to zero when configured and supported by your engine version - a good fit for a dev environment used only during business hours, or a new product with an unknown traffic pattern.

**Aurora Global Database** replicates to up to 5 secondary regions with under 1 second of lag, and can promote a secondary to primary in under a minute during a regional failure - this is what a company like Zomato would use to keep the app usable in one region while another recovers.

**Aurora Database Cloning** creates a full staging copy of production in minutes using copy-on-write - the clone shares the same storage as production until it diverges, so creating it is nearly instant and free until changes are made.

```text
Aurora Cloning flow:
  Production cluster (unchanged, still serving live traffic)
    -> Clone created (shares same storage volume initially)
    -> Staging team runs migration test on the clone
    -> Only changed blocks are copied - production untouched throughout
```

> **Note:** Copy-on-write means the clone and the original point at the same physical data until either one writes new data. Only the changed pages get duplicated. This is why cloning a multi-terabyte Aurora cluster takes minutes instead of hours.

---

## Designing DynamoDB Tables That Scale

### What makes DynamoDB fundamentally different from RDS

A gaming company built a leaderboard on RDS. At 50,000 concurrent players, writes started queuing and latency spiked past 200ms. The access pattern was simple - get and update a score by player ID - but the relational engine was paying overhead for consistency guarantees the workload did not need.

**DynamoDB** is AWS's fully managed NoSQL database. No fixed schema, no joins, single-digit millisecond performance regardless of table size, and it scales to millions of requests per second without you provisioning anything.

    RDS (relational):
      Every row must share the same columns
      Relationships defined through joins and foreign keys
      Schema is fixed and hard to change later

    DynamoDB (NoSQL):
      Each item can have completely different attributes
      No joins between tables
      New attributes just appear on new items - no ALTER TABLE, ever

### Partition keys, sort keys, and why the choice cannot be undone

Every DynamoDB table needs a **Primary Key**, chosen at creation and never changed afterward.

* **Partition Key only** - one unique value per item, for example `UserID`
* **Partition Key + Sort Key** - the combination must be unique, for example `UserID` + `GameID`, which lets one user have many items in the same table

```text
Table: GameScores
Partition Key   Sort Key     Score   Result
(UserID)        (GameID)
rahul-001       game-42      92      Win
priya-002       game-19      14      Lose
priya-002       game-42      77      Win
```

`priya-002` appears twice because she played two different games - the UserID + GameID combination is still unique, so both items are valid in the same table.

> 🔴 **Common Mistake:** Choosing a low-cardinality partition key - like a boolean flag or a status field with only 3 possible values - creates a hot partition. All the traffic for that value lands on one physical partition while the rest sit idle, and no amount of read/write capacity fixes an architectural key choice. Pick a high-cardinality attribute like `UserID` or `OrderID`.

### GSI, LSI, and capacity modes

A **Global Secondary Index (GSI)** lets you query by an attribute other than the primary key - for example, finding all orders by `CustomerEmail` when the table's primary key is `OrderID`. A **Local Secondary Index (LSI)** shares the same partition key as the base table but uses a different sort key, and must be defined at table creation time.

    On-Demand capacity:
      Pay per request, scales automatically, zero planning
      Use for unpredictable or spiky traffic

    Provisioned capacity:
      Set Read/Write Capacity Units upfront, add Auto Scaling on top
      Cheaper per request for steady, predictable traffic

> 💡 **Tip:** Start new applications on On-Demand. Once you have a few weeks of real traffic data, switch to Provisioned with Auto Scaling if the pattern is steady - it is meaningfully cheaper at scale.

### Streams, Global Tables, and TTL

**DynamoDB Streams** captures every insert, update, and delete as an ordered, time-limited changelog. It is the foundation for two important features:

* Trigger a Lambda function in real time when an item changes - for example, sending a welcome email the moment a user record is created
* Power **Global Tables** replication, which uses Streams internally to propagate changes between regions

**Global Tables** give you active-active multi-region replication - unlike RDS Multi-AZ where only one region is ever active, every region in a Global Table accepts both reads and writes, with changes propagating to all other regions within seconds.

**TTL (Time To Live)** automatically deletes items after a timestamp you set, at zero extra cost - perfect for session tokens that should expire, without a scheduled cleanup job.

> 📌 **Remember:** DynamoDB Global Tables use DynamoDB Streams internally as the underlying replication mechanism. Understanding that Streams is the engine behind cross-region propagation matters more than memorizing exact setup ordering, which the console and current APIs largely manage for you.

---

## Accelerating Reads with DynamoDB Accelerator (DAX)

### The problem DAX solves that ElastiCache does not

A product catalogue page gets hit by the same `GetItem` call for the top 20 products thousands of times a minute. DynamoDB responds in single-digit milliseconds every time - fast, but those repeated identical reads add up in cost and latency for data that barely changes.

**DAX** is a fully managed in-memory cache that sits directly in front of DynamoDB and requires zero application code changes - point your SDK at the DAX endpoint instead of DynamoDB directly, and it speaks the exact same API.

```text
Application -> DAX Cluster
    In cache?     -> return in microseconds
    Not in cache? -> fetch from DynamoDB -> cache it -> return
    Default cache TTL: 5 minutes
```

### DAX versus ElastiCache - a decision that trips up a lot of engineers

Both are in-memory caches, but they solve different layers of the same problem.

| Feature | DAX | ElastiCache |
|:---|:---|:---|
| Works with | DynamoDB only | Any data source |
| Code changes needed | None - same API | Yes - manual cache logic |
| Caches | Raw item lookups | Computed or aggregated results |

    DAX use case:
      Repeated "get user where UserID = 101" calls
      No code change - just point the SDK at DAX

    ElastiCache use case:
      "Total sales for all users this month" - requires summing many records
      DynamoDB cannot compute this itself
      You calculate once, store in ElastiCache, read from cache after

Before reaching for either cache, work through this order: confirm caching is actually needed (is the read volume genuinely a problem, or a premature optimization), check whether the access pattern or index design could solve it without a cache, then decide between DAX and ElastiCache based on data source and whether your application's consistency requirements are compatible with DAX's eventual-consistency cache behavior.

> 💡 **Tip:** Once caching is genuinely justified - too many repeated identical reads hitting DynamoDB specifically, with a workload DAX's consistency model fits -> DAX is usually the simpler fit. Need to cache a value that required computation across many records, or the source is not DynamoDB at all -> that is ElastiCache's job.

---

## Implementing ElastiCache for Redis and Memcached

### Why caching is a code change, not a checkbox

A team enables ElastiCache expecting their RDS load to drop immediately. Nothing changes. The database is still taking every single request because the application was never modified to check the cache first.

**ElastiCache** is a managed in-memory data store - Redis or Memcached - that delivers sub-millisecond latency and takes read load off your primary database. But it only helps if your application code checks the cache before the database.

> 🔴 **Common Mistake:** Standing up an ElastiCache cluster and expecting automatic benefit. The application must explicitly check the cache first, and on a miss, query the database and write the result back to the cache. This is application logic, not infrastructure configuration.

### Choosing Redis over Memcached

| Feature | Redis | Memcached |
|:---|:---|:---|
| Multi-AZ auto-failover | Yes | No |
| Data persistence | Yes (AOF) | No, lost on restart |
| Data structures | Strings, Sets, Sorted Sets, Hashes | String only |
| Multi-threaded | No | Yes |

Redis is generally the more feature-rich choice when you need persistence, richer data structures, replication with automatic failover, or advanced caching patterns like sorted-set leaderboards. Memcached can be a reasonable fit for simple, ephemeral caching where those capabilities are not required and its multi-threaded architecture is a better match for the workload.

### The two caching patterns every engineer should know

**Lazy Loading** - check the cache first on every read. A hit returns instantly. A miss queries the database, stores the result in the cache, then returns it. Only data that is actually requested ever gets cached.

**Session Store** - write user session data to ElastiCache instead of local EC2 memory. Any instance behind a load balancer can then read any user's session, which removes the need for sticky sessions entirely.

```text
Without ElastiCache session store:
  Session lives in EC2 instance memory
  Load balancer must route the same user to the same instance every time (sticky)
  One instance gets overloaded, others sit idle

With ElastiCache session store:
  Session lives in Redis, shared by every instance
  Load balancer routes freely - true even distribution
```

> **Note:** Redis Sorted Sets deserve a specific mention here - a real-time leaderboard for millions of players (score, rank, top-10 queries) is a workload relational databases handle badly at scale but Redis handles natively with `ZADD` and `ZRANGE` commands running in near-constant time.

---

## Choosing DocumentDB and Neptune for Specialized Workloads

### DocumentDB - when your team already thinks in MongoDB

A content management team already runs MongoDB on-premises with deeply nested JSON documents and complex query patterns. Migrating to a relational schema would mean redesigning the entire data model. **DocumentDB** is AWS's MongoDB-compatible managed database - it implements MongoDB-compatible APIs, drivers, and tooling with the same JSON document model, though exact compatibility varies by MongoDB feature and version, so it is not automatically a drop-in replacement for every MongoDB deployment. AWS handles provisioning, patching, and Multi-AZ replication underneath it.

* Fully managed, replicated across 3 AZs automatically
* Storage grows in 10 GB increments, same architectural pattern as Aurora
* Use when the team's existing skillset and tooling is MongoDB, not when starting fresh

> 📌 **Remember:** DocumentDB is to MongoDB what Aurora is to PostgreSQL and MySQL - a cloud-native, managed reimplementation that speaks the same protocol so nothing above the database layer has to change.

### Neptune - when relationships are the data

A fraud detection team keeps writing increasingly expensive JOIN chains trying to answer "is this new account connected to any account we have already flagged, through any path of shared devices, IPs, or payment methods." Every additional hop makes the query slower. This is the exact shape of problem a graph database solves natively.

**Neptune** stores data as nodes (entities) and edges (relationships) instead of rows and columns.

```text
rahul --[follows]--> priya
priya --[follows]--> amit
amit  --[likes]----> post-42
post-42 --[tagged]--> "fraud-ring-signal"
```

A query like "find everyone Rahul follows who also interacted with content tagged fraud-ring-signal" is a small number of graph hops in Neptune. In a relational database, the same question requires multi-hop JOINs that become increasingly expensive and difficult to optimize as relationship depth and query complexity grow.

* Use for social graphs, fraud detection networks, recommendation engines, knowledge graphs
* Do not reach for Neptune just because data has some relationships - RDS handles ordinary foreign keys fine. Neptune earns its place when traversal depth and relationship complexity are the actual bottleneck.

---

## Troubleshooting and Diagnosing Database Connectivity Issues

### A structured approach beats guessing

An EC2 instance in a private subnet cannot reach its RDS database. Panic-clicking through the console wastes twenty minutes. A structured checklist finds it in two.

1. **DNS** - does the RDS endpoint resolve? `dig <rds-endpoint>` from the EC2 instance
2. **Route tables** - does the subnet's route table have a path to where RDS lives?
3. **NACLs** - subnet-level, stateless, check both inbound AND outbound rules
4. **Security Groups** - instance-level, stateful, but the SG on the *RDS side* must explicitly allow inbound from the EC2 instance's SG
5. **The database itself** - is it actually running, and is the port correct (3306 for MySQL, 5432 for PostgreSQL)?

> 🔴 **Common Mistake:** Engineers check the EC2 instance's Security Group and stop there. Check the RDS security group's inbound rule instead - it should allow the database port from the application's security group. Because Security Groups are stateful, return traffic is automatically allowed once the inbound rule permits the request; you do not need a matching outbound rule on the EC2 side for this to work.

### A private EC2 instance cannot reach S3 - same discipline, different service

1. Is there a **NAT Gateway** in the route table for that private subnet, or is there an **S3 Gateway Endpoint** configured instead?
2. If using a Gateway Endpoint, is it associated with *this specific* subnet's route table? Endpoints are not automatically applied to every subnet in the VPC.
3. Does the **IAM role** attached to the instance actually have `s3:GetObject` or the relevant permission?
4. Does the **bucket policy** on the S3 side explicitly deny or fail to allow this principal?

Writing this diagnostic order down as a short runbook - which layer to check first, second, third - turns a 2 AM page into a 5-minute fix instead of a 45-minute investigation, and it is exactly the skill interviewers are testing when they ask "the app cannot reach the database, walk me through how you would find out why."

### What to monitor before something breaks

Troubleshooting after an incident is reactive. Knowing what to watch beforehand is what prevents most incidents from becoming pages at all.

* **CPU and memory utilization** - sustained high CPU usually means undersized instance or an inefficient query pattern, not a database problem to fix by scaling alone
* **Database connections** - climbing steadily toward the engine's max connection limit is the early warning sign for the exact RDS Proxy problem covered earlier in this module
* **Free storage space and IOPS** - low free storage triggers Storage Auto Scaling, but sustained high IOPS against a gp3 volume's baseline signals a workload that has outgrown its current configuration
* **Replica lag** - for Read Replicas and Aurora replicas, growing lag means reads may be serving stale data, which matters a great deal for some workloads and not at all for others
* **Cache hit ratio** - for ElastiCache and DAX, a falling hit ratio means your cache is not actually absorbing the load you built it for

Use **CloudWatch** metrics and alarms as the baseline for all of this, and enable **Performance Insights** on RDS and Aurora when you need to see exactly which queries are consuming the most database load - it visualizes wait states in a way raw CPU metrics cannot.

> 💡 **Tip:** Alert on the metric that predicts the failure, not just the failure itself. A connections-approaching-limit alarm gives you time to react. An out-of-connections error means the outage has already started.

### Making schema changes without downtime

The fintech example that opened this module became expensive precisely because nobody had a safe way to change the schema once the wrong database choice had already shipped. A production schema change should never require taking the application offline.

The standard pattern is **expand and contract**:

1. **Expand** - add the new column, table, or index alongside the old one. The application keeps working unchanged because nothing existing was removed.
2. **Migrate the application** - deploy application code that writes to both the old and new structure, then reads only from the new one, ahead of any destructive change.
3. **Backfill** - copy or transform existing data into the new structure in the background, in batches, without locking the table.
4. **Contract** - once the application no longer touches the old column or table and the backfill is verified complete, remove it in a separate, later deployment.

> 🔴 **Common Mistake:** Running a destructive change - dropping a column, renaming a table - in the same deployment as the application code that depends on the new structure. If the deployment needs to roll back, the schema and the code are now out of sync and the rollback itself causes an outage. Always let the schema change and the application deployment that depends on it be separate, reversible steps.

---

## Hands-on Lab - Build a Multi-Database Architecture

This lab builds a small but realistic setup: an RDS primary with a Read Replica, an ElastiCache cluster in front of it, and a DynamoDB table for a high-write workload - the same pattern used in production at companies like Swiggy and Zerodha.

1. Create the RDS primary instance:

```bash
## Console: RDS -> Create Database -> Standard Create
## Engine         : PostgreSQL 16
## DB Instance ID : prod-mumbai-orders
## Username       : admin
## Instance type  : db.t3.micro
## Storage        : 20 GB gp3, Storage Auto Scaling to 100 GB
## Public access  : No
## Security Group : orders-db-sg (allow 5432 from app-sg only)
```

2. Create a Read Replica once the primary is available:

```bash
aws rds create-db-instance-read-replica \
  --db-instance-identifier prod-mumbai-orders-replica \
  --source-db-instance-identifier prod-mumbai-orders
## ASYNC replica - read-only, cannot accept writes
```

3. Create an ElastiCache Redis cluster for session storage:

```bash
aws elasticache create-cache-cluster \
  --cache-cluster-id prod-mumbai-sessions \
  --engine redis \
  --cache-node-type cache.t3.micro \
  --num-cache-nodes 1
## This cluster will hold session tokens, not order data
```

4. Create a DynamoDB table for delivery partner location updates:

```bash
aws dynamodb create-table \
  --table-name DeliveryLocations \
  --attribute-definitions \
      AttributeName=PartnerID,AttributeType=S \
      AttributeName=Timestamp,AttributeType=N \
  --key-schema \
      AttributeName=PartnerID,KeyType=HASH \
      AttributeName=Timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
## PartnerID gives high-cardinality distribution across many partners
## validate actual write distribution before relying on this in production
```

5. Enable TTL on the DynamoDB table so old location pings clean up automatically:

```bash
aws dynamodb update-time-to-live \
  --table-name DeliveryLocations \
  --time-to-live-specification \
      "Enabled=true, AttributeName=ExpiresAt"
```

6. Verify the whole setup from an EC2 instance in the same VPC:

```bash
## Confirm RDS primary is reachable - use psql since the engine is PostgreSQL
psql -h <primary-endpoint> -U admin -d postgres -c "SELECT 1;"

## Confirm Read Replica is reachable and read-only
psql -h <replica-endpoint> -U admin -d postgres -c "SELECT 1;"

## Confirm DynamoDB table exists
aws dynamodb describe-table --table-name DeliveryLocations \
  --query "Table.TableStatus"
## Expected output: "ACTIVE"
```

> **Note:** The client tool must match the database engine - `psql` for PostgreSQL, `mysql` for MySQL/MariaDB. Install with `sudo apt install -y postgresql-client` before running this step.

7. Cleanup - delete in this order to avoid dependency errors:

```bash
## Read Replica first, then primary, then cache, then DynamoDB table
aws rds delete-db-instance --db-instance-identifier prod-mumbai-orders-replica --skip-final-snapshot
aws rds delete-db-instance --db-instance-identifier prod-mumbai-orders --skip-final-snapshot
aws elasticache delete-cache-cluster --cache-cluster-id prod-mumbai-sessions
aws dynamodb delete-table --table-name DeliveryLocations
```

> **Note:** The DynamoDB partition key choice in this lab (`PartnerID`) matters more than it looks. If every delivery partner in Mumbai wrote to a single shared key like `city`, all the write traffic would hit one partition and throttle immediately. `PartnerID` gives high-cardinality distribution across many delivery partners, which generally spreads load well - but a single unusually active partner can still create a hot partition on their own key. Always validate actual write distribution against real traffic before trusting a key choice in production.

---

## Quick Reference and Common Mistakes

**Database selection at a glance:**

| Need | Service |
|:---|:---|
| SQL with joins, ACID transactions | RDS |
| Same as RDS, need more speed, less ops | Aurora |
| Key-value or JSON, massive scale, no joins | DynamoDB |
| Reduce load on an existing database | ElastiCache |
| MongoDB-compatible JSON documents | DocumentDB |
| Deep relationship traversal | Neptune |

**Command reference:**

| Task | Command |
|:---|:---|
| Create Read Replica | `aws rds create-db-instance-read-replica --db-instance-identifier <replica> --source-db-instance-identifier <source>` |
| Modify to Multi-AZ | `aws rds modify-db-instance --db-instance-identifier <id> --multi-az --apply-immediately` |
| Create DynamoDB table | `aws dynamodb create-table --table-name <name> --attribute-definitions ... --billing-mode PAY_PER_REQUEST` |
| Enable TTL | `aws dynamodb update-time-to-live --table-name <name> --time-to-live-specification "Enabled=true,AttributeName=<attr>"` |
| Describe ElastiCache clusters | `aws elasticache describe-cache-clusters` |
| List Aurora clusters | `aws rds describe-db-clusters` |
| Create RDS Proxy | `aws rds create-db-proxy --db-proxy-name <name> --engine-family MYSQL --auth ... --role-arn <role> --vpc-subnet-ids ...` |
| Enable Performance Insights | `aws rds modify-db-instance --db-instance-identifier <id> --enable-performance-insights --apply-immediately` |

Confusing Read Replicas with Multi-AZ is the single most common RDS mistake. Read Replicas scale reads through async copies that can serve traffic; Multi-AZ is a sync standby that serves nothing until the primary fails. Production systems that need both scaling and failover protection must configure both explicitly - one does not substitute for the other.

Reaching for DynamoDB because "NoSQL scales better" without checking whether the workload needs joins is the second most common mistake. A ledger, an invoicing system, anything requiring multi-row transactions belongs in RDS or Aurora. DynamoDB's lack of joins is a feature for the right workload and a serious limitation for the wrong one.

Standing up ElastiCache and expecting automatic performance gains happens constantly with teams new to caching. The cache only helps once application code explicitly checks it before hitting the database, and includes a cache invalidation strategy so stale data does not get served indefinitely.

Using ElastiCache when DAX would have fit better adds unnecessary complexity for DynamoDB-specific caching needs. If the data source is DynamoDB, the goal is caching raw item lookups, and the workload's consistency requirements are compatible with DAX's caching behavior, DAX needs no application code changes. ElastiCache remains the right tool for caching computed or aggregated results, or for any non-DynamoDB data source.

Choosing the wrong DynamoDB partition key cannot be fixed after the fact without recreating the table. A low-cardinality key creates a hot partition that throttles no matter how much capacity is provisioned. Always pick a high-cardinality attribute before the table goes into production.

Not enabling PITR or setting backup retention to 0 on a production RDS or Aurora instance removes your only recovery option for an accidental delete or corrupted migration. The storage cost of keeping 7-35 days of backups is negligible compared to the cost of unrecoverable data loss.

Reaching for Neptune or DocumentDB by default instead of by need adds operational surface area without benefit. Neptune earns its place when relationship traversal depth is the actual bottleneck, not just because data happens to have foreign keys. DocumentDB earns its place when a team's existing MongoDB skillset and tooling make a relational redesign genuinely costly.

Pairing Lambda or other serverless compute directly with RDS or Aurora without RDS Proxy is a connection-exhaustion incident waiting for a traffic spike. The database itself may have plenty of query capacity left when it starts rejecting connections - the failure is architectural, not a sizing problem, and adding a bigger instance will not fix it. Put a Proxy in front of any serverless-to-relational-database path before it goes to production.

