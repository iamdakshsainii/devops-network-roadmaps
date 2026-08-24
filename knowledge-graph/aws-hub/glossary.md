---
term: Amazon Aurora
slug: amazon-aurora-aws
cluster: aws
---
AWS cloud-native relational database compatible with PostgreSQL and MySQL. 5x faster than MySQL, storage auto-grows to 128 TB, and data is stored in 6 copies across 3 Availability Zones automatically.

+++
Aurora is AWS's cloud-native relational database engine — PostgreSQL and MySQL compatible, rebuilt from the ground up for cloud scale and performance. Your existing drivers, queries, and tools work without changes.

### Aurora vs Standard RDS

| Feature | RDS MySQL | Aurora MySQL |
|---|---|---|
| Performance | Baseline | 5x faster |
| Storage growth | Manual, up to 64 TB | Auto-grows 10 GB at a time to 128 TB |
| Storage copies | 2 (primary + Multi-AZ) | 6 copies across 3 AZs automatically |
| Replica lag | Seconds | Under 10 milliseconds |
| Failover time | 60-120 seconds | Under 30 seconds |
| Read Replicas | Up to 5 | Up to 15 |
| Cost | Baseline | ~20% higher |

### Aurora Storage Architecture

Aurora automatically stores 6 copies of your data across 3 Availability Zones. This happens automatically with zero configuration.

    ap-south-1a → Copy 1, Copy 2
    ap-south-1b → Copy 3, Copy 4
    ap-south-1c → Copy 5, Copy 6

    Can tolerate: 2 AZ failures without data loss
                  1 AZ failure without losing write availability
    Self-healing: corrupted blocks detected and repaired from other copies automatically

### Writer and Reader Endpoints

    Writer Endpoint: always points to the current primary instance
    Reader Endpoint: automatically load balances across all read replicas

When the primary fails and a replica is promoted, the Writer Endpoint automatically updates — your application just reconnects to the same DNS name and reaches the new primary.

### Aurora Serverless v2

Scales in fine-grained increments (0.5 ACU steps) in seconds. Scales to near-zero when idle. Development databases that only run during business hours can save 60-80% compared to provisioned instances.

### Aurora Global Database

Up to 10 secondary read-only regions. Replication lag under 1 second. Promote a secondary to primary in under 1 minute for disaster recovery.

    Primary region (ap-south-1): all writes
    Secondary region (ap-southeast-1): reads served locally, sub-second lag
    DR event: promote secondary to primary in <1 min, RPO <1 second

### Aurora Database Cloning

Creates a full copy of your production cluster in minutes using copy-on-write. No data is actually duplicated until you write to the clone. Production is completely unaffected. Perfect for testing schema migrations against real production-sized data.

> 📌 **Remember:** Aurora's 6 copies across 3 AZs cannot be disabled — it is the architecture. This is why Aurora recovers from failures in under 30 seconds while standard RDS Multi-AZ takes 60-120 seconds. The storage layer is always redundant regardless of whether you enable Multi-AZ.
===
---
term: Amazon DynamoDB
slug: amazon-dynamodb-aws
cluster: aws
---
AWS fully managed NoSQL database. Single-digit millisecond latency at any scale. Serverless — no capacity to provision. Tables store items with flexible schema and a mandatory primary key.

+++
DynamoDB is AWS's fully managed, serverless NoSQL database. It delivers single-digit millisecond read and write latency at any scale — from a startup's first user to millions of concurrent users — with no capacity planning in On-Demand mode.

### When DynamoDB Is the Right Choice

    Use DynamoDB when:
      Access pattern is simple and key-based: get item by ID, query by key
      Scale is massive: millions of reads and writes per second needed
      Schema needs to evolve frequently — items in same table can have different attributes
      Need global multi-region active-active writes (Global Tables)
      Need automatic item expiry (TTL for sessions, temporary data)

    Use RDS instead when:
      Data needs SQL joins across multiple entity types
      ACID transactions across many tables are required
      Complex reporting with GROUP BY, aggregations on arbitrary fields

### Tables, Items, and Keys

    Table  → named container (like a database table but schema-free)
    Item   → one record (like a row, max 400 KB)
    Attribute → a field (each item can have completely different attributes)

    Primary key options:
    Partition Key only: UserId — must be unique per item
    Partition Key + Sort Key: UserId + OrderId — same user can have many orders

### Partition Key Design — Critical Decision

The partition key determines which partition holds your data. A poor choice causes a "hot partition" where all traffic hits one shard:

    Good (high cardinality, even distribution): UserId, OrderId, DeviceId, SessionToken
    Bad (low cardinality, hot partition):       Status, Country, true/false

### Capacity Modes

    On-Demand:   auto-scales instantly, pay per request, more expensive per unit
                 Use for: unpredictable traffic, new applications
    Provisioned: you set RCU and WCU, cheaper for predictable traffic
                 Can add Auto Scaling to adjust automatically within your set limits

### DynamoDB Streams and Global Tables

DynamoDB Streams records every create, update, and delete as an ordered event stream.

    Streams uses: trigger Lambda (send notifications, update derived tables)
    Global Tables prerequisite: Streams must be enabled before creating Global Tables

Global Tables: active-active replication across multiple regions. Write to Mumbai, available in Singapore in under 1 second. Write to Singapore, available in Mumbai in under 1 second. Last-writer-wins for concurrent writes.

### TTL — Automatic Item Expiry

Set any attribute as the TTL attribute. Its value must be a Unix epoch timestamp. When the current time passes the timestamp, DynamoDB automatically deletes the item. Zero cost. Zero code. Perfect for session tokens, temporary records, and cache entries.

> 🔴 **Common Mistake:** Using Scan in production code. Scan reads every single item in the table then filters results. On a table with 10 million items this is extremely slow and expensive. Design your access patterns around Query using the primary key or Global Secondary Indexes.
===
---
term: Amazon EFS
slug: amazon-efs
cluster: aws
---
Elastic File System. A managed NFS filesystem that multiple EC2 instances across different Availability Zones can mount simultaneously. Scales automatically with no capacity to provision.

+++
EFS (Elastic File System) is a fully managed NFS file system that multiple EC2 instances can mount simultaneously — even across different Availability Zones. It scales automatically with no capacity to provision or manage.

### The Problem EFS Solves

    Web app running on 3 EC2 instances behind a load balancer
    User uploads a file → goes to Instance 1's EBS volume
    Next request → load balancer routes to Instance 2
    Instance 2 cannot see the file — it has its own separate EBS
    Result: broken user experience

    With EFS:
    User uploads file → written to EFS
    Any instance — Instance 1, 2, or 3 — reads the same file immediately
    All mount the same filesystem. All see all files.

### How EFS Works Across AZs

EFS creates a Mount Target in each Availability Zone. Each Mount Target is an IP inside your VPC that instances connect to.

    EFS File System (one regional filesystem)
        ├── Mount Target in ap-south-1a → IP: 10.0.1.50
        ├── Mount Target in ap-south-1b → IP: 10.0.2.50
        └── Mount Target in ap-south-1c → IP: 10.0.3.50

    EC2 in 1a connects to Mount Target at 10.0.1.50
    EC2 in 1b connects to Mount Target at 10.0.2.50
    All instances see identical files — writes by one are instantly visible to all others

EFS data is replicated across multiple AZs automatically. The filesystem survives a full AZ failure.

### Performance Modes

    General Purpose (default): lowest latency, up to 35,000 IOPS
      Use for: web serving, content management, home directories — almost everything

    Max I/O: higher aggregate throughput but slightly higher latency per operation
      Use for: big data, media processing, scientific workloads with thousands of instances
      Switch only if hitting the 35,000 IOPS ceiling

### Throughput Modes

    Bursting:    throughput tied to filesystem size — small filesystem = low throughput baseline
    Provisioned: you specify throughput regardless of size — pay for provisioned even when idle
    Elastic:     auto-scales up and down, pay per GB transferred — recommended for all new filesystems

### Storage Tiers and Lifecycle

    EFS Standard:           frequently accessed files, standard pricing
    EFS Infrequent Access:  files not accessed recently, up to 92% cheaper per GB

    Lifecycle policy: "move files not accessed in 30 days to EFS-IA automatically"
    Files you access stay in Standard. Files you stop accessing move to IA.
    EFS Intelligent Tiering: moves automatically in both directions based on access.

### Security

The most common reason EFS mounts fail is a missing Security Group rule. EFS uses NFS on port 2049.

    EFS Mount Target Security Group: inbound TCP 2049 from EC2 Security Group
    EC2 Security Group: outbound TCP 2049 to EFS Mount Target Security Group

IAM-based access control via EFS Access Points:

    Access Point for App A → forces root directory /app-a, specific POSIX user
    Access Point for App B → forces root directory /app-b, different POSIX user
    App A cannot see App B's files even though they mount the same EFS

> 📌 **Remember:** EFS is Linux only (NFS protocol). Windows servers needing shared storage → FSx for Windows File Server. ECS Fargate tasks needing persistent storage → EFS (the only option, since EBS cannot attach to Fargate). For ML training data shared across many instances → EFS or FSx for Lustre.

> 💡 **Tip:** Always choose Elastic throughput mode for new EFS file systems. It costs nothing when idle and scales automatically during spikes. Bursting is unpredictable at small filesystem sizes. Provisioned wastes money when workloads are intermittent.
===
---
term: Amazon RDS
slug: amazon-rds-aws
cluster: aws
---
Relational Database Service. Managed SQL database for PostgreSQL, MySQL, MariaDB, Oracle, and SQL Server. AWS handles OS patching, backups, Multi-AZ failover, and storage scaling.

+++
RDS (Relational Database Service) is managed SQL database hosting. AWS handles OS patching, automated backups, Multi-AZ failover, and storage scaling. You manage schema, queries, indexes, and application configuration.

### Supported Engines

PostgreSQL · MySQL · MariaDB · Oracle · Microsoft SQL Server · IBM DB2 · Aurora (AWS native)

You cannot SSH into an RDS instance — that is the trade-off for managed infrastructure.

### Read Replicas vs Multi-AZ — The Most Important Distinction

These solve completely different problems and are constantly confused:

    Read Replica — ASYNC replication — for READ SCALING:
      Replica actively serves SELECT queries from your application
      Replication is asynchronous — replica may be seconds behind primary
      Failover is NOT automatic — you manually promote when needed
      Can be cross-region and cross-account
      Up to 5 replicas (15 for Aurora)

    Multi-AZ Standby — SYNC replication — for HIGH AVAILABILITY:
      Standby serves ZERO traffic during normal operations
      Replication is synchronous — standby is always identical to primary
      Failover is AUTOMATIC — 60-120 seconds, DNS updated, no manual action
      Within one region only

    Production setup:
    Primary → SYNC → Multi-AZ Standby (serves nothing, ready for failover)
    Primary → ASYNC → Read Replica (serves read traffic, slightly behind)

### Storage Auto Scaling

Enable it on every production instance. Without it, a full disk causes immediate write failures — every INSERT and UPDATE starts failing. With auto scaling, RDS expands storage automatically when free space drops below 10%.

### RDS Encryption

Must be enabled at creation — cannot be added to an existing instance. Encrypts volumes, automated backups, snapshots, and read replicas.

To encrypt an existing unencrypted instance:
1. Take a snapshot
2. Copy the snapshot with encryption enabled
3. Restore from the encrypted snapshot as a new instance
4. Update application connection string

### Backup Options

    Automated backups: daily snapshot + continuous transaction logs
      Retention: 1-35 days. Set to 35 for production.
      PITR: restore to any specific second within retention window.

    Manual snapshots: taken on demand, never expire automatically.
      Always take one before schema migrations, major upgrades, or risky operations.

### RDS Proxy

Lambda and containerised workloads can create thousands of database connections simultaneously, overwhelming RDS. RDS Proxy pools connections — Lambda connects to the Proxy, Proxy maintains a small pool of real database connections.

> 📌 **Remember:** Read Replica = scale reads via ASYNC replication. Multi-AZ = survive failures via SYNC replication. Both should be enabled in production. Confusing them is one of the most common RDS architecture mistakes.
===
---
term: Amazon Redshift
slug: amazon-redshift-aws
cluster: aws
---
AWS's managed data warehouse. Columnar storage makes analytical queries on billions of rows fast. Separate from your production database — ETL loads data here for reporting and BI tools.

+++
Amazon Redshift is AWS's managed data warehouse — a columnar database optimised for analytical queries (OLAP) on billions of rows. It is separate from your production database. ETL jobs move data from RDS, DynamoDB, and S3 into Redshift where analysts and BI tools can query it without impacting production.

