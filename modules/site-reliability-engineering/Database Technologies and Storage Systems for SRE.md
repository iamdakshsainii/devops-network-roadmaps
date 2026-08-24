---
title: "Database Technologies and Storage Systems for SRE"
slug: "database-technologies-sre"
tags: "POSTGRESQL,REDIS,DATABASE-RELIABILITY,PGBOUNCER,KUBERNETES"
description: "Learn to keep PostgreSQL and Redis reliable in production - WAL, replication lag, connection pooling, failover, and PITR."
primaryKeyword: "database technologies for SRE"
---

## Understanding Why Databases Break SREs Differently Than Services Do

It is 3 AM at a trading platform. API pods are healthy, CPU is calm, memory is fine.
Every request still times out. The database is up. It answers `SELECT 1` in
milliseconds. And yet nothing works.

This is the pattern that makes databases uniquely dangerous for SREs. A stateless
service that is unhealthy usually looks unhealthy - crashing pods, failed probes,
visible errors. A database under stress often looks perfectly fine on the surface
while the actual bottleneck, a connection pool, a replication lag, a stuck vacuum,
sits one layer below anything a basic health check would catch.

### Why this module is different from the rest of the roadmap

Earlier modules taught you to reason about stateless compute - pods, autoscaling,
circuit breakers. A database is the one component in most architectures that
cannot simply be replaced with a fresh copy when it misbehaves. It holds state
that took years to accumulate. This changes the entire reliability posture -
you cannot always just restart it, and every fix has to consider what happens to
data that is mid-flight.

### Where this connects to the rest of the SRE roadmap

This builds directly on the Kubernetes reliability module - the same
PersistentVolumeClaim and CSI driver concepts apply here, but now with a stateful
workload that actively cares about which node and zone it lands on. It also
connects to capacity planning - a database connection pool is a finite resource
with its own Little's Law relationship between concurrency and latency, exactly
like the web-tier examples covered there.

---

## Understanding PostgreSQL's Write-Ahead Log

Before touching replication, failover, or backups, you need the one concept
they all depend on.

### What the WAL is

The **write-ahead log (WAL)** is a sequential, append-only record of every
change PostgreSQL makes to its data files, written before the change is
applied to the actual table on disk. Think of it like a ship's logbook - the
captain writes "turning 10 degrees north" in the log before actually turning
the wheel, so that if the ship loses power mid-turn, anyone reading the log
later knows exactly what was supposed to happen and can replay it.

### Why it exists

Without a WAL, a crash mid-write could leave a database file in a corrupted,
half-written state with no way to know what was in progress. The WAL exists
so PostgreSQL can always recover to a consistent state after a crash - on
restart, it replays any WAL entries that were not yet confirmed as applied to
the actual data files.

### When it matters to an SRE specifically

Every replication mechanism, every point-in-time recovery, and every backup
strategy in PostgreSQL is built entirely on top of shipping and replaying WAL
segments. If you understand the WAL, replication lag and PITR stop being
separate topics and become one topic viewed from two angles.

```bash
## Check the current WAL write position on the primary
psql -U postgres -c "SELECT pg_current_wal_lsn();"

## Check how many WAL files are waiting to be archived
ls -la /var/lib/postgresql/data/pg_wal/ | wc -l   ## high count = archiving is falling behind
```

> **Note:** LSN stands for Log Sequence Number - a monotonically increasing
> position marker inside the WAL stream. Comparing the primary's LSN to a
> replica's LSN is literally how PostgreSQL measures replication lag.

---

## Understanding Autovacuum and Transaction ID Wraparound

This is the PostgreSQL failure mode that catches teams who have run smoothly
for years and then suddenly cannot write to their database at all.

### What autovacuum is

PostgreSQL uses a technique called MVCC (multi-version concurrency control) -
instead of overwriting a row when it is updated, it writes a new version and
marks the old one as dead. **Autovacuum** is the background process that
reclaims space from these dead row versions and updates internal statistics
the query planner depends on.

