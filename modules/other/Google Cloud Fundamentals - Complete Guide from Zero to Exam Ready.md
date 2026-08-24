---
title: "Google Cloud Fundamentals - Complete Guide from Zero to Exam Ready"
slug: "gcp-fundamentals-complete-guide"
tags: "GCP,GOOGLE-CLOUD,ACE,COMPUTE-ENGINE,GKE,CLOUD-STORAGE,MICROSOFT-AZURE"
description: "Learn Google Cloud from scratch - projects, IAM, compute, storage, networking, and operations - to confidently manage GCP and clear the Associate Cloud Engineer exam."
primaryKeyword: "google cloud associate engineer"
---

## Understanding Why Google Cloud's Mental Model Is Different

### The problem this module actually solves

A team migrating from AWS to Google Cloud creates a new GCP project the same way they'd create an AWS account, expecting IAM permissions, billing, and resource organization to work the same way underneath. Within a week they've hit three genuinely confusing moments: why does every resource need a Project, not just a Resource Group; why does a Service Account look like both an identity and a resource at the same time; and why does deleting a project not actually delete it for 30 days. None of this is GCP being needlessly different - it reflects a genuinely different set of design decisions, and understanding those decisions early prevents weeks of confusion later.

This module builds Google Cloud understanding from zero, using the same broad structure as the Associate Cloud Engineer (ACE) exam's official five domains - environment setup, planning resources, deploying resources, operating them, and securing access - but the actual goal is competence running a real GCP environment, with the certification as a natural result of that understanding, not the other way around.

### How this module is organized

The module moves through Foundations (projects, billing, IAM), Compute (Compute Engine, GKE, Cloud Run, Cloud Functions), Storage and Databases (Cloud Storage, Cloud SQL, Firestore, BigQuery), Networking (VPC, firewall rules, load balancing), and Operations (Cloud Monitoring, Cloud Logging) - each section builds on the previous one, since nearly every later concept assumes you already understand the Project and IAM model covered first.

> 📌 **Remember:** In GCP, almost everything traces back to a Project. A Project is the unit of billing, the unit of IAM permission scoping, and the container every resource lives inside - understanding this one concept correctly makes the rest of GCP fall into place faster.

---

## Understanding the GCP Resource Hierarchy and Projects

### The four-level hierarchy that organizes everything

Google Cloud organizes every resource inside a strict hierarchy, and unlike a flat list of accounts, permissions and policies set at a higher level automatically apply to everything beneath it.

    +------------------------------------------+
    | Organization (tied to a Google Workspace   |
    | or Cloud Identity domain)                   |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Folders (optional - group projects by team,|
    | department, or environment)                 |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Projects (the actual billing and IAM       |
    | scoping boundary)                           |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Resources (VMs, buckets, databases, etc.)  |
    +------------------------------------------+

A **Project** is the fundamental unit almost everything else in GCP is scoped to - every resource belongs to exactly one project, every project has its own unique Project ID (globally unique, chosen once, never changeable), and billing is configured per project by linking it to a Billing Account.

> 🔴 **Common Mistake:** Assuming a GCP Project works like an AWS Account or an Azure Subscription in every respect. It is the closest equivalent for IAM and billing scoping, but a single Google Cloud Organization commonly contains many projects, often one per application or environment, rather than the coarser account-per-team pattern common elsewhere.

### Creating and organizing projects

```bash
# Create a new project with a specific, permanent Project ID
gcloud projects create devops-network-prod-01 \
  --name="DevOps Network Production"

# List all projects you have access to
gcloud projects list

# Set a project as the active default for subsequent commands
gcloud config set project devops-network-prod-01
```

> **Note:** The Project ID (`devops-network-prod-01` here) is globally unique across all of Google Cloud and cannot be changed after creation - choose it carefully, since a typo or a name you later regret means creating an entirely new project rather than renaming this one.

### Organizational Policies - governance rules that apply automatically

**Organization Policies** let you set constraints that apply across an entire Organization, Folder, or Project - for example, restricting which regions resources can be created in, or disabling the creation of external IP addresses on VMs by default.

```bash
# View the current state of a specific organization policy constraint
gcloud resource-manager org-policies describe \
  compute.vmExternalIpAccess \
  --project=devops-network-prod-01
```

> 💡 **Tip:** Set Organizational Policies at the Folder level when a rule should apply to every project within a specific team or environment, rather than configuring the same constraint individually on each project - policy inheritance means you only need to set it once at the right level.

### Managing users and groups with Cloud Identity

**Cloud Identity** is Google's identity management service - similar in role to Azure AD or an AWS Organization's user management, it's where your organization's users and groups actually live, separate from any single project.

```bash
# Grant a user a role at the project level
gcloud projects add-iam-policy-binding devops-network-prod-01 \
  --member="user:priya.sharma@example.com" \
  --role="roles/editor"
```