### Why Columnar Storage Makes Analytics Fast

    Row storage (how RDS stores data):
      Each row stored together: id, name, city, amount, date, status
      SELECT SUM(amount) → must read ALL columns of ALL rows
      On 500 million rows: slow, wastes I/O reading unused columns

    Columnar storage (how Redshift stores data):
      Each column stored together: all ids, then all names, then all amounts
      SELECT SUM(amount) → reads ONLY the amount column, skips everything else
      On 500 million rows: reads 1/6th the data → 6x faster at minimum

    Additional: columnar data compresses much better → less storage, less I/O

### Cluster Architecture

    Leader Node:        receives SQL queries, plans execution, coordinates compute nodes
    Compute Nodes:      store the actual data, execute query fragments in parallel
    Slices per node:    data divided into slices, processed simultaneously

    More nodes = more parallelism = faster queries on large datasets

### Loading Data — COPY is the Only Correct Method for Bulk Loads

    Never use INSERT for bulk data loading into Redshift
    INSERT one row at a time → sequential → extremely slow for large datasets

    COPY command: all Compute Nodes download their data slices from S3 in parallel
    COPY orders
    FROM 's3://devops-analytics/orders/'
    IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftS3Role'
    FORMAT AS PARQUET;

### Redshift Serverless

No cluster to size, no nodes to manage. Scales automatically. Pay per second of compute.

    Use for: intermittent analytics workloads, unknown query patterns, development
    Provisioned cluster: better for predictable, continuous heavy analytical workloads

### Redshift Spectrum

Query data stored in S3 directly from Redshift SQL without loading it:

    CREATE EXTERNAL SCHEMA s3_data FROM DATA CATALOG DATABASE 'devops_analytics' ...
    SELECT city, COUNT(*) FROM s3_data.orders WHERE year='2024' GROUP BY city;

Data stays in S3 (cheap object storage). Redshift reads on demand. $5.00 per TB scanned — same as Athena.

### Redshift vs Athena

Both query data. Different use cases:

    Athena: serverless SQL on S3, no loading required, $5/TB scanned
            Best for: ad-hoc queries, exploring raw data, variable query patterns

    Redshift: data warehouse, faster for complex joins and aggregations, sort keys and dist keys
              Best for: regular reporting, complex BI queries, data needing optimised storage

> 📌 **Remember:** Redshift is not a replacement for your production database. It is an analytical database. Production applications use RDS, Aurora, or DynamoDB. Data analysts and BI dashboards use Redshift. Move data from production to Redshift via nightly ETL jobs using AWS Glue.
===
---
term: Amazon S3
slug: amazon-s3-aws
cluster: aws
---
Simple Storage Service. Object storage for files of any type up to 5 TB each. Globally unique bucket names, virtually unlimited capacity, and 11 nines of durability across multiple Availability Zones.

+++
S3 (Simple Storage Service) is AWS object storage. You store files — called objects — inside containers called buckets. No capacity to provision, no filesystem to manage. Virtually unlimited scale with 11 nines of durability.

### Objects and Keys

An object is any file. The key is its full path inside the bucket — including what looks like folder names (they are just slashes in the key, not real directories).

    s3://hotstar-assets-prod/thumbnails/shows/mirzapur/ep1.jpg
    Bucket: hotstar-assets-prod
    Key:    thumbnails/shows/mirzapur/ep1.jpg
    Prefix: thumbnails/shows/mirzapur/

### Storage Classes — Automatic Cost Optimisation

| Class | Access pattern | Retrieval fee | Min duration | Use for |
|---|---|---|---|---|
| Standard | Frequently accessed | None | None | Active data |
| Standard-IA | Infrequent, needs fast retrieval | Per GB | 30 days | Backups, DR copies |
| One Zone-IA | Infrequent, can be recreated | Per GB | 30 days | Derived data like thumbnails |
| Glacier Instant | Quarterly access | Per GB | 90 days | Archives needing ms retrieval |
| Glacier Flexible | Annual access | Per GB | 90 days | Long-term archives |
| Deep Archive | 7-10 year retention | Per GB | 180 days | Regulatory archives |
| Intelligent-Tiering | Unknown pattern | None | None | When access pattern is unpredictable |

Lifecycle rules automate transitions: Standard → Standard-IA after 30 days → Glacier after 90 days → expire after 365 days.

### Access Control — The Decision Rule

A request to S3 is allowed if: (IAM policy allows it) OR (Bucket policy allows it) AND (no explicit Deny anywhere).

An explicit Deny always wins — over any Allow, in any policy, anywhere.

### Block Public Access

Four settings that override bucket policies and ACLs trying to make buckets public. All four are ON by default for every new bucket. This is the safety net that prevents accidental data exposure.

Only disable Block Public Access when you specifically need a public bucket (static website, public downloads). Every other bucket should have all four settings on.

### Versioning

    Without versioning: overwrite a file → old version permanently gone
    With versioning: overwrite a file → new version ID assigned, old version preserved
    Delete with versioning: creates a delete marker — file appears gone, versions still exist
    Restore: delete the delete marker → original file reappears

### Performance

    3,500 PUT/COPY/POST/DELETE requests per second per prefix
    5,500 GET/HEAD requests per second per prefix
    Spread objects across many prefixes to multiply throughput

    Files above 5 GB: must use multipart upload
    Files above 100 MB: recommended to use multipart upload
    Parallel part uploads → faster, failed part = retry only that part

### Encryption

    SSE-S3: default, AWS manages keys, zero config
    SSE-KMS: KMS manages keys, full CloudTrail audit trail per access
    SSE-C: you provide keys in request headers
    Client-side: you encrypt before upload, AWS never sees plaintext

> 📌 **Remember:** Bucket names are globally unique across all AWS accounts worldwide. A name used by anyone is unavailable to everyone else. Use a pattern like company-project-environment-accountid to avoid conflicts.

> 🔴 **Common Mistake:** Setting the S3 server access log destination to the same bucket being logged. Every access creates a log → which is an access → which creates another log → bucket grows uncontrollably. Always use a separate dedicated logging bucket.
===
---
term: Amazon SNS
slug: amazon-sns-aws
cluster: aws
---
Simple Notification Service. A pub/sub messaging service where one message published to a topic is delivered to all subscribers simultaneously. Used for fan-out, notifications, and event broadcasting.

+++
SNS (Simple Notification Service) is a pub/sub messaging service. One message published to a topic is delivered to ALL subscribers simultaneously — unlike SQS where each message goes to one consumer.

### How SNS Works

    Order Service publishes once to SNS Topic "order-events"
        ↓
    All subscribers receive the same message simultaneously:
      Fraud Detection service → receives it
      Shipping service → receives it
      Email notification → receives it
      Analytics queue → receives it

    Order Service only knows about SNS — it does not know who is subscribed.
    Adding a new subscriber never requires changing the Order Service.

### The Fan-Out Pattern — SNS + SQS Together

SNS broadcasts and moves on. If a subscriber is temporarily down, the message is lost forever — SNS does not persist messages.

Solution: subscribe SQS queues to the SNS topic instead of services directly:

    Event → SNS Topic
                → SQS Queue A → Fraud Service worker (message persists in queue)
                → SQS Queue B → Shipping Service worker (message persists in queue)
                → Lambda → immediate processing (fire and forget)

    Benefits:
    Push once to SNS — fans out to all queues automatically
    Each SQS queue holds the message even if the consumer is temporarily down
    Each service scales independently
    Add a new subscriber → create new SQS queue → subscribe to SNS → done

### Message Filtering

By default all subscribers receive all messages. Filter policies let each subscriber receive only relevant messages:

    SNS Topic (all order events)
    ├── Filter: {"status": ["placed"]}    → Fraud Queue (new orders only)
    ├── Filter: {"status": ["cancelled"]} → Refund Queue (cancellations only)
    ├── Filter: {"amount": [{"numeric": [">=", 10000]}]} → High-value alert
    └── No filter → Analytics Queue (receives every event)

### Subscriber Types

    SQS Queues (most common — adds persistence and fan-out durability)
    Lambda functions (immediate processing)
    Kinesis Data Firehose (stream to S3, Redshift, OpenSearch)
    HTTP/HTTPS endpoints
    Email (plain text, for internal alerts only)
    SMS
    Mobile push notifications (Apple APNS, Google FCM)

### SNS vs SQS vs EventBridge

    SQS: queue — each message goes to one consumer, persists until consumed
    SNS: pub/sub — each message goes to all subscribers, not persisted
    EventBridge: event routing with rich filtering — routes to many targets, cross-account

> 📌 **Remember:** SNS email is plain text, requires the recipient to confirm a subscription, and has no formatting or tracking. For transactional customer emails (order confirmations, invoices) use SES. SNS email is only appropriate for internal ops alerts and developer notifications.
===
---
term: Amazon SQS
slug: amazon-sqs-aws
cluster: aws
---
Simple Queue Service. A managed message queue that decouples producers from consumers. Messages wait in the queue until consumed. Each message is processed by exactly one consumer.

+++
SQS (Simple Queue Service) is a fully managed message queue that decouples services. Producers drop messages in. Consumers read and process them. Each message is processed by exactly one consumer. The queue absorbs traffic spikes and handles failures gracefully.

### Standard Queue vs FIFO Queue

    Standard Queue:
      Unlimited throughput — no cap on messages per second
      At-least-once delivery — message may arrive more than once (design consumers to be idempotent)
      Best-effort ordering — may arrive out of order
      Use for: high-volume workloads where occasional duplicates are acceptable

    FIFO Queue:
      Up to 300 msg/sec (3,000 with batching in groups of 10)
      Exactly-once processing — deduplication ID prevents duplicates within 5-minute window
      Strict first-in-first-out ordering guaranteed
      Use for: financial transactions, inventory updates, any order-sensitive processing

### Visibility Timeout — Critical to Understand

When a consumer reads a message, the message becomes invisible to all other consumers for the visibility timeout duration. The consumer has this window to process and delete the message.

    Consumer reads message → invisible to others for 30 seconds (default)
    Consumer processes and deletes → message permanently removed
    Consumer fails or times out → message reappears → another consumer picks it up

    Too short: message reappears before processing finishes → duplicate processing
    Too long: if consumer crashes, message stays invisible for hours before retrying
    For Lambda consumers: set visibility timeout to at least 6x the Lambda timeout

### Long Polling — Always Enable

    Short polling (default): SQS returns immediately even if queue is empty → wasted API calls
    Long polling: SQS holds the connection up to 20 seconds, returns when a message arrives

    Set "Receive message wait time" to 20 seconds on every queue. Always.

### Dead Letter Queue

After a message fails processing N times (maxReceiveCount), SQS moves it to the DLQ automatically. Inspect failed messages, fix the bug, then redrive them back to the original queue.

### SQS as a Buffer

SQS absorbs traffic spikes that would overwhelm a database or downstream service:

    Traffic spike → 50,000 writes/second hit SQS (queue absorbs all of it)
    Consumer reads at safe 500/second → inserts into RDS at a controlled rate
    No data lost. RDS never overwhelmed. Spike processed gradually.

### SQS + Auto Scaling Group

    Scale EC2 workers based on ApproximateNumberOfMessages metric
    Queue deep → CloudWatch alarm → ASG scales out more workers
    Queue empty → CloudWatch alarm → ASG scales in to minimum
    Workers always match workload — pay for exactly the compute needed

> 📌 **Remember:** SQS delivers each message to ONE consumer. If multiple services need the same message (e.g. fraud check AND shipping AND email all need an order event), use SNS to fan-out to multiple SQS queues — one per service. Each gets its own copy.
===
---
term: AMI
slug: ami-aws
cluster: aws
---
Amazon Machine Image. A pre-built template containing the OS, installed software, and configuration used to launch EC2 instances. Custom AMIs with your app pre-installed reduce boot time from minutes to seconds.

+++
An AMI (Amazon Machine Image) is the template every EC2 instance starts from. It contains the operating system, pre-installed software, configuration, and attached EBS snapshot references. When you launch an EC2, AWS copies the AMI onto a fresh EBS volume and boots from it.

### Three Types of AMI

    AWS-provided:   Amazon Linux 2023, Ubuntu 22.04, Windows Server — maintained by AWS
                    Default usernames: Amazon Linux → ec2-user, Ubuntu → ubuntu, Windows → Administrator
    Marketplace:    Vendor-built with software pre-installed — WordPress, LAMP stack, firewalls
                    Some are free, some have additional licensing fees
    Custom:         You build from a running instance — your app already installed and configured
                    The most valuable type for production Auto Scaling Groups

### AMI and EBS Snapshots

Creating a custom AMI involves two things you must understand:

    You click "Create Image" on a running EC2 instance
        ↓
    AWS snapshots every attached EBS volume automatically
        ↓
    AMI stores references to those snapshots (not the data itself)
        ↓
    Launch from AMI → AWS creates fresh EBS volumes from those snapshots
    New EC2 has identical disk state to the source instance

### Why Custom AMIs Matter for Auto Scaling