### Why it exists

Without autovacuum, dead rows would accumulate forever, tables would bloat to
many times their real data size, and the query planner would make increasingly
bad decisions based on stale statistics. Autovacuum is what keeps a
long-running PostgreSQL instance from slowly rotting under its own history.

### Transaction ID wraparound - the scary part

PostgreSQL identifies every transaction with a 32-bit transaction ID. That
number can wrap around after roughly 2 billion transactions. **Transaction ID
wraparound** is the failure mode where PostgreSQL, approaching that limit,
first throws increasingly urgent warnings, and if truly ignored, stops
accepting new writes entirely to protect data integrity - because letting the
counter wrap silently would make old transactions look like they happened in
the future, corrupting visibility rules for every row in the database.

> ⚠️ **Security:** Wraparound protection is a genuine last-resort safety
> mechanism, not a bug. PostgreSQL refusing writes is the database protecting
> your data from silent corruption - the real failure already happened earlier,
> when autovacuum was disabled or starved for too long.

### How to detect it before it becomes an outage

```bash
## Check how close any database is to the wraparound danger zone
psql -U postgres -c "
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;
"
```

> **Note:** `age(datfrozenxid)` returns how many transactions have occurred
> since the oldest unfrozen transaction in that database. PostgreSQL's default
> warning threshold is around 200 million; the hard stop is close to 2 billion.
> A healthy, well-vacuumed database should sit far below the warning line.

> 🔴 **Common Mistake:** Disabling autovacuum "temporarily" during a large
> batch import to improve write throughput, then forgetting to re-enable it.
> Weeks later, the team is debugging a mysterious "database refusing writes"
> incident that traces back to that one disabled setting.

---

## Understanding Connection Pooling With PgBouncer

### What a connection pool is

Every PostgreSQL connection is a full operating system process on the server
side, not a lightweight thread. **PgBouncer** is a connection pooler that sits
between your application and PostgreSQL, maintaining a small set of real
database connections and multiplexing many client connections onto them -
similar to how a restaurant with 10 tables can serve 200 customers over an
evening by turning tables over, rather than needing 200 tables.

### Why it exists

Without pooling, an application that scales to hundreds of pods, each opening
its own handful of direct connections, can easily exceed PostgreSQL's practical
connection ceiling. Each additional native connection costs real memory and
CPU scheduling overhead on the database server itself, even when idle.

### The three PgBouncer pool modes

| Mode | Behaviour | When to use |
|:---|:---|:---|
| Session | One server connection per client for the whole session | Needed for session-level features like advisory locks |
| Transaction | Server connection returned to pool after each transaction | Best default for most stateless web applications |
| Statement | Server connection returned after each statement | Rarely safe - breaks multi-statement transactions |

> 💡 **Tip:** Transaction mode is the right default for the vast majority of
> web application workloads. Only reach for session mode if you specifically
> rely on session-scoped features like `LISTEN/NOTIFY` or prepared statements
> tied to a session.

---

## Understanding Connection Pool Exhaustion Step by Step

This is one of the most common production incidents involving a database that
is, itself, completely healthy.

### The failure mechanism

    Normal state:
    App pods (50) --> PgBouncer pool (20 slots) --> PostgreSQL (healthy)

    Step 1: A slow downstream call makes each request hold its
            database connection open longer than usual

    Step 2: New requests keep arriving at the normal rate, but
            connections are not being returned to the pool fast enough

    Step 3: The pool's 20 slots fill up and stay full

    Step 4: New requests queue waiting for a free connection,
            then start timing out

    Step 5: PostgreSQL itself shows near-zero CPU and no errors -
            it has plenty of spare capacity, it just never got asked

### Why this is so hard to diagnose live