### Enabling APIs - the gatekeeper for every GCP service

Unlike some clouds where every service is available the moment an account exists, GCP requires each service's API to be explicitly enabled per project before it can be used at all - a deliberate friction point that also serves as a simple audit trail of what a project actually uses.

```bash
# Enable the Compute Engine API for the active project
gcloud services enable compute.googleapis.com

# List all currently enabled APIs for the active project
gcloud services list --enabled
```

> 🔴 **Common Mistake:** Trying to create a resource and getting a confusing "API not enabled" error, then assuming something is broken with the account. This is expected default behavior - the specific service's API simply needs to be enabled for that project first, which typically takes seconds once run.

### Assessing and requesting quota increases

Every project has default resource quotas - a limit on how many VM CPUs, IP addresses, or API calls can be used per project per region, designed to prevent runaway costs and protect shared infrastructure.

```bash
# Check current quota usage and limits for Compute Engine in a region
gcloud compute regions describe asia-south1 \
  --project=devops-network-prod-01
```

> 📌 **Remember:** Quotas are a safety mechanism, not a bug - a project hitting its quota unexpectedly during a legitimate scaling event should trigger a quota increase request through the Console, not a workaround. Requesting an increase in advance of a known future need (like a planned launch event) avoids being blocked at the worst possible moment.

---

## Managing Billing Configuration

### Understanding Billing Accounts and their relationship to Projects

A **Billing Account** is a separate object from a Project - it holds the actual payment method, and one Billing Account can be linked to many different Projects, all of whose usage gets billed to that same account.

    +------------------------------------------+
    | Billing Account (holds payment method)     |
    +------------------------------------------+
              |                    |
              v                    v
    +------------------+  +------------------+
    | Project: prod-app  |  | Project: dev-app  |
    +------------------+  +------------------+

This separation is deliberate - a single company can have one Billing Account funding many projects across different teams, with each project's own IAM controlling who can actually manage resources inside it, independent of who can see or manage the billing itself.

### Linking a project to a billing account

```bash
# List available billing accounts
gcloud billing accounts list

# Link a project to a specific billing account
gcloud billing projects link devops-network-prod-01 \
  --billing-account=012345-6789AB-CDEF01
```

### Setting budgets and alerts before you need them

A **Budget** defines a spending threshold for a Billing Account (or a specific project within it) and triggers alerts once actual or forecasted spend crosses a configured percentage - the same proactive safeguard covered in other cloud platforms, and just as essential here.

```text
Console path: Billing -> Budgets & alerts -> Create Budget
  Scope: a specific project, or the whole billing account
  Amount: your defined monthly threshold
  Alert thresholds: 50%, 90%, 100% of budget (customizable)
  Notification: email to billing admins, or a Pub/Sub topic for automation
```

> 💡 **Tip:** Route a budget alert to a Pub/Sub topic rather than only an email, and pair it with a Cloud Function that can automatically take action - like disabling billing on a runaway test project - for a genuinely automated safety net rather than a notification someone might miss.

### Exporting billing data for detailed analysis

**Billing exports** send detailed, itemized billing data to BigQuery automatically, letting you run actual SQL queries against your cost data - answering questions like "which specific service drove last month's cost increase" far more precisely than the Console's built-in reports alone.

```bash
# Billing export to BigQuery is configured through the Console,
# creating a dataset that daily billing data is exported into automatically
```

> 📌 **Remember:** Billing exports to BigQuery are the foundation for any serious cost analysis or chargeback reporting across multiple teams - set this up early, since historical data only starts accumulating from the point the export is enabled, not retroactively.

---

## Managing Identity and Access Management (IAM)

### Understanding the three role types

GCP IAM controls who (a user, group, or Service Account) can do what (a Role) to which resource (a Project, Folder, or specific resource) - the same three-part model as other clouds, but GCP's roles specifically come in three distinct types worth telling apart clearly.

    +------------------------------------------+
    | Basic Roles (legacy, broad)                 |
    | Owner, Editor, Viewer                        |
    | Apply broadly across an entire project       |
    | Generally too broad for production use       |
    +------------------------------------------+
    | Predefined Roles (Google-curated, granular)  |
    | e.g. roles/compute.instanceAdmin              |
    | Scoped to a specific service's specific needs |
    +------------------------------------------+
    | Custom Roles (you define exactly)            |
    | Built from individual permissions             |
    | Used when predefined roles are too broad      |
    | or too narrow for a specific need              |
    +------------------------------------------+

> 🔴 **Common Mistake:** Defaulting to the Editor basic role because it "definitely won't cause a permissions error." Editor grants broad create/modify access across nearly every resource type in the project - a predefined role scoped to the specific service actually being used (like `roles/compute.instanceAdmin.v1` for someone who only manages VMs) is almost always the more appropriate choice.

