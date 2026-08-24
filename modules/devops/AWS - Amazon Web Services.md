---
title: "AWS - Amazon Web Services"
slug: "aws"
tags: " amazon web service,S3,CLOUD,IAM,EFS,EBS,ECR,EKS,DATA ANALYTICS,MACHINE LEARNING,EC2,LOAD BALANCER,RDS,ROUTE53,AUTO SCALING,AURORA,CLOUDFRONT,FSX,LAMBDA,DYNAMODB,VPC,API GATEWAY,AWS, AMAZON-WEB-SERVICES, CLOUD-COMPUTING, AWS-SERVICES, CLOUD-INFRASTRUCTURE, AWS-CERTIFICATION"
description: "A complete, practical reference for DevOps engineers. Covers all 20 core AWS services with architecture, flows, real-world usage, CLI commands, and comparisons."
primaryKeyword: ""
---

## Introduction to AWS - From Zero to Cloud Ready

### What you will learn

* What AWS is, why it exists, and what you can actually build with it
* How AWS's global infrastructure works - Regions, AZs, and Edge Locations
* The difference between Global and Regional services (and why it matters daily)
* How to choose the right AWS Region for your workload
* The three cloud service models and the Shared Responsibility Model
* How to navigate the AWS Console and avoid the most common beginner mistakes

### Why this matters

Before you touch a single AWS service, you need to understand the foundation. Every decision you make - where to deploy, how to design for availability, how to reduce latency - traces back to understanding how AWS is structured globally. Engineers who skip this foundation spend months debugging problems that are architectural, not code-level.

### What is AWS and What Can You Build?

**AWS (Amazon Web Services)** is a cloud provider. Instead of buying physical servers, networking equipment, and storage hardware, you rent it from AWS - on demand, paying only for what you use.

Think of it like Swiggy - they don't own a fixed fleet of bikes for every city. They scale delivery partners up during lunch rush and down at midnight. AWS does the exact same thing for your servers:

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778934843/uploads/eqglf4bk3r7k0wbwunls.png)

Amazon.in, Netflix, Swiggy, BYJU'S, Zomato, Zerodha, Razorpay, and Hotstar all run on AWS. It's not just for big companies - a solo developer in Pune uses the same infrastructure as a billion-dollar startup.

> 💡 **Tip:** AWS didn't start as a product. Amazon built it for their own e-commerce platform, then opened it to the world. That's why it's battle-tested - it was built to survive Amazon's own scale first.

AWS has 200+ services, but you don't need all of them. Here's what gets built with the core ones:

| Category | AWS Services Used | Real Indian Example |
|---|---|---|
| Web & Mobile Apps | EC2, S3, API Gateway, Lambda | Meesho, ShareChat backends |
| Video Streaming | CloudFront, Elastic Transcoder | Hotstar, SonyLIV |
| Payments & Fintech | RDS, Lambda, KMS | Razorpay, Zerodha, Paytm |
| Big Data & Analytics | S3, Athena, Redshift | UPI transaction analytics, IRCTC |
| Machine Learning | SageMaker, Rekognition | Vernacular language AI, fraud detection |
| Backup & Compliance | S3 Glacier, AWS Backup | Bank data, RBI mandates |

> 📌 **Remember:** Mastering 15-20 core AWS services covers 90% of real-world DevOps work. That's exactly what this course focuses on.

### AWS Global Infrastructure - The Three Layers

This is the single most important concept to understand before using any AWS service.
![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778934502/uploads/rllv3je2kyaumhjhsn0j.webp)

#### Layer 1 - AWS Regions
A **Region** is a cluster of data centers in a specific geographic location. Each has a code name — `ap-south-1` is Mumbai, `us-east-1` is Virginia, `eu-central-1` is Frankfurt. Most AWS services are **region-scoped**: an EC2 instance you launch in Mumbai is completely invisible when you're looking at Singapore. Resources don't cross regions automatically.

#### Layer 2 - Availability Zones (AZs)
Every Region contains **multiple AZs** (usually 3, min 3, max 6). Each AZ is one or more discrete data centers — physically separated, on different power grids, connected by AWS's own private high-bandwidth fiber.

    Mumbai Region (ap-south-1):
      ap-south-1a → Data centers in one part of Mumbai
      ap-south-1b → Data centers in a separate location
      ap-south-1c → Data centers in a third location

      A flood in 1a does NOT affect 1b or 1c.
      All three connected by AWS private fiber - ultra-low latency.

This is why you always deploy across multiple AZs. If your entire app runs in `ap-south-1a` and that AZ goes down, you're fully down.

#### Layer 3 - Edge Locations (Points of Presence)
AWS has **400+ Edge Locations** across 90+ cities. These aren't full regions - they're smaller caching and routing points close to end users. India alone has 10+ edge locations.

    A user in Chennai opens your app (EC2 is in Mumbai):
      Without Edge: Chennai → Mumbai (~15ms, fine)
      Without Edge: Chennai → Virginia (~200ms, painful for streaming)
      With CloudFront: Chennai → Chennai Edge Location → cached content → instant

Edge Locations power CloudFront (CDN), Route 53 (DNS), and Global Accelerator.

**Global vs Regional Services - the one thing that confuses everyone:**

| Scope | Services | Behaviour |
|---|---|---|
| **Global** | IAM, Route 53, CloudFront, WAF | Create once, works everywhere. No region to pick. |
| **Regional** | EC2, S3, RDS, Lambda, VPC, ECS | Exists independently per region. Switch region = different resources. |

> 📌 **Remember:** When you switch regions in the AWS console (top-right dropdown), your EC2 instances, RDS databases, and Lambda functions all change. You're looking at a completely different environment. IAM users don't change - they're global.

### How to Choose an AWS Region

| Factor | Question to Ask | Why It Matters |
|---|---|---|
| **Compliance** | Does your data have legal residency requirements? | RBI mandates that payment data of Indian users must be stored in India. GDPR requires EU data to stay in EU. AWS guarantees data never leaves a region without your explicit permission — which is why `ap-south-1` (Mumbai) matters for Indian fintech. |
| **Proximity** | Where are your users? | Closer region = lower latency. A user in Bangalore hitting `ap-south-1` (Mumbai) gets ~10ms. The same request to `us-east-1` (Virginia) gets ~200ms — 20x slower. For an app like Swiggy, that difference is the gap between a fast order and a frustrated user. |
| **Service Availability** | Is the service you need available in this region? | Not all 200+ AWS services are in every region. New services launch in us-east-1 first, then roll out globally. Always check before architecting. |
| **Pricing** | Same service, different price? | AWS pricing varies by region. Running the same EC2 in us-east-1 vs ap-south-1 can differ by 10-15%. |

> 🔴 **Common Mistake:** Defaulting to `us-east-1` because it's the AWS console default — even when your users are in India and RBI mandates local data storage. If you're building for Indian users, start in `ap-south-1` (Mumbai). Always make this decision deliberately.

### The Three Cloud Service Models and Shared Responsibility

AWS spans all three cloud computing delivery models. Knowing which model a service falls under tells you how much you need to manage.

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778935134/uploads/ibzqjs2bgwojvb4iyxjt.png)

| Model | Full Name | You Manage | AWS Manages | AWS Example |
|---|---|---|---|---|
| **IaaS** | Infrastructure as a Service | App, OS config, patching | Hardware, networking, virtualization | EC2 |
| **PaaS** | Platform as a Service | Application code only | Everything else | Elastic Beanstalk |
| **SaaS** | Software as a Service | Nothing (just use it) | Everything | Rekognition, WorkMail |

Most DevOps work sits at the **IaaS** level (EC2, VPC, RDS) with some **PaaS** services (Lambda, ECS Fargate) layered in for specific workloads.

**The Shared Responsibility Model** goes hand-in-hand with understanding service models. The more you manage (IaaS), the more security responsibility you carry:

    AWS is responsible FOR the cloud.
    You are responsible IN the cloud.

| AWS's Responsibility | Your Responsibility |
|---|---|
| Physical data center security | IAM users, roles, and permissions |
| Hardware failures | Security group configuration |
| Hypervisor and network infrastructure | OS patching on EC2 |
| Global network uptime | Application-level security |
| Availability of the service itself | Encryption of your data |

> ⚠️ **Security:** In 2021, a misconfigured S3 bucket exposed Aadhaar-linked data of millions of Indians — that was the company's fault, not AWS's. AWS provided the bucket. The company left it public. Your configuration is your responsibility.

### Hands-on Practice - Explore AWS Infrastructure

Before you deploy a single resource, spend 10 minutes understanding the environment. Open `console.aws.amazon.com` — the AWS Management Console. Three things to note immediately: the **Region selector** (top right, always check this first), the **Search bar** (fastest way to find any service), and the fact that switching regions shows you a completely different set of resources.

1. Go to `https://infrastructure.aws/` — explore the interactive global map, find India's edge locations
2. Open the AWS Console → click the Region dropdown (top right) → switch to `ap-south-1` (Mumbai) — this is your default for Indian workloads
3. Go to `https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services` → search for "Lambda" → find which regions don't have it
4. Open IAM in the console → notice the Region selector is greyed out — IAM is a Global service
5. Open EC2 → switch between `ap-south-1` (Mumbai) and `us-east-1` (Virginia) → your instances are completely separate — like two different countries

> 💡 **Tip:** Pin EC2, IAM, VPC, S3, and CloudWatch to your console toolbar. As a DevOps engineer, you'll live in these five services daily.

**Expected Result:** You understand that AWS is not one place. It's a global network of isolated regions (each with multiple AZs), stitched together by a private backbone, with 400+ edge locations pushing content close to users — including 10+ across India alone.

## IAM - Identity and Access Management

### What you will learn

* What IAM is and why every AWS action passes through it
* How Users, Groups, and permissions are structured
* How to read and write IAM Policies in JSON
* Why IAM Roles exist and how AWS services use them securely
* MFA, password policy, access keys, and credential best practices
* The two audit tools that keep your account clean

### Why this matters

Every single action in AWS - launching an EC2, reading an S3 file, deleting a database - goes through IAM first. Get IAM wrong and you either lock your team out or hand an attacker the keys to everything. This is not a one-time setup. IAM is something you audit, tighten, and maintain continuously. Engineers who treat it as a formality are the ones who wake up to compromised accounts

### What is IAM and the Root User Problem

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1779014008/uploads/ltpftrgvgjgcs4rngb9a.png)

**IAM (Identity and Access Management)** is a global AWS service that controls two things for every single request made in your account:

    Who are you?       → Authentication (proving your identity)
    What can you do?   → Authorization (what actions are allowed)

IAM is **not region-specific**. An IAM user you create today works in Mumbai, Singapore, and Virginia equally.

When you first open an AWS account, you get a **Root User** - created automatically with your account email and password. Root has complete, unrestricted access to everything: billing, IAM, every service, every region. No IAM policy in the world can limit it.

    Root User reality:
      ✓ Full access to billing, support, all 200+ AWS services
      ✗ Cannot be restricted by any IAM policy
      ✗ If credentials are stolen → entire account is compromised

    When to actually use Root (only these 4 cases):
      * Initial account setup — creating your first IAM admin user
      * Managing billing and payment methods
      * Account recovery
      * Closing the AWS account

> ⚠️ **Security:** Enable MFA on root immediately after account creation. Never create Access Keys for root. Never use it for daily work. Think of root like a master key to your entire office building - you keep it locked in a safe and only take it out in emergencies.

### Users, Groups and How Permissions Flow

**IAM Users** represent one real person or one application. One person = one user. Always. Sharing users makes auditing impossible - if something goes wrong you cannot tell who did it.

Each IAM user gets:
* A username + password → for AWS Console (browser login)
* Access Key ID + Secret Access Key → for CLI and SDK (programmatic access)

**IAM Groups** are containers for users with the same job role. Attach a policy to the group once - everyone inside inherits it automatically. When Sneha joins as a tester, add her to the Testers group. When she leaves, remove her. No individual cleanup needed.

    Example team at a Bangalore SaaS startup:

    Group: Developers  → Arjun, Rohan   → EC2 Full + S3 Read access
    Group: Testers     → Sneha          → EC2 Read-only access
    Group: Admins      → Priya          → Full AdministratorAccess

    Rohan is also added to Group: Audit Team → IAM ReadOnly access
    Result: Rohan gets Developer permissions PLUS Audit permissions — combined.

**Key rules that catch people out:**

* Groups contain **users only** — you cannot nest a group inside another group
* A user can belong to **multiple groups** — permissions from all groups combine
* A user can exist **outside all groups** — allowed but not recommended

**How permissions flow from group to user:**

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1779012852/uploads/bdslo0fwjczrsppkgx8b.png)



> 📌 **Remember:** Always attach policies to Groups, not directly to individual users. It scales. When someone changes roles, just move them between groups - done. Individual user policies pile up silently and become impossible to audit.

### IAM Policies - Reading and Writing Permissions

A **Policy** is a JSON document that defines exactly what actions are allowed or denied on which AWS resources. This is the actual engine behind every permission in AWS.

**A real policy - read-only access to one S3 bucket:**

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1779013424/uploads/vnyqkeaw47asgyowofhv.png)


This lets someone read payment logs but explicitly blocks any delete - even if another policy tries to allow it.

**Every field explained:**

| Field | Required | What it does |
|---|---|---|
| `Version` | Yes | Policy language version — always `"2012-10-17"` |
| `Sid` | No | A readable label for the statement — helps you audit later |
| `Effect` | Yes | `Allow` or `Deny` — what happens when this rule matches |
| `Action` | Yes | Which AWS API calls this covers — e.g. `s3:GetObject`, `ec2:*` |
| `Resource` | Yes | Which resource — `*` means all, or a specific ARN |
| `Principal` | Sometimes | Who the policy applies to (used in resource-based policies) |
| `Condition` | No | Extra conditions — IP range, MFA status, time of day |

> 📌 **Remember:** `Effect: Deny` always wins over `Effect: Allow`. If one policy allows an action and another denies it, Deny wins every time - no exceptions. This is called the **explicit deny** rule.

**Policy inheritance - Charles gets permissions from two groups:**

    Developers group  → Policy: EC2FullAccess       → Alice, Bob, Charles all get it
    Audit Team group  → Policy: IAMReadOnlyAccess   → Charles gets this too (he's in both)
    Inline Policy     → Policy: special rule         → Fred only — directly on his user

    Charles = EC2Full + IAMReadOnly combined
    Fred    = his inline policy only (inline not recommended — hard to manage)

**Three types of policies:**

| Type | Created by | When to use |
|---|---|---|
| AWS Managed | AWS | Standard roles — `AmazonS3ReadOnlyAccess`, `AdministratorAccess` |
| Customer Managed | You | Custom rules specific to your setup |
| Inline | You (directly on a user/role) | Avoid — not reusable, hard to audit |

### IAM Roles - Permissions for AWS Services

**IAM Roles** solve a different problem from users. AWS services like EC2, Lambda, and ECS often need to call other AWS services. How do you give an EC2 instance permission to read S3 without storing any credentials on it?

**The wrong way - what beginners do:**

    Developer puts AWS keys directly in the application config on EC2:
      AWS_ACCESS_KEY_ID     = "AKIAIOSFODNN7EXAMPLE"
      AWS_SECRET_ACCESS_KEY = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

    → Keys stored in code → code pushed to GitHub → repo public for 10 minutes
    → Automated scanner finds keys within 60 seconds
    → AWS account compromised. Bills run up. Data exfiltrated.

**The right way - IAM Roles:**

    Attach IAM Role "ec2-s3-read-role" to the EC2 instance
      └── Role has policy: Allow s3:GetObject on payment-logs bucket
            └── AWS SDK on EC2 automatically fetches TEMPORARY credentials
                  └── Credentials expire in 1-12 hours and auto-rotate
                        └── No keys stored anywhere. Nothing to leak. Nothing to rotate manually.

**User vs Role - the key difference:**

| Feature | IAM User | IAM Role |
|---|---|---|
| Designed for | Humans and long-running apps | AWS services |
| Credentials | Long-term — password and access keys | Temporary — auto-rotated, short-lived |
| Risk if stolen | High — valid until manually rotated | Low — expires automatically |
| Example | Arjun logs into Console | EC2 instance reads from S3 |

**Common roles you will create in every real project:**

    EC2 Instance Role     → EC2 app reads S3, writes to DynamoDB, calls Secrets Manager
    Lambda Execution Role → Lambda writes logs to CloudWatch, queries RDS
    ECS Task Role         → Container sends messages to SQS, reads from S3
    CodeDeploy Role       → Deployment pipeline pushes to EC2 instances
    CloudFormation Role   → CloudFormation creates resources on your behalf

> 💡 **Tip:** If you are ever tempted to put an access key inside an EC2, Lambda, or Docker container — stop. Create a Role instead. AWS SDK automatically retrieves temporary credentials from the Role. No keys. No risk. No manual rotation.

### Securing Access - MFA, Password Policy and Access Keys

**MFA — Multi-Factor Authentication**

MFA = something you know (password) + something you own (a device). Even if someone steals Priya's AWS password, they cannot log in without her phone.

    Without MFA:
      Password stolen via phishing → attacker logs in → full account access

    With MFA:
      Password stolen → attacker tries to log in → AWS asks for 6-digit MFA code
      → Attacker doesn't have Priya's phone → login blocked completely

**MFA device options:**

| Type | Device | How it works |
|---|---|---|
| Virtual MFA | Google Authenticator, Authy | App generates 6-digit code every 30s — free, works on any phone |
| U2F Security Key | YubiKey (physical USB) | Plug in and tap — strongest physical option |
| Hardware Key Fob | Gemalto device | Physical rotating display — for corporate environments |
| GovCloud Key Fob | SurePassID device | Same but for AWS GovCloud US only |

**Password Policy**

AWS lets you enforce password rules account-wide for all IAM users:
* Minimum length (12+ characters recommended)
* Require uppercase, lowercase, numbers, special characters
* Allow users to change their own passwords
* Force expiration every 90 days
* Prevent reuse of last N passwords

Set it once: IAM → Account Settings → Password Policy.

**Access Keys - for CLI and SDK access**

Access Keys are how the AWS CLI and SDK authenticate — they replace username/password for programmatic access.

    Access Key ID     ≈ username   (an identifier — safe to share)
    Secret Access Key ≈ password   (a secret — NEVER share this)

    Dummy example (never use real keys here):
      Access Key ID:     AKIASK4E37PV4983D6C
      Secret Access Key: AZPN3zojWozWCndljhB0Unh8239a1bzbzO5fqqkZq

**Non-negotiable rules for access keys:**

* Never commit to Git — scanners watch GitHub, GitLab, Bitbucket 24/7
* Never hardcode in application source code
* Never share with teammates — each person generates their own
* Deactivate immediately if you suspect a leak
* For EC2 and Lambda — never use keys at all, use Roles

**Setting up AWS CLI:**

```bash
## Install AWS CLI (Linux)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

## Configure with your IAM user access keys
aws configure
## You will be prompted for:
## AWS Access Key ID     → AKIASK4E37PV4983D6C
## AWS Secret Access Key → your secret key
## Default region name   → ap-south-1  (Mumbai — for Indian workloads)
## Default output format → json

## Verify it works
aws iam get-user
aws s3 ls
aws ec2 describe-instances --region ap-south-1
```

**Three ways to access AWS — when to use which:**

| Method | Protected by | Use for |
|---|---|---|
| AWS Management Console | Password + MFA | Humans, browser, exploring, one-off tasks |
| AWS CLI | Access Keys | Automation, scripts, CI/CD pipelines |
| AWS SDK (Python Boto3, Node.js, Java...) | Access Keys | Application code calling AWS APIs |

> 💡 **Tip:** AWS CloudShell is a browser-based terminal inside the Console — pre-configured with your credentials, zero local setup. Perfect for quick commands when you're on someone else's machine.

**IAM Security Audit Tools**

Once teams grow, permissions drift silently. People leave but their users stay active. A service has permissions for 10 AWS APIs but only ever calls 2. AWS gives you two tools to catch this:

**IAM Credentials Report** — account-level snapshot:
* Downloads a CSV of every IAM user and their credential status
* Shows: password enabled, MFA enabled, access keys active/inactive, last login, last key use
* Use it to find: users inactive for 90+ days (probably left the company), unused access keys
* Location: IAM Dashboard → Credential Report → Download

**IAM Access Advisor** — user-level permission usage:
* Shows which AWS services a specific user or role actually accessed and when
* If Arjun has EC2, S3, RDS, Lambda permissions but only ever touched S3 in 90 days → remove the rest
* This is least privilege in practice, not just in theory
* Location: IAM → Users → Select user → Access Advisor tab

    Real example — trimming Arjun's permissions using Access Advisor:

      Arjun currently has: EC2Full + S3Full + RDSFull + LambdaFull + CloudWatchFull

      Access Advisor shows:
        S3          → accessed 2 days ago
        CloudWatch  → accessed 1 week ago
        EC2         → accessed 5 months ago
        RDS         → never accessed
        Lambda      → never accessed

      Action: Remove RDS and Lambda. Review EC2.
      Result: Smaller blast radius if Arjun's credentials are ever compromised.

> 📌 **Remember:** Credentials Report = audit the entire account at once. Access Advisor = trim permissions for one specific user or role. Run both monthly.

### Hands-on Lab — Set Up IAM the Right Way

This is the exact setup every AWS account should have from day one.

1. Log into AWS Console as root → open IAM Dashboard
2. Enable MFA on root: IAM → Security recommendations → Add MFA → use Google Authenticator
3. Create your first IAM admin user: IAM → Users → Create user → attach `AdministratorAccess` → enable Console access with a strong password
4. Log out of root → log back in as your new IAM admin user → use this for all daily work
5. Create a Group: IAM → User Groups → Create group → name it `Developers` → attach `AmazonEC2FullAccess` and `AmazonS3ReadOnlyAccess`
6. Create test user `arjun-dev` → add to `Developers` group → verify combined permissions in the Permissions tab
7. Generate Access Key for `arjun-dev`: IAM → Users → arjun-dev → Security credentials → Create access key → choose CLI use case
8. On your terminal run `aws configure` → paste the access key and secret → set region `ap-south-1`
9. Test CLI: `aws s3 ls` and `aws ec2 describe-instances`
10. IAM Dashboard → Credential Report → Download → open CSV and review all users

**Expected Result:** Root is MFA-protected and unused. You have a working IAM admin user for daily work. A developer user with scoped group permissions exists. CLI access is configured and tested. You have read your first credentials report.

## AMAZON EC2

### What is EC2

EC2 (Elastic Compute Cloud) is AWS's service for renting virtual servers in the cloud. Instead of buying physical hardware, you rent compute capacity from AWS and pay only for what you use.

EC2 is Infrastructure as a Service (IaaS) — AWS manages the physical hardware, you manage everything above it: the OS, software, security, and applications.

EC2 mainly consists of:

* Renting virtual machines (EC2 instances)
* Storing data on virtual drives (EBS volumes)
* Distributing load across machines (Elastic Load Balancer)
* Scaling services using Auto Scaling Groups (ASG)

#### Common use cases

* Hosting websites and web applications
* Running backend services and APIs
* Docker and Kubernetes workloads
* Batch processing and data jobs
* Machine learning training and inference

#### EC2 sizing and configuration options

When you launch an EC2 instance, you choose:

* **Operating system** - Linux, Windows, or macOS
* **CPU** - how much compute power and how many cores
* **RAM** - how much memory
* **Storage** - network-attached (EBS or EFS) or hardware (Instance Store)
* **Network card** - speed and public IP address
* **Firewall rules** - Security Group
* **Bootstrap script** - EC2 User Data runs once at first launch

#### EC2 launch flow

    1. Login to AWS Console
             |
    2. Navigate to EC2 -> Launch Instance
             |
    3. Select AMI (e.g. Ubuntu 22.04)
             |
    4. Select Instance Type (e.g. t2.micro)
             |
    5. Configure Security Group (open required ports)
             |
    6. Create or select Key Pair
             |
    7. Launch Instance
             |
    8. Connect via SSH using .pem key

---

### AMI — Amazon Machine Image

An AMI is a pre-built template that contains everything needed to launch an EC2 instance — the operating system, pre-installed software, and configuration settings.

Every EC2 instance starts from an AMI. AMIs are built for a specific AWS region and can be copied across regions.

**Three types of AMIs:**

* **AWS-provided** - Amazon Linux 2, Ubuntu, Windows Server — maintained by AWS
* **AWS Marketplace** - vendor-built AMIs with software pre-installed (e.g. WordPress, LAMP stack)
* **Custom AMI** - you build and maintain your own from a running instance

**Common AMIs and default usernames:**

| AMI | Default Username | Common use |
|---|---|---|
| Amazon Linux 2 | `ec2-user` | General purpose, AWS-optimized |
| Ubuntu 22.04 | `ubuntu` | Web servers, DevOps workloads |
| Windows Server | `Administrator` | Windows-based applications |
| Red Hat | `ec2-user` | Enterprise Linux workloads |
| Debian | `admin` | Stable Linux environments |

#### AMI and EBS snapshots

When you create a custom AMI from a running instance, AWS automatically snapshots every EBS volume attached.

    You click "Create AMI" on a running instance
             |
    AWS snapshots all attached EBS volumes automatically
             |
    AMI stores references to those snapshots (not the actual data)
             |
    Later — you launch a new EC2 from that AMI
             |
    AWS uses those snapshots to create fresh EBS volumes
             |
    New EC2 boots with the exact same disk state as the original

Key points:

* You do not need to manually snapshot before creating an AMI — it happens automatically
* The AMI itself does not store data — it only stores references to snapshots
* Deleting the AMI does NOT automatically delete the underlying snapshots
* Orphaned snapshots keep billing you — always clean them up manually after deleting an AMI

---

### Instance Types

Instance type defines the hardware configuration of your EC2 instance — CPU, RAM, network speed, and storage performance.

**Naming format:** `Family.Size`

    m5.2xlarge
    |  |
    |  +-- size within the family (micro, small, medium, large, xlarge, 2xlarge...)
    +-- instance family (m = general purpose, c = compute, r = memory...)

The number in the family name is the generation — higher is newer and better. `m5` is newer than `m4`.

> 💡 **Tip:** Compare all instance types side by side at https://instances.vantage.sh

#### General Purpose (T, M families)

Balance between compute, memory, and networking. Good for most standard workloads.

* Web servers and code repositories
* Small to medium databases
* Development and test environments
* Microservices

Examples: `t2.micro`, `t3.medium`, `m5.large`, `m6i.xlarge`

In this course we use `t2.micro` — it qualifies for the AWS Free Tier.

#### Compute Optimized (C family)

High-performance processors. Best when the bottleneck is raw CPU power.

* Batch processing workloads
* Media transcoding
* High-performance web servers
* High Performance Computing (HPC)
* Scientific modeling and machine learning
* Dedicated gaming servers

Examples: `c5.large`, `c6i.xlarge`, `c6g.2xlarge`

#### Memory Optimized (R, X, High Memory families)

Designed for workloads that process large datasets entirely in RAM for fast access.

* High-performance relational and non-relational databases
* Distributed web-scale cache stores
* In-memory databases optimized for Business Intelligence
* Real-time processing of large unstructured data

Examples: `r5.large`, `r6g.xlarge`, `x1e.32xlarge`

> 📌 **Remember:** Memory Optimized keeps data in RAM for fast access. Storage Optimized keeps data on fast local disks. These solve different bottlenecks.

#### Storage Optimized (I, D, H families)

High sequential read and write access to large datasets on local storage.

* High-frequency OLTP (Online Transaction Processing) systems
* Relational and NoSQL databases
* Cache for in-memory databases like Redis
* Data warehousing applications
* Distributed file systems like HDFS

Examples: `i3.large`, `i4i.xlarge`, `d2.xlarge`

#### Accelerated Computing (P, G, F families)

GPU-based instances for graphics and AI workloads.

* Machine learning training and inference
* Graphics rendering and video encoding
* High Performance Computing with GPU acceleration

Examples: `p3.2xlarge`, `g4dn.xlarge`

#### Instance type comparison table

| Instance | vCPU | RAM | Network | Use Case |
|---|---|---|---|---|
| t2.micro | 1 | 1 GB | Low to moderate | Free tier, testing |
| t2.xlarge | 4 | 16 GB | Moderate | Medium applications |
| c5.4xlarge | 16 | 32 GB | Up to 10 Gbps | Compute-intensive |
| r5.16xlarge | 64 | 512 GB | 20 Gbps | Memory-intensive |
| m5.8xlarge | 32 | 128 GB | 10 Gbps | General purpose |
| i3.large | 2 | 15.25 GB | Moderate | Storage-intensive |

---

### EC2 User Data

EC2 User Data is a bootstrap script that runs automatically when an EC2 instance starts for the very first time. It automates the initial setup of your server so you never have to SSH in and configure it manually.

**Key rules:**

* Runs only **once** at the very first boot — never runs again after that
* Runs as the **root user** — no sudo needed inside the script
* Must start with `#!/bin/bash`
* Ideal for: install software, update packages, start services, download files

#### Example User Data script

```bash
#!/bin/bash
## Update all installed packages to the latest version
yum update -y

## Install the nginx web server
yum install -y nginx

## Start nginx immediately
systemctl start nginx

## Enable nginx to auto-start on every future reboot
systemctl enable nginx

## Create a simple homepage to verify the server is working
echo "<h1>Server deployed automatically via User Data</h1>" > /var/www/html/index.html
```

#### Why User Data matters

    Without User Data:
    Launch EC2 -> SSH in -> run update -> install nginx -> start nginx -> configure
    (Repeat manually for every single server you launch)

    With User Data:
    Launch EC2 with script -> server is ready when it boots
    (Same script works for 1 server or 1000 servers — identical every time)

* **Automation** - no manual SSH login needed for initial setup
* **Scalability** - launch 100 instances with identical configuration from one script
* **Reliability** - no human error, same result every time

> 📌 **Remember:** User Data only runs at first launch. If you need to re-run it, you would need to stop the instance, clear the User Data, update it, and start again — or use a configuration management tool like Ansible for ongoing changes.

---

### Security Groups

A Security Group is a virtual firewall that controls all inbound and outbound traffic to and from your EC2 instance. Every EC2 instance must have at least one Security Group attached.

> 💡 **Image prompt:** Clean diagram showing internet traffic flowing through a security group firewall into an EC2 instance. Show inbound rules filtering on the left side and outbound rules on the right side. Use AWS orange and white color scheme with clear arrows.

#### How Security Groups work

    Internet
        |
        v
    [ Security Group - Inbound Rules ]
    Filter by: IP address, port, protocol
        |
        v
    EC2 Instance
        |
        v
    [ Security Group - Outbound Rules ]
        |
        v
    Internet / Other AWS Services

#### Three key characteristics

**1. Allow rules only**

Security Groups only have allow rules. There is no explicit deny. Anything not explicitly allowed is automatically blocked.

    Rule: Allow port 80 from 0.0.0.0/0
    Result: HTTP traffic allowed, everything else blocked automatically

**2. Stateful**

If you allow inbound traffic on a port, the response is automatically allowed outbound. You do not need a separate outbound rule for the response.

    User sends HTTP request to port 80
        |
    Inbound rule: Allow port 80 -> CHECKED -> request reaches EC2
        |
    EC2 sends response back to user
        |
    Response automatically allowed -> NO outbound rule needed for this

**3. Region and VPC specific**

A Security Group created in `us-east-1` cannot be attached to an instance in `ap-south-1`. Security Groups are locked to a region and VPC combination.

#### Default behavior

| Traffic Direction | Default |
|---|---|
| Inbound | All blocked |
| Outbound | All allowed |

By default, nothing can reach your EC2 instance unless you explicitly create an inbound rule.

#### Common ports to know

| Port | Protocol | Purpose |
|---|---|---|
| 22 | SSH | Remote login to Linux instances |
| 21 | FTP | File transfer |
| 80 | HTTP | Unsecured web traffic |
| 443 | HTTPS | Secured web traffic |
| 3389 | RDP | Remote desktop for Windows instances |
| 3306 | MySQL / Aurora | Database access |

#### Inbound rule source options

* **Specific IP:** `203.0.113.5/32` — single IP address only
* **IP range:** `203.0.113.0/24` — an entire subnet
* **Anywhere:** `0.0.0.0/0` — all IPs on the internet (use carefully)
* **Another Security Group** — allow traffic only from instances in that Security Group

#### Common inbound rules

| Protocol | Port | Source | Use Case |
|---|---|---|---|
| SSH | 22 | Your IP only | Admin login |
| HTTP | 80 | 0.0.0.0/0 | Public website |
| HTTPS | 443 | 0.0.0.0/0 | Secure public website |
| RDP | 3389 | Your IP only | Windows remote access |
| MySQL | 3306 | Web server Security Group | Database access from app only |

#### Security Group best practices

**Restrict SSH to your IP only:**

    Bad:  SSH Source = 0.0.0.0/0   (anyone on the internet can attempt login)
    Good: SSH Source = YOUR_IP/32  (only your machine can connect)

**Use separate Security Groups per layer:**

    Web Server SG  -> Allow port 80, 443 from internet (0.0.0.0/0)
    App Server SG  -> Allow port 8080 only from Web Server SG
    Database SG    -> Allow port 3306 only from App Server SG

**Security Group chaining — database never directly exposed to internet:**

    Internet
        |
    [ Web Server SG ]  -- port 80, 443 from 0.0.0.0/0
        |
    [ App Server SG ]  -- port 8080 from Web Server SG only
        |
    [ Database SG ]    -- port 3306 from App Server SG only
        |
    RDS Database

> ⚠️ **Security:** If your application shows a timeout error, it is almost always a Security Group issue — a port is not open. If it shows a connection refused error, the application itself is not running. These two errors tell you exactly where the problem is.

#### Good to know

* One Security Group can be attached to multiple EC2 instances
* One EC2 instance can have multiple Security Groups attached
* It is good practice to maintain one dedicated Security Group for SSH access
* If your instance is not accessible and you get a timeout, always check the Security Group first

---

### Key Pairs and SSH Access

A Key Pair is the authentication mechanism for connecting to EC2 instances over SSH. It uses asymmetric cryptography instead of passwords.

**How it works:**

* **Public key** - AWS stores this on the EC2 instance during launch
* **Private key** - you download the `.pem` file and keep it on your local machine
* When you SSH in, both keys are verified against each other to authenticate

> ⚠️ **Security:** Never share or lose your `.pem` file. AWS does not store it and there is no way to recover it. If lost, you cannot SSH into the instance using that key pair.

#### Default usernames by OS

| Operating System | Default Username |
|---|---|
| Amazon Linux 2 | `ec2-user` |
| Ubuntu | `ubuntu` |
| Red Hat | `ec2-user` |
| Debian | `admin` |
| Windows | `Administrator` |

#### Method 1 — SSH on Linux and macOS

```bash
## Step 1: navigate to where your PEM file is saved
cd ~/Downloads

## Step 2: set correct permissions on the key file (REQUIRED)
## SSH refuses to use a key file that is too open
chmod 400 your-key.pem

## Step 3: connect to the instance
ssh -i your-key.pem ubuntu@13.235.45.67
```

Command breakdown:

| Part | Meaning |
|---|---|
| `-i` | Specify the identity (key) file to use |
| `your-key.pem` | Your downloaded private key file |
| `ubuntu` | Username (depends on the AMI used) |
| `13.235.45.67` | EC2 public IP address |

> 📌 **Remember:** `chmod 400` sets the file to read-only by the owner. SSH enforces this — it will refuse to use a key file that other users on the system can read.

#### Method 2 — SSH on Windows

Windows 10 and 11 have SSH built in. You can use PowerShell or Git Bash.

```bash
## Step 1: navigate to where your PEM file is saved
cd Downloads

## Step 2: connect (Windows SSH handles permissions automatically)
ssh -i your-key.pem ec2-user@13.235.45.67
```

#### Method 3 — PuTTY (Windows GUI)

PuTTY does not support `.pem` files directly. You must convert the key first.

**Step 1 — Convert PEM to PPK using PuTTYgen:**

```bash
## Open PuTTYgen -> Load -> select your .pem file
## Click "Save private key" -> save as .ppk file
```

**Step 2 — Configure PuTTY:**

```bash
## Open PuTTY
## Host Name: ec2-user@13.235.45.67
## Port: 22
## Connection -> SSH -> Auth -> Credentials
##   -> Private key file -> Browse -> select your .ppk file
## Click Open
```

#### Method 4 — EC2 Instance Connect (browser-based)

EC2 Instance Connect lets you connect directly from the AWS Console in your browser — no key file needed.

    EC2 Dashboard -> Select Instance -> Connect -> EC2 Instance Connect -> Connect

* AWS uploads a temporary one-time key automatically
* Works out of the box with Amazon Linux 2
* Port 22 must still be open in the Security Group
* Best option when you do not have your PEM file available

---

### IP Addressing

#### IPv4 vs IPv6

**IPv4:**

* Format: `192.168.1.1` — four numbers separated by dots, each 0 to 255
* 32-bit address — gives approximately 4.3 billion unique addresses
* The internet ran out of available IPv4 addresses years ago
* Still the dominant format — most AWS services default to IPv4

**IPv6:**

* Format: `2001:0db8:85a3::8a2e:0370:7334` — hexadecimal
* 128-bit address — virtually unlimited addresses
* Designed to replace IPv4 but adoption is still in progress
* AWS supports both IPv4 and IPv6

In this course and in most DevOps work, you will use IPv4.

#### Public IP vs Private IP

**Public IP:**

* Accessible from the internet
* Globally unique — no two machines on the internet share the same public IP
* On EC2 — assigned when you launch the instance
* **Changes every time you stop and start the instance** (unless you use Elastic IP)
* Used to SSH into your instance: `ssh ec2-user@16.16.123.7`

**Private IP:**

* Accessible only within the VPC (Virtual Private Cloud) — not routable on the internet
* Can be reused across different private networks
* On EC2 — **never changes**, even after stop and start
* Used for internal communication between servers (app server talking to database)

**Reserved private IP ranges (memorize these):**

    10.0.0.0    - 10.255.255.255    (10.0.0.0/8)
    172.16.0.0  - 172.31.255.255   (172.16.0.0/12)
    192.168.0.0 - 192.168.255.255  (192.168.0.0/16)

Any IP in these ranges is a private address and cannot be routed on the public internet.

#### Elastic IP

By default, every time you stop and start an EC2 instance, AWS assigns it a new public IP. This breaks DNS records and any external systems pointing to the old IP.

An Elastic IP is a static public IPv4 address that you own and assign to an EC2 instance.

* Stays the same even after instance stop and start
* You own it until you explicitly release it
* **Free when attached to a running instance**
* **Billed when not attached** — AWS charges for unused Elastic IPs to discourage hoarding
* You can have a maximum of 5 Elastic IPs per account by default (can request increase)

**Failover use case:**

    Normal state:
    Users -> Elastic IP 54.32.11.22 -> Instance A (running)

    Instance A fails:
    Remap Elastic IP 54.32.11.22 -> Instance B (backup)

    Users still hit 54.32.11.22 -> now reaches Instance B
    Zero DNS changes needed, failover is instant

> 💡 **Tip:** In practice, try to avoid Elastic IPs. They reflect poor architectural decisions. A better approach is to use a random public IP and register a DNS name to it, or use a Load Balancer with a stable DNS name so you never depend on a raw IP address.

---

### IAM Roles with EC2

#### The problem without IAM Roles

If your EC2 instance needs to call AWS services (like reading from S3 or writing to DynamoDB), the naive approach is to run `aws configure` on the instance and enter your personal access keys.

    EC2 needs to access S3
        |
    SSH into instance
        |
    Run: aws configure
        |
    Enter AWS Access Key ID and Secret Key
        |
    Keys are now stored in plaintext on a server accessible from the internet

If that instance is ever compromised, your personal AWS credentials are exposed. An attacker with your keys can do anything your account allows — including creating resources and running up a large bill.

> ⚠️ **Security:** Never store AWS access keys on an EC2 instance. This is one of the most common and dangerous mistakes in cloud security.

#### The solution — IAM Roles

Attach an IAM Role to the EC2 instance. The instance automatically receives temporary, rotating credentials from the AWS metadata service — no keys stored anywhere.

    Create IAM Role (e.g. EC2-S3-ReadOnly-Role)
             |
    Attach a Policy to the role (e.g. AmazonS3ReadOnlyAccess)
             |
    Attach the Role to the EC2 Instance
             |
    EC2 can now call S3 without any access keys configured

**Without IAM Role (dangerous):**

```bash
## SSH into EC2
aws configure
## AWS Access Key ID: AKIAIOSFODNN7EXAMPLE
## Secret Access Key: wJalrXUtnFEMI...
## Keys now stored in plaintext at ~/.aws/credentials on the server
aws s3 ls  ## works but is a serious security risk
```

**With IAM Role (correct):**

```bash
## SSH into EC2
## No aws configure needed — role is attached to the instance
aws s3 ls  ## works automatically via temporary credentials from the role
```

#### How to attach an IAM Role to EC2

**During launch:**

    Launch Instance -> Advanced Details -> IAM Instance Profile -> Select Role

**For a running instance:**

    EC2 Dashboard -> Select Instance -> Actions -> Security -> Modify IAM Role -> Select Role -> Update

After attaching, CLI commands work immediately. If the role is detached or permissions are removed, commands fail immediately — no restart needed.

---

### EC2 Purchasing Options

AWS offers multiple pricing models for EC2. Choosing the right one for each workload is one of the most impactful cost decisions in AWS.

| Option | Savings | Commitment | Interruption Risk | Best For |
|---|---|---|---|---|
| On-Demand | None (baseline) | None | None | Unpredictable workloads |
| Reserved Instances | Up to 72% | 1 or 3 years | None | Steady 24/7 workloads |
| Savings Plans | Up to 72% | 1 or 3 years | None | Flexible long-term usage |
| Spot Instances | Up to 90% | None | High | Fault-tolerant batch jobs |
| Dedicated Hosts | None | Variable | None | BYOL and compliance |
| Dedicated Instances | None | None | None | Hardware isolation |
| Capacity Reservations | None | None | None | Guaranteed AZ capacity |

#### On-Demand Instances

Pay for compute by the hour or by the second. No long-term commitment.

* No upfront payment
* Start and stop anytime
* Highest per-hour rate of all options
* Billed only while the instance is running

Use for: short-term or unpredictable workloads, development and testing, applications you cannot interrupt, first-time workloads where usage is unknown.

    Running a test environment for 3 days:
    Pay for exactly 72 hours of usage
    No commitment, stop anytime, no penalty

#### Reserved Instances

Reserve capacity for 1 or 3 years and get up to 72% discount compared to On-Demand.

You commit to a specific instance type, region, OS, and tenancy. Discount applies for the full reservation period.

**Scope options:**

* **Regional** - discount applies to any matching instance in the region
* **Zonal** - discount applies to a specific AZ and also reserves capacity there

**Standard Reserved Instances:**

* For steady, predictable workloads
* Cannot change instance type after purchase
* Highest discount (up to 72%)
* Can be sold on the AWS Reserved Instance Marketplace if no longer needed

**Convertible Reserved Instances:**

* Can change instance type, OS, or tenancy during the term
* Lower discount than Standard (up to 66%)
* For workloads that may need different configurations over time

**Payment options:**

| Payment Type | Discount Level |
|---|---|
| No Upfront | Lowest |
| Partial Upfront | Medium |
| All Upfront | Highest |

More money paid upfront always means a higher discount.

    Production database running 24/7 for 3 years:
    On-Demand:             $1,000/month x 36 = $36,000
    Reserved (All Upfront): $18,000 total
    Savings: $18,000 (50%)

Use for: production databases, always-on application servers, any steady workload running 24/7 for 1 to 3 years.

#### Savings Plans

Commit to a consistent spend in dollars per hour (e.g. $10/hour) for 1 or 3 years. In return, get up to 72% discount. More flexible than Reserved Instances because you commit to a usage amount, not a specific instance.

**Compute Savings Plans:**

* Most flexible — applies to any EC2 instance type, any region, any OS
* Also covers Fargate and Lambda usage
* Slightly lower discount

**EC2 Instance Savings Plans:**

* Locked to a specific instance family in a specific region (e.g. M5 in us-east-1)
* Flexible across size (m5.large, m5.xlarge), OS, and tenancy
* Higher discount than Compute Savings Plans

Usage beyond your committed amount is billed at On-Demand rates.

Use for: long-term workloads where you know your spend but not the exact instance type. Teams that frequently resize or migrate across regions.

#### Spot Instances

The cheapest EC2 option — up to 90% discount off On-Demand. The trade-off: AWS can reclaim the instance at any time with only a 2-minute warning.

> 💡 **Image prompt:** Simple diagram showing spot price fluctuating as a line graph over time, with a horizontal dotted line representing the user's maximum bid price. Show two zones — when spot price is below max bid (instance running, green) and when it rises above (instance terminated, red). Clean AWS style diagram.

**How Spot pricing works:**

    You set a maximum price per hour you are willing to pay
             |
    Current spot price is below your max -> Instance runs normally
             |
    Spot price rises above your max -> AWS sends 2-minute warning
             |
    Instance is terminated after the 2-minute grace period

Use for: batch processing, image and video processing, data analysis and big data, any job that can be checkpointed and resumed, distributed workloads.

Do NOT use for: production web servers, databases, or any application that cannot tolerate sudden interruption.

**Spot Instance request types:**

**One-time:**

    Request opens -> Instance launches -> Instance terminated -> Request closed
    Instance launches once. If terminated, request does not reopen.

**Persistent:**

    Request opens -> Instance launches -> Instance terminated -> Request reopens automatically
    If AWS terminates the instance, the request reopens and tries to launch a new instance.
    Continues until you manually cancel the request.

> 📌 **Remember:** To fully stop a persistent Spot setup, you must cancel the Spot Request first AND then terminate the instance. Terminating the instance alone causes the persistent request to reopen and launch a new one.

#### Spot Fleets

Spot Fleet automatically launches and manages a collection of Spot Instances to meet a target capacity within your price budget.

You define your requirements once:

    You specify:
      Target capacity: 10 instances
      Maximum budget: $50/hour
      Instance options: m5.large, t3.medium, c5.xlarge (multiple options)

    Fleet automatically:
      Finds cheapest available instances from your options
      Launches them to meet your target capacity
      Replaces terminated instances automatically

**Allocation strategies:**

* **lowestPrice** - selects cheapest instances across pools. Best for cost. Higher interruption risk.
* **diversified** - spreads instances across all pools. Best for availability and resilience.
* **capacityOptimized** - launches from the pool with the most available Spot capacity. Lowest interruption risk. Recommended for most workloads.
* **priceCapacityOptimized (recommended)** - pools with highest capacity available, then selects the lowest price among those. Best balance.

#### Dedicated Hosts

An entire physical server reserved exclusively for your use — not shared with any other AWS customer.

> 💡 **Image prompt:** Side by side comparison diagram. Left side shows a shared physical server with multiple customer VMs stacked inside it (labeled Customer A, Customer B, Customer C, Your VM). Right side shows a dedicated physical server with only your VMs inside it. Clear visual separation with a lock icon on the right side.

**The problem with regular EC2:**

    Physical Server (managed by AWS, shared)
    +-- Your VM
    +-- Customer A's VM
    +-- Customer B's VM
    +-- Customer C's VM

You have no visibility into the physical server, how many sockets or cores it has, or what other customers are sharing it.

**How Dedicated Hosts solve this:**

    Physical Server (dedicated entirely to you)
    +-- Your VM 1
    +-- Your VM 2
    +-- Your VM 3
    +-- Your VM 4

You see and control the entire physical server including socket and core counts.

**Benefits:**

* Full socket and core visibility — required for some software license compliance
* Physical isolation from other AWS customers
* Supports **Bring Your Own License (BYOL)**
* Meets strict regulatory or compliance requirements

**BYOL example:**

    You own an Oracle license: "Licensed for a 2-socket server"

    On regular EC2: cannot use it — no visibility into physical hardware
    On Dedicated Host: you control a 2-socket server -> license terms satisfied

* Most expensive EC2 option
* Billed per host, not per instance
* Available as On-Demand or Reserved (1 or 3 year commitment)

#### Dedicated Instances

Instances that run on dedicated hardware isolated from other customers, but without full visibility or control of the physical server.

**Dedicated Instances vs Dedicated Hosts:**

| Feature | Dedicated Instances | Dedicated Hosts |
|---|---|---|
| Hardware isolation from other customers | Yes | Yes |
| BYOL support | No | Yes |
| Socket and core visibility | No | Yes |
| Control level | Instance-level | Server-level |
| Cost | Expensive | Most expensive |

Use Dedicated Instances when you need hardware isolation but do not require BYOL licensing or socket-level visibility.

#### Capacity Reservations

Reserve compute capacity in a specific Availability Zone for any duration. No term commitment required.

* Guarantees capacity is available when you need it
* Billed at On-Demand rates — no pricing discount on its own
* Create and cancel anytime
* Combine with Reserved Instances or Savings Plans to get discounts on reserved capacity

Use for: guaranteed capacity before a known peak event (product launch, seasonal traffic spike), critical workloads that must launch in a specific AZ, short-term capacity needs with no commitment.

#### Choosing the right option

    Is your workload short-term or unpredictable?
        -> On-Demand

    Is it steady and running 24/7 for 1+ years?
        -> Reserved Instances or Savings Plans

    Is it fault-tolerant and can handle interruption?
        -> Spot Instances (up to 90% savings)

    Do you need BYOL licensing or strict compliance isolation?
        -> Dedicated Hosts

    Do you need hardware isolation but not BYOL?
        -> Dedicated Instances

    Do you need guaranteed capacity in a specific AZ?
        -> Capacity Reservations

---

### Placement Groups

By default AWS decides where to physically place your EC2 instances. Placement Groups let you control that decision based on whether you need maximum speed, maximum fault tolerance, or large-scale distributed setups.

> 💡 **Image prompt:** Three-panel diagram showing the three placement group types side by side. Left panel (Cluster): multiple EC2 instances packed tightly together in one box labeled "Same AZ, Same Rack, Low Latency". Middle panel (Spread): individual EC2 instances each on separate hardware racks across multiple AZs. Right panel (Partition): instances grouped into three separate partitions, each partition on different rack hardware. Use AWS orange and clean white boxes.

#### Cluster

All instances packed together on the same hardware in a single Availability Zone.

    AZ-1a
    +----------------------------------+
    | EC2  EC2  EC2                    |
    |  EC2  EC2  EC2  <- same hardware |
    | 10 Gbps network between all      |
    +----------------------------------+

* **Pro:** Ultra-low latency and up to 10 Gbps network speed between instances (Enhanced Networking required)
* **Con:** If the underlying hardware fails, all instances fail at the same time
* **Use for:** HPC, ML training, big data jobs that must complete fast, applications requiring extremely low latency and high network throughput
* **Trade-off:** Speed over safety

#### Spread

Each instance is placed on completely separate hardware — different rack, different power source, different network switch.

    AZ-1a          AZ-1b          AZ-1c
    +--------+     +--------+     +--------+
    | EC2    |     | EC2    |     | EC2    |
    | Rack 1 |     | Rack 3 |     | Rack 5 |
    +--------+     +--------+     +--------+
    +--------+     +--------+
    | EC2    |     | EC2    |
    | Rack 2 |     | Rack 4 |
    +--------+     +--------+

* **Pro:** Maximum fault isolation — if one rack fails, only that one instance is affected
* **Con:** Maximum 7 instances per Availability Zone
* **Use for:** Critical applications where simultaneous failure of multiple instances is unacceptable
* **Trade-off:** Safety over scale

#### Partition

Instances divided into groups called partitions. Each partition runs on separate racks, but within a partition you can have many instances.

    AZ-1a
    +------------------+------------------+------------------+
    | Partition 1      | Partition 2      | Partition 3      |
    | EC2 EC2 EC2      | EC2 EC2 EC2      | EC2 EC2 EC2      |
    | EC2 EC2 EC2      | EC2 EC2 EC2      | EC2 EC2 EC2      |
    | (Rack A)         | (Rack B)         | (Rack C)         |
    +------------------+------------------+------------------+

* **Pro:** Scales to hundreds of instances, with rack-level isolation between partitions
* **Con:** Isolation is partition-level, not individual instance level
* **Use for:** Distributed systems that are partition-aware — Hadoop, Cassandra, Kafka, HDFS
* **Up to:** 7 partitions per AZ, spans multiple AZs in the same region

Kafka and Hadoop work well here because they already organize data internally by partition. You map each application partition to a separate AWS partition, so replicas automatically land on different physical hardware.

#### Quick decision guide

| I need... | Use |
|---|---|
| Maximum speed and low latency between instances | Cluster |
| Maximum fault isolation, small number of critical instances | Spread |
| Large-scale distributed system with some isolation | Partition |

---

### Elastic Network Interfaces

An ENI (Elastic Network Interface) is a virtual network card attached to your EC2 instance. It is what gives your instance its network identity — IP address, MAC address, and Security Group associations all live on the ENI, not on the instance itself.

#### What an ENI contains

* Primary private IPv4 address
* One or more secondary private IPv4 addresses
* One Elastic IP (public IPv4) per private IP
* One public IPv4 address
* One or more Security Groups
* A MAC address

#### Default vs custom ENI

**Default ENI (AWS-managed):**

    Launch EC2   -> ENI created automatically and attached
    Terminate EC2 -> ENI deleted automatically

You do not control this ENI. It lives and dies with the instance.

**Custom ENI (you create it independently):**

    Create ENI manually in the AWS console
             |
    Attach to EC2 instance
             |
    EC2 fails -> detach ENI -> attach to a new EC2 instance
             |
    New instance now has the same IP, MAC address, and Security Groups

A custom ENI is independent of any instance. You own it separately and can move it freely.

#### The failover use case

This is the primary reason to create a custom ENI.

> 💡 **Image prompt:** Two-step failover diagram. Step 1: ENI with IP 10.0.1.50 attached to "Instance A (running)". Application connects to 10.0.1.50. Step 2: Instance A has an X through it (failed). ENI with the same IP 10.0.1.50 is now attached to "Instance B". Application still connects to the same 10.0.1.50. Show the IP address staying constant while the instance changes. Clean AWS diagram style.

**Without ENI failover:**

    App connects to database at: 10.0.1.50
             |
    Database instance crashes
             |
    New instance launches -> gets new IP: 10.0.1.99
             |
    App is still pointing to 10.0.1.50 -> connection fails
             |
    Someone must update app config manually to point to 10.0.1.99

**With ENI failover:**

    ENI holds IP: 10.0.1.50
    Attached to Database Instance A
             |
    Instance A crashes
             |
    Detach ENI from Instance A
    Attach ENI to Instance B
             |
    Instance B now has IP: 10.0.1.50
             |
    App connects to 10.0.1.50 -> still works
    Zero config changes needed

The IP address is tied to the ENI, not the instance. Moving the ENI moves the IP with it.

Key points:

* A custom ENI persists even after the instance it was attached to is terminated
* Moving an ENI transfers the IP address, MAC address, and Security Groups to the new instance
* ENIs are bound to a specific Availability Zone — cannot move to a different AZ
* Useful for failover, dual-homed instances, and separating management network from data network

---

### EC2 Hibernate

Hibernate is like putting a laptop into sleep mode instead of shutting it down completely.

When you normally stop an EC2 instance, everything in RAM is lost. The next start runs through the full OS boot process — OS loads, applications initialize, caches rebuild. For some applications this can take many minutes.

When you hibernate an EC2 instance, the contents of RAM are saved to the root EBS volume. When you start the instance again, that RAM state is reloaded and the instance resumes exactly where it left off.

> 💡 **Image prompt:** Simple state diagram showing EC2 lifecycle. Show boxes for states: Running, Stopping (Hibernate), Stopped, Starting. Add a side arrow showing "RAM contents written to encrypted EBS" during the hibernate stop, and "RAM contents loaded from EBS" during the hibernate start. Show that the OS never fully restarts. Use AWS service diagram style with orange accents.

#### Normal stop vs Hibernate

| | Normal Stop | Hibernate |
|---|---|---|
| RAM data | Lost completely | Saved to EBS volume |
| Next boot | Full OS restart (slow) | Resume from saved state (fast) |
| OS restart | Yes | No |
| Application reinitialization | Yes | No |
| Boot time | Minutes | Seconds |

#### How it works

    Instance is running
             |
    You trigger hibernate
             |
    RAM contents written to root EBS volume (encrypted)
             |
    Instance enters stopped state
             |
    You start the instance again
             |
    RAM contents loaded back from EBS into memory
             |
    Instance resumes exactly where it left off
    OS was never restarted

#### Requirements

* **Root volume** must be EBS — instance store is not supported
* **Root EBS volume must be encrypted** — RAM may contain sensitive data like keys and tokens
* **RAM size** must be less than 150 GB
* **Supported instance families:** C3, C4, C5, I3, M3, M4, R3, R4, T2, T3, and more
* **Bare metal instances** are not supported
* **Supported AMIs:** Amazon Linux 2, Ubuntu, RHEL, CentOS, Windows
* **Purchasing options:** On-Demand, Reserved, and Spot instances
* **Maximum hibernate duration:** 60 days — cannot stay hibernated longer than this

#### When to use Hibernate

Some applications have long startup or initialization times:

* A database that loads a large dataset into memory at startup
* An application with a 20-30 minute initialization process
* A long-running calculation or ML training job that cannot be interrupted or lost

With Hibernate you stop at end of day and resume in the morning in the exact same state — no re-initialization, no data loss.

> 📌 **Remember:** The root EBS volume must be encrypted for Hibernate to work. This is a hard requirement because RAM contents (which may include passwords, tokens, or encryption keys held in memory) are written to disk during hibernation. Encryption is mandatory for this reason.

---

### Hands-on Lab

This lab walks through launching an EC2 instance, connecting to it, installing a web server via User Data, and exploring Security Groups.

#### Step 1 — Launch an EC2 instance with User Data

```bash
## Go to EC2 Dashboard -> Launch Instance
## Name: my-first-ec2
## AMI: Amazon Linux 2
## Instance type: t2.micro (Free Tier)
## Key pair: create new -> download .pem file
## Security Group: create new
##   - Add rule: SSH, port 22, Source: My IP
##   - Add rule: HTTP, port 80, Source: Anywhere (0.0.0.0/0)
## Advanced Details -> User Data -> paste this script:
```

```bash
#!/bin/bash
## Update all packages
yum update -y
## Install Apache web server
yum install -y httpd
## Start Apache
systemctl start httpd
## Enable Apache to start on every reboot
systemctl enable httpd
## Create a homepage showing the instance ID
echo "<h1>Hello from EC2 - $(hostname -f)</h1>" > /var/www/html/index.html
```

#### Step 2 — Connect via SSH

```bash
## Set correct permissions on your key file
chmod 400 ~/Downloads/my-key.pem

## Connect to the instance (replace IP with your instance's public IP)
ssh -i ~/Downloads/my-key.pem ec2-user@YOUR-PUBLIC-IP

## Verify web server is running
systemctl status httpd
```

#### Step 3 — Test the web server

```bash
## From your local machine browser, open:
## http://YOUR-EC2-PUBLIC-IP
## You should see: Hello from EC2 - ip-10-x-x-x.ec2.internal

## Or test from terminal:
curl http://YOUR-PUBLIC-IP
```

#### Step 4 — Explore IAM Role attachment

```bash
## From inside the EC2 instance, try to list S3 buckets
aws s3 ls
## You will see: Unable to locate credentials

## Go to EC2 Dashboard -> Select Instance
## Actions -> Security -> Modify IAM Role
## Attach a role with S3 read permissions

## Now try again from inside the instance
aws s3 ls
## Works without any aws configure
```

#### Step 5 — Test Security Group behavior

```bash
## From EC2 Dashboard -> Security Groups
## Select your instance's Security Group
## Remove the HTTP inbound rule (port 80)

## Try to access the web server from browser
## http://YOUR-PUBLIC-IP
## Result: timeout (Security Group blocking the connection)

## Add the HTTP rule back
## Try again -> works immediately
## This demonstrates how Security Groups control access in real time
```

#### Step 6 — Stop, start, observe IP change

```bash
## Note your current public IP address
## Stop the instance (not terminate)
## Wait for it to reach stopped state
## Start the instance again
## Note the new public IP address
## The public IP has changed

## The private IP remains the same
## This demonstrates why Elastic IP exists
```

#### Step 7 — Cleanup

```bash
## Terminate the instance (EC2 Dashboard -> Instance State -> Terminate)
## Releasing the instance also releases the public IP automatically
## If you created an Elastic IP, release it separately:
## EC2 Dashboard -> Elastic IPs -> Release Elastic IP Address
```

#### CLI Command Reference

| Task | Command |
|---|---|
| List instances | `aws ec2 describe-instances` |
| Start instance | `aws ec2 start-instances --instance-ids i-1234567890abcdef0` |
| Stop instance | `aws ec2 stop-instances --instance-ids i-1234567890abcdef0` |
| Terminate instance | `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0` |
| Describe Security Groups | `aws ec2 describe-security-groups` |
| List AMIs (yours) | `aws ec2 describe-images --owners self` |
| List key pairs | `aws ec2 describe-key-pairs` |
| Get instance public IP | `aws ec2 describe-instances --query 'Reservations[*].Instances[*].PublicIpAddress' --output text` |
| SSH into instance | `ssh -i key.pem ec2-user@PUBLIC-IP` |

## Amazon EBS and EC2 Instance Store

### Overview and What You Will Learn

Storage is one of the most heavily tested areas in AWS. Almost every architecture question involves a storage decision — and getting the reasoning wrong means getting the answer wrong. This module covers the two block storage options for EC2: EBS, which connects over the network, and Instance Store, which sits on the same physical hardware as your instance.

By the end of this module you will understand:

* What EBS is, how it connects to EC2, and why it is locked to one Availability Zone
* Every EBS volume type, when to use each one, and what the IOPS limits actually mean
* How to take, archive, restore, and protect EBS snapshots
* How to encrypt an existing unencrypted EBS volume — a process that cannot be done directly
* What EC2 Instance Store is, why it exists, and exactly when it is the right answer
* How Multi-Attach works and what file system constraints it requires

### Amazon EBS - Elastic Block Store

EBS is a network-attached block storage volume for EC2. Think of it as a USB hard drive that plugs in over the network — you can detach it from one instance and attach it to another, but every read and write travels over the AWS network.

    EC2 Instance ---- AWS internal network ---- EBS Volume
                      (small latency on every I/O)

Every EC2 instance gets a root EBS volume automatically. You can also attach additional volumes independently — each billed separately, each surviving instance termination by default.

**Three properties that define EBS — all appear constantly in questions:**

**1. Locked to one Availability Zone**

An EBS volume is created in a specific AZ and can only attach to instances in that same AZ. A volume in ap-south-1a cannot attach to an instance in ap-south-1b.

    ap-south-1a                    ap-south-1b
    +------------------+           +------------------+
    |  EC2             |           |  EC2             |
    |  [EBS 50GB]      |           |  [EBS 50GB]      |  <- separate volume
    +------------------+           +------------------+
    Cannot swap directly.
    Must snapshot -> restore in the other AZ.

**2. One instance at a time (by default)**

One EBS volume attaches to one EC2 instance at a time. The exception is io1 and io2 volume types which support Multi-Attach — covered below.

**3. Survives instance termination (data volumes)**

When your EC2 instance is terminated, additional EBS volumes are NOT deleted automatically. Only the root volume is deleted by default — and even that behaviour can be disabled.

    Volume type         Delete on Termination default
    Root volume      -> Enabled  (deleted when instance terminates)
    Additional data  -> Disabled (survives after instance terminates)

> 💡 **Tip:** If you store important data on the root volume, disable Delete on Termination before launching. You can also change this on a running instance: `aws ec2 modify-instance-attribute --instance-id i-xxx --block-device-mappings "[{\"DeviceName\":\"/dev/xvda\",\"Ebs\":{\"DeleteOnTermination\":false}}]"`

### EBS Volume Types

EBS volumes come in six types across two categories — SSD for random access workloads and HDD for sequential workloads.

**SSD Types:**

    gp3 — General Purpose SSD (current default, recommended)
    * Size:     1 GiB to 16 TiB
    * Baseline: 3,000 IOPS and 125 MB/s always — regardless of volume size
    * Max IOPS: 16,000 (configurable independently of size)
    * Max THP:  1,000 MB/s (configurable independently of IOPS)
    * Boot:     Yes
    * Use:      Most workloads — system boot, virtual desktops, databases, dev/test

    gp2 — General Purpose SSD (older, still tested)
    * Size:     1 GiB to 16 TiB
    * IOPS:     3 IOPS per GiB — at 5,334 GiB you hit the 16,000 IOPS ceiling
    * IOPS and size are LINKED — more IOPS requires a bigger volume
    * Boot:     Yes
    * Key difference: gp3 decouples IOPS from size, gp2 does not

    io1 — Provisioned IOPS SSD
    * Size:     4 GiB to 16 TiB
    * Max IOPS: 64,000 on Nitro instances / 32,000 on others
    * Ratio:    50 IOPS per GiB maximum
    * Multi-Attach: Yes
    * Boot:     Yes
    * Use:      I/O intensive databases needing sustained high IOPS

    io2 Block Express — Provisioned IOPS SSD (newer, better)
    * Size:     4 GiB to 64 TiB
    * Max IOPS: 256,000
    * Ratio:    1,000 IOPS per GiB maximum
    * Latency:  Sub-millisecond
    * Multi-Attach: Yes
    * Boot:     Yes
    * Use:      Mission-critical, latency-sensitive, highest-performance workloads

**HDD Types:**

    st1 — Throughput Optimized HDD
    * Size:    125 GiB to 16 TiB
    * Max IOPS: 500
    * Max THP:  500 MB/s
    * Boot:    NO
    * Use:     Big data, data warehouses, log processing, sequential reads

    sc1 — Cold HDD
    * Size:    125 GiB to 16 TiB
    * Max IOPS: 250
    * Max THP:  250 MB/s
    * Boot:    NO
    * Cost:    Lowest cost EBS option
    * Use:     Infrequently accessed data, archives, lowest cost priority

| Type | Max IOPS | Max THP | Boot | Multi-Attach | Best For |
|------|----------|---------|------|--------------|----------|
| gp3 | 16,000 | 1,000 MB/s | Yes | No | Default — most workloads |
| gp2 | 16,000 | 250 MB/s | Yes | No | Legacy — IOPS tied to size |
| io1 | 64,000 | 1,000 MB/s | Yes | Yes | High IOPS databases |
| io2 | 256,000 | 4,000 MB/s | Yes | Yes | Mission-critical, sub-ms |
| st1 | 500 | 500 MB/s | No | No | Big data, sequential |
| sc1 | 250 | 250 MB/s | No | No | Cold archives, lowest cost |

> 📌 **Remember:** Only gp2, gp3, io1, and io2 can be boot volumes. st1 and sc1 cannot boot an OS. If a question mentions st1 or sc1 as a boot device option, those are wrong answers.

> 📌 **Remember:** gp2 IOPS are tied to volume size — 3 IOPS per GiB, max 16,000. gp3 IOPS are completely independent of size — you get 3,000 IOPS on a 1 GiB volume and can increase to 16,000 without touching the size at all.

### EBS Multi-Attach

Multi-Attach allows a single io1 or io2 EBS volume to attach to up to 16 EC2 instances simultaneously within the same Availability Zone.

    io2 volume (Multi-Attach enabled)
         |
         +-> EC2 Instance 1  (read + write)
         +-> EC2 Instance 2  (read + write)
         +-> EC2 Instance 3  (read + write)
         +-> up to 16 instances (same AZ only)

Requirements and hard constraints:

* Only available on io1 and io2 volume types
* All instances must be in the same AZ as the volume
* Must use a cluster-aware file system — XFS and EXT4 are not supported
* Use cases: high-availability clustered Linux applications, Teradata

> 📌 **Remember:** Multi-Attach does not cross AZ boundaries. All instances and the volume must be in the same AZ. EFS is the solution when you need shared storage across multiple AZs.

### EBS Encryption

When you create an encrypted EBS volume, AWS handles everything automatically using AES-256 via KMS:

* Data at rest inside the volume
* Data in transit between the instance and the volume
* All snapshots created from the volume
* All volumes created from those snapshots

Encryption and decryption are transparent — your application behaves identically. Latency impact is minimal.

**How to encrypt an existing unencrypted volume — you cannot do this directly:**

    Step 1: Create a snapshot of the unencrypted volume
         |
    Step 2: Copy the snapshot — enable encryption during the copy operation
         |
    Step 3: Create a new EBS volume from the encrypted snapshot
         |
    Step 4: Detach the original unencrypted volume from the instance
    Step 5: Attach the new encrypted volume

The encryption happens at step 2 — during the snapshot copy, not at the volume level directly. This four-step process is a common question pattern.

> 💡 **Tip:** Enable EBS encryption by default at the account level in the EC2 console settings. Once enabled, every new volume and snapshot is encrypted automatically — no manual checkbox needed.

### EBS Snapshots

A snapshot is a point-in-time backup of an EBS volume stored in S3 managed by AWS. Snapshots are not tied to any AZ or Region — you can restore them anywhere.

    EBS Volume in ap-south-1a
         |
    Take snapshot -> stored in S3 (regional, no AZ restriction)
         |
    Restore as new volume in ap-south-1b?  Yes
    Restore as new volume in us-east-1?    Yes (copy snapshot first)

**Incremental snapshots — how AWS saves storage costs:**

    First snapshot:  Full copy of 50 GB -> stores 50 GB
    Second snapshot: Only changed blocks -> stores ~2 GB
    Third snapshot:  Only changed blocks -> stores ~500 MB
    Total stored: ~52.5 GB instead of 150 GB

You do not need to detach the volume before snapshotting. It can run while the volume is in use. For databases and critical workloads, pausing writes briefly ensures a clean and consistent backup.

> ⚠️ **Security:** Snapshot operations consume I/O from the volume while running. Avoid snapshotting during peak traffic — it degrades application performance. Schedule snapshots during low-traffic windows.

**Snapshot Archive**

Move old snapshots to an archive tier when you need long-term retention but rarely restore them.

    Standard Snapshot    ->    Archive Tier
    Full price                 75% cheaper
    Instant restore            24 to 72 hours to restore

Use for: compliance snapshots, disaster recovery backups you hope never to need, RBI and SEBI audit trail requirements.

**Recycle Bin**

A safety net that holds accidentally deleted snapshots before permanent deletion.

    You delete a snapshot
         |
    Without Recycle Bin -> permanently gone immediately
         |
    With Recycle Bin (retention: 30 days):
    Snapshot moves to bin -> not permanently deleted yet
         |
    Restore within the retention period -> snapshot recovered

Retention period is configurable from 1 day to 1 year.

**Fast Snapshot Restore (FSR)**

When you restore a volume from a snapshot, blocks are loaded lazily from S3 in the background. First reads to unloaded blocks are slower — this is the initialization penalty.

FSR pre-loads all snapshot data before the volume serves any reads, giving full performance from the very first I/O.

    Normal restore:
    First reads to unloaded blocks -> SLOW (loading from S3)
    Performance improves over time -> eventually full speed

    With FSR:
    All blocks pre-loaded before first read
    Full performance immediately -> no warm-up period
    Cost: expensive — billed per AZ per snapshot with FSR enabled

Use FSR when Auto Scaling Groups frequently launch instances from snapshots and need full disk performance immediately on startup.

| Feature | Problem It Solves | Restore Time | Cost |
|---------|------------------|--------------|------|
| Standard Snapshot | Point-in-time backup, cross-AZ/region copy | Fast | Standard |
| Snapshot Archive | Keep old snapshots cheaply for compliance | 24-72 hours | 75% cheaper |
| Recycle Bin | Accidental deletion protection | Fast (within period) | Small fee |
| Fast Snapshot Restore | Eliminate initialization penalty | Immediate full speed | Expensive |

### EC2 Instance Store — Physical Disk, Maximum Speed

EBS connects over the network. Instance Store is a physical NVMe SSD soldered directly onto the host hardware your EC2 instance runs on — no network hop, no latency ceiling.

    EBS:            EC2 ---- network ---- EBS Volume (separate hardware)
    Instance Store: EC2 <-> Physical disk (same hardware, zero network)

Instance Store delivers the highest possible disk IOPS on AWS. Some i3 instance sizes reach over 3 million random read IOPS — far beyond anything EBS can offer.

**The trade-off that defines everything about Instance Store:**

    Instance Store is EPHEMERAL

    Stop the instance  -> data is GONE
    Terminate          -> data is GONE
    Hardware fails     -> data is GONE
    Reboot             -> data SURVIVES (only exception)

This is by design. Instance Store is meant for data you can afford to lose or recreate — buffers, caches, scratch space, temporary processing files.

| Instance | Read IOPS | Write IOPS |
|----------|-----------|------------|
| i3.large | 100,125 | 35,000 |
| i3.xlarge | 206,250 | 70,000 |
| i3.2xlarge | 412,500 | 180,000 |
| i3.4xlarge | 825,000 | 360,000 |
| i3.16xlarge | 3,300,000 | 1,400,000 |

**When Instance Store is the right answer:**

    Question mentions: "highest possible IOPS" or "maximum disk performance"
    AND: "temporary data", "cache", "buffer", "scratch", "can be recreated"
    -> Answer: EC2 Instance Store

    Question mentions: "high IOPS" but also: "must survive stop/start", "persistent", "database"
    -> Answer: EBS io1 or io2 — NOT Instance Store

> ⚠️ **Security:** Instance Store data is not replicated. If the underlying physical host fails, data is gone with zero recovery options. Backups and replication are entirely your responsibility.

> 📌 **Remember:** Instance Store cannot be detached and moved to another instance. It is physically tied to the host machine. EBS can be detached and reattached freely. This is the fundamental architectural difference between the two.

### Hands-on Practice - EBS Lifecycle

This lab covers attaching a volume, writing data, snapshotting, and restoring in a different AZ.

1. Launch an EC2 instance in **ap-south-1a**, Ubuntu 22.04, t2.micro
2. Go to EC2 -> Volumes -> Create Volume: 10 GB, gp3, in **ap-south-1a** -> Create
3. Select the volume -> Actions -> Attach Volume -> select your instance -> device `/dev/sdf` -> Attach
4. SSH into the instance and set up the volume:

```bash
## Check the new disk is visible
lsblk

## Format the new volume (only on a brand new empty volume)
sudo mkfs -t ext4 /dev/xvdf

## Create mount point and mount
sudo mkdir /data
sudo mount /dev/xvdf /data

## Write a test file
echo "DevOps Network EBS Lab - Mumbai" | sudo tee /data/testfile.txt

## Verify the file is there
cat /data/testfile.txt
```

5. EC2 -> Volumes -> select the 10 GB volume -> Actions -> Create Snapshot -> description `lab-snap-01` -> Create
6. EC2 -> Snapshots -> wait for state `completed`
7. Select the snapshot -> Actions -> Create Volume from Snapshot -> change AZ to **ap-south-1b** -> Create
8. The new 10 GB volume in ap-south-1b now contains all your data — ready to attach to an instance in that AZ

**Expected result:** You created a volume, wrote data, snapshotted it, and restored it in a different AZ — demonstrating the full cross-AZ migration workflow using snapshots.

9. Cleanup: detach and delete both volumes, delete the snapshot, terminate the instance

## Amazon EFS - Elastic File System

### Overview and What You Will Learn

EBS gives one instance a private network drive. EFS gives hundreds of instances across multiple Availability Zones a shared drive — all mounting the same file system, all seeing the same files at the same time. Understanding when EFS is the right answer, and how to configure it correctly, is the difference between a good architecture and a broken one.

By the end of this module you will understand:

* What EFS is and why it exists as a separate service from EBS
* The shared storage problem that EFS solves — and why EBS cannot solve it
* Performance modes, throughput modes, and when each one applies
* Storage tiers and lifecycle policies that cut costs automatically
* How EFS compares to EBS and Instance Store — and how to choose quickly under pressure

### What EFS Is and the Problem It Solves

EBS is a private drive — one volume, one instance, one AZ. The moment you have multiple EC2 instances that need to read and write the same files, EBS breaks down.

**The multi-server shared storage problem:**

    3 web servers behind a Load Balancer
    User uploads a profile photo

    Without EFS (each server has its own EBS):
    Upload goes to Server 1 -> saved to Server 1's EBS
    Next request routed to Server 2 -> Server 2 has no photo -> broken

    With EFS:
    Upload goes to Server 1 -> saved to EFS
    Next request routed to Server 2 -> Server 2 mounts same EFS -> photo found -> works

This pattern — multiple EC2 instances needing consistent shared files — is one of the most common AWS architecture question patterns. If you see it, EFS is the answer.

EFS is a managed NFS (Network File System) using the NFSv4.1 protocol. From your Linux application's perspective, EFS looks and behaves exactly like a local directory. All standard Linux commands work on it with zero code changes required.

    ap-south-1a        ap-south-1b        ap-south-1c
    +----------+       +----------+       +----------+
    | EC2  EC2 |       | EC2  EC2 |       | EC2  EC2 |
    +----+-----+       +----+-----+       +----+-----+
         |                  |                  |
         +------------------+------------------+
                            |
               +------------+------------+
               |  Security Group         |
               |  EFS File System        |  <- all instances see same files
               +-------------------------+

**Key properties to know:**

* Works across multiple AZs — high availability is built in on the Standard tier
* Scales automatically to petabyte size — no pre-provisioning, no capacity planning needed
* Supports thousands of concurrent NFS clients with up to 10 GB/s throughput
* Linux only — EFS uses POSIX and does not support Windows instances
* Controlled by a Security Group — EC2 instances must be permitted by the EFS Security Group to mount it
* Encryption at rest via KMS
* Roughly 3x more expensive than EBS gp2 per GB — but you only pay for what you actually store

> 📌 **Remember:** EFS is Linux-only because it uses POSIX, the standard Linux filesystem interface. If a question involves Windows instances needing shared storage, EFS is not the answer. For Windows, the correct service is Amazon FSx for Windows File Server which uses the SMB protocol.

### Performance Modes

Performance mode is chosen when you create the EFS file system and cannot be changed afterward.

| Mode | Latency | Throughput | When to Use |
|------|---------|-----------|-------------|
| General Purpose (default) | Low | Normal | Websites, CMS, APIs, most applications |
| Max I/O | Higher | Massively parallel | Hundreds or thousands of clients simultaneously |

General Purpose is correct for almost every real-world scenario and exam question. Max I/O is specifically for workloads with massive parallelism — hundreds of EC2 instances hitting the same file system simultaneously, like large-scale media processing or big data pipelines.

The higher latency of Max I/O makes it wrong for any latency-sensitive application. Always start with General Purpose unless the question explicitly describes thousands of concurrent clients.

> 💡 **Tip:** If a question asks which performance mode to use for a WordPress site, a content management system, or a standard web application — General Purpose is always correct. Max I/O is only for extreme parallelism scenarios.

### Throughput Modes

Throughput controls how much data can flow in and out per second (MB/s). EFS offers three throughput modes.

**Bursting — credit-based:**

    Low traffic period:
    Using below baseline (50 MB/s per TB stored) -> credits accumulate

    Traffic spike:
    Credits spent -> burst up to 100 MB/s
    Credits depleted -> speed drops back to baseline

Good for workloads with occasional spikes and mostly quiet periods. Problem: if traffic is consistently high, credits run out and throughput gets throttled.

**Provisioned — fixed speed:**

    You declare a fixed throughput (e.g. 1 GB/s)
    AWS always delivers exactly that speed
    Traffic high or low -> always 1 GB/s
    You pay for that speed 24/7 regardless of actual usage

Good for video processing pipelines and consistently high-throughput workloads. You pay even when you are not using the full provisioned speed.

**Elastic — recommended for most use cases:**

    Low traffic  -> EFS uses minimal throughput -> you pay less
    High traffic -> EFS scales up automatically (up to 3 GB/s reads, 1 GB/s writes)
    Traffic drops -> scales back down automatically
    Pay only for what you actually consume

No credit ceiling. No manual configuration. Scales in real time.

| Mode | Ceiling | Cost Model | Best For |
|------|---------|-----------|----------|
| Bursting | Yes — credits run out | Pay per GB stored | Occasional spikes |
| Provisioned | No — always fixed | Pay for provisioned speed | Always-high throughput |
| Elastic | No — scales as needed | Pay per use | Most workloads (recommended) |

### Storage Tiers and Lifecycle Policy

Not all files are equally active. A WordPress theme file gets read constantly. A user upload from two years ago may never be accessed again. EFS lets you store files in different tiers based on access frequency and move them automatically.

**Three storage tiers:**

    Standard
    -> Files accessed regularly
    -> Fastest access, no retrieval fee
    -> Full price (~$0.30/GB/month in ap-south-1)

    Infrequent Access (EFS-IA)
    -> Files not accessed for 60+ days
    -> 91% cheaper storage than Standard
    -> Small per-GB retrieval fee when accessed

    Archive
    -> Files accessed only a few times per year
    -> Even cheaper than IA
    -> For compliance data, long-term backups

**Lifecycle Policy — automated tiering, zero manual work:**

    You configure: "Move files to IA after 60 days of no access"
         |
    File accessed daily -> stays in Standard
         |
    File untouched for 60 days -> EFS moves it to IA automatically
         |
    Someone accesses it -> EFS moves it back to Standard automatically

**Cost example — 1 TB of files, only 100 GB actively used:**

    Without Lifecycle Policy (all Standard):
    1,000 GB x $0.30 = $300/month

    With Lifecycle Policy (60-day rule):
    100 GB active  -> Standard: $30/month
    900 GB idle    -> IA:       $27/month (at ~$0.03/GB)
    Total: $57/month  ->  savings of $243/month

**Availability tiers:**

| Tier | AZs | Cost |
|------|-----|------|
| Standard (Multi-AZ) | 3+ AZs | Full price |
| One Zone | Single AZ | ~47% cheaper |

One Zone EFS is compatible with IA storage — giving you the cheapest possible EFS option for non-critical, infrequently accessed data.

> 💡 **Tip:** For the WordPress exam pattern: Standard tier for active theme files and recent uploads, Lifecycle Policy to IA after 30 days for old media. Active content stays fast, cold content costs almost nothing.

### EFS vs EBS vs Instance Store — Storage Decision Guide

| Feature | Instance Store | EBS | EFS |
|---------|---------------|-----|-----|
| Type | Physical disk on host | Network block storage | Network file system (NFS) |
| Instances | 1 (tied to instance) | 1 (io1/io2: up to 16, same AZ) | Hundreds (multi-AZ) |
| AZ scope | Tied to instance host | Locked to 1 AZ | Regional (spans multiple AZs) |
| Persistence | Ephemeral — lost on stop/terminate | Persistent | Persistent |
| OS support | Linux and Windows | Linux and Windows | Linux only |
| Performance | Highest — no network overhead | High — predictable IOPS | High — scalable and parallel |
| Cost | Included with instance | Medium | Highest (3x EBS per GB) |
| Use case | Temp buffers, cache, scratch | Databases, boot volumes | Shared files, multi-server |

**Decision logic — use this when reading any storage question:**

    Absolute highest IOPS + temporary data + can be recreated?
    -> Instance Store

    Persistent block storage + single instance or database?
    -> EBS (gp3 by default, io1/io2 for very high IOPS, st1 for big data throughput)

    Shared file access + multiple EC2 instances + multiple AZs?
    -> EFS (Linux) or FSx for Windows (Windows)

    Multiple servers + consistent files + Load Balancer in front?
    -> EFS

    Boot volume + highest IOPS + must survive restarts?
    -> EBS io2

> 🔴 **Common Mistake:** The WordPress trap is one of the most tested patterns. Three web servers each with their own EBS volume means uploads saved to Server 1 are invisible to Server 2 and Server 3. The fix is always EFS — one shared file system mounted by all servers. If you see a question about inconsistent content across servers, the answer is EFS.

### Hands-on Lab — Mount EFS Across Two Instances

This lab demonstrates shared storage in action — writing a file from one instance and reading it instantly from another in a different AZ.

1. Go to EFS -> Create file system -> name `devops-network-efs` -> select your VPC -> Customize:
   * Performance mode: General Purpose
   * Throughput mode: Elastic
   * Click through -> Create
2. Note the EFS DNS name — looks like `fs-xxxxxxxx.efs.ap-south-1.amazonaws.com`
3. Launch Instance 1 in **ap-south-1a**, Ubuntu 22.04, t2.micro
4. Launch Instance 2 in **ap-south-1b**, same key pair
5. On **both** instances, install the NFS client and mount EFS:

```bash
## Install NFS client
sudo apt update -y && sudo apt install -y nfs-common

## Create mount point
sudo mkdir /efs

## Mount EFS (replace with your EFS DNS name)
sudo mount -t nfs4 -o nfsvers=4.1 fs-xxxxxxxx.efs.ap-south-1.amazonaws.com:/ /efs

## Verify the mount
df -h | grep efs
```

6. On Instance 1 (ap-south-1a), write a file:

```bash
## Write from Instance 1 in AZ-a
echo "Written from Mumbai AZ-a - $(date)" | sudo tee /efs/shared-test.txt
```

7. On Instance 2 (ap-south-1b), read it immediately:

```bash
## Read from Instance 2 in AZ-b — should appear instantly
cat /efs/shared-test.txt
```

**Expected result:** The file written on Instance 1 in ap-south-1a is immediately visible on Instance 2 in ap-south-1b. Both instances reading and writing the same EFS file system — this is exactly the shared storage behaviour that solves the WordPress multi-server problem.

8. Cleanup: unmount EFS on both instances, terminate both instances, delete the EFS file system

## AWS Load Balancers - ELB, ALB, NLB, GWLB

### Overview and What You Will Learn

A single EC2 instance can only handle so much traffic. When it crashes, every user gets an error. When traffic spikes, it buckles under pressure. Load Balancers and Auto Scaling Groups solve both problems — distributing traffic intelligently and adjusting capacity automatically. Together they are the foundation of every production AWS architecture.

By the end of this module you will understand:

* Why load balancers exist and what problem they actually solve
* The difference between ALB, NLB, and GWLB, and which one to use when
* How health checks work and what a good `/health` endpoint looks like
* How ALB routes traffic using path, hostname, query string, and headers
* Sticky sessions, cross-zone load balancing, SSL termination, and SNI
* Connection draining and why it matters during deployments
* How Auto Scaling Groups work with load balancers to scale automatically

### Why Load Balancers Exist

Your e-commerce app is running on a single EC2 instance. Big Billion Day sale arrives. Traffic spikes 10x. Your one server starts dropping requests, response times climb, and eventually it crashes. Every user sees a 502 error. Sales stop.

Even on a normal day — what happens when that EC2 instance needs a restart for a security patch? Every user gets an outage.

A load balancer is a server that sits in front of your application servers and forwards incoming requests to them. Users never talk to your EC2 instances directly. They talk to the load balancer, and the load balancer decides which backend server handles each request.

![Load Balancer Overview](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774726803/uploads/b0hyajb4brvf6f1vn8kg.png)

What a load balancer gives you:

* **Traffic distribution** — no single server gets overwhelmed
* **Single DNS entry point** — one address like `myapp.com` regardless of how many servers run behind it
* **Health checking** — LB continuously checks each server. If one fails, traffic stops going to it automatically with no manual intervention needed
* **SSL termination** — HTTPS is handled at the LB. Your EC2 instances only deal with plain HTTP internally
* **High availability** — runs across multiple AZs. If one AZ fails, traffic routes to healthy AZs
* **Stickiness** — same user can always be routed to the same backend server
* **Separation of public and private** — your EC2 instances stay private. Only the LB is public-facing

**Why use AWS ELB instead of running your own nginx or HAProxy**

You could self-manage a load balancer on EC2. The problem is you now own that server — patches, scaling, certificates, availability. AWS ELB is fully managed. AWS guarantees availability, handles upgrades, and integrates natively with EC2, Auto Scaling Groups, ECS, ACM, CloudWatch, Route 53, WAF, and Global Accelerator. The operational savings far outweigh the hourly cost difference.

AWS has 4 load balancer types:

    ALB  — Application Load Balancer  (v2, 2016)  Layer 7 — HTTP/HTTPS
           Smart routing. Best for web apps, microservices, containers.

    NLB  — Network Load Balancer      (v2, 2017)  Layer 4 — TCP/UDP
           Extreme performance. Static IP. Non-HTTP traffic.

    GWLB — Gateway Load Balancer      (2020)      Layer 3 — IP Packets
           Security appliances. Firewalls, IDS/IPS inspection.

    CLB  — Classic Load Balancer      (v1, 2009)  Layer 4 + 7
           Deprecated. Do not use for new workloads.

Load balancers can be **external** (public-facing, internet accessible) or **internal** (private, VPC-only for service-to-service communication).

**External vs Internal load balancers**

An external LB sits at the edge of your infrastructure and handles traffic coming in from the internet. An internal LB lives entirely inside your VPC and is never reachable from outside — it handles traffic between your own services.

    External LB (internet-facing):
      Internet users -> External ALB -> Web / API servers
      Use when: serving traffic from the public internet

    Internal LB (private):
      Web servers -> Internal ALB -> Backend microservices
      App servers -> Internal ALB -> Database layer
      Use when: routing traffic between internal services only

A typical production setup uses both. The external LB receives user requests and forwards them to your web tier. Your web tier then calls backend services through an internal LB. Backend services never get exposed to the internet at any point.

### Health Checks and Security Groups

**How the LB knows who is alive**

You have 3 EC2 instances behind your load balancer. One has a memory leak — still running but returning 500 errors to every user. The LB keeps sending traffic to it because the server is technically "up." Health checks solve this.

![Health Check Flow](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774726858/uploads/mqbzhojkpim0r6jnyxe0.png)

The LB checks every backend instance on a schedule using a protocol, port, and path you configure:

    LB checks every instance every 30 seconds:
      Protocol : HTTP
      Port     : 4567
      Path     : /health

      200 OK       -> instance is healthy -> keep sending traffic
      Non-200      -> instance is unhealthy -> stop sending after 3 failures
      Recovers     -> 200 OK again -> instance added back automatically

Your application must expose a `/health` endpoint that checks what it actually depends on:

```bash
## Good /health endpoint logic:
## Can I connect to the database?  -> Yes
## Can I connect to Redis?         -> Yes
## Is disk usage below 95%?        -> Yes
## Return: 200 OK

## Any check fails -> return 503
## LB sees non-200 -> removes instance from rotation automatically
```

**The correct security group setup**

Most people leave EC2 ports open to the internet AND put a load balancer in front. This defeats the purpose. An attacker can bypass the LB and hit EC2 directly. The correct setup:

    Internet
      -> port 80/443 from 0.0.0.0/0
    Load Balancer Security Group
      -> port 80 ONLY from Load Balancer Security Group ID
    EC2 Security Group
      -> EC2 Instance

    Internet -> EC2 directly  -> BLOCKED
    Internet -> LB -> EC2     -> ALLOWED

| Security Group | Rule | Source |
|----------------|------|--------|
| LB SG | Allow 80, 443 | 0.0.0.0/0 (anywhere) |
| EC2 SG | Allow 80 | LB Security Group ID only |

The source for EC2's inbound rule is the LB's Security Group ID, not an IP address. Only traffic arriving from the LB gets through, regardless of the IP it came from.

> 📌 **Remember:** EC2 SG allowing only from LB SG is the most secure setup. EC2 should never be directly reachable from the internet when a load balancer is in front of it.

### Application Load Balancer - Layer 7

ALB operates at Layer 7. It reads and understands your HTTP request — the URL path, hostname, query string, and headers — and makes intelligent routing decisions based on what it sees. This is what makes ALB the right choice for microservices.

    One ALB, multiple services:

    myapp.com/users   -> Target Group: User Service   (3 EC2 instances)
    myapp.com/orders  -> Target Group: Order Service  (2 EC2 instances)
    myapp.com/search  -> Target Group: Search Service (1 Lambda function)

    Without ALB: 3 separate load balancers = 3x the cost
    With ALB   : 1 LB, path-based routing, fraction of the cost

ALB supports HTTP/2, WebSocket, and HTTP-to-HTTPS redirects natively. No code changes needed.

**4 routing rules:**

1. **Path-based routing** — route based on URL path

![Path-based routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774729262/uploads/lkohhe007e4wa77mrju7.png)

    myapp.com/users   -> User Service
    myapp.com/posts   -> Post Service
    myapp.com/admin   -> Admin Service
    myapp.com/*       -> Default catch-all

2. **Hostname-based routing** — route based on domain or subdomain

    one.example.com    -> Target Group 1
    other.example.com  -> Target Group 2
    admin.example.com  -> Admin Target Group

3. **Query string routing** — route based on URL parameters

![Query string routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774729229/uploads/xtcst16rr1uz2ncffwvh.png)

    example.com/app?Platform=Mobile   -> Mobile Target Group (EC2 on AWS)
    example.com/app?Platform=Desktop  -> Desktop Target Group (On-premises)

4. **HTTP header routing** — route based on request headers

    User-Agent: Mobile-App  -> Mobile backend
    User-Agent: Web-Browser -> Web backend

**ALB Target Groups — where traffic goes**

A Target Group is a collection of destinations. ALB routes to a target group, which then distributes among its members. Health checks are configured at the Target Group level, not the LB level. Each Target Group can have different health check settings.

| Target Type | Description |
|-------------|-------------|
| EC2 Instances | Standard servers, can be managed by an Auto Scaling Group |
| ECS Tasks | Containers managed by ECS with dynamic port mapping |
| Lambda Functions | ALB converts HTTP request to JSON event for Lambda |
| IP Addresses | Private IPs only — useful for on-premises servers via VPN/Direct Connect |

**Dynamic port mapping for containers**

When you run multiple containers on the same EC2 host, each container gets assigned a random port at launch time. Without dynamic port mapping you would have to manually track which container landed on which port, which is impossible at scale.

ALB handles this automatically. When a new ECS task starts, it registers itself with the ALB Target Group along with whatever port it got assigned. ALB updates its routing table and starts sending traffic to that exact port. When the container stops, ALB removes it. You never touch port configuration manually.

    One EC2 host running 3 containers:
      Container A -> assigned port 32768 -> registered with ALB TG
      Container B -> assigned port 32769 -> registered with ALB TG
      Container C -> assigned port 32770 -> registered with ALB TG

    ALB routes to each container on its correct port automatically.
    Container restarts on a new port -> ALB updates immediately.

**ALB important details**

Fixed hostname — ALB gives you a DNS name like `XXX.region.elb.amazonaws.com`. Point your Route 53 CNAME or Alias record to this. ALB does not give you a static IP.

Client IP — When ALB forwards a request to EC2, the instance sees the ALB's IP, not the real user IP. The actual client IP is in the `X-Forwarded-For` header:

    Client IP: 12.34.56.78
      -> ALB adds headers:
         X-Forwarded-For:   12.34.56.78  (original client IP)
         X-Forwarded-Port:  443          (original port)
         X-Forwarded-Proto: https        (original protocol)
      -> EC2 reads X-Forwarded-For to get the real client IP

> 📌 **Remember:** If your application logs IP addresses for analytics, fraud detection, or rate limiting — it must read `X-Forwarded-For`, not the connection source IP. The source IP will always be the ALB's private IP. NLB does not have this problem — it passes the real client IP through directly.

### NLB and GWLB - Layer 4 and Layer 3

**Network Load Balancer — Layer 4**

A gaming company runs servers communicating over TCP, not HTTP. They need 5 million concurrent connections with sub-millisecond latency. Their enterprise clients must whitelist specific IP addresses in their firewalls. ALB cannot solve either problem — it is too slow at Layer 7, and its IP changes unpredictably.

NLB operates at Layer 4. It forwards TCP and UDP packets directly to targets without reading HTTP content at all.

![NLB Overview](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774729608/uploads/feok0w256sywpcyvkulo.png)

This makes NLB capable of:

* Handling **millions of requests per second**
* Ultra-low latency — approximately **100 microseconds** (ALB is ~1ms or more)
* **One static IP per Availability Zone** — Elastic IPs can be assigned
* Supporting TCP, UDP, and TLS protocols

    Use NLB when:
      -> You need a static predictable IP (client firewall whitelisting)
      -> Traffic is TCP or UDP, not HTTP
      -> Extreme throughput required (millions req/sec)
      -> Ultra-low latency is critical (gaming, financial trading, IoT)
      -> You need NLB in front of ALB (static IP + smart HTTP routing combined)

    Use ALB instead when:
      -> Web apps with HTTP/HTTPS
      -> Path or hostname-based routing needed
      -> Microservices or container workloads

NLB Target Groups:

| Target Type | Notes |
|-------------|-------|
| EC2 Instances | Standard servers |
| IP Addresses | Private IPs only — on-premises via VPN |
| ALB | Chain NLB -> ALB to get static IP + Layer 7 routing |

NLB health checks support TCP, HTTP, and HTTPS protocols.

NLB does NOT add `X-Forwarded-For` header. It operates below the HTTP layer. Your backend sees the actual client IP directly. NLB also does not use Security Groups by default — access control happens at the EC2 Security Group level.

**Gateway Load Balancer — Layer 3**

Your company processes financial transactions. Compliance requires all traffic to pass through a third-party network firewall and intrusion detection system before reaching your application. How do you make every packet flow through security appliances transparently without changing how users connect?

GWLB sits at the network layer (Layer 3 — IP packets). Every packet entering your network routes through GWLB, which sends it to a fleet of security appliances. If the packet passes inspection, GWLB forwards it. If malicious, the appliance drops it.

![GWLB Traffic Flow](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774729764/uploads/ihm05kqddkismoy7r84o.png)

    Traffic flow with GWLB:

    Internet users
      -> Route Table (configured to send all traffic to GWLB)
      -> Gateway Load Balancer (single entry/exit point for all traffic)
      -> Target Group: Security Appliances (3rd party firewall fleet)
         -> Safe traffic      -> forwarded to your application
         -> Malicious traffic -> dropped by appliance

This is transparent — the user connection appears unbroken. They do not know their traffic is being inspected.

GWLB uses the **GENEVE protocol on port 6081** to encapsulate traffic between itself and the appliance fleet. Target groups contain EC2 instances or private IP addresses running the security software.

**LB type comparison:**

| Feature | ALB | NLB | GWLB | CLB |
|---------|-----|-----|------|-----|
| Layer | 7 (HTTP) | 4 (TCP/UDP) | 3 (IP) | 4 + 7 |
| Protocol | HTTP, HTTPS, gRPC | TCP, UDP, TLS | IP packets (GENEVE) | TCP, HTTP |
| Static IP | No | Yes (per AZ) | No | No |
| Smart routing | Yes (path, host, query) | No | No | No |
| Use case | Web apps, microservices | Gaming, IoT, trading | Firewalls, IDS/IPS | Legacy only |
| Status | Current | Current | Current | Deprecated |

### Advanced Features

**Sticky Sessions (Session Affinity)**

A user adds items to their cart. The cart is stored in memory on EC2 Instance A, not in a database. The next request goes to Instance B — the cart is gone. Stickiness ensures the same user always routes to the same EC2 instance via a cookie.

    User 1 (first visit)  -> LB assigns -> EC2 Instance A -> cookie set
    User 1 (next visit)   -> LB reads cookie -> EC2 Instance A (always same)

    User 2 (first visit)  -> LB assigns -> EC2 Instance B -> cookie set
    User 2 (next visit)   -> LB reads cookie -> EC2 Instance B (always same)

Stickiness works for CLB, ALB, and NLB. Three cookie types:

* **Custom cookie** — generated by your application. Can include custom attributes. Do not use reserved names: `AWSALB`, `AWSALBAPP`, `AWSALBTG`
* **Application cookie** — generated by ALB itself. Cookie name: `AWSALBAPP`
* **Duration-based cookie** — generated by the LB. ALB name: `AWSALB`, CLB name: `AWSELB`. You set the expiration time (minutes to 7 days)

> 🔴 **Common Mistake:** Stickiness causes uneven load distribution. If one instance attracts most sticky users, you lose the benefit of load balancing. The better architecture is to store session data externally — Redis on ElastiCache or DynamoDB — so any instance can serve any user and stickiness is not needed at all.

**Cross-Zone Load Balancing**

Without cross-zone load balancing, each LB node only distributes traffic to instances in its own AZ. If you have 2 instances in AZ-A and 8 instances in AZ-B, the 2 instances in AZ-A each handle 25% of total traffic while the 8 instances in AZ-B each handle only 6.25%. Uneven and wasteful.

With cross-zone load balancing, each LB node distributes traffic evenly across all registered instances in all AZs regardless of which AZ they are in.

![Cross-Zone Load Balancing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730159/uploads/aiz0kagesgbawufqu050.png)

| LB Type | Cross-Zone Default | Inter-AZ Data Cost |
|---------|-------------------|-------------------|
| ALB | Always ON (can disable at TG level) | No charge |
| NLB | OFF by default | Charged if enabled |
| GWLB | OFF by default | Charged if enabled |
| CLB | OFF by default | No charge if enabled |

> 📌 **Remember:** ALB cross-zone is always on and free. NLB and GWLB charge for inter-AZ data transfer when cross-zone is enabled — worth it for even distribution, but know the cost exists.

**SSL/TLS Termination**

Your app runs on HTTP. Every request between users and servers is unencrypted — passwords, tokens, personal data all in plain text. Managing SSL certificates on every EC2 instance means installing, renewing, and rotating on each server manually.

SSL termination at the LB solves this. Users connect over HTTPS. The LB decrypts and forwards plain HTTP to EC2 instances within your private VPC — which is safe.

![SSL Termination](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730241/uploads/ckk3pehoaktuhgwjkmoz.png)

    User
      -> HTTPS (encrypted, public internet)
    Load Balancer (SSL termination — decrypts here)
      -> HTTP (unencrypted, private VPC network)
    EC2 Instance

The LB uses an X.509 certificate. Manage certificates via:

* **AWS Certificate Manager (ACM)** — free, auto-renews, deeply integrated with ALB and NLB. Best choice for most cases.
* **Upload your own certificate** — if you have certs from a third-party CA like Comodo, DigiCert, GoDaddy, or Let's Encrypt

**SNI — Server Name Indication**

One ALB serving three domains — `shop.example.com`, `api.example.com`, `admin.example.com`. Each needs its own SSL certificate. How does the LB know which certificate to present?

SNI is a TLS extension where the client tells the server which hostname it is connecting to at the start of the TLS handshake — before any HTTP. The LB reads this and picks the correct certificate.

![SNI Diagram](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730375/uploads/obnfqnplatct0im2xoe8.png)

    User connects to ALB:
      TLS handshake begins
      Client says: "I am connecting to shop.example.com"
      ALB reads SNI hostname
      ALB selects: shop.example.com certificate
      TLS established with correct certificate

SNI works on ALB and NLB only. CLB does not support SNI — you need one CLB per domain with the old generation.

| LB Type | SSL Certificate Support |
|---------|------------------------|
| CLB (v1) | One SSL cert only. Multiple domains = multiple CLBs |
| ALB (v2) | Multiple SSL certs via SNI. Multiple domains = one ALB |
| NLB (v2) | Multiple SSL certs via SNI. Multiple domains = one NLB |

**Connection Draining**

You are deploying a new version of your app. You deregister an EC2 instance to stop new traffic. But that instance is currently handling 200 in-flight requests — users mid-checkout, file uploads, long API calls. Terminating immediately drops all 200 requests.

Connection Draining (called **Deregistration Delay** in ALB and NLB) tells the LB to stop sending new requests to the instance being removed while allowing existing in-flight requests to complete.

![Connection Draining](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730520/uploads/xwevedsmxaedmvdp4bkn.png)

    You deregister EC2 Instance B:

    New requests  -> Instance A and C only (B excluded immediately)

    Existing requests on Instance B:
      -> Still being processed
      -> LB waits up to 300 seconds (default)
      -> Requests complete -> instance safely terminated

    After drain period:
      -> Instance B has zero active connections
      -> Safe to stop or terminate

Configurable from 1 to 3600 seconds. Default is 300 seconds.

* Set low (10-30 seconds) for short-lived REST APIs
* Set higher (300+ seconds) for long operations like file uploads or video processing
* Set to 0 to disable — instance removed immediately, in-flight requests fail

> 📌 **Remember:** The feature is called "Connection Draining" for CLB and "Deregistration Delay" for ALB and NLB. Same behaviour, different name — a very common confusion point.

### Auto Scaling Group with Load Balancers

Your load balancer distributes traffic perfectly across 3 EC2 instances. Then 10,000 more users arrive for a product launch. All 3 instances are maxed out. Manually launching more instances and registering them with the LB takes too long. By the time you finish, the spike is already causing errors.

An Auto Scaling Group (ASG) automatically adds and removes EC2 instances based on your rules — and automatically registers and deregisters them with your load balancer.

![Auto Scaling Group](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730560/uploads/pusyvexbzagv5ohims7g.png)

    Your app traffic over a day:

    9 AM  traffic spikes -> ASG adds 4 instances -> LB registers them -> traffic distributed
    2 PM  traffic normal -> ASG removes 3 instances -> LB deregisters -> lower cost
    3 AM  traffic low    -> ASG at minimum -> 2 instances running only

**ASG core configuration:**

    Launch Template — what to launch:
      AMI ID         -> which image to boot from
      Instance type  -> t3.medium, m5.large etc
      Security groups -> firewall rules
      Key pair       -> SSH access
      User Data      -> bootstrap script (install app, start services)

    Scaling Boundaries — how many to run:
      Minimum capacity :  2  -> always have at least 2 (for high availability)
      Desired capacity :  4  -> target in normal conditions
      Maximum capacity : 10  -> never exceed this (cost protection)

**How ASG and LB work together**

When ASG launches a new instance, it automatically registers it with the attached LB Target Group. The instance only starts receiving traffic once its health check passes. When ASG terminates an instance, it first deregisters it from the LB (connection draining applies), then terminates it. No requests are dropped.

    ASG scales out (adds instance):
      New EC2 launches
      -> Registered with LB Target Group automatically
      -> LB health check starts
      -> After 2 healthy responses -> LB sends traffic

    ASG scales in (removes instance):
      -> LB deregisters instance (connection draining)
      -> In-flight requests complete
      -> Instance terminates cleanly

**Scaling policies:**

![Scaling Policies](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730796/uploads/hossqvkkdkjsor7sw6ot.png)

1. **Target Tracking** — simplest, recommended for most cases

    "Keep average CPU at 50%"
    CPU < 50% -> ASG removes instances
    CPU > 50% -> ASG adds instances
    Adjusts automatically to maintain the target

2. **Step Scaling** — tiered responses based on alarms

    CloudWatch alarm: CPU > 70% -> add 2 instances
    CloudWatch alarm: CPU > 90% -> add 5 instances
    CloudWatch alarm: CPU < 30% -> remove 1 instance

3. **Scheduled Scaling** — time-based, for predictable traffic

    Every weekday 8 AM  -> set desired = 10 (before business hours)
    Every weekday 8 PM  -> set desired = 2  (after hours)
    Diwali sale date    -> set minimum = 20 (prepared for known spike)

4. **Predictive Scaling** — AWS analyzes historical traffic patterns and pre-scales before traffic arrives. Good for recurring daily or weekly patterns.

> 📌 **Remember:** ASG itself is free. You only pay for the EC2 instances it creates. The ASG service has no additional charge.

### Hands-on Practice — ALB with Two Target Instances

This lab builds a working ALB that distributes traffic between two EC2 instances across two Availability Zones.

1. Launch Instance 1 in `ap-south-1a`, Ubuntu 22.04, t2.micro. In User Data:

```bash
#!/bin/bash
apt update -y
apt install -y nginx
echo "<h1>Server 1 - ap-south-1a</h1>" > /var/www/html/index.html
systemctl start nginx && systemctl enable nginx
```

2. Launch Instance 2 in `ap-south-1b`, same setup. Change the User Data to say `Server 2 - ap-south-1b`

3. Create a Security Group for the Load Balancer first — allow HTTP port 80 from `0.0.0.0/0`

4. Create a Security Group for both EC2 instances — allow HTTP port 80 from the LB Security Group ID only (not from the internet)

5. Go to EC2 -> Load Balancers -> Create Load Balancer -> Application Load Balancer

6. Configure the ALB:

```bash
## Name   : devops-network-alb
## Scheme : Internet-facing
## VPC    : your default VPC
## Subnets: ap-south-1a and ap-south-1b (select both)
```

7. Attach the LB Security Group you created in step 3

8. Under Listeners, create a Target Group:

```bash
## Type          : Instances
## Name          : devops-network-tg
## Protocol      : HTTP
## Port          : 80
## Health check  : / (root path)
```

9. Register both EC2 instances in the Target Group -> Create Target Group -> Create ALB

10. Wait 2-3 minutes for ALB state to show `active`

11. Copy the ALB DNS name and test distribution:

```bash
## Hit the ALB DNS repeatedly and watch it alternate between servers
curl http://<ALB-DNS-NAME>
curl http://<ALB-DNS-NAME>
curl http://<ALB-DNS-NAME>
```

Expected result: Responses alternate between `Server 1 - ap-south-1a` and `Server 2 - ap-south-1b`. Traffic is distributed between both instances.

12. Test health check behaviour: stop one EC2 instance and wait 30 seconds. Hit the ALB DNS again — all traffic now routes to the single healthy instance automatically. Start the stopped instance again and within 30 seconds it rejoins rotation.

13. Cleanup when done:

```bash
## Delete in this order to avoid dependency errors:
## 1. Delete the ALB
## 2. Delete the Target Group
## 3. Terminate both EC2 instances
## 4. Delete the Security Groups
```

**Command reference for managing LBs via CLI:**

| Task | Command |
|------|---------|
| List all load balancers | `aws elbv2 describe-load-balancers` |
| List target groups | `aws elbv2 describe-target-groups` |
| Check target health | `aws elbv2 describe-target-health --target-group-arn <ARN>` |
| Register instance with TG | `aws elbv2 register-targets --target-group-arn <ARN> --targets Id=<i-xxx>` |
| Deregister instance from TG | `aws elbv2 deregister-targets --target-group-arn <ARN> --targets Id=<i-xxx>` |
| List ASG details | `aws autoscaling describe-auto-scaling-groups` |
| Set desired capacity | `aws autoscaling set-desired-capacity --auto-scaling-group-name <name> --desired-capacity 5` |
| Describe scaling policies | `aws autoscaling describe-policies --auto-scaling-group-name <name>` |

## AWS Auto Scaling Groups

### Overview and What You Will Learn

Running a fixed number of EC2 instances is a gamble. Too few and a traffic spike takes your app down. Too many and you waste money every hour traffic is low. Auto Scaling Groups solve this by automatically adjusting your fleet size based on real demand, replacing unhealthy instances without any human intervention, and integrating tightly with load balancers so new instances start receiving traffic the moment they are ready.

By the end of this module you will understand:

* What an ASG is and the exact problem it solves
* The three numbers that define every ASG and what they mean
* How Launch Templates work and why a good AMI matters
* How CloudWatch alarms drive scaling decisions
* All four scaling policies and when to use each one
* What cooldowns are and how to reduce them
* How ASG self-heals your infrastructure automatically

### What is an Auto Scaling Group and Why Does It Exist

You run a news website. On a normal Tuesday, 3 EC2 instances handle your traffic comfortably. Then a major story breaks — traffic jumps 8x in 10 minutes. Your 3 instances are maxed out. Response times climb. Users see errors. By the time your on-call engineer wakes up, opens the console, launches new instances, and registers them with the load balancer, the traffic spike is already over and you have lost users and revenue.

The opposite problem also exists. At 3 AM, your 3 instances are sitting at 2% CPU, doing almost nothing — but you are still paying for all 3.

    Without ASG:
      Traffic spike  -> overloaded -> manual intervention -> too slow -> errors
      Traffic drops  -> idle servers -> money wasted -> no action taken

    With ASG:
      Traffic spike  -> ASG detects -> launches instances automatically -> problem solved
      Traffic drops  -> ASG detects -> removes instances automatically -> cost saved

An Auto Scaling Group manages a fleet of EC2 instances and automatically adjusts the size of that fleet based on rules you define:

* **Scale out** — add EC2 instances when load increases
* **Scale in** — remove EC2 instances when load decreases
* **Maintain minimum** — always keep at least N instances running for availability
* **Enforce maximum** — never exceed N instances (protects your bill)
* **Self-heal** — if an instance becomes unhealthy, ASG terminates it and launches a fresh replacement
* **LB integration** — new instances are automatically registered with your Load Balancer Target Group, terminated instances are deregistered cleanly

ASG itself is **free**. You only pay for the EC2 instances it creates.

### The Three Numbers — Min, Desired, Max

Every ASG is controlled by three capacity values. Understanding these three numbers is the foundation of everything else.

![ASG Min Desired Max](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730910/uploads/vmrnp2tz94uabsymriit.png)

    Minimum : 2  -> ASG will NEVER go below this. Always at least 2 running.
                   Ensures you are never completely down. High availability floor.

    Desired  : 4  -> ASG tries to maintain this count at all times.
                   If an instance dies, ASG launches a replacement to get back to 4.
                   Scaling policies change this number up or down.

    Maximum  : 10 -> ASG will NEVER exceed this. Cost protection ceiling.
                   Even during the biggest traffic spike, never more than 10 instances.

When a scaling event happens, ASG changes the desired capacity first, then adds or removes instances to match it. Minimum and maximum are the hard boundaries that desired can never cross.

> 📌 **Remember:** Always set minimum to at least 2 and spread across multiple AZs. A minimum of 1 means a single AZ failure can take your entire application offline.

### ASG with Load Balancer — How They Work Together

In production, ASG and Load Balancer work as a team. The LB handles traffic distribution and health checking. ASG handles instance count and automatic replacement.

![ASG with Load Balancer](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774731237/uploads/swwtizdrwlcqnogvwz0l.png)

When ASG launches a new instance, it automatically registers it with the attached LB Target Group. The instance only starts receiving traffic once its health check passes — typically after 2 consecutive healthy responses. When ASG terminates an instance (scale-in or unhealthy), it first deregisters it from the LB (connection draining applies), then terminates it. No in-flight requests are dropped.

    ASG scales out (adds instance):
      New EC2 launches from Launch Template
      -> Registered with LB Target Group automatically
      -> LB health check starts running
      -> After 2 healthy responses -> LB sends traffic to it

    ASG scales in (removes instance):
      -> LB deregisters the instance
      -> Connection draining runs (in-flight requests complete)
      -> Instance terminates cleanly

The LB also checks instance health using the `/health` endpoint. If an instance fails health checks, the LB reports it as unhealthy to ASG. ASG then terminates the bad instance and launches a fresh one from the Launch Template automatically. This is self-healing infrastructure — your app recovers from failures on its own, 24/7, with no human needed.

### Launch Template — What ASG Launches

When ASG needs to add a new instance, it needs to know exactly what to launch. You define this in a **Launch Template** — a saved EC2 configuration that ASG follows every time it creates a new instance. Think of it as a recipe.

    Launch Template contains:
      AMI ID           -> which machine image to use
      Instance Type    -> t3.medium, m5.large etc
      EC2 User Data    -> bootstrap script (install app, start services)
      EBS Volumes      -> how many, what size, what type
      Security Groups  -> which firewall rules apply
      SSH Key Pair     -> for SSH access to new instances
      IAM Role         -> what AWS services the instance can access
      Network/Subnets  -> which VPC and subnets to launch in
      Load Balancer    -> which Target Group to register with

> 📌 **Remember:** Launch Configurations are the older version of Launch Templates and are deprecated. Always use Launch Templates for new workloads.

**Why a good AMI matters for ASG**

If your Launch Template uses a base AMI (plain Amazon Linux 2) and a User Data script that installs your app, every new instance takes 5-10 minutes to be ready. During that time it cannot serve traffic.

Better approach: bake your app into a custom AMI — pre-install everything. When ASG launches from your custom AMI, the instance is ready in under 2 minutes. This also shortens the cooldown period (covered below), so ASG can react faster and more precisely to traffic changes.

    Base AMI + User Data script:
      Instance boots -> runs install script (5-8 min) -> app starts -> health check passes
      Total time to serve traffic: 8-10 minutes

    Custom AMI with app pre-baked:
      Instance boots -> app already installed -> starts in seconds -> health check passes
      Total time to serve traffic: 60-90 seconds

### CloudWatch Alarms — How ASG Knows When to Scale

ASG does not watch your traffic itself. It relies on **CloudWatch alarms** to signal when something needs to change. A CloudWatch alarm monitors a metric and fires when that metric crosses a threshold you define. You attach scaling policies to those alarms.

![CloudWatch Alarms driving ASG](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774731469/uploads/wzz8gncw3p2uvxgtll63.png)

    CloudWatch monitors: Average CPU across all instances in the ASG

    CPU crosses 70% for 2 minutes
      -> CloudWatch alarm triggers
      -> ASG scale-out policy fires: add 2 instances
      -> CPU drops (more instances sharing the load)

    CPU drops below 30% for 5 minutes
      -> CloudWatch alarm triggers scale-in policy: remove 1 instance

**Good metrics to scale on:**

| Metric | What it measures | Use when |
|--------|-----------------|----------|
| CPUUtilization | Average CPU across all instances | App is CPU-bound (most common) |
| RequestCountPerTarget | Number of requests hitting each EC2 | Web apps — keep per-server load stable |
| Average Network In/Out | Network traffic volume | App is network-bound or data-heavy |
| Custom metric | Anything you publish to CloudWatch | Queue depth, active users, order rate |

`RequestCountPerTarget` is particularly useful with ALB. You say "keep it at 1000 requests per instance" and ASG adds or removes instances to maintain that number. Much more meaningful than raw CPU for web workloads.

Custom metrics are powerful for queue-based systems. If your app processes an SQS queue, scale based on queue depth — 10,000 messages means scale out, empty queue means scale in. CPU tells you nothing useful in that case.

### Scaling Policies — How ASG Decides What to Do

**1. Target Tracking Scaling — start here for most workloads**

The simplest policy. You tell ASG to keep a metric at a target value. ASG figures out how many instances are needed to achieve and maintain that target.

    Policy: "Keep average CPU at 40%"

    Current state: CPU at 75% with 4 instances
      -> ASG calculates instances needed to bring average to 40%
      -> ASG adds instances until CPU settles near 40%

    Current state: CPU at 15% with 8 instances
      -> ASG calculates it can remove instances and still stay near 40%
      -> ASG removes instances until CPU settles near 40%

Set it up once. ASG handles everything from that point. No alarm configuration needed — Target Tracking creates and manages the CloudWatch alarms for you automatically.

**2. Step Scaling — when you need proportional responses**

You define specific rules for specific alarm thresholds. More control than Target Tracking. Useful when a small spike and a massive spike need very different responses.

    CloudWatch alarm: CPU > 70% -> add 2 instances
    CloudWatch alarm: CPU > 90% -> add 5 instances  (bigger spike, bigger response)
    CloudWatch alarm: CPU < 30% -> remove 1 instance

A CPU spike from 71% to 91% is very different from a spike to 72%. Step Scaling lets you respond proportionally to the severity of the situation.

**3. Scheduled Scaling — for predictable traffic patterns**

You know your traffic patterns in advance — schedule scaling actions before they are needed. Proactive instead of reactive.

    Every weekday at 8:00 AM  -> set desired = 10 (before business hours)
    Every weekday at 8:00 PM  -> set desired = 2  (after business hours)
    Diwali sale, October 20   -> set minimum = 20 (prepared for known spike)
    Post-sale, October 22     -> set minimum = 2  (return to normal)

**4. Predictive Scaling — scale before traffic arrives**

ASG analyzes your historical traffic data, generates a forecast, and schedules scaling actions automatically before traffic arrives.

![Predictive Scaling](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774730796/uploads/hossqvkkdkjsor7sw6ot.png)

    Historical data shows: traffic always spikes at 9 AM on weekdays

    Without predictive scaling:
      Spike arrives at 9 AM -> alarm fires -> scaling takes 2-3 min -> users experience lag

    With predictive scaling:
      ASG sees it coming -> adds instances at 8:45 AM -> spike arrives -> no lag

Good for recurring patterns. Best combined with Target Tracking — Predictive handles known patterns, Target Tracking handles unexpected spikes.

### Scaling Cooldowns

After a scaling activity, ASG enters a **cooldown period** (default 300 seconds). During the cooldown, ASG will not launch or terminate additional instances. This gives new instances time to boot, start the app, and pass health checks before ASG looks at metrics again.

Without a cooldown, ASG would keep adding instances every minute during boot time because metrics are still high — you would end up with far more instances than needed.

    Scaling action fires: ASG adds 3 instances
      -> Cooldown starts (300 seconds)
      -> During cooldown: metrics still high (new instances still booting)
      -> ASG does NOT act during cooldown
      -> Cooldown ends: new instances running, metrics stabilize
      -> ASG re-evaluates: CPU now at 42% -> no further scaling needed

**How to reduce the cooldown period**

Use a pre-baked custom AMI. If instances start in 90 seconds instead of 8 minutes, you can set a 90-second cooldown instead of 300 seconds. ASG reacts faster, scales more precisely, and avoids over-provisioning during spikes.

> 💡 **Tip:** Image prompt — "Flat flowchart diagram. Box labeled 'Scaling Action Occurs'. Arrow down to diamond labeled 'Default Cooldown in Effect?'. Yes branch goes to box labeled 'Ignore Action'. No branch goes to box labeled 'Launch or Terminate Instance'. White background, AWS documentation style."

### ASG Self-Healing — Automatic Instance Replacement

A bad deployment goes out. One of your EC2 instances is now returning 500 errors to every request. It is running but broken. Without ASG, someone needs to notice, diagnose, terminate the bad instance, and launch a new one — potentially 20-30 minutes of degraded service.

With ASG and LB configured correctly, this resolves itself automatically:

    EC2 instance starts failing health checks (returns non-200 to /health)
      -> LB stops sending traffic to it
      -> After N consecutive failures, LB marks instance unhealthy
      -> ASG detects unhealthy instance
      -> ASG terminates it (connection draining applies first)
      -> ASG launches a fresh replacement from the Launch Template
      -> New instance passes health check
      -> LB adds it back to rotation

    Total time: 3-5 minutes. Zero human intervention.

This is why every production application should run inside an ASG — even if you only ever want exactly 3 instances and never plan to scale. The self-healing alone is worth it.

### Hands-on Practice — Create an ASG with Target Tracking

This lab creates an ASG that automatically scales based on CPU and self-heals unhealthy instances.

1. Create a Launch Template:

```bash
## EC2 -> Launch Templates -> Create Launch Template
## Name          : devops-network-lt
## AMI           : Ubuntu 22.04 LTS
## Instance type : t2.micro
## Key pair      : your existing key pair
## Security group: allow HTTP 80 from LB SG, SSH 22 from your IP
```

Under Advanced Details, paste this User Data:

```bash
#!/bin/bash
apt update -y
apt install -y nginx stress
echo "<h1>ASG Instance - $(hostname)</h1>" > /var/www/html/index.html
systemctl start nginx && systemctl enable nginx
```

2. Create the Auto Scaling Group:

```bash
## EC2 -> Auto Scaling Groups -> Create Auto Scaling Group
## Name                : devops-network-asg
## Launch Template     : devops-network-lt (select the one you just created)
## VPC                 : your default VPC
## Subnets             : select ap-south-1a AND ap-south-1b (both AZs)
```

3. Attach to a Load Balancer (from the LB module lab, or create a new ALB):

```bash
## Attach to existing load balancer -> select devops-network-tg
## Health check type: ELB (uses the LB health check, more accurate than EC2 check)
```

4. Set capacity:

```bash
## Minimum capacity : 2
## Desired capacity : 2
## Maximum capacity : 5
```

5. Add a scaling policy:

```bash
## Scaling policy type : Target tracking
## Metric type         : Average CPU utilization
## Target value        : 50
## Warm-up time        : 60 seconds
```

6. Create the ASG. Wait 2-3 minutes. Verify 2 instances launched and registered with the LB.

7. Test self-healing:

```bash
## Go to EC2 -> Instances -> find one of your ASG instances
## Actions -> Instance State -> Stop
## Wait 2-3 minutes
## ASG detects the missing instance and launches a replacement automatically
## Check Auto Scaling Groups -> Activity tab to see the event
```

8. Test scaling by generating CPU load on one of the instances:

```bash
## SSH into one of the ASG instances
ssh -i your-key.pem ubuntu@<instance-public-ip>

## Run stress to spike CPU
stress --cpu 4 --timeout 300

## Watch CloudWatch CPU metric climb above 50%
## After 2-3 minutes, ASG will launch additional instances automatically
## Check Auto Scaling Groups -> Activity tab to see scale-out event
```

9. Stop the stress command and watch ASG scale back in after the cooldown period.

10. Cleanup:

```bash
## Delete in this order:
## 1. Delete the Auto Scaling Group (this terminates all instances it manages)
## 2. Delete the Launch Template
## 3. Delete the ALB and Target Group if created fresh for this lab
```

**ASG CLI commands:**

| Task | Command |
|------|---------|
| List all ASGs | `aws autoscaling describe-auto-scaling-groups` |
| Set desired capacity | `aws autoscaling set-desired-capacity --auto-scaling-group-name <name> --desired-capacity 5` |
| List scaling policies | `aws autoscaling describe-policies --auto-scaling-group-name <name>` |
| View scaling activity | `aws autoscaling describe-scaling-activities --auto-scaling-group-name <name>` |
| Suspend scaling | `aws autoscaling suspend-processes --auto-scaling-group-name <name> --scaling-processes Launch` |
| Resume scaling | `aws autoscaling resume-processes --auto-scaling-group-name <name> --scaling-processes Launch` |
| Detach instance from ASG | `aws autoscaling detach-instances --instance-ids <i-xxx> --auto-scaling-group-name <name> --should-decrement-desired-capacity` |

## Amazon RDS, Aurora, and ElastiCache

### Overview and What You Will Learn

Every application needs to store data. You could run a database on an EC2 instance and manage everything yourself. Or you could use AWS managed database services and let AWS handle the infrastructure while you focus on your application. RDS, Aurora, and ElastiCache are the three core managed database services every AWS architect needs to understand deeply.

By the end of this module you will understand:

* Why RDS exists and what AWS manages for you
* Read Replicas vs Multi-AZ — what each solves and when to use both
* How Aurora differs from standard RDS and why it is significantly faster
* Aurora's cluster architecture — Writer Endpoint, Reader Endpoint, Custom Endpoints
* Aurora Serverless, Global Aurora, and Database Cloning
* RDS Proxy — why it matters for Lambda and serverless workloads
* ElastiCache — Redis vs Memcached, caching patterns, and real-world use cases
* Backup, security, and encryption for all three services

### What is RDS and Why Not Just Use a Database on EC2

Your team needs a PostgreSQL database. You install it on an EC2 instance. Now you own everything — patching the OS, configuring backups, building a standby instance, monitoring disk space, handling upgrades, rotating credentials. Your engineer spends more time babysitting the database than building features. Then at 3 AM the primary crashes. No standby. Data at risk.

RDS (Relational Database Service) is a **managed database service**. AWS handles the infrastructure. You manage the data and queries.

**What AWS manages for you:**

* Automated provisioning and OS patching
* Continuous backups with point-in-time restore (up to 35 days)
* Monitoring dashboards via CloudWatch
* Read Replicas for improved read performance
* Multi-AZ standby for disaster recovery
* Maintenance windows for upgrades
* Vertical and horizontal scaling
* Storage backed by EBS

**What you give up:** You cannot SSH into an RDS instance. You cannot access the underlying OS. AWS manages the machine — you manage the database and schema only.

**Supported engines:** PostgreSQL, MySQL, MariaDB, Oracle, Microsoft SQL Server, IBM DB2, and Aurora (AWS's own engine — covered below).

### RDS Storage Auto Scaling

A developer sets up RDS with 100 GB storage. Six months later the database hits 95 GB. The app starts throwing disk-full errors at 2 AM on a Saturday.

RDS Storage Auto Scaling solves this. It automatically increases storage when free space runs low — no downtime, no manual action required.

    RDS triggers auto-scale when ALL three are true:
      Free storage < 10% of allocated
      Low storage has lasted at least 5 minutes
      6 hours have passed since last modification

You set a **Maximum Storage Threshold** as a cost ceiling. RDS grows storage up to that limit automatically. Supports all RDS engines. Useful for any application with unpredictable or growing data volume.

### Read Replicas — Scaling Read Traffic

Your production app is read-heavy. 90% of queries are SELECTs. Your single RDS instance handles the app reads and a heavy analytics workload from the business team simultaneously — sitting at 80% CPU all day.

A Read Replica is an **asynchronous copy** of your primary RDS database. It receives all writes from the master and replicates them. You point read traffic to replicas, freeing the master to handle writes cleanly.

![Read Replicas for read scalability](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774731782/uploads/mrmcphhbqjbzge3axhta.png)

**Key facts:**

* Up to **15 Read Replicas** per RDS instance
* Replicas can be in the same AZ, a different AZ, or a different Region
* Replication is **ASYNC** — replicas are eventually consistent. There is a small lag
* Read Replicas handle **SELECT only** — no INSERT, UPDATE, or DELETE
* Your application must be updated to route reads to the replica endpoint and writes to the master endpoint
* A Read Replica can be **promoted to its own standalone database** — useful for migrations or DR

**Practical use case:**

    Production App  -> writes to Master, reads from Replica 1
    Reporting Team  -> runs heavy analytics on Replica 2

    Result:
      Production app is completely unaffected by reporting queries
      Master handles only writes — stays fast
      Reporting team has an isolated copy to hammer without impacting anyone

**Network cost for Read Replicas:**

![Read Replica Network Cost](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774731910/uploads/pdma8hqzt7gmmiewpaac.png)

* Same region replicas (even across different AZs) — **no data transfer cost**
* Cross-region replicas — **you pay for cross-region data transfer**

### RDS Multi-AZ — Disaster Recovery

Your RDS instance is in `ap-south-1a`. That AZ has a hardware failure. Your primary goes down. Your app is down. Manually restoring from backup takes 30-60 minutes. Revenue lost.

Multi-AZ keeps a **standby replica in a different AZ**, synchronously updated in real time. If the primary fails, AWS automatically fails over to the standby — no manual intervention, no data loss, same DNS endpoint.

![RDS Multi-AZ](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732051/uploads/baetq6lylhygjchsqbh3.png)

**Critical distinction — Multi-AZ is NOT for scaling:**

The standby instance does not serve any read or write traffic during normal operation. It only exists to take over during a failure. It is purely for availability.

    Read Replicas -> scale read performance (ASYNC, up to 15 replicas)
    Multi-AZ      -> disaster recovery and high availability (SYNC, standby only)

Use both together for a production setup that has both read scaling and automatic failover.

**Upgrading single-AZ to Multi-AZ — zero downtime:**

![Single AZ to Multi-AZ](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732102/uploads/g84yq0d0gnf5yvwyujuv.png)

    1. AWS takes a snapshot of your existing database
    2. Creates a standby from that snapshot in a different AZ
    3. Enables synchronous replication between primary and standby
    4. Done — no application changes needed, no downtime

### RDS Custom — When You Need OS Access

![RDS Custom](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732173/uploads/ajuosmqmgqbzqjrjycpb.png)

Standard RDS does not let you access the underlying OS. RDS Custom is a special mode available only for **Oracle and Microsoft SQL Server** that gives you managed RDS benefits plus access to the underlying EC2 instance and OS.

Use RDS Custom when you need to install custom agents, native database features, or apply patches that standard RDS does not support. Access via SSH or SSM Session Manager.

Before making customizations, disable Automation Mode first and take a DB snapshot — this protects you if something goes wrong.

    RDS         -> AWS manages OS + database entirely, no SSH
    RDS Custom  -> AWS manages infrastructure, you can access OS + database

### RDS Backups

**Automated backups:**

    Daily full backup during the maintenance window
    Transaction logs backed up every 5 minutes

    Result: restore to any point in time from 5 minutes ago to 35 days back
    Retention: 1 to 35 days (set 0 to disable)

**Manual DB snapshots:**

    Triggered manually by you
    Retained as long as you want — no expiry

    Good for: before a major schema migration — snapshot first, then migrate
    If migration fails -> restore from snapshot

> 💡 **Tip:** If you stop an RDS instance to save money, you still pay for storage. If you plan to stop it for a long time, snapshot it, delete the instance, then restore from the snapshot later. Snapshot storage is much cheaper than running instance storage.

### RDS and Aurora Security

At-Rest Encryption
      KMS encryption — must be defined at launch time
      If the master is not encrypted, read replicas cannot be encrypted either
      To encrypt an existing unencrypted DB:
        snapshot -> copy with encryption enabled -> restore from encrypted copy

    In-Flight Encryption
      TLS enabled by default between app and RDS
      AWS TLS root certificates used client-side

    Network Security
      RDS lives inside your VPC — not publicly accessible by default
      Security Groups control which EC2 instances and services can connect
      No SSH access (except RDS Custom)

    IAM Authentication
      Use IAM roles to connect instead of username and password
      Supported for MySQL and PostgreSQL only

    Audit Logs
      Enable and send to CloudWatch Logs for long-term retention
      Tracks who ran which query and when

### Amazon Aurora

Your PostgreSQL on RDS is solid but you need better performance, faster failover, and higher availability without rewriting your application.

Aurora is **AWS's own proprietary database engine** — not open source, built from scratch for the cloud. It is compatible with **PostgreSQL and MySQL**, so your existing drivers, queries, and application code work without changes.

    Aurora vs Standard RDS:
      5x faster than MySQL on RDS
      3x faster than PostgreSQL on RDS
      Sub-10ms replica lag (vs seconds for standard RDS async replication)
      Failover in under 30 seconds (vs 60-120 seconds for standard Multi-AZ)
      Storage auto-grows in 10 GB increments up to 128 TB
      Costs 20% more than standard RDS

**Aurora's storage is fundamentally different from standard RDS:**

    6 copies of your data stored across 3 Availability Zones:
      4 out of 6 copies needed for writes (tolerates 2 copy failures)
      3 out of 6 copies needed for reads  (tolerates 3 copy failures)
      Self-healing: bad blocks detected and repaired automatically peer-to-peer
      Storage striped across hundreds of volumes

    One instance is the Master (handles all writes)
    Up to 15 Aurora Read Replicas (handle reads)
    Automated failover for master in under 30 seconds
    Any Read Replica can be promoted to master

### Aurora DB Cluster — Endpoints

![Aurora DB Cluster](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732346/uploads/n6dmocado9erbsnrbega.png)

Aurora gives you two stable endpoints. Your application uses both and never needs to change its connection strings even after failover.

    Writer Endpoint
      Always points to the current Master
      After failover, same DNS name now points to the new master
      Your app writes here — always

    Reader Endpoint
      Load balances across all Read Replicas automatically
      Your app reads here — always
      As you add more replicas, Reader Endpoint distributes across all of them

### Aurora Replicas — Auto Scaling

![Aurora Replica Auto Scaling](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732378/uploads/cbwrgqgphshdmadnsboc.png)

    Problem: Traffic spikes 10x. Your 3 Read Replicas are maxed out.

    Aurora Reader Endpoint CPU crosses threshold
      -> Aurora adds more Read Replicas automatically
      -> Reader Endpoint now distributes reads across 6+ replicas
      -> Traffic handled without manual action
      -> Traffic drops -> Aurora removes extra replicas -> cost saved

### Aurora Custom Endpoints

![Aurora Custom Endpoints](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732400/uploads/xar5ujzxh8i57yt6khky.png)

When your cluster has replicas of different sizes — some small for app reads, some large for analytics — you can define Custom Endpoints pointing to specific subsets of replicas.

    Writer Endpoint   -> Master (all writes)
    Reader Endpoint   -> Small replicas (fast app reads)
    Custom Endpoint   -> Large replicas (analytics team's heavy queries)

    App reads and analytics queries are fully isolated.
    The Reader Endpoint is generally not used once Custom Endpoints are defined.

### Aurora Serverless

![Aurora Serverless](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732450/uploads/rkxe9u02pncvdjgqupxa.png)

For workloads that are **infrequent, intermittent, or unpredictable:**

    Standard Aurora:   Choose instance size -> pay 24/7 regardless of usage
    Aurora Serverless: No instance size to choose
      Starts automatically when connections arrive
      Scales capacity up or down based on actual load
      Scales to zero when idle -> you pay nothing when not in use
      Scales back up instantly when connections arrive
      Pay per second of actual database usage

Good for: dev and test environments, infrequent apps, new apps with unknown load patterns.
Not ideal for: steady high-throughput production databases where regular Aurora is more cost-effective.

### Global Aurora — Cross-Region

![Global Aurora](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732593/uploads/teamwlw1bpfbukpkcytr.png)

    Primary Region (1 region — reads + writes):
      Aurora Primary Cluster handles all writes
        |
        ASYNC replication < 1 second lag
        |
    Secondary Regions (up to 5 — reads only):
      Aurora Read-Only Clusters
      Up to 16 Read Replicas per secondary region
      Apps in that region read locally — low latency

    Disaster Recovery:
      Primary region fails -> promote a secondary region to primary
      RTO (Recovery Time Objective) < 1 minute
      Typical cross-region replication lag < 1 second

### Aurora Machine Learning Integration

Aurora can run ML-based predictions directly from SQL queries without moving data out of the database. Supported services: Amazon SageMaker (any ML model) and Amazon Comprehend (sentiment analysis).

    Application sends SQL query to Aurora
    Aurora calls SageMaker or Comprehend automatically
    Returns prediction results alongside query data

Use cases: fraud detection, product recommendations, ad targeting, sentiment analysis on user content. No ML experience required in the application layer.

### Aurora Backups and Cloning

**Backups:**

    Automated:
      1 to 35 days retention — cannot be disabled for Aurora (always on)
      Point-in-time recovery within the retention window

    Manual Snapshots:
      Triggered manually, retained as long as you want

**Aurora Database Cloning:**

You want to test a major schema migration on real production data without touching production.

    Aurora Cloning:
      Creates a new Aurora cluster from an existing one
      Faster than snapshot + restore
      Uses copy-on-write protocol:
        Initially the clone shares the same data volume as production
        Only when clone makes changes does it copy and separate that data

      Result: staging database with identical production data
              Changes to staging never affect production
              Very fast to create, cost-effective for testing

### RDS Proxy

![RDS Proxy](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774732786/uploads/xwctmqer2vxv7q1hqso7.png)

Your application uses Lambda for backend logic. Lambda scales from 0 to thousands of concurrent executions in seconds. Each Lambda invocation opens a new database connection. PostgreSQL on a `db.t3.micro` supports around 85 connections. At scale: 1,000 Lambda functions open 1,000 database connections simultaneously. Database rejects connections. App fails.

RDS Proxy sits between your application and your database. It **pools and shares** existing database connections. Many Lambda functions connect to the Proxy — the Proxy maintains only a small number of actual database connections to RDS.

    Without Proxy:
      1,000 Lambda invocations -> 1,000 DB connections -> limit exceeded -> failures

    With RDS Proxy:
      1,000 Lambda invocations -> connect to Proxy -> Proxy holds ~20 DB connections
      -> DB is never overwhelmed

**Additional benefits:**

* Reduced RDS and Aurora failover time by up to 66%
* Enforces IAM authentication for database connections
* Credentials stored securely in AWS Secrets Manager
* Serverless, auto-scaling, highly available across multiple AZs
* RDS Proxy is never publicly accessible — must be accessed from within VPC
* Supports: MySQL, PostgreSQL, MariaDB, MS SQL Server on RDS, and MySQL and PostgreSQL on Aurora

### ElastiCache — In-Memory Caching

![ElastiCache Overview](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774733129/uploads/suegwraft9ibbfwuc3i1.png)

Every page load hits your RDS database for the same data — top products, featured banners, user profiles. Same queries, millions of times per day. RDS handles it but the latency adds up and the cost grows.

ElastiCache is a **managed in-memory cache**. It stores frequently-accessed data in RAM. Reads take microseconds instead of milliseconds.

    Without cache:
      App -> RDS query -> 15ms -> return result (every single request)

    With ElastiCache:
      App -> check Redis -> cache hit -> 0.1ms -> return result (no DB touched)
      Cache miss -> App queries RDS -> stores result in Redis -> returns to user
      Next request: instant cache hit

RDS load drops dramatically — only cache misses reach the database. AWS manages OS patching, setup, monitoring, failure recovery, and backups automatically.

> 🔴 **Common Mistake:** ElastiCache does not work automatically. Your application code must be written to check the cache first, then fall back to the database. This requires code changes.

### Redis vs Memcached

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Multi-AZ with auto-failover | Yes | No |
| Read Replicas | Yes | No |
| Data persistence (AOF) | Yes | No — data lost on restart |
| Backup and restore | Yes | No |
| Data structures | Strings, Lists, Sets, Sorted Sets, Hashes | String key-value only |
| Multi-threaded | No | Yes |
| Sharding (partitioning) | Yes | Yes |

**Choose Redis** when you need: high availability, persistence, sorted sets, sessions, leaderboards, complex data types — which is most production use cases.

**Choose Memcached** when you need: simple pure caching, multi-threaded architecture, and data loss on restart is acceptable.

### Two Caching Patterns

**Pattern 1 — Lazy Loading (DB Cache):**

    User requests data:
      App checks ElastiCache first
      Cache hit  -> return instantly, DB not touched
      Cache miss -> query RDS -> write result to cache -> return to user

    Cache invalidation strategy is critical:
      When data in RDS changes, either:
      - Delete the cache key (next request repopulates from fresh DB data)
      - Set a TTL on cache entries (auto-expire after N seconds)
      - Update cache on every write (write-through pattern)

**Pattern 2 — Session Store:**

    User logs in via any EC2 instance:
      App writes session data to ElastiCache (not local memory)

    User's next request hits a different EC2 instance:
      App reads session from ElastiCache -> user is still logged in

    Without ElastiCache:
      Session in EC2 memory -> sticky sessions required -> uneven load distribution

    With ElastiCache:
      Any instance serves any user -> no sticky sessions needed -> even load

### Redis Sorted Sets — Leaderboard Use Case

Problem: Real-time gaming leaderboard for millions of players
      Must track scores, always show correct rank, insert instantly in sorted order

    Redis Sorted Sets:
      Player scores -> ZADD leaderboard score player_id
      Redis keeps the set sorted automatically on every insert
      Get player rank  -> ZRANK leaderboard player_id -> instant
      Get top 10       -> ZRANGE leaderboard 0 9 WITHSCORES -> instant

    Impossible to do in real-time with a relational database at this scale.
    Redis Sorted Sets are built exactly for this pattern.

### ElastiCache Security

Redis AUTH
      Set a password when creating the cluster
      App must provide this token to connect
      SSL in-flight encryption supported
      IAM policies on ElastiCache are for AWS API access only
      (creating and deleting clusters — not for connecting to the cache)

    Memcached
      SASL-based authentication

    Network
      ElastiCache lives in your VPC
      Security Groups control which EC2 instances can connect

### Hands-on Practice - RDS with Read Replica

This lab creates a production-style RDS setup with a primary instance and a read replica.

1. Create the primary RDS instance:

```bash
## RDS -> Create Database -> Standard Create
## Engine         : MySQL 8.0
## Template       : Free Tier (for practice)
## DB Instance ID : devops-network-db
## Master username: admin
## Password       : (set a strong password, save it)
## Instance type  : db.t3.micro
## Storage        : 20 GB gp2, enable Storage Auto Scaling, max 100 GB
## VPC            : default VPC
## Public access  : No
## Security Group : create new, allow MySQL 3306 from your EC2 SG only
```

2. Once the instance is available, create a Read Replica:

```bash
## Select your RDS instance -> Actions -> Create Read Replica
## Destination Region : same region (ap-south-1)
## DB Instance ID     : devops-network-db-replica
## Instance type      : db.t3.micro
## Keep all other defaults
```

3. Launch an EC2 instance in the same VPC to connect:

```bash
## Install MySQL client on EC2
sudo apt update -y && sudo apt install -y mysql-client

## Connect to primary (use the RDS endpoint from console)
mysql -h <primary-endpoint> -u admin -p

## Create a test table and insert data
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
INSERT INTO users (name) VALUES ('Rahul'), ('Priya'), ('Amit');
SELECT * FROM users;
```

4. Connect to the Read Replica and verify data is replicated:

```bash
## Connect to replica endpoint (read-only)
mysql -h <replica-endpoint> -u admin -p

USE testdb;
SELECT * FROM users;
## You should see the same 3 rows replicated from primary

## Try writing to the replica - this will fail
INSERT INTO users (name) VALUES ('Test');
## Error: The MySQL server is running with the --read-only option
```

5. Enable Multi-AZ on the primary instance:

```bash
## Console: select primary instance -> Modify
## Multi-AZ deployment: Yes
## Apply: Apply Immediately
## This takes 5-10 minutes - watch the status in console
## No downtime, no changes to your connection string needed
```

6. Cleanup:

```bash
## Delete Read Replica first (Actions -> Delete)
## Then delete the primary instance (uncheck final snapshot for practice)
## Delete the Security Group
```

**RDS CLI commands:**

| Task | Command |
|------|---------|
| List all RDS instances | `aws rds describe-db-instances` |
| Create Read Replica | `aws rds create-db-instance-read-replica --db-instance-identifier replica-id --source-db-instance-identifier source-id` |
| Create manual snapshot | `aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier mydb-snap-$(date +%Y%m%d)` |
| List snapshots | `aws rds describe-db-snapshots --db-instance-identifier mydb` |
| Restore from snapshot | `aws rds restore-db-instance-from-db-snapshot --db-instance-identifier restored-db --db-snapshot-identifier mydb-snap` |
| Modify to Multi-AZ | `aws rds modify-db-instance --db-instance-identifier mydb --multi-az --apply-immediately` |
| Describe ElastiCache clusters | `aws elasticache describe-cache-clusters` |
| List Aurora clusters | `aws rds describe-db-clusters` |

## Amazon Route 53

### Overview and What You Will Learn

Every website has an IP address. Nobody memorizes IP addresses. You type `google.com` and it just works. That translation from a name to an IP is DNS — and Route 53 is AWS's fully managed DNS service. Understanding Route 53 is not just about registering domains. It is about controlling how traffic flows across regions, how failovers happen automatically, and how you build globally distributed and highly available applications.

By the end of this module you will understand:

* What DNS is and how resolution actually works step by step
* The difference between record types — A, AAAA, CNAME, NS, and Alias
* What hosted zones are and when to use public vs private
* How TTL works and the right strategy for making DNS changes safely
* CNAME vs Alias — the most commonly confused distinction in Route 53
* All 7 routing policies and when to use each one
* How health checks work including for private VPC resources
* How to use Route 53 with a domain registered on GoDaddy or another registrar
* Hybrid DNS — Inbound and Outbound Resolver Endpoints

### What is DNS and How Does It Work

Every website on the internet has an IP address — a number like `172.217.18.36`. But nobody types IP addresses. You type `google.com`. DNS (Domain Name System) is the system that translates human-friendly names into machine IP addresses so your browser knows where to actually connect. It is the backbone of the internet.

DNS uses a hierarchical naming structure. Reading from right to left: `.com` is the top-level domain, `example` is the second-level domain, `www` is a subdomain, and `api` goes one level deeper.

![DNS Hierarchical Structure](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774733863/uploads/xcfufulgulfqdmhjlpsy.png)

**DNS terminology you must know:**

| Term | What it means |
|------|--------------|
| Domain Registrar | Where you buy domain names — Route 53, GoDaddy, Namecheap |
| DNS Records | Instructions stored in DNS — A, AAAA, CNAME, NS, etc. |
| Zone File | The file containing all DNS records for a domain |
| Name Server | Resolves DNS queries — can be Authoritative or Non-Authoritative |
| TLD | Top Level Domain — `.com`, `.in`, `.org`, `.gov` |
| SLD | Second Level Domain — `amazon.com`, `google.com` |
| FQDN | Fully Qualified Domain Name — the complete address like `api.www.example.com` |

**How DNS resolution actually works step by step:**

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778940145/uploads/rurjszrksluqos9owbuy.png)

When you type `example.com` in a browser:

    1. Browser checks local cache -> not found
    2. Asks Local DNS Resolver (your ISP or 8.8.8.8)
    3. Local Resolver asks Root DNS Server -> "I don't know, try .com TLD server"
    4. Local Resolver asks .com TLD Server -> "I don't know, try example.com Name Server"
    5. Local Resolver asks example.com Name Server (authoritative) -> "It's 93.184.216.34"
    6. Local Resolver returns the IP to browser and caches it for the TTL duration
    7. Browser connects to 93.184.216.34

The whole process takes milliseconds. Results are cached so subsequent requests skip most of these steps.

### What is Amazon Route 53

Route 53 is AWS's highly available, scalable, and fully authoritative DNS service. Authoritative means you — the customer — can update DNS records directly. You are in full control of where traffic goes.

Route 53 is also a Domain Registrar. You can buy and register domain names directly through it, just like GoDaddy or Namecheap.

    Client types: myapp.com
      -> Route 53 receives the DNS query
      -> Looks up the record for myapp.com
      -> Returns: 54.22.33.44
      -> Client connects to EC2 at 54.22.33.44

Key facts:

* The only AWS service with a **100% availability SLA** — AWS guarantees it never goes down
* Can check the health of your resources and route traffic based on health results
* The name "Route 53" is a reference to port 53 — the standard DNS port
* Costs **$0.50 per month per hosted zone**

### DNS Record Types

Each DNS record is an instruction that tells Route 53 how to respond to a query. Every record has a name (the domain), a type, a value (the answer), a routing policy, and a TTL.

**A Record** — maps a hostname to an IPv4 address

    example.com -> 1.2.3.4

**AAAA Record** — maps a hostname to an IPv6 address

    example.com -> 2001:0db8:85a3::8a2e:0370:7334

**CNAME Record** — maps a hostname to another hostname. The target must itself have an A or AAAA record.

    www.example.com -> app.example.com

Critical CNAME limitation: you cannot create a CNAME for the root domain (Zone Apex).

    Works:   www.example.com -> anything.com   (subdomain - fine)
    Fails:   example.com     -> anything.com   (root domain - not allowed)

**NS Record** — Name Server records tell the internet which DNS servers are authoritative for your domain. When you buy a domain on GoDaddy and point it to Route 53, you update the NS records at GoDaddy to use Route 53's name servers.

Must know deeply: **A, AAAA, CNAME, NS**

Advanced (good to know exist): CAA, DS, MX, NAPTR, PTR, SOA, TXT, SPF, SRV

### Hosted Zones

A Hosted Zone is a container in Route 53 that holds all DNS records for a domain and its subdomains. Think of it as the folder storing all routing instructions for one domain.

Cost: **$0.50 per month per hosted zone**

**Public Hosted Zone** — routes traffic on the public internet

    Internet client
      -> Public Hosted Zone (example.com)
      -> Points to: EC2 Public IP, ALB DNS name, CloudFront, S3

Anyone on the internet can query a public hosted zone. Used for all public-facing domains.

**Private Hosted Zone** — routes traffic only within your VPC

    EC2 instance inside VPC
      -> Private Hosted Zone (company.internal)
      -> db.company.internal   -> 10.0.0.35  (RDS instance)
      -> app.company.internal  -> 10.0.10.9  (internal service)

Only resources inside your VPC can resolve these names. Never exposed to the public internet. This is how microservices inside AWS communicate using friendly names instead of hardcoded private IPs.

### TTL — Time To Live

TTL is the number of seconds a DNS resolver caches a record before asking Route 53 again.

**High TTL (example: 86400 seconds = 24 hours)**

* Client caches the answer for 24 hours
* Fewer queries hitting Route 53 — cheaper
* If you change the record, clients are stuck with the old value for up to 24 hours
* Good for stable records that rarely change

**Low TTL (example: 60 seconds)**

* Client asks Route 53 again every 60 seconds
* Slightly more Route 53 traffic — marginally more expensive
* Changes propagate within 60 seconds
* Good when you are actively making changes or migrating

**Smart strategy when you need to change a DNS record:**

    Step 1: Lower TTL to 60 seconds
    Step 2: Wait 24-48 hours so all cached clients pick up the new low TTL
    Step 3: Make your DNS change
    Step 4: Wait 60 seconds for all clients to get the new value
    Step 5: Raise TTL back to 86400

This ensures no client is stuck with a stale cached value during your change window.

> 📌 **Remember:** TTL is mandatory on all records except Alias records. Alias records have no TTL — Route 53 manages it automatically.

### CNAME vs Alias Records

AWS resources expose DNS hostnames, not static IPs. For example:

    Your Load Balancer DNS: lb1-1234.us-east-2.elb.amazonaws.com
    You want users to access: myapp.example.com

You need to point your domain at this AWS hostname. Two options exist:

**CNAME**
* Points a hostname to any other hostname
* Only works for non-root subdomains — `www.example.com` works, `example.com` does not
* Charges apply for DNS queries

**Alias Record**
* Points a hostname specifically to an AWS resource
* Works for both root and non-root domains — `example.com` and `www.example.com`
* Free — no query charges
* Automatically tracks IP changes of the AWS resource (ALB IPs rotate — Alias handles this transparently)
* Built-in health check support
* Always type A or AAAA — never CNAME type
* No TTL — Route 53 manages it

    CNAME:
      www.example.com -> lb.anything.com     (works - non-root subdomain)
      example.com     -> lb.anything.com     (fails - root domain, Zone Apex)

    Alias:
      www.example.com -> lb.amazonaws.com    (works)
      example.com     -> lb.amazonaws.com    (works - root domain supported)

**Valid Alias record targets:**
* Elastic Load Balancers (ALB, NLB, CLB)
* CloudFront Distributions
* API Gateway
* Elastic Beanstalk environments
* S3 Websites
* VPC Interface Endpoints
* Global Accelerator
* Route 53 record in the same hosted zone

> 📌 **Remember:** You cannot set an Alias record pointing to an EC2 DNS name. EC2 is not a valid Alias target — only the services listed above are.

### Health Checks

Route 53 Health Checks monitor the health of your resources and trigger automatic DNS failover when something goes wrong. Health checks work only for **public resources** — they cannot directly access private VPC resources.



Three types of health checks:

**1. Monitoring an Endpoint**

Route 53 sends health checker requests from **15 global locations** to your endpoint.

* Protocol: HTTP, HTTPS, or TCP
* Interval: 30 seconds default, or 10 seconds (higher cost)
* Healthy threshold: 3 consecutive successes (default)
* If 18% or more of health checkers report healthy, the resource is considered healthy
* Health check passes when endpoint responds with **2xx or 3xx status codes**
* Can also check based on text found in the **first 5,120 bytes** of the response body

**2. Calculated Health Checks**

Combine multiple child health checks into one parent health check.

![Calculated Health Checks](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774734190/uploads/gahhgvz0bbkx35iq4qvm.png)

* Use OR, AND, or NOT logic to combine child results
* Monitor up to **256 child health checks**
* Specify how many child checks must pass for the parent to be healthy
* Use case: doing maintenance on one resource without causing the overall health check to fail

**3. Health Checks for Private Resources**

Route 53 health checkers run outside your VPC — they cannot reach private endpoints directly. The workaround:

    EC2 in private subnet
      -> CloudWatch Metric (monitors CPU, errors, or any custom metric)
      -> CloudWatch Alarm (fires when threshold is crossed)
      -> Route 53 Health Check (monitors the CloudWatch Alarm state)

Create the CloudWatch Metric, attach an Alarm to it, then create a Health Check that watches that Alarm. Route 53 can now indirectly monitor private resources.

### Routing Policies

Routing Policies define how Route 53 responds to DNS queries. Route 53 does not route network traffic — it only responds to DNS queries with an answer. The client then connects directly to whatever IP was returned.

Route 53 supports 7 routing policies:

**1. Simple Routing**

![Simple Routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735458/uploads/izidzriwod2joxf8udfr.jpg)

Route traffic to a single resource. No health checks.

* Can return multiple IP values in the same record
* If multiple values are returned, the client picks one at random
* When using Alias, can only specify one AWS resource
* Cannot be associated with Health Checks

    Client: "What is foo.example.com?"
    Route 53 returns 3 IPs: 11.22.33.44, 55.66.77.88, 99.11.22.33
    Client picks one at random and connects

**2. Weighted Routing**

![Weighted Routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735752/uploads/fziplgcbumhcygjn9pjq.jpg)

Control the percentage of traffic going to each resource.

* Assign each record a relative weight — weights do not need to sum to 100
* Traffic % = record weight / sum of all weights
* Records must have the same name and type
* Can be associated with Health Checks
* Set weight to 0 to stop sending traffic to a resource entirely
* If all records have weight 0, all records are returned equally

    example.com -> 11.22.33.44  (Weight: 70) -> 70% of traffic
    example.com -> 55.66.77.88  (Weight: 20) -> 20% of traffic
    example.com -> 99.11.22.33  (Weight: 10) -> 10% of traffic

Use cases: A/B testing new app versions, gradually shifting traffic during blue-green deployments, distributing load across regions.

**3. Latency-Based Routing**

![Latency Routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735770/uploads/mhsj1mp6qfqd0abrd56o.jpg)

Route traffic to the resource with the lowest network latency from the user's location.

* Latency is measured between users and AWS Regions — not geographic distance
* A user in Germany may be routed to us-east-1 if it has lower latency than eu-west-1
* Can be associated with Health Checks — if the lowest-latency region is unhealthy, Route 53 fails over to the next best

    User in Mumbai
      -> Route 53 checks: which region has lowest latency for this user?
      -> ap-south-1: 12ms   us-east-1: 180ms   eu-west-1: 210ms
      -> Returns: ap-south-1 (lowest latency wins)

**4. Failover Routing (Active-Passive)**

![Failover Routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735577/uploads/qoqnxojxjnmcej1aecia.png)

Route traffic to a primary resource and automatically switch to a secondary if the primary is unhealthy.

* Health Check is **mandatory** on the primary record
* If the primary health check fails, Route 53 automatically returns the secondary record
* Secondary can be any resource — EC2, S3, another region, a static error page

    Normal: Client -> Route 53 -> Primary EC2 (healthy)
    Failure: Primary health check fails
          -> Route 53 automatically returns Secondary EC2
          -> Client connects to Secondary (no manual action needed)

**5. Geolocation Routing**

![Geolocation Routing](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735637/uploads/ru7sk4sl73emzy8c72jl.jpg)

Route traffic based on the physical location of the user — not latency.

* Specify routing by Continent, Country, or US State
* If locations overlap, the most specific location wins
* Always create a **Default record** — for users whose location does not match any rule
* Can be associated with Health Checks

    User in Germany   -> A 11.22.33.44  (EU server, German language content)
    User in India     -> A 55.66.77.88  (AP server, regional content)
    User anywhere else -> Default record (global fallback)

Use cases: website localization (serve content in the right language), restrict content by country, regional compliance requirements.

> 📌 **Remember:** Geolocation routes by where the user physically is. Latency-based routes by which region responds fastest. A user physically close to a region may still have higher latency — they are different things.

**6. Geoproximity Routing**

![Geoproximity No Bias](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735904/uploads/xklfhqj1yqrriibap5kp.png)

Route traffic based on the geographic location of both users and resources. Uses a **bias** value to shift more or less traffic toward a specific resource.

![Geoproximity With Bias](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774735870/uploads/v4z21guibtqpfl3vkwjk.png)

* Positive bias (1 to 99): expands the geographic coverage of that resource — attracts more traffic
* Negative bias (-1 to -99): shrinks the coverage — attracts less traffic
* Resources can be AWS resources (specify region) or non-AWS resources (specify latitude and longitude)
* **Requires Route 53 Traffic Flow** feature — cannot be configured through standard console

    Scenario: Gradually shift traffic from us-west-1 to us-east-1
      Step 1: Both resources at bias 0 -> traffic split by proximity
      Step 2: Increase bias on us-east-1 to 50 -> its coverage expands
      Step 3: More users are now closer to us-east-1's expanded zone -> more traffic goes there
      Useful for: regional migrations, shifting load to a newer region

**7. IP-Based Routing**

Route traffic based on the client's IP address. You provide a list of CIDR ranges and map them to specific endpoints.

    User A (IP: 203.0.113.x) -> matches CIDR 203.0.113.0/24 -> EC2 in Region A
    User B (IP: 200.5.4.x)   -> matches CIDR 200.5.4.0/24   -> EC2 in Region B

Use cases: optimize performance for a known ISP's IP range, reduce data transfer costs by routing users from a specific network to a nearby endpoint.

**8. Multi-Value Routing**

Route traffic to multiple resources and return multiple healthy IPs per query.

* Route 53 returns up to **8 healthy records** per query
* Each record can be associated with a Health Check — only healthy resources are returned
* Client receives multiple IPs and picks one
* Not a substitute for a Load Balancer — this is client-side selection, not server-side balancing

    Client: "What is foo.example.com?"
    Route 53 checks health of all records:
      192.0.2.2    -> Health Check A: HEALTHY
      198.51.100.2 -> Health Check B: HEALTHY
      203.0.113.2  -> Health Check C: UNHEALTHY

    Returns: 192.0.2.2 and 198.51.100.2 only (unhealthy excluded automatically)
    Client picks one and connects

### Domain Registrar vs DNS Service

These two things are often confused:

* **Domain Registrar** — where you buy the domain name (GoDaddy, Route 53, Namecheap)
* **DNS Service** — where you manage DNS records (Route 53, Cloudflare, your registrar)

They do not have to be the same provider. You can buy on GoDaddy and manage DNS on Route 53.

**Using GoDaddy as registrar with Route 53 as DNS:**

    1. Buy example.com on GoDaddy
    2. Create a Public Hosted Zone in Route 53 for example.com
    3. Route 53 gives you 4 Name Server (NS) records
    4. Go to GoDaddy -> Manage Domain -> Change Nameservers
    5. Paste Route 53's 4 NS records into GoDaddy
    6. GoDaddy tells the internet: "Route 53 manages DNS for this domain"
    7. All DNS queries for example.com now go to Route 53

From this point you manage all DNS records inside Route 53, even though you bought the domain on GoDaddy.

### Hybrid DNS — Resolver Endpoints

By default, Route 53 Resolver automatically handles DNS queries for EC2 instances, Private Hosted Zones, and public name servers within AWS. But when you have an on-premises data center connected via VPN or Direct Connect, you need DNS to work in both directions.

**Inbound Endpoint** — lets on-premises DNS resolvers query Route 53 for AWS resource names

    On-premises server needs: app.aws.private
      -> On-premises DNS Resolver sends query to Route 53 Inbound Endpoint
      -> Route 53 looks up the Private Hosted Zone
      -> Returns: app.aws.private -> 10.0.1.5 (EC2 in VPC)
      -> On-premises server connects to the EC2 instance

**Outbound Endpoint** — lets EC2 instances in your VPC query on-premises DNS for internal hostnames

    EC2 in VPC needs: web.onpremise.private
      -> Route 53 Resolver: no match in any hosted zone
      -> Forwards query to Outbound Endpoint
      -> Outbound Endpoint queries on-premises DNS Resolvers (via VPN or Direct Connect)
      -> On-premises DNS returns: web.onpremise.private -> 192.168.1.10
      -> EC2 connects to the on-premises server

Both endpoints operate over VPN or AWS Direct Connect to bridge the network between AWS and on-premises.

### Hands-on Practice — Create Records and Test Routing Policies

This lab creates a hosted zone, adds A records, and tests weighted routing between two EC2 instances.

1. Register or use an existing domain. If you do not have one, you can use Route 53 to register one (starts at $12/year for `.com`) or use a free subdomain from a service like `nip.io` for testing.

2. Create a Public Hosted Zone:

```bash
## Route 53 Console -> Hosted Zones -> Create Hosted Zone
## Domain name: yourdomain.com
## Type: Public
## Create
## Note the 4 NS records — update these at your registrar if using an external one
```

3. Launch two EC2 instances in different AZs with nginx showing different pages:

```bash
## Instance 1 User Data (ap-south-1a):
#!/bin/bash
apt update -y && apt install -y nginx
echo "<h1>Server 1 - Mumbai AZ-A</h1>" > /var/www/html/index.html
systemctl start nginx

## Instance 2 User Data (ap-south-1b):
#!/bin/bash
apt update -y && apt install -y nginx
echo "<h1>Server 2 - Mumbai AZ-B</h1>" > /var/www/html/index.html
systemctl start nginx
```

4. Create a Health Check for each instance:

```bash
## Route 53 -> Health Checks -> Create Health Check
## Name     : server-1-health
## Monitor  : Endpoint
## Protocol : HTTP
## IP       : <instance-1-public-ip>
## Port     : 80
## Path     : /
## Repeat for server-2-health with instance 2's IP
```

5. Create Weighted routing records:

```bash
## Route 53 -> Hosted Zone -> your domain -> Create Record
## Record name: app.yourdomain.com
## Record type: A
## Value: <instance-1-public-ip>
## TTL: 60
## Routing policy: Weighted
## Weight: 70
## Record ID: server-1
## Associate with health check: server-1-health

## Create another record with same name:
## Value: <instance-2-public-ip>
## Weight: 30
## Record ID: server-2
## Associate with health check: server-2-health
```

6. Test weighted distribution:

```bash
## Run this 10 times and count which server responds
for i in {1..10}; do curl -s http://app.yourdomain.com; echo; done

## Expected: roughly 7 responses from Server 1, 3 from Server 2
## Because TTL is 60s, results cache for 60 seconds between checks
```

7. Test health check failover: stop Instance 1. Wait 30-60 seconds for health check to detect failure.

```bash
## After health check fails on server-1:
curl http://app.yourdomain.com
## Should now always return Server 2 — Route 53 excluded the unhealthy record
```

8. Cleanup:

```bash
## Delete the A records in the hosted zone
## Delete the health checks
## Delete the hosted zone (cannot delete if records exist except NS and SOA)
## Terminate both EC2 instances
```

**Route 53 CLI commands:**

| Task | Command |
|------|---------|
| List hosted zones | `aws route53 list-hosted-zones` |
| Create hosted zone | `aws route53 create-hosted-zone --name example.com --caller-reference $(date +%s)` |
| List records in zone | `aws route53 list-resource-record-sets --hosted-zone-id <ZONE-ID>` |
| Create/update record | `aws route53 change-resource-record-sets --hosted-zone-id <ZONE-ID> --change-batch file://record.json` |
| List health checks | `aws route53 list-health-checks` |
| Get health check status | `aws route53 get-health-check-status --health-check-id <ID>` |
| Delete health check | `aws route53 delete-health-check --health-check-id <ID>` |

## Amazon S3

### What is Amazon S3

Amazon S3 (Simple Storage Service) is one of the core building blocks of AWS. It is object storage — meaning you store files (called objects) inside containers (called buckets). Most AWS services use S3 as an integration point, and most real-world applications use it as a backbone for storage.

S3 is not a file system. It is not a database. It is object storage — flat, simple, and massively scalable.

    Object Storage (S3)           File System (EFS/EBS)
    ----------------------        ----------------------
    Stores files as objects       Stores files in a hierarchy
    Accessed via HTTP/HTTPS       Accessed via mount point
    No real folders               Real directories exist
    Unlimited scaling             Tied to provisioned size
    Per-object metadata           Filesystem-level metadata

#### Real-world use cases

* Backup and storage
* Disaster recovery archives
* Regulatory archives (Nasdaq stores 7 years of trading data in S3 Glacier)
* Hybrid cloud storage
* Application hosting and static website hosting
* Media hosting - images, videos, audio
* Data lakes and big data analytics (Sysco runs analytics on business data stored in S3)
* Software delivery and artifact storage

#### Buckets

A bucket is the top-level container that holds your objects. Every file you store in S3 lives inside a bucket.

* Bucket names must be **globally unique** across all AWS accounts and all regions worldwide
* Buckets are created at the **region level** - data stays in that region unless you explicitly move it
* S3 looks like a global service in the console but each bucket lives in one specific region

Naming rules:

* 3 to 63 characters long
* Lowercase letters and numbers only - no uppercase, no underscores
* Must start with a lowercase letter or number
* Cannot be formatted like an IP address (e.g. 192.168.1.1)
* Cannot start with the prefix `xn--`
* Cannot end with the suffix `-s3alias`

    Valid:     my-bucket-2024
    Valid:     companyname-logs
    Invalid:   My-Bucket          (uppercase M)
    Invalid:   my_bucket          (underscore)
    Invalid:   ab                 (too short)
    Invalid:   192.168.1.1        (IP format)
    Invalid:   xn--mybucket       (starts with xn--)
    Invalid:   mybucket-s3alias   (ends with -s3alias)

#### Objects

An object is any file stored inside a bucket. It can be an image, video, document, log file, binary - anything.

Every object has a **key** - the full path to the object inside the bucket.

    s3://my-bucket/my_file.txt
    s3://my-bucket/my_folder/another_folder/my_file.txt

The key is made of two parts:

    prefix      = my_folder/another_folder/
    object name = my_file.txt
    full key    = my_folder/another_folder/my_file.txt

> 📌 **Remember:** There are no real directories in S3. What looks like a folder structure in the console is an illusion. Everything is just a flat list of keys. Slashes in the key name create the visual appearance of folders - nothing more.

| Component | What it is | Limit |
|---|---|---|
| Key | Full file path inside the bucket | Unique within the bucket |
| Value | The actual file content (the bytes) | Max 5 TB per object |
| Metadata | Key-value information about the object | System metadata + up to 2KB user metadata |
| Tags | Labels for organizing and policy targeting | Up to 10 per object |
| Version ID | Unique identifier per version | Only exists if versioning is enabled |

Size limits:

* Maximum object size: **5 TB**
* Files larger than **5 GB** must use multi-part upload - single PUT is not allowed
* Multi-part upload is recommended for anything above **100 MB**

### S3 Security and Bucket Policies

S3 security works at two levels — user-based and resource-based. Understanding both is essential.

#### User-based security — IAM Policies

Attached to IAM users or roles. Controls which S3 API calls that user or role is allowed to make.

    IAM User John
      |-- IAM Policy attached
      |-- Policy says: Allow s3:GetObject on bucket "company-data"
      John can download objects from that bucket

#### Resource-based security

Three options — bucket policies are the most common:

| Type | Scope | Common use |
|---|---|---|
| Bucket Policy | Entire bucket | Public access, cross-account, encryption enforcement |
| Object ACL | Individual object | Fine-grained per-object control — can be disabled |
| Bucket ACL | Entire bucket | Less common — can be disabled |

#### The access decision rule

    An IAM principal CAN access an S3 object if:
      The IAM policy ALLOWS it
      OR the bucket policy ALLOWS it
      AND there is no explicit DENY anywhere

> ⚠️ **Security:** An explicit DENY in any policy always wins — even if another policy allows it. Deny overrides everything.

#### Bucket Policy structure

A bucket policy is a JSON document attached directly to a bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

| Field | Purpose |
|---|---|
| Effect | `Allow` or `Deny` |
| Principal | Who this applies to (`*` = everyone, or specific account/user ARN) |
| Action | Which S3 API operations (e.g. `s3:GetObject`, `s3:PutObject`) |
| Resource | Which bucket and objects (use `/*` to apply to all objects inside) |

#### Four common access scenarios

**Scenario 1 — Public access (anonymous website visitor)**

    Anonymous visitor needs to read objects
    Solution: Bucket Policy with Principal = * and Action = s3:GetObject

**Scenario 2 — IAM user in your account**

    Internal IAM user needs S3 access
    Solution: Attach an IAM Policy to the user
    No bucket policy needed

**Scenario 3 — EC2 instance accessing S3**

    EC2 instance needs to read from or write to S3
    Solution: Create an IAM Role with S3 permissions, attach it to the EC2 instance
    No bucket policy needed — the role handles it

**Scenario 4 — Cross-account access**

    IAM user from a different AWS account needs access
    Solution: Bucket Policy specifying the other account's ARN as Principal

### Block Public Access

Block Public Access is a safety mechanism AWS built to prevent accidental data exposure. Many real-world data breaches happened because developers accidentally made S3 buckets public.

#### What it does

Four settings that override bucket policies and ACLs:

* Block public access granted through new ACLs
* Block public access granted through any ACLs
* Block public access granted through new bucket policies
* Block public and cross-account access through any bucket or account policies

> 📌 **Remember:** These settings override everything. Even if a bucket policy explicitly allows public access, Block Public Access can override and block it.

#### Default behaviour

* All four settings are **ON by default** for every new bucket
* Can also be applied at the **account level** — applies to every bucket in the account
* Only turn these off when you specifically need a public bucket (e.g. static website)

### Static Website Hosting

S3 can host static websites and serve them publicly on the internet — no server required.

![S3 Static Website Hosting](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774736742/uploads/qgezbjabxt2dkyaouh6z.jpg)

#### How it works

Enable static website hosting on any bucket. S3 serves your HTML, CSS, and JavaScript files directly to browsers.

The website URL format:

    http://bucket-name.s3-website-aws-region.amazonaws.com
    OR
    http://bucket-name.s3-website.aws-region.amazonaws.com

#### What S3 static hosting supports

* HTML, CSS, JavaScript, images, fonts
* Single-page applications (React, Vue, Angular) with an index.html fallback for routing
* Custom error pages (e.g. custom 404 page)

#### What it does not support

* Server-side code — no Node.js, Python, PHP
* Databases
* HTTPS on custom domains directly — use CloudFront in front of S3 for HTTPS with a custom domain

> 🔴 **Common mistake:** Getting a 403 Forbidden error on a static site. This means your bucket policy does not allow public reads. You must add a bucket policy with `Principal: *` and `Action: s3:GetObject`, and Block Public Access must be turned off.

### S3 Versioning

Versioning protects your data from accidental overwrites and deletes by keeping every version of every object.

![S3 Versioning](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774736809/uploads/zbfkpktgvjmzyi6k2bjx.jpg)

#### How versioning works

Enabled at the bucket level. Once enabled, every upload of the same key creates a new version instead of overwriting.

    Upload file.txt (v1)  -> version ID: abc
    Upload file.txt again -> version ID: def  (v1 still exists)
    Upload file.txt again -> version ID: ghi  (v1 and v2 still exist)

All three versions exist simultaneously. You can download, restore, or delete any specific version.

#### Key facts

* Files uploaded before versioning was enabled get version ID `null`
* Suspending versioning does NOT delete existing versions — they remain
* Only stops creating new versions from that point forward
* Versioning is required before you can use MFA Delete or Replication

#### How deletes work with versioning

Without versioning — delete is permanent and immediate.

With versioning — S3 adds a **delete marker** instead of deleting the object.

    You delete file.txt
    -> S3 adds a delete marker
    -> file.txt appears gone in the console
    -> all previous versions still exist
    -> restore by deleting the delete marker

To permanently delete a specific version, you must explicitly delete that version ID.

> 💡 **Tip:** Versioning protects against two threats — accidental overwrites (restore a previous version) and accidental deletes (restore by removing the delete marker).

### S3 Replication

Replication automatically copies objects from one S3 bucket to another in the background.

#### Two types of replication

**CRR — Cross-Region Replication**

Source bucket and destination bucket are in different AWS regions.

    Source: s3://company-data (eu-west-1)
        |
        | async replication
        v
    Destination: s3://company-data-backup (us-east-1)

Use cases:
* Compliance — regulations require data stored in a specific region
* Lower latency — serve users in different regions from a nearby bucket
* Replication across AWS accounts

**SRR — Same-Region Replication**

Source and destination are in the same region.

Use cases:
* Log aggregation — combine logs from multiple buckets into one central bucket
* Live replication between production and test accounts
* Backup within the same region

#### Requirements

* Versioning must be enabled on **both** the source and destination bucket
* Proper IAM permissions must be given to S3 to perform the copying
* Buckets can be in different AWS accounts — cross-account replication is supported
* Copying is **asynchronous** — happens in the background, not instant

#### Important replication rules

**Only new objects are replicated after enabling**

    Before replication enabled:
      file1.txt  (already exists - NOT replicated)
      file2.txt  (already exists - NOT replicated)

    Enable replication

    Upload file3.txt  -> replicated
    Upload file4.txt  -> replicated

To replicate existing objects, use **S3 Batch Replication** — a separate manual process.

**Delete behaviour**

* Delete markers can optionally be replicated — you choose whether to enable this
* Deletions with a specific version ID are **never replicated** — this prevents malicious or accidental permanent deletes from propagating

**No chaining**

    Bucket A -> replicates to -> Bucket B -> replicates to -> Bucket C

    If you upload to Bucket A:
      Object reaches Bucket B   (direct replication - works)
      Object does NOT reach Bucket C  (no chaining - does not work)

Objects only travel one hop. If you need A to reach C, set up a direct replication rule from A to C.

### Storage Classes and Lifecycle Rules

S3 has multiple storage classes with different costs and retrieval characteristics. Choosing the right class saves significant money.

#### Durability vs Availability — understand the difference

**Durability** — will your data survive? Same for ALL storage classes.

    99.999999999% (11 nines)
    Store 10 million objects -> expect to lose 1 object every 10,000 years
    Durability is never a reason to choose one class over another

**Availability** — can you access it right now? This varies by class and is the real differentiator.

#### Storage class comparison

| Storage Class | Availability | Min Billing | Retrieval | Best For |
|---|---|---|---|---|
| S3 Standard | 99.99% | None | Free | Frequently accessed data |
| S3 Standard-IA | 99.9% | 30 days | Per GB | Backups, DR — infrequent but rapid access |
| S3 One Zone-IA | 99.5% | 30 days | Per GB | Recreatable data — single AZ only |
| S3 Glacier Instant | 99.9% | 90 days | Per GB | Quarterly access — millisecond retrieval |
| S3 Glacier Flexible | 99.99% | 90 days | Per GB (bulk free) | Annual access — hours retrieval |
| S3 Glacier Deep Archive | 99.99% | 180 days | Per GB | 7-10 year archives — 12-48h retrieval |
| S3 Intelligent-Tiering | 99.9% | None | None | Unknown or changing access patterns |
| S3 Express One Zone | 99.95% | None | Free | Ultra-low latency — ML, HPC, analytics |

#### S3 Standard

* Default storage class
* Stored across minimum 3 Availability Zones
* Millisecond latency, high throughput
* Can survive 2 concurrent AZ failures
* Use for: active data, big data analytics, content distribution, gaming

#### S3 Standard-IA (Infrequent Access)

* Data accessed less than once a month but must be available immediately when needed
* Lower storage cost than Standard
* You pay a per-GB retrieval fee when you access data
* Minimum billing duration: 30 days
* Use for: disaster recovery files, backups

#### S3 One Zone-IA

* Stored in only ONE Availability Zone
* If that AZ is destroyed, data is permanently lost
* Cheapest IA option
* Minimum billing duration: 30 days
* Use for: secondary backup copies, data that can be recreated

> ⚠️ **Security:** Never use One Zone-IA for data you cannot afford to lose. If the AZ fails, there is no recovery.

#### S3 Glacier Instant Retrieval

* Low-cost archival storage
* Retrieval time: milliseconds — same speed as Standard
* Minimum billing duration: 90 days
* Use for: data accessed once a quarter that needs instant access when requested

#### S3 Glacier Flexible Retrieval

* Lower cost archival storage
* Three retrieval options — you choose based on urgency and cost:

| Option | Time | Cost |
|---|---|---|
| Expedited | 1 to 5 minutes | Paid |
| Standard | 3 to 5 hours | Paid |
| Bulk | 5 to 12 hours | Free |

* Minimum billing duration: 90 days
* Use for: long-term backups, compliance archives accessed rarely

#### S3 Glacier Deep Archive

* Lowest cost storage in all of S3
* Two retrieval options:

| Option | Time |
|---|---|
| Standard | 12 hours |
| Bulk | 48 hours |

* Minimum billing duration: 180 days
* Use for: regulatory archives (7-10 year retention), replacing physical tape backups

#### Understanding minimum billing duration

Minimum billing is a billing rule — not a storage restriction.

    If you store a file for 1 day and delete it,
    you are still charged for 90 days (Glacier) or 180 days (Deep Archive)
    AWS discourages short-term use of these classes with this rule

#### S3 Intelligent-Tiering

S3 monitors how often you access each object and moves it automatically between tiers based on actual usage. No retrieval charges apply.

| Tier | Trigger | Type |
|---|---|---|
| Frequent Access | Default on upload | Automatic |
| Infrequent Access | Not accessed for 30 days | Automatic |
| Archive Instant Access | Not accessed for 90 days | Automatic |
| Archive Access | Configurable 90 to 700+ days | Optional |
| Deep Archive Access | Configurable 180 to 700+ days | Optional |

* Small monthly monitoring and auto-tiering fee per object
* No retrieval fee
* Use for: data with unpredictable or changing access patterns

#### S3 Express One Zone

* Highest performance storage class in S3
* Stored in a single AZ in a **Directory Bucket**
* Handles 100,000s of requests per second
* Single-digit millisecond latency — up to 10x faster than S3 Standard
* Up to 50% lower cost than S3 Standard for request-heavy workloads
* Durability: 99.9999999999% | Availability: 99.95%

Bucket naming format:

    <name>--<region>--<az>--x-s3
    Example: myapp--use1--az4--x-s3

Use for: AI and ML training, financial modeling, HPC, media processing. Best integrated with SageMaker, Athena, EMR, Glue.

#### Moving between storage classes — Lifecycle Rules

You can move objects between classes manually or automatically using Lifecycle Rules.

![S3 Lifecycle Diagram](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774736439/uploads/twcqmces5mwlszf4ek0c.png)

The general direction of movement from most to least active:

    Standard -> Standard-IA -> Intelligent-Tiering -> One Zone-IA
    -> Glacier Instant -> Glacier Flexible -> Glacier Deep Archive

**Intelligent-Tiering vs Lifecycle Rules**

| | Intelligent-Tiering | Lifecycle Rules |
|---|---|---|
| How it works | Watches actual usage and moves automatically | You define rules that run on a fixed schedule |
| Based on | Real access behaviour | Age of object |
| Best for | Unpredictable patterns | Predictable patterns (logs, backups) |

#### Lifecycle Rule actions

**Transition Actions** — move objects to a cheaper storage class after a set number of days

    After 60 days  -> move to Standard-IA
    After 6 months -> move to Glacier Flexible Retrieval
    After 1 year   -> move to Glacier Deep Archive

**Expiration Actions** — automatically delete objects after a set time

    After 365 days -> delete access logs
    After 90 days  -> delete old object versions (if versioning enabled)
    After 7 days   -> delete incomplete multi-part uploads (stops cost leaks)

**Rule targeting** — rules can target a specific prefix or specific object tags

    Prefix: s3://my-bucket/logs/*    (only log files)
    Tag:    Department = Finance      (only Finance-tagged objects)

#### Lifecycle scenario 1 — image thumbnails

    Problem:
      EC2 app creates thumbnails when users upload profile photos
      Thumbnails can be recreated easily
      Need fast access for 60 days
      After 60 days, 6-hour retrieval is acceptable
      Source images must be instantly accessible for 60 days, then archivable

    Solution:
      Source images  -> S3 Standard
                     -> Lifecycle: transition to Glacier Flexible after 60 days

      Thumbnails     -> S3 One Zone-IA (cheap, recreatable, no multi-AZ needed)
                     -> Lifecycle: Expiration (delete) after 60 days

#### Lifecycle scenario 2 — deleted file recovery

    Problem:
      Company rule: recover deleted files instantly for 30 days
      From day 30 to day 365: recovery within 48 hours is acceptable

    Solution:
      Enable S3 Versioning
        -> Deleted objects become delete markers, not gone

      Transition noncurrent versions to Standard-IA after 30 days
        -> They are not live, cheaper storage is fine

      Transition noncurrent versions to Glacier Deep Archive after that
        -> 48-hour retrieval is acceptable, archive pricing saves cost

#### S3 Analytics — Storage Class Analysis

Before writing lifecycle rules, run S3 Analytics to understand your actual access patterns.

    S3 Bucket -> S3 Analytics -> CSV report updated daily

* Gives recommendations for transitioning from Standard to Standard-IA only
* Does NOT work for One Zone-IA or Glacier
* Takes 24 to 48 hours to start producing data
* Best practice: run Analytics first, then build lifecycle rules from real data

### S3 Performance

S3 is fast by default and scales automatically. Performance improvements come from parallelization.

    The core idea:
      Multiple prefixes  = parallel requests
      Multi-part upload  = parallel upload
      Transfer Acceleration = optimized network path
      Byte-range fetch   = parallel download

#### Baseline performance

S3 automatically scales to high request rates with no configuration needed.

* Latency: 100 to 200 milliseconds
* **3,500 PUT / COPY / POST / DELETE** requests per second per prefix
* **5,500 GET / HEAD** requests per second per prefix
* No limit on the number of prefixes in a bucket

#### Prefixes and throughput scaling

A prefix is the folder path inside the bucket:

    bucket/folder1/sub1/     <- one prefix
    bucket/folder1/sub2/     <- another prefix
    bucket/photos/2024/      <- another prefix

Each prefix gets its own independent request limit. Spread your objects across multiple prefixes to multiply throughput.

    1 prefix   =  5,500 GET/sec
    4 prefixes = 22,000 GET/sec
    10 prefixes = 55,000 GET/sec

#### Multi-part upload

Breaks a large file into smaller parts and uploads all parts in parallel.

* **Recommended** for files larger than 100 MB
* **Required** for files larger than 5 GB

    Without multi-part:
    [entire 5GB file] -> S3      sequential, slow, restart from zero if it fails

    With multi-part:
    [Part 1] -> S3
    [Part 2] -> S3    all at the same time, much faster
    [Part 3] -> S3
    [Part 4] -> S3
    S3 assembles all parts automatically

Benefits:
* Faster uploads through parallel transfer
* If one part fails, retry only that part — not the entire file
* Can pause and resume large uploads

#### S3 Transfer Acceleration

Routes uploads through the nearest AWS Edge Location, then through AWS's private high-speed network to the destination bucket.

    Without Transfer Acceleration:
    You (India) -------- public internet (slow, congested) --------> S3 (us-east-1)

    With Transfer Acceleration:
    You (India) -> Edge Location (nearby) -> AWS private network -> S3 (us-east-1)
                   short fast upload         fast, no congestion

* AWS has 400+ Edge Locations worldwide — one is always nearby
* Compatible with multi-part upload
* You pay a small per-GB fee
* Use when uploading from a different continent or distant region
* No benefit when source and bucket are in the same region

#### S3 Byte-Range Fetches

![S3 Byte-Range Fetches](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774736560/uploads/ocmsr52jrsb9nunpwsjp.png)

Request only a specific byte range of a file instead of downloading the entire object.

**Use case 1 — Faster downloads through parallelization**

    Without byte-range:
    [entire file] -> You         sequential, slow

    With byte-range:
    [bytes 0-1000]    -> You
    [bytes 1001-2000] -> You     all in parallel, much faster
    [bytes 2001+]     -> You

**Use case 2 — Read only what you need**

    File size: 500 MB
    You need: only the first 1 KB header

    Without byte-range: download 500 MB, extract 1 KB
    With byte-range: request first 1 KB only — done instantly

**Resilience benefit**

If a download fails midway, retry only the failed byte range. Without byte-range, you restart the entire download.

### S3 Event Notifications

S3 can automatically notify other AWS services whenever something happens in a bucket — a file is uploaded, deleted, restored from Glacier, or replicated.

![S3 Event Notifications](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737078/uploads/nwbmyp213iebdbwcivo0.png)

#### Common events you can react to

* `S3:ObjectCreated` — a new object was uploaded
* `S3:ObjectRemoved` — an object was deleted
* `S3:ObjectRestore` — an object was restored from Glacier
* `S3:Replication` — replication events (failed, exceeded threshold, etc.)

#### Key facts

* You can filter events by object name pattern — for example, only trigger on `.jpg` files
* You can create as many event rules as you need on the same bucket
* Events are typically delivered in seconds — occasionally can take up to a minute

#### Three direct destinations

S3 can send events directly to three services:

| Destination | Use |
|---|---|
| SNS | Send notification to email, SMS, HTTP endpoints, or fan out to multiple subscribers |
| SQS | Put message in a queue for async processing by consumers |
| Lambda | Invoke a function immediately to process the event |

You can have multiple rules on the same bucket each going to different destinations simultaneously.

**Real example:**

    User uploads photo to S3
      -> S3:ObjectCreated event fires
      -> Lambda function triggered
      -> Lambda generates thumbnail automatically
      -> No polling, no manual work needed

#### EventBridge integration — advanced routing

S3 can also send all events to Amazon EventBridge, which routes them further.

    S3 Bucket -> EventBridge -> Lambda
                            -> SNS
                            -> SQS
                            -> Kinesis Streams
                            -> Kinesis Firehose
                            -> Step Functions
                            -> and 13 more AWS services

EventBridge advantages over direct destinations:
* Advanced filtering using JSON rules — filter by metadata, object size, file name pattern
* Send the same event to multiple destinations simultaneously
* Archive events and replay them later for debugging or audit
* More reliable delivery guarantees

> 💡 **Tip:** Use direct destinations (SNS/SQS/Lambda) for simple cases. Use EventBridge when you need complex routing, multiple consumers, or event archiving and replay.

#### IAM Permissions for Event Destinations

For S3 to deliver events to SNS, SQS, or Lambda, each destination must have a resource policy explicitly allowing S3 to send to it.

![IAM Permissions for S3 Events](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737143/uploads/i1jcikdhk4u4acvvptaq.png)

Every resource policy follows the same structure:

* Principal: `s3.amazonaws.com`
* Action: the specific operation for that service
* Condition: restrict to your specific bucket ARN

**SNS — allow S3 to publish**

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "s3.amazonaws.com" },
  "Action": "SNS:Publish",
  "Resource": "arn:aws:sns:region:account-id:your-topic",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:s3:::your-bucket" }
  }
}
```

**SQS — allow S3 to send messages**

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "s3.amazonaws.com" },
  "Action": "SQS:SendMessage",
  "Resource": "arn:aws:sqs:region:account-id:your-queue",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:s3:::your-bucket" }
  }
}
```

**Lambda — allow S3 to invoke the function**

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "s3.amazonaws.com" },
  "Action": "lambda:InvokeFunction",
  "Resource": "arn:aws:lambda:region:account-id:function:your-function",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:s3:::your-bucket" }
  }
}
```

> 📌 **Remember:** Without the resource policy on the destination, S3 cannot deliver the event. The S3-side configuration alone is not enough.

##### Hands-on setup steps

1. Create an SQS queue
2. Go to the queue Access Policy and edit it — paste an SQS resource policy allowing `s3.amazonaws.com`
3. Go to your S3 bucket, create an Event Notification, point it to the SQS queue
4. To test: go to SQS, click Send and Receive Messages, then Poll for Messages
5. Upload any object to S3 — the message appears in the queue automatically

---

### Requester Pays

By default the bucket owner pays for all storage costs and all data transfer costs when someone downloads data. Requester Pays shifts the download cost to whoever is downloading.

    Standard Bucket:
      Owner pays -> storage cost
      Owner pays -> networking/data transfer cost
      Requester  -> pays nothing

    Requester Pays Bucket:
      Owner pays -> storage cost only
      Requester  -> pays their own networking/data transfer cost

#### When to use it

* Sharing large datasets with other AWS accounts — research data, public datasets, analytics data
* You do not want to absorb the bandwidth costs of other organizations downloading your data

#### Important requirement

The requester must be **authenticated in AWS**. Anonymous access is not allowed on Requester Pays buckets — AWS needs to know which account to bill.

---

### S3 Batch Operations

Batch Operations lets you perform the same action on thousands or millions of existing S3 objects in a single job — without writing scripts or managing retries yourself.

#### What you can do

* Modify object metadata and properties
* Copy objects between S3 buckets
* Encrypt objects that are currently unencrypted
* Modify ACLs and tags on objects
* Restore objects from S3 Glacier
* Invoke a Lambda function to run custom code on each object

#### How it works

    Step 1: S3 Inventory generates a full list of objects in your bucket
         |
    Step 2: Athena (optional) filters the list
            (e.g. only .jpg files, only objects tagged Department=Finance)
         |
    Step 3: You define the operation and create the Batch Operations job
         |
    Step 4: S3 Batch Operations runs the job across all matching objects
         |
    Step 5: Job completes
            -> progress tracked automatically
            -> failed objects retried automatically
            -> completion notification sent
            -> report generated

#### What Batch Operations manages for you

* Automatic retries on failed objects
* Progress tracking throughout the job
* Completion notifications
* Detailed report when the job finishes

You do not need any external scripts or error handling.

#### Real example

You have 500,000 images in S3 stored without encryption. A new compliance requirement says all objects must be encrypted.

    Without Batch Operations: write code, loop through every file, manage failures manually
    With Batch Operations:
      1. Use S3 Inventory to get the full object list
      2. Create a Batch Operations job with the encrypt action
      3. S3 runs it automatically across all 500,000 objects
      4. Receive a completion report when done

> 📌 **Remember:** Batch Operations works on existing objects only. It is not for new uploads. Use Lifecycle Rules for automating actions on new objects over time.

---

### S3 Storage Lens

Storage Lens is an organization-wide analytics dashboard that gives you visibility into your S3 usage, costs, security gaps, and efficiency across every account, every region, and every bucket in your AWS Organization.

![S3 Storage Lens](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737284/uploads/f1uxwoxf2cr5pqyoe1yi.png)

#### What it does

* Analyzes all S3 buckets across your entire AWS organization
* Identifies cost waste — unused files, incomplete uploads, old versions
* Flags security issues — buckets without encryption, versioning, or replication
* Tracks usage trends over time
* Export metrics daily to an S3 bucket as CSV or Parquet for long-term analysis

#### The default dashboard

* Pre-configured by AWS — available immediately with no setup
* Shows multi-region and multi-account data in one view
* Cannot be deleted but can be disabled
* You can also create custom dashboards

#### Metrics categories

**Summary Metrics**
* Total storage, total object count, bucket count
* Identify fastest-growing buckets and prefixes
* Identify unused buckets

**Cost-Optimization Metrics**
* Files that could move to cheaper storage classes
* Incomplete multipart uploads consuming storage
* Old object versions taking up space and costing money
* `NonCurrentVersionStorageBytes`, `IncompleteMultipartUploadStorageBytes`

**Data-Protection Metrics**
* Which buckets have versioning enabled
* Which buckets have encryption enabled
* Which buckets have replication configured
* Which buckets have MFA Delete enabled
* `VersioningEnabledBucketCount`, `SSEKMSEnabledBucketCount`, `CrossRegionReplicationRuleCount`

**Access-Management Metrics**
* Object ownership settings across buckets
* `ObjectOwnershipBucketOwnerEnforcedBucketCount`

**Activity Metrics**
* How storage is being requested
* `AllRequests`, `GetRequests`, `PutRequests`, `ListRequests`, `BytesDownloaded`

**Performance Metrics**
* Which buckets have Transfer Acceleration enabled
* `TransferAccelerationEnabledBucketCount`

**Detailed Status Code Metrics**
* HTTP response codes across all requests
* `200OKStatusCount`, `403ForbiddenErrorCount`, `404NotFoundErrorCount`

**Event Metrics**
* Which buckets have Event Notifications configured
* `EventNotificationEnabledBucketCount`

#### Free vs Paid

| Feature | Free | Paid (Advanced) |
|---|---|---|
| Metrics | 28 basic usage metrics | All metrics including activity, cost, prefix-level |
| Data retention | 14 days | 15 months |
| Recommendations | No | Yes |
| CloudWatch integration | No | Yes (additional charge) |
| Prefix-level insights | No | Yes |

> 📌 **Remember:** Storage Lens is visibility and recommendations only. It does not automatically move, delete, or fix anything. You act on the recommendations yourself.

---

### S3 Security — Encryption

You can encrypt objects in S3 using four different methods. Understanding which to use depends on who controls the keys and what your compliance requirements are.

#### The four encryption methods

| Method | Who manages keys | HTTPS required | Default |
|---|---|---|---|
| SSE-S3 | AWS fully | No | Yes — enabled on all new buckets |
| SSE-KMS | AWS KMS (you control) | No | No |
| SSE-C | You (outside AWS) | Yes — mandatory | No |
| Client-Side | You fully | No | No |

#### SSE-S3 — S3 Managed Keys

AWS manages everything. You do nothing.

* Encryption algorithm: AES-256
* **Enabled by default on all new buckets and new objects**
* Header to set on upload: `"x-amz-server-side-encryption": "AES256"`

    You upload file
      -> S3 encrypts using its own managed key
      -> stored encrypted

    You download file
      -> S3 decrypts automatically
      -> you get the file

Key never leaves AWS. You never see or touch it. Use when you want basic encryption with no key management overhead.

#### SSE-KMS — KMS Managed Keys

Keys are stored and managed in AWS KMS (Key Management Service). You control who can use the keys and every usage is logged in CloudTrail.

* Header to set on upload: `"x-amz-server-side-encryption": "aws:kms"`

    You upload file
      -> S3 asks KMS for a data key
      -> KMS provides the key
      -> S3 encrypts and stores the file

    You download file
      -> S3 asks KMS to decrypt
      -> KMS checks IAM permissions
      -> KMS provides decrypt key
      -> S3 returns the file

Use when you need a full audit trail of who encrypted and decrypted what, or when compliance requires user-controlled key rotation.

##### SSE-KMS limitation — KMS quota

Every upload calls `GenerateDataKey` on KMS. Every download calls `Decrypt` on KMS.

KMS has request quotas:
* 5,500 requests/second (some regions)
* 10,000 requests/second (some regions)
* 30,000 requests/second (some regions)

High-throughput S3 workloads can hit this limit and get throttled. Fix: request a quota increase via the Service Quotas Console.

#### SSE-C — Customer Provided Keys

You manage keys entirely outside of AWS. AWS uses your key to encrypt, then immediately discards it — AWS never stores your key.

* **HTTPS is mandatory** — your key travels in the HTTP header and must be protected in transit
* You must send the encryption key in the header with every single request (upload and download)

    Upload:
      You send file + your key (in HTTPS header)
      -> S3 encrypts using your key
      -> S3 discards your key immediately
      -> stores the encrypted file

    Download:
      You send request + your key (in HTTPS header)
      -> S3 decrypts using your key
      -> S3 discards your key immediately
      -> returns the file

> ⚠️ **Security:** If you lose your key, you permanently lose access to all data encrypted with it. AWS cannot help you recover it.

#### Client-Side Encryption

You encrypt the file yourself before uploading. S3 stores an already-encrypted blob and has no knowledge of the content.

    You encrypt file yourself (using AWS S3 Client-Side Encryption Library or your own)
      -> upload encrypted bytes to S3
      -> S3 stores it (no idea what is inside)

    Download encrypted bytes from S3
      -> you decrypt it yourself with your key
      -> get original file

Use when data must be encrypted before it ever leaves your network. S3 never sees your plaintext data at any point.

#### Encryption in transit — SSL/TLS

S3 exposes two endpoints:
* **HTTP endpoint** — not encrypted in transit
* **HTTPS endpoint** — encrypted in transit (SSL/TLS)

HTTPS is recommended. HTTPS is **mandatory** for SSE-C.

**Force HTTPS only with a bucket policy:**

Deny any request where `aws:SecureTransport` is `false`:

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
  "Condition": {
    "Bool": { "aws:SecureTransport": "false" }
  }
}
```

This blocks all HTTP requests. Only HTTPS requests go through.

#### Default encryption vs bucket policies

* SSE-S3 is applied automatically to all new objects — you do not need to do anything
* You can override default encryption per upload using specific headers (SSE-KMS or SSE-C)
* Bucket policies are evaluated **before** default encryption applies
* A bucket policy can enforce encryption by denying any PutObject request without encryption headers

#### Quick decision guide

    Do you want to manage keys?
      No  -> SSE-S3 (default, zero overhead)

      Yes
        Need audit trail in CloudTrail?     -> SSE-KMS
        Keys must stay outside AWS?         -> SSE-C
        Encrypt before data leaves network? -> Client-Side

---

### CORS — Cross-Origin Resource Sharing

CORS is a browser security mechanism that controls whether a web page on one origin can request resources from a different origin.

#### What is an origin

    Origin = Protocol + Domain + Port

    https://example.com:443
      ^          ^        ^
    protocol   domain   port

All three must match exactly for two URLs to be the same origin.

    Same origin:      http://example.com/app1  and  http://example.com/app2
    Different origin: http://example.com       and  http://other.example.com
    Different origin: https://example.com      and  http://example.com   (different protocol)
    Different origin: http://example.com       and  http://example.com:8080  (different port)

#### How CORS works

    Step 1 — Browser sends a preflight request (OPTIONS method)
      OPTIONS /
      Host: www.other.com
      Origin: https://www.example.com
      "Am I allowed to fetch from you?"

    Step 2 — Server responds with CORS headers
      Access-Control-Allow-Origin: https://www.example.com
      Access-Control-Allow-Methods: GET, PUT, DELETE
      "Yes, that origin is allowed"

    Step 3 — Browser makes the actual request
      If preflight approved -> real request goes through
      If preflight denied   -> browser blocks the request

> 📌 **Remember:** CORS is a browser security mechanism. It does not apply to server-to-server communication — only browser-initiated requests are affected.

#### CORS in S3

If a browser loads a web page from one S3 bucket and that page tries to fetch resources (images, files, data) from a different S3 bucket, that is a cross-origin request. The browser will block it unless CORS is configured on the second bucket.

    Bucket 1 (hosts index.html)  ->  fetches  ->  Bucket 2 (images/files)
         ^                                              ^
       origin 1                                    origin 2
                                          CORS must be configured here

#### How to fix it

Configure CORS on the bucket being requested from (the second bucket):

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedOrigins": ["http://bucket1.s3-website-us-east-1.amazonaws.com"],
    "ExposeHeaders": []
  }
]
```

To allow any origin (for fully public assets only):

```json
"AllowedOrigins": ["*"]
```

---

### S3 MFA Delete

MFA Delete requires a valid MFA code before anyone can permanently delete an object version or suspend versioning on a bucket.

#### Requirements

* Versioning must be enabled on the bucket before MFA Delete can be turned on
* Only the **root account** can enable or disable MFA Delete — IAM users cannot, even administrators
* Cannot be enabled through the console — CLI or API only

#### When MFA is required vs not required

| Action | MFA Required |
|---|---|
| Permanently delete a specific object version | Yes |
| Suspend versioning on the bucket | Yes |
| Enable versioning | No |
| List deleted versions | No |
| Add a delete marker (soft delete) | No |

#### How it works

    Without MFA Delete:
      You delete object -> gone immediately

    With MFA Delete:
      You delete object
        -> system requires MFA code
        -> enter 6-digit code from your device
        -> deletion proceeds
        -> wrong or missing code -> deletion blocked

#### Enable via CLI (root credentials required)

```bash
aws s3api put-bucket-versioning \
  --bucket YOUR-BUCKET-NAME \
  --versioning-configuration Status=Enabled,MFADelete=Enabled \
  --mfa "arn:aws:iam::ACCOUNT-ID:mfa/root-account-mfa-device MFA-CODE" \
  --profile root-profile
```

Replace `MFA-CODE` with the live 6-digit code from your MFA device at the moment of running the command.

---

### S3 Access Logs

S3 Access Logs record every request made to an S3 bucket — authorized or denied, from any account — for audit and analysis purposes.

#### How it works

    User makes request to Monitored Bucket
         |
         | S3 logs the request
         v
    Logging Bucket (separate bucket, same region)

Log files are delivered within a few hours — not real-time.

#### What gets logged

Each log record includes: requester account, IP address, bucket name, request time, operation (GET/PUT/DELETE), HTTP status code, and error code if applicable.

#### Key rules

* The logging bucket must be in the **same region** as the monitored bucket
* Logs can be analyzed using Amazon Athena — query with SQL without downloading anything
* All requests are logged including denied ones — useful for security investigations

#### Critical warning — the logging loop

Never set the logging bucket to be the same as the monitored bucket.

    What happens if you do:
      Upload file -> S3 logs it -> log file is an upload
      -> S3 logs that -> another log file -> another upload
      -> never stops

    Result: bucket grows uncontrollably, millions of files, massive unexpected AWS bill

    Correct setup:
      Bucket A (your app bucket)  ->  logs to  ->  Bucket B (dedicated logging bucket)

> 🔴 **Common mistake:** Setting the logging bucket and the monitored bucket to the same bucket. This is a classic exam trap and a real-world disaster. Always use two separate buckets.

---

### S3 Pre-Signed URLs

A pre-signed URL gives temporary access to a specific private S3 object — for download or upload — without making the bucket public or creating IAM credentials for the requester.

![S3 Pre-Signed URLs](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737577/uploads/bfl3kpcvgmiulq0sism7.png)

#### How it works

You generate a URL signed with your own credentials. The URL embeds which object, which operation, and when it expires. Anyone with the URL can use it until it expires.

    You (bucket owner) generate a pre-signed URL
      -> URL contains: object path + operation + expiry + your signature
      -> Share URL with the user
      -> User uses URL to access the object directly
      -> URL expires after the set time

The pre-signed URL inherits your permissions. If you have access to the object, the URL grants that same access temporarily.

#### Expiration limits

| Method | Max Expiry |
|---|---|
| S3 Console | 720 minutes (12 hours) |
| AWS CLI | 604800 seconds (7 days) via `--expires-in` parameter |
| AWS SDK | Depends on the credential type used to sign |

#### Common use cases

* Allow logged-in users to download a premium video from a private S3 bucket — generate a URL per user per session
* Let a specific user upload a file to a precise location in S3 without giving them permanent access
* Dynamically generate time-limited download links in your application

```bash
### Generate a pre-signed URL via CLI (expires in 1 hour)
aws s3 presign s3://my-bucket/my-file.pdf --expires-in 3600
```

---

### S3 Object Lock and Glacier Vault Lock

Both features implement the WORM model — Write Once Read Many. Once data is written, it cannot be modified or deleted for a specified period.

#### S3 Object Lock

Block deletion or overwriting of an object version for a set time period.

**Requirement:** Versioning must be enabled before Object Lock can be used.

##### Two retention modes

| Mode | Who can override | Use case |
|---|---|---|
| Compliance | Nobody — not even the root user | Strict regulatory requirements |
| Governance | Users with special `s3:BypassGovernanceRetention` permission | Internal business policies |

##### Two retention settings

**Retention Period** — protects the object for a fixed number of days or years.
* In Compliance mode, the period cannot be shortened by anyone
* In Governance mode, users with special permission can shorten or remove it

**Legal Hold** — protects the object indefinitely with no expiry date.
* No connection to a retention period — independent protection
* Can be placed or removed by users who have the `s3:PutObjectLegalHold` permission

#### Glacier Vault Lock

A permanent, immutable WORM policy applied to a Glacier vault.

    Create Vault Lock Policy -> Lock it -> Policy is frozen forever

* Once locked, the policy cannot be changed or deleted by anyone — including root
* Used for regulatory requirements that mandate data retention for fixed periods (financial records for 7 years, medical records for 10 years)

##### Object Lock vs Vault Lock

| | S3 Object Lock | Glacier Vault Lock |
|---|---|---|
| Applied to | Individual object versions | Entire Glacier vault |
| Modes | Compliance and Governance | WORM only |
| Modifiable after locking | Governance mode can be adjusted | Never — completely immutable |
| Requires | Versioning enabled | Nothing additional |

---

### S3 Access Points

Access Points simplify security management for large S3 buckets shared by multiple teams or applications.

![S3 Access Points](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737673/uploads/aivdip6jfqquzkx49wt1.png)

#### The problem they solve

When multiple teams share one S3 bucket, the bucket policy becomes large and complex to manage.

    One S3 bucket -> one bucket policy managing Finance + Sales + Analytics access
    -> hard to read, hard to audit, easy to make mistakes

#### How Access Points work

Each Access Point has its own DNS name and its own simple policy scoped to one team or application.

    S3 Bucket
      |-- Finance Access Point   -> policy: R/W on /finance/* prefix only
      |-- Sales Access Point     -> policy: R/W on /sales/* prefix only
      |-- Analytics Access Point -> policy: Read-only on entire bucket

Each team uses their own Access Point endpoint. The central bucket policy stays simple. Each team's policy lives in their own Access Point.

#### VPC Origin Access Points

An Access Point can be restricted to only be accessible from within a VPC — not from the internet.

    EC2 (private subnet) -> VPC Endpoint -> Access Point (VPC Origin) -> S3 Bucket

All traffic stays inside the AWS private network. The EC2 instance can reach S3 without a NAT Gateway or internet access.

##### Requirements for VPC Origin

* Create a VPC Endpoint (Gateway or Interface type)
* The VPC Endpoint Policy must allow access to both the target bucket and the Access Point
* Set the Access Point to VPC Origin

**VPC Endpoint Policy example:**

```json
{
  "Principal": "*",
  "Action": ["s3:GetObject"],
  "Effect": "Allow",
  "Resource": [
    "arn:aws:s3:::my-bucket/*",
    "arn:aws:s3:us-east-1:123456789012:accesspoint/my-vpc-ap/object/*"
  ]
}
```

##### Benefits

* Private subnet EC2 accesses S3 without NAT Gateway — saves cost
* Traffic never leaves the AWS network — more secure
* Each team or application gets clean, isolated access control

---

### S3 Object Lambda

S3 Object Lambda lets you transform S3 objects on the fly using a Lambda function before they are returned to the requesting application — without modifying the original stored file.

#### The problem it solves

Different applications often need different versions of the same data. Without Object Lambda you would need to store multiple copies — the original, a redacted version, an enriched version, a converted version. This wastes storage and creates sync problems.

    Without Object Lambda:
      Store original + redacted copy + enriched copy + converted copy
      = multiple copies, extra cost, must keep all in sync manually

    With Object Lambda:
      Store ONE original
      Transform dynamically on retrieval based on who is requesting
      = one copy, no duplication, always in sync

#### How it works

    Application requests object
         |
         v
    S3 Object Lambda Access Point
         |
         v
    Lambda function transforms the object
         |
         v
    Modified object returned to the application

    Original file in S3 is never touched or modified

#### Real example — one bucket, three different outputs

    S3 Bucket (original customer records)
      |
      |-- E-commerce Application     -> gets full original object (all data)
      |
      |-- Analytics Application      -> Redacting Lambda removes PII before returning
      |                                 (email, SSN, phone hidden for privacy compliance)
      |
      |-- Marketing Application      -> Enriching Lambda adds loyalty data from a database
                                        (purchase history + loyalty points + customer tier)

All three read from the same single object in S3. The original never changes.

#### Common use cases

* **Data privacy** — redact PII (names, emails, SSNs) for analytics teams
* **Format conversion** — store as XML, return JSON to one app and CSV to another
* **Data enrichment** — combine stored data with real-time data from external sources
* **Image customization** — return watermarked images to free users, clean originals to premium users

> 📌 **Remember:** S3 Object Lambda requires an Object Lambda Access Point in addition to a regular S3 Access Point. You need both. The original object in S3 is never modified — transformation happens only during retrieval.

---

### Hands-on Lab

This lab covers the core S3 operations — create a bucket, upload objects, enable versioning, set up a lifecycle rule, and configure an event notification.

#### Step 1 — Create a bucket

```bash
### Create a bucket in ap-south-1 (Mumbai)
aws s3api create-bucket \
  --bucket my-s3-lab-bucket-2024 \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

#### Step 2 — Upload objects

```bash
### Upload a single file
aws s3 cp myfile.txt s3://my-s3-lab-bucket-2024/

### Upload an entire directory
aws s3 cp ./my-folder/ s3://my-s3-lab-bucket-2024/my-folder/ --recursive

### List objects in the bucket
aws s3 ls s3://my-s3-lab-bucket-2024/
```

#### Step 3 — Enable versioning

```bash
### Enable versioning on the bucket
aws s3api put-bucket-versioning \
  --bucket my-s3-lab-bucket-2024 \
  --versioning-configuration Status=Enabled

### Upload the same file again to create version 2
aws s3 cp myfile.txt s3://my-s3-lab-bucket-2024/

### List all versions of the object
aws s3api list-object-versions \
  --bucket my-s3-lab-bucket-2024 \
  --prefix myfile.txt
```

#### Step 4 — Test delete with versioning

```bash
### Delete the object (creates a delete marker - object not actually gone)
aws s3 rm s3://my-s3-lab-bucket-2024/myfile.txt

### Verify: object appears gone but versions still exist
aws s3api list-object-versions \
  --bucket my-s3-lab-bucket-2024 \
  --prefix myfile.txt

### Restore: get the delete marker ID from the output above, then remove it
aws s3api delete-object \
  --bucket my-s3-lab-bucket-2024 \
  --key myfile.txt \
  --version-id DELETE-MARKER-VERSION-ID
```

#### Step 5 — Create a lifecycle rule

```bash
### Create lifecycle.json
cat > lifecycle.json << 'EOF'
{
  "Rules": [
    {
      "ID": "move-to-ia-then-glacier",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 }
    }
  ]
}
EOF

### Apply the lifecycle rule
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-s3-lab-bucket-2024 \
  --lifecycle-configuration file://lifecycle.json

### Verify the rule was applied
aws s3api get-bucket-lifecycle-configuration \
  --bucket my-s3-lab-bucket-2024
```

#### Step 6 — Set up event notification to SQS

```bash
### First create an SQS queue and note its ARN
### Then create notification.json
cat > notification.json << 'EOF'
{
  "QueueConfigurations": [
    {
      "QueueArn": "arn:aws:sqs:ap-south-1:ACCOUNT-ID:my-s3-events-queue",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            { "Name": "suffix", "Value": ".jpg" }
          ]
        }
      }
    }
  ]
}
EOF

### Apply event notification config
aws s3api put-bucket-notification-configuration \
  --bucket my-s3-lab-bucket-2024 \
  --notification-configuration file://notification.json

### Test: upload a .jpg file and check your SQS queue for the notification
aws s3 cp test-image.jpg s3://my-s3-lab-bucket-2024/
```

#### Step 7 — Generate a pre-signed URL

```bash
### Generate a pre-signed URL valid for 1 hour (3600 seconds)
aws s3 presign s3://my-s3-lab-bucket-2024/myfile.txt --expires-in 3600

### The output is a long URL — anyone with this URL can download the file for 1 hour
### After 1 hour the URL automatically becomes invalid
```

#### Step 8 — Cleanup

```bash
### Delete all objects including all versions
aws s3api delete-objects \
  --bucket my-s3-lab-bucket-2024 \
  --delete "$(aws s3api list-object-versions \
    --bucket my-s3-lab-bucket-2024 \
    --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}')"

### Delete the bucket
aws s3api delete-bucket --bucket my-s3-lab-bucket-2024

### Remove temp files
rm lifecycle.json notification.json
```

#### CLI Command Reference

| Task | Command |
|---|---|
| Create bucket | `aws s3api create-bucket --bucket NAME --region REGION` |
| Upload file | `aws s3 cp file.txt s3://bucket/` |
| Upload directory | `aws s3 cp ./dir/ s3://bucket/dir/ --recursive` |
| List objects | `aws s3 ls s3://bucket/` |
| Download file | `aws s3 cp s3://bucket/file.txt ./` |
| Delete object | `aws s3 rm s3://bucket/file.txt` |
| Enable versioning | `aws s3api put-bucket-versioning --bucket NAME --versioning-configuration Status=Enabled` |
| List versions | `aws s3api list-object-versions --bucket NAME --prefix KEY` |
| Pre-signed URL | `aws s3 presign s3://bucket/file --expires-in SECONDS` |
| Apply lifecycle | `aws s3api put-bucket-lifecycle-configuration --bucket NAME --lifecycle-configuration file://file.json` |
| Set notification | `aws s3api put-bucket-notification-configuration --bucket NAME --notification-configuration file://file.json` |
| Delete bucket | `aws s3api delete-bucket --bucket NAME` |

## CloudFront & AWS Global Accelerator

### What is Amazon CloudFront

Amazon CloudFront is a Content Delivery Network (CDN). It caches your content at edge locations around the world so users get it from a nearby location — not from your origin server thousands of miles away.

#### Why It Exists

Your S3 bucket or application sits in one region, say `ap-south-1` (Mumbai). A user in Brazil downloads a 50 MB file. The request travels halfway across the world — high latency, slow load times. If 10,000 users do this simultaneously, your origin gets hammered on every single request.

CloudFront solves both problems at once.

    Without CloudFront:
    User in Brazil --> Server in Mumbai (slow, far, every request hits origin)

    With CloudFront:
    User in Brazil --> Edge Location in Sao Paulo (cached, fast, origin never hit again)

#### Key Benefits

* Improves read performance — content is cached at the edge, served from nearby
* Improves user experience globally for all users regardless of location
* Hundreds of Points of Presence globally (edge locations + regional caches)
* DDoS protection because distribution is worldwide
* Integration with AWS Shield and AWS Web Application Firewall (WAF)

> 📌 **Remember:** CloudFront does not just speed things up — it also reduces load on your origin. Most requests never reach your S3 bucket or EC2 after the first cache.

---

### CloudFront Origins

An origin is where your actual content lives. CloudFront sits in front of it, caches it at the edge, and serves users from there. CloudFront supports three types of origins.

![CloudFront Origins](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737760/uploads/xho95crfnc1b6jbtrmun.png)

#### S3 Bucket

Use for distributing static files and caching them at the edge globally. Also supports uploading files to S3 through CloudFront (ingress).

Security is handled using Origin Access Control (OAC). OAC replaces the older Origin Access Identity (OAI). Your S3 bucket stays fully private — only CloudFront can access it via OAC credentials. Users hit CloudFront, CloudFront hits S3 with OAC.

    Users --> CloudFront Edge --> (private AWS network via OAC) --> S3 Bucket (private)

    S3 bucket has: OAC + bucket policy
    Only CloudFront can read from the bucket
    Direct S3 URLs return Access Denied to everyone else

#### VPC Origin

![VPC Origin](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737887/uploads/fvxvyhfruxhzntyqn43y.png)

Use for applications hosted in VPC private subnets. Supports:

* Private Application Load Balancer
* Private Network Load Balancer
* EC2 Instances in private subnets

No need to expose your application to the internet at all. CloudFront reaches into your VPC through VPC Origins entirely over the private AWS network.

    Users --> CloudFront Edge --> VPC Origin --> Private Subnet --> ALB / NLB / EC2

#### Custom Origin (HTTP)

Any public HTTP backend:

* S3 website (must first enable the bucket as a static S3 website)
* Any public ALB
* Any public HTTP server anywhere
* On-premises servers

---

### How CloudFront Works — High Level Flow

Client makes a request:
    GET /beach.jpg HTTP/1.1
    Host: www.example.com
    User-Agent: Mozilla/5.0

    Request hits the nearest CloudFront Edge Location

    Edge Location checks Local Cache:
      Cache hit  -> return content immediately (fast, no origin hit)
      Cache miss -> forward request to your Origin (S3 or HTTP)
                 -> Origin returns content
                 -> Edge Location caches it based on TTL
                 -> Returns content to client

    Next request for same file from same region:
      -> Served from Local Cache (origin never hit again)

TTL (Time To Live) controls how long CloudFront holds a cached copy before going back to origin for a fresh version.

---

### CloudFront with S3 as Origin

![CloudFront S3 as Origin](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774737995/uploads/z3tiaox4irskndovremt.png)

Your S3 bucket lives in one region (`us-east-1` for example). CloudFront edge locations worldwide fetch from it over the AWS private network — not the public internet.

    S3 Bucket (us-east-1, private)
        |
        | (private AWS network via OAC)
        |
    CloudFront Distribution
        |
        |-- Edge: Los Angeles  --> Users in West USA
        |-- Edge: Mumbai       --> Users in India
        |-- Edge: Sao Paulo    --> Users in Brazil
        |-- Edge: Melbourne    --> Users in Australia

First request in each region goes to S3. Every request after that is served from the nearest edge. S3 barely gets touched after initial population.

#### CloudFront vs S3 Cross Region Replication

These two are often confused. They solve different problems.

| Feature | CloudFront | S3 Cross Region Replication |
| :--- | :--- | :--- |
| What it does | Caches content at edges globally | Physically copies bucket to another region |
| Coverage | Everywhere — hundreds of edges | Only regions you explicitly configure |
| Data freshness | Cached for TTL, can be stale | Near real-time |
| If origin goes down | Eventually fails (no origin) | That region has a full working copy |
| Best for | Static content, global audience, caching is fine | Dynamic content needing real-time data in specific regions |

    Decision guide:
      Static files, global audience, caching OK?   -> CloudFront
      Dynamic files, specific regions, real-time?  -> S3 Cross Region Replication

---

### CloudFront with ALB or EC2 as Origin

When your backend is an actual application (not S3), CloudFront can still sit in front of it. Two approaches depending on whether your infrastructure is private or public.

#### Option 1 — VPC Origins (Private Subnet) — Recommended

Your EC2 or ALB lives in a private subnet — never exposed to the internet. CloudFront connects to it over the private AWS network via a VPC Origin.

    Users --> CloudFront Edge --> VPC Origin --> Private ALB / NLB / EC2

* EC2 and ALB do not need a public IP
* Nothing is exposed to the internet
* CloudFront handles all incoming traffic and forwards it securely
* Best choice for production and sensitive applications

#### Option 2 — Public Network

If not using VPC Origins, your EC2 or ALB must be public. You then lock it down so only CloudFront IPs can reach it — not random users bypassing CloudFront.

**EC2 as direct origin:**

    Users --> CloudFront Edge --> EC2 (must be public)

* EC2 must have a public IP
* Security group on EC2 must allow CloudFront's published IP ranges as inbound

**ALB as origin:**

    Users --> CloudFront Edge --> ALB (must be public) --> EC2 (can be private)

* ALB must be public
* Security group on ALB must allow CloudFront's IP ranges
* EC2 behind the ALB can stay private — it only talks to the ALB
* Security group on EC2 must allow the ALB's security group (not CloudFront directly)

| | VPC Origin | Public Network |
| :--- | :--- | :--- |
| EC2 / ALB needs public IP? | No — fully private | Yes — must be public |
| How CloudFront connects | Private AWS network | Public internet to origin |
| Security | Nothing exposed | Must lock SGs to CloudFront IPs |
| Best for | Production, sensitive apps | Simpler or existing public setups |

> 📌 **Remember:** Security group chain for ALB setup — CloudFront IPs allowed on ALB security group, then ALB security group allowed on EC2 security group. Never allow CloudFront IPs directly on EC2 when ALB is in front.

> 💡 **Tip:** If an exam question says "most secure" or "no public exposure" — the answer is VPC Origins.

---

### CloudFront Geo Restriction

You can control which countries can or cannot access your CloudFront distribution.

**Allowlist** — users can access content only if they are in one of the approved countries. Everyone else is blocked.

**Blocklist** — users from banned countries are blocked. Everyone else can access normally.

Country is detected using a third-party Geo-IP database that maps IP addresses to countries.

Common use case: Copyright laws. Some content is only licensed for certain countries, so you block access everywhere else. Streaming platforms use this heavily.

---

### CloudFront Cache Invalidations

#### The Problem

You update a file in S3. CloudFront edge locations still have the old cached version and keep serving it until TTL expires — which could be hours or an entire day. Users see outdated content.

    You update index.html in S3
        |
    CloudFront edges still serving old index.html
        |
    Users see outdated content until TTL expires (could be 24 hours)

#### The Fix

You can force CloudFront to immediately clear its cache and fetch fresh content from origin — without waiting for TTL.

    You trigger a Cache Invalidation
        |
    CloudFront clears cache at ALL edge locations and Regional Edge Caches
        |
    Next request to any edge -> cache miss -> fetch fresh from origin
        |
    Users get updated content immediately

#### What to Invalidate

| Path | What Gets Cleared |
| :--- | :--- |
| `/*` | Everything — full cache wipe |
| `/index.html` | Only that specific file |
| `/images/*` | All files inside the images folder |

Where to do it: CloudFront -> your distribution -> Invalidations tab -> Create invalidation -> enter path -> submit.

> 🔴 **Common Mistake:** Updating files in S3 and expecting users to see changes immediately. Without a Cache Invalidation, they will keep seeing the cached old version until TTL expires. Always invalidate after content updates.

---

### Hands-On — CloudFront with S3 Static Website

#### Step 1 — Create S3 Bucket and Upload Files

* Go to S3 -> Create bucket, give it a name, choose a region
* Keep Block all public access ON (keep bucket private)
* Upload your files — images, HTML, CSS, JS, videos
* Try opening an image URL directly — it returns Access Denied (expected, bucket is private)

#### Step 2 — Create CloudFront Distribution

* Go to CloudFront -> Distributions -> Create distribution
* Origin domain -> select your S3 bucket from the dropdown
* Origin access -> select Origin Access Control (OAC) -> Create new OAC if prompted
* Viewer protocol policy -> Redirect HTTP to HTTPS
* Default root object -> type `index.html`
* Click Create distribution (takes 5-10 minutes to deploy globally)

#### Step 3 — Update S3 Bucket Policy

After creating the distribution, CloudFront shows a banner saying the S3 bucket policy needs updating.

* Click Copy policy from the CloudFront banner
* Go to S3 -> your bucket -> Permissions -> Bucket policy -> Paste -> Save

This policy allows only CloudFront (via OAC) to read from your private S3 bucket.

#### Step 4 — Access Your Content via CloudFront

* Go to CloudFront -> your distribution
* Copy the Distribution domain name (e.g. `abc123.cloudfront.net`)
* Open `https://abc123.cloudfront.net` -> loads your website
* Open `https://abc123.cloudfront.net/coffee.jpg` -> loads that file

What is happening behind the scenes:

    User opens abc123.cloudfront.net/coffee.jpg
        |
    CloudFront checks nearest edge location
        |
    Not cached (first request) -> fetches from private S3 via OAC
        |
    Returns file to user + caches it at edge
        |
    Next user requests same file -> served from edge cache, S3 never hit again

---

### AWS Global Accelerator

![AWS Global Accelerator](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738177/uploads/cyidvkjvfqydy6zpfktr.png)

#### The Problem

Your application is deployed in one region. Global users access it over the public internet — many unpredictable hops through routers before reaching your server. More hops = more latency. Public internet congestion makes it even worse.

    Without Global Accelerator:
    User in Australia --> many public internet hops --> ALB in us-east-1
    Each hop adds latency. Routing is unpredictable. Congestion happens.

    We want traffic to get onto the fast, private AWS network as early as possible.

#### Unicast IP vs Anycast IP — Core Concept

This is what makes Global Accelerator work.

**Unicast IP** — one server holds one unique IP. Client must connect to that specific IP.

    Server A = 12.34.56.78
    Server B = 98.76.54.32
    Client must know which specific IP to connect to

**Anycast IP** — multiple servers share the same IP. Network automatically routes the client to the nearest one.

    Server A (Americas) = 12.34.56.78
    Server B (Europe)   = 12.34.56.78   (same IP)
    Server C (Asia)     = 12.34.56.78   (same IP)
    Client connects to 12.34.56.78 -> routed to nearest server automatically

Global Accelerator gives your application 2 static Anycast IPs. Users worldwide connect to the same 2 IPs and are automatically routed to the nearest AWS edge location.

#### How Global Accelerator Works

    Client
      |
      | (short public internet hop to nearest edge location)
      v
    Nearest AWS Edge Location    <-- enters private AWS network here
      |
      | (fast, stable, private AWS backbone)
      v
    Your Application (EC2 / ALB / NLB in your region)

1. User connects to one of the 2 static Anycast IPs
2. Traffic hits the nearest AWS edge location immediately (short hop)
3. From the edge, traffic travels over the private AWS backbone to your app
4. No caching happens — traffic is just routed through efficiently

> 📌 **Remember:** Edge locations in Global Accelerator do NOT cache anything. They are pure routing relay points. This is the key difference from CloudFront where edge locations store cached copies.

#### Key Features

**Consistent Performance:**

* Intelligent routing to the lowest latency endpoint at all times
* IP never changes — no DNS cache issues on the client side
* Internal AWS network used after the first edge hop

**Health Checks:**

* Continuously monitors your application health across regions
* If a region goes unhealthy, traffic automatically fails over in under 1 minute
* Great for disaster recovery setups across multiple regions

**Security:**

* Only 2 IPs ever need to be whitelisted in firewalls (the 2 Anycast IPs)
* DDoS protection via AWS Shield built in

Works with: Elastic IP, EC2 instances, ALB, NLB — both public and private endpoints.

---

### CloudFront vs Global Accelerator

Both use AWS edge locations and the private AWS network. Both integrate with AWS Shield for DDoS protection. But they work fundamentally differently.

| | CloudFront | Global Accelerator |
| :--- | :--- | :--- |
| What it does | Caches content at edge locations | Routes traffic through private AWS network to your app |
| Edge location role | Stores cached copies, serves users from there | Receives traffic and forwards it, stores nothing |
| Caches content? | Yes — static files, images, videos, API responses | No — pure routing, nothing cached |
| Protocols | HTTP and HTTPS only | TCP and UDP (any protocol) |
| IP address | CloudFront domain (can change) | 2 fixed static Anycast IPs (never change) |
| Best for | Websites, images, videos, cacheable APIs | Gaming (UDP), IoT, VoIP, apps needing fixed IPs or fast failover |
| Origin hit? | Most requests never reach origin (served from cache) | Every request goes to origin — just via a faster path |

    CloudFront:
    Client --> Edge --> served from cache (origin never hit for cached content)

    Global Accelerator:
    Client --> Edge --> private AWS --> Origin (always hits origin, just faster path)

#### Decision Guide

    Serving static content / website / images globally?   -> CloudFront
    Need to cache content at the edge?                    -> CloudFront
    Running a game server (UDP)?                          -> Global Accelerator
    IoT, MQTT, VoIP, non-HTTP protocol?                   -> Global Accelerator
    Need 2 fixed static IPs for your application?         -> Global Accelerator
    Need sub-1-minute failover across regions?            -> Global Accelerator
    Want faster routing to app without caching?           -> Global Accelerator

---

### Hands-On — AWS Global Accelerator

#### Steps to Set Up

**Step 1 — Create EC2 instances in different regions**

Launch EC2 instances in 2 or more regions (e.g. `us-east-1`, `eu-west-1`). These are your endpoints.

**Step 2 — Create Global Accelerator**

Global Accelerator -> Accelerators -> Create accelerator -> give it a name.

**Step 3 — Add Listener**

* Port: `80`
* Protocol: `TCP`
* Client affinity: `None` (or Source IP to keep same user on same endpoint)
* Click Next

**Step 4 — Add Endpoint Groups**

* One endpoint group per region (e.g. `eu-west-1`, `us-east-1`)
* Traffic dial: 100% (send full traffic to this group)

**Step 5 — Add Endpoints**

* Endpoint type: EC2 instance (or ALB, NLB, Elastic IP)
* Select your instance from the dropdown
* Weight: 128 (default — controls traffic distribution relative to other endpoints)
* Click Save

**Step 6 — Test It**

Once deployed (status shows Deployed + Enabled) you get:

* 2 static Anycast IPs (e.g. `15.197.153.69` and `99.83.173.8`)
* A DNS name (e.g. `ace95d.awsglobalaccelerator.com`)

Open either IP or the DNS name in your browser. Global Accelerator routes you to the nearest healthy endpoint automatically.

```bash
## Test from CLI — check which endpoint you're hitting
curl http://15.197.153.69
curl http://99.83.173.8

## Both IPs reach your app — routed to nearest healthy endpoint automatically
```

---

### Quick Reference

```bash
## CloudFront — create invalidation via CLI
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"

## Invalidate specific path only
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/images/*" "/index.html"

## List all CloudFront distributions
aws cloudfront list-distributions

## Get distribution details
aws cloudfront get-distribution --id YOUR_DISTRIBUTION_ID

## Global Accelerator — list accelerators
aws globalaccelerator list-accelerators --region us-west-2

## List listeners for an accelerator
aws globalaccelerator list-listeners \
  --accelerator-arn arn:aws:globalaccelerator::123456789:accelerator/abcd \
  --region us-west-2
```

| Task | Command / Path |
| :--- | :--- |
| Create invalidation | CloudFront -> Distributions -> Invalidations -> Create |
| Invalidate all files | Path: `/*` |
| Invalidate specific folder | Path: `/images/*` |
| Find CloudFront IPs | `http://d7uri8nf7uskq.cloudfront.net/tools/list-cloudfront-ips` |
| OAC setup | CloudFront -> Origins -> Edit -> Origin Access Control |
| Create accelerator | Global Accelerator -> Accelerators -> Create |
| View Anycast IPs | Global Accelerator -> your accelerator -> details tab |

## FSX, Storage gateway, transfer family, Snowball and Data sync

### AWS Snowball — Moving Massive Data Physically

![AWS Snowball](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738291/uploads/j4d3jtri44fzzqcohbfo.png)

#### The Problem — Network Transfer Is Too Slow

Your company has 100 TB of on-premises data and needs to migrate it to AWS. The obvious idea is to upload it over the internet. Here is what that actually looks like:

    Time to transfer over the network (reality):

    Data Size  | 100 Mbps  | 1 Gbps    | 10 Gbps
    -----------+-----------+-----------+---------
    10 TB      | 12 days   | 30 hours  | 3 hours
    100 TB     | 124 days  | 12 days   | 30 hours
    1 PB       | 3 years   | 124 days  | 12 days

That is before accounting for:

* Limited connectivity — most offices don't have a dedicated high-speed line to AWS
* Limited bandwidth — shared with everyone else in the building
* High network cost — you pay per GB of data transfer
* Shared bandwidth — you can't monopolize the company's internet line
* Connection instability — one dropped session can ruin a long transfer

> 📌 **Remember:** AWS's rule of thumb — if transferring your data over the network would take more than a week, use a Snowball device instead.

#### The Solution — Ship a Physical Device

Instead of sending data over the internet, AWS ships you a physical device. You copy data onto it locally (which is much faster — think 10 Gbps locally vs 100 Mbps internet), then ship the device back to AWS. AWS imports it into S3.

    How it works step by step:

    Step 1 -> Request a Snowball device from the AWS console
    Step 2 -> AWS ships the physical device to your location
    Step 3 -> You connect it to your local network and copy data onto it
              (high-speed local transfer — no internet needed)
    Step 4 -> Ship the device back to AWS
    Step 5 -> AWS imports your data into Amazon S3
    Step 6 -> Device is securely wiped and reused

    Client (local)                     AWS
    [Your servers] --local--> [Snowball] --ship--> [AWS DC] --import--> [S3]

Snowball handles petabyte-scale migrations. It is highly secure — data is encrypted on the device, and the device self-destructs if tampered with.

#### Snowball Device Types

| Device | vCPUs | Memory | Storage (SSD) |
| :--- | :--- | :--- | :--- |
| Snowball Edge Storage Optimized | 104 vCPU | 416 GB | 210 TB |
| Snowball Edge Compute Optimized | 104 vCPU | 416 GB | 28 TB |

Storage Optimized is for pure data migration — maximum storage capacity.
Compute Optimized is for running workloads at the edge — more compute, less storage.

---

### Edge Computing with Snowball

#### What is Edge Computing

Edge computing means processing data where it is being created — before it reaches your main data center or the cloud.

Think about these locations:

* A truck on the road collecting sensor data
* A ship in the middle of the ocean running analytics
* A mining station underground with no internet
* A military base with restricted connectivity

These places have little or no internet access and no real computing infrastructure nearby. You still need to process data there in real time.

#### How Snowball Helps at the Edge

You set up a Snowball Edge device at the remote location. It acts as a mini AWS data center on-site:

    Remote Location (no internet / limited internet)
    [Snowball Edge device]
      |-- Run EC2 Instances directly on the device
      |-- Run AWS Lambda functions at the edge
      |-- Shared storage across multiple EC2 instances

Use cases for edge computing on Snowball:

* Preprocess data before sending it to AWS (reduce transfer size)
* Machine learning inference at the edge (model runs on the device)
* Transcoding media files before upload
* Real-time analytics at remote sites

**Storage Optimized** device is for large-scale data collection + some compute.
**Compute Optimized** device is dedicated for heavy compute workloads at the edge.

---

### Snowball into Glacier — Important Rule

![Snowball into Glacier](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738320/uploads/lk4kqvcttwxwzlfrkcmu.png)

A common mistake: trying to import data from Snowball directly into S3 Glacier (for archival storage at low cost).

**Snowball cannot import to Glacier directly.** It is not supported.

You must always go through S3 first, then use an S3 Lifecycle Policy to move data into Glacier:

    Snowball --> import to Amazon S3 --> S3 Lifecycle Policy --> Amazon Glacier

> 🔴 **Common Mistake:** Assuming Snowball can send data straight to Glacier. It cannot. Always import to S3 first, then let a Lifecycle Policy handle the move to Glacier.

---

### Amazon FSx — Overview

Amazon FSx lets you run third-party, high-performance file systems on AWS as a fully managed service. You get enterprise file system capabilities without managing any underlying servers or infrastructure.

There are four FSx options, each for a different use case:

| FSx Type | Best For |
| :--- | :--- |
| FSx for Windows File Server | Windows workloads needing SMB, NTFS, Active Directory |
| FSx for Lustre | High Performance Computing — ML, HPC, video processing |
| FSx for NetApp ONTAP | Companies already using NetApp on-premises |
| FSx for OpenZFS | Companies already using ZFS on-premises |

Think of FSx as: "I need a specific enterprise file system, but I don't want to manage the servers running it."

---

### FSx for Windows File Server

#### The Problem

Your company runs Windows applications and servers. They need shared file storage — folders that multiple Windows machines can read and write from simultaneously. EFS (Amazon's default network file system) only supports Linux. You need proper Windows-native shared storage.

#### The Solution

FSx for Windows is a fully managed Windows file share — like having a Windows file server, but AWS runs it for you.

    On-premises Windows server:   \\fileserver\share\documents
    FSx for Windows:              \\fsx-endpoint\share\documents
    -> Same experience, AWS manages the underlying servers

Key features:

* Supports SMB protocol (how Windows machines share files) and Windows NTFS (the Windows file system format)
* Microsoft Active Directory integration — your existing AD users and permissions work directly, no reconfiguration
* ACLs and user quotas — fine-grained permission control per user or group
* Can also be mounted on Linux EC2 instances (even though it is Windows-native)
* Supports Microsoft Distributed File System (DFS) Namespaces — group files across multiple FSx file systems into a single namespace

Performance: scales up to tens of GB/s, millions of IOPS, hundreds of PB of data.

Storage options:

* SSD — for latency-sensitive workloads: databases, media processing, data analytics
* HDD — for broad workloads where cost matters more: home directories, content management systems

Additional capabilities:

* Accessible from on-premises via VPN or Direct Connect — your office computers can mount FSx just like a local file server
* Can be configured as Multi-AZ for high availability
* Data is backed up daily to S3 automatically

---

### FSx for Lustre

#### The Problem

Your machine learning team needs to train models on terabytes of data. They need a file system that delivers hundreds of GB/s of throughput, millions of IOPS, and sub-millisecond latency simultaneously. No standard network file system can handle this.

#### What is Lustre

Lustre is a parallel distributed file system designed for large-scale computing. The name comes from "Linux" and "cluster." It was originally built for supercomputers.

Instead of one server handling all file requests, Lustre spreads data across many servers and serves them in parallel — which is why it can deliver such extreme performance.

Use cases:

* Machine Learning and High Performance Computing (HPC)
* Video Processing — rendering large video files
* Financial Modeling — running complex simulations
* Electronic Design Automation (EDA)

Performance: scales to hundreds of GB/s, millions of IOPS, sub-millisecond latency.

Storage options:

* SSD — for low-latency, IOPS-intensive workloads with small, random file operations
* HDD — for throughput-intensive workloads with large, sequential file operations

#### S3 Integration — The Killer Feature

FSx for Lustre can directly read from and write to S3:

    S3 Bucket (training data)
        |
        | (FSx reads S3 as if it were a local file system)
        v
    FSx for Lustre (your EC2/compute cluster reads/writes at extreme speed)
        |
        | (FSx writes results back to S3)
        v
    S3 Bucket (model output, results)

Your ML job reads training data from S3 through FSx at hundreds of GB/s. Results are written back to S3 automatically. No manual data movement needed.

Can also be used from on-premises servers via VPN or Direct Connect.

#### FSx for Lustre — Deployment Options

You choose the deployment type based on how long you need the data and how critical it is:

**Scratch File System — for temporary work:**

* Temporary storage — data is not replicated
* If the file server fails, data is lost (not suitable for critical data)
* High burst performance: 6x faster, 200 MB/s per TiB
* Best for: short-term processing jobs, optimizing for cost when data is already safely in S3

**Persistent File System — for long-term work:**

* Long-term storage — data is replicated within the same AZ
* Failed files are automatically replaced within minutes
* Best for: long-running jobs with sensitive data that must not be lost

    Decision:
      Job takes hours, data already in S3?   -> Scratch (cheaper, faster burst)
      Job takes weeks, data is critical?     -> Persistent (replicated, durable)

---

### FSx for NetApp ONTAP

#### The Problem

Your company already uses NetApp ONTAP storage on-premises — your applications are configured to use it, your teams know how to manage it. Moving to AWS means either rewriting applications or finding a compatible solution.

#### The Solution

FSx for NetApp ONTAP is managed NetApp ONTAP running on AWS. Your applications do not need to change at all.

Compatible protocols: NFS, SMB, iSCSI — all three simultaneously on the same file system.

Works with:

* Linux, Windows, macOS
* VMware Cloud on AWS
* Amazon Workspaces and AppStream 2.0
* Amazon EC2, ECS, EKS

Key features:

* Storage shrinks or grows automatically — no manual resizing or capacity planning
* Snapshots — point-in-time copies for backup and recovery
* Replication — copy data to another region or AZ
* Compression and data deduplication — reduce storage costs automatically
* Point-in-time instantaneous cloning — clone your entire production dataset in seconds without copying any data (uses copy-on-write internally). Perfect for spinning up a test environment with real data without waiting hours for a copy.

---

### FSx for OpenZFS

#### The Problem

Your workloads run on ZFS file systems on-premises (Linux, macOS, FreeBSD). You want to migrate to AWS without changing how applications access storage.

#### The Solution

FSx for OpenZFS is managed OpenZFS running on AWS. Move ZFS-based workloads to the cloud with zero application changes.

Compatible with NFS (v3, v4, v4.1, v4.2).

Works with: Linux, Windows, macOS, VMware Cloud on AWS, Amazon Workspaces, AppStream 2.0, EC2, ECS, EKS.

Performance: up to 1,000,000 IOPS with less than 0.5ms latency.

Features: snapshots, compression, low cost.

Also supports point-in-time instantaneous cloning — great for creating test environments with real data instantly.

---

### AWS Storage Gateway — Hybrid Cloud Storage Bridge

![AWS Storage Gateway](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738541/uploads/aon9s3amjsozx72afdxp.png)

#### The Problem

AWS is pushing for hybrid cloud — part of your infrastructure is on-premises, part is in the cloud. This is common because of long migration timelines, security requirements, compliance rules, or IT strategy.

The problem: S3 is a proprietary object storage service. Your on-premises servers cannot talk to S3 natively — they speak NFS, SMB, or iSCSI (standard file and block protocols). S3 has its own API. There is no built-in bridge.

#### The Solution — Storage Gateway

AWS Storage Gateway is that bridge. It sits on-premises (as a virtual machine or hardware appliance) and translates standard on-premises protocols into S3 API calls. Your servers think they are talking to a normal file server or block storage — but the data actually lives in AWS.

    On-premises server
        |
        | (NFS / SMB / iSCSI — protocols your servers already use)
        v
    Storage Gateway (runs on-premises as a VM)
        |
        | (translates to S3 API calls over HTTPS)
        v
    Amazon S3 / Glacier / EBS

Use cases:

* Disaster recovery — back up on-premises data to the cloud automatically
* Backup and restore — keep cloud copies of on-premises data
* Tiered storage — keep hot data on-premises, move cold data to cloud
* On-premises cache — access cloud data locally with low latency for recent files

There are three types of Storage Gateway, each for a different scenario.

---

### Storage Gateway — Type 1: S3 File Gateway

![S3 File Gateway](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738605/uploads/ac3gkixfzpponqfrkfew.png)

#### The Scenario

Your on-premises application servers use NFS or SMB to access files — the standard way Linux and Windows servers access shared storage. You want those files to actually live in S3 (for cost savings, durability, and scale) without changing how your applications work.

#### How It Works

S3 File Gateway translates NFS/SMB requests into S3 API calls. From your application's perspective, nothing changes. It still writes to a network share. But the data lands in S3.

    Application Server
        |
        | (NFS or SMB — standard file protocol)
        v
    S3 File Gateway (VM on-premises)
        |
        | (HTTPS, S3 API)
        v
    Amazon S3 (your files as objects)
        |
        | (S3 Lifecycle Policy)
        v
    Amazon Glacier (archived files, low cost)

Key features:

* S3 buckets accessible using NFS and SMB — transparent to your applications
* Most recently used data is cached in the File Gateway locally — so reads are fast without hitting S3 every time
* Supports: S3 Standard, S3 Standard-IA, S3 One Zone-IA, S3 Intelligent Tiering
* Use an S3 Lifecycle Policy to automatically transition old files to Glacier
* Each File Gateway uses an IAM role for secure bucket access
* SMB protocol integrates with Active Directory for user authentication — Windows users log in with their existing AD credentials

---

### Storage Gateway — Type 2: Volume Gateway

![Volume Gateway](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738634/uploads/tkmsq3c3fkvbxnz7woza.png)

#### The Scenario

Your on-premises servers use iSCSI block storage (like a local hard drive over the network). You want to back up that block storage to the cloud, or use the cloud as primary storage with local caching.

#### How It Works

Volume Gateway presents iSCSI block volumes to your servers — they look like local hard drives. The data is backed by S3, with EBS snapshots for backup.

    Application Server
        |
        | (iSCSI — block storage protocol, looks like a local disk)
        v
    Volume Gateway (VM on-premises)
        |
        | (HTTPS)
        v
    S3 Bucket + EBS Snapshots (backup)

Two modes — this is the key thing to understand:

**Cached Volumes:**

* Primary data lives in S3 (the cloud)
* Most recently accessed data is cached on-premises (small local cache)
* Low-latency access to recent data, but full dataset is in the cloud
* Good when you want to offload primary storage to cloud but still need fast access to what you use frequently

**Stored Volumes:**

* Primary data lives on-premises (your servers have the full dataset locally)
* Scheduled backups go to S3 as EBS snapshots automatically
* Low-latency access to the entire dataset at all times
* Good when you need your full data available locally — backups go to cloud in the background

    Decision:
      Full data must be available locally at all times?   -> Stored Volumes
      Primary storage in cloud, cache recent data local?  -> Cached Volumes

---

### Storage Gateway — Type 3: Tape Gateway

![Tape Gateway](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738657/uploads/tga4gmf33wcsufc7ktzj.png)

#### The Scenario

Some companies still use physical tape backup — a large library of actual magnetic tapes that backup software writes to. Replacing this process requires changing backup software, workflows, and years of established procedures. Tape Gateway lets you keep the exact same backup workflow, but the "tapes" are now virtual and stored in S3/Glacier.

#### How It Works

Tape Gateway creates a Virtual Tape Library (VTL) backed by Amazon S3 and Glacier. Your backup software sees what looks like a physical tape library — it writes backups exactly the same way it always has. But instead of writing to real tapes, it writes to virtual tapes stored in AWS.

    Backup Server
        |
        | (iSCSI — talks to what it thinks is a real tape library)
        v
    Tape Gateway (VM on-premises)
        |
        | (HTTPS)
        v
    Virtual Tape Library
        |-- Active tapes -> Amazon S3 (fast retrieval)
        |-- Archived tapes -> Amazon Glacier (cheapest, slower retrieval)

Works with all major backup software vendors: Veeam, Veritas Backup Exec, Commvault, and others. No changes to your backup software or workflows needed.

---

### AWS Transfer Family — FTP/SFTP into S3 and EFS

![AWS Transfer Family](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738758/uploads/cwmpgnlbplfov995e4lm.png)

#### The Problem

Your partners and customers send and receive files using FTP, FTPS, or SFTP — old but very common protocols still widely used in banking, healthcare, insurance, and supply chain. You want to receive these files directly into S3 or EFS without building and managing your own FTP server infrastructure.

#### The Solution

AWS Transfer Family is a fully managed service that gives you an FTP/FTPS/SFTP endpoint that connects directly to S3 or EFS. Your partners keep using the same protocol they always used. AWS handles the servers.

    FTP Client (partner/customer)
        |
        | (FTP / FTPS / SFTP)
        v
    AWS Transfer Family (managed, no servers to run)
        |
        | (internally maps to S3 or EFS)
        v
    Amazon S3 or Amazon EFS

Supported protocols:

* **AWS Transfer for FTP** — plain File Transfer Protocol (FTP), no encryption. Only for use inside a VPC (not internet-facing because it is unencrypted).
* **AWS Transfer for FTPS** — FTP over SSL (encrypted). Can be internet-facing.
* **AWS Transfer for SFTP** — Secure File Transfer Protocol (SSH-based, most common in modern systems). Can be internet-facing.

Infrastructure: managed, scalable, reliable, Multi-AZ by default. No servers to patch, scale, or maintain.

Pricing: pay per provisioned endpoint per hour, plus data transfers in GB.

Authentication options — integrate with what you already have:

* Microsoft Active Directory
* LDAP
* Okta
* Amazon Cognito
* Custom identity providers

Use cases:

* Sharing files with business partners using SFTP
* Receiving public datasets via FTP
* CRM and ERP system integrations that use SFTP file drops
* Healthcare data exchange (HL7, FHIR files via SFTP)

---

### AWS DataSync — Scheduled Data Movement Between Storage Services

![AWS DataSync](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738794/uploads/pjafucal4yx0erq5x5c5.png)

#### The Problem

You have large amounts of data on-premises using NFS, SMB, or HDFS (Hadoop). Or you have data in another cloud using S3-compatible API. You need to move it to AWS storage — but you also need automatic scheduling, bandwidth throttling, metadata preservation, and reliable retry on failure. A simple file copy won't cut it.

#### The Solution

![DataSync Flow](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774738859/uploads/rr7jivpek6n00eqdc96g.png)

AWS DataSync moves large amounts of data to and from AWS on a schedule. It is not a continuous sync — it is a scheduled replication that runs at times you define.

    On-Premises to AWS (requires a DataSync Agent installed on-premises):

    On-premises NFS/SMB server
        |
        | (DataSync Agent reads data locally)
        v
    AWS DataSync Agent (VM you run on-premises)
        |
        | (TLS encrypted transfer)
        v
    AWS DataSync (managed service in AWS)
        |
        |-- Amazon S3 (any storage class including Glacier)
        |-- Amazon EFS
        |-- Amazon FSx (Windows, Lustre, NetApp ONTAP, OpenZFS)

    AWS to AWS (NO agent needed — DataSync runs entirely in AWS):

    Amazon S3  -->  AWS DataSync  -->  Amazon EFS
    Amazon EFS -->  AWS DataSync  -->  Amazon FSx
    Amazon FSx -->  AWS DataSync  -->  Amazon S3

Key features:

* Replication tasks can be scheduled: hourly, daily, weekly
* File permissions and metadata are preserved (NFS POSIX permissions, SMB ACLs, timestamps)
* One DataSync Agent can use up to 10 Gbps — you can set a bandwidth limit so it doesn't saturate your network
* Automatic retry on failure — failed files are retried automatically
* Data is NOT continuously synced — it runs on a schedule you define

> 📌 **Remember:** DataSync needs an agent installed on-premises for on-premises-to-AWS transfers. For AWS-to-AWS transfers (e.g. S3 to EFS), no agent is needed — it runs entirely within AWS.

> 💡 **Tip:** DataSync preserves file metadata (ownership, permissions, timestamps). This is critical when migrating workloads where Linux file permissions matter — a raw copy would lose them.

---

### AWS Cloud Native Storage — Full Picture

Understanding all AWS storage types together:

    Block Storage:
      Amazon EBS           -> Network drive for ONE EC2 instance at a time
                              Persistent, survives instance stop/start
                              High IOPS, low latency

      EC2 Instance Store   -> Physical disk on the EC2 host machine
                              Temporary — data lost when instance stops
                              Fastest possible I/O (no network involved)

    File Storage:
      Amazon EFS           -> Network File System for Linux instances
                              POSIX-compatible, multi-EC2 access simultaneously
                              Scales automatically

      Amazon FSx           -> 3rd party high-performance file systems
                              Windows (SMB/NTFS), Lustre (HPC), ONTAP, OpenZFS

    Object Storage:
      Amazon S3            -> Object storage, infinitely scalable
                              Store files as objects, not in a filesystem hierarchy

      Amazon Glacier       -> Object archival, cheapest long-term storage
                              Slow retrieval (minutes to hours)

---

### Quick Reference — Which Storage Service to Use

| Situation | Service |
| :--- | :--- |
| Need to migrate 100 TB+ to AWS and network is too slow | Snowball |
| Need to run computing at a remote location with no internet | Snowball Edge (Compute Optimized) |
| Windows servers need shared file storage (SMB/NTFS/AD) | FSx for Windows File Server |
| ML / HPC workloads need extreme throughput file system | FSx for Lustre |
| Already using NetApp ONTAP on-premises | FSx for NetApp ONTAP |
| Already using ZFS on-premises | FSx for OpenZFS |
| On-premises servers need to access S3 via NFS/SMB | Storage Gateway — S3 File Gateway |
| On-premises servers need block storage backed by S3 | Storage Gateway — Volume Gateway |
| Replace physical tape backup with cloud backup | Storage Gateway — Tape Gateway |
| Partners send files via SFTP/FTP into S3 or EFS | AWS Transfer Family |
| Schedule data sync from on-premises to AWS | AWS DataSync (with agent) |
| Schedule data sync between AWS storage services | AWS DataSync (no agent needed) |

```bash
## Snowball — request a device via CLI
aws snowball create-job \
  --job-type IMPORT \
  --resources '{"S3Resources":[{"BucketArn":"arn:aws:s3:::my-bucket"}]}' \
  --address-id ADID1234567890abcdef1234567890ab \
  --kms-key-arn arn:aws:kms:us-east-1:123456789012:key/abc123 \
  --role-arn arn:aws:iam::123456789012:role/SnowballRole \
  --snowball-type EDGE_STORAGE_OPTIMIZED \
  --shipping-option SECOND_DAY

## DataSync — create a task to sync NFS to S3
aws datasync create-task \
  --source-location-arn arn:aws:datasync:us-east-1:123456789012:location/loc-source \
  --destination-location-arn arn:aws:datasync:us-east-1:123456789012:location/loc-dest \
  --name "nfs-to-s3-daily" \
  --schedule ScheduleExpression="cron(0 2 * * ? *)"

## DataSync — start a task execution immediately
aws datasync start-task-execution \
  --task-arn arn:aws:datasync:us-east-1:123456789012:task/task-abc123

## FSx — create a Windows file system
aws fsx create-file-system \
  --file-system-type WINDOWS \
  --storage-capacity 300 \
  --subnet-ids subnet-abc123 \
  --windows-configuration ActiveDirectoryId=d-abc123,ThroughputCapacity=8

## FSx — create a Lustre Scratch file system
aws fsx create-file-system \
  --file-system-type LUSTRE \
  --storage-capacity 1200 \
  --subnet-ids subnet-abc123 \
  --lustre-configuration DeploymentType=SCRATCH_2
```

| Task | Command / Path |
| :--- | :--- |
| Request Snowball | AWS Console -> Snow Family -> Create Job |
| View job status | AWS Console -> Snow Family -> Jobs |
| Create DataSync agent | Deploy the DataSync agent AMI in your on-premises VMware/Hyper-V |
| Create DataSync location | DataSync -> Locations -> Create location (NFS, SMB, S3, EFS, FSx) |
| Schedule DataSync task | DataSync -> Tasks -> Create task -> set cron schedule |
| Create FSx file system | FSx -> File systems -> Create file system |
| Set up Storage Gateway | Download VM from console -> deploy on-premises -> activate in console |
| Create Transfer Family endpoint | Transfer Family -> Servers -> Create server -> choose protocol |

## AWS Integration and Messaging - SQS, SNS, Kinesis, Amazon MQ

### Overview and What You Will Learn

When multiple services need to talk to each other, you have a choice — connect them directly or put a messaging layer between them. Direct connections work fine until one service slows down or crashes. Then everything connected to it slows down or crashes too. Messaging services solve this by decoupling your architecture so each service runs independently.

By the end of this module you will understand:

* Why decoupling exists and the difference between synchronous and asynchronous communication
* SQS — queues, producers, consumers, visibility timeout, long polling, FIFO, security
* SNS — pub/sub, fan-out pattern, message filtering, FIFO topics
* Kinesis Data Streams — shards, retention, replay, provisioned vs on-demand
* Amazon Data Firehose — near-real-time delivery, destinations, transformations
* Amazon MQ — when to use it and why it exists alongside SQS and SNS

---

### Why Decoupling Exists

When multiple services need to talk to each other, they need to communicate reliably even when one is slow, down, or overwhelmed. There are two patterns:

    1. Synchronous (tightly coupled):

    Buying Service ----------> Shipping Service

    If Shipping Service is slow, Buying Service waits and slows down too.
    A sudden spike of 1000 orders overwhelms Shipping Service.
    When Shipping Service crashes, Buying Service crashes with it.

    2. Asynchronous (decoupled):

    Buying Service --> [Queue] --> Shipping Service

    Buying Service drops messages into the queue and moves on immediately.
    Shipping Service reads from the queue at its own pace.
    Both sides scale independently. Neither waits for the other.

This is the core idea behind SQS, SNS, and Kinesis. They let your applications decouple so they scale independently and survive traffic spikes without breaking each other.

* **SQS** — queue model. One or many consumers pull messages from a queue.
* **SNS** — pub/sub model. One publisher sends to many subscribers at once.
* **Kinesis** — real-time streaming model. Collect, process, and replay streaming data.

---

### Amazon SQS — Simple Queue Service

A queue is a waiting list. Producers put messages in. Consumers read and process them. The queue holds everything in the middle until it is processed.

    Producers               SQS Queue              Consumers
    [Order Service] --> |||||||||||||||||||  --> [Payment Service]
    [Order Service] --> |||||||||||||||||||  --> [Payment Service]
                        Send messages            Poll messages

Multiple producers can send into the same queue. Multiple consumers can read in parallel. The producer sends the message and moves on immediately without waiting for the consumer to finish. This is exactly what decoupling means.

**SQS Standard Queue — key attributes:**

| Attribute | Value |
|-----------|-------|
| Throughput | Unlimited — no cap on messages per second |
| Messages in queue | Unlimited |
| Default retention | 4 days |
| Maximum retention | 14 days |
| Latency | Under 10ms |
| Max message size | 1,024 KB (1 MB) |

Two behaviors to know — these are intentional design choices, not bugs:

* **At least once delivery** — a message might be delivered more than once. Your consumer must handle duplicates.
* **Best-effort ordering** — messages may arrive out of order. For strict ordering use FIFO Queue.

Both behaviors are the trade-off for unlimited speed and throughput.

**Producing Messages:**

Producers send messages using the SDK `SendMessage` API. The message persists in SQS until a consumer reads and deletes it. It can contain anything — Order ID, Customer ID, any data up to 1,024 KB.

**Consuming Messages:**

    Consumer polls SQS
        |
        | receives up to 10 messages at a time
        v
    Consumer processes the message
    (example: insert order into RDS database)
        |
        v
    Consumer calls DeleteMessage API
    (if not deleted, message reappears after visibility timeout)

Consumers can run on EC2 instances, Lambda, or any server. Multiple consumers poll the same queue simultaneously, each handling different messages in parallel.

**SQS with Auto Scaling Group:**

    SQS Queue (messages accumulating)
        |
        | CloudWatch monitors: ApproximateNumberOfMessages
        v
    CloudWatch Alarm fires when queue grows too large
        |
        v
    Auto Scaling Group adds more EC2 consumers
        |
        v
    More consumers = faster processing = queue drains back down

Fully automatic — scale up when work comes in, scale down when queue is empty.

**SQS to Decouple Application Tiers:**

    User requests
        |
    Front-end web app (Auto Scaling)
        |
        | SendMessage
        v
    SQS Queue (infinitely scalable, never loses a message)
        |
        | ReceiveMessages
        v
    Back-end processing app (Auto Scaling)

If the back-end is slow or overloaded, messages wait in the queue. The front-end never feels it. Both tiers scale independently.

**SQS as a Buffer to Database Writes:**

    Without SQS:
    Application --> RDS directly
    Traffic spike -> DB overloaded -> transactions fail and are permanently lost

    With SQS as buffer:
    Application --> SQS Queue (absorbs entire spike)
        |
    Consumer reads at controlled rate
        |
    Inserts into RDS at safe steady pace
    No transactions lost even during massive spikes

> 💡 **Tip:** When a question mentions too many requests flooding a service or database, think SQS as buffer. The queue absorbs the spike and the consumer processes at a controlled, steady rate.

---

### SQS — Message Visibility Timeout

When Consumer A polls a message, what stops Consumer B from reading the same message and processing it twice? The visibility timeout.

When a consumer polls a message, SQS makes it invisible to all other consumers for a period of time. During this window only that consumer holds the message.

    Consumer polls message
        |
        v
    Message becomes INVISIBLE to all other consumers
        |
        | Consumer has 30 seconds (default) to process and delete
        v
    Consumer calls DeleteMessage in time:
        -> Message permanently deleted, done

    Consumer does NOT delete in time:
        -> Message becomes VISIBLE again
        -> Another consumer picks it up
        -> Same message processed twice (this is how duplicates happen)

Default timeout: 30 seconds. Range: 0 seconds to 12 hours.

**Three problems and their solutions:**

1. **Timeout too low** — consumer needs 60 seconds but timeout is 30 seconds. Before it finishes the message reappears. Another consumer picks it up. Same message processed twice. Fix: set timeout longer than your processing time.

2. **Timeout too high** — consumer crashes midway through. Message stays invisible for hours. No other consumer can retry it until the timeout expires. Fix: do not set it unnecessarily high.

3. **Consumer needs more time mid-processing** — it started but realizes it needs more time. Fix: call `ChangeMessageVisibility` API to extend the timeout before it expires.

> 📌 **Remember:** Default visibility timeout is 30 seconds. Range is 0 seconds to 12 hours. Always set it slightly longer than your typical processing time. Use `ChangeMessageVisibility` to extend dynamically if needed.

---

### SQS — Long Polling

**Short Polling (default):** Consumer calls `ReceiveMessage`. SQS returns immediately, even if queue is empty. This means constant API calls with empty responses — wasteful, slow, and expensive since you pay per API call.

**Long Polling:** Consumer calls `ReceiveMessage` with `WaitTimeSeconds` (1 to 20 seconds). SQS holds the connection open and waits. If a message arrives within that window, it returns immediately. If nothing arrives, it returns empty at the end of the wait.

    Short Polling:
    Consumer -> ReceiveMessage -> SQS -> "nothing" (API call wasted)
    Consumer -> ReceiveMessage -> SQS -> "nothing" again
    Consumer -> ReceiveMessage -> SQS -> "message!" (finally)

    Long Polling (WaitTimeSeconds = 20):
    Consumer -> ReceiveMessage -> SQS waits up to 20 seconds
                                      |
                                      | message arrives at second 7
                                      v
                                  Returns message immediately

Benefits: fewer API calls, lower latency, lower cost.

Enable at queue level by setting Receive message wait time to 20 seconds — applies to every consumer automatically. Or at API level by passing `WaitTimeSeconds=20` per request.

> 💡 **Tip:** Always use Long Polling in production. Set `WaitTimeSeconds` to 20. Short Polling is almost never the right choice.

---

### SQS — FIFO Queue

FIFO = First In, First Out. Whatever goes in first comes out first. Order is strictly guaranteed.

    Standard Queue:
    Producer sends:  4, 3, 2, 1
    Consumer gets:   2, 4, 1, 3  (any order)

    FIFO Queue:
    Producer sends:  4, 3, 2, 1
    Consumer gets:   4, 3, 2, 1  (guaranteed same order)

FIFO queues guarantee:

* **Exactly-once processing** — duplicates removed using a Deduplication ID. Same message sent twice within 5 minutes is delivered only once.
* **Strict ordering** — messages in the same Message Group ID are processed in order.

Throughput limits (the trade-off for ordering):

* 300 messages/second without batching
* 3,000 messages/second with batching

| Feature | Standard Queue | FIFO Queue |
|---------|---------------|-----------|
| Ordering | Best effort only | Strictly guaranteed |
| Duplicates | Can happen | Removed via Deduplication ID |
| Throughput | Unlimited | 300/sec or 3,000/sec with batching |
| Use case | High throughput tasks | Order-sensitive tasks (banking, inventory) |

> 📌 **Remember:** Use Standard when you need massive throughput and can tolerate occasional duplicates or out-of-order messages. Use FIFO when order and exactly-once delivery matter more than throughput.

---

### SQS — Security

**Encryption:**

| Type | What it means |
|------|--------------|
| In-flight encryption | Data encrypted while travelling using HTTPS |
| At-rest encryption | Data stored in the queue encrypted using KMS keys |
| Client-side encryption | Client encrypts before sending, decrypts after receiving |

**Access Controls:**

* **IAM Policies** — control which AWS users or roles can call SQS APIs
* **SQS Access Policies** — resource-based policies attached to the queue, similar to S3 bucket policies

SQS Access Policies are useful for cross-account access and allowing other AWS services (S3 Events, SNS, CloudWatch Alarms) to write messages into your queue.

---

### Amazon SNS — Simple Notification Service

**The problem with direct integration:**

Your Buying Service needs to notify four services when an order is placed. Without SNS:

    Buying Service --> Fraud Service
    Buying Service --> Shipping Service
    Buying Service --> Email Service
    Buying Service --> SQS Queue

Every new receiver requires a code change in Buying Service. Four connections to maintain. Four potential failures. This is tight coupling.

**The solution — Pub/Sub:**

    Buying Service --> SNS Topic --> Fraud Service
                                --> Shipping Service
                                --> Email Service
                                --> SQS Queue

Buying Service only knows about SNS. Add a new subscriber and Buying Service code never changes.

**SNS key facts:**

* Up to **12,500,000 subscriptions** per topic
* Up to **100,000 topics** per account
* Data is **NOT persisted** in SNS — if delivery fails and there is no retry, message is lost
* Each subscriber gets all messages unless Message Filtering is applied

**Who can subscribe to an SNS Topic:**

* SQS Queues
* AWS Lambda functions
* Kinesis Data Firehose
* Email and email-JSON
* SMS and mobile push notifications (Apple APNS, Google GCM/FCM, Amazon ADM)
* HTTP/HTTPS endpoints

**AWS services that publish directly to SNS:**

CloudWatch Alarms, AWS Budgets, Auto Scaling Groups, S3 Bucket Events, DynamoDB, Lambda, CloudFormation, AWS DMS, RDS Events.

**How to publish:**

* **Topic Publish (SDK)** — create a topic, create subscriptions, publish message. All subscribers receive it.
* **Direct Publish (mobile apps)** — create a platform application, create a platform endpoint, publish directly to the endpoint.

**SNS Security** — same model as SQS: in-flight HTTPS, at-rest KMS, client-side encryption, IAM policies, SNS Access Policies for cross-account and cross-service publishing.

---

### SNS — Fan Out Pattern

SNS broadcasts a message and immediately forgets it. If a subscriber is temporarily down when the message is sent, the message is gone forever. No retry, no persistence.

**Solution — combine SNS and SQS:**

    Buying Service
        |
        | publish once to SNS Topic
        v
    SNS Topic
        |
        |-- SQS Queue --> Fraud Service (message persists, consumer reads at own pace)
        |-- SQS Queue --> Shipping Service (message persists, consumer reads at own pace)
        |-- Lambda   --> Immediate processing

Why Fan Out is better than publishing directly to multiple queues:

* Push once to SNS — SNS fans out to all queues automatically
* Fully decoupled — add a new SQS subscriber without touching Buying Service
* No data loss — SQS persists the message even if consumer is temporarily down
* SQS provides: persistence, delayed processing, automatic retries
* Cross-region delivery — SNS can fan out to SQS queues in other AWS regions

> 📌 **Remember:** Make sure the SQS queue's access policy allows SNS to write to it. Without this permission, SNS cannot deliver the message to the queue.

**Application — S3 Events to Multiple Destinations:**

S3 only allows one destination per event rule per prefix. You cannot point one S3 event to three destinations directly.

    S3 Object Created in images/ --> SNS Topic --> SQS Queue 1 --> worker resizes
                                             --> SQS Queue 2 --> worker backs up
                                             --> Lambda       --> virus scan

S3 sends to one place (SNS). SNS fans out to all three. The actual work is done by whoever receives from the queue or Lambda, not by S3 or SNS.

**Application — SNS to Kinesis Data Firehose for archiving:**

    Buying Service --> SNS Topic --> Kinesis Data Firehose --> Amazon S3

SNS does not store messages. Firehose's only job here is to collect and dump everything into S3 permanently — audit trail, analysis, debugging. Unlike SQS where a worker picks up and deletes the message after processing, Firehose just stores everything.

---

### SNS — FIFO Topic and Message Filtering

**SNS FIFO Topic:**

Just like SQS has FIFO for ordered queues, SNS has FIFO for ordered pub/sub:

    Producer sends:  4, 3, 2, 1
    All subscribers get: 4, 3, 2, 1  (guaranteed same order)

* Ordering by Message Group ID
* Deduplication using Deduplication ID or content-based deduplication
* Can subscribe both SQS Standard and FIFO queues
* Same throughput limits: 300 msg/s, 3,000/s with batching

When you need fan-out AND ordering AND deduplication:

    Buying Service --> SNS FIFO Topic --> SQS FIFO Queue 1 --> Fraud Service
                                     --> SQS FIFO Queue 2 --> Shipping Service

Both services receive orders in exactly the same sequence they were placed, with no duplicates end to end.

**Message Filtering:**

By default every subscriber receives every message. A JSON filter policy attached at the subscription level tells SNS to only deliver messages that match specific conditions.

    Buying Service --> SNS Topic
                           |
                           |-- Filter: State=Placed    --> SQS (placed orders only)
                           |-- Filter: State=Cancelled --> SQS (cancelled orders only)
                           |-- Filter: State=Cancelled --> Email (cancelled alerts)
                           |-- Filter: State=Declined  --> SQS (declined only)
                           |-- No filter               --> SQS (receives ALL messages)

The filter is a JSON policy attached at the subscription level. A subscription with no filter receives everything. Each subscriber gets only what it cares about.

---

### Amazon Kinesis Data Streams

Kinesis Data Streams collects and stores streaming data in real time. Streaming data is data generated continuously every second from many sources simultaneously — clicks, IoT device readings, server logs, metrics, application events. You cannot wait for it to accumulate — you must capture it as it arrives.

    Producers                                       Consumers
    [Click Streams]                                 [Application]
    [IoT Devices]   --> Kinesis Data Streams -->    [Lambda]
    [Applications]     (shards hold the data)       [Data Firehose]
    [Metrics/Logs]                                  [Apache Flink]
    [Kinesis Agent]

The stream is divided into shards. Each shard handles a portion of the data. More shards = more throughput.

**What is a shard:**

A shard is a unit of capacity — like a lane on a highway. More lanes means more data flows through at once.

    Each shard:
    Producer sends IN  -> max 1 MB/s or 1,000 records/second
    Consumer reads OUT -> max 2 MB/s

    Need to handle 5 MB/s incoming? -> Provision at least 5 shards.

**Key features:**

* **Retention** — 1 to 365 days. Data stays in the stream and can be reprocessed at any point within the window.
* **Replay** — consumers can re-read data from any point in the retention window. Processing service had a bug yesterday? Fix the bug and replay all of yesterday's data. Impossible with SQS.
* **Immutable data** — data cannot be manually deleted. Only time removes it when retention expires.
* **Message size** — up to 1 MB per record.
* **Ordering** — records with the same Partition ID always go to the same shard in the same order.
* **Encryption** — at-rest using KMS, in-flight using HTTPS.
* **KPL (Kinesis Producer Library)** — helps write optimized producers to send data efficiently.
* **KCL (Kinesis Client Library)** — helps write optimized consumers to read data efficiently.

**Capacity Modes:**

    Provisioned Mode:
    * You choose the number of shards upfront
    * Each shard: 1 MB/s in, 2 MB/s out
    * Scale manually by adding or removing shards
    * Pay per shard per hour
    * Good when traffic is predictable and stable

    On-Demand Mode:
    * No shard management needed
    * Default: 4 MB/s in or 4,000 records/second
    * Auto-scales based on peak traffic over the last 30 days
    * Pay per stream per hour + per GB data in/out
    * Good when traffic is unpredictable or variable

| Feature | Provisioned | On-Demand |
|---------|-------------|-----------|
| Capacity management | You manage shards | AWS manages automatically |
| Default capacity | You choose | 4 MB/s or 4,000 records/sec |
| Scaling | Manual | Automatic (last 30 days peak) |
| Pricing | Per shard per hour | Per stream per hour + per GB |
| Best for | Predictable stable traffic | Unpredictable variable traffic |

---

### Amazon Data Firehose

Data Firehose (previously called Kinesis Data Firehose) takes streaming data and loads it into destinations automatically. No consumer code, no servers, fully managed.

    Producers:
    [Applications]
    [Kinesis Data Streams]  --> Data Firehose --> Lambda transform (optional)
    [CloudWatch Logs]                                    |
    [AWS IoT / SDK]                                      v
                                                  Batch --> Destination

**Key features:**

* **Fully managed and serverless** — no servers, no shards, pay only for what you use
* **Near real-time** — Firehose buffers data based on size or time then delivers in batches. Example: buffer until 5 MB collected OR 60 seconds passed, whichever comes first. This is why it is called near real-time, not real-time.
* **Data transformation** — before delivering, Firehose can pass each record through a Lambda function. Incoming CSV becomes JSON. Supports Parquet and ORC format conversions.
* **Compression** — gzip, snappy supported automatically.
* **No data storage** — Firehose does not hold data, it routes it. No replay capability.
* **Backup** — failed or all data can be backed up to a separate S3 bucket automatically.

**Destinations:**

* AWS — Amazon S3, Amazon Redshift (via S3 copy), Amazon OpenSearch
* 3rd party — Splunk, Datadog, MongoDB, New Relic
* Custom — any HTTP endpoint

> 📌 **Remember:** Data Firehose does NOT store data and does NOT support replay. If you need replay, use Kinesis Data Streams to collect and hold the data, then Firehose reads from it and delivers to the destination. They work great together.

**Kinesis Data Streams vs Amazon Data Firehose:**

    Kinesis Data Streams = a pipe that moves data.
    Consumer pulls data shard by shard. You write producer and consumer code.
    Data stays until retention expires. Replay is supported.

    Firehose = a pipe that moves + transforms + delivers data automatically.
    No consumer polling. Firehose picks up and pushes to the destination.
    You write no consumer code. Firehose IS the consumer.

| Feature | Kinesis Data Streams | Amazon Data Firehose |
|---------|---------------------|---------------------|
| Purpose | Collect and store streaming data | Deliver streaming data to destination |
| Code required | Yes — write producer and consumer | No — fully managed |
| Latency | Real-time (milliseconds) | Near real-time (60+ seconds buffered) |
| Data storage | 1 to 365 days | No storage |
| Replay | Yes — re-read from any point | No |
| Scaling | Provisioned shards or On-Demand | Automatic |
| Destinations | Your own consumers (app, Lambda, Firehose) | S3, Redshift, OpenSearch, Splunk, HTTP |

---

### SQS vs SNS vs Kinesis

| Feature | SQS | SNS | Kinesis |
|---------|-----|-----|---------|
| Model | Queue — consumers pull | Pub/Sub — push to subscribers | Real-time streaming |
| Data persistence | Until consumer deletes it | Not persisted (lost if no retry) | 1 to 365 days |
| Consumers | As many workers as needed | Up to 12.5M subscribers per topic | Multiple consumers per shard |
| Ordering | Only on FIFO queues | Only on FIFO topics | Within same Partition ID |
| Replay | No | No | Yes — within retention period |
| Throughput | Unlimited (Standard) | Unlimited | Per shard (1 MB/s in, 2 MB/s out) |
| Provisioning | No provisioning needed | No provisioning needed | Provision shards or On-Demand |
| Use case | Decouple services, async processing | Fan-out to many receivers | Real-time analytics, streaming, replay |

    Choose SQS when:
    * You need a work queue between two services
    * Workers pull jobs and process them
    * Data must persist until processed
    * Individual message delay capability needed

    Choose SNS when:
    * One event needs to go to many receivers simultaneously
    * Fan-out architecture
    * Push-based notification

    Choose Kinesis when:
    * Real-time streaming data (IoT, logs, clicks, metrics)
    * You need to replay data
    * Multiple consumers need the same stream simultaneously
    * Real-time big data, analytics, and ETL

> 💡 **Tip:** SQS buffers when the problem is between two services or a service and a database. Kinesis when you need real-time streaming with replay. SNS when one event needs to reach many places. Amazon MQ when old on-premises apps use open protocols.

---

### Amazon MQ — Managed Message Broker

SQS and SNS use AWS-proprietary protocols. Old on-premises applications often use industry-standard open protocols: MQTT, AMQP, STOMP, OpenWire, WSS. When these companies migrate to AWS they have two choices:

    Option 1 — Re-engineer the application to use SQS and SNS:
    * Months of work, risk of breaking a working system, very expensive

    Option 2 — Use Amazon MQ:
    * Zero code changes
    * Application keeps using the same open protocols
    * Amazon MQ understands those protocols natively

**Real-world example** — a bank built their payment system in 2005 using RabbitMQ. It worked perfectly for 15 years on their own servers. In 2020 they move to AWS. With Amazon MQ, the application thinks it is still talking to RabbitMQ, but AWS is actually running and managing it in the cloud.

Amazon MQ is a managed message broker for **RabbitMQ** and **ActiveMQ**:

* Has a queue feature (like SQS)
* Has a topic feature (like SNS)
* Both in one service with open protocol support

| Feature | Amazon MQ | SQS / SNS |
|---------|-----------|-----------|
| Type | Managed open-source broker | Cloud-native AWS service |
| Protocols | MQTT, AMQP, STOMP, OpenWire, WSS | AWS proprietary only |
| Scaling | Does not scale as massively | Scales massively |
| Runs on | Actual dedicated servers | Serverless |
| Best for | Migrating existing on-premises apps | New cloud-native apps |

**Amazon MQ High Availability:**

    Region (us-east-1)
        |
        |-- AZ-1a: Amazon MQ Broker (ACTIVE)   <- client connects here
        |               |
        |          EFS shared storage (both brokers see same messages)
        |               |
        |-- AZ-1b: Amazon MQ Broker (STANDBY)

    Active goes down -> automatic failover to Standby in AZ-1b
    Both brokers share EFS -> Standby has all same data
    Failover is seamless -> no data loss

> 📌 **Remember:** Use Amazon MQ when migrating existing on-premises applications that use open protocols. Use SQS/SNS for new cloud-native applications built from scratch on AWS.

---

### Quick Reference and Common Mistakes

**Command Reference:**

| Task | Command |
|------|---------|
| SQS — send a message | `aws sqs send-message --queue-url <URL> --message-body "text"` |
| SQS — receive messages (long polling) | `aws sqs receive-message --queue-url <URL> --max-number-of-messages 10 --wait-time-seconds 20` |
| SQS — delete a processed message | `aws sqs delete-message --queue-url <URL> --receipt-handle <handle>` |
| SQS — extend visibility timeout | `aws sqs change-message-visibility --queue-url <URL> --receipt-handle <handle> --visibility-timeout 300` |
| SQS — get queue attributes | `aws sqs get-queue-attributes --queue-url <URL> --attribute-names All` |
| SNS — create a topic | `aws sns create-topic --name my-orders-topic` |
| SNS — subscribe SQS to topic | `aws sns subscribe --topic-arn <ARN> --protocol sqs --notification-endpoint <SQS-ARN>` |
| SNS — publish a message | `aws sns publish --topic-arn <ARN> --message "Order placed" --subject "Notification"` |
| Kinesis — put a record | `aws kinesis put-record --stream-name my-stream --partition-key "user-123" --data <base64>` |
| Kinesis — list shards | `aws kinesis list-shards --stream-name my-stream` |
| Kinesis — get shard iterator | `aws kinesis get-shard-iterator --stream-name my-stream --shard-id shardId-000000000000 --shard-iterator-type TRIM_HORIZON` |

**Common Mistakes:**

* Choosing SQS when multiple services need the same message simultaneously — SQS delivers each message to only one consumer. If three services all need the same event, use SNS to fan out to multiple SQS queues so each service gets its own copy.

* Not deleting the message after processing in SQS — if your consumer processes the message but forgets to call `DeleteMessage`, SQS makes it visible again after the visibility timeout and another consumer reprocesses it. Always delete after successful processing.

* Setting visibility timeout too low — if the timeout expires before processing completes, the message reappears and gets processed twice. Set it slightly longer than your worst-case processing time. Use `ChangeMessageVisibility` to extend dynamically if needed.

* Using SNS without SQS for fan-out to unreliable subscribers — SNS does not store messages. If a subscriber is temporarily down when SNS broadcasts, the message is gone forever. Combine SNS with SQS queues so messages persist for each subscriber until they are processed.

* Confusing Kinesis Data Streams with Data Firehose — Data Streams collects and stores streaming data, you write consumer code, and replay is supported. Firehose is fully managed delivery to destinations, no consumer code needed, no replay. They are different services for different jobs, though they work great together.

* Using Standard Queue when strict ordering is required — Standard Queue is best-effort ordering. Bank transactions, inventory operations, and any workflow where sequence matters must use FIFO Queue. The throughput limit of FIFO (300/sec or 3,000/sec with batching) is the trade-off.

* Choosing SQS or SNS for existing on-premises apps using open protocols — SQS and SNS use AWS-proprietary APIs. Old applications using MQTT, AMQP, STOMP, OpenWire, or WSS cannot talk to them without code changes. Use Amazon MQ — zero code changes required.

## Container, ECS, EKS and ECR

### What is Docker and Why It Exists

#### The "Works on My Machine" Problem

A developer builds a Python app on their laptop running Ubuntu with Python 3.11. It works perfectly. They hand it to a colleague on Windows with Python 3.8 — it crashes. They deploy it to an EC2 instance running Amazon Linux — different behavior again.

Every environment has different OS versions, different library versions, different configs. Debugging environment differences wastes more time than building features.

**Docker fixes this by packaging the app and everything it needs into a single container.** The container runs identically on any machine — your laptop, an EC2, a Kubernetes cluster, any OS.

    Without Docker:
    Dev machine (Ubuntu, Python 3.11)   -> works
    Staging server (Amazon Linux, 3.8)  -> breaks
    Colleague's Windows machine         -> breaks differently

    With Docker:
    Build container once
    Run anywhere: laptop, EC2, ECS, EKS, Fargate
    Same behavior. Every time.

Use cases: microservices, lift-and-shift from on-premises to cloud, CI/CD pipelines, reproducible build environments.

#### Docker vs Virtual Machines

Both let you run isolated environments — but the architecture is fundamentally different.

    Virtual Machines:                     Docker Containers:

    [App] [App] [App]                     [App] [App] [App]
    [Guest OS] [Guest OS] [Guest OS]      [Lib] [Lib] [Lib]
    ──────────────────────────────        ────────────────────────
    Hypervisor                            Docker Daemon
    ──────────────────────────────        ────────────────────────
    Host OS                               Host OS (EC2)
    ──────────────────────────────        ────────────────────────
    Infrastructure                        Infrastructure

    VMs virtualize hardware               Containers virtualize the OS
    Each VM has its OWN full OS           Containers SHARE the host OS kernel
    Heavy -- GBs per VM                   Lightweight -- MBs per container
    Minutes to start                      Seconds to start

Many containers can run on a single EC2 instance sharing its resources. This makes containers much more efficient and cost-effective than VMs for running many workloads simultaneously.

#### Where Docker Images Are Stored

You build a Docker image on your laptop. To get it onto an EC2 instance or ECS, you need a registry — a central place to store and distribute images.

**Docker Hub** (`hub.docker.com`) is the default public registry. It has base images for almost every technology: Ubuntu, Node.js, Python, MySQL, nginx. When you run `docker pull nginx`, that pulls from Docker Hub.

**Amazon ECR** (Elastic Container Registry) is AWS's private registry for your own application images.

| Feature | Docker Hub | Amazon ECR |
| :--- | :--- | :--- |
| Visibility | Public by default | Private by default |
| IAM integration | No | Yes — full AWS IAM |
| AWS service integration | Manual | Native and seamless |
| Vulnerability scanning | Paid | Built-in on every push |
| Pull cost within AWS | Data transfer charges | Free within same region |

In practice: CI/CD pipeline builds image -> pushes to ECR -> ECS or EKS pulls from ECR to deploy.

#### How Docker Works End to End

    Dockerfile (instructions for what goes in the image)
        |
        | docker build
        v
    Docker Image (packaged app + everything it needs)
        |
        |-- docker push --> Registry (Docker Hub or ECR)
        |                         |
        |                         | docker pull
        v                         v
    docker run          Running Container

A Dockerfile defines what goes inside your image:

```dockerfile
FROM node:18-alpine          ## Start from official Node.js base image
WORKDIR /app                 ## Set working directory inside container
COPY package*.json ./        ## Copy dependency files first
RUN npm install              ## Install dependencies
COPY . .                     ## Copy rest of application code
EXPOSE 3000                  ## Document the port the app uses
CMD ["node", "server.js"]    ## Command to run when container starts
```

---

### AWS Container Services — Overview

Four services work together for containers on AWS:

* **Amazon ECS** — AWS's own container orchestrator. Manages running containers on EC2 or Fargate.
* **Amazon EKS** — Managed Kubernetes on AWS. Open-source standard, cloud-agnostic.
* **AWS Fargate** — Serverless compute for containers. Works with both ECS and EKS.
* **Amazon ECR** — Private Docker image registry inside AWS.

---

### Amazon ECS — Elastic Container Service

#### How Docker Concepts Map to ECS

If you already know Docker, ECS adds very little that is new. Everything maps directly:

| What you know | What ECS calls it |
| :--- | :--- |
| `docker run nginx --port 80` | Task Definition — same info, saved as AWS config |
| One running container | Task |
| The machine running containers | Cluster |
| `docker-compose` keeping containers alive | Service — keeps X tasks always running, restarts on crash |
| `docker push` to Docker Hub | `docker push` to ECR — same command, different destination |

    The full story end to end:

    Write code
        |
    Dockerfile        <- you write this (same as always)
        |
    docker build      <- you run this (same as always)
        |
    docker push to ECR  <- same as Docker Hub, different destination
        |
    Task Definition   <- like your docker run command, saved in AWS
        |
    Service in Cluster  <- like docker-compose, keeps it alive on AWS
        |
    App is live

The only three things AWS adds: ECR (registry), Task Definition (saved docker run config), and Service (keeps tasks running automatically).

---

### ECS — EC2 Launch Type

With EC2 Launch Type, you provision EC2 instances that form your ECS cluster. ECS places and manages containers across those instances — but you are responsible for the EC2s.

    ECS Cluster (EC2 Launch Type)

    EC2 Instance 1                EC2 Instance 2
    +-----------------+           +-----------------+
    | ECS Agent       |           | ECS Agent       |
    | Container A     |           | Container B     |
    | Container B     |           | Container C     |
    +-----------------+           +-----------------+

    You manage:  EC2 instances, patching, cluster capacity, sizing
    AWS manages: container placement, restarts, scheduling

* Each EC2 instance must run the ECS Agent to register into the cluster. No agent = instance not in cluster.
* When you create a cluster, an Auto Scaling Group is automatically created
* AWS decides which container runs on which instance
* You still handle EC2 sizing, patching, and scaling the cluster

Use EC2 Launch Type when you need specific instance types (GPU for ML), want Reserved Instances for cost savings, or have compliance requirements around physical isolation.

---

### ECS — Fargate Launch Type

With EC2 Launch Type, your team spends real time managing EC2 instances — choosing sizes, patching, deciding how many the cluster needs. This work does not make your application better. It is just infrastructure management.

With Fargate, you define what your container needs (CPU and RAM) and AWS handles everything else.

    Fargate:
    You define  -> container image + CPU and RAM it needs
    AWS handles -> where it runs, how many servers, all patching
    You see     -> just your running containers. No EC2 anywhere.

    To scale:
    EC2 Launch Type -> resize cluster, add more EC2s, wait
    Fargate         -> increase task count. Done.

* Fully serverless — no EC2 instances in your account for this
* Pay per second for the exact CPU and RAM your tasks consume
* No idle capacity — you only pay for running containers

Use Fargate for most new workloads. Less overhead, faster time to production.

| | EC2 Launch Type | Fargate |
| :--- | :--- | :--- |
| Infrastructure | You manage EC2 instances | AWS manages everything |
| Serverless | No | Yes |
| Scaling | Add EC2 instances + scale tasks | Scale tasks only |
| Control | Full server access | No server access |
| Best for | Specific hardware, cost optimization | Simplicity, most workloads |

---

### ECS — IAM Roles

#### EC2 Instance Profile (EC2 Launch Type only)

This role is attached to the EC2 instance itself. It is used by the ECS Agent to interact with AWS services.

    EC2 Instance Profile -> used by ECS Agent to:
      - Register instance into ECS cluster
      - Pull Docker images from ECR
      - Send container logs to CloudWatch
      - Read secrets from Secrets Manager or SSM Parameter Store

This role is only for the ECS Agent at the infrastructure level. It has nothing to do with what the containers themselves can access.

#### ECS Task Role

Each individual task (container) gets its own IAM role with its own permissions. Defined inside the Task Definition.

    EC2 Instance
        |
        |-- EC2 Instance Profile --> ECS Agent --> ECS, ECR, CloudWatch
        |
        |-- Task A [Task A Role] --> S3 (only what Task A needs)
        |-- Task B [Task B Role] --> DynamoDB (only what Task B needs)

Each task is isolated with only the permissions it needs — least privilege by design.

> 📌 **Remember:** EC2 Instance Profile is for the ECS Agent (infrastructure). ECS Task Role is for the container application. They are two completely separate roles for two completely different purposes.

---

### ECS — Load Balancer Integration

| Load Balancer | Use Case |
| :--- | :--- |
| Application Load Balancer (ALB) | Recommended for almost all ECS use cases |
| Network Load Balancer (NLB) | High throughput, high performance, or with AWS Private Link |
| Classic Load Balancer | Supported but not recommended — no Fargate support, no advanced features |

    Users --> ALB --> Target Group --> ECS Tasks (running containers)

ALB automatically routes traffic to healthy tasks and removes unhealthy ones from rotation.

---

### ECS — Data Volumes with EFS

Containers are stateless — data is lost when a container stops. To persist and share data across tasks, mount Amazon EFS.

    EC2 Instance              Fargate Tasks
    +-----------+             +-----------+
    | Task      |             | Task      |
    | (mount)   |             | (mount)   |
    +-----------+             +-----------+
          |                         |
          +--------+--------+-------+
                   |
           Amazon EFS (shared file system)
           (data persists across all tasks, all AZs)

* Works for both EC2 and Fargate launch types
* All tasks in any Availability Zone share the same EFS file system
* Data persists even if containers stop or restart
* Fargate + EFS = fully serverless with persistent shared storage

> 🔴 **Common Mistake:** Amazon S3 cannot be mounted as a file system on ECS tasks. If a question asks about shared persistent storage for containers, the answer is EFS — not S3.

---

### ECS — Auto Scaling

ECS Auto Scaling automatically increases or decreases the number of running tasks based on demand. More traffic = more tasks. Traffic drops = tasks removed.

Metrics that trigger scaling:

* ECS Service Average CPU Utilization
* ECS Service Average Memory Utilization
* ALB Request Count Per Target (requests per task coming from the ALB)

Three scaling strategies:

| Strategy | How It Works | Best For |
| :--- | :--- | :--- |
| Target Tracking | Set a target metric value, ECS maintains it automatically | Simplest — set and forget |
| Step Scaling | Alarm crosses threshold -> add or remove specific number of tasks | More control over each step |
| Scheduled Scaling | Scale at a specific date and time | Predictable traffic patterns |

Example: Target Tracking set to 60% CPU — ECS adds tasks when above 60%, removes tasks when below.

#### Two Levels of Scaling — Important Distinction

This is a common confusion point.

| | ECS Service Auto Scaling | EC2 Auto Scaling |
| :--- | :--- | :--- |
| What scales | Number of ECS Tasks (containers) | Number of EC2 instances (servers) |
| Level | Task level | Infrastructure level |
| Configured where | ECS Service | Cluster / ASG |

They are completely separate. Adding more tasks does not add more EC2 instances, and vice versa.

**Fargate — one level only (simple):**

    Traffic spike -> CloudWatch alarm -> ECS adds tasks -> done
    AWS handles the underlying compute automatically

**EC2 Launch Type — two levels needed:**

    Traffic spike -> ECS wants a new task
                         |
                    Are EC2 instances full?
                    /                      \
                  No                       Yes
                   |                        |
          Task placed on              Need more EC2 first
          existing EC2
                                Option 1 - Plain ASG (Reactive):
                                EC2 CPU high -> ASG adds instance
                                Problem: adds AFTER tasks are already stuck waiting

                                Option 2 - ECS Capacity Provider (Smarter):
                                ECS checks "do I have space for new task?"
                                No space -> adds EC2 instance proactively
                                Task never gets stuck waiting

> 💡 **Tip:** For EC2 Launch Type, always use Capacity Provider over a plain Auto Scaling Group. Capacity Provider is proactive — it adds EC2 capacity before tasks get stuck. Plain ASG is reactive — it adds capacity only after the fact.

---

### ECS — Integrations with EventBridge

#### ECS Tasks Invoked by EventBridge

Run ECS tasks automatically in response to events:

    S3 object uploaded
        |
    S3 -> EventBridge event
        |
    EventBridge rule: "Run ECS Task"
        |
    ECS Task (Fargate) starts automatically
    [Task has access to S3 and DynamoDB via Task Role]
    [Task processes the file, saves result to DynamoDB]
    [Task finishes and stops]

No servers running idle — tasks start on demand when an event fires, process the work, and stop.

#### ECS Tasks on a Schedule

    Amazon EventBridge
        |
    Rule: Every 1 hour -> Run ECS Task
        |
    ECS Task starts (Fargate)
    [Task runs batch processing, writes result to S3]
    [Task stops]

Replaces the need for a cron job on a dedicated server. Tasks run serverlessly on a schedule.

#### ECS + SQS Queue Auto Scaling

    Messages arrive in SQS Queue
        |
    ECS Service polls queue
        |
    Queue depth grows -> CloudWatch metric rises
        |
    ECS Service Auto Scaling adds more tasks
        |
    More consumers = faster processing = queue drains

#### Intercepting Stopped Tasks with EventBridge

When an ECS task stops unexpectedly, EventBridge can catch the event and trigger an alert:

    ECS Task fails / stops unexpectedly
        |
    EventBridge detects "ECS Task State Change" event
        |
    EventBridge triggers SNS topic
        |
    SNS sends email to Administrator

Operations team gets notified immediately when any container crashes.

---

### Amazon ECR — Elastic Container Registry

ECR is AWS's managed Docker image registry — like Docker Hub but hosted inside AWS, integrated with IAM, and free to pull within AWS.

Images are stored in Amazon S3 behind the scenes.

#### Private vs Public Repositories

| | Private | Public |
| :--- | :--- | :--- |
| Access | Your AWS account only (IAM-controlled) | Anyone can pull |
| Use case | Your own production apps | Open source or shared images |
| Gallery URL | — | https://gallery.ecr.aws |

#### How ECR Works with ECS

    Build Docker image locally
        |
    docker push -> image stored in ECR (backed by S3)
        |
    ECS Task Definition references the ECR image URI
        |
    ECS pulls image using IAM Role -> runs as container

> 🔴 **Common Mistake:** If ECS cannot pull the image, always check IAM permissions first. A pull failure almost always means a missing policy on the ECS role — not a network problem.

#### Pushing an Image to ECR

```bash
## 1. Authenticate Docker to ECR (token valid 12 hours)
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com

## 2. Create the repository (one-time setup)
aws ecr create-repository \
  --repository-name my-app \
  --image-scanning-configuration scanOnPush=true

## 3. Build your image
docker build -t my-app:latest .

## 4. Tag it with the ECR URI
docker tag my-app:latest \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest

## 5. Push it
docker push \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest
```

> 💡 **Tip:** In the ECR console, click "View push commands" on any repository and AWS gives you the exact commands pre-filled with your account ID and region. No memorization needed.

#### ECR Key Features

* Vulnerability scanning — scans images for security issues automatically on every push
* Image versioning and tags — `v1.0`, `latest`, `prod`, any tag you define
* Lifecycle policies — auto-delete old images to keep storage costs down
* IAM-based access — all permissions managed via IAM policies, same as any other AWS service

Lifecycle policy example — keep only last 10 images:

```json
{
  "rules": [{
    "rulePriority": 1,
    "description": "Keep only last 10 images",
    "selection": {
      "tagStatus": "any",
      "countType": "imageCountMoreThan",
      "countNumber": 10
    },
    "action": { "type": "expire" }
  }]
}
```

---

### Amazon EKS — Elastic Kubernetes Service

#### What is EKS

EKS is AWS's managed Kubernetes service. It runs the Kubernetes control plane for you — you just manage (or let AWS manage) the worker nodes.

Kubernetes is an open-source container orchestration system originally built at Google. It is now the industry standard used on every major cloud and on-premises.

    ECS  -> AWS-proprietary API. Simpler. AWS only.
    EKS  -> Kubernetes API. Open standard. Same YAML manifests work on:
              GKE (Google), AKS (Azure), on-premises, or EKS.
              No rewrite needed when moving between clouds.

Use EKS when: your team already knows Kubernetes, you have a multi-cloud strategy, or you are migrating on-premises Kubernetes workloads to AWS.

#### Key Terminology

| EKS Term | ECS Equivalent | What It Is |
| :--- | :--- | :--- |
| Pod | Task | Smallest unit — one or more containers running together |
| Node | EC2 Instance | The server that runs your pods |
| Node Group | EC2 Launch Type | A group of EC2 instances managed by an Auto Scaling Group |
| Fargate Profile | Fargate Launch Type | Serverless — no nodes to manage |

#### EKS Architecture

    AWS Cloud (VPC)
        |
        |-- AZ 1: Public subnet (ELB, NAT GW) | Private subnet (EKS Node -> Pods)
        |-- AZ 2: Public subnet (ELB, NAT GW) | Private subnet (EKS Node -> Pods)
        |-- AZ 3: Public subnet (ELB, NAT GW) | Private subnet (EKS Node -> Pods)
                                    |
                           Auto Scaling Group
                    (manages adding and removing nodes automatically)

* Nodes run in private subnets — not exposed to the internet
* Load Balancers sit in public subnets and route traffic in
* Nodes spread across multiple AZs for high availability
* ASG manages node scaling at the infrastructure level
* Kubernetes Horizontal Pod Autoscaler handles pod-level scaling

#### EKS Node Types

| | Managed Node Groups | Self-Managed Nodes | AWS Fargate |
| :--- | :--- | :--- | :--- |
| Who manages EC2 | AWS creates and manages | You create and manage | No EC2 at all |
| Control | Medium | Full | None needed |
| Maintenance | Low | High | Zero |
| Spot instances | Yes | Yes | No |
| Best for | Standard workloads | Custom AMIs, full control | Serverless pods |

#### EKS Data Volumes

To attach storage to EKS pods, define a StorageClass manifest. EKS uses a CSI (Container Storage Interface) driver to connect to storage:

| Storage | Use Case |
| :--- | :--- |
| Amazon EBS | Block storage — one pod at a time, fast I/O |
| Amazon EFS | Shared file storage — works with Fargate too |
| Amazon FSx for Lustre | High Performance Computing workloads |
| Amazon FSx for NetApp ONTAP | Enterprise NAS workloads |

> 📌 **Remember:** EFS is the only storage option that works with both EC2 nodes and Fargate pods in EKS. EBS only works with EC2 nodes (one pod at a time).

---

### ECS vs EKS — When to Use Which

| | ECS | EKS |
| :--- | :--- | :--- |
| API | AWS-native | Kubernetes open standard |
| Learning curve | Lower | Higher |
| Best for | AWS-first teams, new workloads | Teams already using Kubernetes |
| Fargate support | Yes | Yes |
| Cloud portability | AWS only | Multi-cloud (Azure, GCP, on-prem) |
| Exam hint | Mentioned as "AWS containers" | Mentioned as "Kubernetes" |

---

### AWS App Runner

App Runner is the simplest way to run a containerized app or source code on AWS. Fully managed — no infrastructure knowledge needed at all.

Give it your code or Docker image. App Runner builds, deploys, and runs it automatically.

    Container Image (Docker) or Source Code
        |
    Configure settings (vCPU, RAM, Auto Scaling, Health Check)
        |
    Create & Deploy
        |
    Access via URL -> app is live immediately

What App Runner handles for you automatically:

* Building and deploying the app
* Auto Scaling up and down
* Load Balancing
* High availability
* HTTPS and encryption
* VPC access (can connect to databases, caches, message queues inside a VPC)

Use cases: web apps, APIs, microservices, rapid production deployments where you want zero infrastructure work.

    ECS/EKS -> full control, more setup
    App Runner -> maximum simplicity, no infrastructure decisions at all

---

### AWS App2Container (A2C)

A2C is a CLI tool that automatically migrates existing Java and .NET web apps into Docker containers — without any code changes.

Use case: you have an old app running on-premises (bare metal, VM) or another cloud and want to containerize and move it to AWS. A2C does the heavy lifting automatically.

    Step 1 - Discover and Analyze
    -> Scan the app, create an inventory, analyze runtime dependencies

    Step 2 - Extract and Containerize
    -> Extract the app with all dependencies, create a Docker image

    Step 3 - Create Deployment Artifacts
    -> Generate ECS Task Definitions and EKS Pod definitions
    -> Create CloudFormation templates (compute, network, CI/CD pipelines)

    Step 4 - Deploy to AWS
    -> Store Docker image in ECR
    -> Deploy to ECS, EKS, or App Runner

Key points:

* No code changes needed — pure lift-and-shift of the existing app
* Works from on-premises, VMs, or any cloud
* Generates all CloudFormation and deployment config automatically
* Supports pre-built CI/CD pipeline setup
* Output: image in ECR -> running in ECS, EKS, or App Runner

---

### Quick Reference

```bash
## ECS -- create a cluster
aws ecs create-cluster --cluster-name my-cluster

## ECS -- register a task definition
aws ecs register-task-definition \
  --family my-app \
  --requires-compatibilities FARGATE \
  --network-mode awsvpc \
  --cpu 512 --memory 1024 \
  --container-definitions '[{
    "name": "my-app",
    "image": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest",
    "portMappings": [{"containerPort": 80}]
  }]'

## ECS -- create a service (2 tasks, Fargate)
aws ecs create-service \
  --cluster my-cluster \
  --service-name my-service \
  --task-definition my-app \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-abc],securityGroups=[sg-xyz],assignPublicIp=ENABLED}'

## ECS -- list running tasks
aws ecs list-tasks --cluster my-cluster

## ECR -- authenticate
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com

## ECR -- create repo with scan on push
aws ecr create-repository \
  --repository-name my-app \
  --image-scanning-configuration scanOnPush=true

## EKS -- create a cluster
aws eks create-cluster \
  --name my-eks-cluster \
  --role-arn arn:aws:iam::123456789012:role/EKSClusterRole \
  --resources-vpc-config subnetIds=subnet-abc,subnet-def

## EKS -- update kubeconfig (so kubectl works with your cluster)
aws eks update-kubeconfig --region ap-south-1 --name my-eks-cluster

## EKS -- check nodes
kubectl get nodes

## EKS -- check pods
kubectl get pods --all-namespaces
```

| Concept | Key Point |
| :--- | :--- |
| ECS + EC2 Launch Type | You manage EC2 instances. ECS Agent must run on each. |
| ECS + Fargate | Serverless. No EC2 to manage. Scale tasks only. |
| EC2 Instance Profile | For ECS Agent only — pulls images, logs, registers cluster |
| ECS Task Role | For the container application — per task, least privilege |
| ECS Service Auto Scaling | Scales tasks (containers), not EC2 instances |
| ECS Capacity Provider | Scales EC2 instances proactively before tasks get stuck |
| ECR image pull failure | Always check IAM permissions first |
| Shared storage for ECS tasks | EFS only — S3 cannot be mounted as a file system |
| EKS | Use when Kubernetes is mentioned or multi-cloud is needed |
| EKS EFS support | EFS works with both EC2 nodes and Fargate pods |
| App Runner | Maximum simplicity — source code or image -> live URL |
| A2C | Containerize existing Java/.NET apps with zero code changes |

## Lambda - Serverless Compute

### Overview and What You Will Learn

Lambda is AWS's serverless compute service. You write a function, tell AWS what triggers it, and AWS runs it on demand — no servers to set up, no OS to patch, no capacity to manage. You pay only for the milliseconds your code actually runs.

By the end of this module you will understand:

* What serverless means and why Lambda exists
* How Lambda compares to EC2 and when to use each
* Language support, triggers, and main integrations
* Pricing model and all limits per region
* Concurrency, throttling, cold starts, and how to fix them
* SnapStart for Java, Python and .NET
* Lambda in VPC, RDS Proxy, and RDS event notifications
* CloudFront Functions and Lambda@Edge for edge compute

---

### Serverless and Why Lambda Exists

Serverless does not mean no servers. It means you do not manage, provision, or see them. AWS handles everything behind the scenes — you only write and deploy code.

Before Lambda, running any code on AWS meant EC2 — a full virtual server running 24/7, billed whether it was doing anything or not.

    EC2 — always on:
    Server runs 24/7
        |
    You pay even when idle
        |
    Traffic spike? Add servers manually
        |
    You manage OS, patching, capacity

    Lambda — on demand:
    Event arrives
        |
    Lambda spins up and runs your function
        |
    Returns result, shuts down
        |
    You pay only for those milliseconds

Think of EC2 as a full-time employee at a desk 24/7, paid whether or not there is work. Lambda is a freelancer who works only when called and gets paid only for time actually worked.

| | EC2 | Lambda |
| --- | --- | --- |
| What | Virtual server | Virtual function |
| Runs | Continuously 24/7 | Only when triggered |
| Scaling | Manual | Automatic |
| Time limit | None | Max 15 minutes |
| Cost | Pay for uptime | Pay per request and duration |

> 📌 **Remember:** Lambda is for short event-driven tasks. Anything longer than 15 minutes or needing a persistent process belongs on EC2 or ECS/Fargate.

---

### Language Support, Integrations, and Pricing

**Supported languages:**

* Node.js (JavaScript)
* Python
* Java
* C# (.NET Core) and PowerShell
* Ruby
* Custom Runtime API — community supported, Rust or Golang are popular examples
* Lambda Container Image — container must implement the Lambda Runtime API. For arbitrary Docker images use ECS or Fargate instead

**Main integrations — services that trigger Lambda:**

    API Gateway   -> HTTP request        -> Lambda -> response
    S3            -> file upload          -> Lambda -> process
    DynamoDB      -> stream change        -> Lambda -> react
    Kinesis       -> stream record        -> Lambda -> consume
    SQS           -> message              -> Lambda -> process
    SNS           -> notification         -> Lambda -> handle
    EventBridge   -> schedule or event    -> Lambda -> run
    CloudWatch    -> alarm                -> Lambda -> react
    Cognito       -> user event           -> Lambda -> handle

**Real example 1 — Serverless thumbnail creation:**

    User uploads full-size image to S3
        |
    S3 triggers Lambda automatically
        |
    Lambda creates thumbnail, pushes to another S3 bucket
        |
    Lambda saves metadata (name, size, date) to DynamoDB
        |
    Lambda shuts down — charged only for seconds it ran

No server watching for uploads. S3 triggers Lambda, Lambda does the work, everything is automatic.

**Real example 2 — Serverless CRON job:**

    CloudWatch EventBridge fires every 1 hour
        |
    Triggers Lambda on schedule
        |
    Lambda runs the task in seconds, shuts down
        |
    You pay only for those seconds — not the full hour

Instead of a server running 24/7 just to execute a job once per hour.

**Pricing:**

Pay per calls:

* First 1,000,000 requests per month — FREE
* After that — $0.20 per 1 million requests

Pay per duration (in 1ms increments):

* 400,000 GB-seconds of compute time per month — FREE
* That equals 400,000 seconds if your function uses 1 GB RAM
* That equals 3,200,000 seconds if your function uses 128 MB RAM
* After free tier — $1.00 per 600,000 GB-seconds

> 💡 **Tip:** Lambda is very cheap and the free tier is generous. It is usually the cheapest compute option for low to medium traffic workloads.

---

### Lambda Limits Per Region

Every Lambda function must operate within these boundaries. If your task exceeds them, Lambda is not the right tool — use EC2 or Fargate instead.

**Execution limits:**

| Limit | Value |
| --- | --- |
| Memory allocation | 128 MB to 10 GB (in 1 MB increments) |
| Max execution time | 900 seconds (15 minutes) |
| Environment variables | 4 KB |
| Disk space in /tmp | 512 MB to 10 GB |
| Concurrent executions | 1000 per region (can increase via support ticket) |

**Deployment limits:**

| Limit | Value |
| --- | --- |
| Compressed package (.zip) | 50 MB |
| Uncompressed size (code + dependencies) | 250 MB |
| Environment variables | 4 KB |

> 💡 **Tip:** If your code and dependencies exceed 250 MB, use the /tmp directory — load extra files from S3 into /tmp at function startup. Your deployment package stays small but you can access larger assets at runtime.

> 📌 **Remember:** Increasing RAM automatically improves CPU and network performance too. Lambda does not have separate CPU controls — RAM is the only knob.

---

### Concurrency, Throttling, and Cold Starts

**What is concurrency:**

Concurrency means how many Lambda functions are running at the same time. If 50 users hit your app simultaneously, Lambda spins up 50 isolated execution environments — each handles one request in parallel.

    1 request   -> 1 Lambda execution environment
    50 requests -> 50 Lambda execution environments
    All finish  -> all shut down automatically

AWS allows up to 1000 concurrent executions per region by default. Need more — open a support ticket to increase the limit.

**Throttling — when the limit is exceeded:**

When requests go beyond 1000 concurrent executions, Lambda throttles — rejects or queues the extra requests. How this plays out depends on the invocation type.

Synchronous invocation — caller waits for response (API Gateway, ALB, SDK):

    User clicks button -> API Gateway calls Lambda -> user waits
        |
    Limit exceeded -> ThrottleError 429 returned immediately
        |
    No automatic retry — app must handle the error itself

Asynchronous invocation — caller does not wait (S3, SNS, EventBridge):

    File uploaded to S3 -> S3 triggers Lambda and moves on
        |
    Limit exceeded -> Lambda retries automatically for up to 6 hours
        |
    Still failing -> sends failed event to Dead Letter Queue (DLQ)
        |
    You inspect DLQ -> find what failed -> fix it

**Concurrency issue — one function starving others:**

Without reserved concurrency, one high-traffic function can consume all 1000 slots and leave nothing for the rest of your account.

    Many users hit app via Load Balancer
        |
    Lambda functions consume all 1000 slots
        |
    Another feature tries to invoke Lambda via API Gateway
        |
    No slots left -> throttled -> user gets error

**Solution — reserved concurrency:**

Set a per-function concurrency limit. This guarantees each function always has capacity.

    Main app function     -> 800 reserved slots
    Other functions       -> 200 remaining slots
    Neither can exceed its limit — both always have capacity

> ⚠️ **Security:** Reserved concurrency also acts as a ceiling — it prevents a runaway function from consuming all resources and impacting your entire account.

**Cold starts:**

Lambda shuts down after finishing. When a new request comes in later, Lambda spins up a brand new instance — loads code, loads dependencies, runs initialization logic. This startup time is a cold start.

    New instance needed:
    Load code and dependencies
        |
    Run init code outside the handler  <- slow part
        |
    Run your actual handler function

First request to a new instance is slow. All following requests on that warm instance are fast. Cold starts hurt most for Java and .NET with heavy initialization.

**Solution 1 — Provisioned Concurrency:**

Keeps a set number of Lambda instances always warm and ready before any request arrives.

    You configure: keep 10 instances always initialized
        |
    AWS pre-warms those 10 instances
        |
    Request arrives -> hits warm instance -> zero cold start

Application Auto Scaling can manage provisioned concurrency on a schedule or by utilization — more warm instances at peak hours, fewer at quiet times. Trade-off: costs extra because you pay for idle warm instances.

> 💡 **Tip:** Use Provisioned Concurrency for user-facing APIs where a slow first response is noticeable and unacceptable.

---

### SnapStart — Free Cold Start Fix for Java, Python and .NET

Provisioned Concurrency solves cold starts but costs extra. SnapStart is free — supported for Java, Python and .NET functions only.

Every cold start goes through three phases:

    Init   <- load code, dependencies, run init code  (slow)
        |
    Invoke <- run your actual handler
        |
    Shutdown

The Init phase is the bottleneck — especially for Java and .NET with heavy class loading.

**How SnapStart works:**

SnapStart runs Init once when you publish a new version, takes a snapshot of the fully initialized state, and caches it. Future cold starts restore from snapshot instead of running Init again.

    You publish a new Lambda version
        |
    Lambda runs Init once
        |
    Snapshot of memory and disk state saved
        |
    New instance needed later -> restore from snapshot
        |
    Jumps straight to Invoke — up to 10x faster, zero extra cost

    Without SnapStart:        With SnapStart:
    Init (slow)               Restore snapshot (fast)
        |                           |
    Invoke                      Invoke
        |                           |
    Shutdown                    Shutdown

> 📌 **Remember:** SnapStart is free. Snapshot is taken once per version publish. Works for Java, Python and .NET only.

---

### Lambda in VPC, RDS Proxy, and RDS Events

**Lambda by default runs outside your VPC:**

Lambda runs in an AWS-owned VPC — completely separate from your private network. Public services like DynamoDB, S3, and public APIs work fine. Private resources do not.

    Default Lambda (AWS-owned VPC):
    Lambda -> DynamoDB (public)     works
    Lambda -> Private RDS           cannot reach
    Lambda -> ElastiCache           cannot reach

**Lambda in VPC — the fix:**

Deploy Lambda inside your own VPC by specifying VPC ID, subnets, and security groups. AWS creates an ENI in your private subnet, giving Lambda a private IP inside your VPC.

    Lambda Function
        |
    ENI in Private Subnet (private IP inside your VPC)
        |
    Amazon RDS (same VPC — reachable now)

RDS Security Group must allow inbound from the Lambda Security Group.

**Problem — too many DB connections at scale:**

Lambda scales to 1000 concurrent executions. Each instance opens its own DB connection. Under high load that is 1000 simultaneous connections to RDS — most databases cannot handle this.

**Solution — RDS Proxy:**

All Lambda functions connect to RDS Proxy instead of directly to RDS. RDS Proxy maintains a pool of shared connections to the database.

    Without RDS Proxy:
    1000 Lambda -> 1000 direct connections -> RDS overwhelmed

    With RDS Proxy:
    1000 Lambda -> RDS Proxy (connection pool) -> few shared connections -> RDS safe

Three benefits of RDS Proxy:

* Scalability — pools and shares DB connections, RDS is never overwhelmed
* Availability — preserves connections during Multi-AZ failover, reduces failover time by 66%
* Security — enforces IAM authentication, stores credentials in Secrets Manager, nothing hardcoded

> ⚠️ **Security:** RDS Proxy is never publicly accessible — it only lives inside your VPC. Lambda must be deployed inside the same VPC to reach RDS Proxy.

**Invoking Lambda from RDS and Aurora:**

RDS PostgreSQL and Aurora MySQL can invoke Lambda functions directly from inside the database instance — useful for triggering events on data changes like sending a welcome email on new user registration.

The DB instance needs outbound network access to Lambda and must have the required IAM permissions configured.

**RDS Event Notifications:**

Notifications about the DB instance itself — not data events, infrastructure events only (created, stopped, started, failover). Sent to SNS or EventBridge with up to 5 minutes delay.

    RDS event (instance started, failover)
        |
    SNS topic or EventBridge
        |
    SQS / Lambda / Email / etc.

---

### CloudFront Functions and Lambda@Edge

**What is the edge:**

Your app runs in one AWS region. Users far away experience higher latency. CloudFront Edge Locations sit physically close to users worldwide. Edge Functions are code attached to your CloudFront distribution that runs at these edge locations — near the user, not back in your region.

**The 4 points where code can run:**

    User
        |
    [Viewer Request]     <- code can run here (both types)
        |
    CloudFront
        |
    [Origin Request]     <- code can run here (Lambda@Edge only)
        |
    Your Origin (S3, EC2, ALB)
        |
    [Origin Response]    <- code can run here (Lambda@Edge only)
        |
    CloudFront
        |
    [Viewer Response]    <- code can run here (both types)
        |
    User

**CloudFront Functions — ultra fast, lightweight tasks:**

* JavaScript only
* Under 1 ms execution time
* Max 2 MB memory, 10 KB package size
* Viewer Request and Viewer Response only — user side only
* No network access, no file system — only modifies request/response headers
* Millions of requests per second
* Very cheap — free tier available, 1/6th the price of Lambda@Edge

Best for: cache key normalization, header manipulation, URL rewrites, JWT token validation.

**Lambda@Edge — heavier tasks needing real power:**

* Node.js and Python
* 5 to 10 seconds execution time
* Up to 10 GB memory, 50 MB package size
* All 4 triggers — can intercept both user side and origin side
* Can call external services, use AWS SDK, access file system and request body
* Thousands of requests per second
* More expensive, no free tier

Best for: longer logic, AWS SDK calls, reading request body, complex authentication.

| | CloudFront Functions | Lambda@Edge |
| --- | --- | --- |
| Language | JavaScript | Node.js, Python |
| Execution time | Under 1 ms | 5 to 10 seconds |
| Memory | 2 MB | 128 MB to 10 GB |
| Package size | 10 KB | 1 MB to 50 MB |
| Triggers | Viewer Request/Response only | All 4 triggers |
| Network access | No | Yes |
| Scale | Millions req/sec | Thousands req/sec |
| Price | Very cheap, free tier | More expensive, no free tier |

Common use cases for both: website security, dynamic routing, SEO, bot mitigation, A/B testing, real-time image transformation, user authentication, user tracking.

---

### Hands-on Lab

**Goal:** Deploy a Python Lambda function and invoke it via CLI.

```bash
# Step 1 — Create a simple function file
cat > lambda_function.py << 'EOF'
import json

def lambda_handler(event, context):
    name = event.get("name", "World")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"Hello {name} from Lambda"})
    }
EOF
```

```bash
# Step 2 — Package it
zip function.zip lambda_function.py
```

```bash
# Step 3 — Create the function (replace role ARN with your own)
aws lambda create-function \
  --function-name devops-demo \
  --runtime python3.12 \
  --role arn:aws:iam::123456789012:role/lambda-role \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --timeout 30 \
  --memory-size 256
```

```bash
# Step 4 — Invoke it
aws lambda invoke \
  --function-name devops-demo \
  --payload '{"name": "Priya"}' \
  output.json

cat output.json
# {"statusCode": 200, "body": "{\"message\": \"Hello Priya from Lambda\"}"}
```

```bash
# Step 5 — Update code after making changes
zip function.zip lambda_function.py

aws lambda update-function-code \
  --function-name devops-demo \
  --zip-file fileb://function.zip
```

```bash
# Step 6 — Check logs in CloudWatch
aws logs describe-log-streams \
  --log-group-name /aws/lambda/devops-demo

aws logs get-log-events \
  --log-group-name /aws/lambda/devops-demo \
  --log-stream-name "<stream-name-from-above>"
```

---

### Quick Reference and Common Mistakes

**Command reference:**

| Task | Command |
| --- | --- |
| Create function | `aws lambda create-function --function-name <name> --runtime python3.12 --role <arn> --handler <handler> --zip-file fileb://fn.zip` |
| Invoke function | `aws lambda invoke --function-name <name> --payload '{}' out.json` |
| Update code | `aws lambda update-function-code --function-name <name> --zip-file fileb://fn.zip` |
| List functions | `aws lambda list-functions` |
| Get config | `aws lambda get-function-configuration --function-name <name>` |
| Update timeout/memory | `aws lambda update-function-configuration --function-name <name> --timeout 60 --memory-size 512` |
| Set reserved concurrency | `aws lambda put-function-concurrency --function-name <name> --reserved-concurrent-executions 100` |

**Common mistakes:**

1. Using Lambda for tasks longer than 15 minutes — Lambda hard stops at 900 seconds no matter what. Use ECS, Fargate, or EC2 for long-running jobs. Lambda is for short event-driven work only.

2. Not setting reserved concurrency — without it, one high-traffic function can eat all 1000 concurrent slots and throttle every other Lambda in your account silently. Always set reserved concurrency for critical functions.

3. Assuming Lambda can reach private RDS by default — it cannot. Lambda runs in an AWS-owned VPC and cannot see your private subnet resources. You must deploy Lambda inside your own VPC with correct subnets and security groups.

4. Connecting Lambda directly to RDS without RDS Proxy — 1000 concurrent Lambda executions means 1000 simultaneous DB connections. Most RDS instances cannot handle this. Always put RDS Proxy in between for Lambda-to-database architectures.

5. Setting SQS visibility timeout shorter than Lambda timeout — if Lambda takes longer to process than the visibility timeout, the message reappears and another Lambda picks it up. Same message processed twice. Set visibility timeout to at least 6x the Lambda timeout.

6. Forgetting that synchronous throttling returns 429 immediately with no retry — API Gateway and ALB do not automatically retry throttled Lambda calls. Your application must catch ThrottleError and implement retry with exponential backoff.

7. Not using SnapStart for Java functions — Java Lambda has some of the heaviest cold starts due to JVM initialization. SnapStart is free, reduces cold start up to 10x, and takes minutes to enable. There is no reason not to use it for Java functions.

## DynamoDB - Serverless NoSQL Database

### Overview and What You Will Learn

DynamoDB is AWS's fully managed NoSQL database. It scales to millions of requests per second, stores trillions of rows and hundreds of TB of data, and delivers single-digit millisecond performance — consistently, no matter how large your data grows. There are no servers to provision, no maintenance windows, and no schema migrations.

By the end of this module you will understand:

* What NoSQL means and how DynamoDB differs from RDS
* Tables, items, attributes, primary keys, and data types
* Read/Write capacity modes — Provisioned vs On-Demand
* DAX — in-memory cache for microsecond latency
* DynamoDB Streams and Kinesis Data Streams integration
* Global Tables for multi-region active-active replication
* TTL — automatic item expiry
* Backups — PITR and on-demand
* S3 integration — export and import

---

### What is DynamoDB and How it Differs from RDS

**SQL (Relational — RDS, MySQL, PostgreSQL):**

* Fixed table schema — every row must follow the same columns
* Relationships between tables using joins and foreign keys
* Schema defined upfront, hard to change later
* Great for complex queries and relational data

**NoSQL (DynamoDB):**

* No fixed schema — each item can have completely different attributes
* No joins between tables
* Schema evolves freely — add new attributes anytime without affecting existing data
* Built for massive scale, single-digit millisecond speed, and flexible data

**Why choose DynamoDB over RDS:**

RDS is the right choice for complex relational queries and structured data with relationships. DynamoDB is the right choice when you need massive scale, consistent speed regardless of data size, and a flexible structure.

Use cases where DynamoDB wins: game scores, user sessions, IoT sensor data, shopping carts, real-time leaderboards — all high volume, simple access patterns where speed matters more than complex queries.

**Key facts:**

* Fully managed — no servers, no patching, no maintenance
* Highly available — data replicated across multiple AZs automatically
* Scales to millions of requests per second and trillions of rows
* Single-digit millisecond performance consistently
* Integrated with IAM for security, authorization and administration
* Serverless — fits perfectly alongside Lambda, API Gateway, and other serverless services
* Standard and Infrequent Access (IA) Table Class available

---

### Tables, Items, Attributes, and Primary Keys

DynamoDB is made of Tables. Each table stores items (like rows) with attributes (like columns). But unlike RDS, items in the same table do not need to have the same attributes.

**Key terms:**

* **Table** — named container for related data. Does not enforce structure. Only rule is every item must have the Primary Key.
* **Item** — one record in a table. Like a row in SQL. Maximum size per item is 400 KB.
* **Attribute** — a field of an item. Different items can have different attributes. Attributes can be added over time and can be null.

**Primary Key — decided at table creation, cannot change:**

Two options:

* Partition Key only — single unique value per item (example: User_ID)
* Partition Key + Sort Key — combination of two keys must be unique together (example: User_ID + Game_ID)

**Data types:**

* Scalar Types — String, Number, Binary, Boolean, Null
* Document Types — List, Map (nested data like JSON objects)
* Set Types — String Set, Number Set, Binary Set

**Flexible attributes in action:**

    RDS — every row must have the same columns:
    ID   Name    Email           Age
    1    Rahul   rahul@mail.com  25
    2    Priya   priya@mail.com  NULL  <- Age must exist even if empty

    DynamoDB — each item has only what it needs:
    Item 1: { ID: 1, Name: "Rahul", Email: "rahul@mail.com", Age: 25 }
    Item 2: { ID: 2, Name: "Priya", Phone: "9876543210",     City: "Pune" }
    Item 3: { ID: 3, Name: "Arjun", Age: 30, Score: 99,      Level: 5 }

Item 2 has Phone and City — no Email at all. Item 3 has Score and Level. All in the same table, no errors. This is why DynamoDB lets you rapidly evolve schemas — new attributes just appear on new items without any migration or ALTER TABLE.

**Table example — game scores:**

    Primary Key                  Attributes
    Partition Key   Sort Key     Score   Result
    (User_ID)       (Game_ID)
    7791a3d6        4421         92      Win
    873e0634        1894         14      Lose
    873e0634        4521         77      Win

User_ID 873e0634 appears twice — same user played two different games. The combination of User_ID + Game_ID is still unique, so both rows are valid. Sort Key allows one user to have multiple items in the same table.

---

### Read and Write Capacity Modes

DynamoDB capacity controls how much read and write throughput your table can handle per second. You choose one mode and can switch between them.

**Provisioned Mode (default):**

You specify upfront how many reads per second (RCU — Read Capacity Units) and writes per second (WCU — Write Capacity Units) your table needs. You pay for that capacity whether you use it or not.

* Good for predictable, steady traffic where you know usage patterns
* Can add Auto-scaling to adjust RCU and WCU automatically within limits you define
* Cheaper per request than On-Demand when traffic is consistent

**On-Demand Mode:**

DynamoDB automatically scales reads and writes up and down instantly based on actual traffic. No capacity planning needed — just works.

* Good for unpredictable traffic, sudden spikes, or new apps where usage is unknown
* Pay only for what you actually use — but more expensive per request than Provisioned
* No throttling — handles any traffic without configuration

| | Provisioned Mode | On-Demand Mode |
| --- | --- | --- |
| Capacity planning | Yes — set RCU and WCU upfront | No — automatic |
| Cost | Cheaper per request | More expensive per request |
| Auto-scaling | Optional add-on | Built-in automatic |
| Throttling risk | Yes if you under-provision | No |
| Best for | Predictable steady traffic | Unpredictable or spiky traffic |

> 💡 **Tip:** Start with On-Demand for new applications — no guessing required. Switch to Provisioned once you understand your traffic pattern to save cost.

---

### DAX — DynamoDB Accelerator

DynamoDB responds in single-digit milliseconds. But for read-heavy applications hitting the same data constantly — a leaderboard, product catalogue, popular items — those milliseconds add up and the database gets congested with repeated reads for the same data.

DAX is a fully managed in-memory cache that sits in front of DynamoDB. Frequently accessed data is stored in memory and returned in microseconds — 10x faster than going to DynamoDB.

**How it works:**

    Application -> DAX Cluster
        |
    Data in cache? -> Return immediately (microseconds)
        |
    Not in cache? -> Fetch from DynamoDB -> cache it -> return
        |
    Cache TTL: 5 minutes by default

* No application code changes — DAX uses the same DynamoDB API. Just point your app to DAX instead of DynamoDB.
* Fully managed and highly available
* Only works with DynamoDB — not a general-purpose cache

**DAX vs ElastiCache — which to use:**

Both are caches but they solve different problems.

DAX caches individual DynamoDB items and query results automatically. No extra code needed.

ElastiCache caches computed results — aggregations, calculations, leaderboards that DynamoDB cannot compute itself. You write the code to store and retrieve from ElastiCache.

    DAX use case:
    App repeatedly reads: Get user where UserID = 101
    Without DAX: App -> DynamoDB (every time)
    With DAX:    First: App -> DynamoDB -> stored in DAX
                 After: App -> DAX (instant, no DB hit)

    ElastiCache use case:
    App calculates: Total sales for all users this month
    Requires reading many records and summing them
    Without cache: recalculate every time (expensive)
    With ElastiCache: calculate once -> store result -> read from cache next time

> 💡 **Tip:** Too many repeated reads hitting DynamoDB -> use DAX. Need to cache a computed or aggregated result -> use ElastiCache.

---

### DynamoDB Streams and Stream Processing

Every time an item is created, updated, or deleted in a DynamoDB table, DynamoDB Streams captures that change as an ordered event. Think of it as a real-time changelog of everything that happened in your table.

**Use cases:**

* React to changes in real-time — user registers, Lambda triggers, welcome email sent
* Real-time analytics — send changes to an analytics pipeline as they happen
* Insert into derived tables — when one table changes, automatically update another
* Cross-region replication — stream changes to keep tables in sync (Global Tables uses this internally)

**Two ways to consume the stream:**

DynamoDB Streams (original):

* 24 hours retention
* Limited number of consumers
* Process using Lambda Triggers or DynamoDB Streams Kinesis Adapter
* Good for simple real-time triggers

Kinesis Data Streams (newer, more powerful):

* 1 year retention
* High number of consumers
* Process using Lambda, Kinesis Data Analytics, Data Firehose, AWS Glue Streaming ETL
* Good for complex processing pipelines, analytics, and long-term archiving

**Full stream processing flow:**

    Application creates/updates/deletes item in DynamoDB Table
        |
    DynamoDB Streams captures the change
        |
    +-- DynamoDB KCL Adapter -> Lambda -> messaging, notifications, DDB Table
    +-- Lambda directly -> transform, filter
    +-- Kinesis Data Streams -> Kinesis Data Firehose -> Amazon S3 (archiving)
    +-- Kinesis Data Streams -> Amazon Redshift (analytics)
    +-- Kinesis Data Streams -> Amazon OpenSearch (indexing/search)

---

### Global Tables — Multi-Region Active-Active

Normally your DynamoDB table lives in one region. Users in other regions experience higher latency. Global Tables makes your table available in multiple regions simultaneously.

**How it works:**

* Same table exists in multiple regions — example US-EAST-1 and AP-SOUTHEAST-2
* Two-way Active-Active replication — changes in either region automatically replicate to all others
* Applications can READ and WRITE to any regional replica — not just a single primary
* DynamoDB Streams must be enabled first — Global Tables uses Streams as the replication engine

**Why Streams must be enabled:**

Global Tables replicate changes across regions by reading from Streams. Streams is the changelog that tells DynamoDB what changed and when. Without Streams running there is no record of changes to send to other regions.

    Enable DynamoDB Streams -> Create Global Table
    Every change recorded in Streams
        |
    DynamoDB uses that log to replicate to other region replicas

**Active-Active vs RDS Multi-AZ:**

RDS Multi-AZ has one primary that accepts writes and one standby — only one region active at a time.

DynamoDB Global Tables has every region fully active — any region accepts reads and writes. A user in Mumbai writes to the AP replica, a user in New York writes to the US replica, both changes replicate to each other automatically.

    Write in US -> appears in AP within seconds
    Write in AP -> appears in US within seconds

> 📌 **Remember:** DynamoDB Streams must be enabled before creating a Global Table. This is a prerequisite, not optional.

---

### TTL — Time To Live

TTL lets you automatically delete items from your table after a set time — no cleanup code, no scheduled jobs, no extra cost.

**How it works:**

* You choose any attribute name — call it ExpTime, TTL, ExpiresAt, whatever you want
* Tell DynamoDB once in table settings: this is my TTL attribute
* When creating an item, set that attribute to an epoch timestamp — a number representing a future date/time
* DynamoDB scans the attribute against current time — when current time passes it, the item is automatically deleted
* Free — does not consume any write capacity

**Real example — session management:**

Every time a user logs in your app saves a session row:

    User_ID   Session_ID  LoginTime   Email           Age
    7791a3d6  111111111   2020-01-01  rahul@gmail.com  25
    8832b1c2  222222222   2020-01-02  priya@gmail.com  30

Users log out but rows stay forever. After years — millions of dead rows, huge table, slow and expensive.

With TTL you add an ExpTime attribute. Row auto-deletes the next day. But if the whole row deletes, Email and Age are lost too.

Solution — split into two tables connected by User_ID:

    Users table (no TTL) — permanent data:
    User_ID   Email           Age  Address
    7791a3d6  rahul@gmail.com  25   Mumbai    <- never deleted

    Sessions table (with TTL) — temporary data:
    User_ID   Session_ID  ExpTime
    7791a3d6  111111111   2020-01-02          <- auto deleted after expiry

Session expires and only the Sessions row deletes. Email, Age, and Address stay safe in the Users table. User logs in again — new session row created, details fetched from Users table using the same User_ID.

Use cases: web session handling, keeping only active/current items, regulatory compliance requiring deletion of user data after a set period.

---

### Backups for Disaster Recovery

**PITR — Point In Time Recovery (continuous backup):**

    Your table running normally
        |
    AWS continuously records every change behind the scenes
        |
    Day 10: accidental bulk delete of 1000 rows
        |
    You trigger restore to Day 9, 11:59 PM
        |
    AWS creates a new table with data from that exact moment
        |
    Your original table is untouched

* Continuously backs up the last 35 days
* Restore to any specific second within that 35-day window
* Must be explicitly enabled — not on by default
* Recovery creates a new table — original is never touched
* Good for: accidental deletes, data corruption, needing to go back to a specific moment

**On-Demand Backups (manual full backup):**

* Take a full backup of your table at any time manually
* Kept until you explicitly delete it — no automatic expiry
* No impact on table performance or latency
* Can be configured through AWS Backup — enables cross-region copy
* Recovery creates a new table
* Good for: long-term retention, compliance, archiving before major releases

---

### DynamoDB Integration with S3

**Export to S3:**

Export your DynamoDB table data to S3 for analytics, auditing, or ETL — without consuming any read capacity from your live table.

* Requires PITR to be enabled
* Can export any point in time within the last 35 days
* Exported in DynamoDB JSON or ION format
* Does not affect table performance — runs in background

Why export to S3:

| Reason | What you get |
| --- | --- |
| Analytics | Query with Athena without touching live table |
| Auditing | Retain snapshots beyond the 35-day PITR limit |
| ETL | Transform data in S3 then reimport into DynamoDB |

**Import from S3:**

* Load data from S3 directly into a new DynamoDB table
* Supports CSV, DynamoDB JSON, and ION format
* Does not consume any write capacity
* Import errors are logged in CloudWatch Logs

**Full flow:**

    Export: DynamoDB -> S3 -> Athena (query and analyze without touching DB)
    Import: S3 (.csv / .json / .ion) -> DynamoDB (new table)

---

### Hands-on Lab

**Goal:** Create a DynamoDB table, insert items, query them, and enable TTL.

```bash
# Step 1 — Create a table with Partition Key and Sort Key
aws dynamodb create-table \
  --table-name GameScores \
  --attribute-definitions \
      AttributeName=UserID,AttributeType=S \
      AttributeName=GameID,AttributeType=S \
  --key-schema \
      AttributeName=UserID,KeyType=HASH \
      AttributeName=GameID,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
```

```bash
# Step 2 — Insert an item
aws dynamodb put-item \
  --table-name GameScores \
  --item '{
    "UserID":  {"S": "rahul-001"},
    "GameID":  {"S": "game-42"},
    "Score":   {"N": "92"},
    "Result":  {"S": "Win"}
  }'
```

```bash
# Step 3 — Get a specific item
aws dynamodb get-item \
  --table-name GameScores \
  --key '{
    "UserID": {"S": "rahul-001"},
    "GameID": {"S": "game-42"}
  }'
```

```bash
# Step 4 — Query all games for a user
aws dynamodb query \
  --table-name GameScores \
  --key-condition-expression "UserID = :uid" \
  --expression-attribute-values '{":uid": {"S": "rahul-001"}}'
```

```bash
# Step 5 — Enable TTL on a table
aws dynamodb update-time-to-live \
  --table-name GameScores \
  --time-to-live-specification \
      "Enabled=true, AttributeName=ExpTime"
```

```bash
# Step 6 — Insert item with TTL (expires in 1 day)
# Epoch timestamp for tomorrow
TOMORROW=$(date -d "+1 day" +%s)

aws dynamodb put-item \
  --table-name GameScores \
  --item '{
    "UserID":  {"S": "rahul-001"},
    "GameID":  {"S": "session-temp"},
    "ExpTime": {"N": "'"$TOMORROW"'"}
  }'
```

---

### Quick Reference and Common Mistakes

**Command reference:**

| Task | Command |
| --- | --- |
| Create table | `aws dynamodb create-table --table-name <name> --attribute-definitions ... --key-schema ... --billing-mode PAY_PER_REQUEST` |
| Put item | `aws dynamodb put-item --table-name <name> --item '{...}'` |
| Get item | `aws dynamodb get-item --table-name <name> --key '{...}'` |
| Query | `aws dynamodb query --table-name <name> --key-condition-expression "PK = :val" --expression-attribute-values '{...}'` |
| Scan table | `aws dynamodb scan --table-name <name>` |
| Delete item | `aws dynamodb delete-item --table-name <name> --key '{...}'` |
| Enable TTL | `aws dynamodb update-time-to-live --table-name <name> --time-to-live-specification "Enabled=true,AttributeName=ExpTime"` |
| Enable PITR | `aws dynamodb update-continuous-backups --table-name <name> --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true` |

**Common mistakes:**

1. Choosing the wrong Primary Key — the Partition Key determines which physical partition holds your data. A poor choice (like a boolean or low-cardinality value) causes hot partitions — one partition gets all the traffic while others sit idle. Choose a high-cardinality attribute like User_ID or Order_ID.

2. Using Scan instead of Query — Scan reads every item in the table and filters after. On a large table this is very slow and expensive. Query uses the Primary Key to go directly to the right partition. Always design your access patterns around Query, not Scan.

3. Picking On-Demand mode for predictable high-volume traffic — On-Demand is more expensive per request. For steady predictable traffic, Provisioned Mode with Auto-scaling is significantly cheaper. Use On-Demand when you genuinely cannot predict traffic.

4. Forgetting to enable Streams before creating Global Tables — DynamoDB Streams is a hard prerequisite for Global Tables. If Streams is not enabled, Global Table creation will fail. Enable it first.

5. Storing large objects directly in DynamoDB — maximum item size is 400 KB. For images, videos, or large files, store the object in S3 and save only the S3 URL as an attribute in DynamoDB. This also makes your DynamoDB reads faster and cheaper.

6. Not enabling PITR for production tables — PITR is not on by default. Without it you have no granular recovery option if someone accidentally deletes data. Enable it on every production table — the cost is minimal compared to losing data.

7. Using DynamoDB for complex relational queries — DynamoDB has no joins, no GROUP BY, no complex aggregations. If your access patterns require these, RDS or Aurora is the right tool. DynamoDB shines for simple, high-volume key-value or document lookups at scale.

## API Gateway, Step Functions, and Cognito

### Overview and What You Will Learn

These three services complete the serverless stack. API Gateway exposes your Lambda functions as public HTTP APIs. Cognito handles user authentication so your apps know who is making requests. Step Functions orchestrates multiple Lambda functions and services into reliable workflows.

By the end of this module you will understand:

* What API Gateway does and why it exists
* All three integration types — Lambda, HTTP, and AWS Service
* Endpoint types — Edge-Optimized, Regional, and Private
* API Gateway security — IAM, Cognito, and Custom Authorizers
* Step Functions — visual workflow orchestration for Lambda and other services
* Amazon Cognito — User Pools for app login, Identity Pools for direct AWS access
* Row-level security in DynamoDB using Cognito Identity Pools

---

### API Gateway — Public Front Door for Lambda

Lambda functions have no public URL by default. You cannot call them from a browser or mobile app. API Gateway solves this — it sits in front of Lambda and gives it a public endpoint that anyone can call over HTTPS.

**Full serverless API pattern:**

    Client calls: https://api.myapp.com/users
        |
    API Gateway receives the request
        |
    Forwards to Lambda
        |
    Lambda reads/writes DynamoDB and returns result
        |
    API Gateway sends response back to client

No servers to manage. Fully serverless end to end.

**What API Gateway handles for you:**

* No infrastructure to manage — works with Lambda, fully serverless
* API versioning — run v1 and v2 at the same time without breaking existing clients
* Multiple environments — dev, test, prod all separate with their own stages
* Security — authentication and authorization for every request
* API keys and request throttling — limit requests per second per client
* Cache API responses — same request returns cached result instead of invoking Lambda every time
* Transform and validate requests and responses
* WebSocket support — real-time two-way communication for chat apps and live dashboards
* Swagger and OpenAPI import — quickly define APIs from existing specs

---

### API Gateway Integrations

API Gateway is a front door. Behind it you connect to different backends depending on your architecture.

**Lambda Function:**

Most common pattern — fully serverless. API Gateway calls Lambda, Lambda does the work.

    GET /users -> API Gateway -> Lambda -> DynamoDB -> return user list

**HTTP:**

API Gateway sits in front of an existing HTTP backend — on-premises servers, an ALB, or any HTTP service. You add rate limiting, caching, authentication, and API keys to an existing backend without changing it.

    Client -> API Gateway (adds auth, throttling, caching) -> Your existing HTTP backend

**AWS Service Direct Integration:**

API Gateway calls another AWS service directly — no Lambda needed in the middle.

    Client -> API Gateway -> SQS (post message directly)
    Client -> API Gateway -> Step Functions (start workflow directly)
    Client -> API Gateway -> Kinesis Data Streams (send record directly)

Why use this: you get authentication, public access, and rate control without writing any Lambda code for simple pass-through operations.

**Kinesis Data Streams example:**

    Client sends data
        |
    API Gateway forwards records directly to Kinesis Data Streams
        |
    Kinesis Data Firehose reads and stores JSON files in S3

No Lambda in the middle — API Gateway talks directly to Kinesis.

---

### API Gateway Endpoint Types

**Edge-Optimized (default) — for global users:**

Requests travel through the nearest CloudFront Edge Location first, then reach your API Gateway in one region. Reduces latency for users worldwide.

    User anywhere in the world
        |
    CloudFront Edge Location (nearest to user)
        |
    API Gateway (one region, e.g. ap-south-1)
        |
    Lambda / Backend

Best for public APIs accessed by users across different countries.

**Regional — for users in the same region:**

No CloudFront in front. Request goes directly to the API Gateway region. You can manually attach your own CloudFront distribution for more control over caching strategies.

    User in same region
        |
    API Gateway (same region)
        |
    Lambda / Backend

Best for APIs where all users and services are in the same region.

**Private — internal only:**

Not accessible from the internet at all. Only resources inside your VPC can reach it using an interface VPC endpoint (ENI). A resource policy defines exactly who inside the VPC can call it.

    Your VPC
        |
    ENI (interface VPC endpoint)
        |
    API Gateway (private, no internet access)
        |
    Lambda / Backend

Best for internal microservices and backend-to-backend communication.

| Endpoint Type | Who can access | CloudFront |
| --- | --- | --- |
| Edge-Optimized | Everyone globally | Automatic via CloudFront |
| Regional | Users in same region | Manual and optional |
| Private | VPC only via ENI | None |

---

### API Gateway Security

**User Authentication — who is allowed to call your API:**

IAM Roles — for internal AWS services and applications. An EC2 instance or Lambda function calling your API uses AWS credentials automatically. No login flow needed.

Cognito User Pools — for external users like mobile or web app users. User logs into Cognito, gets a token, sends that token with every API request. API Gateway validates the token with Cognito automatically.

Custom Authorizer — your own Lambda function that runs before every request. You write the logic yourself — validate a JWT, check a database, call an external auth service, whatever you need.

**Custom Domain Name with HTTPS:**

Give your API a clean URL like api.myapp.com instead of the ugly default AWS URL. Requires an SSL certificate from ACM (AWS Certificate Manager).

Certificate location rules:

* Edge-Optimized endpoint — certificate must be in us-east-1 (CloudFront requires it)
* Regional endpoint — certificate must be in the same region as the API Gateway

Must also set up a CNAME or A-alias record in Route 53 pointing your domain to the API Gateway URL.

---

### Step Functions — Serverless Workflow Orchestration

Imagine you have five Lambda functions that need to run in order — validate order, charge payment, send confirmation, update inventory, notify warehouse. Without Step Functions you write all the sequencing, error handling, and retry logic yourself across multiple Lambda functions.

Step Functions lets you build a visual workflow that coordinates Lambda functions and other services. You define the steps, transitions, conditions, and error handling visually or in JSON — Step Functions runs them and tracks the state of each step.

**How it works:**

    Start
        |
    Step 1 — Validate order (Lambda)
        |
    Step 2 — Charge payment (Lambda)
        |
    Step 2 fails? -> catch error -> route to refund step
        |
    Step 3 — Send confirmation email (Lambda)
        |
    End

If any step fails, Step Functions catches the error and handles it automatically — retry, route to a fallback step, or stop the workflow and report the failure.

**Features:**

* Sequence — run steps one after another in a defined order
* Parallel — run multiple steps simultaneously
* Conditions — if/else branching based on the output of a step
* Timeouts — wait for a set time before moving to the next step
* Error handling — catch errors and retry automatically or route to fallback steps
* Human approval — pause the workflow and wait for a person to approve before continuing. Example: a manager approves a large purchase before the order ships.

**Integrations:**

Step Functions can orchestrate: Lambda functions, EC2, ECS, on-premises servers via Systems Manager, API Gateway, SQS queues, SNS topics, DynamoDB, S3, and more.

**Use cases:**

* Order fulfillment — validate, charge, notify, ship — all coordinated with retries and error handling
* Data processing pipelines — extract, transform, load — step by step with failure handling
* Multi-step approval workflows — submit, review, approve, execute
* Any workflow where multiple services need to run in a controlled, reliable sequence

> 📌 **Remember:** Step Functions is the right tool when multiple Lambda functions need to run in a specific order with conditions, retries, and error handling. Without it, this logic is scattered across multiple functions and hard to maintain.

---

### Amazon Cognito — User Authentication

When you build a web or mobile app, users need to sign up, log in, and be identified. Cognito handles all of that — user management, authentication, and access control — without building it from scratch.

Cognito has two separate services that do different jobs.

**Cognito User Pools — login for your app users:**

User Pools is a serverless database of your app's users. It handles everything related to signing in.

Features:

* Username or email plus password login
* Password reset flows
* Email and phone number verification
* Multi-factor authentication (MFA)
* Federated Identities — let users log in with Google, Facebook, or SAML instead of creating a new account

**How it works with API Gateway:**

    User logs in -> sends credentials to Cognito User Pools
        |
    Cognito returns a Token (JWT)
        |
    User calls API Gateway and passes that Token
        |
    API Gateway validates Token with Cognito
        |
    Valid -> request passes through to Lambda backend

**How it works with ALB:**

    User authenticates with Cognito -> gets Token
        |
    User sends request to ALB with Token
        |
    ALB validates Token with Cognito
        |
    Valid -> routes request to Target Group (EC2, Lambda, ECS)

**Cognito Identity Pools — direct AWS access for users:**

User Pools gives users a token to call your API. But what if users need to access AWS services directly — read from a private S3 bucket, write to DynamoDB, stream from Kinesis?

Identity Pools gives users temporary AWS credentials (like a short-lived IAM role) so they can access AWS services directly without going through your backend.

**How it works:**

    User logs in via Google, Facebook, or Cognito User Pools -> gets login token
        |
    Sends token to Identity Pools: "here is proof of who I am"
        |
    Identity Pools validates with the login provider
        |
    Exchanges token for temporary AWS credentials
        |
    User uses credentials directly to access S3, DynamoDB, Kinesis

IAM policies for those credentials are defined inside Cognito. You can customize them per user using their Cognito identity ID for fine-grained control. Separate default IAM roles for authenticated users and guest users.

**Row-level security in DynamoDB using Identity Pools:**

This is a powerful pattern. Each user sees only their own rows in DynamoDB — not other users' data.

The IAM policy attached to temporary credentials uses a condition:

    Condition: dynamodb:LeadingKeys matches ${cognito-identity.amazonaws.com:sub}

This is the logged-in user's unique Cognito identity ID. The policy only allows access to DynamoDB rows where the Partition Key matches their own Cognito ID.

    User A (Cognito ID: abc123) -> can only read rows where UserID = abc123
    User B (Cognito ID: xyz789) -> can only read rows where UserID = xyz789

Each user is locked to their own data automatically by the IAM policy — no extra application code needed.

**Simple summary:**

    Cognito User Pools   -> login for your app users -> returns Token -> use with API Gateway or ALB
    Cognito Identity Pools -> give users temporary AWS credentials -> direct S3, DynamoDB access

**Cognito vs IAM — when to use which:**

| | IAM | Cognito |
| --- | --- | --- |
| For | Internal AWS users and services | External app users |
| Scale | Small number of identities | Hundreds of millions of users |
| Use case | Developers, EC2 roles, Lambda | Mobile users, web app users |
| Login type | AWS credentials | Username/password, Google, Facebook, SAML |

> 💡 **Tip:** If you see "hundreds of users", "mobile users", or "authenticate with Google/Facebook/SAML" in a question — the answer is Cognito, not IAM.

---

### Serverless Architecture Patterns

Understanding individual services is only half the picture. What matters in real architecture — and in the Solutions Architect exam — is knowing how these services combine. These two patterns show how everything covered in this module works together as a complete system.

---

**Pattern 1 — Food Delivery App (Swiggy/Zomato style)**

Requirements: users log in, browse restaurants, place orders, upload a profile photo to their own private S3 folder, and read menu data that rarely changes but gets hit thousands of times per second.

How it is built:

    Mobile Client
        |
    REST HTTPS -> Amazon API Gateway
        |                  |
    Verify auth       invoke Lambda
        |                  |
    Amazon Cognito    Query / read
    (User Pools)           |
                       DAX Caching Layer  <- menu data cached here
                           |
                       Amazon DynamoDB   <- orders and user data stored here

Cognito User Pools handles login and returns a token. API Gateway validates that token on every request before passing it to Lambda. Lambda queries DynamoDB for order data. Restaurant menu data — read thousands of times per second but almost never written — is served through DAX so DynamoDB is never hit for repeated reads. API Gateway response caching is also enabled so popular endpoints like GET /restaurants return a cached response without invoking Lambda at all.

For S3 direct access — users need to upload and retrieve their own profile photos without routing through Lambda:

    Mobile Client authenticates with Cognito
        |
    Cognito Identity Pools issues temporary AWS credentials
        |
    Mobile Client uses credentials to access S3 directly
        |
    IAM policy restricts access to only their own folder:
    s3://foodapp-profiles/users/${cognito-identity.amazonaws.com:sub}/*

Each user can only touch their own folder. No Lambda in the path — the mobile app talks directly to S3 using scoped temporary credentials. This is the Identity Pools pattern for direct AWS resource access.

Services used and why:

* API Gateway — public HTTPS endpoint, request throttling, response caching
* Lambda — business logic for orders, search, notifications
* DynamoDB — orders, user profiles, restaurant data
* DAX — caching layer for menu data that is read-heavy and write-rarely
* Cognito User Pools — login, token issuance, API Gateway integration
* Cognito Identity Pools — temporary credentials for direct S3 access
* S3 — profile photo storage with per-user folder isolation

> 💡 **Tip:** When a question describes users who need to directly access their own S3 folder or DynamoDB rows from a mobile app, the answer is always Cognito Identity Pools — not User Pools, not IAM users.

---

**Pattern 2 — E-Learning Platform (DevOps Network style)**

Requirements: course pages scale globally and load fast, a REST API serves dynamic content, data is available with low latency worldwide, new students get a welcome email automatically, and instructors uploading a video get a thumbnail generated without any manual step.

How it is built layer by layer:

Layer 1 — Serving static content globally:

    Client (anywhere in world)
        |
    Amazon CloudFront (Edge Locations worldwide)
        |
    Amazon S3 (static files — HTML, CSS, JS, images)

CloudFront caches static course pages at edge locations close to every student. S3 stores the files. An Origin Access Control (OAC) policy on S3 ensures only CloudFront can read the bucket — no direct public S3 access, all traffic goes through CloudFront.

Layer 2 — Dynamic REST API for course data:

    Client
        |
    CloudFront -> Amazon API Gateway
        |
    invoke AWS Lambda
        |
    Query / read -> DAX Caching Layer -> DynamoDB Global Tables

Lambda handles dynamic queries — enrolled courses, progress, quiz results. DAX caches frequently read course content so the same data is not fetched from DynamoDB repeatedly. DynamoDB Global Tables replicates data across multiple regions — a student in Mumbai reads from the AP replica, a student in London reads from the EU replica. Both get single-digit millisecond responses regardless of where the data was originally written.

Layer 3 — Welcome email when a student enrolls:

    Student enrolls -> new item written to DynamoDB
        |
    DynamoDB Streams captures the change
        |
    Lambda triggered by the stream
        |
    Lambda assumes IAM Role with SES permission
        |
    Amazon SES sends welcome email to the student

No polling, no scheduled jobs. The moment a new row appears in DynamoDB, Streams fires the event, Lambda picks it up and sends the email. Fully event-driven.

Layer 4 — Auto thumbnail generation when instructor uploads a video:

    Instructor uploads video to S3
        |
    S3 triggers Lambda (optional: via SNS for fan-out)
        |
    Lambda generates thumbnail
        |
    Thumbnail stored in separate S3 bucket
        |
    SNS optionally notifies other services (SQS, email)

S3 can trigger Lambda directly for simple cases. If multiple services need to react to the same upload — thumbnail generation, virus scan, metadata extraction — put SNS in the middle and fan out to multiple SQS queues, each with its own Lambda consumer.

Services used and why:

* CloudFront + S3 + OAC — globally distributed static content, secure bucket policy
* API Gateway — public REST API with throttling and caching
* Lambda — course queries, email triggering, thumbnail generation
* DynamoDB Global Tables — multi-region active-active, low latency worldwide
* DAX — caching layer for read-heavy course content
* DynamoDB Streams — event source for real-time triggers
* Amazon SES — transactional email for welcome and notifications
* SNS + SQS — fan-out pattern for multiple consumers on one S3 event
* Cognito — not needed here since the REST API is public, but would be added for student login

> 📌 **Remember:** DynamoDB Streams must be enabled before Global Tables can be created. Streams is also what makes the welcome email trigger possible — it is the changelog that Lambda listens to.

> 💡 **Tip:** S3 can only send one event notification per prefix per event type. If you need multiple services to react to the same upload, the pattern is S3 -> SNS -> multiple SQS queues, each consumed by a separate Lambda. This is the fan-out pattern applied to storage events.

---

**Goal:** Deploy a serverless REST API with Lambda and API Gateway.

```bash
# Step 1 — Create a Lambda function for the API
cat > api_handler.py << 'EOF'
import json

def lambda_handler(event, context):
    method = event.get("httpMethod", "GET")
    path   = event.get("path", "/")

    if method == "GET" and path == "/users":
        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps([
                {"id": 1, "name": "Rahul", "city": "Mumbai"},
                {"id": 2, "name": "Priya", "city": "Pune"}
            ])
        }

    return {
        "statusCode": 404,
        "body": json.dumps({"error": "Not found"})
    }
EOF

zip api.zip api_handler.py
```

```bash
# Step 2 — Create the Lambda function
aws lambda create-function \
  --function-name serverless-api \
  --runtime python3.12 \
  --role arn:aws:iam::123456789012:role/lambda-role \
  --handler api_handler.lambda_handler \
  --zip-file fileb://api.zip
```

```bash
# Step 3 — Create a REST API in API Gateway
aws apigateway create-rest-api \
  --name "DevOpsNetworkAPI" \
  --description "Serverless REST API demo"
# Note the id field in the response — you will need it as API_ID
```

```bash
# Step 4 — Deploy the API to a stage
aws apigateway create-deployment \
  --rest-api-id <API_ID> \
  --stage-name prod
# Your API is now live at:
# https://<API_ID>.execute-api.<region>.amazonaws.com/prod
```

```bash
# Step 5 — Test with curl
curl https://<API_ID>.execute-api.ap-south-1.amazonaws.com/prod/users
```

---

### Quick Reference and Common Mistakes

**Command reference:**

| Task | Command |
| --- | --- |
| Create REST API | `aws apigateway create-rest-api --name <name>` |
| List APIs | `aws apigateway get-rest-apis` |
| Deploy API | `aws apigateway create-deployment --rest-api-id <id> --stage-name prod` |
| Create Cognito User Pool | `aws cognito-idp create-user-pool --pool-name <name>` |
| List User Pools | `aws cognito-idp list-user-pools --max-results 10` |
| Create app client | `aws cognito-idp create-user-pool-client --user-pool-id <id> --client-name <name>` |
| List Step Functions | `aws stepfunctions list-state-machines` |
| Start execution | `aws stepfunctions start-execution --state-machine-arn <arn> --input '{"key": "value"}'` |
| List executions | `aws stepfunctions list-executions --state-machine-arn <arn>` |

**Common mistakes:**

1. Forgetting that Lambda has no public URL by default — a Lambda function cannot be called from a browser or mobile app without API Gateway in front. Lambda is always private until you add a trigger like API Gateway or a Function URL.

2. Choosing IAM for external user authentication — IAM is for AWS services and internal users, not for app users. For mobile users, web app users, or social login, always use Cognito User Pools. The exam consistently tests this distinction.

3. Deploying API Gateway without a stage — your API is not publicly accessible until you create a Deployment to a Stage (prod, dev, test). Forgetting this step is a very common mistake when testing a new API.

4. Using Edge-Optimized endpoint with a Regional ACM certificate — Edge-Optimized routes through CloudFront, which requires the SSL certificate to be in us-east-1 specifically. Using a certificate from a different region will fail. Regional endpoints use the certificate from their own region.

5. Building multi-step Lambda workflows without Step Functions — chaining Lambda functions by having one Lambda directly call another creates tight coupling, no visibility, no error handling, and no retry logic. Step Functions handles all of this and gives you a visual view of every execution.

6. Using Cognito User Pools when users need direct AWS access — User Pools gives tokens for calling your API. If users need to read S3 or write to DynamoDB directly, they need Identity Pools for temporary AWS credentials. These are two different services solving two different problems.

7. Not applying row-level security for multi-tenant DynamoDB — if your app stores data for multiple users in one DynamoDB table and you do not restrict access, any authenticated user can potentially read or modify any row. Use Cognito Identity Pools with a Partition Key condition in the IAM policy to lock each user to their own data.

## AWS Databases - Choosing and Using the Right Database

### Overview and What You Will Learn

AWS offers over 10 different managed database services. Using the wrong one for your workload means poor performance, high cost, or unnecessary complexity. The skill is not knowing every database deeply — it is knowing which one to reach for and why.

By the end of this module you will understand:

* The full landscape of AWS database types and what each solves
* How to choose the right database based on your workload questions
* RDS and Aurora — when to use each and what sets Aurora apart
* ElastiCache — Redis vs Memcached and the two caching patterns
* DynamoDB — when NoSQL fits and when it does not
* DocumentDB, Neptune, Keyspaces, and Timestream — what they are and when they appear
* How all these databases fit into real production architectures

---

### Why This Matters

Picking the wrong database is one of the most expensive mistakes in system design. A relational database under a social graph workload will fall apart at scale. A key-value store for a reporting system will make queries painful. AWS gives you the right tool for every data pattern — but only if you know which tool fits which pattern. Every AWS architect decision eventually comes back to: what is the data shape, how is it accessed, and how does it scale.

---

### Database Types in AWS — The Full Map

Before picking a database, understand what category your data and access pattern falls into.

    RDBMS (SQL / OLTP)
      RDS, Aurora
      Great for: structured data, joins, transactions
      Use when: data has clear relationships, consistency matters

    NoSQL (no joins, flexible schema)
      DynamoDB (JSON documents, key-value)
      ElastiCache (key-value, in-memory)
      DocumentDB (JSON, MongoDB-compatible)
      Neptune (graph relationships)
      Keyspaces (wide-column, Cassandra-compatible)
      Use when: scale > structure, schema evolves, millisecond latency needed

    Object Store
      S3, Glacier
      Great for: large files, backups, archives, static assets

    Data Warehouse (OLAP / Analytics)
      Redshift, Athena, EMR
      Great for: analytical queries on large historical datasets

    Search
      OpenSearch
      Great for: full-text search, unstructured data, log analysis

    Graph
      Neptune
      Great for: social networks, fraud detection, recommendation engines

    Ledger
      Amazon Quantum Ledger Database (QLDB)
      Great for: immutable financial transaction history

    Time Series
      Amazon Timestream
      Great for: IoT sensor data, metrics, real-time analytics over time

---

### How to Choose the Right Database

Before picking any database, answer these questions about your workload:

* Read-heavy, write-heavy, or balanced? What are the throughput needs?
* Will the data change? Does it need to scale or fluctuate during the day?
* How much data and for how long? Average object size? How is it accessed?
* Where is the source of truth? Data durability requirements?
* Latency requirements? Concurrent users?
* Data model — joins needed? Structured or semi-structured? Documents or graphs?
* Strong schema or flexibility? Reporting or transactions?
* License costs? Is switching to a cloud-native DB like Aurora worth it?

    Decision flow:

    Relational data with joins + transactions?
      -> RDS or Aurora

    Need more performance, less maintenance than RDS?
      -> Aurora

    Unpredictable or intermittent workload?
      -> Aurora Serverless

    Key-value or JSON documents, massive scale, millisecond reads?
      -> DynamoDB

    MongoDB workloads, JSON documents with complex queries?
      -> DocumentDB

    In-memory cache to reduce DB load?
      -> ElastiCache (Redis or Memcached)

    Graph relationships (social network, fraud, recommendations)?
      -> Neptune

    Apache Cassandra workloads, IoT device data, time-series-ish?
      -> Keyspaces

    Time-stamped metrics, IoT sensor streams, real-time analytics?
      -> Timestream

    Full-text search, log analysis, unstructured data?
      -> OpenSearch

    Large files, backups, static assets?
      -> S3 or Glacier

---

### Amazon RDS — Managed Relational Database

RDS (Relational Database Service) is a managed service for standard SQL databases. AWS handles provisioning, OS patching, backups, monitoring, Multi-AZ failover, and scaling. You manage the schema and queries. You cannot SSH into the instance.

**Supported engines:** PostgreSQL, MySQL, MariaDB, Oracle, Microsoft SQL Server, IBM DB2, Aurora.

Key capabilities:

* Provisioned instance size and EBS volume type and size
* Storage Auto Scaling — grows automatically when free space is low
* Read Replicas for read scaling (up to 15, ASYNC replication)
* Multi-AZ for disaster recovery (SYNC replication, standby serves no traffic)
* Automated backups with point-in-time restore up to 35 days
* Manual snapshots for long-term retention
* KMS encryption at rest, SSL in transit
* IAM Authentication, integration with Secrets Manager
* RDS Custom — for Oracle and SQL Server when you need OS-level access

> 📌 **Remember:** Read Replicas = read scaling. Multi-AZ = disaster recovery. They solve different problems and are often used together.

**Use case:** store relational datasets, perform SQL queries, run OLTP transactions.

---

### Amazon Aurora — AWS's High-Performance Relational Engine

Aurora is AWS's own proprietary database engine — PostgreSQL and MySQL compatible, so existing drivers and queries work without changes. Built from scratch for the cloud with a distributed storage layer.

    Aurora vs Standard RDS:
      5x faster than MySQL on RDS
      3x faster than PostgreSQL on RDS
      Sub-10ms replica lag vs seconds for standard RDS
      Failover under 30 seconds vs 60-120 seconds for RDS Multi-AZ
      Storage auto-grows 10 GB at a time up to 128 TB
      6 copies across 3 AZs — self-healing at storage level
      Up to 15 Read Replicas
      Writer Endpoint -> always points to master
      Reader Endpoint -> load balances across all replicas
      Costs 20% more than RDS but significantly more capable

**Aurora Serverless** — for unpredictable or intermittent workloads. No instance to manage. Scales to zero when idle, scales up on connection. Pay per second.

**Aurora Global** — up to 10 secondary read-only regions. Cross-region replication lag under 1 second. Promote a secondary region in under 1 minute for disaster recovery.

**Aurora Machine Learning** — run ML predictions via SQL using SageMaker and Comprehend directly from your queries.

**Aurora Database Cloning** — create a staging database from production data in minutes using copy-on-write. No impact on production.

**Use case:** same as RDS but when you need less maintenance, more performance, more flexibility, or global reach.

---

### Amazon ElastiCache — In-Memory Caching

ElastiCache is managed Redis or Memcached. In-memory data store with sub-millisecond latency. Reduces load on your primary database by caching frequently-read data.

> 🔴 **Common Mistake:** ElastiCache does not work automatically. Your application code must be written to check the cache first, then fall back to the database. This requires code changes.

**Redis vs Memcached:**

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Multi-AZ with auto-failover | Yes | No |
| Read Replicas | Yes | No |
| Data persistence | Yes (AOF) | No |
| Backup and restore | Yes | No |
| Data structures | Strings, Sets, Sorted Sets, Hashes | String only |
| Multi-threaded | No | Yes |

Choose Redis for almost all production use cases. Choose Memcached only for simple pure caching where data loss on restart is acceptable.

**Two caching patterns:**

Lazy Loading — check cache first. Cache hit returns instantly. Cache miss queries the DB, stores result in cache, returns to user. Only caches what is actually requested.

Session Store — write user session to ElastiCache instead of EC2 memory. Any instance behind a load balancer can read the session. Eliminates the need for sticky sessions.

**Security:** IAM for AWS API access. Redis AUTH password for connection-level security. SSL in-flight. Security Groups for network control.

**Use case:** key-value store, frequent reads, fewer writes, cache results for DB queries, store session data for websites.

---

### Amazon DynamoDB — Serverless NoSQL at Scale

DynamoDB is AWS's fully managed proprietary NoSQL database. Millisecond latency at any scale, serverless, Multi-AZ by default. No schema enforcement — each item can have different attributes.

    When to use DynamoDB:
      Data does not need joins
      Schema evolves frequently (great for agile development)
      Need single-digit millisecond reads at massive scale
      Serverless — no capacity planning needed (On-Demand mode)
      Need global multi-region active-active (Global Tables)

    When NOT to use DynamoDB:
      You need SQL joins across multiple tables
      Complex reporting queries
      ACID transactions across many tables (use RDS instead)

**Capacity modes:**

* On-Demand — pay per request, no capacity planning, scales automatically. Use for unpredictable workloads.
* Provisioned — set read and write capacity units. Can add Auto Scaling. Cheaper for predictable workloads.

**DAX (DynamoDB Accelerator)** — in-memory cache specifically for DynamoDB. Microsecond read latency. No application code changes needed (unlike ElastiCache). Use for read-heavy, repeated-access patterns like leaderboards and product catalogs.

**DynamoDB Streams** — ordered stream of every change (insert, update, delete) to your table. Integrate with Lambda for event-driven processing. Required prerequisite for Global Tables.

**Global Tables** — active-active multi-region replication. Writes accepted in any region and replicated everywhere. Requires DynamoDB Streams enabled.

**TTL** — automatically delete items after a set expiry timestamp. No extra cost. Use for session data, temporary tokens, cache entries.

**Backups** — automated backups up to 35 days with PITR (restore to a new table). On-demand backups for long-term retention. Export to S3 without using RCU.

**Use case:** serverless applications, small documents under 100 KB, distributed cache, rapidly evolving schemas.

---

### Amazon DocumentDB — MongoDB-Compatible Document Database

DocumentDB is AWS's implementation of MongoDB — a NoSQL document database that stores, queries, and indexes JSON data.

* MongoDB-compatible — same queries, drivers, and tools work
* Fully managed, highly available with replication across 3 AZs
* Storage automatically grows in 10 GB increments
* Scales automatically to millions of requests per second
* Similar deployment and cluster concepts as Aurora

> 📌 **Remember:** DocumentDB is to MongoDB what Aurora is to PostgreSQL/MySQL. If your team uses MongoDB and wants a managed AWS service, DocumentDB is the answer.

**Use case:** store, query, and index JSON documents. Content management, catalogs, user profiles, any MongoDB workload migrating to AWS.

---

### Amazon Neptune — Graph Database

Neptune is a fully managed graph database. A graph database stores data as nodes (entities) and edges (relationships between entities) rather than rows and columns.

    Example graph:
      Rahul --[follows]--> Priya
      Priya --[follows]--> Amit
      Amit  --[likes]---> Post #42
      Post #42 --[tagged]--> "DevOps"

Neptune can answer queries like "find all people Rahul follows who also liked something tagged DevOps" — queries that would require many expensive JOINs in a relational database.

* Highly available across 3 AZs with up to 15 read replicas
* Stores up to billions of relations
* Millisecond-latency queries on highly connected datasets
* Optimized for complex and hard graph queries

**Neptune Streams** — real-time ordered stream of every graph change. Accessible via HTTP REST API. Use to sync Neptune data to S3, OpenSearch, or ElastiCache.

**Use case:** social networks (users, friends, posts, likes), fraud detection (transaction relationship patterns), knowledge graphs (Wikipedia-style), recommendation engines.

---

### Amazon Keyspaces — Apache Cassandra-Compatible

Keyspaces is a managed Apache Cassandra-compatible database service. Apache Cassandra is an open-source wide-column NoSQL database built for massive write throughput at scale.

* Serverless, scalable, fully managed by AWS
* Tables auto-scale up and down based on traffic
* Tables replicated 3 times across multiple AZs
* Use Cassandra Query Language (CQL) — same as Apache Cassandra
* Single-digit millisecond latency at any scale
* On-demand or provisioned capacity mode with auto-scaling
* Encryption, backup, PITR up to 35 days

**Use case:** store IoT device information, time-series data, high-write-throughput workloads, any existing Apache Cassandra workload migrating to AWS without refactoring.

---

### Amazon Timestream — Time Series Database

Timestream is a fully managed, fast, scalable, serverless time series database. A time series database is built specifically for data that is recorded over time — sensor readings, metrics, events with timestamps.

* Automatically scales up and down to adjust capacity
* Stores and analyzes trillions of events per day
* 1,000x faster and 1/10th the cost of relational databases for time series data
* Scheduled queries, multi-measure records, SQL compatibility
* Data storage tiering — recent data in memory, historical data in cost-optimized storage
* Built-in time series analytics functions — identify patterns in near real-time
* Encryption in transit and at rest

**Timestream architecture — typical ingestion sources:**

    AWS IoT
    Kinesis Data Streams
    Prometheus / Telegraf / Amazon MSK
      -> Amazon Timestream
          -> Amazon QuickSight  (dashboards)
          -> Amazon SageMaker   (ML on time-series data)
          -> Grafana            (monitoring dashboards)
          -> Any JDBC connection

**Use case:** IoT applications, operational monitoring, real-time analytics, DevOps metrics, application performance tracking, any data where time is a primary dimension.

---

### Hands-on Lab — Launch RDS and Connect from EC2

This lab launches an RDS MySQL instance, connects from an EC2 instance, and verifies the setup.

1. Create a Security Group for RDS:

```bash
## Allow MySQL port 3306 only from EC2 Security Group — never from 0.0.0.0/0
## Console: EC2 -> Security Groups -> Create Security Group
## Name: rds-sg
## Inbound: MySQL/Aurora TCP 3306 from your EC2 Security Group ID
```

2. Create the RDS instance:

```bash
## RDS -> Create Database -> Standard Create
## Engine         : MySQL 8.0
## Template       : Free Tier
## DB Instance ID : devops-db
## Username       : admin
## Password       : StrongPass123!
## Instance type  : db.t3.micro
## VPC            : default VPC
## Security Group : rds-sg (created above)
## Public access  : No
## Wait for status: available (3-5 minutes)
```

3. Launch an EC2 instance in the same VPC and install MySQL client:

```bash
sudo apt update -y && sudo apt install -y mysql-client
```

4. Connect to RDS from EC2:

```bash
## Replace <rds-endpoint> with the endpoint from RDS console
mysql -h <rds-endpoint> -u admin -p

## Enter password when prompted
## You should see: mysql>
```

5. Create a table and insert test data:

```bash
## Inside the MySQL prompt:
CREATE DATABASE devopsdb;
USE devopsdb;

CREATE TABLE engineers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50),
  city VARCHAR(50)
);

INSERT INTO engineers (name, city) VALUES
  ('Rahul Sharma', 'Mumbai'),
  ('Priya Nair', 'Pune'),
  ('Amit Verma', 'Hyderabad');

SELECT * FROM engineers;
## Should return 3 rows
```

6. Enable automated backup and verify:

```bash
## Console: RDS -> your instance -> Maintenance & Backups
## Backup retention: 7 days
## Backup window: set a preferred time
## Save — no downtime required
```

7. Cleanup:

```bash
## RDS -> select instance -> Actions -> Delete
## Uncheck final snapshot for practice environment
## Delete the Security Group after instance is gone
## Terminate the EC2 instance
```

**Database CLI quick reference:**

| Task | Command |
|:-----|:--------|
| List RDS instances | `aws rds describe-db-instances` |
| Create RDS snapshot | `aws rds create-db-snapshot --db-instance-identifier devops-db --db-snapshot-identifier devops-db-snap` |
| List DynamoDB tables | `aws dynamodb list-tables` |
| Create DynamoDB table | `aws dynamodb create-table --table-name Engineers --attribute-definitions AttributeName=id,AttributeType=S --key-schema AttributeName=id,KeyType=HASH --billing-mode PAY_PER_REQUEST` |
| List ElastiCache clusters | `aws elasticache describe-cache-clusters` |
| List Aurora clusters | `aws rds describe-db-clusters` |
| Describe Neptune instances | `aws neptune describe-db-instances` |

### Quick Reference and Common Mistakes

**Database selection at a glance:**

| Need | Service |
|:-----|:--------|
| SQL with joins, ACID transactions | RDS |
| SQL but need more speed and less ops | Aurora |
| Intermittent or unpredictable SQL workload | Aurora Serverless |
| Key-value or JSON, massive scale, no joins | DynamoDB |
| MongoDB-compatible JSON documents | DocumentDB |
| In-memory cache, reduce DB load | ElastiCache Redis |
| Graph relationships, social network, fraud | Neptune |
| Apache Cassandra, wide-column, IoT writes | Keyspaces |
| Time-stamped metrics and sensor data | Timestream |
| Full-text search, log analysis | OpenSearch |

Trying to use RDS for a social graph workload is the most common wrong choice at scale. Relational joins across billions of friend relationships are expensive. Neptune is built for exactly this — storing and traversing relationships is its primary operation, not an afterthought added with JOIN syntax.

Choosing DynamoDB for everything is the opposite mistake. DynamoDB is excellent for scale and flexibility but terrible for joins, ad-hoc queries, and complex reporting. A Zerodha-style trading platform needs relational consistency for ledger entries — DynamoDB cannot replace that.

Putting session data in EC2 memory instead of ElastiCache is a scaling problem waiting to happen. The moment you add a second EC2 instance behind a load balancer, users lose their session on every other request unless you use sticky sessions — which creates uneven load. Writing sessions to ElastiCache fixes both problems in one move.

Skipping DAX and going straight to ElastiCache for DynamoDB caching is unnecessary complexity. DAX is purpose-built for DynamoDB, requires zero application code changes, and gives microsecond reads. ElastiCache requires your application to manage the cache manually. For DynamoDB read caching, always try DAX first.

Disabling automated backups on RDS by setting retention to 0 also disables point-in-time recovery entirely. This is a compliance and data safety risk. Keep retention at 7 days minimum for any production database, and take a manual snapshot before any schema migration.

## Data and Analytics - Athena, Redshift, Glue, and the Modern Data Pipeline

### Overview and What You Will Learn

Raw data sitting in S3 is worth nothing until you can query it, transform it, visualize it, and act on it. AWS provides a full suite of analytics services that form an end-to-end data pipeline — from ingestion and storage to transformation, querying, and visualization. Understanding how these services connect is what separates a cloud architect from someone who just knows individual services.

By the end of this module you will understand:

* Athena — serverless SQL directly on S3 and how to make it fast and cheap
* Redshift — OLAP data warehouse, cluster architecture, loading strategies, and DR
* OpenSearch — search patterns with DynamoDB, CloudWatch Logs, and Kinesis
* EMR — managed Hadoop clusters, node types, and cost strategies
* QuickSight — serverless BI dashboards and SPICE engine
* Glue — serverless ETL, Data Catalog, Crawler, and advanced features
* Lake Formation — governed data lake with centralized row and column security
* Managed Flink — real-time stream processing on Kinesis and Kafka
* Amazon MSK — managed Kafka and how it compares to Kinesis
* How all these services connect in a real Big Data Ingestion Pipeline

---

### Why This Matters

Every company generates data — clickstreams, transactions, logs, IoT sensor readings, user events. The question is never whether to analyze it but how to do it without building and managing infrastructure. AWS's analytics services let you go from raw data in S3 to an interactive dashboard served to 10,000 users — all serverless, all managed, all connected. Knowing which service does what and when to wire them together is a core skill for any AWS architect.

---

### Amazon Athena — Serverless SQL on S3

Imagine you have thousands of VPC Flow Log files sitting in S3. Normally you would need to set up a database, load all the data, then run queries. Athena skips all of that. You point it at your S3 files and run standard SQL directly. No database setup. No loading. No servers.

    Raw files in S3 (CSV, JSON, Parquet, ORC)
      -> Amazon Athena (you write SQL here)
      -> Results appear in console or flow to QuickSight

Data never moves. Athena reads files directly from S3 where they already live. Built on Presto. Pricing: $5.00 per TB of data scanned.

**Supported file formats:**

| Format | Performance | Notes |
|:-------|:-----------|:------|
| CSV | Poor | Reads entire file even for one column |
| JSON | Poor | Same issue as CSV |
| Parquet | Recommended | Columnar — skips irrelevant columns |
| ORC | Recommended | Columnar — better compression and indexing |
| Avro | Supported | General purpose |

**Why Parquet and ORC matter so much**

CSV stores data row by row. If you run `SELECT AVG(salary) FROM employees`, CSV reads every column of every row just to get the salary values. Parquet stores data column by column — Athena reads only the salary column and skips everything else. Result: up to 90% less data scanned, 90% cheaper, significantly faster. Use AWS Glue to convert existing CSV or JSON files to Parquet automatically.

**Four ways to make Athena fast and cheap:**

1. Use columnar format — convert to Parquet or ORC using Glue. Most impactful change.
2. Compress data — smaller files mean less data scanned. Supported: gzip, bzip2, lz4, snappy, zstd.
3. Partition data in S3 — organize files into folders so Athena only reads what it needs.

    s3://bucket/logs/year=2024/month=01/day=15/file.parquet
    s3://bucket/logs/year=2024/month=02/day=01/file.parquet

    Query: WHERE year=2024 AND month=01
    Athena skips all other folders entirely.

4. Use large files — keep files above 128 MB. Many tiny files cause overhead because Athena opens each one separately.

**Athena Federated Query**

By default Athena only queries S3. With Federated Query, Athena can query almost any data source using Lambda-based Data Source Connectors — ElastiCache, DocumentDB, DynamoDB, RDS, on-premises databases — all in one SQL query. Results are stored back in S3.

**Use cases:** log analysis for VPC Flow Logs, CloudTrail, ALB access logs. Business intelligence on raw S3 data. Ad-hoc analysis without spinning up a cluster. Querying AWS Cost and Usage Reports.

> 📌 **Remember:** Athena never moves or loads data. It reads directly from S3 in place. Serverless SQL on S3 = Athena. Reduce cost = Parquet + partitioning + compression.

---

### Amazon Redshift — Data Warehouse for Analytics

Redshift is a fully managed cloud data warehouse for analytics and business intelligence at petabyte scale. Based on PostgreSQL but do not confuse it with RDS. They serve completely different purposes.

**OLTP vs OLAP — the critical distinction:**

| | OLTP | OLAP |
|:--|:-----|:-----|
| Full form | Online Transaction Processing | Online Analytical Processing |
| Used for | Day to day operations | Analytics and reporting |
| Example | User places an order | Total revenue last quarter |
| AWS service | RDS, Aurora | Redshift |
| Query type | Simple, fast, many small queries | Complex, slow, few large queries |
| Data size | GBs | TBs to PBs |

Never use Redshift as your application database. It is for analytics, not transactions.

**Why Redshift is fast:**
Columnar storage means analytical queries that touch few columns scan far less data. A parallel query engine breaks queries into pieces and runs them across multiple compute nodes simultaneously. Indexes make joins, aggregations, and filtering significantly faster than scanning raw files. Result: 10x better performance than traditional data warehouses at petabyte scale.

**Cluster architecture:**

    Leader Node
      -> receives queries from clients
      -> creates execution plan
      -> coordinates compute nodes
      -> aggregates results before returning

    Compute Nodes
      -> execute query in parallel
      -> each node works on its slice of data
      -> send results back to leader

**Two cluster modes:**

| Mode | Description | Best for |
|:-----|:-----------|:---------|
| Provisioned | You choose instance types and count upfront | Predictable steady workloads |
| Serverless | AWS automatically scales compute | Variable or unpredictable workloads |

**Loading data into Redshift — large inserts are always better than many small ones:**

Three main approaches:

* Amazon Kinesis Data Firehose — streaming data flows into Firehose, which batches and loads into Redshift via S3 internally. Best for near real-time ingestion.
* S3 using COPY command — most common. Upload data to S3 first, then use COPY to load into Redshift.

```sql
COPY sales
FROM 's3://mybucket/sales-data/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftRole'
FORMAT AS CSV;
```

* EC2 with JDBC Driver — application writes in batches via JDBC. Always batch, never row by row.

**Enhanced VPC Routing** — forces all COPY and UNLOAD traffic between Redshift and S3 to go through your VPC instead of over the public internet. More secure, often faster.

**Snapshots and Disaster Recovery:**

* Snapshots are point-in-time backups stored internally in S3
* Incremental — only changed data is saved since the last snapshot
* Automated: every 8 hours, every 5 GB of changes, or on a schedule (1 to 35 days retention)
* Manual: kept until you delete them
* Restore always goes into a new cluster, not back into the original
* Cross-region DR: configure Redshift to automatically copy snapshots to another region

**Redshift Spectrum:**

Query data sitting directly in S3 without loading it into Redshift first. Still requires a Redshift cluster to be running. Spectrum submits the query to thousands of Spectrum nodes for massive parallelism.

    Redshift Spectrum vs Athena:
      Redshift Spectrum -> needs a Redshift cluster, extends existing warehouse to S3
      Athena            -> fully serverless, no cluster needed, pure S3 querying

> 📌 **Remember:** Redshift = OLAP, not OLTP. Never use it as your app database. Large batch inserts via COPY from S3 are the correct loading pattern.

---

### Amazon OpenSearch — Full-Text Search Engine

OpenSearch is a managed search and analytics engine. It is the successor to Amazon ElasticSearch. You can search any field in your data including partial and fuzzy matches — something regular databases like DynamoDB cannot do efficiently.

DynamoDB can only query by primary key or index. OpenSearch can find every order where the description contains the word "refund" — partial match, any field, instantly. This is why OpenSearch is almost always used alongside another database, not as a replacement for it.

**Two modes:** Managed Cluster (you provision nodes) or Serverless (AWS handles capacity). Does not natively support SQL — uses a JSON-based query language. Comes with OpenSearch Dashboards for visualization. Security via Cognito, IAM, KMS encryption, and TLS.

**Three common patterns:**

1. OpenSearch with DynamoDB

    CRUD operations -> DynamoDB Table
    DynamoDB Stream -> Lambda Function -> Amazon OpenSearch
    
    App queries:
      Retrieve item by ID -> DynamoDB (fast key lookup)
      Search items by text -> OpenSearch (full-text search)

DynamoDB is the source of truth. OpenSearch is the search layer on top of it.

2. OpenSearch with CloudWatch Logs

    Real time path:
      CloudWatch Logs -> Subscription Filter -> Lambda -> OpenSearch
    
    Near real time path:
      CloudWatch Logs -> Subscription Filter -> Kinesis Firehose -> OpenSearch

Subscription filter is what makes logs flow out of CloudWatch. Without it logs just sit there. Use Lambda for real-time control. Use Firehose for high volume with automatic batching.

3. OpenSearch with Kinesis Data Streams

    Near real time: Kinesis -> Firehose -> (optional Lambda transform) -> OpenSearch
    Real time:      Kinesis -> Lambda -> OpenSearch

> 📌 **Remember:** Full-text search on any field = OpenSearch. Always used alongside another DB, never as the primary database. DynamoDB + search = DynamoDB Streams + Lambda + OpenSearch.

---

### Amazon EMR — Managed Big Data Clusters

EMR (Elastic MapReduce) is a managed service that provisions and runs Hadoop clusters on EC2 for big data processing. Instead of manually installing Hadoop, Spark, and other tools across hundreds of servers, EMR does it automatically in minutes.

Bundled tools: Apache Hadoop, Apache Spark, Apache HBase, Presto, Apache Flink. You choose which to install when creating the cluster.

**Three node types:**

    Master Node  -> manages the cluster, coordinates work, monitors health
                   always long-running, never use Spot (losing it kills the cluster)

    Core Node    -> runs tasks AND stores data on HDFS
                   long-running, never use Spot (losing it can cause data loss)

    Task Node    -> runs tasks only, no data storage, optional
                   safe to terminate anytime -> perfect for Spot Instances

**Purchasing strategy:**

| Node | Instance type | Why |
|:-----|:-------------|:----|
| Master | On-Demand or Reserved | Cannot afford to lose this |
| Core | On-Demand or Reserved | Stores data, cannot risk termination |
| Task | Spot Instances | No data stored, safe to terminate, cheapest |

**Two cluster modes:**

* Long-running cluster — stays alive permanently. Submit jobs as needed. Good for frequent or continuous workloads.
* Transient cluster — created, runs one job, terminates automatically. Pay only for job duration. Good for periodic batch jobs — run at night, shut down when done.

**Use cases:** large-scale ETL, machine learning on huge datasets, web indexing, log analysis at petabyte scale, any workload needing full control over a Hadoop environment with custom tools.

---

### Amazon QuickSight — Serverless BI Dashboards

QuickSight is AWS's serverless business intelligence service. Think of it like Power BI or Tableau but fully managed on AWS. Connect it to data sources and build interactive charts, graphs, and dashboards without managing servers. Pricing is per-session — you pay per user session, not per server hour.

**SPICE engine** — Super-fast, Parallel, In-memory Calculation Engine. When data is imported directly into QuickSight, it loads into SPICE for instant calculations without querying the source database on every refresh. When QuickSight queries a source live (like Athena or Redshift directly), SPICE is not used.

**Data sources QuickSight connects to:**

AWS services: RDS, Aurora, Redshift, Athena, S3, OpenSearch, Timestream.
SaaS tools: Salesforce, Jira.
On-premises: any JDBC connection (Teradata, SQL Server, etc.).
File imports: XLSX, CSV, JSON, TSV, ELF, CLF log formats.

**Analysis vs Dashboard:**

    Analysis  -> your editable workspace where you build visualizations
                 apply filters, set parameters, explore data
    Dashboard -> read-only published snapshot of an analysis
                 share with others who can view but not edit

You must publish an analysis before sharing it as a dashboard. Users who view a dashboard can also see the underlying data.

**Users and Groups:**

* Standard version: individual Users only
* Enterprise version: Users and Groups, plus Column-Level Security (CLS)

> 📌 **Remember:** QuickSight Users are completely separate from IAM Users. They exist only inside QuickSight. Column-Level Security is Enterprise edition only — restricts which columns specific users can see in a dashboard.

---

### AWS Glue — Serverless ETL and Data Catalog

Glue is a fully serverless managed ETL service. ETL stands for Extract, Transform, Load — pull data from a source, clean or convert it, push it to a destination. No servers to manage, runs on Apache Spark under the hood.

    ETL flow:
      Extract   -> pull data from S3, RDS, DynamoDB, JDBC sources
      Transform -> clean, convert format, filter, enrich, deduplicate
      Load      -> push to Redshift, S3, Athena, another database

**Most common Glue pattern — CSV to Parquet for Athena:**

    S3 bucket receives CSV file via PUT event
      -> EventBridge or Lambda triggers Glue ETL job
      -> Glue reads CSV from input S3 bucket
      -> Converts to Parquet format
      -> Writes to output S3 bucket
      -> Athena queries Parquet at up to 90% lower cost

**Glue Data Catalog — the central metadata store:**

    Data sources (S3, RDS, DynamoDB, JDBC)
      -> Glue Crawler scans sources and detects schema
      -> Writes table definitions (name, columns, types, location) to Data Catalog
      -> Athena reads catalog to understand S3 file structure
      -> Redshift Spectrum discovers S3 data via catalog
      -> EMR uses catalog for data discovery
      -> Glue ETL jobs read catalog to understand source schemas

The Data Catalog is like a table of contents for all your data. Without it, every service would need to figure out schema on its own. The Crawler automates discovery — you point it at a source and it does the rest.

**Advanced Glue features:**

* Job Bookmarks — tracks which data has already been processed. On re-runs, only processes new data. Without bookmarks, every re-run processes everything from scratch.
* DataBrew — visual no-code data cleaning tool. 250+ pre-built transformations. Remove duplicates, fix date formats, fill missing values. Business analysts can use it without writing Spark or Python.
* Glue Studio — graphical GUI to build, run, and monitor ETL jobs by dragging and dropping sources, transformations, and destinations.
* Glue Streaming ETL — run ETL on real-time streaming data instead of batch files. Built on Apache Spark Structured Streaming. Compatible with Kinesis Data Streams, Apache Kafka, and Amazon MSK.

> 📌 **Remember:** Glue = serverless ETL. Glue Data Catalog = central metadata store used by Athena, Redshift Spectrum, EMR. Glue Crawler = scans sources and auto-populates the catalog.

---

### AWS Lake Formation — Governed Data Lake

Setting up a data lake manually takes months — collecting from sources, cleaning, moving to S3, cataloging, managing who sees what. Lake Formation automates all of this and adds centralized fine-grained access control that applies consistently across every analytics service.

**Data Lake vs Data Warehouse:**

    Data Warehouse (Redshift)          Data Lake (S3 + Lake Formation)
    Structured data only               All types — CSV, JSON, logs, images
    Must load and transform first      Store raw, transform when reading
    Schema defined before storing      Schema defined when reading
    Expensive at scale                 Cheap at scale (S3 pricing)

**How Lake Formation works:**

    Data Sources (S3, RDS, Aurora, on-premises)
      -> Lake Formation (source blueprints, crawlers, ETL, Data Catalog)
      -> Data Lake stored in S3
      -> Access Control enforced centrally (row-level + column-level)
      -> Athena, Redshift Spectrum, EMR all query through Lake Formation permissions

**Source blueprints** — pre-built ingestion templates for S3, RDS, relational databases. Select a blueprint, fill in source and destination, Lake Formation sets up the entire ingestion pipeline.

**Centralized permissions — the main reason to use Lake Formation:**

Without Lake Formation you manage separate IAM policies per service. Athena has its own permissions. Redshift Spectrum has its own. EMR has its own. Hard to control who sees which rows or columns across all of them.

With Lake Formation you define access rules once:

    Row-level security    -> Rahul can only see rows where region = 'ap-south-1'
    Column-level security -> finance team sees salary column, others do not

These rules are enforced automatically and consistently for Athena, Redshift Spectrum, and EMR. One definition, applied everywhere.

**ML Transforms** — built-in machine learning for deduplication across datasets. Find and remove duplicate records without writing any code.

> 📌 **Remember:** Lake Formation is built on top of AWS Glue. It uses Glue internally for crawling, ETL, and the Data Catalog — but adds data lake management and centralized security on top. Use Glue alone for ETL pipelines. Use Lake Formation when you need a full governed data lake with row and column level access control.

---

### Amazon Managed Service for Apache Flink — Real-Time Stream Processing

Previously called Kinesis Data Analytics for Apache Flink. Run Apache Flink applications on a fully managed AWS cluster — no infrastructure to manage. Apache Flink is an open-source framework for processing data streams in real time. Write applications in Java, Scala, or SQL.

    Kinesis Data Streams  ──┐
                            ├──> Managed Flink ──> Real-time output
    Amazon MSK (Kafka)    ──┘

AWS handles provisioning, scaling, and backups automatically.

**Checkpoints vs Snapshots:**

    Checkpoints  -> automatic saves at intervals
                   if app crashes, restarts from last checkpoint
                   no data loss, no manual action

    Snapshots    -> manual saves you trigger explicitly
                   useful before deploying a new app version
                   lets you roll back if the new version breaks

> 🔴 **Common Mistake:** Flink cannot read from Kinesis Data Firehose. It reads from Kinesis Data Streams and Amazon MSK only. This distinction appears in architecture questions frequently.

---

### Amazon MSK — Managed Streaming for Apache Kafka

MSK is the alternative to Kinesis Data Streams. Fully managed Apache Kafka on AWS. MSK creates and manages Kafka broker nodes and Zookeeper nodes for you, deploys the cluster inside your VPC across multiple AZs, and handles automatic recovery from common Kafka failures. Data is stored on EBS volumes and retained as long as you want.

**Apache Kafka basics:**

    Producers write data -> Kafka Topics (with Partitions) -> Consumers read data
    
    Brokers store and serve messages
    Replication across brokers ensures no data loss if one broker fails
    Producers and consumers are decoupled — producers write, consumers poll independently

**MSK modes:**

* Provisioned — you choose cluster size, instance types, number of brokers
* MSK Serverless — AWS automatically provisions and scales everything. No cluster sizing needed.

**MSK consumers — what can read from MSK:**

| Consumer | Use case |
|:---------|:---------|
| Managed Flink | Real-time stream processing |
| Glue Streaming ETL | Real-time ETL powered by Spark Streaming |
| Lambda | Serverless event processing |
| EC2, ECS, EKS | Custom applications on compute |

**Kinesis Data Streams vs Amazon MSK:**

| Feature | Kinesis Data Streams | Amazon MSK |
|:--------|:-------------------|:-----------|
| Message size | 1 MB (fixed) | 1 MB default, configurable to 10 MB+ |
| Scaling unit | Shards (split and merge) | Partitions (add only, cannot remove) |
| Encryption in-flight | TLS only | PLAINTEXT or TLS |
| Encryption at rest | KMS | KMS |
| Open source | No | Yes (Kafka) |
| Best for | AWS-native, simpler setup | Kafka ecosystem, larger messages |

    Decision rule:
      Already using Kafka or need Kafka ecosystem  ->  MSK
      Pure AWS, simpler setup, smaller messages    ->  Kinesis Data Streams
      Messages larger than 1 MB required           ->  MSK

---

### The Big Data Ingestion Pipeline — How It All Connects

This is the architecture pattern that ties every service in this module together. A fully serverless pipeline from IoT data collection to business dashboards — real-time collection, transformation, SQL querying, and visualization with no servers to manage.

**The pipeline:**

    IoT Devices (real-time data)
      -> Kinesis Data Streams (real-time collection, 1 minute intervals)
      -> Kinesis Data Firehose (delivery to S3, near real-time)
          -> Lambda (optional data transformation inside Firehose)
      -> S3 Ingestion Bucket (raw data landing zone)
          -> SQS (optional buffer — S3 triggers notification to SQS)
          -> Lambda (triggered by SQS to run Athena query)
      -> Amazon Athena (serverless SQL query on ingestion bucket)
      -> S3 Reporting Bucket (query results stored here)
      -> Amazon QuickSight (dashboard from reporting bucket)
      -> Amazon Redshift Serverless (load reporting data for complex BI)

IoT Core harvests device data. Kinesis collects it in real time. Firehose batches and delivers to S3 with optional Lambda transformation. Athena queries the ingestion bucket using SQL and writes results to a reporting bucket. QuickSight builds dashboards from that reporting bucket. Redshift Serverless handles heavier BI queries that need indexes and joins.

---

### Hands-on Lab — Query S3 Data with Athena

This lab creates an Athena table over S3 data and runs SQL queries without loading anything into a database.

1. Create an S3 bucket for query results — Athena requires this before running any query:

```bash
## S3 -> Create bucket
## Name: devops-athena-results-rahul
## Region: ap-south-1
## Keep all defaults -> Create
```

2. Set the query result location in Athena:

```bash
## Athena -> Settings -> Manage
## Query result location: s3://devops-athena-results-rahul/
## Save
```

3. Create a database and a simple external table pointing at S3:

```sql
CREATE DATABASE devops_logs;

CREATE EXTERNAL TABLE devops_logs.app_events (
  event_time STRING,
  user_id    STRING,
  action     STRING,
  city       STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION 's3://your-bucket/app-events/';
```

4. Upload a sample CSV to your S3 bucket:

```bash
## Create a file locally: events.csv
## Contents:
## 2024-01-15 10:00,user_001,login,Mumbai
## 2024-01-15 10:01,user_002,purchase,Pune
## 2024-01-15 10:02,user_001,logout,Mumbai

## Upload to S3
aws s3 cp events.csv s3://your-bucket/app-events/events.csv
```

5. Query the table — Athena reads directly from S3, nothing is loaded:

```sql
## Find all events from Mumbai
SELECT * FROM devops_logs.app_events
WHERE city = 'Mumbai';

## Count actions by city
SELECT city, COUNT(*) as total
FROM devops_logs.app_events
GROUP BY city
ORDER BY total DESC;
```

6. Check data scanned after each query — this is exactly what you pay for:

```bash
## Athena shows "Data scanned" per query
## At $5.00 per TB, small queries cost fractions of a cent
## Convert to Parquet via Glue -> same queries scan ~90% less data
```

7. Cleanup:

```bash
## Drop the table and database in Athena query editor
DROP TABLE devops_logs.app_events;
DROP DATABASE devops_logs;

## Delete the S3 results bucket and the events bucket
aws s3 rb s3://devops-athena-results-rahul --force
```

**Analytics CLI quick reference:**

| Task | Command |
|:-----|:--------|
| List Glue databases | `aws glue get-databases` |
| Start Glue crawler | `aws glue start-crawler --name my-crawler` |
| Start Glue ETL job | `aws glue start-job-run --job-name my-etl-job` |
| List MSK clusters | `aws kafka list-clusters` |
| List EMR clusters | `aws emr list-clusters` |

### Quick Reference and Common Mistakes

Using Athena with CSV files instead of converting to Parquet first is the most expensive Athena mistake. CSV reads the entire file for every query. Converting to Parquet with Glue is a one-time job that reduces scanning by up to 90% on every subsequent query.

Putting session data or application writes into Redshift is a category error. Redshift is an OLAP analytical warehouse — it is optimized for reading large volumes of historical data, not for handling thousands of small application writes per second. That is what RDS or DynamoDB is for.

Forgetting that Flink cannot read from Kinesis Data Firehose is a common architecture mistake. Flink reads from Kinesis Data Streams and MSK only. If your pipeline sends data to Firehose first, Flink cannot consume it directly — you would need to route through Kinesis Data Streams instead.

Trying to use OpenSearch as a primary database instead of a search layer is both expensive and architecturally wrong. OpenSearch is a search index, not a source of truth. Keep DynamoDB or RDS as the primary store and stream changes into OpenSearch via DynamoDB Streams or Firehose.

Skipping the Glue Data Catalog when setting up Athena means manually defining schemas every time your data structure changes. Run a Glue Crawler instead — it auto-detects schemas, populates the catalog, and Athena reads directly from it. Schema changes are picked up automatically on the next crawler run.

Choosing MSK when you do not actually need the Kafka ecosystem adds unnecessary complexity. MSK requires managing brokers, Zookeeper, topic configuration, and partition counts. For a pure AWS workload with messages under 1 MB, Kinesis Data Streams is simpler, cheaper to operate, and integrates more naturally with Lambda, Firehose, and other AWS services.

## Machine Learning

### Overview and What You Will Learn

AWS provides a set of pre-built ML services that let you add intelligence to your applications without knowing anything about machine learning. You call an API, you get an intelligent result. No model training, no infrastructure, no data science degree required.

By the end of this module you will understand:

* Rekognition — image and video analysis for faces, objects, text, and content moderation
* Transcribe — speech to text with PII removal and multi-language support
* Polly — text to lifelike speech with pronunciation and SSML customization
* Translate — natural language translation for localization
* Lex and Connect — chatbot engine and cloud contact center
* Comprehend — NLP text analysis and the medical variant
* SageMaker — fully managed platform for building custom ML models
* Kendra — intelligent document search powered by ML
* Textract — extract text and structured data from scanned documents
* Personalize — real-time personalized recommendations

---

### Why This Matters

Most applications today need some form of intelligence — moderate user-uploaded content, understand customer feedback, power a chatbot, translate for global users. Building these capabilities from scratch requires massive ML expertise and months of work. AWS ML services give you the same capabilities through simple API calls. A DevOps engineer working on a media platform, fintech app, or e-commerce system will encounter these services in architecture decisions, and knowing which one to reach for saves hours of research.

---

### Core Concepts — Pre-Built ML vs Custom ML

AWS ML services fall into two categories. Understanding the difference helps you pick the right tool instantly.

    Pre-built ML services (most of this module)
      -> Rekognition, Transcribe, Polly, Translate, Lex, Comprehend, etc.
      -> You call an API with your data
      -> AWS's pre-trained model returns a result
      -> No ML knowledge needed

    Custom ML (SageMaker)
      -> You bring your own data
      -> You train and tune a model yourself
      -> SageMaker manages the infrastructure
      -> Needed when pre-built services don't fit your use case

Pre-built services cover the majority of real-world needs. SageMaker is for when your problem is unique enough that no existing service solves it.

---

### Vision and Speech Services

#### Amazon Rekognition

ML service that analyzes images and videos to detect and identify things automatically. No ML knowledge needed. You pass an image or video to the API and get back structured results.

What Rekognition can detect:

| Feature | What it does |
| :--- | :--- |
| Object and Scene Detection | Identifies what is in an image — dog, park, car |
| Facial Analysis | Age range, gender, emotions, glasses detected |
| Face Search and Verification | Match a face against a stored database for login or access |
| Celebrity Recognition | Identify famous people in images |
| Text Detection | Read text appearing inside images |
| Content Moderation | Flag inappropriate or offensive images and videos |
| Pathing | Track movement of people across frames — used in sports analysis |

**Content Moderation** is a particularly important feature. When users upload images to a platform, you cannot review them manually at scale.

    Image or Video uploaded by user
        |
    Rekognition scans it
        |
    Returns confidence score (e.g. 92% likely inappropriate)
        |
    Above threshold? -> Auto-block
    Below threshold? -> Send to human reviewer in Amazon A2I

You set a **Minimum Confidence Threshold**. Anything above it is acted on automatically. Borderline cases go to **Amazon A2I (Augmented AI)** for human review. This is how social media platforms, e-commerce sites, and broadcast tools moderate content at scale without a full manual review team.

> 📌 **Remember:** Rekognition = image and video analysis. Content moderation uses a confidence threshold. Human review for borderline cases = Amazon A2I. Face-based login = Rekognition Face Search and Verification.

#### Amazon Transcribe

Automatically converts speech to text using **ASR (Automatic Speech Recognition)** — a deep learning process that converts audio accurately at speed.

Key features:

| Feature | What it does |
| :--- | :--- |
| Speech to Text | Converts audio files, video files, or live streams to text |
| PII Redaction | Automatically strips sensitive data — names, phone numbers, card numbers from the transcript |
| Multi-language Detection | Detects the language automatically in audio without you specifying it |

Use cases: transcribing customer service calls for quality analysis, auto-generating subtitles for videos, building searchable archives from recorded meetings or podcasts.

> 📌 **Remember:** Speech to text on AWS = Transcribe. Auto-remove PII from transcripts = Transcribe with Redaction. Auto subtitle generation = Transcribe. ASR = Automatic Speech Recognition.

#### Amazon Polly

The direct opposite of Transcribe. Polly converts text into lifelike speech using deep learning.

    Transcribe  =  Speech -> Text
    Polly       =  Text -> Speech

Use it to build applications that talk — voice assistants, accessibility features, audio versions of articles.

Two customization options:

**Pronunciation Lexicons** — teach Polly how to say custom words correctly.

    St3ph4ne   ->  "Stephane"
    AWS        ->  "Amazon Web Services"

**SSML (Speech Synthesis Markup Language)** — fine-tune how speech sounds beyond plain text. Use it to emphasize specific words, add breathing sounds or whispering, use phonetic pronunciation, or switch to a Newscaster speaking style.

#### Amazon Translate

Natural language translation between languages. Localize websites, apps, and large volumes of text for international users. Auto-detects the source language so you do not need to specify it.

    Input:  "Hi my name is Rahul"
        |
    Amazon Translate
        |
    French:     "Bonjour, je m'appelle Rahul"
    Spanish:    "Hola, me llamo Rahul"
    Hindi:      ...

Use cases: localizing a Swiggy or Zomato app for multiple regional languages, translating large volumes of customer feedback for analysis, building multi-language support into a product without a translation team.

---

### Conversational AI — Lex and Connect

#### Amazon Lex

The same core technology that powers Alexa. Lex combines two things to understand what a user is saying and what they want:

    User says: "I want to book an appointment for Friday"
        |
    ASR  -> converts speech to text
    NLU  -> understands intent: BOOK_APPOINTMENT, date: Friday
        |
    Triggers Lambda, API, or next step

**ASR (Automatic Speech Recognition)** handles converting voice to text. **NLU (Natural Language Understanding)** identifies the intent behind what was typed or said. Together they power chatbots, IVR systems, and call center bots.

#### Amazon Connect

Cloud-based virtual contact center. Receive calls, create contact flows, route customers to the right agent or automated response — all without physical hardware.

* Integrates with CRM systems and other AWS services
* No upfront payments — 80% cheaper than traditional contact center solutions

The standard production pattern combines both services:

    Customer calls to book an appointment
        |
    Amazon Connect  (receives and manages the call)
        |
    Amazon Lex      (understands what the caller wants)
        |
    Lambda          (executes the booking logic)
        |
    CRM or Database (appointment confirmed and saved)

Connect handles the telephony. Lex understands the intent. Lambda acts on it.

> 📌 **Remember:** Build chatbots and voice bots = Amazon Lex. Same technology as Alexa = Amazon Lex. Cloud contact center = Amazon Connect. Lex + Connect + Lambda = full automated call center.

---

### Text and Document Intelligence

#### Amazon Comprehend

Serverless NLP service. Finds insights and relationships inside text using ML — no ML expertise needed.

| Feature | Example |
| :--- | :--- |
| Sentiment Analysis | Is this customer review positive or negative? |
| Entity Extraction | Find names, places, brands, events in a block of text |
| Language Detection | What language is this text written in? |
| Topic Grouping | Automatically group a set of articles by topic |
| Parts of Speech | Tokenize and analyze the structure of sentences |

Use cases: analyze customer emails at Razorpay to find common complaints, automatically group thousands of news articles by topic without manual tagging.

**Comprehend Medical** is the healthcare variant. It extracts useful information from unstructured clinical text — physician notes, discharge summaries, test results, case notes. It uses NLP to detect **PHI (Protected Health Information)** via the **DetectPHI API**, which is critical for HIPAA-compliant applications that process patient data.

#### Amazon Kendra

ML-powered document search service. Instead of returning a list of files, Kendra finds and surfaces the actual answer from inside your documents.

    User asks: "Where is the IT support desk?"
        |
    Kendra searches across all connected documents
        |
    Returns: "1st floor" (extracted from an internal policy document)

Supported data sources: S3, RDS, Google Drive, SharePoint, OneDrive, Salesforce, ServiceNow, and custom connectors.

**Incremental Learning** — Kendra improves over time by learning from how users interact with results. When users click certain results and ignore others, Kendra adjusts its ranking automatically.

Use cases: internal HR knowledge base, IT helpdesk FAQs, enterprise document search where employees need real answers not file lists.

#### Amazon Textract

Automatically extracts text, handwriting, and structured data from scanned documents using AI. No manual template setup, no brittle regex patterns — Textract figures out the structure itself.

Works on PDFs, images, forms, and tables.

    Textract vs Rekognition:
      Rekognition  =  analyze what IS in an image (faces, objects, scenes)
      Textract     =  extract TEXT and STRUCTURED DATA from a document image

Use cases:

* Financial services — extract data from invoices and financial reports automatically
* Healthcare — process medical records and insurance claim forms
* Public sector — read tax forms, passports, and ID documents at scale

---

### Recommendations and Custom ML

#### Amazon Personalize

Fully managed ML service for real-time personalized recommendations. The same technology Amazon.com uses to show you "customers also bought."

    User on Hotstar watches 3 crime thrillers
        |
    Personalize processes behavior in real time
        |
    Returns: "You might also like Mirzapur Season 3"

You provide user behavior data from S3. Personalize handles model training, tuning, and serving recommendations through a customized API. Ready in days, not months.

    Amazon S3 (user behavior data)
        |
    Amazon Personalize API
        |
    Customized recommendations -> Websites, Mobile Apps, SMS, Emails

Use cases: retail product recommendations, streaming platform content suggestions, personalized marketing email campaigns.

#### Amazon SageMaker

Fully managed platform for developers and data scientists to build, train, and deploy custom ML models end to end — without managing servers.

    Historical Data (label + features)
        |
    SageMaker (label -> build -> train and tune -> ML model)
        |
    Apply model to New Data
        |
    Prediction

The problem SageMaker solves is that doing the full ML workflow manually — provisioning GPU servers, installing frameworks, managing training jobs, deploying endpoints, monitoring drift — is painful, slow, and error-prone. SageMaker wraps all of it into one managed service.

Use SageMaker when no pre-built AWS ML service fits your problem. If you need to predict churn for your specific product, classify documents in a domain-specific way, or build a recommendation engine with your own proprietary data, SageMaker is the right tool.

> 📌 **Remember:** Pre-built services = call an API, get a result. SageMaker = bring your own data and build a custom model. Choose pre-built first. Move to SageMaker only when your use case is too specific for any existing service.

---

### Service Selection Guide

| Need | Service |
| :--- | :--- |
| Analyze images or videos for faces, objects, scenes | Rekognition |
| Moderate user-uploaded content automatically | Rekognition |
| Convert speech or audio to text | Transcribe |
| Remove PII from transcripts | Transcribe with Redaction |
| Convert text to spoken audio | Polly |
| Translate text between languages | Translate |
| Build a chatbot or voice bot | Lex |
| Cloud-based call center | Connect |
| Analyze and understand text with NLP | Comprehend |
| Extract PHI from clinical notes | Comprehend Medical |
| Build a custom ML model on your own data | SageMaker |
| Search across company documents and get direct answers | Kendra |
| Extract text and data from scanned documents | Textract |
| Personalized product or content recommendations | Personalize |

---

### Hands-on Lab — Content Moderation with Rekognition

This lab tests Rekognition's content moderation API directly using the AWS CLI against a real image stored in S3.

1. Create an S3 bucket and upload a test image:

```bash
## Create bucket in ap-south-1
aws s3 mb s3://devops-rekognition-rahul --region ap-south-1

## Upload a sample image (use any JPEG or PNG)
aws s3 cp test-image.jpg s3://devops-rekognition-rahul/test-image.jpg
```

2. Run object and scene detection on the image:

```bash
## Detect labels (objects, scenes) in the image
## --min-confidence 75 = only return results above 75% confidence
aws rekognition detect-labels \
  --image '{"S3Object":{"Bucket":"devops-rekognition-rahul","Name":"test-image.jpg"}}' \
  --min-confidence 75 \
  --region ap-south-1
```

3. Run content moderation detection:

```bash
## Detect moderation labels (nudity, violence, drugs, etc.)
## --min-confidence 60 = flag anything above 60% confidence
aws rekognition detect-moderation-labels \
  --image '{"S3Object":{"Bucket":"devops-rekognition-rahul","Name":"test-image.jpg"}}' \
  --min-confidence 60 \
  --region ap-south-1
```

4. Test Transcribe by transcribing a short audio file:

```bash
## Start a transcription job
## --media-format mp3 = audio format of your file
aws transcribe start-transcription-job \
  --transcription-job-name devops-test-job-1 \
  --language-code en-IN \
  --media-format mp3 \
  --media '{"MediaFileUri":"s3://devops-rekognition-rahul/sample-audio.mp3"}' \
  --region ap-south-1

## Check status of the job
aws transcribe get-transcription-job \
  --transcription-job-name devops-test-job-1 \
  --region ap-south-1
```

5. Test Comprehend sentiment analysis on text:

```bash
## Analyze sentiment of a customer review
## --language-code en = English text
aws comprehend detect-sentiment \
  --text "The delivery was late and the food was cold. Terrible experience." \
  --language-code en \
  --region ap-south-1
```

6. Translate a string using Amazon Translate:

```bash
## Translate English to Hindi
## --source-language-code auto = detect language automatically
aws translate translate-text \
  --text "Your order has been placed successfully" \
  --source-language-code auto \
  --target-language-code hi \
  --region ap-south-1
```

7. Cleanup:

```bash
## Remove all objects and delete the bucket
aws s3 rm s3://devops-rekognition-rahul --recursive
aws s3 rb s3://devops-rekognition-rahul

## Delete the Transcribe job
aws transcribe delete-transcription-job \
  --transcription-job-name devops-test-job-1
```

CLI quick reference:

| Task | Command |
| :--- | :--- |
| Detect labels in image | `aws rekognition detect-labels` |
| Detect moderation labels | `aws rekognition detect-moderation-labels` |
| Detect faces in image | `aws rekognition detect-faces` |
| Start transcription job | `aws transcribe start-transcription-job` |
| Get transcription status | `aws transcribe get-transcription-job` |
| Detect sentiment in text | `aws comprehend detect-sentiment` |
| Detect entities in text | `aws comprehend detect-entities` |
| Translate text | `aws translate translate-text` |

---

### Quick Reference and Common Mistakes

Confusing Transcribe and Polly is the most common mistake with these services. Transcribe converts speech into text. Polly converts text into speech. They are opposites. Transcribe is what you use to process recorded calls or build subtitles. Polly is what you use to build an application that reads content aloud.

Using Rekognition to extract structured data from documents is the wrong service. Rekognition analyzes what is visually present in an image — objects, faces, scenes. Textract is the correct choice when you need to pull the actual text content, form fields, or table data out of a scanned document. A passport scan, an invoice image, a medical form — these go to Textract, not Rekognition.

Choosing SageMaker when a pre-built service would work adds weeks of unnecessary work. Before reaching for SageMaker, check if Comprehend, Rekognition, Personalize, or Kendra already solves the problem. SageMaker is for use cases too specific or proprietary for any pre-built service to handle.

Confusing Kendra with OpenSearch is a real architecture mistake. Both are search services but they are fundamentally different. OpenSearch indexes and searches structured or semi-structured data — logs, events, application records. Kendra is for searching documents and getting extracted natural language answers. Internal HR policies, IT runbooks, product FAQs — these are Kendra. Application logs and event data — these are OpenSearch.

Forgetting that Comprehend Medical's DetectPHI API is specifically for HIPAA use cases means missing a compliance requirement in healthcare architectures. Any architecture processing clinical notes, discharge summaries, or patient records should use Comprehend Medical, not generic Comprehend, to correctly identify and handle PHI.

## AWS Monitoring, Audit and Performance

### Overview and What You Will Learn

Every production system needs three things: the ability to watch what is happening right now (monitoring), the ability to know what happened in the past (auditing), and the ability to know whether your resources are configured correctly (compliance). AWS gives you three dedicated services for exactly this.

By the end of this module you will understand:

* CloudWatch Metrics — what gets tracked, namespaces, dimensions, and custom metrics
* CloudWatch Logs — log groups, streams, sources, export, subscriptions, and multi-account aggregation
* CloudWatch Logs Insights — querying logs with the built-in query language
* CloudWatch Alarms — states, targets, composite alarms, and EC2 instance recovery
* CloudWatch Insights — Container, Lambda, Contributor, and Application Insights
* Amazon EventBridge — scheduling, event patterns, event buses, Schema Registry
* AWS CloudTrail — auditing every API call, event types, Insights, and retention
* AWS Config — compliance recording, rules, remediations, and notifications
* How CloudWatch, CloudTrail, and Config serve different but complementary roles

---

### Why This Matters

A Zerodha trading platform going down at market open, a Razorpay payment API throwing 500 errors, an EC2 instance getting terminated by an unknown IAM user at 2am — none of these can be investigated or prevented without proper monitoring and auditing. CloudWatch tells you something is wrong right now. CloudTrail tells you who did what and when. Config tells you whether your infrastructure drifted from its intended state. Together they form the observability and compliance backbone of any serious AWS deployment.

---

### CloudWatch Metrics and Metric Streams

**CloudWatch** is AWS's native monitoring service. Every AWS service automatically sends metrics to it. A **metric** is a numeric value tracked over time — CPU utilization, network bytes in, request count, disk reads.

Key concepts:

* Metrics are grouped into **namespaces** — one per AWS service, like folders. EC2 metrics live in `AWS/EC2`, Lambda metrics in `AWS/Lambda`.
* A **dimension** is extra context attached to a metric — for example, which EC2 instance ID, which environment. Each metric can have up to 30 dimensions.
* Metrics always have **timestamps** so you can see trends and correlate events.
* You can build **CloudWatch Dashboards** to visualize multiple metrics together.

> 📌 **Remember:** RAM is not tracked by default. EC2 sends CPU, network, disk reads, and status checks automatically — but memory usage requires a Custom Metric pushed by the CloudWatch Agent.

**CloudWatch Custom Metrics** — push any number you want. Use the PutMetricData API from your app, a script, or the Unified Agent. Common examples: RAM used, active database connections, queue depth, business KPIs.

**CloudWatch Metric Streams** — CloudWatch metrics stay inside AWS by default. To send them to Datadog, Splunk, New Relic, or Sumo Logic in near real-time, use Metric Streams.

    CloudWatch Metrics
        |
    Metric Streams
        |
    Kinesis Data Firehose -> S3, Redshift, OpenSearch, Athena
    or
    Third-party direct  -> Datadog, Dynatrace, New Relic, Splunk, Sumo Logic

You can filter to stream only the metrics you care about instead of everything.

---

### CloudWatch Logs

CloudWatch Logs is where AWS stores logs from every service and application.

* **Log Group** — a container for logs, typically one per application or service
* **Log Stream** — logs from a specific instance, container, or file inside a log group
* You can set expiration policies — keep for 1 day, 1 year, or never expire
* Logs are encrypted by default. You can bring your own KMS key for additional control.

**Where logs can go from CloudWatch:**

    CloudWatch Logs
        |
        +-> Amazon S3                  (archiving and export)
        +-> Kinesis Data Streams       (real-time downstream processing)
        +-> Kinesis Data Firehose      (near real-time delivery to S3, Redshift, etc.)
        +-> AWS Lambda                 (trigger a function on a log event)
        +-> Amazon OpenSearch          (real-time search and analysis)

**What sends logs into CloudWatch:**

| Source | What it logs |
| :--- | :--- |
| SDK, Logs Agent, Unified Agent | Application logs from your servers |
| Elastic Beanstalk | Application logs |
| ECS | Container logs |
| Lambda | Function execution logs |
| VPC Flow Logs | Network traffic inside your VPC |
| API Gateway | Every API request and response |
| CloudTrail | AWS API calls (with filter support) |
| Route 53 | DNS query logs |

**CloudWatch Logs for EC2** — EC2 sends no logs to CloudWatch by default. You must install an agent manually and give it the right IAM permissions. The same agent setup works on on-premises servers too.

**Logs Agent vs Unified Agent:**

| | CloudWatch Logs Agent | CloudWatch Unified Agent |
| :--- | :--- | :--- |
| Version | Old | New — use this |
| Sends logs | Yes | Yes |
| Sends system metrics | No | Yes — RAM, processes, netstat, swap |
| Config management | Manual | Via SSM Parameter Store |

Always use the Unified Agent. It does everything the old agent does, plus gives you granular system-level metrics that EC2 does not expose by default — RAM usage, process counts, TCP connections, and swap space.

**S3 Export** — call `CreateExportTask` to dump logs to S3. Limitation: logs can take up to 12 hours to appear in S3. Not real-time. For real-time export, use Log Subscriptions instead.

**Log Subscriptions** — a Subscription Filter watches a log group and forwards matching logs in real-time as they arrive.

    CloudWatch Logs
        |
    Subscription Filter
        |
        +-> Lambda                (real-time processing)
        +-> Kinesis Data Firehose -> S3 (near real-time)
        +-> Kinesis Data Streams  -> KDA, EC2, Lambda
        +-> OpenSearch            (real-time log search)

**Multi-Account and Multi-Region Aggregation** — multiple accounts and regions can each route logs through a Subscription Filter into a central Kinesis Data Streams pipeline, then to Kinesis Data Firehose, then to a single S3 bucket. One bucket, all logs, near real-time.

**Cross-Account Subscriptions** — to forward logs from Account A to a Kinesis stream in Account B:

* Sender account sets up a Subscription Filter pointing at the recipient's Kinesis stream
* Recipient account adds a Destination Access Policy allowing the sender to call PutRecord
* Recipient account creates an IAM Role the sender can assume

---

### CloudWatch Logs Insights

Logs Insights is a query engine for logs stored in CloudWatch. Think of it as SQL for your log data.

* Write queries using a purpose-built query language
* Auto-discovers fields from AWS services and JSON-formatted logs
* Filter, aggregate, sort, and count across log events
* Query across multiple Log Groups in one shot, even across multiple AWS accounts
* Save queries you use often and pin results directly to a CloudWatch Dashboard

> 📌 **Remember:** Logs Insights is a query engine, not a real-time streaming engine. It runs against stored logs. For real-time log processing, use Subscriptions and Lambda.

Example queries:

```text
## Find all ERROR logs
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50

## Count exceptions per 5-minute window
fields @timestamp, @message
| filter @message like /Exception/
| stats count(*) as exceptions by bin(5m)
```

---

### CloudWatch Alarms

An alarm watches a single metric and fires when the metric crosses a threshold you define.

Three alarm states:

* `OK` — metric is within acceptable range
* `ALARM` — threshold has been breached
* `INSUFFICIENT_DATA` — not enough data points yet to evaluate

**Period** — how frequently CloudWatch checks the metric. For standard metrics: multiples of 60 seconds. For high-resolution custom metrics: 10s, 30s, or multiples of 60s.

**Alarm targets — what happens when an alarm fires:**

    ALARM state triggered
        |
        +-> EC2 Action         (stop, terminate, reboot, or recover the instance)
        +-> Auto Scaling       (scale out or scale in)
        +-> SNS Notification   (email, Slack via Lambda, PagerDuty, anything)

**Composite Alarms** — a single alarm fires on every small CPU spike. That is noise. A Composite Alarm combines multiple alarms using AND/OR logic and fires only when the combined condition is true.

    CW Alarm A (CPU high)  ──┐
                             ├──> Composite Alarm (CPU AND IOPS both high) -> SNS
    CW Alarm B (IOPS high) ──┘

This reduces alert fatigue significantly. You only get paged when the real problem is happening.

**Alarms based on Logs Metric Filters** — create a metric filter on a log group that counts occurrences of "ERROR" or "Exception", then create a CloudWatch Alarm on that filter metric. You get alerted when errors exceed a threshold without needing to query logs manually.

**EC2 Instance Recovery** — CloudWatch can automatically recover a broken EC2 instance:

    EC2 Instance (M5)
        |
    CloudWatch monitors status checks:
        -> Instance status (checks the EC2 VM itself)
        -> System status  (checks the underlying hardware)
        -> EBS status     (checks attached volumes)
        |
    StatusCheckFailed_System alarm fires
        |
    EC2 Instance Recovery triggered automatically

After recovery, the instance keeps its private IP, public IP, Elastic IP, metadata, and placement group.

To test an alarm without waiting for a real breach:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name "myalarm" \
  --state-value ALARM \
  --state-reason "testing purposes"
```

**CloudWatch Network Synthetic Monitor** — continuously tests the network path between your AWS workloads and an on-premises data center. Detects packet loss, latency, and jitter. No agent needed on servers. Tests ICMP or TCP traffic through Direct Connect or Site-to-Site VPN connections and publishes results as CloudWatch Metrics.

---

### CloudWatch Insights Services

Four specialized monitoring features that sit on top of standard CloudWatch.

**Container Insights** — collects, aggregates, and summarizes metrics and logs from containerized workloads. Supported on ECS, EKS, Kubernetes on EC2, and Fargate. For ECS, metrics are collected automatically. For EKS and Kubernetes, CloudWatch deploys a containerized version of the CloudWatch Agent inside the cluster to discover and collect metrics. Gives you cluster, node, pod, and task-level visibility in pre-built dashboards.

**Lambda Insights** — monitoring and troubleshooting specifically for Lambda functions. Collects system-level metrics (CPU time, memory, disk, network) plus diagnostic information like cold starts and worker shutdowns. Deployed as a Lambda Layer — attach it to your function with no code changes required.

**Contributor Insights** — reads log data and creates time-series graphs showing the top-N contributors to a problem. Who or what is causing the most traffic, errors, or load? Works with any AWS-generated logs — VPC Flow Logs, DNS logs, application logs. You write rules (or use AWS sample rules) that define what to rank, and CloudWatch produces a sorted list. Example: find the top 10 IP addresses generating the most errors in your VPC Flow Logs.

**Application Insights** — automated monitoring for your entire application stack. Point it at your application resources and it automatically discovers related components, creates dashboards, and when something goes wrong, sends findings to Amazon EventBridge and AWS Systems Manager OpsCenter. Supported technologies include Java, .NET, IIS Web Server, and SQL Server on EC2. Powered by SageMaker under the hood for intelligent anomaly detection beyond simple threshold breaches.

| Insights Feature | Target | Main Output |
| :--- | :--- | :--- |
| Container Insights | ECS, EKS, Fargate | Metrics and logs per container |
| Lambda Insights | Lambda functions | System metrics and cold start data |
| Contributor Insights | CloudWatch Logs | Top-N ranked contributors |
| Application Insights | Full app stack on EC2 | Automated dashboards via SageMaker |

---

### Amazon EventBridge

EventBridge is an event router — something happens in AWS (or outside it), EventBridge sees it and decides what to do next. Formerly called CloudWatch Events.

Two ways to use it:

**Schedule** — run something on a timer, like a cron job.

    Every hour -> EventBridge -> Lambda function

**Event Pattern** — react when something specific happens.

    IAM Root User signs in -> EventBridge rule matches -> SNS sends email alert

**EventBridge Rules** — a rule is: Source + Optional Filter + Destination. Events flow through as JSON.

Example sources: EC2 instance state change, CodeBuild failed build, S3 object uploaded, Trusted Advisor finding, CloudTrail API call, scheduled cron expression.

Example destinations: Lambda, SQS, SNS, Kinesis Data Streams, Step Functions, CodeBuild, CodePipeline, EC2 actions, SSM.

**Event Buses** — a channel that receives events and routes them through rules.

| Bus Type | Used For |
| :--- | :--- |
| Default Event Bus | AWS services — EC2, S3, Lambda, etc. |
| Partner Event Bus | Third-party SaaS — Datadog, Zendesk, Salesforce |
| Custom Event Bus | Your own application events |

Other AWS accounts can send events to your bus using a Resource-based Policy. You can archive events indefinitely or for a set period, and replay them — useful for debugging or reprocessing past events.

**Cross-Account Event Aggregation:**

    Account A --> |
    Account B --> | Resource-Based Policy on Central Event Bus -> EventBridge Rules
    Account C --> |

Attach a resource-based policy to a central event bus and all accounts in your org can route their events into it.

**Schema Registry** — EventBridge can analyze events on your bus and auto-detect their structure. The Schema Registry stores and versions these schemas. Your application can generate typed code from a schema so it already knows the field names and data types without manual inspection.

---

### AWS CloudTrail

CloudTrail records every API call made in your AWS account — console clicks, CLI commands, SDK calls, and automated service-to-service calls. It answers: who did what, when, and from where.

CloudTrail is enabled by default. Events are stored for 90 days in CloudTrail history. For longer retention, configure a Trail to send events to an S3 bucket. You can also send to CloudWatch Logs for real-time querying and alerting.

    User or Service makes an API call
        |
    CloudTrail captures:
        -> Who: IAM user, role, or account
        -> What: API action (RunInstances, DeleteBucket, AssumeRole)
        -> When: Timestamp
        -> Where: Source IP, region
        -> Result: Success or error
        |
    Stored in:
        -> CloudTrail History (90 days, free, no setup needed)
        -> S3 Bucket         (long-term retention, requires Trail config)
        -> CloudWatch Logs   (real-time querying and alarms)

**Three event types:**

* **Management Events** — operations performed on AWS resources. Examples: configuring IAM, creating an EC2 subnet, setting up CloudTrail itself. Logged by default. Can separate Read Events from Write Events.
* **Data Events** — high-volume object-level activity. Examples: S3 GetObject, PutObject, DeleteObject; Lambda Invoke API. Not logged by default because of volume.
* **CloudTrail Insights Events** — unusual activity detection. See below.

**CloudTrail Insights** — analyzes your normal management event patterns to create a baseline, then continuously looks for deviations in write events.

    Management Events -> CloudTrail Insights (continuous analysis)
        |
    Anomaly detected (unusual IAM bursts, resource provisioning spikes)
        |
        +-> Stored in S3
        +-> CloudTrail Console
        +-> EventBridge event (for automation)

Detects: inaccurate resource provisioning, hitting service limits, bursts of IAM actions, gaps in periodic maintenance activity.

**Events Retention:**

    Management Events  ──┐
    Data Events        ──┼──> CloudTrail -> 90 days retention
    Insights Events    ──┘
                                |
                            S3 Bucket (long-term) -> Athena for analysis

**Intercepting API Calls with EventBridge** — combine CloudTrail and EventBridge to react to any API call in real time:

    User calls DeleteTable on DynamoDB
        |
    CloudTrail logs the event
        |
    EventBridge rule matches (any API call)
        |
    SNS alert fires immediately

**CloudTrail + EventBridge — real example:**

    User AssumeRole -> IAM change logged by CloudTrail -> EventBridge -> SNS
    User edits Security Group inbound rules -> EC2 API logged -> EventBridge -> SNS

Any sensitive API call can trigger an immediate alert.

---

### AWS Config

Config records configuration changes to your AWS resources over time and evaluates them against compliance rules you define. It does not prevent bad actions — it detects and reports them.

Key questions Config answers:

* Is there unrestricted SSH access to my security groups?
* Do my S3 buckets have public access enabled?
* How has my ALB configuration changed over the last 30 days?

Config is a per-region service but can be aggregated across regions and accounts. Configuration data can be stored in S3 and analyzed with Athena.

**What Config tracks for each resource:**

    AWS Config Resource View
        |
        +-> Compliance over time   (was this resource compliant last Tuesday?)
        +-> Configuration over time (what changed and when?)
        +-> CloudTrail API calls   (who made the change?)

**Config Rules** — define what compliant looks like. Over 75 AWS managed rules available out of the box. You can write custom rules using Lambda.

Example rules:

* Evaluate if each EBS disk is type gp2
* Evaluate if each EC2 instance is t2.micro
* Ensure every S3 bucket has versioning enabled
* Ensure security groups do not allow 0.0.0.0/0 on port 22

Rules are evaluated on every resource change, or at regular time intervals. Config Rules do not prevent actions — they detect and flag non-compliance after the fact.

**Remediations** — when a rule flags a non-compliant resource, Config can automatically fix it using an SSM Automation Document.

    IAM Access Key (NON_COMPLIANT — exposed in code)
        |
    AWS Config detects via rule
        |
    Triggers SSM Automation Document (e.g., deactivate the key)
        |
    Remediation Retries up to N times if resource is still non-compliant

You can use AWS managed Automation Documents or write your own custom ones. Custom documents can invoke Lambda for complex remediation logic.

**Notifications** — use EventBridge to trigger notifications when resources become non-compliant:

    AWS Resource (non-compliant)
        |
    AWS Config detects it
        |
    EventBridge rule fires -> Lambda or SNS -> alert to ops team

Config can also send all configuration changes and compliance state changes directly to SNS.

---

### CloudWatch vs CloudTrail vs Config — Side by Side

These three services are often confused because they all deal with visibility. They serve completely different purposes.

| | CloudWatch | CloudTrail | Config |
| :--- | :--- | :--- | :--- |
| What it watches | Metrics, logs, events | API calls made in your account | Resource configurations |
| Primary question | Is my system healthy right now? | Who did what and when? | Are my resources configured correctly? |
| Data type | Time-series metrics and log text | Structured API call records | Configuration snapshots and change history |
| Scope | Per region, global dashboards | Global service (all regions) | Per region, aggregatable |
| Alerts via | CloudWatch Alarms | EventBridge + CloudWatch | EventBridge + SNS |

**Real example — Elastic Load Balancer:**

* CloudWatch: monitoring incoming connection count, visualizing error rate over time, dashboarding LB performance
* Config: tracking security group rule changes on the LB, ensuring an SSL certificate is always assigned, detecting configuration drift
* CloudTrail: recording who changed the LB listener rules via API call and when

All three are active simultaneously and complement each other.

---

### Hands-on Lab — CloudWatch Alarm with EC2 CPU Monitoring

This lab creates a CloudWatch alarm that fires when EC2 CPU exceeds 80% for 5 minutes and sends a notification.

1. Create an SNS topic to receive the alert:

```bash
## Create the SNS topic
aws sns create-topic --name devops-alerts --region ap-south-1

## Subscribe your email to it
## --protocol email, --notification-endpoint your email address
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:devops-alerts \
  --protocol email \
  --notification-endpoint rahul@devops.in \
  --region ap-south-1
## Confirm the subscription from your email inbox before proceeding
```

2. Create the CloudWatch alarm on EC2 CPU:

```bash
## Create alarm — fires if avg CPU > 80% over 5 minutes (one 300s period)
## --dimensions filters this alarm to a specific instance
aws cloudwatch put-metric-alarm \
  --alarm-name "high-cpu-prod-ec2" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:devops-alerts \
  --region ap-south-1
```

3. Force the alarm into ALARM state to test the SNS notification:

```bash
## Manually trigger ALARM state — does not affect the actual EC2 instance
aws cloudwatch set-alarm-state \
  --alarm-name "high-cpu-prod-ec2" \
  --state-value ALARM \
  --state-reason "testing the alarm pipeline" \
  --region ap-south-1
## Check your email for the SNS notification
```

4. Check alarm state:

```bash
## View current alarm state and configuration
aws cloudwatch describe-alarms \
  --alarm-names "high-cpu-prod-ec2" \
  --region ap-south-1
```

5. Enable CloudTrail to audit who creates or modifies alarms:

```bash
## Create a trail that logs to S3 across all regions
## --is-multi-region-trail captures API calls from every region
aws cloudtrail create-trail \
  --name devops-audit-trail \
  --s3-bucket-name devops-cloudtrail-logs-rahul \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region ap-south-1

## Start logging
aws cloudtrail start-logging \
  --name devops-audit-trail \
  --region ap-south-1
```

6. Look up recent API call events:

```bash
## Show last 10 events made by a specific IAM user
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=rahul-devops \
  --max-results 10 \
  --region ap-south-1
```

7. Cleanup:

```bash
## Delete the alarm
aws cloudwatch delete-alarms \
  --alarm-names "high-cpu-prod-ec2" \
  --region ap-south-1

## Stop CloudTrail logging
aws cloudtrail stop-logging \
  --name devops-audit-trail \
  --region ap-south-1

## Delete the trail
aws cloudtrail delete-trail \
  --name devops-audit-trail \
  --region ap-south-1
```

CLI quick reference:

| Task | Command |
| :--- | :--- |
| Create a CloudWatch alarm | `aws cloudwatch put-metric-alarm` |
| Force alarm state for testing | `aws cloudwatch set-alarm-state` |
| List alarms and their states | `aws cloudwatch describe-alarms` |
| Delete an alarm | `aws cloudwatch delete-alarms` |
| Create a CloudTrail trail | `aws cloudtrail create-trail` |
| Start/stop trail logging | `aws cloudtrail start-logging` / `stop-logging` |
| Look up recent events | `aws cloudtrail lookup-events` |
| List Config rules | `aws configservice describe-config-rules` |
| Get compliance by resource | `aws configservice get-compliance-details-by-resource` |

---

### Quick Reference and Common Mistakes

Trying to get RAM metrics from CloudWatch without installing the Unified Agent is the most common EC2 monitoring mistake. RAM is not an AWS-level metric — it lives inside the guest OS. You must install the CloudWatch Unified Agent on the instance, give it IAM permissions, and configure it to push memory usage as a custom metric. The default EC2 metrics will never include it.

Using S3 Export when you actually need real-time logs is a common architecture error. `CreateExportTask` can take up to 12 hours to deliver logs to S3. If you are building a pipeline that needs logs immediately — for Lambda processing, OpenSearch indexing, or near-real-time alerting — use a Subscription Filter instead. Export is for archival, not live pipelines.

Relying on a single per-metric alarm instead of a Composite Alarm causes alert fatigue. When CPU spikes briefly for 30 seconds, a single alarm fires and wakes someone up for nothing. A Composite Alarm with AND logic (CPU high AND IOPS high AND error rate high) ensures you only get paged when the situation is actually critical.

Confusing CloudWatch with CloudTrail leads to wrong architecture decisions. CloudWatch answers "is my system healthy right now?" — it watches metrics and logs. CloudTrail answers "who made this API call and when?" — it records every action taken in your account. Both should be running simultaneously. They complement each other; neither replaces the other.

Treating AWS Config Rules as preventive controls is wrong. Config does not block non-compliant actions. If someone opens port 22 to 0.0.0.0/0 on a security group, Config will detect and flag it — but the change will already have happened. For prevention, use IAM policies or Service Control Policies. Use Config for detection and automated remediation after the fact.

Forgetting that CloudTrail Data Events are not logged by default means missing critical audit coverage. S3 object-level operations (GetObject, PutObject, DeleteObject) and Lambda Invoke calls are high-volume Data Events that CloudTrail skips unless you explicitly enable them in your Trail configuration. For sensitive buckets or critical Lambda functions, always enable Data Event logging.

## IAM Advanced Concepts

### Overview and What You Will Learn

Identity and access management at scale means handling hundreds of AWS accounts, thousands of users, and complex permission requirements — all consistently and securely. This module covers the services and patterns that make enterprise-scale AWS identity management possible.

By the end of this module you will understand:

* AWS Organizations — multi-account management, OUs, consolidated billing, and SCPs
* SCP strategies — blocklist vs allowlist, inheritance, and hierarchy
* IAM advanced conditions — SourceIp, RequestedRegion, ResourceTag, PrincipalTag, MFA, PrincipalOrgID
* IAM for S3 — bucket-level vs object-level permission ARNs
* IAM Roles vs Resource-Based Policies — when to use each for cross-account access
* IAM Permission Boundaries — ceiling on maximum permissions for users and roles
* IAM Policy Evaluation Logic — the exact order AWS checks every API call
* AWS IAM Identity Center — single sign-on for all accounts and apps
* Microsoft Active Directory and AWS Directory Services — three options and when to use each
* AWS Control Tower — automated multi-account governance with guardrails

---

### Why This Matters

A startup running everything in one AWS account with one admin user gets away with basic IAM. A company like Razorpay or Hotstar running production, staging, dev, security, and logging in separate accounts — with hundreds of engineers across teams — needs a completely different approach. Getting this wrong means either locking people out of what they need, or leaving production open to accidental or malicious changes. This module covers the building blocks that serious AWS environments are built on.

---

### AWS Organizations

AWS Organizations lets you manage multiple AWS accounts from a single place under one organizational structure.

Key facts:

* Global service
* One **management account** (master) — has full control and is never restricted by SCPs
* All other accounts are **member accounts** — each can only belong to one organization at a time
* **Consolidated billing** — one payment method covers all accounts, one invoice
* **Volume discounts** — usage is aggregated across all accounts, so EC2 and S3 pricing improves as the org grows
* **Shared Reserved Instances and Savings Plans** across all accounts
* API available to automate account creation programmatically

**Structure:**

    Root OU  (top of the tree — one per organization)
        |
        +-- Management Account  (SCPs never apply here, full power always)
        |
        +-- OU (Dev)
        |       +-- Member Account
        |       +-- Member Account
        |
        +-- OU (Prod)
                +-- OU (HR)
                +-- OU (Finance)
                        +-- Member Account

| Term | What it is |
| :--- | :--- |
| Root | Top of the tree. SCPs applied here affect everyone except Management Account |
| Management Account | Full control always. Never affected by SCPs |
| OU | A folder for grouping accounts. Apply policies at OU level |
| Member Account | A regular AWS account inside an OU. Can only be in one org |

**Ways to organize OUs:**

| Style | Example |
| :--- | :--- |
| Business Unit | Sales OU, Retail OU, Finance OU |
| Environmental Lifecycle | Prod OU, Dev OU, Test OU |
| Project-Based | Project 1 OU, Project 2 OU, Project 3 OU |

**Why multiple accounts instead of multiple VPCs?** Separate accounts provide better security isolation — a breach in one account cannot affect another. They give clear billing visibility per team or project, and independent permission boundaries. These benefits cannot be replicated with multiple VPCs inside one account.

**Centralized operations you can do across all accounts:**

* Enforce tagging standards for billing tracking
* Enable CloudTrail on all accounts and send all logs to one central S3 bucket
* Route CloudWatch Logs to a centralized logging account
* Set up Cross Account Roles for admin access from the management account

---

### Service Control Policies

**SCPs** restrict what IAM users and roles can do inside an account or OU. They are not permission grants — they set the maximum permissions that can be used. Even a user with full AdministratorAccess is limited by whatever the SCP allows.

Key rules:

* Applied at the OU level or individual account level
* Management account is NEVER affected by SCPs, ever
* Default behavior is deny everything — an explicit Allow must exist at every level in the path from Root to the account
* SCPs do not grant permissions — they only restrict what is already allowed

**Blocklist strategy — allow everything, deny specific services:**

```json
{
  "Statement": [
    { "Effect": "Allow", "Action": "*", "Resource": "*" },
    { "Effect": "Deny", "Action": "dynamodb:*", "Resource": "*" }
  ]
}
```

Result: All services allowed except DynamoDB. Use when most services are fine and you just want to block a few risky ones.

**Allowlist strategy — only specific services permitted:**

```json
{
  "Statement": [
    { "Effect": "Allow", "Action": ["ec2:*", "cloudwatch:*"], "Resource": "*" }
  ]
}
```

Result: Only EC2 and CloudWatch allowed. Everything else is blocked. Use for locked-down sandbox or restricted environments.

**SCP inheritance — how it flows down the tree:**

    Root OU (FullAWSAccess)
        |
        +-- Management Account        -> can do anything (SCP never applies)
        |
        +-- Sandbox OU (Deny S3)
        |       +-- Account A         -> can do anything EXCEPT S3 AND EC2 (extra deny on account)
        |       +-- Account B & C     -> can do anything EXCEPT S3 (inherited from Sandbox OU)
        |
        +-- Workloads OU
                +-- Test OU
                |       +-- Account D -> EC2 only (Allow EC2 applied at this OU)
                |
                +-- Prod OU (FullAWSAccess)
                        +-- Account E & F -> can do anything

A deny at a parent OU automatically applies to all accounts inside it. An account inherits all policies from every OU above it in the tree, all the way to Root.

---

### IAM Advanced Conditions

Conditions add extra rules to IAM policies for more precise access control beyond just service and action.

**aws:SourceIp — restrict by caller's IP address (where the request comes FROM):**

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "NotIpAddress": {
      "aws:SourceIp": ["192.0.2.0/24", "203.0.113.0/24"]
    }
  }
}
```

Deny everything if the request does not come from these IP ranges. Only your office network gets through.

**aws:RequestedRegion — restrict by target AWS region (where the request goes TO):**

```json
{
  "Effect": "Deny",
  "Action": ["ec2:*", "rds:*", "dynamodb:*"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "aws:RequestedRegion": ["eu-central-1", "eu-west-1"]
    }
  }
}
```

Deny EC2, RDS, and DynamoDB in every region except the two listed.

> 📌 **Remember:** `aws:SourceIp` = controls where you call FROM. `aws:RequestedRegion` = controls which region you call TO. Common trick question.

**ec2:ResourceTag and aws:PrincipalTag — restrict by tags on the resource AND the caller:**

```json
{
  "Effect": "Allow",
  "Action": ["ec2:StartInstances", "ec2:StopInstances"],
  "Resource": "arn:aws:ec2:ap-south-1:123456789012:instance/*",
  "Condition": {
    "StringEquals": {
      "ec2:ResourceTag/Project": "DataAnalytics",
      "aws:PrincipalTag/Department": "Data"
    }
  }
}
```

Allow start/stop only if the EC2 instance has `Project=DataAnalytics` AND the person making the call has `Department=Data` on their IAM identity. `ec2:ResourceTag` checks the resource being accessed. `aws:PrincipalTag` checks the person doing the accessing.

**aws:MultiFactorAuthPresent — require MFA for sensitive actions:**

```json
{
  "Statement": [
    { "Effect": "Allow", "Action": "ec2:*", "Resource": "*" },
    {
      "Effect": "Deny",
      "Action": ["ec2:StopInstances", "ec2:TerminateInstances"],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": { "aws:MultiFactorAuthPresent": false }
      }
    }
  ]
}
```

Allow all EC2 actions, but deny stop and terminate if MFA was not used during login. `aws:MultiFactorAuthPresent: false` in a Deny means: deny if MFA is absent.

**IAM for S3 — bucket vs object level:**

S3 permissions apply to different ARNs depending on what you are targeting.

| Permission | Target | ARN format |
| :--- | :--- | :--- |
| `s3:ListBucket` | The bucket itself | `arn:aws:s3:::bucketname` |
| `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` | Objects inside the bucket | `arn:aws:s3:::bucketname/*` |

You need both statements — one for the bucket and one for objects inside it. Using the wrong ARN is why S3 access policies fail silently.

**aws:PrincipalOrgID — restrict to your entire AWS Organization:**

```json
{
  "Effect": "Allow",
  "Action": ["s3:PutObject", "s3:GetObject"],
  "Resource": "arn:aws:s3:::2022-financial-data/*",
  "Condition": {
    "StringEquals": {
      "aws:PrincipalOrgID": ["o-yyyyyyyyyy"]
    }
  }
}
```

Allow access only if the requester belongs to your organization. Cleaner than listing every account ID manually. Anyone outside the org is denied automatically.

---

### IAM Roles vs Resource-Based Policies

Two ways to give cross-account access. They behave very differently.

**IAM Role** — when you assume a role, you give up your original permissions and take on the role's permissions instead. You switch identity. Your Account A permissions are paused while you act as the role in Account B.

**Resource-Based Policy** — the target resource adds you to its allowed list directly. You keep your original identity and permissions. The resource opens its door to you while you stay yourself.

    IAM Role (you go to them):
      You (Account A) -> assume Role in Account B -> access S3
      Your Account A permissions are PAUSED while you do this

    Resource-Based Policy (they invite you):
      You (Account A) -> S3 in Account B has your account on allowed list -> access S3
      Your Account A permissions remain ACTIVE the whole time

Real scenario: You are in Account A and need to read DynamoDB in Account A and write to S3 in Account B simultaneously.

* With an IAM Role: you assume the role in Account B, your Account A permissions pause, you can only do S3, you cannot do DynamoDB at the same time.
* With a Resource-Based Policy on S3 in Account B: you access S3 directly, your Account A permissions stay active, both DynamoDB and S3 work at the same time.

> 📌 **Remember:** If you need to work across two accounts at the same time, use a Resource-Based Policy, not a Role.

**EventBridge targets follow the same pattern:**

| Target | How EventBridge gets permission |
| :--- | :--- |
| Lambda, SNS, SQS, S3, API Gateway | Resource-based policy — target invites EventBridge in |
| Kinesis, ECS, EC2, Systems Manager | IAM Role — EventBridge assumes a role to get access |

Kinesis does not support resource-based policies, so EventBridge needs an IAM Role to write to it.

---

### IAM Permission Boundaries

A Permission Boundary sets the maximum permissions a user or role can ever have, even if their IAM policy allows more. It acts as a ceiling, not a grant.

* Supported for users and roles only — not groups
* It does not grant any permissions by itself
* Effective permissions = what the IAM Policy allows AND what the Boundary allows — both must agree

Example:

    Permission Boundary allows: s3:*, cloudwatch:*, ec2:*
    IAM Policy allows:          iam:CreateUser

    Result: DENIED — iam:CreateUser is outside the boundary

Even though the IAM policy grants it, the boundary does not include it, so the action is blocked.

**Effective permissions — the intersection of all three layers:**

    Organizations SCP
          ∩
    Permission Boundary
          ∩
    Identity-based Policy
    ─────────────────────
    = Effective Permissions (only what all three allow simultaneously)

**Use cases:**

* Delegate safely — let a junior engineer create IAM users but cap what permissions those users can have
* Prevent privilege escalation — developers manage their own policies but cannot grant themselves admin
* Restrict one specific user without touching the whole account via SCPs

---

### IAM Policy Evaluation Logic

Every API call in AWS goes through this exact sequence. A single NO at any step means the action is denied.

    1. Explicit Deny (checked first — always wins if present)
       -> Any policy has Deny for this action? -> DENIED immediately, stop here.

    2. Organizations SCP
       -> Account inside an org with an SCP?
       -> SCP does not have Allow? -> DENIED

    3. Resource-Based Policy
       -> Resource has a policy with Allow? -> can be allowed even without identity policy

    4. Identity-Based Policy
       -> IAM user or role policy has Allow? -> proceed
       -> No Allow found? -> DENIED

    5. Permission Boundary
       -> User or role has a boundary?
       -> Boundary does not include this action? -> DENIED

    6. Session Policy
       -> Role session or federated session?
       -> Session policy does not allow it? -> DENIED

    Final default: Implicit Deny
       -> Nothing explicitly allowed it? -> DENIED

Simple way to remember the order:

    Explicit Deny -> SCP -> Resource Policy -> Identity Policy -> Boundary -> Session -> Allow

**Practice example:**

```json
{
  "Statement": [
    { "Action": "sqs:*", "Effect": "Deny", "Resource": "*" },
    { "Action": ["sqs:DeleteQueue"], "Effect": "Allow", "Resource": "*" }
  ]
}
```

Can you perform `sqs:CreateQueue`? No. `sqs:*` is explicitly denied. Explicit deny always wins.

Can you perform `sqs:DeleteQueue`? No. Even though there is an Allow for it, the first statement explicitly denies all SQS actions. Explicit deny beats any Allow regardless of statement order.

Can you perform `ec2:DescribeInstances`? No. No Allow exists for EC2 anywhere. Default is implicit deny.

> 📌 **Remember:** Explicit Deny always beats Allow. Statement order inside a policy does not matter. If a Deny exists anywhere for that action in any policy, the action is denied.

---

### AWS IAM Identity Center

Previously called AWS Single Sign-On. One login for everything — instead of signing into each account or application separately, you log in once and get access to all of them.

What you can access with one login:

* All AWS accounts in your AWS Organization
* Business apps — Salesforce, Box, Microsoft 365, Slack, Dropbox
* SAML 2.0 enabled custom apps
* EC2 Windows instances

**Identity providers — where users come from:**

| Option | What it is |
| :--- | :--- |
| Built-in Identity Store | Users and groups created directly inside IAM Identity Center |
| Third-party | Connect existing Active Directory, Okta, OneLogin, etc. |

**Login flow:**

    User opens browser -> IAM Identity Center login page
        |
    Logs in once with credentials
        |
    IAM Identity Center verifies identity (from AD or built-in store)
        |
    Shows dashboard with all accounts and apps the user can access
        |
    User clicks account or app -> directly in, no second login

**Permission Sets** — a collection of IAM policies that defines what a user can do across accounts. You create permission sets in IAM Identity Center and assign them to users or groups.

Real example:

    AWS Organization
    +-- OU: Development
    |   +-- Dev Account A
    |   +-- Dev Account B
    +-- OU: Production
        +-- Prod Account A
        +-- Prod Account B

    IAM Identity Center
    +-- Group: Developers (Bob, Alice)
        +-- Permission Set: ReadOnlyAccess -> Prod Account A, Prod Account B
        +-- Permission Set: FullAccess     -> Dev Account A, Dev Account B

Bob and Alice log in once, see all four accounts, have full access in Dev and read-only in Prod — managed from one central place.

**Three types of fine-grained permissions:**

* **Multi-Account Permissions** — assign Permission Sets to users or groups across many accounts in one operation
* **Application Assignments** — SSO access to SAML 2.0 business apps. You provide the app URL, certificate, and metadata — Identity Center handles the login
* **Attribute-Based Access Control (ABAC)** — control access based on user attributes stored in Identity Center like cost center, job title, or locale. Change a user's attribute and their permissions update automatically without touching any policy

---

### Microsoft Active Directory and AWS Directory Services

**What Active Directory is:** A centralized database running on a Windows Domain Controller that stores who you are (username, password), what you are allowed to access, and which group you belong to. Every computer and user in the organization is an object. Objects are organized into trees. A group of trees is a forest.

In a company using AD: you log into any computer with one username and password and you get exactly the access your role allows — printers, files, applications, everything — all controlled from one Domain Controller.

**AWS gives you three options** when you need directory services in the cloud:

**AWS Managed Microsoft AD** — AWS creates a full AD for you inside AWS. Your users live in AWS. If you already have an on-premises AD, you can connect both via a trust relationship so users on either side can access resources on either side.

    On-prem AD <---trust---> AWS Managed AD

Number of ADs: two — your office AD and the AWS one, linked by trust. Use when you want a full AD in AWS and may or may not have an existing on-premises AD. Supports MFA.

**AD Connector** — a proxy that sits in AWS and redirects authentication requests to your existing on-premises AD. No users or data move to AWS. When someone tries to log in via an AWS service, the connector passes the request to the office AD, gets the answer, and returns it.

    User -> AD Connector (proxy in AWS) -> On-prem AD -> answer returned

Number of ADs: one — your office AD. AD Connector is just a middleman. Use when you want to keep all users in your existing on-prem AD but still use AWS services. Supports MFA.

**Simple AD** — a basic AD-compatible directory created and managed inside AWS with no connection to any on-premises AD.

Number of ADs: one — in AWS only. Use when you have no existing AD anywhere and just need something simple. Does not support MFA. Cannot be joined to on-premises AD.

| | AWS Managed Microsoft AD | AD Connector | Simple AD |
| :--- | :--- | :--- | :--- |
| Users managed in | AWS | On-premises | AWS |
| Connects to on-prem AD | Yes (trust) | Yes (proxy) | No |
| MFA support | Yes | Yes | No |
| Use when | Need full AD in AWS | Keep users on-prem | No on-prem AD needed |

**IAM Identity Center + Active Directory:**

When you want your company's existing AD users to log into AWS via SSO, you connect IAM Identity Center to your AD. Two connection methods:

* Direct connection to AWS Managed Microsoft AD — works out of the box
* Self-managed on-premises AD — connect via a two-way trust using AWS Managed AD, or via AD Connector as a proxy

Both achieve the same result: your office AD users log in once and get SSO access to everything in AWS.

---

### AWS Control Tower

When a large company needs many AWS accounts — dev, prod, finance, HR, security — setting up each one with the right security, policies, and compliance individually is slow and error-prone. Control Tower automates all of that.

Control Tower sets up and governs a secure, compliant multi-account AWS environment in a few clicks, following AWS best practices automatically. It uses AWS Organizations under the hood to create and manage accounts.

Benefits:

* Set up your entire multi-account environment quickly
* Automatically manage policies across all accounts using guardrails
* Detect policy violations and remediate them automatically
* Monitor everything from one interactive dashboard

**Guardrails** are rules that apply automatically across all accounts in your Control Tower environment. Two types:

**Preventive Guardrail** — blocks something from happening in the first place, using SCPs.

Example: Restrict all accounts from deploying resources outside allowed regions. The action is blocked before it occurs.

**Detective Guardrail** — does not block but watches and alerts when something wrong happens, using AWS Config.

Example: Detect resources that have no tags across all member accounts. When a violation is found:

    Member Account (untagged resource detected)
        |
    AWS Config triggers NON_COMPLIANT event
        |
    SNS sends notification to Admin
        |
    Lambda invoked -> automatically adds the missing tags

| | Preventive Guardrail | Detective Guardrail |
| :--- | :--- | :--- |
| What it does | Blocks the action upfront | Monitors and alerts after the fact |
| Uses | SCP | AWS Config |
| Example | Cannot deploy outside allowed region | Finds untagged resource and auto-fixes it |

---

### Hands-on Lab — Create an AWS Organization with SCP

This lab creates an organization, adds an account to an OU, and applies an SCP to restrict which regions are accessible.

1. Create the organization:

```bash
## Create org with all-features enabled (required for SCPs)
aws organizations create-organization --feature-set ALL
```

2. Create an OU inside Root:

```bash
## List Root IDs first — you need the Root ID to create an OU inside it
aws organizations list-roots

## Create a Dev OU inside Root
## --parent-id is the Root ID from the previous command (starts with r-)
aws organizations create-organizational-unit \
  --parent-id r-xxxx \
  --name "Dev"
```

3. Move a member account into the Dev OU:

```bash
## List accounts to get the account ID
aws organizations list-accounts

## Move account into Dev OU
## --source-parent-id is the Root ID
## --destination-parent-id is the Dev OU ID (starts with ou-)
aws organizations move-account \
  --account-id 123456789012 \
  --source-parent-id r-xxxx \
  --destination-parent-id ou-xxxx-yyyyyyyy
```

4. Create an SCP that restricts actions to ap-south-1 only:

```bash
## Create the SCP JSON file first
cat > region-restrict-scp.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": ["ec2:*", "rds:*", "s3:*"],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "ap-south-1"
        }
      }
    }
  ]
}
EOF

## Create the SCP in Organizations
aws organizations create-policy \
  --name "RestrictToMumbaiRegion" \
  --description "Deny EC2, RDS, S3 outside ap-south-1" \
  --content file://region-restrict-scp.json \
  --type SERVICE_CONTROL_POLICY
```

5. Attach the SCP to the Dev OU:

```bash
## --policy-id is the SCP ID from the previous command (starts with p-)
## --target-id is the Dev OU ID
aws organizations attach-policy \
  --policy-id p-xxxxxxxx \
  --target-id ou-xxxx-yyyyyyyy
```

6. Verify the SCP is attached:

```bash
## List policies attached to the Dev OU
aws organizations list-policies-for-target \
  --target-id ou-xxxx-yyyyyyyy \
  --filter SERVICE_CONTROL_POLICY
```

7. Cleanup:

```bash
## Detach the SCP before deleting
aws organizations detach-policy \
  --policy-id p-xxxxxxxx \
  --target-id ou-xxxx-yyyyyyyy

## Delete the SCP
aws organizations delete-policy --policy-id p-xxxxxxxx

## Move account back to Root before deleting the OU
aws organizations move-account \
  --account-id 123456789012 \
  --source-parent-id ou-xxxx-yyyyyyyy \
  --destination-parent-id r-xxxx

## Delete the OU
aws organizations delete-organizational-unit \
  --organizational-unit-id ou-xxxx-yyyyyyyy
```

CLI quick reference:

| Task | Command |
| :--- | :--- |
| Create organization | `aws organizations create-organization` |
| List roots | `aws organizations list-roots` |
| Create OU | `aws organizations create-organizational-unit` |
| List accounts | `aws organizations list-accounts` |
| Move account to OU | `aws organizations move-account` |
| Create SCP | `aws organizations create-policy --type SERVICE_CONTROL_POLICY` |
| Attach SCP | `aws organizations attach-policy` |
| List SCPs on a target | `aws organizations list-policies-for-target` |

---

### Quick Reference and Common Mistakes

Thinking the Management Account is protected by SCPs is the most fundamental Organizations mistake. The management account is completely exempt from all SCPs, always. It has full power regardless of what any SCP says. Never put actual workloads in the management account because it cannot be restricted.

Confusing `aws:SourceIp` with `aws:RequestedRegion` causes access policies that do the wrong thing silently. SourceIp controls where the API call is coming FROM — the caller's IP address. RequestedRegion controls where the call is going TO — the target AWS region. Restricting to an office IP range uses SourceIp. Restricting to specific regions uses RequestedRegion.

Writing an S3 IAM policy with `s3:ListBucket` on `arn:aws:s3:::bucketname/*` instead of the bucket ARN itself always fails. ListBucket applies to the bucket itself — the ARN without the slash and star. GetObject, PutObject, and DeleteObject apply to objects inside the bucket — the ARN with `/*` at the end. Both statements are required in the same policy and each must use the correct ARN format.

Assuming a role when you need cross-account access while keeping original permissions breaks the workflow. When you assume a role your original permissions pause. If you need to act in two accounts simultaneously, use a Resource-Based Policy on the target resource. The resource invites you in directly without you switching identity.

Confusing Permission Boundaries with SCPs leads to the wrong tool being used for the wrong problem. SCPs restrict entire accounts or OUs inside an organization — they are a blunt instrument. Permission Boundaries restrict a specific user or role — they are precise. Use SCPs for org-wide guardrails, use Permission Boundaries to safely delegate limited admin capabilities to individual users without giving them full admin.

Forgetting that explicit Deny always beats Allow regardless of policy order leads to hours of debugging access issues. If you have a Deny for `sqs:*` anywhere in any evaluated policy, adding an Allow for `sqs:DeleteQueue` in the same or another policy will not work. The Deny wins. Always check for conflicting Deny statements first when access is unexpectedly blocked.

## AWS Security and Encryption

### Overview and What You Will Learn

Security in AWS is layered — encryption protects data at rest and in transit, key management controls who can encrypt and decrypt, secrets management handles credentials safely, and threat detection catches attacks before they cause damage. Understanding how these pieces fit together is what separates a production-ready architecture from one that looks secure but isn't.

By the end of this module you will understand:

* The three types of encryption — in-flight, server-side at rest, and client-side
* KMS key types, key policies, cross-region and cross-account patterns, and Multi-Region Keys
* SSM Parameter Store — hierarchy, tiers, and parameter policies
* AWS Secrets Manager — auto-rotation, RDS integration, and multi-region secrets
* CloudHSM — hardware-level key management and how it differs from KMS
* AWS Certificate Manager — provisioning, importing, and HTTPS integration
* AWS WAF — Web ACL rules, rule types, and fixed IP with Global Accelerator
* AWS Shield Standard vs Advanced, and Firewall Manager for org-wide protection
* DDoS resiliency best practices across edge, infrastructure, application, and surface reduction layers
* Amazon GuardDuty, Inspector, and Macie — detection, vulnerability scanning, and data classification

---

### Why This Matters

A Razorpay database password hardcoded in source code. A Hotstar S3 bucket publicly accessible. An EC2 instance communicating with a known malware command server. All of these are real categories of incidents that happen in production AWS environments. KMS, Secrets Manager, WAF, GuardDuty, and Macie exist precisely to catch and prevent them. None of these services are optional for a production deployment — together they form the complete security posture of any serious AWS workload.

---

### Encryption Fundamentals

Before any AWS service — three types of encryption you must understand.

**Encryption in Flight (TLS/SSL)** — data is encrypted before leaving the client and decrypted only after reaching the server. This is what HTTPS does. The padlock in your browser means TLS is active.

    Client encrypts data
        |
    Encrypted data travels over the network
        |
    Server decrypts after receiving
    -> Protects against MITM (Man in the Middle) attacks

**Server-Side Encryption at Rest** — you send data normally. The server encrypts it before writing to disk and decrypts it before sending back to you. S3 server-side encryption works this way — your file is encrypted when stored, decrypted when downloaded. The server manages the keys.

    You upload a file to S3
        |
    S3 receives it, encrypts with a data key before writing to disk
        |
    You request the file
        |
    S3 decrypts with the data key, sends plaintext back to you

**Client-Side Encryption** — you encrypt data on your machine before sending it to any server. The server never sees the plaintext — it just stores an encrypted blob. Only a client with the correct key can decrypt it. Uses Envelope Encryption.

| | In-Flight | Server-Side at Rest | Client-Side |
| :--- | :--- | :--- | :--- |
| Who encrypts | TLS (automatic) | Server | Client |
| Who decrypts | Server | Server | Client only |
| Server can read data | Yes | Yes | Never |
| Protects against | MITM during transfer | Disk theft or server breach | Server breach |

> 📌 **Remember:** Client-side encryption means even AWS admins cannot read your data — only the client holding the key can decrypt it. This is the only option when you need to protect data from the storage provider itself.

---

### AWS KMS — Key Management Service

Whenever you hear "encryption" in AWS, KMS is almost always doing the work behind the scenes. KMS creates, stores, and manages encryption keys so you do not have to worry about secure key storage.

* Fully integrated with IAM — you control who can use which key
* Integrated into most AWS services — S3, EBS, RDS, SSM, SQS, Lambda, and more
* Every key usage is logged in CloudTrail — complete audit trail of who used which key when
* Keys can be called via API (SDK, CLI) from your applications

> 🔴 **Common Mistake:** Never store secrets, passwords, or API keys in plaintext — especially not in your source code. Encrypted secrets can safely live in environment variables or configuration files. Unencrypted credentials in code are a credential leak waiting to happen.

**KMS Key Types — Symmetric vs Asymmetric:**

**Symmetric (AES-256)** — one single key used for both encrypt and decrypt. This is what all AWS services use internally when they integrate with KMS. You never see or download this key — you call the KMS API and KMS performs the encryption for you.

**Asymmetric (RSA and ECC)** — two keys: a public key that encrypts and a private key that decrypts. The public key is downloadable. The private key never leaves KMS. Use this when someone outside AWS needs to encrypt data but cannot call the KMS API — they encrypt with your public key, you decrypt inside AWS with the private key.

**KMS Key ownership:**

| Type | Cost | Example | Who controls |
| :--- | :--- | :--- | :--- |
| AWS Owned Keys | Free | SSE-S3, SSE-SQS, SSE-DDB | AWS, fully managed, no visibility |
| AWS Managed Keys | Free | `aws/rds`, `aws/ebs` | AWS manages, you can view but not modify |
| Customer Managed Keys (CMK) | $1/month | Keys you create | You — full control |
| Imported Keys | $1/month | Your own key material brought into KMS | You — full control |

Also: $0.03 per 10,000 API calls to KMS on top of key costs.

**Key rotation:**

| Key Type | Rotation |
| :--- | :--- |
| AWS Managed Key | Automatic every 1 year |
| Customer Managed Key | Must be enabled — then automatic yearly or on-demand |
| Imported Key | Manual only, using an alias |

**KMS Key Policies** control access to a KMS key — similar to S3 bucket policies. Without a key policy, nobody can access the key. There is no default allow-all.

* Default Key Policy — created automatically if you do not specify one. Gives the root user of the entire AWS account full access to the key.
* Custom Key Policy — you define exactly which users and roles can use or administer the key. Required for cross-account access.

**Copying snapshots across regions:**

KMS keys are region-specific. A key in `eu-west-2` cannot be used in `ap-southeast-2`. When you copy an EBS snapshot to another region, AWS performs a KMS ReEncrypt automatically — decrypts with Key A in the source region, re-encrypts with Key B in the destination region.

    EBS Snapshot in eu-west-2 (encrypted with Key A)
        |
    Copy to ap-southeast-2
        |
    KMS ReEncrypt: decrypt with Key A (eu-west-2) -> encrypt with Key B (ap-southeast-2)
        |
    EBS Snapshot in ap-southeast-2 (encrypted with Key B)

**Copying snapshots across accounts:**

1. Create a snapshot encrypted with your Customer Managed Key (CMK)
2. Attach a Key Policy to allow the target account to use your key
3. Share the encrypted snapshot with the target account
4. Target account copies the snapshot and re-encrypts with their own CMK
5. Target account creates a volume from their copy

> 📌 **Remember:** You cannot share snapshots encrypted with AWS Owned or AWS Managed keys. Only CMK-encrypted snapshots can be shared across accounts.

**KMS Multi-Region Keys:**

A normal KMS key works in one region only. Multi-Region Keys solve the problem of needing the same key in multiple regions — for example, encrypting data in `us-east-1` and decrypting in `ap-southeast-2` without a cross-region API call.

    Primary Key (us-east-1)
    mrk-1234abcd12ab34cd56ef1234567890ab
        |
        +-> Replica Key (eu-west-2) — same key ID and key material
        +-> Replica Key (ap-southeast-2) — same key ID and key material

All replicas have the same key ID and key material. You can encrypt in one region and decrypt in another with no re-encryption needed. Each replica is managed independently — they are not one global key.

Use cases: Global DynamoDB table encryption, Global Aurora encryption, client-side encryption for globally distributed applications.

**DynamoDB Global Tables + Multi-Region Keys:** Encrypt a specific attribute (like SSN) using the Amazon DynamoDB Encryption Client before writing. The encrypted attribute replicates globally via DynamoDB Global Tables. In the destination region, the client decrypts using the local replica MRK — low latency, no cross-region API calls. Even DynamoDB admins cannot read the encrypted fields.

**Global Aurora + Multi-Region Keys:** Same concept using the AWS Encryption SDK. Encrypt specific columns client-side before storing in Aurora. Data replicates via Aurora Global Tables. Each region decrypts locally using its replica MRK. Database admins cannot read the encrypted columns — only clients with the API key can.

**S3 Replication with Encrypted Objects:**

| Encryption type | Replicates automatically |
| :--- | :--- |
| Unencrypted | Yes |
| SSE-S3 | Yes |
| SSE-C (customer provided key) | Yes, you manage the key |
| SSE-KMS | No — requires extra setup |

For SSE-KMS objects to replicate, you must specify the target KMS key, update the target key policy, create an IAM role with `kms:Decrypt` for the source key and `kms:Encrypt` for the target key, and enable the replication option explicitly. Multi-Region KMS keys can be used here but S3 still treats them as independent keys and decrypts then re-encrypts regardless.

**Sharing an encrypted AMI across accounts:**

1. AMI in Account A is encrypted with Account A's KMS key
2. Modify the AMI's Launch Permission to include Account B
3. Share the KMS Key with Account B via key policy (not a copy — sharing access to the same key)
4. Account B's IAM user or role needs: `DescribeKey`, `ReEncrypt*`, `CreateGrant`, `Decrypt`
5. Account B launches EC2 from the AMI and can optionally re-encrypt volumes with their own CMK

Both are required together. Launch Permission alone means Account B can see the AMI but cannot decrypt it to launch. Sharing the KMS key alone means Account B has the key but cannot access the AMI.

---

### SSM Parameter Store

A secure place to store configuration values and secrets for your applications — database URLs, passwords, API keys, feature flags. Your app fetches them at runtime from Parameter Store instead of having them hardcoded.

    App requests parameter
        |
    SSM checks IAM permissions
        |
    If plaintext -> returns value directly
    If encrypted -> calls KMS to decrypt -> returns decrypted value

* Optional KMS encryption per parameter
* Version tracking — every change is versioned, you can roll back
* IAM controls who can read which parameters
* Notifications via EventBridge when parameters change
* Integrates with CloudFormation

**Hierarchy** — parameters are stored in a folder-like path structure. Each app or environment accesses only its own path. A Dev Lambda can have IAM access to `/my-department/my-app/dev/` and cannot read prod secrets even if it tries.

    /my-department/
        my-app/
            dev/
                db-url
                db-password       <- Dev Lambda reads here
            prod/
                db-url
                db-password       <- Prod Lambda reads here

You can also reference Secrets Manager and public AWS parameters:

* `/aws/reference/secretsmanager/secret_ID_in_Secrets_Manager` — pulls a secret from Secrets Manager
* `/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2` — latest Amazon Linux AMI ID (public, no auth needed)

**Standard vs Advanced tiers:**

| | Standard | Advanced |
| :--- | :--- | :--- |
| Max parameters | 10,000 | 100,000 |
| Max value size | 4 KB | 8 KB |
| Parameter policies | No | Yes |
| Cost | Free | $0.05 per parameter per month |

**Parameter Policies (Advanced tier only)** — set TTL and notification rules on parameters:

```json
// Expiration — auto-delete parameter after a specific date
{ "Type": "Expiration", "Attributes": { "Timestamp": "2025-12-31T00:00:00.000Z" } }
```

```json
// ExpirationNotification — EventBridge alert 15 days before expiry
{ "Type": "ExpirationNotification", "Attributes": { "Before": "15", "Unit": "Days" } }
```

```json
// NoChangeNotification — alert if parameter not updated in 20 days
{ "Type": "NoChangeNotification", "Attributes": { "After": "20", "Unit": "Days" } }
```

---

### AWS Secrets Manager

A newer service specifically built for storing and rotating secrets — database credentials, API keys, OAuth tokens. The key difference from SSM Parameter Store is built-in automatic rotation.

* **Force rotation of secrets** every X days — password changes automatically on a schedule
* **Auto-generates new secrets** on rotation using a Lambda function — no manual effort
* **Deep RDS integration** — when a secret rotates, Secrets Manager automatically updates the database password too
* Always encrypted with KMS — no option to store plaintext

Without rotation: a stolen DB password works forever. With rotation: the stolen password stops working in X days.

    Day 1:  password = "abc123"
    Day 30: Secrets Manager auto-rotates
            Lambda generates new secret -> updates RDS -> stores new secret
            password = "xyz789"
    Day 60: auto-rotates again -> password = "pqr456"

Your app always fetches the latest password from Secrets Manager. It never breaks because it never stores the password itself.

**Multi-Region Secrets** — replicate secrets across multiple AWS regions. The replica stays in sync with the primary automatically. If the primary region fails, promote the replica to a standalone secret.

**SSM Parameter Store vs Secrets Manager:**

| | SSM Parameter Store | Secrets Manager |
| :--- | :--- | :--- |
| Cost | Free (standard) | Paid |
| Auto rotation | No | Yes — built-in with Lambda |
| RDS integration | No | Yes — syncs DB password on rotation |
| Encryption | Optional (KMS) | Always (KMS) |
| Best for | Configs, feature flags, simple secrets | DB passwords and API keys needing rotation |

---

### CloudHSM

KMS means AWS manages the software for encryption. CloudHSM means AWS provisions dedicated encryption hardware for you — an HSM (Hardware Security Module). You manage your own encryption keys entirely. AWS only manages the physical hardware.

* Single-tenant hardware — not shared with other AWS customers
* FIPS 140-2 Level 3 compliance — higher than KMS's Level 2
* Tamper-resistant device
* Supports symmetric, asymmetric, and Digital Signing and Hashing
* No free tier
* Must use CloudHSM Client Software to interact with it
* Good option when using SSE-C encryption (you provide the key)
* Redshift supports CloudHSM for database encryption

**High Availability** — deploy CloudHSM clusters across multiple AZs. Multiple HSM devices in the cluster synchronize automatically.

**Integration with AWS services:** CloudHSM integrates with AWS KMS by configuring a KMS Custom Key Store backed by CloudHSM. This lets EBS, S3, RDS, and other KMS-integrated services use keys stored in your CloudHSM instead of standard KMS key storage.

**CloudHSM vs KMS:**

| Feature | AWS KMS | AWS CloudHSM |
| :--- | :--- | :--- |
| Tenancy | Multi-tenant | Single-tenant dedicated hardware |
| FIPS standard | 140-2 Level 2 | 140-2 Level 3 |
| Master keys | AWS Owned, AWS Managed, CMK | Customer Managed only |
| Key accessibility | All AWS regions | Deployed in VPC, shareable via VPC Peering |
| Cryptographic acceleration | None | SSL/TLS, Oracle TDE |
| Access control | AWS IAM | You create users and manage permissions |
| Free tier | Yes | No |

---

### AWS Certificate Manager

ACM provisions, manages, and deploys TLS certificates for HTTPS — the certificates that secure your websites and APIs. Public certificates are free and renew automatically.

**Where ACM certificates can be used:**

    Elastic Load Balancers (CLB, ALB, NLB)
    CloudFront Distributions
    APIs on API Gateway

> 🔴 **Common Mistake:** ACM certificates cannot be used directly with EC2 instances. The certificate cannot be extracted from ACM and installed manually. Use ACM only with the supported services above.

**Requesting a public certificate:**

1. List domain names — FQDN like `corp.example.com` or wildcard like `*.example.com`
2. Choose DNS Validation (preferred — adds a CNAME to Route 53, works automatically for renewal) or Email Validation (sends to WHOIS contacts)
3. Wait a few hours for verification
4. ACM auto-renews the certificate 60 days before expiry

**Importing certificates** — ACM does not auto-renew imported certificates. Two reminder systems exist because people forget:

* EventBridge fires a daily event starting 45 days before expiry. Wire this to Lambda or SNS for daily email or Slack alerts.
* AWS Config rule `acm-certificate-expiration-check` flags expiring certificates as non-compliant on your compliance dashboard.

**ACM with ALB** — standard HTTPS setup:

    User visits site on HTTP
        |
    ALB receives the request
        |
    ALB redirect rule: HTTP -> HTTPS
        |
    ACM certificate handles TLS encryption
        |
    EC2 instances receive decrypted HTTPS traffic

**API Gateway endpoint types:**

* Edge-Optimized (default) — for global clients. Requests route through CloudFront Edge locations. API Gateway lives in one region but serves globally with low latency.
* Regional — for clients in the same region as the API. Can combine manually with CloudFront.
* Private — accessible only from within your VPC via an interface VPC endpoint (ENI). Requires a resource policy.

**ACM with API Gateway:**

* Edge-Optimized API: TLS certificate must be in `us-east-1` (because CloudFront is global and all CloudFront certificates must be in `us-east-1`). Set up a CNAME or A-Alias record in Route 53.
* Regional API: TLS certificate must be in the same region as the API Gateway stage. Set up a CNAME or A-Alias record in Route 53.

> 📌 **Remember:** Edge-Optimized API Gateway = certificate must be in us-east-1. Regional API Gateway = certificate must be in the same region as the API.

---

### AWS WAF — Web Application Firewall

WAF protects web applications from attacks at the application layer (Layer 7 — HTTP/HTTPS). It sits in front of your entry points and checks each incoming request against rules you define — allow, block, or count.

**Where WAF can be attached:**

| Service | Why |
| :--- | :--- |
| Application Load Balancer | Filter traffic before it hits your servers |
| API Gateway | Protect your APIs |
| CloudFront | Filter traffic globally at the CDN level |
| AppSync GraphQL API | Protect GraphQL APIs |
| Cognito User Pool | Protect login and authentication flows |

WAF cannot be attached to Network Load Balancer — NLB operates at Layer 4 (TCP/UDP), WAF requires Layer 7 (HTTP).

**Web ACL** — the core of WAF. A rulebook that evaluates each request and decides allow, block, or count.

Types of rules:

* IP-based rules — allow or block specific IP addresses or CIDR ranges (up to 10,000 IPs per set)
* Request inspection rules — inspect headers, body, and query strings to detect SQL injection and XSS
* Geo Match rules — block or allow traffic from specific countries
* Size Constraint rules — block requests with unusually large payloads
* Rate-Based rules — limit the number of requests per IP per time window. Used for DDoS mitigation and brute-force prevention.

**Rule Groups** — a reusable set of rules that can be attached to multiple Web ACLs.

**Web ACL scope:** Regional scope for ALB and API Gateway (rules apply within one region). Global scope for CloudFront (rules applied at all edge locations worldwide).

**Fixed IP with WAF + Load Balancer:**

ALB does not have a static IP — it uses a DNS name and the underlying IPs can change. When clients or third-party services need to whitelist a fixed IP, use AWS Global Accelerator in front of the ALB:

    User -> Global Accelerator (fixed static IPv4: 1.2.3.4) -> ALB -> EC2 instances
                                                               |
                                                           WAF WebACL attached here

WAF is on the ALB, Global Accelerator provides the fixed IP, and the WebACL must be in the same region as the ALB.

---

### AWS Shield and Firewall Manager

**AWS Shield** protects against DDoS — Distributed Denial of Service — attacks.

**Shield Standard:**

* Free, automatically enabled for all AWS customers
* Protects against Layer 3 and Layer 4 attacks — SYN floods, UDP floods, reflection attacks
* Always on, no configuration required

**Shield Advanced:**

* Paid service ($3,000 per month per organization)
* Advanced DDoS mitigation for large-scale attacks
* Protects EC2, ELB, CloudFront, Global Accelerator, Route 53
* 24/7 access to AWS DDoS Response Team (DRT) during active attacks
* Cost protection — AWS may compensate for scaling costs caused by a DDoS event
* Automatically creates and deploys WAF rules during a Layer 7 attack without manual intervention

**AWS Firewall Manager** — manages WAF rules, Shield Advanced, security groups, Network Firewall, and Route 53 Resolver DNS Firewall across all accounts in an AWS Organization from one place.

Without Firewall Manager you manually configure WAF rules in each account separately. With Firewall Manager, define rules once and they apply automatically across all current and future accounts.

Security policies cover: WAF rules on ALB, API Gateway, CloudFront; Shield Advanced on ALB, CLB, NLB, Elastic IP, CloudFront; Security Groups on EC2, ALB, and ENIs; Network Firewall at VPC level; Route 53 Resolver DNS Firewall.

When a new resource is created in any org account, Firewall Manager automatically applies the relevant security policies — no manual action needed.

**WAF vs Firewall Manager vs Shield — when to use what:**

* WAF alone — granular Layer 7 protection for specific web applications
* WAF + Firewall Manager — WAF rules deployed consistently across all org accounts automatically
* Shield Advanced — when you need DRT support, cost protection, and automatic WAF rule deployment during active attacks

---

### DDoS Resiliency Best Practices

AWS defines a layered defense model for DDoS resilience. The goal at each layer is to stop attacks as early and as far from your core infrastructure as possible.

**Layer 1 — Edge Location Mitigation:**

    CloudFront       -> Absorbs SYN floods, UDP floods, reflection attacks at edge locations
    Global Accelerator -> Routes traffic via AWS global network, integrates with Shield Advanced
    Route 53         -> DNS-level DDoS protection, keeps domain resolvable under attack

**Layer 2 — Infrastructure Defense:**

    Global Accelerator -> Absorbs attack traffic at edge before it reaches EC2
    Elastic Load Balancing -> Scales automatically and distributes traffic across many EC2 instances
    EC2 Auto Scaling -> Adds instances automatically during traffic spikes, scales back down after

**Layer 3 — Application Layer Defense (Layer 7):**

    CloudFront + WAF -> WAF sits on top of CloudFront and ALB
                        Rate-based rules block IPs sending too many requests
                        Managed rules block known malicious IPs
                        Anonymous IP blocking (VPNs, Tor exit nodes)
                        Geo-restriction blocks specific countries
    Shield Advanced  -> Automatically creates WAF rules during active Layer 7 attacks

**Layer 4 — Attack Surface Reduction:**

    Hide real resources -> Put EC2, Lambda, RDS behind CloudFront, API Gateway, or ELB
                           Real resources are never publicly exposed
    Security Groups + NACLs -> Filter at subnet and ENI level by specific IP, port, subnet
    API Gateway        -> Hide EC2 and Lambda, enforce burst limits, header filtering, API key auth

| Category | Services Used |
| :--- | :--- |
| Edge mitigation | CloudFront, Global Accelerator, Route 53 |
| Infrastructure defense | ELB, EC2 Auto Scaling, Global Accelerator |
| Application layer | CloudFront, WAF, Shield Advanced |
| Attack surface reduction | CloudFront, API Gateway, ELB, Security Groups, NACLs |

---

### Threat Detection and Data Security

**Amazon GuardDuty** — intelligent threat detection service. Monitors your AWS account and workloads continuously and generates findings when it detects suspicious or malicious activity. One click to enable, no agents or software to install. Uses Machine Learning, anomaly detection, and third-party threat intelligence.

Data sources GuardDuty analyzes:

* CloudTrail Logs — unusual API calls, unauthorized actions, privilege escalation attempts
* VPC Flow Logs — unusual traffic patterns, EC2 communicating with known malicious IPs
* DNS Logs — instances connecting to suspicious or malicious domains

Optional data sources for deeper analysis: S3 data events, EBS volume activity, Lambda network activity, RDS and Aurora login attempts, EKS audit logs and runtime monitoring.

What GuardDuty detects: compromised EC2 instances, unauthorized API calls, data exfiltration attempts, communication with known malicious IPs, cryptocurrency mining activity (dedicated finding type).

GuardDuty generates findings. You connect findings to EventBridge to trigger SNS notifications or Lambda automated responses. GuardDuty detects — it does not block.

**Amazon Inspector** — automated security assessments to find vulnerabilities before they are exploited. Scans EC2 instances, container images in ECR, and Lambda functions.

For EC2: uses the SSM Agent to collect OS and installed package data, then compares against known vulnerability databases (CVE). Also checks network reachability to identify unintended internet exposure.

For containers: automatically scans ECR images when pushed.

For Lambda: checks function code and dependencies when deployed.

Inspector performs continuous scanning — it re-scans automatically when changes happen. Each finding gets a risk score for prioritization. Findings go to EventBridge and AWS Security Hub.

**GuardDuty vs Inspector:**

    GuardDuty = "Something suspicious is happening right now" (active threat detection)
    Inspector  = "This system has a weakness that could be exploited" (vulnerability scanning)

**Amazon Macie** — fully managed data security service that discovers, classifies, and protects sensitive data stored in S3. Uses Machine Learning and pattern matching to find PII, financial data, and confidential business information.

    S3 Buckets -> Macie scans content -> finds sensitive data patterns
                                          (credit card numbers, email addresses, government IDs)
                                      -> generates findings
                                      -> sends to Amazon EventBridge
                                      -> trigger Lambda, SNS, automated response

Real-world example: a developer accidentally uploads a file containing customer payment data to an S3 bucket. Macie detects the credit card number pattern, generates an alert, fires an EventBridge event, and your Lambda restricts the bucket access automatically.

---

### Hands-on Lab — Store and Rotate a Database Secret with Secrets Manager

This lab creates a Secrets Manager secret for a database credential, retrieves it from an EC2 instance, and enables automatic rotation.

1. Create a KMS Customer Managed Key for encrypting the secret:

```bash
## Create a CMK in ap-south-1 with a description
aws kms create-key \
  --description "Key for Secrets Manager secrets" \
  --region ap-south-1

## Create an alias for easy reference
aws kms create-alias \
  --alias-name alias/devops-secrets-key \
  --target-key-id <key-id-from-above> \
  --region ap-south-1
```

2. Create a secret for an RDS MySQL database credential:

```bash
## Store username and password as a JSON secret
## --kms-key-id uses our CMK instead of the default AWS managed key
aws secretsmanager create-secret \
  --name "prod/myapp/rds-mysql" \
  --description "RDS MySQL credentials for production app" \
  --secret-string '{"username":"admin","password":"Str0ng@Pass#2024"}' \
  --kms-key-id alias/devops-secrets-key \
  --region ap-south-1
```

3. Retrieve the secret value from your application or EC2:

```bash
## Retrieve the full secret (returns JSON with metadata)
aws secretsmanager get-secret-value \
  --secret-id "prod/myapp/rds-mysql" \
  --region ap-south-1

## Extract just the secret string
aws secretsmanager get-secret-value \
  --secret-id "prod/myapp/rds-mysql" \
  --query SecretString \
  --output text \
  --region ap-south-1
```

4. Enable automatic rotation (requires an existing Lambda rotation function or RDS native rotation):

```bash
## Enable rotation every 30 days
## --rotation-lambda-arn points to the rotation Lambda (Secrets Manager provides managed Lambdas for RDS)
aws secretsmanager rotate-secret \
  --secret-id "prod/myapp/rds-mysql" \
  --rotation-rules AutomaticallyAfterDays=30 \
  --region ap-south-1
```

5. Store a non-sensitive config value in SSM Parameter Store and an encrypted secret:

```bash
## Store a plaintext config value (no encryption)
aws ssm put-parameter \
  --name "/myapp/prod/db-url" \
  --value "mydb.cluster-abc123.ap-south-1.rds.amazonaws.com" \
  --type String \
  --region ap-south-1

## Store an encrypted secret using SecureString with our CMK
aws ssm put-parameter \
  --name "/myapp/prod/db-password" \
  --value "Str0ng@Pass#2024" \
  --type SecureString \
  --key-id alias/devops-secrets-key \
  --region ap-south-1

## Retrieve the encrypted parameter (SSM decrypts automatically with KMS)
aws ssm get-parameter \
  --name "/myapp/prod/db-password" \
  --with-decryption \
  --region ap-south-1
```

6. Retrieve all parameters for an application path in one call:

```bash
## Retrieve all parameters under /myapp/prod/ in one API call
aws ssm get-parameters-by-path \
  --path "/myapp/prod/" \
  --with-decryption \
  --region ap-south-1
```

7. Cleanup:

```bash
## Delete the Secrets Manager secret (with a 7-day recovery window by default)
## --force-delete-without-recovery skips the waiting period
aws secretsmanager delete-secret \
  --secret-id "prod/myapp/rds-mysql" \
  --force-delete-without-recovery \
  --region ap-south-1

## Delete SSM parameters
aws ssm delete-parameters \
  --names "/myapp/prod/db-url" "/myapp/prod/db-password" \
  --region ap-south-1

## Schedule KMS key deletion (minimum 7 days waiting period)
aws kms schedule-key-deletion \
  --key-id alias/devops-secrets-key \
  --pending-window-in-days 7 \
  --region ap-south-1
```

CLI quick reference:

| Task | Command |
| :--- | :--- |
| Create KMS key | `aws kms create-key` |
| Create secret | `aws secretsmanager create-secret` |
| Retrieve secret | `aws secretsmanager get-secret-value` |
| Enable rotation | `aws secretsmanager rotate-secret` |
| Store SSM parameter | `aws ssm put-parameter` |
| Get SSM parameter | `aws ssm get-parameter --with-decryption` |
| Get parameters by path | `aws ssm get-parameters-by-path` |
| List KMS keys | `aws kms list-keys` |
| Enable GuardDuty | `aws guardduty create-detector --enable` |
| List GuardDuty findings | `aws guardduty list-findings` |

---

### Quick Reference and Common Mistakes

Storing secrets in environment variables as plaintext defeats the purpose of having Secrets Manager or SSM Parameter Store. Plaintext in an EC2 environment variable is visible to anyone with SSM access to that instance, anyone who can describe the task in ECS, and anyone who can read Lambda configuration. Always store the secret in Secrets Manager or SSM and have your application fetch it at startup via an API call.

Choosing SSM Parameter Store for database credentials that need rotation is the wrong tool. SSM has no built-in rotation. You would have to write your own rotation Lambda, trigger it on a schedule, update the RDS password, and store the new value manually. Secrets Manager handles all of this natively with one configuration setting. Use Secrets Manager for any credential that must rotate automatically — especially RDS passwords.

Importing a certificate into ACM and then forgetting to set up expiration alerts is how production sites suddenly go HTTPS to HTTP. ACM does not renew imported certificates. Set up both the EventBridge daily expiry alert and the AWS Config `acm-certificate-expiration-check` rule the day you import any certificate. Treat certificate expiry the same as you would treat a production server going down.

Attaching WAF to a Network Load Balancer fails silently in architecture design. WAF works at Layer 7 (HTTP). NLB works at Layer 4 (TCP/UDP). WAF cannot inspect TCP packets — it needs HTTP headers, body, and query strings to apply its rules. If you need WAF, use an ALB. If you need a fixed IP with WAF, use Global Accelerator in front of the ALB.

Confusing GuardDuty with Inspector leads to the wrong service being used for the wrong problem. GuardDuty is a runtime detection service — it watches what is happening right now and alerts when something suspicious occurs. Inspector is a vulnerability scanner — it looks at your EC2 instances, container images, and Lambda functions and tells you what weaknesses exist before an attacker finds them. Both should run simultaneously. They serve completely different purposes.

Using AWS Managed Keys instead of Customer Managed Keys for anything that needs cross-account access or cross-region snapshot sharing will block you. You cannot share AWS Managed Keys with another account. You cannot use them to share encrypted snapshots. Anytime you need cross-account or cross-region access to encrypted resources, the encryption must use a Customer Managed Key that you control, so you can grant the other account access via a Key Policy.

## Amazon VPC

### Overview and What You Will Learn

* VPC fundamentals - what a VPC is, CIDR blocks, private IP ranges, subnet sizing, and the 5 reserved IPs every subnet holds
* Internet Gateway, Route Tables, and Bastion Hosts - how public and private subnet access actually works
* NAT Instance vs NAT Gateway - when each applies, what Source/Destination Check means, and the HA setup for each
* Network ACLs and Security Groups - stateful vs stateless, ephemeral ports, rule evaluation order, and the full comparison table
* VPC Endpoints - Gateway (free, S3 and DynamoDB) vs Interface (paid, everything else) and when to use which
* VPC Flow Logs - what the action field tells you, the four traffic patterns for troubleshooting NACL and SG issues
* Site-to-Site VPN - VGW, CGW, route propagation, and VPN CloudHub for multi-office setups
* Direct Connect - dedicated vs hosted connections, Private and Public VIFs, Direct Connect Gateway, encryption, and resiliency levels
* Transit Gateway - hub-and-spoke model, ECMP for bandwidth, sharing Direct Connect across accounts with RAM
* Traffic Mirroring, IPv6, Egress-Only Internet Gateway, and AWS Network Firewall
* Networking costs - private IP vs public IP, same-AZ vs cross-AZ, NAT Gateway vs VPC Endpoint pricing

### Why This Matters

Every AWS resource lives inside a VPC. Getting VPC architecture wrong is not just a configuration mistake - it is a security incident waiting to happen, or a $3,000/month NAT Gateway bill that should have been a free VPC Endpoint. Understanding the difference between a Security Group and a NACL, knowing why ephemeral ports matter, choosing Direct Connect over VPN for the right use cases - these are the decisions that separate a Swiggy-scale production architecture from one that works only in development.

### VPC Fundamentals - CIDR, Subnets, and Reserved IPs

**VPC (Virtual Private Cloud)** is your own private network inside AWS. Every AWS resource you create lives inside a VPC.

* Maximum 5 VPCs per region (soft limit - request more from AWS)
* Each VPC can have up to 5 CIDR blocks
* Minimum subnet size: /28 (16 IPs). Maximum: /16 (65,536 IPs)
* VPC CIDR must NOT overlap with any network you want to connect to

Only three private IP ranges are allowed inside a VPC:

| Range | Example | Best For |
| :--- | :--- | :--- |
| 10.0.0.0/8 | 10.0.0.0 - 10.255.255.255 | Large organizations |
| 172.16.0.0/12 | 172.16.0.0 - 172.31.255.255 | AWS default VPC range |
| 192.168.0.0/16 | 192.168.0.0 - 192.168.255.255 | Small or home networks |

IP math - total IPs in a subnet:

    Formula: 2 ^ (32 - CIDR number)
    /28 -> 2^4  = 16 IPs
    /27 -> 2^5  = 32 IPs
    /26 -> 2^6  = 64 IPs
    /24 -> 2^8  = 256 IPs
    /16 -> 2^16 = 65,536 IPs

AWS reserves 5 IP addresses in every subnet - first 4 and the last one. Using subnet `10.0.0.0/24` as an example:

| IP | Reserved for |
| :--- | :--- |
| 10.0.0.0 | Network address |
| 10.0.0.1 | VPC Router |
| 10.0.0.2 | AWS DNS |
| 10.0.0.3 | Future use |
| 10.0.0.255 | Broadcast address |

Usable IPs = Total IPs - 5. If you need 29 EC2 instances, /27 gives 32 - 5 = 27 (not enough). /26 gives 64 - 5 = 59 (enough).

### Internet Gateway, Route Tables, and Bastion Hosts

**Internet Gateway (IGW)** is the door that connects your VPC to the internet. One VPC can only have one IGW attached, and one IGW can only attach to one VPC.

IGW alone does nothing. After attaching it, the Route Table must be updated:

    Destination: 0.0.0.0/0
    Target: igw-id
    
    Without this route - no internet, even with IGW attached.

EC2 must also have a public IP to be reachable from the internet.

Full setup to give a public subnet internet access:

    1. Create IGW
    2. Attach IGW to VPC
    3. Add route in Public Route Table: 0.0.0.0/0 -> IGW
    4. Associate public subnets with the Public Route Table
    5. EC2 must have a public or Elastic IP

**Bastion Host** is an EC2 in the public subnet used to SSH into private EC2 instances. Private instances have no public IP - you cannot reach them directly.

    Your Laptop -> SSH -> Bastion Host (Public Subnet) -> SSH -> Private EC2 (Private Subnet)

Security Group rules:

* Bastion SG inbound: SSH port 22 from your IP only (e.g. 203.0.113.5/32)
* Private EC2 SG inbound: SSH port 22 from Bastion's Security Group (not its IP - the IP changes on reboot, the SG does not)

### NAT Instance and NAT Gateway

Both solve the same problem: private EC2 instances need to reach the internet (for updates, API calls) but must remain unreachable from the internet.

**NAT Instance (outdated but still on the exam):**

A regular EC2 instance configured to forward traffic on behalf of private instances.

    Private EC2 (10.0.0.20) wants to reach 50.60.4.10
        |
    NAT Instance (in Public Subnet)
        -> changes source IP to its own Elastic IP (12.34.56.78)
        -> forwards to internet
        -> reply comes back to NAT
        -> NAT forwards reply back to private EC2

Three requirements that must be met:

* Must be in a Public Subnet
* Must disable Source/Destination Check - by default EC2 only accepts traffic addressed to itself. Disable this so it can forward others' traffic
* Must have an Elastic IP attached

The private subnet's Route Table must have a route: `0.0.0.0/0 -> NAT Instance`

Limitations: Not highly available by default (need ASG across multi-AZ), speed depends on EC2 instance type, you manage Security Groups manually.

> 📌 **Remember:** Disable Source/Destination Check is the step that most people forget. Without it, the NAT Instance silently drops forwarded traffic.

**NAT Gateway:**

AWS-managed NAT. Higher bandwidth, automatically highly available within one AZ, no Security Groups to manage.

* Created in a Public Subnet, uses an Elastic IP
* Starts at 5 Gbps, scales to 100 Gbps automatically
* Cannot be used by EC2 instances in the same subnet - only from other subnets
* Requires an IGW (Private Subnet -> NAT Gateway -> IGW -> Internet)

For full fault tolerance across AZs, create one NAT Gateway per AZ:

    AZ-A: Private Subnet A -> NAT Gateway A (in Public Subnet A)
    AZ-B: Private Subnet B -> NAT Gateway B (in Public Subnet B)
    
    If AZ-A goes down, AZ-B keeps working independently.
    No cross-AZ failover needed because each AZ has its own.

NAT Gateway vs NAT Instance:

| Feature | NAT Gateway | NAT Instance |
| :--- | :--- | :--- |
| Availability | Highly available within AZ | Manual ASG setup needed |
| Bandwidth | Up to 100 Gbps | Depends on EC2 instance type |
| Maintenance | Managed by AWS | You manage patches and updates |
| Security Groups | Not required | Must configure manually |
| Cost | Per hour + data transferred | Per hour + EC2 type + network |
| Use as Bastion | No | Yes |

### Security Groups and Network ACLs

**Security Group** operates at the instance level. Rules are allow-only - you cannot explicitly deny. Stateful - return traffic is automatically allowed, no separate outbound rule needed.

**NACL (Network Access Control List)** operates at the subnet level. Rules can allow or deny. Stateless - return traffic must be explicitly allowed. One NACL per subnet. New subnets get the Default NACL automatically.

Default NACL allows all traffic in and out. Custom NACLs deny all traffic by default - start from zero and add what you need.

NACL rules have numbers (1 to 32766). Lower number = higher priority. First match wins, rest are ignored. Always ends with an implicit DENY all.

    Rule #100 -> ALLOW 10.0.0.10/32  <- matches first, allowed
    Rule #200 -> DENY  10.0.0.10/32  <- never reached
    
    AWS recommends increments of 100 (100, 200, 300) so you can insert rules later.

How traffic flows through both layers (incoming request):

    Incoming request from internet
        |
    NACL Inbound Check (stateless - checks rule)
        |
    SG Inbound Check (stateful - checks rule)
        |
    EC2 processes request
        |
    SG Outbound (stateful - auto-allowed, no rule needed)
        |
    NACL Outbound Check (stateless - must explicitly allow)
        |
    Response sent back

**Ephemeral Ports - why they matter with NACLs:**

When a client connects to a server, two ports are in play:

* Server port - fixed and well-known (HTTPS is always 443)
* Client (ephemeral) port - a random high port your OS picks to receive the reply (range: 1024-65535 for Linux, 49152-65535 for Windows)

NACL is stateless - it does not know the reply on port 52417 is related to the request you sent on port 443. It just sees unknown traffic on port 52417 and blocks it unless you have a rule.

Fix: add an NACL rule to allow the full ephemeral range (1024-65535) in both inbound and outbound.

    Without ephemeral port rule:
    You send request -> port 443 -> ALLOWED
    Reply comes back -> port 52417 -> BLOCKED (NACL has no rule for this)
    
    With ephemeral port rule (allow 1024-65535):
    You send request -> port 443 -> ALLOWED
    Reply comes back -> port 52417 -> ALLOWED (falls in allowed range)

For multiple subnets communicating (e.g. Web-A and Web-B both needing DB access), you must write a separate NACL rule per subnet CIDR - NACL cannot target Security Groups, only IP ranges.

Full comparison:

| Feature | Security Group | NACL |
| :--- | :--- | :--- |
| Level | Instance | Subnet |
| Rule types | Allow only | Allow and Deny |
| Stateful/Stateless | Stateful | Stateless |
| Return traffic | Auto-allowed | Must explicitly allow |
| Rule evaluation | All rules evaluated together | In order, first match wins |
| Block a specific IP | No | Yes |
| Ephemeral ports needed | No | Yes |

> 📌 **Remember:** Use NACL when you need to block a specific IP - Security Groups have no deny rules. Use Security Groups for everything else.

### VPC Peering

**VPC Peering** connects two VPCs privately using AWS's network so they behave as if they are on the same network.

* VPCs must NOT have overlapping CIDRs
* Peering is NOT transitive - if VPC-A peers with VPC-B and VPC-B peers with VPC-C, VPC-A cannot reach VPC-C through VPC-B. You must create a direct peering between A and C.
* Route tables in each VPC must be updated to enable communication

Works across different AWS accounts and different regions. You can also reference a Security Group in a peered VPC (same region only).

### VPC Endpoints

Without endpoints, private EC2 instances reaching an AWS service like S3 go through NAT Gateway then the public internet. VPC Endpoints give a direct private path that never leaves AWS.

    Without Endpoint: Private EC2 -> NAT Gateway -> Internet -> S3 (costs money, less secure)
    With Endpoint:    Private EC2 -> VPC Endpoint -> S3 (free or cheap, private)

**Gateway Endpoint (free):**

* Works for S3 and DynamoDB only
* Works by adding a route in your Route Table - AWS adds it automatically
* No Security Group needed
* Only works from within the same VPC

**Interface Endpoint (paid):**

* Works for most other AWS services (SNS, SQS, API Gateway, CloudWatch, etc.)
* Creates a private IP (ENI) inside your subnet - the service appears to be inside your VPC
* Requires a Security Group
* Works from on-premises (via VPN or Direct Connect) and from other VPCs

| | Gateway Endpoint | Interface Endpoint |
| :--- | :--- | :--- |
| Services | S3 and DynamoDB only | Most other AWS services |
| Cost | Free | Per hour + data transfer |
| How it works | Route table entry | Private IP (ENI) in subnet |
| Security Group | Not required | Required |
| On-premises access | No | Yes |

> 📌 **Remember:** For S3 or DynamoDB from the same VPC, always use Gateway Endpoint - it is free. If you need on-premises or cross-VPC access to S3, use Interface Endpoint.

If an endpoint is not working: check the Route Table (Gateway Endpoint) or DNS settings (Interface Endpoint).

### VPC Flow Logs

**VPC Flow Logs** record information about every network request in your VPC. It does not affect traffic - it only records it.

Can be enabled at three levels: VPC (entire network), Subnet, or ENI (individual instance).

Logs go to: S3 (long-term storage), CloudWatch Logs (alerts), or Kinesis Data Firehose (streaming).

Also captures traffic from AWS managed services: ELB, RDS, NAT Gateway, ElastiCache, Redshift, WorkSpaces, Transit Gateway.

Key log fields:

| Field | What it tells you |
| :--- | :--- |
| srcaddr | Source IP |
| dstaddr | Destination IP |
| srcport / dstport | Source and destination ports |
| action | ACCEPT or REJECT - most important field |

Troubleshooting using the action field:

    Incoming request troubleshooting:
    Inbound REJECT               -> NACL or SG blocked it before EC2
    Inbound ACCEPT + Outbound REJECT -> request came in, NACL blocked the reply (stateless)
    
    Outgoing request troubleshooting:
    Outbound REJECT              -> NACL or SG blocked it from leaving
    Outbound ACCEPT + Inbound REJECT -> request went out, NACL blocked the reply (ephemeral port missing)

Three common architectures with Flow Logs:

    SSH/RDP brute force detection:
    Flow Logs -> CloudWatch Logs -> Metric Filter (port 22 or 3389) -> Alarm -> SNS
    
    Top talkers (who is sending most traffic):
    Flow Logs -> CloudWatch Logs -> Contributor Insights -> Top 10 IPs
    
    Big data analysis:
    Flow Logs -> S3 -> Athena (SQL queries) -> QuickSight (dashboards)

VPC Flow Logs requires an IAM Service Role with permissions: `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`.

### Site-to-Site VPN

Site-to-Site VPN creates an encrypted connection between your on-premise office and your AWS VPC over the public internet. Traffic is fully encrypted but still travels over the public internet.

Two components:

* **VGW (Virtual Private Gateway)** - the AWS side. Created and attached to your VPC. This is the entry and exit point on the AWS side.
* **CGW (Customer Gateway)** - represents your office in AWS. Points to your office's public IP (or the NAT device's public IP if your office is behind NAT).

Setup:

    1. Create VGW -> attach to VPC
    2. Create CGW -> enter office public IP
    3. Create VPN Connection -> link VGW and CGW -> download config for your router
    4. Enable Route Propagation on the VPC route table -> AWS learns your office routes automatically
    5. Update Security Groups to allow traffic from office IP range

> 📌 **Remember:** Route Propagation is the step most people forget. Without it, return traffic from AWS to your office has no route and is dropped.

**VPN CloudHub - connecting multiple offices:**

Connect multiple branch offices to one VGW. Offices can also communicate with each other through AWS.

    Branch A (CGW-A) ---+
    Branch B (CGW-B) ---+--> VGW (Hub) <--> VPC
    Branch C (CGW-C) ---+
    
    Branch A can talk to Branch B via VGW - no direct link needed.

Low-cost hub-and-spoke model. All traffic goes over encrypted internet tunnels. Scalable - add a new office by creating one more VPN connection to the same VGW.

### Direct Connect

**Direct Connect (DX)** is a dedicated physical connection from your office or data center directly to AWS - bypassing the public internet entirely.

Use cases: large daily data transfers (TBs), real-time latency-sensitive apps (trading platforms, live streaming), hybrid cloud with consistent bandwidth, compliance requirements where data cannot touch the public internet.

    Your Office -> Customer Router -> DX Location (Equinix) -> AWS Router -> VGW -> VPC

Two connection types:

| | Dedicated | Hosted |
| :--- | :--- | :--- |
| Port | Physical port only for you | Shared via AWS Partner |
| Speeds | 1, 10, or 100 Gbps | 50 Mbps to 10 Gbps |
| Setup time | 1+ month | Days to weeks |
| Cost | Higher | Lower, more flexible |

**Virtual Interfaces (VIFs)** - one physical cable carries two types of traffic using VLANs:

* **Private VIF** - connects to your VPC (EC2, RDS, private subnets)
* **Public VIF** - accesses AWS public services (S3, DynamoDB) still through your private connection, not the internet

**Direct Connect Gateway** - when you have VPCs in multiple AWS regions and want one Direct Connect to reach all of them:

    Your Office -> Direct Connect -> DX Gateway (Hub)
                                        |
                              +---------+---------+
                              |         |         |
                           VPC-A      VPC-B     VPC-C
                          us-east-1  us-west-2  eu-west-1

VPC CIDRs must not overlap for this to work.

**Encryption:** Direct Connect is NOT encrypted by default. Traffic is private but unencrypted. Add an IPsec VPN on top for encryption when handling financial, healthcare, or government data.

**Resiliency:**

* High Resiliency - one connection through two different DX Locations
* Maximum Resiliency - multiple connections through multiple DX Locations, each on separate physical devices

**Direct Connect as primary + Site-to-Site VPN as backup:**

    Normal: Office -> Direct Connect (primary) -> VPC
    Failover: Office -> Site-to-Site VPN (backup, over internet) -> VPC
    
    VPN activates automatically if Direct Connect goes down.

Site-to-Site VPN vs Direct Connect:

| | Site-to-Site VPN | Direct Connect |
| :--- | :--- | :--- |
| Path | Public internet (encrypted) | Dedicated private line |
| Speed | Up to ~1.25 Gbps | Up to 100 Gbps |
| Cost | Low | Higher |
| Setup time | Hours | Weeks to months |
| Best for | Quick setup, smaller workloads | High throughput, latency-sensitive |

### Transit Gateway

**Transit Gateway (TGW)** is a central hub that connects VPCs, VPN connections, and Direct Connect in one place. Without it, connecting many VPCs requires individual peering connections for each pair.

    Without TGW:                    With TGW:
    A -- B -- C                     VPC-A --+
    |    |    |                     VPC-B --+-> Transit Gateway
    D -- E -- F                     VPC-C --+
    (separate peering per pair)     VPN ----+
                                    DX -----+

Key features:

* Regional resource - can peer with TGWs in other regions
* Share across accounts using RAM (Resource Access Manager)
* Route Tables inside TGW control which VPCs can talk to each other
* Supports IP Multicast - the only AWS service that does

**ECMP (Equal-Cost Multi-Path):** Run multiple VPN connections in parallel and combine their bandwidth. Each VPN connection has 2 tunnels.

    1x VPN to VGW: 1.25 Gbps
    1x VPN to TGW (ECMP): 2.5 Gbps (2 tunnels)
    2x VPN to TGW (ECMP): 5.0 Gbps (4 tunnels)
    3x VPN to TGW (ECMP): 7.5 Gbps (6 tunnels)

**Sharing Direct Connect across accounts:**

    Account-A VPCs --+
    Account-B VPCs --+--> Transit Gateway (shared via RAM) -> DX Gateway -> Direct Connect -> Office
    Account-C VPCs --+
    
    One physical connection, all accounts access the corporate office through it.

### Traffic Mirroring, IPv6, Egress-Only IGW

**VPC Traffic Mirroring** copies network traffic from ENIs and sends the copy to a security appliance for inspection. Original traffic is NOT affected.

* Source: ENIs you want to capture traffic from
* Target: ENI or Network Load Balancer (distributes to multiple inspection appliances)
* Source and Target can be in the same VPC or different VPCs via VPC Peering
* Use cases: content inspection, threat monitoring, network troubleshooting

**IPv6 in VPC:**

All IPv6 addresses in AWS are public (no private IPv6 range). When you enable IPv6 on a VPC, it operates in dual-stack mode - both IPv4 and IPv6 work simultaneously. EC2 gets a private IPv4 and a public IPv6.

IPv4 cannot be disabled in a VPC - it is always on.

If you cannot launch a new EC2 instance in a subnet, the problem is IPv4 exhaustion (not IPv6 - IPv6 never runs out). Fix: add a new IPv4 CIDR to the subnet.

**Egress-Only Internet Gateway:**

The IPv6 equivalent of a NAT Gateway. All IPv6 addresses are publicly routable by default, meaning anyone on the internet could connect to your EC2. The Egress-Only IGW prevents inbound connections while allowing outbound.

    EC2 -> Egress-Only IGW -> Internet (allowed)
    Internet -> Egress-Only IGW -> EC2 (blocked)

Update your route table to use it: destination `::/0` -> Egress-Only Internet Gateway.

| | NAT Gateway | Egress-Only IGW |
| :--- | :--- | :--- |
| IP version | IPv4 | IPv6 |
| Outbound traffic | Allowed | Allowed |
| Inbound traffic | Blocked | Blocked |

### AWS Network Firewall

**AWS Network Firewall** protects your entire VPC with Layer 3 to Layer 7 inspection in any direction - VPC to internet, internet to VPC, Direct Connect/VPN traffic, and VPC to VPC.

Internally it uses the AWS Gateway Load Balancer to route traffic through inspection.

What it can filter:

* IP and port - block or allow 10,000s of specific IPs
* Protocol - block SMB protocol for outbound traffic
* Domain names - only allow outbound traffic to `*.mycorp.com` or approved software repos
* Patterns - general pattern matching using regex

Three actions per rule: Allow (let through), Drop (block silently), Alert (log but let through).

Active flow inspection - detects and blocks network threats using intrusion prevention (fully managed by AWS). Logs go to S3, CloudWatch Logs, or Kinesis Data Firehose. Managed centrally across accounts using AWS Firewall Manager.

AWS network protection tools compared:

| Tool | Level | Purpose |
| :--- | :--- | :--- |
| NACLs | Subnet | Simple allow/deny by IP range |
| Security Groups | Instance | Stateful allow rules per instance |
| AWS WAF | Application (Layer 7) | Protect web apps from malicious HTTP requests |
| AWS Shield | Edge | DDoS protection |
| Network Firewall | VPC | Advanced filtering, intrusion prevention, Layer 3-7 |
| Firewall Manager | Multi-account | Centrally manage all security rules across accounts |

### Networking Costs and Optimization

Traffic cost principles:

* Ingress into AWS is free
* Traffic within the same AZ using private IPs is free
* Cross-AZ traffic: $0.02/GB when using private IPs, more with public IPs
* Internet egress: $0.09/GB

S3 transfer pricing:

| Transfer | Cost |
| :--- | :--- |
| S3 Ingress | Free |
| S3 to Internet | $0.09/GB |
| S3 to CloudFront | $0.00/GB |
| CloudFront to Internet | $0.085/GB |
| S3 Cross-Region Replication | $0.02/GB |

NAT Gateway vs Gateway VPC Endpoint for S3 (same region):

    EC2 -> NAT Gateway -> S3 (same region):
        NAT Gateway: $0.045/hour + $0.045/GB processed + $0.00 S3 transfer
        Total: you pay for NAT Gateway charges
    
    EC2 -> VPC Gateway Endpoint -> S3 (same region):
        VPC Endpoint: Free + $0.01/GB data transfer inbound
        Total: significantly cheaper

For on-premise to AWS via Direct Connect: keep compute co-located in the same AWS region as your Direct Connect location to minimise egress cost. Use private IPs instead of public IPs everywhere possible - it is faster and cheaper.

### Hands-on Lab

This lab builds a VPC from scratch with public and private subnets, connects through a Bastion, adds a NAT Gateway, and tests VPC Endpoint access to S3.

1. Create a VPC with a custom CIDR:

```bash
## Create VPC with 10.0.0.0/16 - gives 65,536 IPs
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=DevOpsVPC}]' \
  --region ap-south-1

## Enable DNS hostnames so EC2 instances get DNS names
aws ec2 modify-vpc-attribute \
  --vpc-id vpc-12345678 \
  --enable-dns-hostnames
```

2. Create public and private subnets in two AZs:

```bash
## Public Subnet in AZ-A
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.1.0/24 \
  ## /24 = 256 total, 251 usable IPs
  --availability-zone ap-south-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PublicSubnetA}]'

## Private Subnet in AZ-A
aws ec2 create-subnet \
  --vpc-id vpc-12345678 \
  --cidr-block 10.0.10.0/24 \
  --availability-zone ap-south-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PrivateSubnetA}]'
```

3. Create and attach an Internet Gateway:

```bash
## Create IGW
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=DevOpsIGW}]'

## Attach to VPC - must be done separately
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-12345678 \
  --vpc-id vpc-12345678
```

4. Create route tables and add routes:

```bash
## Create Public Route Table
aws ec2 create-route-table \
  --vpc-id vpc-12345678 \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=PublicRT}]'

## Add internet route - 0.0.0.0/0 points to IGW
aws ec2 create-route \
  --route-table-id rtb-12345678 \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-12345678

## Associate public subnet with public route table
aws ec2 associate-route-table \
  --route-table-id rtb-12345678 \
  --subnet-id subnet-public-a
```

5. Create a NAT Gateway for private subnet internet access:

```bash
## Allocate an Elastic IP first - NAT Gateway needs a fixed public IP
aws ec2 allocate-address --domain vpc

## Create NAT Gateway in Public Subnet
aws ec2 create-nat-gateway \
  --subnet-id subnet-public-a \
  --allocation-id eipalloc-12345678 \
  ## --allocation-id is the Elastic IP ID from above
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=DevOpsNATGW}]'

## Add NAT Gateway route to Private Route Table
aws ec2 create-route \
  --route-table-id rtb-private \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-12345678
```

6. Create a VPC Gateway Endpoint for S3 (free, private path):

```bash
## Create S3 Gateway Endpoint - attach to private route table
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.ap-south-1.s3 \
  --route-table-ids rtb-private \
  ## AWS automatically adds a route to this route table
  --vpc-endpoint-type Gateway

## Test from private EC2 - should work without internet access
aws s3 ls --region ap-south-1
```

7. Enable VPC Flow Logs to CloudWatch:

```bash
## Create Flow Logs for the VPC and send to CloudWatch Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-12345678 \
  --traffic-type ALL \
  ## ALL captures both ACCEPT and REJECT
  --log-destination-type cloud-watch-logs \
  --log-group-name /vpc/flowlogs/devops \
  --deliver-logs-permission-arn arn:aws:iam::123456789012:role/FlowLogsRole
```

8. Cleanup:

```bash
## Delete NAT Gateway first (takes a few minutes)
aws ec2 delete-nat-gateway --nat-gateway-id nat-12345678

## Release Elastic IP
aws ec2 release-address --allocation-id eipalloc-12345678

## Delete VPC Endpoint
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-12345678

## Delete subnets, route tables, detach and delete IGW, then delete VPC
aws ec2 detach-internet-gateway --internet-gateway-id igw-12345678 --vpc-id vpc-12345678
aws ec2 delete-internet-gateway --internet-gateway-id igw-12345678
aws ec2 delete-vpc --vpc-id vpc-12345678
```

### Quick Reference and Common Mistakes

| Task | Command |
| :--- | :--- |
| List VPCs | `aws ec2 describe-vpcs` |
| List subnets | `aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-id` |
| List route tables | `aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-id` |
| List VPC Endpoints | `aws ec2 describe-vpc-endpoints` |
| List NAT Gateways | `aws ec2 describe-nat-gateways` |
| Enable Flow Logs | `aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-id --traffic-type ALL` |
| List Direct Connect connections | `aws directconnect describe-connections` |
| List Transit Gateways | `aws ec2 describe-transit-gateways` |

Forgetting to update the Route Table after creating or attaching an IGW is the number one reason public subnets have no internet access. The IGW is the door, the Route Table entry is the sign that tells traffic which door to use. Both must exist. Creating the IGW and attaching it to the VPC changes nothing on its own.

Using a Security Group to block a specific IP address does not work - Security Groups are allow-only, they have no deny rules. If you need to block a specific IP (e.g. a known malicious source attacking your Razorpay payment API), use a NACL. Add a deny rule with a lower number than any allow rule so it matches first.

Creating only one NAT Gateway for a multi-AZ VPC breaks private subnet connectivity if that AZ goes down. NAT Gateway is highly available within its own AZ only. If you have private subnets in AZ-A and AZ-B, create one NAT Gateway in each. Route AZ-A private subnets to NAT-A and AZ-B private subnets to NAT-B. The extra cost is worth the fault tolerance.

Using NAT Gateway to reach S3 from EC2 in the same region costs money that should not be spent. NAT Gateway charges $0.045 per GB processed. A VPC Gateway Endpoint for S3 is completely free for same-region access. Every GB going to S3 through NAT Gateway is wasted cost. Create a Gateway Endpoint, add the route, and the traffic goes directly.

Forgetting to enable Route Propagation on the VPC Route Table after setting up Site-to-Site VPN means VPN tunnels establish successfully but traffic does not flow. Route Propagation tells the VPC route table to automatically learn your on-premise routes from the VGW. Without it, AWS has no route back to your office network and silently drops all return traffic.

Assuming Direct Connect is encrypted is a compliance mistake. Direct Connect provides a private, dedicated path - but no encryption. Traffic on Direct Connect is private (no one else on the wire) but readable in plaintext. For financial data, healthcare records, or anything requiring encryption in transit, add an IPsec VPN on top of Direct Connect. This gives you both the bandwidth and latency of Direct Connect plus encryption.

## AWS Disaster Recovery and Migrations

### Overview and What You Will Learn

* What a disaster is in AWS terms and why RPO and RTO are the two numbers that define your entire DR strategy
* The four DR strategies - Backup and Restore, Pilot Light, Warm Standby, Multi Site - and exactly when each one makes sense
* AWS Elastic Disaster Recovery (DRS) - how continuous block-level replication works, why there are two areas (Staging and Production), and the full failover and failback flow
* AWS Database Migration Service (DMS) - homogeneous vs heterogeneous migrations, CDC for live sync, Schema Conversion Tool, Multi-AZ deployment, and full source and target list
* Aurora MySQL and PostgreSQL migration paths - Snapshot, Read Replica, Percona XtraBackup, mysqldump, and when to use DMS instead
* On-premise strategy tools - VM Import/Export, Application Discovery Service, MGN, and how they each solve a different part of the migration problem
* AWS Backup - centralised backup across all services, Backup Plans, Vault Lock, and WORM protection
* Transferring large amounts of data into AWS - Internet, Direct Connect, Snowball compared by time and use case
* VMware Cloud on AWS - what it solves and who it is for

### Why This Matters

When a production database crashes at 2 AM or a ransomware attack encrypts your entire on-premise data center, the difference between 5 minutes of downtime and 5 days of downtime is whether you designed your DR architecture before the disaster - not during it. RPO and RTO are not just theoretical metrics - they are commitments you make to your business, and every architecture decision (which DR strategy, which replication method, which backup frequency) is a direct trade-off between cost and how well you can keep those commitments. Migrations are equally critical - a poorly planned database migration that causes 8 hours of downtime costs far more than the migration itself. DMS, MGN, and the Aurora migration paths exist precisely to eliminate that downtime.

### Core Concepts - RPO, RTO, and What a Disaster Actually Is

Any event that negatively impacts business continuity or finances qualifies as a disaster - it does not have to be an earthquake or a fire. A developer accidentally deleting a production RDS table counts. A misconfigured security group exposing a database to the internet counts. A region-level AWS outage counts.

Before picking any DR strategy, two numbers must be defined:

**RPO (Recovery Point Objective)** is how much data loss is acceptable. It is not about downtime - it is about data.

    Example:
    2:00 PM  ->  last snapshot taken
    7:00 PM  ->  disaster hits
    7:05 PM  ->  you begin restoring from the 2 PM snapshot
    
    5 hours of data is gone forever.
    Your RPO = 5 hours.

**RTO (Recovery Time Objective)** is how much downtime is acceptable. It is not about data loss - it is about how fast your system is back up and serving users.

    Example:
    7:00 PM  ->  disaster hits, system goes down
    10:00 PM ->  system is restored and live again
    
    3 hours of users getting errors.
    Your RTO = 3 hours.

> 📌 **Remember:** Lower RPO means less data loss. Lower RTO means less downtime. Both require more money, more infrastructure, and more complexity to achieve. You are always trading cost against recovery speed.

DR works across three environments:

* On-premise to On-premise - traditional DR, very expensive, entirely your own hardware
* On-premise to AWS Cloud - hybrid, on-premise is primary, AWS is the recovery site
* AWS Region A to AWS Region B - fully cloud, one region is primary, another is the DR site

### DR Strategy 1 - Backup and Restore

This is the cheapest and simplest strategy - and it has the highest RPO and RTO of all four options. You are not running anything in AWS during normal times. You are just storing backups there.

How data gets into AWS:

* On-premise servers push data to AWS via **Storage Gateway** or ship physical devices via **Snowball**
* Data lands in **S3**, and a lifecycle policy automatically moves older data to **Glacier** to save cost
* AWS-native resources (EBS volumes, RDS databases, Redshift clusters) take scheduled snapshots automatically and store them in S3

On disaster:

* Restore EC2 instances from AMIs stored in S3
* Restore databases from RDS snapshots
* Everything rebuilt from scratch - this is why RTO is measured in hours

    Normal time:
    On-premise servers -> Storage Gateway/Snowball -> S3 -> Glacier (lifecycle)
    EC2, RDS, Redshift -> scheduled snapshots -> S3
    
    On disaster:
    S3 snapshots -> restore to EC2 (via AMI) and RDS
    Time to recovery: hours

> 🔴 **Common Mistake:** Teams set snapshot frequency to once per day because it is the default, then discover their RPO is actually 24 hours - meaning they can lose an entire day of transactions. Set backup frequency based on your actual RPO requirement, not the default.

### DR Strategy 2 - Pilot Light

Pilot Light is faster than Backup and Restore because the most critical and hardest-to-restore component - the database - is always running in AWS and always in sync. Only the application server is stopped.

The logic behind this split is simple: databases are slow to restore because they hold all your data and must be fully recovered before anything works. Application servers are fast to start because they are stateless - they just need to connect to a database that already exists.

    Normal time:
    On-premise:
        Primary DB    -> running, accepting all writes from users
        App Server    -> running, serving all traffic
        Route 53      -> pointing to on-premise
    
    AWS:
        RDS Secondary -> running silently, continuously syncing from Primary DB
        EC2           -> STOPPED (configured and ready, but not running)
    
    On disaster (on-premise goes down):
        RDS Secondary -> already has all data, promoted to Primary
        EC2           -> started (takes minutes, not hours)
        Route 53      -> updated to point to AWS EC2
        EC2 connects to RDS -> app is live

> 📌 **Remember:** In Pilot Light, the DB is always running (most critical). The EC2 is stopped (cheapest to keep off). Backup and Restore restores everything from scratch. Pilot Light already has the DB live - so recovery is measured in minutes instead of hours.

### DR Strategy 3 - Warm Standby

Warm Standby goes one step further - the entire stack is running in AWS, not just the database. But it runs at minimum size, not production scale. This reduces RTO significantly because nothing needs to be started - only scaled up.

    Normal time:
    On-premise:
        Primary DB    -> running, receiving all writes
        App Server    -> running, serving all traffic
        Route 53      -> pointing to on-premise
    
    AWS:
        ELB + EC2 Auto Scaling (minimum size, e.g. 1 small instance)
        RDS Secondary -> running, continuously syncing from Primary DB
        Route 53      -> pointing to on-premise (AWS stack is idle)
    
    On disaster:
        Route 53 fails over to AWS
        EC2 Auto Scaling scales up to production instance count and size
        ELB distributes load across scaled-up EC2 instances
        RDS Secondary already has all data -> takes over as Primary
        Recovery time: minutes (scale up, not start up)

The key distinction between Pilot Light and Warm Standby:

* Pilot Light: DB running, EC2 stopped. EC2 must start (minutes).
* Warm Standby: DB running, EC2 running at minimum size. EC2 just scales up (faster).

### DR Strategy 4 - Multi Site and Hot Site

Multi Site (also called Hot Site) is the most expensive and fastest DR strategy. Both on-premise and AWS are running at full production scale simultaneously. Route 53 actively sends real user traffic to both at the same time.

    Normal time (both active):
    On-premise:                         AWS:
        App Server (production)             EC2 Auto Scaling (production scale)
        Primary DB                          RDS Secondary (running, syncing)
        |                                   |
        +-- Route 53 (active-active) -------+
        Both environments serve real traffic simultaneously
    
    On disaster:
        Route 53 detects on-premise failure
        All traffic shifts to AWS instantly
        AWS is already at production scale -> zero scale-up needed
        RTO: seconds to minutes

> 📌 **Remember:** Multi Site = both environments are live and serving traffic simultaneously. You are paying for two full production environments. The speed of recovery (seconds) comes from the fact that the AWS side was already doing real work - not waiting to be activated.

All AWS Multi Region follows the same pattern but without on-premise:

    AWS Region 1 (primary):             AWS Region 2 (secondary):
        EC2 Auto Scaling (production)       EC2 Auto Scaling (production)
        Aurora Global (primary)             Aurora Global (secondary replica)
        |                                   |
        +-- Route 53 (active-active) -------+

Aurora Global handles cross-region replication automatically with sub-second lag.

### DR Strategy Comparison

| Strategy | RPO | RTO | Cost | What runs in AWS during normal time |
| :--- | :--- | :--- | :--- | :--- |
| Backup and Restore | Hours to Days | Hours | $ | Nothing - only stored backups |
| Pilot Light | Minutes to Hours | Minutes to Hours | $$ | DB only (RDS running, EC2 stopped) |
| Warm Standby | Minutes | Minutes | $$$ | Full stack at minimum size |
| Multi Site | Seconds | Seconds to Minutes | $$$$ | Full stack at production scale |

### AWS Elastic Disaster Recovery (DRS)

Previously called CloudEndure Disaster Recovery - AWS acquired CloudEndure and rebranded it as DRS.

DRS continuously replicates your physical, virtual, or cloud-based servers into AWS so you can recover in minutes when disaster hits. It uses block-level replication - every single change is replicated in seconds, not hourly snapshots.

Why two areas - Staging and Production:

You do not want to pay for full production EC2 instances 24 hours a day just waiting for a disaster that may never come. So DRS splits into two areas that serve completely different purposes:

    Staging area (always running, low cost):
        - Small EC2 + EBS instances
        - Only job: receive and store continuous replication from on-premise
        - Not serving any users, not running your app
        - Like a spare tyre in your car boot - always there, always updated, costs little
    
    Production area (only exists when disaster hits):
        - Full-sized Target EC2 + EBS spun up from Staging data
        - Your actual app runs here and serves users
        - Created on failover, shut down after failback
        - Like the spare tyre going on the wheel - now doing the real job

Full DRS flow:

    Normal time:
    1. Install AWS Replication Agent on on-premise servers
    2. Agent replicates continuously (block-level, seconds lag) -> AWS Staging
    3. Staging holds a live, up-to-date copy of your servers at minimal cost
    
    Disaster hits (failover):
    4. Trigger failover -> DRS spins up full Production EC2 + EBS from Staging data
    5. Minutes to recovery (data was already there, nothing to restore)
    6. Route 53 points to AWS Production -> users hit AWS, notice nothing
    
    On-premise fixed (failback):
    7. DRS replicates Production data back to on-premise in the background
    8. Once on-premise is ready, trigger failback
    9. Traffic switches back to on-premise
    10. AWS Production shuts down, back to Staging only

> 💡 **Tip:** DRS vs MGN: DRS is for unexpected disasters where you recover temporarily and go back. MGN is for planned permanent migration where on-premise is shut down forever after cutover. Same replication technology, completely different end goal.

| | DRS | MGN |
| :--- | :--- | :--- |
| Purpose | Unexpected disaster recovery | Planned permanent migration |
| After complete | Failback to on-premise | On-premise shut down forever |
| On-premise after | Returns to normal | Decommissioned |

### AWS Database Migration Service (DMS)

DMS migrates databases to AWS quickly and securely - and the source database stays available and running throughout the migration. No downtime for your users. It is resilient and self-healing - if the migration fails midway, it recovers automatically.

You must create an EC2 instance to run DMS - it sits between Source DB and Target DB and does all the migration work. DMS does not run serverless.

Two types of migration:

**Homogeneous migration** - same DB engine, just changing location:
* Oracle -> Oracle
* PostgreSQL -> RDS PostgreSQL
* MySQL -> RDS MySQL
* No schema conversion needed - just migrate the data

**Heterogeneous migration** - different DB engines:
* Microsoft SQL Server -> Aurora
* Oracle -> MySQL
* DB structures differ, so AWS Schema Conversion Tool (SCT) must run first to convert the schema, then DMS migrates the data

AWS Schema Conversion Tool converts schema from one engine to another:
* OLTP example: SQL Server or Oracle -> MySQL, PostgreSQL, Aurora
* OLAP example: Teradata or Oracle -> Amazon Redshift

> 📌 **Remember:** You do NOT need SCT if migrating the same engine. On-premise PostgreSQL to RDS PostgreSQL is still PostgreSQL - the schema stays identical. SCT is only needed when the engine type itself changes.

CDC - Continuous Data Capture:

DMS uses CDC to continuously capture and replicate every new change from Source DB to Target DB while migration is in progress. This means no data is lost even if your source DB is taking thousands of writes per second during the migration.

    Oracle DB (source) -> DMS Replication Instance (EC2) -> MySQL DB (target)
    During migration:
        Initial bulk load: DMS copies all existing data
        Ongoing: CDC captures every INSERT, UPDATE, DELETE on source
                 and applies them to target in real time
        Result: Target stays in sync with source throughout

DMS Sources - where you migrate FROM:

* On-premise and EC2 databases: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2
* Azure SQL Database
* Amazon RDS (all engines including Aurora)
* Amazon S3, Amazon DocumentDB

DMS Targets - where you migrate TO:

* On-premise and EC2 databases: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, SAP
* Amazon RDS, Redshift, DynamoDB, S3
* OpenSearch Service, Kinesis Data Streams, Apache Kafka
* DocumentDB, Amazon Neptune, Redis, Babelfish

DMS Multi-AZ Deployment:

When Multi-AZ is enabled, DMS automatically creates a standby replica of the DMS Replication Instance in a different Availability Zone and keeps it synchronously in sync.

    Normal time:
    AZ-A: DMS Replication Instance -> actively migrating data
    AZ-B: DMS Standby Replica     -> synchronously replicating, just waiting
    
    If AZ-A fails:
    AZ-B standby takes over automatically
    Migration continues without interruption

Benefits: Data redundancy, eliminates I/O freezes, minimises latency spikes.

### Aurora MySQL and PostgreSQL Migration Paths

When your source is RDS MySQL or RDS PostgreSQL, two paths exist that do not require DMS:

**RDS MySQL or PostgreSQL -> Aurora (same engine family):**

Option 1 - Snapshot (simplest, one-time move):

* Take a DB snapshot from RDS MySQL/PostgreSQL -> restore it directly as Aurora MySQL/PostgreSQL DB
* Best when you are fine with a brief cutover window and a one-time copy

Option 2 - Read Replica (slower, minimal data loss):

* Create an Aurora Read Replica from your RDS instance -> it starts syncing
* Wait until replication lag = 0 (Aurora fully caught up with source RDS)
* Promote Aurora as its own independent DB cluster
* More expensive and takes longer, but data stays in sync throughout

When your source is External MySQL (on-premise or outside AWS):

**Option 1 - Percona XtraBackup via S3 (faster, recommended for large DBs):**

* Run Percona XtraBackup tool on your server to create a physical backup file
* Upload backup file to S3 -> import directly into Aurora MySQL
* Physical backup is faster because S3 transfer is fast and the backup is compact
* Use for: on-prem to Aurora, on-prem to RDS, large production DB clones, DR scenarios

**Option 2 - mysqldump (slower, simpler, for small DBs):**

* Use mysqldump to export data directly into Aurora MySQL
* Logical export - slower than physical backup for large databases
* Use for: small databases, specific table exports, schema-only backups

When your source is External PostgreSQL (on-premise or outside AWS):

* Create a PostgreSQL backup -> upload to S3 -> import into Aurora PostgreSQL using the **aws_s3 Aurora extension**
* Or use DMS directly if both databases are live and you need continuous sync

> 📌 **Remember:** Use DMS when both source and target DBs are live simultaneously and you need continuous sync until you are ready to cut over. Use Snapshot, Read Replica, Percona, or mysqldump when you are comfortable with a one-time migration and a cutover window.

Quick decision guide:

| Scenario | Best option |
| :--- | :--- |
| Both source and target are live simultaneously | DMS with CDC |
| RDS MySQL -> Aurora, fast one-time move | Snapshot restore |
| RDS MySQL -> Aurora, stay in sync during migration | Read Replica -> promote |
| External MySQL -> Aurora, large database | Percona XtraBackup via S3 |
| External MySQL -> Aurora, small or simple database | mysqldump |
| RDS PostgreSQL -> Aurora, fast one-time move | Snapshot restore |
| RDS PostgreSQL -> Aurora, stay in sync during migration | Read Replica -> promote |
| External PostgreSQL -> Aurora | Backup -> S3 -> aws_s3 import |

### On-Premise Strategy with AWS

This covers the tools available when your company has servers, VMs, and databases running on-premise and wants to gradually move to AWS, connect to AWS, or use AWS as a backup site.

**Amazon Linux 2 AMI as a VM:**

You can download the Amazon Linux 2 AMI as a `.iso` file and run it locally on your own machine using VMware, KVM, VirtualBox, or Microsoft Hyper-V. Useful for testing and developing in an Amazon Linux environment without needing AWS access.

**VM Import and Export:**

If your company has a Windows Server VM running on-premise with 10 years of applications, configurations, and data - VM Import moves that entire VM into AWS as an EC2 instance. Nothing needs to be rebuilt or reinstalled.

How it works:

1. Export your existing VM as an OVA, VMDK, or VHD file from your company server
2. Upload the file to S3
3. Run the VM Import command -> AWS converts it into a running EC2 instance
4. Same VM, same OS, same apps, now running on AWS

VM Export works in reverse - convert a running EC2 instance back into a VM file and run it on your on-premise server.

**AWS Application Discovery Service:**

Before migrating, you need to know exactly what you have. This service scans your on-premise data center and collects everything needed to plan the migration properly.

Two discovery modes:

    Agentless Discovery (AWS Agentless Discovery Connector):
    - No software installed on each server
    - Collects VM inventory, CPU, memory, disk usage
    - Good for a quick high-level overview
    
    Agent-based Discovery (AWS Application Discovery Agent):
    - Install a small agent on each server
    - Collects deeper data: running processes, network connections between servers
    - Good when you need to understand which servers depend on each other before migrating

All collected data is viewed and tracked in **AWS Migration Hub**.

**AWS MGN - Application Migration Service:**

MGN does lift-and-shift (rehost) migration - it takes your entire server exactly as it is and moves it to run natively on AWS. No rebuilding, no reinstalling, no code changes. Previously called CloudEndure Migration.

Works for physical servers, virtual machines, and cloud servers from any provider.

    Normal time:
    Install AWS Replication Agent on on-premise server
    Agent continuously replicates everything to AWS Staging (low-cost EC2 + EBS)
    
    When ready to cut over:
    Trigger cutover -> AWS spins up full Target EC2 + EBS in Production
    Switch traffic to AWS, shut down on-premise server permanently

> 💡 **Tip:** MGN is a permanent one-way move. DRS is a temporary safety net. The replication technology is identical - the difference is what happens after the failover.

On-premise strategy tools compared:

| Service | What it migrates | Direction |
| :--- | :--- | :--- |
| VM Import/Export | Entire VMs | On-premise <-> EC2 |
| Application Discovery Service | Nothing (scans only) | On-premise planning |
| DMS | Databases only | Any direction |
| MGN | Full servers (OS + apps + data) | On-premise -> AWS permanently |

### AWS Backup and Backup Vault Lock

Before AWS Backup, you configured backups inside each service separately - RDS had its own backup settings, EBS had snapshots, DynamoDB had its own configuration. No central visibility, no central policy.

AWS Backup centralises all of this - one managed service to automate and manage backups across every supported AWS service, with no custom scripts and no manual processes.

Supported services:

* Amazon EC2 / Amazon EBS
* Amazon S3
* Amazon RDS (all DB engines) / Aurora / DynamoDB
* Amazon DocumentDB / Neptune
* Amazon EFS / FSx (Lustre and Windows File Server)
* AWS Storage Gateway (Volume Gateway)

Backup Plans - what you configure:

| Setting | Options available |
| :--- | :--- |
| Backup frequency | Every 12 hours, daily, weekly, monthly, or cron expression |
| Backup window | Time of day to run the backup |
| Transition to Cold Storage | Never, Days, Weeks, Months, Years |
| Retention period | Days, Weeks, Months, Years, or Always |

Tag-based backup policies: assign a tag and value to any resource (for example `backup: daily`) and AWS Backup automatically includes that resource in the matching plan - no need to manually add each resource.

Additional features:

* PITR (Point in Time Recovery) - restore to any specific moment for supported services
* Cross-region backups - store backups in a different AWS region for DR purposes
* Cross-account backups - store backups in a completely separate AWS account for extra safety

**AWS Backup Vault Lock:**

A backup that can be deleted is not a real backup. Ransomware attackers often target backup systems first precisely because deleting backups forces companies to pay. Backup Vault Lock closes this gap.

What it enforces:

* **WORM (Write Once Read Many)** state on all backups in your Backup Vault
* Once a backup is written, it cannot be deleted or modified by anyone
* Even the root user cannot delete backups when Vault Lock is enabled

> ⚠️ **Security:** Backup Vault Lock is one of the very few AWS controls that even the root user cannot override. Once enabled, plan your retention policies carefully before turning it on - you cannot shorten or change them after.

Think of it as a safe where you can put things in but nobody - including the owner - can take anything out until the retention period expires naturally.

### Transferring Large Amounts of Data into AWS

Real scenario: transfer 200 TB of data from on-premise into AWS. You have a 100 Mbps internet connection.

**Option 1 - Internet or Site-to-Site VPN:**

    200 TB at 100 Mbps:
    200 * 1000 (GB) * 1000 (MB) * 8 (Mb) / 100 Mbps = 16,000,000 seconds = 185 days
    
    Result: 185 days -> not viable for large one-time transfers

Immediate to set up. Fine for small ongoing sync. Completely wrong for bulk transfer of TBs.

**Option 2 - Direct Connect (1 Gbps):**

    200 TB at 1 Gbps:
    200 * 1000 (GB) * 1000 (MB) * 8 (Mb) / 1 Gbps = 1,600,000 seconds = 18.5 days
    
    But Direct Connect takes over a month just to set up the physical connection.
    Result: faster than internet, but setup delay makes it wrong for urgent one-time moves

**Option 3 - Snowball:**

* AWS ships you a physical Snowball device
* You load your data onto it locally at full disk speed - no network bottleneck
* Ship the device back to AWS -> data is ingested into S3
* End-to-end: about 1 week
* Can be combined with DMS for database migrations specifically

    Result: 1 week total -> correct choice for large one-time data transfer

For ongoing replication after the initial transfer is complete, use Site-to-Site VPN or Direct Connect combined with DMS or DataSync. Snowball is only for the initial bulk load.

Quick decision:

| Scenario | Best option |
| :--- | :--- |
| One-time large transfer (TBs) | Snowball |
| Ongoing replication or continuous sync | Site-to-Site VPN or Direct Connect + DMS/DataSync |
| Small data, need it quickly | Internet / Site-to-Site VPN |
| Large data, can wait for connection setup | Direct Connect |

### VMware Cloud on AWS

Many companies run their on-premise data centers using VMware vSphere. They have years of investment in VMware tools, processes, and staff expertise - they do not want to abandon that.

They want to grow into AWS - more compute, more storage, access to AWS services - but if they migrate normally, they lose their VMware environment and have to rebuild everything from scratch.

VMware Cloud on AWS solves this: run VMware software directly on AWS hardware. Same VMware tools your team already knows, but the physical servers are in AWS data centers.

    Your office:                         AWS Cloud:
    On-premise vCenter                   VMware Cloud on AWS
    (manages your VMs)                   VMware vSphere, vSAN, NSX
         |                               Amazon EC2, S3, RDS
         +---- same VMware tools --------+  Direct Connect, Amazon FSx
                same management            Amazon Redshift

Use cases:

* Migrate VMware workloads to AWS - move vSphere VMs to AWS without changing VM configurations, OS, or tooling
* Hybrid cloud - run workloads simultaneously across on-premise and AWS using identical VMware management
* Disaster Recovery - use AWS as the DR site for your on-premise VMware environment without any tooling change

> 📌 **Remember:** VMware Cloud on AWS is not about replacing VMware. It is for companies that are deeply committed to VMware and want AWS capacity without leaving their VMware environment. Same tools, extended capacity, AWS hardware underneath.

### Hands-on Lab

This lab walks through setting up a basic DR test using AWS Backup, verifying a DMS migration, and confirming Pilot Light readiness.

1. Create a Customer Managed KMS key for encrypting backups and snapshots:

```bash
## Create a CMK in ap-south-1
aws kms create-key \
  --description "Key for DR backups and snapshots" \
  --region ap-south-1

## Create an alias for easy reference
aws kms create-alias \
  --alias-name alias/devops-dr-key \
  --target-key-id <key-id-from-above> \
  --region ap-south-1
```

2. Create an AWS Backup plan and assign your RDS instance to it:

```bash
## Create a backup plan with daily backups retained for 30 days
aws backup create-backup-plan \
  --backup-plan '{
    "BackupPlanName": "devops-dr-plan",
    "Rules": [{
      "RuleName": "daily-backup",
      "TargetBackupVaultName": "Default",
      "ScheduleExpression": "cron(0 2 * * ? *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 120,
      "Lifecycle": {"DeleteAfterDays": 30}
    }]
  }' \
  --region ap-south-1

## List backup plans to confirm creation
aws backup list-backup-plans --region ap-south-1
```

3. Create an RDS Read Replica in another region for Pilot Light DR:

```bash
## Create a cross-region Read Replica of your RDS instance in ap-southeast-1
## This is the Pilot Light pattern - DB stays in sync, nothing else running
aws rds create-db-instance-read-replica \
  --db-instance-identifier devops-pilot-replica \
  --source-db-instance-identifier arn:aws:rds:ap-south-1:123456789012:db:devops-primary \
  --db-instance-class db.t3.micro \
  --region ap-southeast-1

## Monitor replication lag (should approach 0)
aws rds describe-db-instances \
  --db-instance-identifier devops-pilot-replica \
  --query 'DBInstances[0].StatusInfos' \
  --region ap-southeast-1
```

4. Create a DMS Replication Instance to test database migration:

```bash
## Create a DMS Replication Instance in a VPC
aws dms create-replication-instance \
  --replication-instance-identifier devops-dms-instance \
  --replication-instance-class dms.t3.micro \
  --allocated-storage 20 \
  --multi-az \
  ## --multi-az creates a standby replica in a second AZ automatically
  --region ap-south-1

## Check replication instance status (wait for 'available')
aws dms describe-replication-instances \
  --filters Name=replication-instance-id,Values=devops-dms-instance \
  --region ap-south-1
```

5. Enable Backup Vault Lock on your backup vault to prevent deletion:

```bash
## Apply WORM lock to the Default vault
## min-retention-days: no backup can be deleted before 7 days
## max-retention-days: no backup can be kept longer than 365 days
aws backup put-backup-vault-lock-configuration \
  --backup-vault-name Default \
  --min-retention-days 7 \
  --max-retention-days 365 \
  --region ap-south-1

## Verify vault lock is applied
aws backup describe-backup-vault \
  --backup-vault-name Default \
  --region ap-south-1
```

6. Test a Route 53 failover record for Pilot Light cutover simulation:

```bash
## Create a failover routing record - primary points to on-premise IP
## Secondary points to your AWS EC2 (the Pilot Light target)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.devops.in",
        "Type": "A",
        "SetIdentifier": "primary",
        "Failover": "PRIMARY",
        "TTL": 60,
        "ResourceRecords": [{"Value": "10.0.1.50"}],
        "HealthCheckId": "abc123"
      }
    }]
  }'
```

7. Cleanup resources created during the lab:

```bash
## Delete DMS replication instance
aws dms delete-replication-instance \
  --replication-instance-arn arn:aws:dms:ap-south-1:123456789012:ri:devops-dms-instance \
  --region ap-south-1

## Delete the Read Replica (do not promote - just deleting for lab cleanup)
aws rds delete-db-instance \
  --db-instance-identifier devops-pilot-replica \
  --skip-final-snapshot \
  --region ap-southeast-1

## Delete the backup plan (must remove resource assignments first)
aws backup delete-backup-plan \
  --backup-plan-id <plan-id-from-step-2> \
  --region ap-south-1

## Schedule KMS key deletion (minimum 7 day waiting period)
aws kms schedule-key-deletion \
  --key-id alias/devops-dr-key \
  --pending-window-in-days 7 \
  --region ap-south-1
```

### Quick Reference and Common Mistakes

| Task | Command |
| :--- | :--- |
| List backup plans | `aws backup list-backup-plans` |
| Create backup on-demand | `aws backup start-backup-job --backup-vault-name Default --resource-arn <arn>` |
| List DMS replication instances | `aws dms describe-replication-instances` |
| Describe RDS replication lag | `aws rds describe-db-instances --query 'DBInstances[0].StatusInfos'` |
| List Route 53 hosted zones | `aws route53 list-hosted-zones` |
| Enable GuardDuty (for DRS environments) | `aws guardduty create-detector --enable` |
| List Snowball jobs | `aws snowball list-jobs` |
| Check MGN replication status | `aws mgn describe-source-servers` |

Choosing Backup and Restore when the actual RPO requirement is 30 minutes is one of the most common and costly mistakes in DR design. Daily snapshots give you an RPO of up to 24 hours - if the business actually needs 30-minute RPO, you need Pilot Light with a database that is continuously syncing, not daily snapshots sitting in S3. Always get the RPO and RTO numbers confirmed in writing from the business before designing anything.

Running the Pilot Light EC2 in a stopped state but forgetting to test startup time before a real disaster is a failure of the DR plan. A stopped EC2 should start in under 2 minutes, but if it has a complex startup script that takes 20 minutes, your actual RTO is 22 minutes - not 2. Test the full failover procedure including EC2 startup, database connectivity, and application health checks every quarter.

Using DMS for a large historical data load without first doing a full load and then enabling CDC leads to data inconsistency. DMS has two phases: full load (copies all existing data) and CDC (captures ongoing changes). If you skip the CDC phase or enable it after the full load completes without overlap, writes that happened during the full load are lost. Always enable CDC from the moment the full load begins so no window of data is missed.

Choosing mysqldump for a 500 GB external MySQL database instead of Percona XtraBackup causes unnecessarily long migration windows. mysqldump is a logical export - it reads every row and writes SQL INSERT statements. For large databases this takes hours. Percona XtraBackup creates a physical copy at block level, which is 3 to 10 times faster for large databases. Use mysqldump only for databases under 10 GB or when you need schema-only exports.

Enabling Backup Vault Lock without testing your retention policy first is irreversible. Once WORM is applied, no one - not even the root user - can delete a backup before the minimum retention period expires. If you set a 7-day minimum and later realise you need to delete a backup for compliance reasons, you cannot. Test your retention values thoroughly in a non-production vault before applying Vault Lock to any vault that holds real data.

Forgetting that DMS requires an EC2 instance to run is a cost surprise teams hit during architecture reviews. DMS is not serverless. You pay for the Replication Instance (an EC2) the entire time migration is running. For long-running CDC migrations (weeks or months), this EC2 cost adds up. Size the Replication Instance correctly for your data volume - too small causes migration lag, too large wastes money.

## AWS Other Services

### Overview and What You Will Learn

* CloudFormation - what Infrastructure as Code means, how Service Roles let users create resources they cannot directly touch, and how Infrastructure Composer visualises your stack
* Amazon SES - when to use it over SNS or SES for email at scale
* Amazon Pinpoint - two-way marketing communications and how it differs from SNS and SES
* Systems Manager features - Session Manager, Run Command, Patch Manager, Maintenance Windows, and Automation
* Cost Explorer - visualising spend, hourly and resource-level breakdown, Savings Plans, forecast, and Cost Anomaly Detection
* AWS Outposts - what it solves for hybrid businesses that cannot fully move to the cloud
* AWS Batch - what a batch job is, how it differs from Lambda, and when to use it
* Amazon AppFlow - moving data between SaaS apps and AWS without writing integration code
* AWS Amplify - full-stack web and mobile app development on AWS
* Instance Scheduler on AWS - automatically stopping and starting instances to cut costs

### Why This Matters

These services come up in architecture decisions constantly - a Zerodha trading platform that needs to send 10 million confirmation emails cannot use SNS for that. A Swiggy ops team spending 30% of their AWS bill on EC2 instances that sit idle overnight needs Instance Scheduler. A company with data residency requirements that legally cannot put data in the cloud needs Outposts. Knowing which tool solves which problem - without needing to build the plumbing yourself - is what separates a good architect from someone who reinvents the wheel on every project.

### CloudFormation

**AWS CloudFormation** is a declarative way to define your AWS infrastructure in a template file. You describe what you want - a security group, two EC2 instances, an S3 bucket, an ELB in front of them - and CloudFormation creates all of it in the right order with the exact configuration you specified.

    You write a template (JSON or YAML):
        "I want a security group"
        "I want 2 EC2 instances using that security group"
        "I want an S3 bucket"
        "I want an ELB in front of those EC2 instances"
    
    CloudFormation reads it:
        -> Creates security group first
        -> Creates EC2 instances using it
        -> Creates S3 bucket
        -> Creates ELB pointing to EC2 instances
    No manual clicking. Right order. Exact config.

Key benefits:

* Infrastructure as Code - no resources created manually, all changes reviewed through code, full audit trail
* Cost visibility - every resource in a stack is tagged with a stack identifier so you know exactly what it costs
* Savings strategy - in Dev environments, delete the stack at 5 PM and recreate it at 8 AM via automation. You pay for nothing overnight.
* Productivity - destroy and recreate entire environments instantly, auto-generate architecture diagrams from your templates
* No reinventing the wheel - thousands of existing CloudFormation templates exist for common setups

**CloudFormation Service Role:**

A Service Role is an IAM role that allows CloudFormation to create, update, and delete stack resources on your behalf - even resources the user running the deployment does not have direct permission to touch.

    User has permission to: deploy CloudFormation stacks
    User does NOT have permission to: create S3 buckets directly
    
    Service Role has permission to: create S3 buckets
    
    Result: User deploys stack -> CloudFormation assumes Service Role
            -> S3 bucket gets created -> User never touched S3 directly

Use this when you want to apply the least privilege principle but still need non-admin users to manage infrastructure. The user must have `iam:PassRole` permission to assign the Service Role to CloudFormation.

**CloudFormation + Infrastructure Composer:**

Infrastructure Composer is a visual designer that reads your CloudFormation template and shows you all the resources and the relationships between them as a diagram. Useful for understanding complex stacks and for generating diagrams automatically without drawing them manually.

### Amazon SES - Simple Email Service

**Amazon SES** is a fully managed service for sending emails securely and at scale - transactional emails, marketing campaigns, and bulk communications.

Key capabilities:

* Send inbound and outbound emails
* Reputation dashboard and anti-spam feedback to monitor deliverability
* Statistics on deliveries, bounces, and feedback loop results
* Supports DKIM (DomainKeys Identified Mail) and SPF (Sender Policy Framework) for authentication
* Flexible IP options - shared, dedicated, or customer-owned IPs
* Send via AWS Console, APIs, or SMTP

Use cases: order confirmations, password resets, invoice emails, marketing newsletters, bulk communication.

> 📌 **Remember:** Use SES when the primary output is email at scale. Use SNS when you need fan-out to multiple subscribers across multiple protocols. SES is purpose-built for email deliverability and reputation management - SNS is not.

### Amazon Pinpoint

**Amazon Pinpoint** is a scalable two-way marketing communications service. Unlike SES which just sends emails, Pinpoint manages full campaigns across multiple channels.

Channels supported: email, SMS, push notifications, voice, and in-app messaging.

What makes it different:

* Segment your audience - send the right message to the right customer based on their behaviour and attributes
* Personalise messages per recipient
* Receive replies - two-way communication, not just outbound
* Run campaigns - bulk, transactional, scheduled, or triggered by events
* Stream events (TEXT_SUCCESS, TEXT_DELIVERED, etc.) to Kinesis Data Firehose, S3, or CloudWatch Logs for analysis

    Pinpoint vs SNS vs SES:
    SNS       -> fan-out notifications to subscribers, no campaign management
    SES       -> email only, deliverability focused, no campaign management
    Pinpoint  -> full campaign management, audience segmentation, multi-channel,
                 two-way, event streaming, marketing analytics

Use Pinpoint when you are running marketing campaigns at scale and need control over audience, timing, content, and delivery tracking across channels.

### Systems Manager (SSM) - Key Features

Systems Manager is a management service for your EC2 instances and on-premise servers. These are the four features that appear most in real architectures.

**SSM Session Manager:**

Start a secure shell session on any EC2 instance or on-premise server directly from the AWS Console or CLI.

* No SSH needed, no bastion hosts, no port 22 open on your security group
* Works for Linux, macOS, and Windows
* Session logs sent to S3 or CloudWatch Logs for audit

    User -> AWS Console / CLI -> Session Manager -> SSM Agent on EC2
    No inbound ports open. No SSH keys to manage.

**SSM Run Command:**

Execute a script or shell command across multiple EC2 instances at once without SSH.

* Target instances individually or by resource group (e.g. tag: Environment=Prod)
* Output shown in AWS Console, or sent to S3 and CloudWatch Logs
* Notifications to SNS on completion status (In Progress, Success, Failed)
* Integrated with IAM and CloudTrail
* Can be triggered by EventBridge

**SSM Patch Manager:**

Automates patching of OS, applications, and security updates across EC2 and on-premise servers.

* Supports Linux, macOS, and Windows
* Define patch baselines - what gets patched and what gets skipped
* Schedule patching using Maintenance Windows
* Scan instances and generate a patch compliance report showing which instances are missing patches

**SSM Maintenance Windows:**

Define a schedule for when SSM is allowed to perform actions on your instances - patching, driver updates, software installs.

    Maintenance Window defines:
    -> Schedule (e.g. every Sunday 2 AM)
    -> Duration (e.g. 2 hours)
    -> Set of registered instances (target)
    -> Set of registered tasks (what to run)
    
    At scheduled time: Maintenance Windows triggers Run Command on targets

**SSM Automation:**

Simplifies common maintenance and deployment tasks across EC2 and other AWS resources using pre-built or custom Automation Runbooks (SSM Documents).

Examples: restart instances, create an AMI, take an EBS snapshot, run remediation scripts.

Triggered by: AWS Console, CLI, SDK, EventBridge, Maintenance Windows, or AWS Config for rules remediations.

### Cost Explorer and Cost Management

**Cost Explorer** lets you visualise, understand, and manage your AWS costs and usage over time. Create custom reports, analyse by account, service, region, tag, or resource.

    Views available:
    Monthly cost by service  -> which services are costing most
    Hourly and resource level -> drill into specific EC2 instances, RDS databases
    Forecast                  -> predict spend up to 18 months ahead based on usage history
    Savings Plan recommendations -> shows what commitment would save you money

> 💡 **Tip:** Use resource-level granularity to identify specific EC2 instances or RDS databases that are underutilised and driving unnecessary cost. Tag-based filtering makes this much easier - enforce a tagging policy across your org first.

**Savings Plans:**

A flexible pricing model that offers lower prices in exchange for a commitment to a consistent amount of usage (measured in dollars per hour) for 1 or 3 years. An alternative to Reserved Instances - covers EC2, Lambda, and Fargate.

Cost Explorer shows you Savings Plan recommendations based on your actual usage history so you commit to the right amount.

**AWS Cost Anomaly Detection:**

Uses ML to continuously monitor your costs and detect unusual spends automatically.

* Learns your unique, historic spend patterns - no manual threshold setting needed
* Detects one-time cost spikes and gradual cost increases
* Can monitor by AWS service, member account, cost allocation tag, or category
* Sends anomaly reports with root cause analysis via SNS - daily or weekly summary or individual alerts

    Your normal spend: ~$3,000/day
    Anomaly detected: $8,500/day spike
    -> Root cause analysis: Lambda invocations increased 10x
    -> SNS alert sent to ops team immediately

### AWS Outposts

**AWS Outposts** brings AWS infrastructure physically into your on-premise data center. AWS ships server racks to your facility, installs and manages them, and you run AWS services on them locally.

Why it exists: some businesses cannot put their data or workloads fully in the cloud due to latency requirements, data residency laws, or regulatory compliance. Outposts gives them AWS services running on-premise.

    Without Outposts:
    On-premise systems <-- high latency --> AWS Cloud
    
    With Outposts:
    On-premise systems <-- microseconds --> Outposts Rack (in your data center)
                                           running AWS services locally

Benefits:
* Low-latency access to on-premise systems
* Local data processing - data never leaves your facility
* Data residency compliance
* Easier migration path from on-premise to cloud over time
* Fully managed by AWS - you own physical security, AWS manages everything else

Services that run on Outposts: EC2, EBS, S3, EKS, ECS, RDS, EMR.

> 📌 **Remember:** AWS manages the Outposts Rack software and hardware remotely. You are responsible for physical security of the rack in your facility.

### AWS Batch

**AWS Batch** is a fully managed batch processing service. A batch job has a defined start and end - unlike a web server that runs continuously, a batch job runs, does its work, and stops.

Examples: process 10,000 images uploaded to S3, run end-of-day financial calculations, transcode a video library.

How it works:

* You submit batch jobs (defined as Docker images) to AWS Batch
* Batch automatically provisions the right amount of EC2 or Spot Instances for the compute needed
* Jobs run on ECS
* Results written back to S3 or another target
* When done, compute scales back to zero

    S3 receives new image -> triggers AWS Batch job
    Batch launches EC2/Spot instances
    Job processes image, inserts result into S3
    Instances terminate -> you pay only for compute used

**Batch vs Lambda:**

| | Lambda | AWS Batch |
| :--- | :--- | :--- |
| Time limit | 15 minutes max | No limit |
| Runtime | Limited runtimes | Any runtime (Docker image) |
| Disk space | Limited temporary (/tmp 512MB-10GB) | EBS or instance store |
| Infrastructure | Serverless | Runs on EC2 (managed by AWS) |

Use Lambda for short event-driven tasks. Use Batch for long-running compute jobs with no time constraints.

### Amazon AppFlow

**Amazon AppFlow** is a fully managed integration service for moving data between SaaS applications and AWS services - without writing integration code.

Sources: Salesforce, SAP, Zendesk, Slack, ServiceNow, Google Analytics, and more.

Destinations: Amazon S3, Amazon Redshift, Snowflake, Salesforce, and non-AWS SaaS tools.

Key features:

* Run on a schedule, in response to events, or on demand
* Data transformation - filter, map, validate, and enrich data in transit
* Encrypted over the public internet or privately via AWS PrivateLink
* No integration code to write - configure via console and APIs are handled for you

Use case: pull Salesforce CRM data into Redshift every night for analytics, sync Zendesk tickets into S3 for a data lake, move ServiceNow incident data into a monitoring dashboard.

### AWS Amplify

**AWS Amplify** is a set of tools and services for building and deploying full-stack web and mobile applications on AWS.

What it covers: authentication, storage, APIs (REST and GraphQL), CI/CD pipelines, PubSub, analytics, AI/ML predictions, and monitoring.

    Your app code (React, Next.js, Vue, iOS, Android, Flutter)
        |
    Amplify Frontend Libraries (Auth, API, Storage, etc.)
        |
    Amplify Console (deploy and host)
        |
    Amplify Backend:
        -> Amazon Cognito (auth)
        -> Amazon S3 (storage)
        -> API Gateway / AppSync (APIs)
        -> Lambda (business logic)
        -> DynamoDB (database)

Connect your source code directly from GitHub, AWS CodeCommit, Bitbucket, or GitLab. Amplify builds and deploys on every push.

Use Amplify when you want to build a modern web or mobile app on AWS without manually wiring together Cognito, S3, API Gateway, and Lambda one by one.

### Instance Scheduler on AWS

**Instance Scheduler** is an AWS solution (deployed via CloudFormation, not a standalone service) that automatically starts and stops EC2 instances, EC2 Auto Scaling Groups, and RDS instances on a defined schedule.

Why it exists: Dev and test environments do not need to run 24/7. Stopping them outside business hours can cut costs by up to 70%.

    Example: Swiggy's Dev environment
    Business hours: 8 AM to 8 PM weekdays
    EC2 instances running: 12 hours/day x 5 days = 60 hours/week
    Without scheduler: 168 hours/week
    Savings: 64% cost reduction on Dev EC2 spend

How it works:
* Schedules are stored in a DynamoDB table
* Resources are tagged with the schedule name (e.g. `scheduler: office-hours`)
* Lambda reads the DynamoDB schedule and starts/stops tagged instances at the right time
* Supports cross-account and cross-region resources

> 💡 **Tip:** Instance Scheduler is a CloudFormation solution template, not a service you find in the AWS Console. You deploy it yourself from the AWS Solutions Library. Link: https://aws.amazon.com/solutions/implementations/instance-scheduler-on-aws

### Hands-on Lab

This lab deploys a simple CloudFormation stack, verifies SSM Session Manager access, and checks Cost Explorer for spend visibility.

1. Create a simple CloudFormation template that deploys an EC2 instance with SSM access:

```bash
## Save this as ec2-ssm-stack.yaml before running the deploy command
## The template creates a security group, IAM role, and EC2 instance
cat > ec2-ssm-stack.yaml << 'EOF'
AWSTemplateFormatVersion: '2010-09-09'
Description: EC2 instance with SSM Session Manager access

Resources:
  SSMRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: devops-ssm-role
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

  SSMInstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles:
        - !Ref SSMRole

  DevEC2:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t3.micro
      ImageId: ami-0f5ee92e2d63afc18
      ## ami-0f5ee92e2d63afc18 is Amazon Linux 2 in ap-south-1
      IamInstanceProfile: !Ref SSMInstanceProfile
      Tags:
        - Key: Name
          Value: devops-ssm-test
        - Key: Environment
          Value: dev
EOF
```

2. Deploy the CloudFormation stack:

```bash
## Deploy stack in ap-south-1
aws cloudformation create-stack \
  --stack-name devops-ssm-lab \
  --template-body file://ec2-ssm-stack.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  ## --capabilities CAPABILITY_NAMED_IAM required when stack creates IAM resources
  --region ap-south-1

## Wait for stack to complete
aws cloudformation wait stack-create-complete \
  --stack-name devops-ssm-lab \
  --region ap-south-1

## Get the EC2 instance ID from the stack outputs
aws cloudformation describe-stack-resources \
  --stack-name devops-ssm-lab \
  --region ap-south-1
```

3. Connect to the EC2 instance using SSM Session Manager - no SSH, no port 22:

```bash
## Start a session directly - no SSH key needed, no port 22 required
aws ssm start-session \
  --target i-1234567890abcdef0 \
  ## Replace with your instance ID from step 2
  --region ap-south-1

## Run a command on the instance without opening a full session
aws ssm send-command \
  --instance-ids i-1234567890abcdef0 \
  --document-name AWS-RunShellScript \
  --parameters commands=["echo Hello from SSM Run Command","uptime"] \
  --output text \
  --region ap-south-1
```

4. Check Cost Explorer for your current month spend by service:

```bash
## Get cost and usage for the current month grouped by service
aws ce get-cost-and-usage \
  --time-period Start=2026-05-01,End=2026-05-31 \
  ## Adjust dates to current month
  --granularity MONTHLY \
  --metrics BlendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --region us-east-1
  ## Cost Explorer API is only available in us-east-1
```

5. Create a Cost Anomaly Detection monitor for your AWS account:

```bash
## Create an anomaly monitor for all AWS services in the account
aws ce create-anomaly-monitor \
  --anomaly-monitor '{
    "MonitorName": "devops-spend-monitor",
    "MonitorType": "DIMENSIONAL",
    "MonitorDimension": "SERVICE"
  }' \
  --region us-east-1

## Create a subscription to get alerted when anomaly exceeds $50
aws ce create-anomaly-subscription \
  --anomaly-subscription '{
    "SubscriptionName": "devops-anomaly-alerts",
    "MonitorArnList": ["<monitor-arn-from-above>"],
    "Subscribers": [{
      "Address": "rahul@devops.in",
      "Type": "EMAIL"
    }],
    "Threshold": 50,
    "Frequency": "DAILY"
  }' \
  --region us-east-1
```

6. Cleanup - delete the CloudFormation stack and all resources it created:

```bash
## Delete the stack - CloudFormation deletes all resources it created
aws cloudformation delete-stack \
  --stack-name devops-ssm-lab \
  --region ap-south-1

## Confirm deletion completed
aws cloudformation wait stack-delete-complete \
  --stack-name devops-ssm-lab \
  --region ap-south-1
```

### Quick Reference and Common Mistakes

| Task | Command |
| :--- | :--- |
| Deploy CloudFormation stack | `aws cloudformation create-stack --stack-name <name> --template-body file://template.yaml --capabilities CAPABILITY_NAMED_IAM` |
| Check stack status | `aws cloudformation describe-stacks --stack-name <name>` |
| Delete stack | `aws cloudformation delete-stack --stack-name <name>` |
| Start SSM Session | `aws ssm start-session --target <instance-id>` |
| Run command via SSM | `aws ssm send-command --instance-ids <id> --document-name AWS-RunShellScript --parameters commands=["<cmd>"]` |
| Get monthly cost by service | `aws ce get-cost-and-usage --granularity MONTHLY --metrics BlendedCost --group-by Type=DIMENSION,Key=SERVICE` |
| List patch compliance | `aws ssm describe-instance-patch-states --instance-ids <id>` |
| List CloudFormation stacks | `aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE` |

Forgetting `CAPABILITY_NAMED_IAM` when deploying a stack that creates IAM resources causes the deployment to fail immediately with an `InsufficientCapabilities` error. CloudFormation requires you to explicitly acknowledge that you are creating IAM resources. Add `--capabilities CAPABILITY_NAMED_IAM` to any stack deploy command that includes IAM roles, users, or policies.

Using SNS to send transactional emails at scale is the wrong tool. SNS has no delivery tracking, no bounce handling, no reputation dashboard, and no DKIM/SPF support. A bounced email from SNS can damage your sending domain reputation permanently. SES exists precisely for email at scale - use it for anything where email deliverability and reputation monitoring matter.

Opening port 22 on EC2 security groups to allow SSH when SSM Session Manager is available is an unnecessary security risk. Session Manager requires no inbound ports, no SSH keys, no bastion hosts, and logs every session to S3 or CloudWatch automatically. Any EC2 instance with the SSM Agent installed and the `AmazonSSMManagedInstanceCore` policy attached can be accessed via Session Manager. Close port 22.

Running Dev and Test EC2 instances 24/7 without Instance Scheduler is one of the highest-impact cost mistakes for growing teams. Dev environments typically run 12 hours a day on weekdays - that is 60 hours out of 168 per week. Without a schedule, you pay for 168 hours. Instance Scheduler costs nothing beyond the Lambda and DynamoDB it uses, which is negligible. Deploy it on day one for every non-production environment.

Treating AWS Batch as a replacement for Lambda for short tasks adds unnecessary complexity. Batch is designed for long-running compute jobs - video transcoding, genomics processing, financial risk calculations that run for minutes or hours. Lambda handles short event-driven tasks up to 15 minutes with zero infrastructure management. If your job runs in under 5 minutes and fits within Lambda's limits, use Lambda. Reach for Batch only when time limits, runtime flexibility, or disk space requirements eliminate Lambda as an option.

Using Cost Explorer without enabling resource-level granularity means you see costs at the service level but cannot drill down to the specific EC2 instance or RDS database driving the spend. Resource-level granularity must be enabled explicitly in Cost Explorer settings - it is not on by default. Enable it the same day you set up a new AWS account so you have historical data available when you need to investigate a cost spike.