Every dashboard an on-call engineer checks first - database CPU, database
memory, database disk - looks completely calm, because the bottleneck is not
inside PostgreSQL at all. It is in the pool sitting in front of it. Teams that
do not know to check pool utilisation specifically can lose significant time
investigating a database that was never actually the problem.

### The correct sizing formula

A commonly cited starting formula for PostgreSQL connection pool sizing is:

```text
connections = ((core_count * 2) + effective_spindle_count)
```

> **Note:** This formula, popularized by PgBouncer and PostgreSQL performance
> literature, is a starting point for the *database-side* pool size, not an
> exact law. `effective_spindle_count` is typically 1 for SSD-backed storage.
> The right number for your workload should be confirmed by load testing, not
> just calculated once and left alone.

> 🔴 **Common Mistake:** Assuming a bigger connection pool is always safer.
> Oversized pools can let PostgreSQL accept more concurrent work than its CPU
> and I/O can actually handle well, causing contention that makes every
> individual query slower - the opposite of the intended effect.

---

## Understanding Replication and Replication Lag

### What replication is

PostgreSQL **streaming replication** continuously ships WAL segments from a
primary to one or more replicas, which replay them to stay in sync. It is like
a second scribe copying the ship's logbook in real time from another room -
usually only seconds behind, but never guaranteed to be perfectly caught up.

### Why replication lag exists at all

Replicas apply WAL asynchronously by default. If the replica's hardware is
slower, the network between primary and replica is congested, or the replica
is busy serving heavy read queries, the gap between "the primary wrote this"
and "the replica has applied this" grows. **Replication lag** is exactly that
gap, usually measured in bytes of WAL behind, or in seconds.

### When lag actually becomes an incident

A small, stable lag of a few hundred milliseconds is often harmless for
read-replica traffic. Lag becomes a real problem when an application reads
from a replica immediately after writing to the primary and gets stale data -
a classic case in a fintech context is a user completing a payment, then
immediately checking their balance on a lagging replica and seeing the old
number.

```bash
## Check replication lag directly, in seconds, from the replica's own view
psql -U postgres -c "
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;
"
```

> 📌 **Remember:** Replication lag should be a first-class SLI for any
> service that reads from replicas. Alert on it the same way you would alert
> on request latency - a growing lag trend often reveals a struggling replica
> well before anything else does.

---

## Understanding Point-in-Time Recovery

### What PITR is

**Point-in-time recovery (PITR)** restores a PostgreSQL database to any exact
moment in its history by combining a base backup with the WAL segments
generated since that backup, replaying them up to the target timestamp. It is
the difference between only being able to restore last night's full backup,
and being able to restore to 2:47 PM today, one minute before someone ran a
bad migration.

### Why it exists

A nightly full backup alone means losing up to 24 hours of data in a worst
case. PITR uses the same WAL mechanism that powers replication to close that
gap down to seconds, by replaying the exact sequence of changes that happened
after the last full backup.

### The two things PITR actually needs

* A periodic base backup of the full data directory
* An unbroken, continuously archived chain of WAL segments since that backup

> 🔴 **Common Mistake:** Taking regular base backups but never verifying that
> WAL archiving is actually succeeding. A gap anywhere in the WAL archive
> chain makes PITR impossible past that gap, even if the base backup itself is
> perfectly fine - and this is usually discovered for the first time during a
> real recovery, which is the worst possible moment to find out.

---

## Understanding Automated Failover With CloudNativePG

### What the CloudNativePG operator does

Running PostgreSQL reliably on Kubernetes by hand - managing replication,
detecting a failed primary, promoting a replica, updating connection strings -
is exactly the kind of repetitive, judgment-light work that belongs in an
operator. **CloudNativePG** extends the Kubernetes control plane with
PostgreSQL-specific logic: it continuously watches cluster health and
automates failover.

### Why this matters more than it sounds

This connects directly to the reconcile loop pattern from earlier automation
material - CloudNativePG watches the actual state of your PostgreSQL cluster
against the desired state (one healthy primary, N healthy replicas) and takes
action to close any gap, the same shape as any Kubernetes controller.