This is the highest-impact optimisation for any Auto Scaling Group:

    Base Amazon Linux + User Data script:
      Boot → apt install → npm install → build app → start server
      Time before instance can serve traffic: 8-10 minutes
      ASG cooldown must be at least 8-10 minutes → slow, over-provisions during spikes

    Custom AMI with app pre-installed:
      Boot → app already there → start server
      Time before instance can serve traffic: 60-90 seconds
      ASG cooldown can be 90 seconds → reacts fast, scales precisely

### Cross-Region Copy

AMIs are region-specific. To use an AMI in another region:

    EC2 → AMIs → select AMI → Actions → Copy AMI → select target region
    AWS copies all underlying EBS snapshots to the target region
    New AMI ID is assigned in the target region

### Sharing AMIs

    AMIs can be made public (shared with all AWS accounts)
    AMIs can be shared with specific AWS accounts by account ID
    Encrypted AMIs can only be shared if you also share the KMS key

> ⚠️ **Security:** Deleting an AMI does NOT automatically delete its underlying EBS snapshots. Snapshots remain and continue billing you. Always check for and delete orphaned snapshots after deregistering an AMI.

> 💡 **Tip:** When building a custom AMI, install and configure everything, run the app once to verify it works, then create the image. Test the AMI by launching a new instance from it before using it in your Auto Scaling Group Launch Template.
===
---
term: Auto Scaling Group
slug: auto-scaling-group
cluster: aws
---
A managed fleet of EC2 instances that scales automatically. Launches instances when load increases, removes them when load drops, and replaces unhealthy instances without any human involvement.

+++
An Auto Scaling Group manages a fleet of EC2 instances automatically. It launches instances when load increases, removes them when load drops, and replaces unhealthy instances without any human action — 24 hours a day.

### The Three Numbers

    Minimum  : 2   — never go below this, always at least 2 for high availability
    Desired  : 4   — current target, scaling policies change this number
    Maximum  : 10  — never exceed this, your cost protection ceiling

When a scaling event fires, ASG adjusts the desired number and then launches or terminates instances to match it. Minimum and Maximum are hard walls desired can never cross.

### Launch Template

The blueprint ASG uses for every new instance it creates. Defines: AMI, instance type, Security Groups, IAM Role, User Data script, EBS volumes. ASG uses this every time — every instance is identical.

Always use Launch Templates. Launch Configurations are deprecated.

### How ASG and Load Balancer Work Together

    ASG launches new instance
        ↓ registers with LB Target Group automatically
        ↓ LB runs health check
        ↓ passes → LB sends traffic

    Instance fails health check
        ↓ LB stops sending traffic
        ↓ ASG terminates the instance
        ↓ ASG launches a fresh replacement from Launch Template
        ↓ Replacement passes health check → traffic resumes
    Total self-healing time: 3-5 minutes, zero human action.

### Four Scaling Policies

    Target Tracking:  pick a target metric value, ASG manages alarms and scaling automatically
                      "keep average CPU at 50%" — simplest policy, start here
    Step Scaling:     tiered responses — add 2 at 70% CPU, add 5 at 90% CPU
    Scheduled:        time-based — scale up Monday 8:30 AM (Zerodha market open), down 4 PM
    Predictive:       ML analyses 14 days of traffic history, pre-scales before spike arrives

### Cooldown Period

After scaling, ASG waits (default 300 seconds) before scaling again. Without cooldown it would keep adding instances while new ones are still booting — over-provisioning massively.

Pre-baked custom AMI: boot in 90 seconds → set cooldown to 90 seconds → ASG reacts 3x faster.

### Instance Termination Policy

When scaling in, ASG decides which instance to terminate:
1. Balance across AZs first
2. In that AZ: oldest Launch Template version
3. Tied: closest to billing hour

### Lifecycle Hooks

Pause an instance at launch or termination. Run custom logic — register with service discovery, pull secrets, warm up cache — before the instance receives traffic or terminates.

> 📌 **Remember:** ASG itself is completely free — you pay only for the EC2 instances it creates. This means there is no reason NOT to run every production workload inside an ASG even if you never plan to scale. You get self-healing infrastructure at zero extra cost.

> 💡 **Tip:** For SQS-based worker fleets, scale on ApproximateNumberOfMessages instead of CPU. Queue builds → workers scale out. Queue drains → workers scale in. Perfect correlation between work available and compute running.
===
---
term: AWS CloudTrail
slug: cloudtrail-aws
cluster: aws
---
Records every API call made in your AWS account — console clicks, CLI commands, and SDK calls. Answers who did what, when, and from where. 90 days of history free, longer with an S3 Trail.

+++
CloudTrail records every API call made in your AWS account — every console click, every CLI command, every SDK call, and every service-to-service call. It answers: who took this action, when, from where, and on which resource.

### What Gets Logged

    Management Events (logged by default, free):
      Operations performed on AWS resources
      Examples: launching EC2, modifying a Security Group, creating an IAM user,
                changing an S3 bucket policy, updating a Lambda function
      Can separate Read events (describe, list, get) from Write events (create, delete, modify)

    Data Events (NOT logged by default — must explicitly enable):
      Object-level operations on resources
      Examples: S3 GetObject, PutObject, DeleteObject (which files were read/written)
                Lambda Invoke (which function was called and by whom)
                DynamoDB GetItem, PutItem (which records were accessed)
      These generate high volume and have additional cost

    CloudTrail Insights Events:
      ML-based anomaly detection on management events
      Detects unusual API call spikes, unexpected resource provisioning bursts
      Creates an Insights finding and an EventBridge event

### 90 Days vs Trail

    Default: 90 days of management event history stored and searchable for free
    Trail: creates permanent storage by streaming events to an S3 bucket
      Benefits: indefinite retention, query with Athena, cross-region, log validation

    For compliance: always create a Trail. Always enable log file validation.
    Log file validation: CloudTrail signs each log file. If someone deletes or modifies a file,
    validation detects the tampering.

### CloudTrail + EventBridge = Real-Time Response

    Root user logs into the console
        ↓ CloudTrail records the event within seconds
        ↓ EventBridge rule matches: source=aws.signin, userIdentity.type=Root
        ↓ SNS sends email to security team immediately

    EC2 instance terminated at 2 AM
        ↓ CloudTrail records ec2:TerminateInstances
        ↓ EventBridge detects it
        ↓ Lambda creates incident, records who terminated it and from what IP

### Protecting Your Audit Logs

    Store CloudTrail logs in a dedicated S3 bucket in a separate security account
    Enable S3 Object Lock (WORM) on the bucket — logs cannot be deleted or modified
    Even if the main account is fully compromised → audit logs remain intact and trustworthy

    Alert on CloudTrail being stopped:
    EventBridge rule matching StopLogging or DeleteTrail → immediate SNS alert
    (Attackers often disable CloudTrail as one of their first actions)

### Querying CloudTrail with Athena

    Create an Athena table over your CloudTrail S3 bucket
    Query months of API history with SQL:

    SELECT eventTime, userIdentity.arn, sourceIPAddress, eventName
    FROM cloudtrail_logs
    WHERE eventName = 'DeleteSecurityGroup'
    AND eventTime > '2024-01-15'
    ORDER BY eventTime DESC LIMIT 100;

> 📌 **Remember:** S3 object-level operations (GetObject, PutObject, DeleteObject) are Data Events and are NOT logged by default. If you need to know who accessed which files in a compliance-critical S3 bucket, you must explicitly enable Data Events for that bucket when creating the Trail. Many teams assume everything is logged — this gap is where breaches go undetected.
===
---
term: CloudFormation Stack
slug: cloudformation-stack-aws
cluster: aws
---
A deployed instance of a CloudFormation template. All resources in the stack are created, updated, and deleted together. Infrastructure defined as code — repeatable, version-controlled, consistent across environments.

+++
A CloudFormation Stack is a deployed instance of a CloudFormation template. All resources defined in the template — VPC, EC2 instances, RDS databases, IAM roles, Security Groups — are created, updated, and deleted together as a single managed unit.

### Why Infrastructure as Code

    Click-ops (manual console):
      Dev environment created by Arjun → his choices, his naming conventions
      Prod environment created by Priya → different choices, subtle differences
      "Works in dev, fails in prod" → nobody can tell why → hours of debugging

    CloudFormation:
      One template → deploy as dev stack → identical environment
      Same template → deploy as prod stack → identical environment
      Environments are guaranteed identical. Changes are tracked in Git. Reviewable.

### Template Structure

    AWSTemplateFormatVersion: "2010-09-09"
    Parameters:     variables passed in at deploy time (Environment=dev/prod)
    Mappings:       lookup tables (AMI IDs per region)
    Resources:      the actual AWS resources — only mandatory section
    Outputs:        values to export after creation (LB DNS name, instance ID)

    Key intrinsic functions:
    !Ref         → reference a parameter or resource
    !Sub         → string substitution: "bucket-${Environment}"
    !GetAtt      → get resource attribute: ALB DNS name
    !ImportValue → import output from another stack (cross-stack reference)

### Stacks and Change Sets

    Create stack → all resources created in dependency order
    Update stack → create a Change Set first

    Change Set: preview exactly what will change before applying
      Shows: adding 1 Security Group, modifying 1 EC2 tag, deleting 0 resources
      Review → Execute → changes applied safely

    Never update a production stack without reviewing a Change Set first.

### Stack Drift

Someone manually changes a resource outside of CloudFormation (console, CLI, another tool):

    CloudFormation → Stack Actions → Detect drift
    Shows which resources changed and exactly what the differences are
    Fix: update the template to match, or revert the manual change

Drift silently makes your template out of sync with reality. Detect and fix it regularly.

### Deletion Policy — Protect Your Data

By default, deleting a stack deletes all its resources — including databases with live data:

    DeletionPolicy: Retain   → resource survives stack deletion (must clean up manually)
    DeletionPolicy: Snapshot → CloudFormation takes a snapshot before deleting (RDS, EBS)

Set DeletionPolicy: Retain or Snapshot on every resource containing data:
RDS instances, S3 buckets, DynamoDB tables, EBS volumes.

### StackSets — Deploy Across Many Accounts

    One template → deploy to 15 AWS accounts simultaneously
    One operation → creates 15 stacks, one per account
    Use for: enforce security baselines across all organisation accounts,
             deploy monitoring in every account, ensure compliance resources exist everywhere

> 🔴 **Common Mistake:** Making manual changes to resources managed by CloudFormation. Changes should only come through the template. Manual changes cause stack drift, create inconsistency between environments, and can cause the next CloudFormation update to fail or overwrite your manual change silently.

> 💡 **Tip:** Use cross-stack references instead of hardcoding resource IDs in templates. Stack A creates a VPC and exports VPC ID. Stack B imports that VPC ID. This keeps each stack smaller, focused, and independently deployable. Large monolithic stacks become hard to update safely.
===
---
term: CloudWatch Alarm
slug: cloudwatch-alarm-aws
cluster: aws
---
A CloudWatch feature that watches a single metric and triggers an action when it crosses a threshold. Can stop/start/recover EC2 instances, trigger Auto Scaling, or send SNS notifications.

+++
A CloudWatch Alarm watches a single metric and triggers an automated action when it crosses a threshold you define. Alarms enable automated responses to operational conditions — scaling, recovery, and alerting — without human intervention.

### Three Alarm States

    OK:                 metric is within the acceptable range
    ALARM:              threshold has been crossed — action triggered
    INSUFFICIENT_DATA:  not enough data points yet to evaluate the metric

### Alarm Actions — What Happens When ALARM Fires

    EC2 actions:
      Stop instance          → cleanly stop the instance
      Terminate instance     → permanently terminate
      Reboot instance        → restart the OS
      Recover instance       → migrate to healthy hardware (for hardware failures)

    Auto Scaling:
      Scale out policy → add instances
      Scale in policy  → remove instances

    SNS notification:
      Email, SMS, Slack via Lambda, PagerDuty, any HTTP endpoint

### EC2 Instance Recovery

When the underlying hardware fails (StatusCheckFailed_System), CloudWatch can automatically recover the instance:

    Alarm: StatusCheckFailed_System ≥ 1 for 2 consecutive minutes
    Action: EC2 Instance Recovery
    Result: AWS migrates the instance to healthy hardware
    Keeps: same private IP, same public IP, same Elastic IP, same instance ID, same metadata

Different from a reboot — the instance moves to different physical hardware while keeping its identity.

### Composite Alarms — Reduce Alert Fatigue

A single metric alarm firing on every brief CPU spike causes alert fatigue. Engineers start ignoring pages. Composite Alarms combine multiple alarms with AND/OR logic:

    Alarm A: CPU > 80% for 5 minutes
    Alarm B: Memory > 90% for 5 minutes

    Composite Alarm: A AND B must both be in ALARM state

    CPU spikes alone → Composite stays OK → no alert
    Memory spikes alone → Composite stays OK → no alert
    Both high simultaneously → Composite fires → page the on-call engineer

This dramatically reduces false positives while ensuring real problems get attention.

### Metric Math Alarms