### Creating IAM policy bindings

```bash
# Grant a predefined role scoped to Compute Engine only
gcloud projects add-iam-policy-binding devops-network-prod-01 \
  --member="user:rahul.verma@example.com" \
  --role="roles/compute.instanceAdmin.v1"

# View the current IAM policy for a project
gcloud projects get-iam-policy devops-network-prod-01
```

### Creating a custom role

```bash
# Define a custom role with only the exact permissions needed
gcloud iam roles create customVmViewer \
  --project=devops-network-prod-01 \
  --title="Custom VM Viewer" \
  --description="Can view VM details but not start, stop, or delete them" \
  --permissions="compute.instances.get,compute.instances.list"
```

### Understanding Service Accounts - identities for applications, not humans

A **Service Account** is an identity used by an application, a VM, or an automated process to authenticate to GCP APIs - conceptually similar to a Managed Identity in Azure or an IAM Role in AWS, but in GCP a Service Account is itself also a resource with its own email-like identifier and its own IAM permissions that can be granted to other principals.

    +------------------------------------------+
    | VM or application                          |
    +------------------------------------------+
                        |
                        | authenticates as
                        v
    +------------------------------------------+
    | Service Account (its own identity, with     |
    | specific IAM roles granted to it)           |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | GCP APIs (Cloud Storage, BigQuery, etc.)   |
    +------------------------------------------+

```bash
# Create a Service Account
gcloud iam service-accounts create app-backend-sa \
  --display-name="Application Backend Service Account"

# Grant that Service Account a specific role
gcloud projects add-iam-policy-binding devops-network-prod-01 \
  --member="serviceAccount:app-backend-sa@devops-network-prod-01.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

### Service Account impersonation and short-lived credentials

**Service Account impersonation** lets an already-authenticated user or another Service Account temporarily act as a different Service Account, without ever downloading that Service Account's long-lived key file - a meaningfully safer pattern than distributing static JSON key files.

```bash
# Generate a short-lived access token by impersonating a Service Account,
# rather than downloading and using its permanent key file
gcloud auth print-access-token \
  --impersonate-service-account=app-backend-sa@devops-network-prod-01.iam.gserviceaccount.com
```

> ⚠️ **Security:** Avoid creating and downloading Service Account key files whenever a safer alternative exists - impersonation, or attaching a Service Account directly to a Compute Engine VM (so the VM authenticates as that identity automatically, with no key file at all). A downloaded key file is a long-lived credential that can leak exactly like an AWS access key or an Azure service principal secret.

---

## Planning and Configuring Compute Resources

### Choosing the right compute service for a workload

GCP offers four primary compute options, and the ACE exam specifically tests the judgment of matching a workload to the right one, not just knowing each service exists.

    +------------------------------------------+
    | Compute Engine                              |
    | Full VMs, full OS control                   |
    | Best for: workloads needing OS-level access,|
    | custom software, or specific configurations |
    +------------------------------------------+
    | Google Kubernetes Engine (GKE)              |
    | Managed Kubernetes for many coordinated      |
    | containerized services                       |
    +------------------------------------------+
    | Cloud Run                                   |
    | Fully managed, serverless containers         |
    | Scales to zero, pay only when invoked        |
    +------------------------------------------+
    | Cloud Functions                             |
    | Event-driven, single-purpose functions       |
    | Shortest-lived, most granular compute unit    |
    +------------------------------------------+

### Launching a Compute Engine instance

```bash
gcloud compute instances create vm-web-prod-01 \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=50GB
```

> **Note:** `--image-project=debian-cloud` specifies which project the OS image itself belongs to - Google publishes standard OS images under dedicated public projects like `debian-cloud`, `ubuntu-os-cloud`, and `windows-cloud`, rather than requiring you to build an image from scratch.

### Using Spot VMs and custom machine types for cost efficiency

**Spot VMs** are GCP's equivalent of AWS Spot Instances or Azure Spot VMs - spare capacity at a steep discount, with the trade-off that Google can reclaim the instance with short notice, appropriate only for fault-tolerant, interruptible workloads.

```bash
# Create a Spot VM for a batch processing job
gcloud compute instances create vm-batch-spot \
  --zone=asia-south1-a \
  --machine-type=e2-standard-4 \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --provisioning-model=SPOT \
  --instance-termination-action=STOP
```

**Custom machine types** let you define an exact vCPU and memory combination rather than picking from Google's predefined sizes, useful when a workload's actual needs fall between two standard sizes.

```bash
# Create a VM with a custom 6 vCPU, 20GB memory configuration
gcloud compute instances create vm-custom-shape \
  --zone=asia-south1-a \
  --custom-cpu=6 \
  --custom-memory=20GB \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