### What happens during an automated failover

    Primary pod becomes unresponsive
              |
              v
    Operator detects failure via health checks
              |
              v
    Operator selects the replica with the least
    replication lag as the new primary candidate
              |
              v
    Selected replica is promoted to primary
              |
              v
    Service endpoint updated to route to new primary
              |
              v
    Old primary, once recovered, rejoins as a replica

> ⚠️ **Security:** Automated failover promotes the replica with the least
> lag, not necessarily zero lag. Any transactions that were on the old primary
> but had not yet replicated at the moment of failure can be lost. This is why
> RPO (Recovery Point Objective) needs to be explicitly decided for a database
> workload, not assumed to be zero by default.

---

## Understanding Redis Persistence - RDB vs AOF

Redis is commonly treated as "just a cache" until the incident where it was
not, and losing its data mattered a great deal.

### RDB - point-in-time snapshots

**RDB** persistence writes a compact, full snapshot of the entire dataset to
disk at configured intervals. It is fast to restore from and produces small
files, but any writes since the last snapshot are lost if Redis crashes.

### AOF - append-only log

**AOF** persistence logs every write operation as it happens, similar in
spirit to PostgreSQL's WAL. It can be configured to fsync every write, every
second, or never, trading durability against write throughput. Restoring from
AOF is slower than RDB because it replays the entire command history.

### Choosing between them

| Approach | Data loss risk | Restore speed | Best for |
|:---|:---|:---|:---|
| RDB only | Up to the snapshot interval | Fast | Pure cache, disposable data |
| AOF only | Sub-second with `everysec` fsync | Slower | Data that must survive a crash |
| RDB + AOF | Lowest overall | Uses AOF, RDB as fallback | Most production Redis used for real data |

> 💡 **Tip:** If Redis is genuinely disposable cache data that can be rebuilt
> from the database on a cache miss, RDB alone or even no persistence is often
> the right, simpler choice. Persistence complexity should match how much the
> data actually matters if lost.

---

## Understanding Redis Sentinel vs Redis Cluster

### Sentinel - high availability for a single dataset

**Redis Sentinel** monitors a primary and its replicas, and automatically
promotes a replica if the primary fails - similar in purpose to CloudNativePG's
failover, but for Redis. All data still lives on one logical primary; Sentinel
provides availability, not horizontal scaling of data volume.

### Cluster - horizontal sharding

**Redis Cluster** splits the keyspace across multiple primary nodes, each
owning a subset of hash slots, with each primary optionally having its own
replicas for availability. This adds real capacity beyond what a single node
can hold, at the cost of meaningfully more operational complexity - certain
multi-key operations, for example, only work if all involved keys hash to the
same slot.

### When to choose which

Choose Sentinel when the dataset comfortably fits on one node and the goal is
simply surviving a node failure. Choose Cluster only when the dataset genuinely
needs to scale beyond single-node memory limits - reaching for Cluster before
you actually need the extra capacity adds operational surface area without a
corresponding benefit.

---

## Understanding Redis Eviction Policies and the Slow Log

### What eviction policies do

When Redis reaches its configured `maxmemory` limit, an **eviction policy**
decides what happens next - refuse new writes, or remove existing keys to
make room, using a strategy like least-recently-used or a defined time-to-live
priority.

```text
## Common maxmemory-policy values and what each means
noeviction        - reject writes once memory limit is hit (data safety first)
allkeys-lru       - evict least recently used key, from any key
volatile-lru      - evict least recently used key, but only among keys with a TTL set
allkeys-random    - evict a random key, from any key
```

> 🔴 **Common Mistake:** Leaving the default `noeviction` policy on a Redis
> instance being used as a pure cache. Once memory fills up, every new write
> starts failing loudly instead of Redis simply making room the way a cache is
> expected to. For genuine cache workloads, `allkeys-lru` is almost always the
> better default.