Create an alarm on a calculated expression combining multiple metrics:

    Available memory % = (MemoryAvailable / MemoryTotal) × 100
    Alarm when available memory < 20%

### Testing Your Alarm Pipeline

Force ALARM state immediately without waiting for real threshold breach:

    aws cloudwatch set-alarm-state       --alarm-name my-production-alarm       --state-value ALARM       --state-reason "Testing alarm pipeline"

    Verify: did the SNS email arrive? Did the ASG scale? Did Lambda fire?
    Always test alarms after creating them. Untested alarms often do not work when needed.

> 📌 **Remember:** CloudWatch collects most metrics every 60 seconds by default. For alarms that need faster detection, enable detailed monitoring on EC2 instances (10-second intervals). Custom metrics can be published at 1-second resolution if needed.
===
---
term: DAX
slug: dax-dynamodb
cluster: aws
---
DynamoDB Accelerator. A fully managed in-memory cache for DynamoDB that delivers microsecond read latency. Drop-in compatible — uses the same API as DynamoDB, requiring zero application code changes.

+++
### What is DAX

DAX sits between your application and DynamoDB. Frequently accessed items are returned from DAX's in-memory cache in microseconds instead of the single-digit milliseconds DynamoDB takes.

    Without DAX:
      1,000 requests for product:P001 → 1,000 DynamoDB reads → single-digit ms each

    With DAX:
      First request → DAX miss → reads from DynamoDB → caches in DAX
      Next 999 requests → DAX hit → returned in microseconds
      DynamoDB receives 1 read instead of 1,000

### Zero Code Changes

DAX is the only AWS caching solution that requires zero application code changes. Just change the endpoint.

    Old endpoint: dynamodb.ap-south-1.amazonaws.com
    New endpoint: my-cluster.abc123.dax-clusters.ap-south-1.amazonaws.com

    The SDK call is identical — DAX understands the DynamoDB API natively.

    Compare to ElastiCache (for RDS):
      Requires code: check cache first, miss → query DB, store result, return
      DAX handles all of that transparently

### What DAX Caches

    Item cache: individual items fetched by GetItem
    Query cache: results of Query and Scan operations

    Write operations (PutItem, UpdateItem, DeleteItem) go directly to DynamoDB
    DAX invalidates its cache for the affected items automatically

### When DAX Is the Right Choice

    Heavily read applications reading the same items repeatedly
    Need microsecond latency (DynamoDB single-digit ms is not fast enough)
    Eventually consistent reads are acceptable (DAX does not guarantee strong consistency)

### When DAX Is Wrong

    Applications needing strongly consistent reads — DAX cache may be stale
    Write-heavy applications — DAX adds no value for writes
    Applications that read each item only once — no cache benefit

### DAX vs ElastiCache for DynamoDB

| | DAX | ElastiCache |
|---|---|---|
| Code changes | None — same DynamoDB API | Required — explicit cache logic |
| What it caches | Individual items and queries | Whatever your code tells it to |
| Strong consistency | Not supported | Application controls this |
| Best for | Simple item/query caching | Complex computed result caching |

> 📌 **Remember:** Try DAX first for DynamoDB read caching. Zero code changes means zero risk of introducing cache bugs. Only reach for ElastiCache if you need to cache computed aggregations or results that DAX cannot cache.
===
---
term: EBS Volume
slug: ebs-volume
cluster: aws
---
Elastic Block Store. A persistent network-attached storage drive for EC2 instances. Data survives instance stop and restart. Locked to one Availability Zone.

+++
EBS (Elastic Block Store) is network-attached block storage for EC2. It behaves like a physical hard drive but connects over a network — persistent, detachable, and moveable between instances in the same Availability Zone.

### Key Characteristics

    Persists independently of the EC2 instance (survives stop, start, reboot)
    Locked to one Availability Zone — cannot cross AZs directly
    One EBS volume can attach to one EC2 at a time (except Multi-Attach on io1/io2)
    Pay for provisioned capacity — not just what you use

### Six Volume Types

| Type | Category | Max IOPS | Boot volume | Best for |
|---|---|---|---|---|
| gp3 | SSD General | 16,000 | Yes | Default choice — always prefer over gp2 |
| gp2 | SSD General | 16,000 | Yes | Legacy — avoid for new volumes |
| io2 Block Express | SSD Provisioned | 256,000 | Yes | Highest-performance production databases |
| io1 | SSD Provisioned | 64,000 | Yes | Production databases (older) |
| st1 | HDD Throughput | N/A | No | Big data, logs, streaming workloads |
| sc1 | HDD Cold | N/A | No | Infrequently accessed archives |

### gp3 vs gp2 — The Key Difference

    gp2: IOPS are TIED to storage size (3 IOPS per GB)
      Want 6,000 IOPS? Must provision 2,000 GB even if you need only 50 GB of space
      Wasteful — paying for storage you do not need just to get IOPS

    gp3: IOPS are INDEPENDENT of storage size
      Baseline: 3,000 IOPS + 125 MB/s at any size
      Add up to 16,000 IOPS and 1,000 MB/s independently — pay only for what you configure
      20% cheaper than gp2 at the same size

    Always choose gp3 for new volumes. There is no advantage to gp2 anymore.

### Delete on Termination

    Root volume (/) → Delete on Termination = ON by default
      Instance terminates → root disk is automatically deleted

    Data volumes → Delete on Termination = OFF by default
      Instance terminates → data volume persists, must be manually deleted

For production instances with important data, disable Delete on Termination on the root volume so the disk survives an accidental termination.

### Snapshots — Point-in-Time Backups

    Snapshots are incremental — only changed blocks since last snapshot are stored
    Each snapshot is self-contained and restorable on its own
    Stored in S3 (managed by AWS — you do not see them as S3 objects)
    Can be copied to another region for cross-region backup
    Can be restored to a new volume in any AZ in the same region (cross-AZ migration)

### Encrypting an Existing Unencrypted Volume

Encryption cannot be added to a live volume. The 4-step process:

    1. Snapshot the unencrypted volume
    2. Copy the snapshot — enable encryption during the copy
    3. Create a new volume from the encrypted snapshot
    4. Detach old unencrypted volume, attach new encrypted volume

> 📌 **Remember:** HDD volumes (st1, sc1) cannot be used as boot volumes. Only SSD volumes (gp2, gp3, io1, io2) can be boot volumes. Use HDD only for data volumes with sequential access patterns.

> 💡 **Tip:** Enable EBS Recycle Bin with a 7-day retention rule. Accidentally deleted snapshots go to the Recycle Bin and can be recovered. Without it, a deleted snapshot is permanently gone — and if it was your only backup of that data, so is the data.
===
---
term: EC2 Instance
slug: ec2-instance
cluster: aws
---
A virtual server in AWS that you rent on demand. You choose the OS, CPU, RAM, and storage — and pay only for the time it runs.

+++
EC2 (Elastic Compute Cloud) is AWS's virtual server service. Instead of buying physical hardware, you rent a virtual machine and pay only while it runs. Every other AWS compute service — ECS, EKS, EMR, SageMaker — ultimately runs on EC2 underneath.

### Instance Naming Format

    m5.2xlarge
    |  |
    |  └── size: micro → small → medium → large → xlarge → 2xlarge → 4xlarge...
    └── family letter: m = general, c = compute, r = memory, i = storage, p/g = GPU
    The number = generation. m6i is newer and better than m5.

### Instance Families

| Family | Optimised for | Use case |
|---|---|---|
| T, M | Balanced CPU and memory | Web servers, APIs, dev environments |
| C | High-performance CPU | Batch processing, video encoding, scientific modelling |
| R, X | Large RAM | In-memory databases, real-time big data processing |
| I, D | High IOPS storage | High-frequency OLTP, distributed file systems |
| P, G | GPU | ML training, video rendering, graphics |

### Purchasing Options

    On-Demand:      pay per second, no commitment, most expensive — for unpredictable workloads
    Reserved (1-3y): up to 72% savings — for steady 24/7 workloads (RDS, production app servers)
    Spot:           up to 90% savings, AWS reclaims with 2-min warning — for fault-tolerant batch jobs
    Savings Plans:  commit to $/hr, flexible across types — best of both
    Dedicated Host: physical server yours alone — for BYOL licensing and compliance

### IAM Role vs Access Keys

The most important EC2 security rule — never store access keys on an instance.

    Wrong: run `aws configure` on EC2, enter personal keys
    → instance compromised → your account compromised
    → keys valid until manually rotated → breach window is indefinite

    Right: attach IAM Role to the EC2 instance
    → SDK automatically fetches temporary credentials every few hours
    → credentials expire automatically → nothing to steal and reuse
    → no keys stored anywhere on disk

### IP Behaviour

    Public IP:   changes every time you stop and start the instance
    Private IP:  never changes — stays for the lifetime of the instance
    Elastic IP:  static public IP you own — does not change on stop/start
                 free when attached, billed when not attached

### User Data Bootstrap

A script that runs once at first boot — installs software, starts services, downloads files. Runs as root. Must start with #!/bin/bash. For recurring changes use SSM Run Command or Ansible.

### Placement Groups

    Cluster:    all instances on same rack → ultra-low latency, high throughput between instances
    Spread:     each instance on separate hardware → maximum fault isolation (max 7 per AZ)
    Partition:  instances in named partitions on separate racks → Hadoop, Kafka, Cassandra

> ⚠️ **Security:** Never open SSH (port 22) to 0.0.0.0/0. Automated scanners hit every public IP on port 22 within minutes of launch. Restrict to your specific IP or use SSM Session Manager with no port 22 at all.

> 📌 **Remember:** Pre-bake your application into a custom AMI. User Data installation takes 8-10 minutes. A pre-baked AMI boots in 60-90 seconds. For Auto Scaling Groups this means ASG reacts 5x faster during traffic spikes.
===
---
term: EC2 Instance Store
slug: ec2-instance-store
cluster: aws
---
Physical NVMe storage directly attached to the EC2 host machine. Highest possible IOPS on AWS with zero network latency. Data is permanently lost when the instance stops or terminates.

+++
### What is Instance Store

Instance Store is physically attached to the server that runs your EC2 instance. Unlike EBS which goes over a network, Instance Store is a direct NVMe connection — the fastest possible storage on AWS.

    EBS Volume:
      EC2 → network → EBS storage (slight latency from network hop)
      Persists when instance stops
      Can be detached and moved

    Instance Store:
      EC2 → direct NVMe → storage on host machine (zero network latency)
      LOST permanently when instance stops or terminates
      Cannot be detached — physically part of the host

### IOPS Comparison

    EBS io2 Block Express: up to 256,000 IOPS
    EBS gp3:               up to 16,000 IOPS
    Instance Store (i3):   up to 3,300,000 IOPS (NVMe direct)

    Instance Store wins on raw speed — every time.

### When Instance Store Is the Right Choice

    Buffer and cache:      Temporary data that your app regenerates on restart
    Scratch space:         Intermediate data during ML training or video processing
    Replica data:          Data replicated from another source — loss is recoverable
    High-speed temp store: Sort buffers, temp tables for databases

### When Instance Store Is Wrong

    Primary database storage → use EBS (data must survive restart)
    User uploaded files      → use S3 (data must be durable)
    Application data         → use EBS (cannot afford to lose it)
    Anything you cannot recreate instantly → use EBS

### Reboot vs Stop vs Terminate

    Reboot:    Instance Store data SURVIVES (same physical host)
    Stop:      Instance Store data LOST (instance may move to different host)
    Terminate: Instance Store data LOST permanently

> 🔴 **Common Mistake:** Using Instance Store for database files because it is faster. The database works great until the instance is stopped for maintenance — and all data is gone. Always use EBS for any data that must survive a restart. Instance Store speed is only worth the risk for truly temporary data.
===
---
term: ECS Task
slug: ecs-task-aws
cluster: aws
---
A running instance of a Task Definition in Amazon ECS — equivalent to a running Docker container. Tasks are managed by ECS Services which keep a desired number of tasks running and replace failed ones automatically.

+++
An ECS Task is a running instance of a Task Definition — the ECS equivalent of executing `docker run`. It is the smallest unit of work in ECS. A Task Definition is the saved blueprint. A Task is one live container (or group of containers) running from that blueprint.

### Task Definition — The Blueprint

A Task Definition defines everything about how your container runs:

    Container image URI:    which Docker image to pull from ECR or Docker Hub
    CPU and Memory:         reserved resources for this task (e.g. 0.5 vCPU, 1 GB)
    Port mappings:          container port to expose (e.g. 8080)
    Environment variables:  configuration the app needs at runtime
    Execution Role:         IAM role for ECS Agent (pull image, write logs)
    Task Role:              IAM role for your application code (read S3, write DynamoDB)
    Log configuration:      where container stdout/stderr goes (CloudWatch Logs)
    Health check:           command to verify the container is working
    Volumes:                EFS mounts for persistent shared storage