### Configuring OS Login for centralized SSH access management

**OS Login** ties SSH access to a user's actual Google Identity and IAM permissions, rather than manually managing individual SSH public keys per VM - meaning revoking a departing employee's GCP access also immediately revokes their SSH access to every VM, with no separate key cleanup needed.

```bash
# Enable OS Login at the project level, applying to all VMs by default
gcloud compute project-info add-metadata \
  --metadata enable-oslogin=TRUE
```

### Building Managed Instance Groups for autoscaling

A **Managed Instance Group (MIG)** is GCP's equivalent of an AWS Auto Scaling Group or Azure VM Scale Set - a group of identical VMs created from an Instance Template, scaled automatically based on load.

```bash
# Create an Instance Template defining the VM configuration
gcloud compute instance-templates create web-server-template \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud

# Create a Managed Instance Group using that template
gcloud compute instance-groups managed create web-server-mig \
  --template=web-server-template \
  --size=2 \
  --zone=asia-south1-a

# Configure autoscaling based on CPU utilization
gcloud compute instance-groups managed set-autoscaling web-server-mig \
  --zone=asia-south1-a \
  --max-num-replicas=10 \
  --min-num-replicas=2 \
  --target-cpu-utilization=0.7
```

### Deploying to Google Kubernetes Engine

```bash
# Configure kubectl for cluster interaction
gcloud container clusters get-credentials gke-lab-cluster \
  --zone=asia-south1-a

# Create an Autopilot cluster - Google manages node provisioning entirely
gcloud container clusters create-auto gke-lab-cluster \
  --region=asia-south1
```

> 📌 **Remember:** GKE Autopilot mode removes node management entirely - you define workloads, and Google provisions and manages the underlying nodes automatically. Standard mode gives you direct control over node pools and machine types, at the cost of managing that infrastructure yourself.

### Deploying to Cloud Run

```bash
# Deploy a containerized application directly to Cloud Run
gcloud run deploy inventory-service \
  --image=asia-south1-docker.pkg.dev/devops-network-prod-01/app-images/inventory-service:v1 \
  --region=asia-south1 \
  --platform=managed \
  --allow-unauthenticated
```

> 💡 **Tip:** Cloud Run is the right default for a stateless, containerized web service that needs to scale to zero when idle - it combines the operational simplicity of a fully managed platform with the flexibility of running any container, without needing a Kubernetes cluster at all.

---

## Planning and Configuring Data Storage Options

A team migrates three years of transaction logs into a single Cloud Storage bucket, leaves everything in the Standard class because "we might need to look at any of it," and the storage bill for data nobody has opened in over a year quietly becomes one of the largest line items on the account. None of this data needed deleting - it needed a cheaper storage class, and a Lifecycle rule that moves it there automatically as it ages.

### Choosing the right storage class for Cloud Storage

**Cloud Storage** is GCP's object storage service, equivalent to AWS S3 or Azure Blob Storage. Like both of those, it offers multiple storage classes trading cost against retrieval frequency and minimum storage duration - but GCP's classes carry a specific detail the other clouds handle slightly differently: an explicit **minimum storage duration** attached to each colder tier.

    +------------------------------------------+
    | Standard                                    |
    | Frequently accessed data                    |
    | No minimum storage duration                 |
    +------------------------------------------+
    | Nearline                                    |
    | Accessed roughly once a month or less        |
    | 30-day minimum storage duration              |
    +------------------------------------------+
    | Coldline                                    |
    | Accessed roughly once a quarter or less       |
    | 90-day minimum storage duration              |
    +------------------------------------------+
    | Archive                                     |
    | Accessed less than once a year                |
    | 365-day minimum storage duration              |
    +------------------------------------------+

The minimum storage duration is not just a soft guideline - deleting or overwriting an object before that window elapses still bills as if it had been stored the full minimum period. This changes the actual math behind choosing a class: an object that might get deleted or replaced in 45 days is a worse fit for Coldline (90-day minimum) than it first appears, even though Coldline's per-GB rate looks cheaper.

```bash
# Create a bucket with the Standard storage class
gcloud storage buckets create gs://app-assets-prod \
  --location=asia-south1 \
  --default-storage-class=STANDARD

# Upload a file
gcloud storage cp ./logo.png gs://app-assets-prod/

# Set a Lifecycle rule moving objects to Coldline after 90 days,
# defined in a separate JSON configuration file
gcloud storage buckets update gs://app-assets-prod \
  --lifecycle-file=lifecycle-config.json
```

> **Note:** The Lifecycle configuration itself is a JSON policy document defining conditions (like object age) and the action to take once that condition is met (like transitioning to a colder class, or deleting the object outright). This is the GCP equivalent of an S3 Lifecycle policy or an Azure Blob Lifecycle Management rule - the same underlying idea, expressed through a GCP-specific configuration format.