### The slow log

Redis keeps a **slow log** of commands that exceeded a configurable execution
time threshold. Because Redis is fundamentally single-threaded for command
execution, one genuinely slow command - an unbounded `KEYS *` on a large
dataset is the classic example - blocks every other client during that time.

```bash
## Check the 10 most recent slow commands
redis-cli SLOWLOG GET 10

## Reset the slow log after investigating
redis-cli SLOWLOG RESET
```

> 📌 **Remember:** A slow log entry is not describing a slow response, it is
> describing a command that blocked every other client on that Redis instance
> for that duration. This is why commands like `KEYS` are dangerous in
> production and `SCAN` exists as the safer, incremental alternative.

---

## Understanding Storage on Kubernetes for Stateful Databases

This section connects directly back to the Kubernetes reliability module -
the same PersistentVolumeClaim mechanics apply, with a database now depending
on them staying correct.

### The cross-zone PVC problem

A **PersistentVolume** is frequently tied to a specific availability zone,
because the underlying block storage physically lives there. If a pod using
that volume gets rescheduled to a different zone - during a node failure, for
example - Kubernetes cannot simply attach a zone-A volume to a zone-B node.
The pod is stuck Pending, and the reason is not obvious from a first glance at
pod events alone.

```bash
## Confirm which zone a PVC's underlying volume actually lives in
kubectl get pv <volume-name> -o jsonpath='{.spec.nodeAffinity}'
```

> 🔴 **Common Mistake:** Diagnosing a Pending stateful pod as a generic
> scheduling problem, checking resource requests and taints first, when the
> actual cause is a zone mismatch between the PVC's volume and the only nodes
> currently available to schedule onto.

### Volume snapshots and StorageClass tiers

A **VolumeSnapshot** is a point-in-time copy of a PersistentVolume, taken
through the CSI driver, that can seed a new volume later - useful for backups
that live outside your database's own backup tooling, or for quickly cloning
a dataset into a staging environment. Different **StorageClass** tiers trade
off IOPS, throughput, and cost, and choosing the wrong tier for a database
workload is a common source of the exact I/O saturation symptoms covered in
the Linux internals module.

---

## Understanding Database Observability

### Choosing database-specific SLIs

The Four Golden Signals still apply, but a database needs its own concrete
translation of them:

| Golden Signal | Database SLI example |
|:---|:---|
| Latency | p99 query duration for the critical read/write path |
| Traffic | Queries per second, connections per second |
| Errors | Failed queries, connection refusals from the pool |
| Saturation | Connection pool utilisation, replication lag, disk I/O queue depth |

### What actually belongs on an on-call dashboard

* Connection pool utilisation, not just raw connection count
* Replication lag, trending over time, not just a single current value
* Autovacuum activity and transaction ID age, so wraparound risk is visible before it is urgent
* Slow query log rate, as a leading indicator before latency SLOs actually breach

> 💡 **Tip:** Alert on the *rate of change* of replication lag, not only its
> absolute value. A lag that is small but climbing steadily is often a much
> earlier warning sign than waiting for it to cross a fixed threshold.

---

## Building the Hands-On Database Reliability Lab

1. **Set up a PostgreSQL primary and one streaming replica** in a scratch
   namespace, using the CloudNativePG operator.

```bash
## Install the CloudNativePG operator
kubectl apply -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/main/releases/cnpg-1.24.0.yaml

## Create a minimal 2-instance cluster (1 primary, 1 replica)
kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: db-lab-cluster
  namespace: db-lab
spec:
  instances: 2
  storage:
    size: 1Gi
EOF
```

2. **Trigger a live failover** by deleting the primary pod directly, then
   time how long the cluster is without a writable primary.

```bash
## Identify and delete the current primary pod
kubectl get pods -n db-lab -l role=primary
kubectl delete pod db-lab-cluster-1 -n db-lab

## Watch the operator promote the replica
kubectl get cluster db-lab-cluster -n db-lab -w
```