### Two IAM Roles — Completely Separate Purposes

This is the most commonly confused concept in ECS:

    ECS Execution Role:
      Used by the ECS Agent (the ECS infrastructure layer)
      Pulls the container image from ECR
      Sends container logs to CloudWatch Logs
      Fetches secrets from SSM Parameter Store at task startup

    ECS Task Role:
      Used by YOUR APPLICATION CODE running inside the container
      Read files from S3
      Write messages to SQS
      Query DynamoDB
      Call Secrets Manager at runtime

    EC2 Instance (runs on this)
    ├── Execution Role → ECS Agent → ECR, CloudWatch, SSM
    └── Container App (your code)
          └── Task Role → S3, DynamoDB, SQS

### Launch Types

    Fargate:  AWS manages all compute. You define CPU and memory. No EC2 to see or manage.
              Pay per task second. Scale by adjusting task count.
    EC2:      You provision and manage EC2 instances. ECS places containers on them.
              Pay for EC2 instances whether running containers or not.

### ECS Service — Keeps Tasks Running

An ECS Service maintains a desired count of running tasks:

    Service: desired 3 tasks
    Task crashes → Service detects → launches replacement automatically
    New deployment → rolling update → replace tasks one at a time → zero downtime
    ALB integration → new tasks register automatically → old tasks drain connections before termination

### Task Placement (EC2 Launch Type)

ECS must decide which EC2 instance to place each task on:

    Spread: distribute tasks across multiple instances and AZs (best for HA)
    Binpack: fill one instance before using another (best for cost efficiency)
    Random: assign randomly across available instances

> 🔴 **Common Mistake:** When a Fargate task stops immediately after starting, the cause is almost always visible in CloudWatch Logs. Container stdout and stderr are sent there if you configured the awslogs log driver (which the console does by default). Check logs before spending time on network or IAM debugging — the exit reason is almost always one line in the logs.
===
---
term: ElastiCache
slug: elasticache-aws
cluster: aws
---
Managed in-memory caching service for Redis and Memcached. Returns frequently accessed data in under 1 millisecond — far faster than any database query. Reduces database load for read-heavy applications.

+++
ElastiCache is AWS's managed in-memory caching service for Redis and Memcached. It returns frequently accessed data in under 1 millisecond — far faster than any database query. Reduces read load on RDS and DynamoDB by orders of magnitude for read-heavy workloads.

### Why Caching Matters

    Without cache:
      1,000 users request the same restaurant menu simultaneously
      → 1,000 identical SELECT queries hit RDS every minute
      → RDS CPU climbs → all queries slow down → users wait longer

    With ElastiCache Redis:
      First request: cache miss → query RDS → store result in Redis
      Next 999 requests: cache hit → returned from Redis in <1ms
      RDS receives 1 query instead of 1,000 → stays fast for writes

### Redis vs Memcached — Always Choose Redis

| Feature | Redis | Memcached |
|---|---|---|
| Data structures | Strings, Lists, Sets, Sorted Sets, Hashes, HyperLogLog | Strings only |
| Persistence | Yes — RDB snapshots + AOF write-ahead log | No — memory only |
| Replication | Yes — Multi-AZ with automatic failover | No |
| Pub/Sub messaging | Yes | No |
| Lua scripting | Yes | No |
| Clustering / sharding | Yes | Yes |

There is almost no production scenario where Memcached is the right choice over Redis.

### Three Caching Patterns

**Lazy Loading (Cache-Aside):**

    Check cache → HIT: return in <1ms
    Check cache → MISS: query DB → store in cache → return
    Stale data possible: cache may be seconds or minutes behind DB
    Only caches data that is actually requested

**Write-Through:**

    Every DB write → also write to cache immediately
    Cache always current — zero staleness
    Extra write cost and complexity
    Cache may contain data never actually read

**Session Store:**

    User sessions stored in Redis instead of EC2 instance memory
    Any server behind the load balancer can serve any user
    Eliminates the need for sticky sessions entirely
    Redis TTL handles session expiry automatically

### Multi-AZ for Production

    Primary Redis in ap-south-1a → Read Replicas in ap-south-1b
    Primary fails → automatic failover to replica in ~30 seconds
    Application reconnects to same endpoint — no config changes

### ElastiCache vs DAX

    ElastiCache: general-purpose, requires code changes to check cache explicitly
    DAX: DynamoDB-specific, same API as DynamoDB, zero code changes

For DynamoDB read caching: try DAX first (zero code changes). Use ElastiCache only when you need to cache complex computed results or aggregations that DAX cannot handle.

> 📌 **Remember:** ElastiCache is NOT a transparent proxy between your application and the database. Your application code must explicitly check the cache first, then fall back to the database on a miss, then store the result. It requires deliberate code design — plan for it at architecture time, not as an afterthought.
===
---
term: Glue Data Catalog
slug: glue-data-catalog-aws
cluster: aws
---
A central metadata repository that stores table definitions — column names, data types, and S3 locations — for your data lake. Athena, Redshift Spectrum, and EMR all use it to discover and query data without manual table definitions.

+++
The AWS Glue Data Catalog is the central metadata repository for your data lake. It stores table definitions — column names, data types, partition information, and S3 file locations — so that Athena, Redshift Spectrum, and EMR can discover and query your data without manual table definitions.

### The Problem It Solves

    Without Data Catalog:
      New dataset lands in S3
      Analyst must write:
      CREATE EXTERNAL TABLE orders (order_id STRING, amount DOUBLE, ...)
      ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
      LOCATION 's3://devops-raw/orders/'
      Every schema change → manual DDL update
      Every new analyst → writes the same CREATE TABLE again

    With Glue Data Catalog + Crawler:
      Crawler scans S3 → detects column names and types automatically
      Writes table definition to catalog
      Athena sees the table immediately — no CREATE TABLE needed
      Schema changes detected on next crawler run automatically

### Catalog Structure

    Data Catalog
    └── Database: devops_analytics
          ├── Table: orders
          │     Columns: order_id (string), user_id (string), amount (double), city (string)
          │     Location: s3://devops-raw/orders/
          │     Format: Parquet
          │     Partitioned by: year, month, day
          └── Table: users
                Columns: user_id (string), name (string), email (string)
                Location: s3://devops-raw/users/

### Services That Use the Catalog

    Athena:             runs SQL queries using catalog table definitions as the schema
    Redshift Spectrum:  extends Redshift to query S3 data lake tables via catalog
    Amazon EMR:         Spark and Hive jobs discover datasets via catalog
    Glue ETL jobs:      read catalog to understand source and target schemas
    AWS Lake Formation: governs row-level and column-level access to catalog tables

The catalog is the connective tissue of your data lake — every analytics service reads from it.

### Glue Crawlers

A Crawler scans your data sources, detects structure, and writes or updates table definitions:

    Schedule: on demand, hourly, daily, or weekly
    Sources: S3, RDS, DynamoDB, JDBC databases, MongoDB
    On run: samples files → infers column names and types → creates or updates table
    New partition (new day of data): detected and added automatically on next crawl

### Partitioning — The Most Impactful Optimisation

Organise S3 files as: s3://bucket/orders/year=2024/month=01/day=15/file.parquet