> 🔴 **Common Mistake:** Choosing a colder storage class purely for its lower per-GB storage price, without checking the minimum storage duration against how long the data will actually be kept before being deleted or overwritten. A dataset cycled out every 60 days is a poor fit for Coldline's 90-day minimum, even though Coldline's advertised rate looks like the cheaper option on paper.

### Choosing between zonal and regional Persistent Disks

A **Persistent Disk** is the block storage attached to a Compute Engine VM, equivalent to an AWS EBS volume or an Azure Managed Disk. The choice between zonal and regional replication is really a question about how much downtime a single zone failure is allowed to cause.

    +------------------------------------------+
    | Zonal Persistent Disk                       |
    | Data replicated within a single zone         |
    | Lower cost                                  |
    | If the zone fails, the disk is unavailable   |
    | until that zone recovers                     |
    +------------------------------------------+
    | Regional Persistent Disk                    |
    | Data synchronously replicated across two     |
    | zones in the same region                     |
    | Higher cost, survives a single zone failure  |
    | Can be attached to a VM in either zone        |
    +------------------------------------------+

```bash
# Create a zonal Persistent Disk - the default, cheaper option
gcloud compute disks create disk-app-data \
  --zone=asia-south1-a \
  --size=100GB \
  --type=pd-ssd

# Create a regional Persistent Disk for higher availability -
# note this specifies a region and a pair of replica zones, not a single zone
gcloud compute disks create disk-app-data-regional \
  --region=asia-south1 \
  --replica-zones=asia-south1-a,asia-south1-b \
  --size=100GB \
  --type=pd-ssd
```

> 💡 **Tip:** Regional Persistent Disks matter most specifically for stateful workloads that cannot simply be recreated elsewhere on demand - a database's own data disk is a strong candidate; a stateless application server's boot disk usually is not, since that VM can just be recreated from its instance template if its zone fails.

### Choosing the right database product for a workload

The ACE exam specifically tests matching a data workload to the correct managed database product, and this is also one of the most consequential real architecture decisions a team makes early - migrating from the wrong database months into a project, once application code already assumes a specific query pattern, is far more expensive than choosing correctly at the start.

    +------------------------------------------+
    | Cloud SQL                                   |
    | Managed MySQL, PostgreSQL, SQL Server        |
    | Best for: traditional relational workloads   |
    | at moderate scale, single-region             |
    +------------------------------------------+
    | Firestore                                   |
    | Serverless NoSQL document database           |
    | Best for: mobile/web app data, flexible       |
    | schemas, real-time client sync                |
    +------------------------------------------+
    | Spanner                                     |
    | Globally distributed, strongly consistent     |
    | relational database                          |
    | Best for: massive scale needing both SQL      |
    | semantics and horizontal scalability          |
    +------------------------------------------+
    | Bigtable                                    |
    | Wide-column NoSQL for very high throughput     |
    | Best for: time-series data, IoT telemetry,     |
    | workloads needing extremely low latency        |
    | at very high write volume                      |
    +------------------------------------------+
    | BigQuery                                    |
    | Serverless data warehouse for analytics        |
    | Best for: running SQL queries across massive  |
    | datasets for reporting and analysis, not for   |
    | transactional application reads and writes      |
    +------------------------------------------+

```bash
# Create a Cloud SQL instance running PostgreSQL
gcloud sql instances create pg-orders-prod \
  --database-version=POSTGRES_15 \
  --tier=db-custom-2-7680 \
  --region=asia-south1

# Query data directly in BigQuery
bq query --use_legacy_sql=false \
  'SELECT region, SUM(revenue) FROM `prod-project.sales.orders` GROUP BY region'
```

> **Note:** `db-custom-2-7680` in the Cloud SQL command specifies a custom machine configuration - 2 vCPUs and 7680 MB of memory - rather than picking from a predefined tier, the same custom-shape flexibility Compute Engine offers for VMs.

> 📌 **Remember:** Cloud SQL is the right default for a standard relational workload with moderate scale needs. Reach for Spanner specifically when a workload needs both SQL semantics and horizontal scale beyond what a single Cloud SQL instance can provide - not simply because a workload feels "important" or "large." Using BigQuery as a transactional database for an application's live reads and writes is a common and costly mismatch - it is built and priced for analytical queries over large datasets, not frequent small reads and writes.

> 🔴 **Common Mistake:** Defaulting to Firestore for a workload that actually needs complex relational joins and multi-row transactions across unrelated entities. Firestore's document model handles hierarchical, per-document data extremely well, but a workload that genuinely needs relational joins across many tables is a better fit for Cloud SQL or Spanner from the start.

---

## Planning and Configuring Network Resources

### Understanding VPCs and the global nature of GCP networking