**Expected output:** the cluster status transitions through a promotion
phase, and a previously-replica pod is now reporting `role=primary`.

3. **Simulate connection pool exhaustion** against a PgBouncer instance with
   a deliberately small pool, and observe the exact failure signature from
   the application side while the database itself stays idle.

```bash
## Point PgBouncer at the cluster with only 5 pool slots
## then generate 50 concurrent slow queries against it
pgbench -c 50 -T 30 -f slow_query.sql \
  -h pgbouncer-host -p 6432 -U app_user db_lab
```

> **Note:** `slow_query.sql` should contain a query with an artificial delay,
> such as `SELECT pg_sleep(2);`, to hold connections open longer than normal
> and force the pool to saturate under only 50 concurrent clients.

4. **Monitor replication lag in real time** while running a moderate write
   load, and record how lag behaves under sustained pressure.

```bash
## Run a write-heavy workload against the primary
pgbench -c 10 -T 60 -h primary-host -U app_user db_lab

## In a second terminal, poll replica lag every 2 seconds
watch -n 2 'psql -h replica-host -U postgres -c \
  "SELECT now() - pg_last_xact_replay_timestamp() AS lag;"'
```

5. **Practice a real point-in-time recovery.** Take a base backup, make a
   deliberate destructive change, then restore to the exact moment before
   that change happened.

```bash
## Note the exact time before the destructive change
date -u +"%Y-%m-%d %H:%M:%S UTC"

## Simulate a bad migration
psql -h primary-host -U app_user -d db_lab \
  -c "DELETE FROM orders WHERE created_at > now() - interval '1 hour';"

## Restore using CloudNativePG's PITR support to the recorded timestamp
kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: db-lab-recovered
  namespace: db-lab
spec:
  instances: 1
  bootstrap:
    recovery:
      source: db-lab-cluster
      recoveryTarget:
        targetTime: "2026-08-12 03:14:00+00:00"
EOF
```

**Expected output:** the recovered cluster contains the deleted `orders` rows,
confirming the restore point was before the destructive delete.

---

## Quick Reference

| Concept | Key fact |
|:---|:---|
| WAL | Underlies replication, PITR, and crash recovery - one mechanism, three uses |
| Autovacuum | Must never be disabled long-term - watch `age(datfrozenxid)` |
| PgBouncer transaction mode | Right default for most stateless web applications |
| Pool exhaustion | Database looks healthy - check pool utilisation, not database CPU, first |
| Replication lag | Alert on the trend, not just the current value |
| PITR | Needs both a base backup AND an unbroken WAL archive chain |
| Redis eviction | `noeviction` on a cache workload fails writes instead of evicting - usually wrong |
| Cross-zone PVC | A Pending stateful pod may be a zone mismatch, not a resource problem |

### Common mistakes

Treating a database that is idle on CPU as proof it cannot be the bottleneck
is one of the most expensive assumptions an on-call engineer can make, because
a saturated connection pool or a lagging replica produces exactly that
symptom while the actual constraint sits one layer away from every standard
database dashboard. Disabling autovacuum during a bulk import and forgetting
to re-enable it quietly sets up a transaction ID wraparound incident that may
not surface for months, by which point nobody remembers the setting was ever
changed. Assuming PITR works because base backups are running on schedule,
without separately verifying the WAL archive chain has no gaps, means the
first real test of the recovery process often happens during an actual
emergency instead of a drill. Leaving Redis on `noeviction` for a workload
that is really just a cache turns a full memory condition into a wall of
write failures instead of the graceful eviction the workload was designed to
tolerate. Diagnosing a Pending stateful pod as a generic scheduling issue,
without checking whether its PersistentVolume is pinned to a zone the
available nodes cannot reach, wastes time chasing resource requests and
taints when the real fix is a StorageClass or topology change.