The catalog stores partition locations. Athena uses them:

    Query: WHERE year=2024 AND month=01 AND day=15
    Athena reads: only the matching partition (one day's data)
    vs scanning the entire dataset (years of data)
    Result: 100x less data scanned = 100x cheaper = much faster

### Glue ETL Jobs

Beyond cataloging, Glue runs serverless Spark ETL jobs to transform data:

    CSV files in S3 → Glue ETL job → Parquet files in S3
    Glue Crawler updates the catalog → Athena can query the Parquet immediately

Job Bookmarks: track what was already processed — subsequent runs only process new data.

> 💡 **Tip:** The Glue Data Catalog is a one-time setup that pays dividends forever. Set up Crawlers from day one. Every new dataset that lands in S3 becomes queryable by all your analytics tools in minutes without any manual schema work.
===
---
term: GuardDuty
slug: guardduty-aws
cluster: aws
---
AWS's intelligent threat detection service. Continuously monitors CloudTrail logs, VPC Flow Logs, and DNS logs using ML to detect compromised instances, unauthorized API calls, and cryptocurrency mining.

+++
GuardDuty is AWS's intelligent threat detection service. Enable it once and it immediately starts monitoring your account using ML, behavioural analysis, and threat intelligence — no agents to install, no rules to configure.

### What GuardDuty Monitors

GuardDuty analyses multiple data sources simultaneously:

    CloudTrail Management Events → unusual API calls, unexpected privilege escalation
    CloudTrail S3 Data Events   → suspicious S3 access patterns
    VPC Flow Logs               → unusual traffic flows, connections to known malicious IPs
    DNS Logs                    → instances communicating with suspicious or malware domains
    EKS Audit Logs              → unusual Kubernetes API activity
    RDS Login Events            → unexpected database access patterns
    Lambda Network Activity     → suspicious outbound connections from functions

### What GuardDuty Detects

    Compromised EC2 instance:
      Communicating with known cryptocurrency mining pools (CryptoCurrency:EC2/BitcoinTool)
      Communicating with known command-and-control (C&C) malware servers
      Performing port scanning of other internet-facing systems

    Credential theft and misuse:
      IAM credentials used from a Tor exit node
      API calls from a geolocation that has never been seen before for this account
      Unusual volume of API calls suggesting credential harvesting

    Unauthorized activity:
      Root account being used (any use is suspicious if Root is never used)
      IAM policy changes that expand permissions unexpectedly
      EC2 instances launched in regions you never use

    Data exfiltration:
      Unusual outbound data volume from EC2 or S3
      S3 bucket data being accessed by an unexpected principal

### GuardDuty Finding → Automated Response

GuardDuty generates a finding. It does NOT block anything on its own. Your response infrastructure handles blocking:

    GuardDuty finding created
        ↓
    EventBridge rule matches (finding type, severity)
        ↓
    Lambda function triggered automatically:
      → Isolate the compromised EC2 by changing its Security Group to deny all traffic
      → Add offending IP to WAF block list
      → Revoke the compromised IAM credentials
      → Create incident in PagerDuty / send Slack alert to security team

### GuardDuty vs Inspector vs Macie

| Service | Question it answers | When |
|---|---|---|
| GuardDuty | Is something being attacked or compromised right now? | Continuous real-time |
| Inspector | Does this system have vulnerabilities that could be exploited? | On change or scheduled |
| Macie | Does this S3 bucket contain sensitive data (PII, credentials)? | On demand or scheduled |

All three complement each other and should run simultaneously.

### Protecting GuardDuty Itself

Sophisticated attackers disable GuardDuty as one of their first actions after gaining access. Alert on GuardDuty being disabled:

    EventBridge rule: source=aws.guardduty, detail-type=GuardDuty Finding
      OR
    CloudTrail event: eventName=DeleteDetector or DisassociateMembers
    → Immediate SNS alert to security team

> 📌 **Remember:** GuardDuty is charged per GB of log data analysed. For most accounts this is a few dollars per month — trivially cheap compared to the cost of not detecting a breach. Enable it in every account and every region from day one.
===
---
term: IAM Role
slug: iam-role-aws
cluster: aws
---
An AWS identity with temporary, automatically rotating credentials. AWS services like EC2, Lambda, and ECS assume roles to access other AWS services — without storing any long-term credentials.

+++
An IAM Role is an AWS identity with temporary, automatically rotating credentials. Instead of giving a service a username and password, you attach a role. The service assumes the role and gets short-lived credentials that expire automatically.

### Role vs User

| | IAM User | IAM Role |
|---|---|---|
| Designed for | Human beings | AWS services and applications |
| Credentials | Long-term — password and access keys | Temporary — auto-rotate every 1-12 hours |
| Risk if stolen | High — valid indefinitely until manually rotated | Low — expires automatically |
| Examples | Arjun logs into the console | EC2 reads from S3, Lambda writes to DynamoDB |

### Why Roles Are Safer Than Access Keys on Services

    Wrong approach — access keys on EC2:
    AWS_ACCESS_KEY_ID = AKIAIOSFODNN7EXAMPLE
    AWS_SECRET_ACCESS_KEY = wJalrXUtnFEMI...
    → Instance compromised → credentials exposed
    → Keys valid until someone manually rotates them
    → Attacker has indefinite access

    Right approach — IAM Role on EC2:
    SDK running on EC2 → calls AWS metadata service → gets temp credentials (valid 1-6 hrs)
    → temp credentials expire automatically
    → even if intercepted, short window of validity
    → nothing stored on disk, nothing to leak

### Common Production Roles

    EC2 Instance Role:      app reads S3, writes DynamoDB, calls Secrets Manager
    Lambda Execution Role:  Lambda writes CloudWatch logs, accesses VPC
    ECS Execution Role:     ECS Agent pulls images from ECR, writes container logs
    ECS Task Role:          container application reads S3, sends SQS messages
    CodeBuild Role:         build pipeline accesses ECR, reads SSM parameters
    CloudFormation Role:    CloudFormation creates resources on your behalf

### Trust Policy — Who Can Assume This Role

Every role has a trust policy defining which principals can assume it:

    EC2 trust policy:
    { "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" }

    Cross-account trust policy:
    { "Principal": { "AWS": "arn:aws:iam::OTHER-ACCOUNT-ID:root" }, "Action": "sts:AssumeRole" }

### Cross-Account Access — Role vs Resource-Based Policy

    Role assumption: you switch identities — your Account A permissions PAUSE
      Good for: simple cross-account access, one account at a time

    Resource-Based Policy: target resource invites you — your Account A permissions stay ACTIVE
      Good for: need to access resources in two accounts simultaneously

### Permission Boundary

Sets the maximum permissions a role can ever have — even if the attached policies allow more. Effective permissions = intersection of boundary and identity policy.

> 🔴 **Common Mistake:** Running `aws configure` on an EC2 instance to store personal access keys. This is how most AWS account compromises start. Attach an IAM Role instead — the SDK fetches temporary credentials automatically with zero configuration on the instance.
===
---
term: Kinesis Data Streams
slug: kinesis-data-streams-aws
cluster: aws
---
A real-time streaming service that collects and stores streaming data for 1 to 365 days. Multiple consumers can read the same stream simultaneously and replay data from any point in the retention window.

+++
Kinesis Data Streams collects and stores real-time streaming data — clicks, sensor readings, application logs, financial transactions — and makes it available for multiple consumers to process simultaneously and replay from any point in the retention window.

### The Core Difference from SQS and SNS

    SQS: each message → one consumer, message deleted after consumption, no replay
    SNS: each message → all subscribers at moment of publish, not stored
    Kinesis: each record → all consumers that want it, stored for 1-365 days, replayable

The replay capability is what makes Kinesis unique. A bug in your processing code at 2 PM? Fix the bug, redeploy, and replay all records from 2 PM. SQS cannot do this — once consumed, gone forever.

### Shards — The Capacity Unit

    Each shard handles:
      Ingest: up to 1 MB/s or 1,000 records/second
      Read: up to 2 MB/s per consumer

    Need 5 MB/s ingest → provision 5 shards
    Multiple consumers reading same shard: each gets up to 2 MB/s independently

**Provisioned mode:** you choose shard count, pay per shard per hour
**On-Demand mode:** auto-scales based on peak traffic over last 30 days, pay per GB

### Ordering and Partition Keys

    Records with same Partition Key → always go to same shard → ordered within that shard
    Records with different Partition Keys → may go to different shards

    Use case: partition by UserId so all events for one user arrive in order
    Global ordering (all users in sequence) → use one shard (throughput limited)

### Producers and Consumers

    Producers (send data in):
      AWS SDK direct API calls
      Kinesis Producer Library (KPL) — batching and compression
      AWS services: CloudWatch Logs, IoT Core, Database activity streams

    Consumers (read data):
      Lambda (automatic trigger on new records)
      Amazon Managed Flink (real-time stream processing)
      Kinesis Data Firehose (delivery to S3, Redshift, OpenSearch)
      Custom EC2/ECS applications using Kinesis Client Library (KCL)

### Retention and Replay

    Default retention: 24 hours
    Extended retention: up to 365 days (additional cost per shard per day)
    Replay from any timestamp within retention window

### Kinesis vs MSK (Kafka)

    Kinesis: AWS-proprietary, simpler, AWS-native ecosystem
    MSK: Apache Kafka, open standard, richer ecosystem (Kafka Connect, more consumer types)

> 📌 **Remember:** Managed Flink reads from Kinesis Data Streams — NOT from Kinesis Data Firehose. Firehose is a delivery pipeline you send data to. Kinesis Data Streams is a stream you subscribe to and read from. They are fundamentally different despite the similar naming.
===
---
term: Kinesis Firehose
slug: kinesis-firehose-aws
cluster: aws
---
A fully managed delivery service that loads streaming data into S3, Redshift, OpenSearch, or third-party destinations. Buffers data by size or time and delivers in near-real-time batches. No consumer code needed.

+++
Kinesis Data Firehose is a fully managed delivery service that loads streaming data into destinations automatically. No consumer code. No servers. No scaling to manage. You point it at a source and a destination — it handles the rest.

### How Firehose Works

    Producers send records to Firehose
        ↓
    Firehose buffers records until size or time threshold is reached
        ↓
    Optional: Lambda transform runs on each batch
        ↓
    Firehose delivers the batch to the destination

    Buffering triggers (whichever comes first):
    Size:  1 MB to 128 MB (deliver when this much data has accumulated)
    Time:  60 seconds to 900 seconds (deliver every N seconds regardless of size)

    This buffering is why Firehose is near-real-time — there is always at least 60 seconds of delay. For millisecond latency you need Kinesis Data Streams with your own consumer.

### Destinations

    AWS:          Amazon S3 (most common), Amazon Redshift (via S3 COPY), Amazon OpenSearch
    Third-party:  Splunk, Datadog, New Relic, MongoDB, Coralogix, Dynatrace
    Custom:       Any HTTP endpoint you own

### Lambda Transform — Inline Processing

Before delivery, Firehose can invoke a Lambda function on each batch to transform records:

    Raw JSON records → Lambda transforms:
    → Convert to Parquet (Athena queries cost 90% less on Parquet)
    → Redact sensitive fields (mask credit card numbers before archiving)
    → Add metadata fields (timestamp, partition key, region)
    → Filter out records you do not want to store

### Firehose vs Kinesis Data Streams

| | Kinesis Data Streams | Kinesis Data Firehose |
|---|---|---|
| Purpose | Collect and store streaming data | Deliver streaming data to a destination |
| Consumer code | You write it | None needed — fully managed |
| Latency | Milliseconds | 60+ seconds (buffered) |
| Data retention | 1 to 365 days | No storage — routes and delivers only |
| Replay | Yes | No |
| Multiple consumers | Yes — each reads independently | No — one destination per stream |

### Common Architecture Using Both

    IoT devices → Kinesis Data Streams (collect, store 7 days, replay if needed)
                → Managed Flink consumer (real-time anomaly detection)
                → Kinesis Firehose consumer (delivery to S3 in Parquet format)
                → Athena queries S3 for historical analysis

Streams handles collection and replay. Firehose handles archiving. Each does what it is built for.

> 📌 **Remember:** Firehose has no storage and no API for reading records. Data flows in and flows out to the destination. You cannot subscribe to a Firehose delivery stream the way you subscribe to a Kinesis Data Streams shard. Firehose is delivery, not storage.
===
---
term: KMS Key
slug: kms-key-aws
cluster: aws
---
AWS Key Management Service encryption key. Used to encrypt data across S3, EBS, RDS, DynamoDB, and more. Every encryption and decryption operation is logged in CloudTrail.

+++
KMS (Key Management Service) creates and manages encryption keys used across AWS services. Every S3 bucket encryption, every EBS volume encryption, every RDS encryption — KMS handles the actual key management behind the scenes.

### How KMS Works

    Your app wants to encrypt data:
      Call KMS GenerateDataKey
      KMS returns: plaintext key + encrypted version of that key
      Encrypt your data using the plaintext key
      Store: encrypted data + encrypted key (together)
      Discard the plaintext key — it never persists

    To decrypt:
      Send the encrypted key to KMS Decrypt
      KMS returns the plaintext key
      Decrypt your data
      Every single operation is logged in CloudTrail automatically

### Three Key Types

| Type | Cost | Who manages | Cross-account sharing |
|---|---|---|---|
| AWS Owned | Free | AWS — no visibility | Cannot share |
| AWS Managed | Free | AWS — view only | Cannot share |
| Customer Managed (CMK) | $1/month | You — full control | Yes — shareable |

The most important distinction: only CMKs can be shared across AWS accounts. If you need to share an encrypted EBS snapshot or S3 object with another account, you must use a CMK.

### Encryption Types — Know All Three

    In-flight (TLS):        data encrypted in transit over the network — HTTPS
    Server-side at rest:    server encrypts before writing to disk — S3 SSE-S3, SSE-KMS
    Client-side:            you encrypt before sending — server never sees plaintext

### S3 Encryption Options

    SSE-S3:   AWS manages keys, AES-256, zero cost, default for all new buckets
    SSE-KMS:  KMS manages keys, full CloudTrail audit trail, $0.03 per 10K API calls
    SSE-C:    You provide keys in request headers, AWS encrypts and forgets the key
    Client-side: you encrypt before upload, S3 stores already-encrypted blob

### KMS Quota Impact on High-Throughput S3

SSE-KMS calls KMS on every S3 upload and every download. At scale this becomes a problem:

    1 million S3 downloads per hour → 1 million KMS Decrypt calls per hour
    KMS default quota: 5,500-30,000 requests/second depending on region
    Exceeding quota → KMS throttles → S3 appears to throttle even though S3 is fine
    Fix: request KMS quota increase OR switch high-throughput paths to SSE-S3

### Cross-Region Snapshot Copy

KMS keys are region-specific. Copying an encrypted EBS snapshot to another region:

    Snapshot in ap-south-1 (encrypted with Key-A in ap-south-1)
        ↓ copy to ap-southeast-1
    KMS ReEncrypt: decrypt with Key-A → re-encrypt with Key-B (in ap-southeast-1)
    Snapshot in ap-southeast-1 (encrypted with Key-B)

KMS Multi-Region Keys: same key material in multiple regions. Encrypt in Mumbai, decrypt in Singapore — no cross-region API call needed. Used for DynamoDB Global Tables client-side encryption.

> 📌 **Remember:** AWS Managed Keys and AWS Owned Keys cannot be shared across accounts. If you encrypt a snapshot with an AWS Managed Key and try to share it with another account, they cannot decrypt it. Use a Customer Managed Key for anything that must cross account boundaries.
===
---
term: Lambda Function
slug: lambda-function
cluster: aws
---
A serverless compute unit that runs your code only when triggered by an event. No servers to manage. Pay per millisecond of execution. Maximum 15-minute runtime per invocation.

+++
Lambda is AWS's serverless compute service. You write a function, define what triggers it, and Lambda handles all infrastructure — provisioning, scaling, monitoring, and cleanup. You pay only for the milliseconds your code actually runs.

### How Lambda Works

    Event arrives (API call, file uploaded, message in queue, timer fires)
        ↓
    Lambda spins up an execution environment
        ↓
    Runs your handler function with the event as input
        ↓
    Returns the result
        ↓
    Execution environment stays warm for a while, then shuts down
    Pay: only for the milliseconds your function ran

### Common Triggers

| Trigger | Invocation type | Notes |
|---|---|---|
| API Gateway / ALB | Synchronous | Caller waits for response |
| S3 | Asynchronous | S3 moves on, Lambda processes in background |
| SQS | Poll-based | Lambda polls queue, processes in batches |
| DynamoDB Streams | Poll-based | Every item change triggers the function |
| EventBridge | Asynchronous | Scheduled or event-pattern triggered |
| Kinesis | Poll-based | Real-time stream processing |
| SNS | Asynchronous | Push notification to Lambda |

### Limits That Matter in Production

| Limit | Value |
|---|---|
| Maximum execution time | 900 seconds (15 minutes) |
| Memory | 128 MB to 10,240 MB |
| Disk space (/tmp) | 512 MB default, up to 10,240 MB |
| Concurrent executions per account per region | 1,000 (soft limit — request increase) |
| Deployment package uncompressed | 250 MB |

### Pricing

    Requests: first 1 million per month free → then $0.20 per million
    Duration: first 400,000 GB-seconds free → then $1.00 per 600,000 GB-seconds

    Example: 256 MB function running 200ms, 1 million times per day
    = 50,000 GB-seconds per day = roughly $0.08/day
    Same on a t3.small EC2 running 24/7 = ~$15/month
    Lambda is dramatically cheaper for event-driven, low-duration workloads.

### Cold Starts — The Latency Problem

    Cold start: Lambda spins up a new environment, loads runtime, runs init code, then runs handler
    Warm start: existing environment reused, runs only the handler

    Python / Node.js cold start: 100-500ms (acceptable for most use cases)
    Java / .NET cold start:      1-10 seconds (serious problem for user-facing APIs)

    Fix — move initialisation outside the handler:
    db_client = create_db_connection()   # runs once per cold start, reused on warm calls

    def handler(event, context):
        return db_client.query(...)      # fast on every warm invocation

    Additional fixes:
    Provisioned Concurrency: keep N environments always warm → zero cold starts (paid)
    SnapStart: free for Java — snapshot taken at deploy, restores in milliseconds

### Concurrency and Account-Level Starvation

Without reserved concurrency, one high-traffic function can consume all 1,000 account slots:

    Orders API traffic spike → 950 concurrent Lambda executions
    Payment API → throttled (no slots left) → payments fail
    Fix: set reserved concurrency on critical functions

### Lambda in a VPC

By default Lambda runs in AWS-owned network — cannot reach private RDS or ElastiCache.
Deploy Lambda inside your VPC to reach private resources.
Tradeoff: Lambda inside VPC loses internet access. Add a NAT Gateway to restore it.
Also: use RDS Proxy — Lambda at scale creates many DB connections that overwhelm RDS without pooling.

> 📌 **Remember:** Lambda has a hard 15-minute limit. If your job might run longer, use AWS Batch instead. Batch has no time limit and handles long-running batch compute correctly.
===
---
term: Load Balancer
slug: load-balancer-aws
cluster: aws
---
Distributes incoming traffic across multiple EC2 instances or containers. Continuously health-checks backends and stops routing to unhealthy ones automatically.

+++
A load balancer distributes incoming traffic across multiple targets, health-checks every backend continuously, and stops routing to unhealthy ones automatically. Users connect to the load balancer — never directly to EC2.

### Three Load Balancer Types

**ALB — Application Load Balancer (Layer 7, HTTP/HTTPS)**

Reads HTTP content before routing. Makes intelligent decisions based on URL path, hostname, query strings, and HTTP headers.

    Path-based:    /api → API Target Group, /admin → Admin Target Group
    Host-based:    api.app.in → API servers, admin.app.in → Admin servers
    Query string:  ?platform=mobile → Mobile backend, ?platform=desktop → Desktop backend
    Header-based:  X-Internal: true → Internal service

    Dynamic port mapping: ECS containers get random ports → ALB tracks and routes correctly
    X-Forwarded-For header: real client IP forwarded (EC2 sees ALB IP without it)

    Best for: web apps, microservices, REST APIs, containers

**NLB — Network Load Balancer (Layer 4, TCP/UDP)**

Does not read HTTP content. Passes raw packets through with minimal processing.

    One static Elastic IP per Availability Zone — clients can whitelist specific IPs
    Sub-millisecond latency (ALB is ~1ms, NLB is ~100 microseconds)
    Millions of requests per second
    Passes real client IP directly — no X-Forwarded-For needed

    Best for: gaming, IoT, financial trading, non-HTTP protocols, where clients need static IPs

**GWLB — Gateway Load Balancer (Layer 3, IP packets)**

Routes all traffic through a fleet of security appliances using GENEVE protocol on port 6081.

    All packets → GWLB → security appliance fleet (firewall, IDS, packet inspection) → application
    Best for: deploying third-party firewalls and intrusion detection at scale

### Health Checks

Every 30 seconds, the LB sends a request to each target:

    200 OK response → healthy → keep routing traffic
    Non-200 response → failure counter increases
    3 consecutive failures → marked unhealthy → traffic stopped automatically
    Recovers → re-added to rotation without any manual action

Design your /health endpoint to check real dependencies (database connection, cache availability) — not just return 200 always.

### Security Group Setup

    ALB Security Group: allow 80 and 443 inbound from 0.0.0.0/0
    EC2 Security Group: allow 80 inbound from ALB Security Group ID ONLY

    Never allow 0.0.0.0/0 on EC2. Internet must go through the LB.
    Using SG ID instead of IP: IPs change, SG IDs never change.

### Connection Draining

When an instance is removed from the LB, in-flight requests are given time to complete before termination. Called Connection Draining on CLB, Deregistration Delay on ALB and NLB. Default: 300 seconds.

### Cross-Zone Load Balancing

    ALB: always enabled, free
    NLB: disabled by default, costs money for cross-AZ traffic when enabled

> 📌 **Remember:** ALB does not have a static IP — its IPs rotate. Clients needing a fixed IP to whitelist should use NLB (static per AZ) or put Global Accelerator in front of ALB.
===
---
term: Multi-AZ RDS
slug: multi-az-rds
cluster: aws
---
An RDS high availability configuration that keeps a synchronous standby copy in a different Availability Zone. If the primary fails, RDS automatically promotes the standby in 60-120 seconds with no data loss.

+++
### What is Multi-AZ

Multi-AZ keeps your database alive when an Availability Zone, hardware, or software failure occurs. AWS maintains an exact synchronous copy in a different AZ — always identical, always ready.

    Normal state:
      ALL traffic → Primary in ap-south-1a
      Standby in ap-south-1b → receives SYNC replication, serves NOTHING

    Primary fails (hardware, network, or software issue):
      AWS detects failure
      Standby promoted to primary automatically
      DNS endpoint updated (same endpoint, new target)
      Application reconnects → back online
      Total downtime: 60-120 seconds
      Data loss: zero (SYNC replication means standby was always identical)

### SYNC Replication

    Primary writes a transaction
    Primary waits for standby to confirm it received the write
    Only then does the write complete
    Result: standby is ALWAYS identical to primary — zero lag

    This differs from Read Replica replication (ASYNC) which can have seconds of lag.

### Multi-AZ Standby Does Not Serve Traffic

This is the most common misconception. The standby exists only for failover — it handles zero queries during normal operations.

    Wrong assumption: Multi-AZ doubles my read capacity
    Reality: Multi-AZ only gives you automatic failover

    To scale reads: create Read Replicas
    To survive failures: enable Multi-AZ
    In production: do both

### Multi-AZ Cluster (new option)

Beyond the traditional 1 primary + 1 standby, Multi-AZ Cluster provides 1 writer + 2 readable standby instances across 3 AZs. Standbys can serve read traffic and automatic failover completes in under 35 seconds.

### Failover Triggers

    Primary instance failure
    AZ failure or outage
    OS-level software issue on primary
    Scheduled maintenance requiring a reboot
    You manually trigger it: Reboot with Failover option

> 📌 **Remember:** Enable Multi-AZ on every production RDS instance. The additional cost (you pay for the standby instance) is worth the automatic recovery from failures. Without Multi-AZ, a hardware failure means manual intervention and potentially hours of downtime.
===
---
term: NAT Gateway
slug: nat-gateway-aws
cluster: aws
---
Lets private subnet EC2 instances access the internet for outbound requests without being reachable from the internet. Deployed in a public subnet with an Elastic IP.

+++
NAT Gateway allows private subnet EC2 instances to initiate outbound internet requests — to pull OS updates, download packages, call external APIs — without having a public IP and without being reachable from the internet.

### How NAT Gateway Works

    Private EC2 (10.0.10.5) sends request to 8.8.8.8
        ↓
    Request hits NAT Gateway in the public subnet
        ↓
    NAT Gateway replaces source IP: 10.0.10.5 → 52.66.12.34 (Elastic IP)
        ↓
    Request reaches the internet. Response returns to 52.66.12.34.
        ↓
    NAT Gateway translates back and forwards to 10.0.10.5

    Internet sees: 52.66.12.34 (NAT Gateway Elastic IP) only
    Internet cannot initiate connections TO the private EC2 — only the EC2 can initiate

### Key Facts

| Property | Value |
|---|---|
| Where it lives | Public subnet (always — it needs IGW to reach internet) |
| Needs | An Elastic IP address |
| Bandwidth | 5 Gbps baseline, auto-scales to 100 Gbps |
| Security Groups | Not required (unlike NAT Instance) |
| Managed by | AWS — no patching, no maintenance |
| Cost | Per hour + $0.045 per GB processed |

### One NAT Gateway Per AZ — Why It Matters

    Single NAT Gateway (wrong for production):
      AZ-1b instances → route through NAT GW in AZ-1a → cross-AZ traffic costs $0.01/GB
      If AZ-1a fails → all instances in all other AZs lose internet access simultaneously

    One NAT Gateway per AZ (correct for production):
      AZ-1a instances → NAT GW A (in AZ-1a) → internet
      AZ-1b instances → NAT GW B (in AZ-1b) → internet
      AZ-1a fails → AZ-1b completely unaffected

### NAT Gateway vs VPC Endpoint

For AWS services like S3 and DynamoDB, using NAT Gateway is unnecessary and expensive:

    Without endpoint: Private EC2 → NAT GW ($0.045/GB) → internet → S3
    With endpoint:    Private EC2 → Gateway Endpoint → S3 (free, stays inside AWS)

    10 TB/month to S3 via NAT GW: $450/month
    10 TB/month to S3 via Gateway Endpoint: $0

### NAT Gateway vs NAT Instance

NAT Instance is a regular EC2 configured to forward traffic. It is legacy — predates NAT Gateway.

| | NAT Gateway | NAT Instance |
|---|---|---|
| Managed by | AWS | You (patching, sizing, monitoring) |
| Source/Dest Check | Handled automatically | Must manually disable |
| Bandwidth | Up to 100 Gbps | Limited by instance type |
| HA | Highly available within AZ | Manual setup with ASG |

> 💡 **Tip:** Create VPC Gateway Endpoints for S3 and DynamoDB in every VPC from day one. Free to create, instantly eliminate NAT Gateway costs for those services. For a company with significant S3 data access, this saves hundreds or thousands of dollars per month.
===
---
term: Read Replica
slug: read-replica-aws
cluster: aws
---
A read-only copy of an RDS or Aurora database that handles SELECT queries. Uses asynchronous replication from the primary — there may be seconds of lag. Scales read throughput, not high availability.

+++
### What is a Read Replica

A Read Replica is an additional database instance that continuously receives changes from the primary via asynchronous replication. Your application sends SELECT queries to the replica, keeping the primary free for writes.

    Without Read Replica:
      All traffic → Primary DB
      Heavy reporting query running at 2 PM → slows all writes and reads

    With Read Replica:
      Writes + critical reads → Primary
      Reporting queries, analytics → Read Replica
      Primary is completely unaffected by reporting load

### How Replication Works

    Primary DB writes data
        ↓
    Replication stream (asynchronous)
        ↓
    Read Replica applies the changes
    Typical lag: milliseconds to a few seconds

    ASYNC means: replica may be slightly behind primary
    A write on primary may not be immediately visible on replica
    This is acceptable for reporting — not for reading your own writes

### Read Replica Limits

    Standard RDS: up to 5 Read Replicas per primary
    Aurora:        up to 15 Read Replicas per cluster

### Cross-Region Read Replicas

    Create a replica in ap-southeast-1 from a primary in ap-south-1
    Southeast Asian users read from nearby replica — lower latency
    If primary region fails: promote replica to standalone primary

### Promotion

A Read Replica can be promoted to a standalone database — becoming an independent primary. This is NOT automatic. You trigger it manually.

    Promotion use case:
      Primary has a major issue
      Manually promote a read replica to become the new primary
      Update application connection string to new endpoint

### Read Replica vs Multi-AZ Standby

| | Read Replica | Multi-AZ Standby |
|---|---|---|
| Purpose | Read scaling | Disaster recovery |
| Replication | ASYNC (may lag) | SYNC (always identical) |
| Serves traffic | Yes — read queries | No — waits silently |
| Failover | Manual promotion | Automatic in 60-120s |

> 📌 **Remember:** A Read Replica is for scaling reads. A Multi-AZ standby is for surviving failures. They solve completely different problems. Do not confuse them — your system needs both in production.
===
---
term: Route Table
slug: route-table-aws
cluster: aws
---
A set of rules inside a VPC directing where network traffic goes based on destination IP. Every subnet must associate with one route table. Public subnets route to the Internet Gateway, private subnets route to NAT Gateway.

+++
### What is a Route Table

A Route Table is a list of routing rules. When a packet leaves a subnet, the route table decides where it goes based on the destination IP address.

    Public Subnet Route Table:
    Destination       Target
    10.0.0.0/16      local           ← any IP in the VPC stays inside
    0.0.0.0/0        igw-abc123      ← everything else goes to Internet Gateway

    Private Subnet Route Table:
    Destination       Target
    10.0.0.0/16      local           ← VPC traffic stays inside
    0.0.0.0/0        nat-abc123      ← outbound internet via NAT Gateway
    pl-xxxxxx        vpce-abc123     ← S3 traffic via VPC Gateway Endpoint (free)

### The Local Route

Every route table has a local route that cannot be deleted:

    10.0.0.0/16 → local

This means any packet destined for an IP within the VPC CIDR stays inside the VPC and routes directly — no gateway needed.

### Longest-Prefix Match

When multiple routes could match a destination, the most specific (longest prefix) wins:

    Routes: 10.0.0.0/16 → local, 0.0.0.0/0 → IGW
    Packet to 10.0.1.50:
      Matches 10.0.0.0/16 (prefix length 16) → local route wins
      Matches 0.0.0.0/0 (prefix length 0) → less specific, ignored
    Result: routes locally

### VPC Endpoint Route

When you create an S3 Gateway Endpoint, AWS automatically adds a route:

    pl-xxxxxx (S3 prefix list) → vpce-xxxxxxxx (endpoint ID)

Packets going to S3 IPs match this route and go through the endpoint — free, private, inside AWS.

### One Route Table, Many Subnets

    Route Table: public-rt
      Associated with: public-subnet-1a and public-subnet-1b
      Both subnets share the same routing rules

    Route Table: private-rt-1a
      Associated with: private-subnet-1a only
      Routes outbound to NAT Gateway in AZ-1a

    Route Table: private-rt-1b
      Associated with: private-subnet-1b only
      Routes outbound to NAT Gateway in AZ-1b (separate for HA)

> 📌 **Remember:** Every subnet must be associated with exactly one route table. If a subnet has no explicit association, it uses the VPC's Main Route Table — which by default has only the local route (no internet access).
===
---
term: Savings Plan
slug: savings-plan-aws
cluster: aws
---
A flexible AWS pricing model where you commit to a minimum spend per hour for 1 or 3 years in exchange for up to 72% discount on compute services including EC2, Lambda, and Fargate.

+++
A Savings Plan is a flexible pricing commitment that gives you up to 72% discount on AWS compute in exchange for committing to a minimum spend per hour for 1 or 3 years. It is the modern replacement for Reserved Instances with more flexibility.

### How It Works

    You commit: "I will spend at least $10.00 per hour on AWS compute for 1 year"
    AWS gives:  up to 72% discount on your first $10 of compute per hour
    Usage above $10/hour: charged at standard On-Demand rates

    No specific instance type to choose. No specific region to lock in (for Compute SP).
    Just a dollar commitment — any matching compute usage gets the discount automatically.

### Two Types of Savings Plans

    Compute Savings Plans (recommended for most teams):
      Applies to: EC2 (any instance family, any size, any region, any OS), Lambda, Fargate
      Maximum flexibility: change instance type, change region → discount follows automatically
      Discount: up to 66%

      Example: commit $5/hr Compute SP today on m5.large in ap-south-1
      Next month switch to c6i.xlarge in us-east-1 → same discount applies automatically

    EC2 Instance Savings Plans (deeper discount, less flexibility):
      Applies to: one specific instance family in one specific region
      Example: commit to m5 family in ap-south-1 only
      Cannot change family or region without losing the discount
      Discount: up to 72%

### Payment Options

    No Upfront:     pay monthly, lower discount
    Partial Upfront: pay part now, monthly remainder, medium discount
    All Upfront:    pay everything now, maximum discount

    3-year commitment + All Upfront = maximum possible savings (up to 72%)
    1-year commitment + No Upfront = minimum commitment, still significant savings (~40%)

### Savings Plans vs Reserved Instances

| | Savings Plans | Reserved Instances |
|---|---|---|
| Commitment | Dollar amount per hour | Specific instance type |
| Flexibility | High (Compute) / Medium (EC2) | Low — locked to type and region |
| Applies to | EC2 + Lambda + Fargate | EC2 only (Standard RI) |
| Management | Automatic — applies to matching usage | Manual — assign to specific instances |
| Convertible RI | N/A | Change instance type (lower discount) |

### How to Size Your Commitment

    Cost Explorer → Savings Plans → Recommendations
    Select: 1-year or 3-year, No Upfront or All Upfront
    AWS analyses your last 7-30 days of usage
    Recommends: exact commitment amount and projected annual savings

    Start conservative — commit to your steady baseline usage, not peak usage.
    Spiky peak usage on top of the commitment: charged at On-Demand rates.

### Cost Anomaly Detection

Once you have Savings Plans, monitor utilisation. Low utilisation means you are paying for commitment you are not using:

    Cost Management → Savings Plans → Utilisation report
    Target: 100% utilisation of committed amount
    Below 100%: you committed more than you are using → adjust on renewal

> 💡 **Tip:** Start with Compute Savings Plans rather than EC2 Instance Savings Plans. The flexibility to change instance types and regions without losing the discount is almost always worth the slightly lower discount rate. Only switch to EC2 Instance Savings Plans if you are absolutely certain about your long-term instance family and region choices.

> 📌 **Remember:** Savings Plans cover only compute charges (EC2 instance hours, Lambda duration, Fargate task hours). They do not cover data transfer costs, EBS storage, RDS, or any other AWS service. Those are priced separately.
===
---
term: Security Group
slug: security-group-aws
cluster: aws
---
A virtual firewall attached to EC2 instances and other resources. Allow rules only — no explicit deny. Stateful — return traffic is automatically permitted without an outbound rule.

+++
A Security Group is a virtual firewall that controls inbound and outbound traffic for EC2 instances, RDS databases, Lambda functions, and other AWS resources. Allow rules only — there is no concept of an explicit deny. Stateful — return traffic is automatically permitted.

### How Stateful Works

    User sends HTTPS request to your server on port 443
        ↓
    Inbound rule checked: is port 443 allowed? → YES → request reaches server
        ↓
    Server sends response back to the user
        ↓
    Outbound? Security Group automatically allows it — no outbound rule needed

    This is stateful: the connection is tracked, return traffic is automatically permitted.
    Compare to NACLs (stateless): must explicitly add outbound rules for return traffic.

### Security Group Chaining — Production Standard

    Internet
        ↓ allow 80, 443 from 0.0.0.0/0
    ALB Security Group
        ↓ allow 8080 from ALB Security Group ID
    App EC2 Security Group
        ↓ allow 5432 from App EC2 Security Group ID
    RDS Security Group

The source is always a Security Group ID — never an IP address. IPs change when instances restart. Security Group IDs never change. This means the rule stays correct even as your fleet scales up and down.

### One Security Group, Many Resources

    One Security Group can be attached to unlimited EC2 instances
    One EC2 instance can have up to 5 Security Groups attached
    Rules from all attached Security Groups are combined — all allows apply

### Common Ports Reference

| Port | Protocol | Purpose |
|---|---|---|
| 22 | SSH | Linux remote terminal |
| 80 | HTTP | Web traffic (unencrypted) |
| 443 | HTTPS | Web traffic (encrypted) |
| 3306 | MySQL / Aurora | Database connections |
| 5432 | PostgreSQL | Database connections |
| 3389 | RDP | Windows Remote Desktop |
| 6379 | Redis | ElastiCache connections |
| 2049 | NFS | EFS mount access |
| 9200 | OpenSearch | Search API |

### Security Group vs NACL

| | Security Group | Network ACL |
|---|---|---|
| Applied to | Individual resources (EC2, RDS) | Entire subnet |
| Rule types | Allow only — no deny | Allow and Deny rules |
| State | Stateful — return auto-allowed | Stateless — must allow both directions |
| Rule evaluation | All rules evaluated together | Numbered, first match wins |
| Block a specific IP | Cannot — no deny rules | Yes — add a Deny rule |

Use NACLs to block specific IPs (like known malicious IPs). Use Security Groups for everything else.

> 🔴 **Common Mistake:** Opening port 22 to 0.0.0.0/0 — even on a Bastion Host. Automated scanners try port 22 on every public IP in the world within minutes of launch. Restrict SSH to your specific office IP /32 or use SSM Session Manager with no port 22 at all.

> 📌 **Remember:** A connection timeout error means something is blocking the packet — check Security Groups and NACLs. A connection refused error means the packet reached the server but nothing is listening on that port — the Security Group is fine, the application has an issue.
===
---
term: Subnet
slug: subnet-aws
cluster: aws
---
A segment of a VPC's IP address range locked to one Availability Zone. Public subnets route internet traffic to an Internet Gateway. Private subnets route outbound traffic to a NAT Gateway.

+++
### What is a Subnet

A subnet divides your VPC into smaller IP ranges — one per Availability Zone. Resources in a subnet stay in that AZ. For high availability, always use subnets in at least two AZs.

    VPC: 10.0.0.0/16
    ├── Subnet: 10.0.1.0/24  in ap-south-1a  (256 total, 251 usable)
    ├── Subnet: 10.0.2.0/24  in ap-south-1b  (256 total, 251 usable)
    ├── Subnet: 10.0.10.0/24 in ap-south-1a  (private)
    └── Subnet: 10.0.11.0/24 in ap-south-1b  (private)

### Subnet Sizing Formula

    Total IPs = 2 ^ (32 - CIDR number)
    /28 = 2^4  = 16 IPs  (16 - 5 = 11 usable)
    /27 = 2^5  = 32 IPs  (32 - 5 = 27 usable)
    /26 = 2^6  = 64 IPs  (64 - 5 = 59 usable)
    /24 = 2^8  = 256 IPs (256 - 5 = 251 usable)
    /20 = 2^12 = 4,096 IPs (use for EKS — pods consume IPs fast)

### Public Subnet Requirements

    1. VPC has Internet Gateway attached
    2. Route Table: 0.0.0.0/0 → igw-xxxxxxxx
    3. Instance has public IP (auto-assign enabled or Elastic IP)

### Private Subnet with NAT Gateway

    Route Table for private subnet:
    10.0.0.0/16  → local  (stays in VPC)
    0.0.0.0/0    → nat-gateway-id  (outbound internet via NAT)

    EC2 in private subnet can reach internet (outbound only)
    Internet cannot reach EC2 in private subnet (no public IP)

### Auto-Assign Public IP

    Public subnets: enable auto-assign public IPv4
    Private subnets: keep disabled

    EC2 → Actions → Networking → manage IP addresses
    Or set at subnet level: VPC → Subnets → Edit subnet settings

> 📌 **Remember:** Subnets cannot be resized after creation. Size generously — /24 gives 251 usable IPs. For EKS clusters use /20 or larger because VPC CNI gives every pod a real VPC IP.

> 🔴 **Common Mistake:** Creating only one subnet per AZ or putting all resources in one AZ. Always create at least two subnets across two AZs for any production workload.
===
---
term: VPC
slug: vpc-aws
cluster: aws
---
Virtual Private Cloud. Your isolated private network inside AWS. Every resource you create lives inside a VPC. You control IP ranges, subnets, routing, and internet access.

+++
A VPC (Virtual Private Cloud) is your isolated private network inside AWS. Every resource you create — EC2, RDS, Lambda, ECS — lives inside a VPC and gets a private IP address. Resources in different VPCs cannot communicate by default.

### VPC Structure

    VPC: 10.0.0.0/16 (your private IP space)
    ├── Public Subnet: 10.0.1.0/24 in ap-south-1a
    │     Route: 0.0.0.0/0 → Internet Gateway → internet reachable
    │     Resources: Load Balancers, NAT Gateways, Bastion Hosts
    ├── Public Subnet: 10.0.2.0/24 in ap-south-1b
    ├── Private Subnet: 10.0.10.0/24 in ap-south-1a
    │     Route: 0.0.0.0/0 → NAT Gateway → outbound only
    │     Resources: EC2 app servers, RDS databases, ElastiCache
    └── Private Subnet: 10.0.11.0/24 in ap-south-1b

### CIDR and the 5 Reserved IPs

AWS reserves 5 IP addresses in every subnet. For 10.0.1.0/24:

    10.0.1.0   → network address (identifies the subnet)
    10.0.1.1   → VPC router (handles all routing between subnets)
    10.0.1.2   → AWS DNS server
    10.0.1.3   → reserved for future AWS use
    10.0.1.255 → broadcast address
    Usable: 256 - 5 = 251 IPs

### What Makes a Subnet Public

Three things must ALL be true:

    1. VPC has an Internet Gateway attached
    2. Subnet's Route Table has a route: 0.0.0.0/0 → Internet Gateway
    3. Instance has a public IP address or Elastic IP

Missing any one of these → the subnet is effectively private, unreachable from internet.

### Internet Gateway vs NAT Gateway

    Internet Gateway (IGW):
      Two-way door — inbound and outbound internet traffic
      Attached to VPC, not a subnet
      Public subnets use this for internet access

    NAT Gateway:
      One-way door — outbound only
      Private subnet instances go through NAT to reach internet
      Internet cannot initiate connections back through NAT
      Must be in a public subnet, needs an Elastic IP

### VPC Endpoints — Stay Inside AWS

    Without VPC Endpoint: Private EC2 → NAT Gateway ($0.045/GB) → internet → S3
    With Gateway Endpoint: Private EC2 → Endpoint → S3 (free, stays inside AWS)

    Gateway Endpoints (free): S3, DynamoDB
    Interface Endpoints (paid): most other AWS services

### VPC Peering vs Transit Gateway

    VPC Peering:
      Direct private connection between exactly two VPCs
      No transitive routing — if A peers with B and B peers with C, A cannot reach C through B
      No overlapping CIDR ranges allowed
      Good for: 2-3 VPCs needing to communicate

    Transit Gateway:
      Hub-and-spoke — all VPCs connect to one central TGW
      Supports transitive routing automatically
      Scales to thousands of VPCs and on-premises connections
      Good for: 5+ VPCs, large organisations, hybrid cloud

> 📌 **Remember:** Never use the default VPC for production. It is pre-configured with all instances getting public IPs — a security anti-pattern. Build a custom VPC with proper public/private separation, one NAT Gateway per AZ, and Gateway Endpoints for S3 and DynamoDB.
===