A **Virtual Private Cloud (VPC)** in GCP is conceptually similar to an AWS VPC or Azure VNet, but with one genuinely distinctive characteristic: a GCP VPC is global by default, with subnets defined per-region rather than the VPC itself being confined to a single region.

    +------------------------------------------+
    | VPC: vpc-prod (global resource)             |
    |                                            |
    |  +-------------------------------------+  |
    |  | Subnet: asia-south1 (10.0.1.0/24)    |  |
    |  +-------------------------------------+  |
    |                                            |
    |  +-------------------------------------+  |
    |  | Subnet: us-central1 (10.0.2.0/24)     |  |
    |  +-------------------------------------+  |
    +------------------------------------------+

```bash
# Create a custom-mode VPC (recommended over the legacy auto-mode default)
gcloud compute networks create vpc-prod --subnet-mode=custom

# Add a subnet in a specific region
gcloud compute networks subnets create subnet-asia-south1 \
  --network=vpc-prod \
  --region=asia-south1 \
  --range=10.0.1.0/24
```

> 🔴 **Common Mistake:** Using the default auto-mode VPC that GCP creates automatically for every new project, which creates a subnet in every single region worldwide whether you need it or not. Production environments should use custom-mode VPCs, defining only the specific subnets actually needed.

### Configuring firewall rules

Unlike some clouds where security rules attach to a subnet or a VM's network interface directly, GCP firewall rules are defined at the VPC level and applied using **network tags** or **service accounts** on instances, rather than being tied to a specific subnet boundary. This trips up engineers coming from AWS or Azure specifically because the natural instinct is to look for a security-group-like object attached to the VM's NIC, when GCP's model is closer to "write a rule once, then label any VM that should be affected by it."

```bash
# Create an ingress firewall rule allowing HTTPS traffic to tagged instances
gcloud compute firewall-rules create allow-https \
  --network=vpc-prod \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server

# Create the VM with the matching tag, so this rule actually applies to it
gcloud compute instances create vm-web-01 \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --tags=web-server
```

> **Note:** `--target-tags=web-server` means this rule only applies to VMs explicitly tagged `web-server` at creation time - this tag-based targeting is how GCP firewall rules apply selectively without needing separate rule sets per subnet. A VM created without that tag is entirely unaffected by this rule, even if it sits in the exact same subnet.

> 🔴 **Common Mistake:** Creating a firewall rule and assuming it automatically applies to every VM in the target VPC. If the rule specifies `--target-tags`, it only affects VMs carrying that exact tag - a newly created VM without the tag gets none of that rule's protection or access, silently, with no error to flag the mismatch.

> 💡 **Tip:** Firewall rules also have a priority (lower numbers evaluated first, same concept as NSG or security group rule priority in other clouds) and can target by Service Account instead of network tags - Service Account-based targeting is often more reliable at scale, since a Service Account is a real IAM identity that can't be accidentally omitted at VM creation the way a manually-typed tag can be forgotten or misspelled.

### Shared VPC for centralized network management

**Shared VPC** lets one project (the "host" project) own the VPC network, while other projects (the "service" projects) attach to it and create resources using its subnets - centralizing network administration while letting individual teams still manage their own project's resources independently. This is GCP's answer to a common organizational problem: a central platform team wants to control IP address planning and network security centrally, while individual product teams still need the autonomy to deploy their own VMs and services without waiting on that central team for every resource.

```bash
# Enable a project as a Shared VPC host
gcloud compute shared-vpc enable network-host-project

# Attach a service project to that host
gcloud compute shared-vpc associated-projects add \
  team-checkout-project \
  --host-project=network-host-project
```

> 📌 **Remember:** Shared VPC does not give the service project's team control over the network itself - IP ranges, firewall rules, and subnet creation remain the host project's responsibility. The service project's team gets to deploy resources into those shared subnets, not to redesign the network they're deploying into.

### Cloud VPN and VPC Network Peering

**Cloud VPN** connects an on-premises network to a GCP VPC over an encrypted tunnel, similar to VPN Gateway in Azure or a Site-to-Site VPN in AWS. **VPC Network Peering** connects two separate VPCs (potentially in different projects, even in different organizations) directly, without traffic passing over the public internet - the GCP equivalent of AWS VPC Peering or Azure VNet Peering.

```bash
# Create a VPC peering connection between two VPCs
gcloud compute networks peerings create peering-prod-to-analytics \
  --network=vpc-prod \
  --peer-network=vpc-analytics \
  --peer-project=analytics-project
```

> 🔴 **Common Mistake:** Assuming VPC Network Peering is transitive - that if VPC A peers with VPC B, and VPC B peers with VPC C, then A can automatically reach C. Peering in GCP (like in AWS and Azure) is explicitly non-transitive; A and C would need their own direct peering connection to communicate, regardless of B's relationship to both.

### Configuring load balancing

GCP's load balancing products span from a global, external HTTP(S) load balancer down to internal, regional options - the right choice depends on traffic type (HTTP versus raw TCP/UDP), whether the backend needs to be reachable from outside the VPC at all, and whether traffic needs to be distributed globally or only within one region.

```bash
# Reserve a static external IP for a load balancer
gcloud compute addresses create lb-ip-prod --global

# Create a health check the load balancer will use to verify backend health
gcloud compute health-checks create http health-check-web \
  --port=80

# Create a backend service referencing that health check
gcloud compute backend-services create backend-web-prod \
  --protocol=HTTP \
  --port-name=http \
  --health-checks=health-check-web \
  --global
```

> 💡 **Tip:** A Global External HTTP(S) Load Balancer is the right default for a public-facing web application needing traffic distributed across multiple regions - it uses a single global IP address and Google's own global network to route users to the nearest healthy backend, conceptually similar to what Azure Front Door or AWS Global Accelerator provide, but natively built into GCP's core load balancing product rather than a separate add-on service.

---

## Ensuring Successful Operation with Monitoring and Logging

A support engineer discovers a production outage only because a customer complained, not because any alert fired - the metrics that would have predicted the problem were being collected the whole time, but nobody had actually built an alert watching them. Cloud Monitoring and Cloud Logging exist specifically to close this exact gap, turning raw telemetry that already exists into something that actually notifies a human before customers do.

### Understanding Cloud Monitoring and Cloud Logging

**Cloud Monitoring** and **Cloud Logging** together make up Google Cloud's operations suite - Monitoring handles metrics, dashboards, and alerting; Logging handles collecting, storing, and querying log data from every GCP service and your own applications.

    +------------------------------------------+
    | Resources emit metrics and logs             |
    +------------------------------------------+
              |                        |
              v                        v
    +------------------+    +------------------+
    | Cloud Monitoring    |    | Cloud Logging      |
    | Dashboards, alerts   |    | Log storage,        |
    | based on metrics     |    | filtering, export    |
    +------------------+    +------------------+

Both tools work against the same underlying resources but answer different questions - Monitoring answers "is this metric outside a healthy range," while Logging answers "show me exactly what happened, in detail, around the time something went wrong."

### Creating a monitoring alert

```bash
# Create an alerting policy watching CPU utilization
gcloud alpha monitoring policies create \
  --notification-channels=CHANNEL_ID \
  --display-name="High CPU Alert" \
  --condition-display-name="CPU above 85%" \
  --condition-filter='resource.type="gce_instance" AND metric.type="compute.googleapis.com/instance/cpu/utilization"' \
  --condition-threshold-value=0.85 \
  --condition-threshold-duration=300s
```

> **Note:** `CHANNEL_ID` refers to a **Notification Channel** - a separately configured destination (email, SMS, PagerDuty, a webhook) that must exist before it can be referenced here. An alert policy with no notification channel attached will still evaluate and log its own firing history, but nobody will actually be told when it fires, the same failure mode covered for Azure Monitor Action Groups elsewhere in this hub.

> 🔴 **Common Mistake:** Setting an alert's evaluation window too short, causing brief and harmless metric spikes to trigger false alarms repeatedly. A `--condition-threshold-duration` of 60 seconds on a naturally bursty metric like CPU will fire constantly; 300 seconds (5 minutes) or more is a more realistic starting point for most production alerting.

### Filtering and querying logs

```bash
# View recent logs for a specific Compute Engine instance
gcloud logging read \
  'resource.type="gce_instance" AND resource.labels.instance_id="1234567890"' \
  --limit=20 \
  --format=json

# Read only error-severity logs from the last hour
gcloud logging read \
  'severity>=ERROR' \
  --freshness=1h
```

> 💡 **Tip:** Cloud Logging's query filters use a specific syntax worth getting comfortable with early - filtering by `resource.type`, `severity`, and specific label values is the fastest path from "something is wrong" to "here is the exact log line explaining why," the same practical value KQL provides in Azure or CloudWatch Logs Insights provides in AWS.

### Configuring audit logs

**Audit Logs** automatically record administrative actions and data access across GCP services - who created this VM, who read this Cloud Storage object, who changed this IAM policy - and are essential for any compliance or security investigation.

```bash
# View recent audit log entries for IAM policy changes
gcloud logging read \
  'logName="projects/devops-network-prod-01/logs/cloudaudit.googleapis.com%2Factivity"' \
  --limit=10
```

---

## Hands-on Lab - Building a Connected GCP Environment

This lab builds a small, connected environment touching every major area of this module - project setup, IAM, compute, storage, and networking - so the pieces are something you've actually wired together yourself.

1. Create a new project and set it as active:

```bash
gcloud projects create devops-lab-$RANDOM --name="DevOps GCP Lab"
gcloud config set project <your-generated-project-id>
```

2. Link the project to a billing account (required before most resources can be created):

```bash
gcloud billing accounts list
gcloud billing projects link <your-project-id> \
  --billing-account=<your-billing-account-id>
```

3. Enable the APIs needed for this lab:

```bash
gcloud services enable compute.googleapis.com storage.googleapis.com
```

4. Create a custom-mode VPC with a subnet and a firewall rule:

```bash
gcloud compute networks create vpc-lab --subnet-mode=custom

gcloud compute networks subnets create subnet-lab \
  --network=vpc-lab \
  --region=asia-south1 \
  --range=10.0.1.0/24

gcloud compute firewall-rules create allow-ssh-lab \
  --network=vpc-lab \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=0.0.0.0/0
```

5. Create a Service Account and a VM that uses it:

```bash
gcloud iam service-accounts create lab-vm-sa \
  --display-name="Lab VM Service Account"

gcloud compute instances create vm-lab \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --network=vpc-lab \
  --subnet=subnet-lab \
  --service-account=lab-vm-sa@<your-project-id>.iam.gserviceaccount.com
```

6. Create a Cloud Storage bucket and grant the Service Account read access to it:

```bash
gcloud storage buckets create gs://devops-lab-bucket-$RANDOM \
  --location=asia-south1

gcloud storage buckets add-iam-policy-binding gs://<your-bucket-name> \
  --member="serviceAccount:lab-vm-sa@<your-project-id>.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

7. SSH into the VM and confirm it can access the bucket using its own Service Account identity, with no key file involved:

```bash
gcloud compute ssh vm-lab --zone=asia-south1-a

# Once connected, inside the VM:
gcloud storage ls gs://<your-bucket-name>
```

8. Set up a budget alert so this lab doesn't silently run up cost:

```text
Console: Billing -> Budgets & alerts -> Create Budget
  Scope: this lab project
  Amount: a small threshold appropriate for a lab
  Alert at: 50%, 90%, 100%
```

9. Clean up everything created in this lab:

```bash
gcloud compute instances delete vm-lab --zone=asia-south1-a --quiet
gcloud compute firewall-rules delete allow-ssh-lab --quiet
gcloud compute networks subnets delete subnet-lab --region=asia-south1 --quiet
gcloud compute networks delete vpc-lab --quiet
gcloud storage rm --recursive gs://<your-bucket-name>
gcloud iam service-accounts delete lab-vm-sa@<your-project-id>.iam.gserviceaccount.com --quiet
gcloud projects delete <your-project-id> --quiet
```

> **Note:** Deleting a GCP project does not remove it instantly - it enters a 30-day pending deletion window during which it can still be restored, then is permanently purged. This is a deliberate safety measure against accidental project deletion, similar in spirit to S3 soft-delete or Azure Key Vault's soft-delete protection.

---

## Quick Reference and Common Mistakes

| Concept | Key fact |
| :--- | :--- |
| Project | The core billing and IAM scoping unit - every resource belongs to exactly one |
| Service Account | An identity for applications and VMs, not humans - avoid downloading key files |
| VPC | Global by default in GCP, with regional subnets - unlike AWS/Azure's regional VPCs |
| Firewall Rules | Applied via network tags or service accounts, not tied to a specific subnet |
| Project deletion | Enters a 30-day recoverable pending-deletion state, not instant |
| Storage classes | Nearline/Coldline/Archive all carry a minimum storage duration penalty |

Defaulting to the Editor basic IAM role instead of a scoped predefined role grants unnecessarily broad create and modify access across nearly every resource type in a project. Use a predefined role scoped to the specific service actually needed, or a custom role when even that's too broad.

Downloading and distributing Service Account key files when Service Account impersonation or direct VM attachment would work instead creates exactly the kind of long-lived, leakable credential Managed Identities in other clouds are specifically designed to eliminate.

Using the default auto-mode VPC in production, which creates a subnet in every global region automatically, adds unnecessary complexity and potential exposure compared to a deliberately scoped custom-mode VPC with only the subnets actually needed.

Choosing a colder Cloud Storage class purely for its lower per-GB price without checking the minimum storage duration penalty can result in paying more overall if data is deleted or moved before that minimum duration has elapsed.

Assuming project deletion is instant and irreversible leads to unnecessary panic during an accidental deletion - GCP's 30-day pending deletion window allows recovery, similar to soft-delete protections in other clouds.

Treating Cloud SQL, Spanner, Firestore, and BigQuery as interchangeable "database" options rather than matching each one to its actual designed workload - relational transactional data, globally distributed relational data, flexible-schema document data, and large-scale analytical queries respectively - leads to a costly or poorly performing choice discovered only after significant data and application logic already depend on it.

