---
title: "AWS Security Engineering - GuardDuty, KMS, WAF, and Defence in Depth"
slug: "security-cloud-engineering"
tags: "GUARDDUTY,KMS,SECRETS-MANAGER,WAF,SECURITY-HUB,IAM-SECURITY"
description: "Learn to secure AWS workloads end to end - threat detection with GuardDuty, encryption with KMS, secrets management, WAF, and incident response."
primaryKeyword: "aws security engineering"
---

## Understanding Why AWS Security Is Different From On-Premises Security

It is 3 AM in Bengaluru. Your phone buzzes. An EC2 instance in your production VPC just started sending traffic to an IP address in a country your company has no customers in. Nobody logged into the AWS console. Nobody ran a deployment. Something got in, and it is currently trying to get out with your data.

This is the scenario every AWS security engineer eventually faces. On-premises, you control the building, the cables, the switches. In AWS, the physical layer is Amazon's problem. Your job starts at the account boundary and goes up from there - identities, keys, network paths, application code, and the data itself.

**The Shared Responsibility Model** defines exactly where AWS's job ends and yours begins. AWS secures the cloud - the physical data centers, the hardware, the hypervisor, the global network backbone. You secure what you run in the cloud - your IAM policies, your security group rules, your unencrypted S3 bucket, your application's input validation.

    AWS is responsible for          You are responsible for
    -----------------------         -----------------------
    Physical data centers           IAM users, roles, policies
    Hardware and hypervisor         Security groups and NACLs
    Global network infrastructure   Data encryption choices
    Managed service internals       OS patching (on EC2, not Lambda)
    (RDS engine, Lambda runtime)    Application-level vulnerabilities

Miss this distinction and you make one of two mistakes. Either you assume AWS is handling something it never touches (leaving an S3 bucket public because "AWS is secure by default"), or you waste time trying to patch something AWS already manages for you (worrying about the OS on a Lambda function).

> 📌 **Remember:** For managed services like RDS, Lambda, and DynamoDB, AWS's share of responsibility grows. For EC2, most of the stack above the hypervisor is yours. Always check which model applies before assuming a service is "secure by default."

### Where This Module Fits in Your Cloud Engineering Path

If you have worked through IAM fundamentals, VPC networking, and EC2, you already know how permissions flow and how traffic moves inside a VPC. This module builds directly on that. Every service here - GuardDuty, KMS, WAF, Security Hub - exists to protect or monitor the infrastructure you already know how to build. Think of this as the layer that watches, encrypts, and locks down everything you deployed in the AWS Core Services module.

---

## Understanding the AWS Security Services Landscape

AWS does not give you one giant "security" service. It gives you five specialized tools, each watching a different part of your environment. Confusing what each one does is the single most common mistake in security architecture interviews and real production setups.

Think of it like a hospital. You do not have one doctor for every problem - you have a radiologist reading scans, a lab tech running blood tests, and a specialist who reviews everything together to form a diagnosis. AWS security services work the same way: each one looks at a different signal, and you need all of them working together for full coverage.

### GuardDuty - Threat Detection

**GuardDuty** is a continuous, intelligent threat detection service. It analyzes AWS activity using threat intelligence, anomaly detection, machine learning, and other detection techniques to identify potentially malicious behavior. Its core data sources are CloudTrail management and data events, VPC Flow Logs, and DNS query logs, and it also supports optional protection plans that extend detection into S3, EKS, RDS, Lambda, and malware scanning.

GuardDuty does not need you to write a single rule. You enable it, and it starts flagging activity that its detection models consider anomalous or consistent with known attacker behavior.

    VPC Flow Logs   ─┐
    CloudTrail Logs  ├──> GuardDuty (ML + threat intel) ──> Findings
    DNS Query Logs   ─┘

Example findings GuardDuty generates: an EC2 instance suddenly communicating with a known cryptocurrency mining pool, an IAM user credential being used from two geographically impossible locations within minutes, or an S3 bucket being accessed by a Tor exit node.

> 💡 **Tip:** GuardDuty findings come with a severity score from 0.1 to 10.0. Route High severity findings (7.0+) straight to a Slack channel or PagerDuty via EventBridge - do not make a human check a dashboard for critical threats.

### Inspector - Vulnerability Scanning

**Inspector** answers a completely different question than GuardDuty. GuardDuty asks "is something bad happening right now?" Inspector asks "does my infrastructure have a known weakness that could be exploited later?"

Inspector automatically and continuously scans EC2 instances, container images in ECR, and Lambda functions for software vulnerabilities (CVEs) and unintended network exposure. It cross-references installed packages against the National Vulnerability Database and tells you exactly which instances are running a library with a known exploit.

> 🔴 **Common Mistake:** Engineers often expect GuardDuty to catch vulnerable software. It will not - GuardDuty detects active malicious behavior, not passive weaknesses. If you want to know "which of my EC2 instances have an outdated OpenSSL version," that is Inspector's job, not GuardDuty's.

### Macie - Sensitive Data Discovery

**Macie** uses machine learning and pattern matching to scan S3 buckets and find sensitive data you may not know exists there - credit card numbers, Aadhaar numbers, PAN numbers, AWS credentials accidentally saved as text files, or health records.

    S3 Buckets across your account
        |
    Macie scans object content
        |
    Finds: "This bucket has 4,200 files containing what look like PAN numbers"
        |
    You decide: encrypt, restrict access, or delete

This matters because data sprawl is silent. A developer exports a customer table to CSV for debugging, uploads it to S3 "temporarily," and three years later nobody remembers it is there. Macie finds it before an attacker does.

### Security Hub - Centralized Findings

**Security Hub** is primarily an aggregation, correlation, and security-posture service. It consumes findings from services such as GuardDuty, Inspector, Macie, and third-party tools into a single dashboard with a unified severity scoring format, and it also runs its own control evaluations against enabled security standards.

Without Security Hub, you would need to check five different consoles every morning. With it, you check one.

Security Hub also runs **compliance standards** automatically - most importantly the **CIS AWS Foundations Benchmark**, a checklist of security best practices (root account MFA enabled, no wildcard IAM policies, CloudTrail enabled in every region) that it checks continuously and scores as a percentage.

### Detective - Root Cause Investigation

**Detective** is what you reach for after GuardDuty raises an alarm and you need to understand the full story. It automatically builds a visual timeline of API calls, network connections, and resource relationships so you can answer "how did this happen and what else did it touch?" without manually piecing together CloudTrail logs by hand.

    GuardDuty says: "This IAM role behaved suspiciously at 2:14 AM"
        |
    Detective shows: every API call that role made, every resource
    it touched, and every other principal that assumed it that week

> 📌 **Remember:** GuardDuty detects, Inspector scans for weaknesses, Macie finds sensitive data, Security Hub centralizes everything, Detective investigates the story behind a finding. Five different questions, five different tools.

### CloudTrail - The Record Everything Else Reads

Every service above depends on one thing existing first: a record of what actually happened. **AWS CloudTrail** logs every API call made in your account - who called it, from where, with what parameters, and whether it succeeded. It does not detect anything or judge whether an action was malicious. It simply records the truth of what occurred.

    CloudTrail
        |
    Records every AWS API call across your account
        |
    GuardDuty analyzes relevant CloudTrail activity for malicious patterns
        |
    Security Hub aggregates GuardDuty (and other services') findings
        |
    EventBridge routes matching findings to a target
        |
    Lambda / SNS / a SIEM tool takes action

Without CloudTrail, GuardDuty has no management-event history to analyze, and Detective has no timeline to reconstruct. It is the foundation the rest of this landscape sits on, not an optional extra.

**One line each, to keep the five services straight:**

* CloudTrail - what API activity happened
* GuardDuty - does this activity look malicious
* Inspector - what vulnerabilities exist
* Macie - what sensitive data exists
* Detective - what happened and how, in detail
* Security Hub - what is my overall security posture

---

## Understanding AWS KMS and Choosing the Right Key Type

For production workloads, encryption at rest should generally be enabled by default, with stronger key-control requirements applied where compliance or data isolation demands it. Once encryption is your default posture, the real question becomes "which key should encrypt this, and who should be able to use that key."

**AWS Key Management Service (KMS)** is the service that creates and controls the cryptographic keys used to encrypt data across almost every AWS service - S3, EBS, RDS, DynamoDB, Secrets Manager, and more. Think of a KMS key like a house key: the data is the house, and controlling who holds a copy of the key controls who can get in, regardless of how strong the lock itself is.

### The Three Key Types

    AWS Owned Keys
      -> AWS creates and manages the key entirely
      -> You never see it, never configure it, cannot audit its use
      -> Free, used by default in some services (e.g. S3 SSE-S3)

    AWS Managed Keys
      -> AWS creates the key but it lives in YOUR account
      -> Automatically rotated by AWS every year
      -> Visible in your KMS console, usage appears in CloudTrail
      -> Named like aws/s3, aws/rds - one per service, per account

    Customer Managed Keys (formerly commonly called CMKs)
      -> You create it, you control the key policy
      -> You choose rotation schedule, you control who can use or manage it
      -> You can disable, schedule deletion, or restrict to specific principals
      -> Required for cross-account sharing and detailed audit requirements

The decision comes down to how much control your compliance or architecture requirements demand.

| Requirement | Key type to use |
|:---|:---|
| Just need encryption at rest, nothing else | AWS Owned Key |
| Need to see key usage in CloudTrail, default rotation is fine | AWS Managed Key |
| Need to control exactly who can use the key | Customer Managed Key |
| Need to share encrypted data across AWS accounts | Customer Managed Key |
| Compliance mandates custom rotation schedule or key deletion control | Customer Managed Key |

> 🔴 **Common Mistake:** Engineers create a customer managed key for everything "to be safe," then get stuck managing dozens of key policies with no real benefit over an AWS Managed Key. Use a customer managed key only when you specifically need the control it gives you - cross-account access, custom rotation, or fine-grained audit requirements.

### Key Policies - The Access Control Layer

A **key policy** is a resource-based policy attached directly to the KMS key, similar to an S3 bucket policy. This is different from a regular IAM policy attached to a user - the key policy decides who is even allowed to be considered for access, before IAM permissions are checked at all.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowFinanceTeamDecrypt",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/finance-team-role"
      },
      "Action": "kms:Decrypt",
      "Resource": "*"
    }
  ]
}
```

> **Note:** A KMS key policy is a foundational part of KMS authorization. Within the same account, the key policy can either directly grant access to a principal, as shown here, or it can delegate to IAM policies within the account so that IAM alone decides who gets access. Cross-account access is different - it requires permissions on both sides: the key policy in the key's own account, and a matching IAM policy in the external account requesting access.

---

## Choosing Between Secrets Manager and SSM Parameter Store

Every application needs to store something sensitive - a database password, an API token, a third-party service key. AWS gives you two ways to do this, and picking the wrong one either wastes money or creates a security gap.

Think of Parameter Store as a locked filing cabinet and Secrets Manager as a bank vault with an automatic combination-changing robot inside it. Both keep things safe. Only one changes the combination for you on a schedule.

    SSM Parameter Store              Secrets Manager
    ------------------------         ------------------------
    Free (Standard tier)             Costs per secret per month
    Manual rotation only             Automatic rotation built in
    Simple key-value storage         Built for credential lifecycle
    No native cross-account sharing  Native cross-account sharing
    Good for: config values,         Good for: database passwords,
    feature flags, non-rotating      API keys, anything needing
    secrets                          scheduled rotation

**Automatic rotation** is the deciding factor for most real decisions. When Secrets Manager rotates a database password, it uses a Lambda function to generate a new password, update the database, and update the secret - all without any application downtime, as long as your app reads the secret fresh instead of caching it forever.

```bash
## Create a secret and enable rotation every 30 days
aws secretsmanager create-secret \
  --name prod-mumbai/rds-app-password \
  --secret-string '{"username":"appuser","password":"changeme123"}'  ## initial value, rotated Lambda replaces this

aws secretsmanager rotate-secret \
  --secret-id prod-mumbai/rds-app-password \
  --rotation-lambda-arn arn:aws:lambda:ap-south-1:123456789012:function:SecretsManagerRDSRotation \
  --rotation-rules AutomaticallyAfterDays=30
```

> **Note:** The `rotation-lambda-arn` points to a Lambda function AWS provides templates for - it knows how to log into the database with the old password, set a new one, and update the secret atomically so no request fails mid-rotation.

> 📌 **Remember:** If it needs to rotate on a schedule automatically, use Secrets Manager. If it is a static config value or you are cost-sensitive and can rotate manually, use Parameter Store.

---

## Configuring AWS WAF to Stop Common Web Attacks

Your Application Load Balancer is doing its job perfectly - routing every request to a healthy backend, including the ones trying to inject SQL into your login form. A load balancer routes traffic. It does not inspect intent. That is what **AWS WAF (Web Application Firewall)** exists for.

WAF sits in front of your ALB, API Gateway, or CloudFront distribution and inspects each request against a set of rules before deciding whether to allow, block, or count it.

    Request from the internet
        |
    AWS WAF (evaluates rules in order)
        |
    Allow -> forwarded to ALB / API Gateway / CloudFront
    Block -> rejected, attacker gets a 403

### Rule Types

* **Managed Rule Groups** - pre-built rule sets AWS or AWS Marketplace partners maintain for you. The `AWSManagedRulesSQLiRuleSet` and `AWSManagedRulesCommonRuleSet` cover SQL injection and cross-site scripting (XSS) without you writing a single rule.
* **Rate-based rules** - track the request rate from each IP address over a rolling time window and automatically apply an action, typically a block, once a configured threshold is crossed. This is your primary defense against brute-force login attempts and basic denial-of-service attempts.
* **Custom rules** - written by you, matching specific headers, query strings, or IP ranges relevant to your application.

```json
{
  "Name": "RateLimitLogin",
  "Priority": 1,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 100,
      "AggregateKeyType": "IP"
    }
  },
  "Action": { "Block": {} }
}
```

> **Note:** `"Limit": 100` means once a single IP address crosses 100 requests within a rolling 5-minute window, WAF automatically blocks that IP. This is a common defense against credential-stuffing attacks on a login endpoint.

> 💡 **Tip:** Always deploy a new WAF rule in **Count mode** first instead of Block mode. Count mode logs what would have been blocked without actually blocking it, so you can verify the rule does not accidentally block legitimate customers before it goes live.

---

## Understanding Shield Standard vs Shield Advanced

**AWS Shield** protects against Distributed Denial of Service (DDoS) attacks - the kind where thousands of compromised machines flood your infrastructure with traffic trying to knock it offline.

    Shield Standard                    Shield Advanced
    -------------------------          -------------------------
    Free, automatic for every          Paid subscription
    AWS customer                       ($3,000/month)
    Protects against common,           Protects against larger,
    frequently occurring network       more sophisticated attacks
    layer attacks (L3/L4)              Includes 24/7 DDoS Response
                                        Team (DRT) access
                                        Cost protection for scaling
                                        charges during an attack

Shield Standard is always on, for everyone, at no cost - you cannot turn it off and you do not need to configure it. It handles the vast majority of DDoS attempts automatically at the network edge.

Shield Advanced is for organizations where a successful DDoS attack has serious financial or reputational consequences - a fintech payment gateway, a major e-commerce platform during a sale event. It adds direct access to AWS's DDoS Response Team during an active attack and protects you from the AWS bill spike that can happen when Auto Scaling reacts to attack traffic by scaling out.

> 📌 **Remember:** Shield Standard is free and automatic - you get it by default. Shield Advanced is an active decision you make for high-value, high-risk workloads and costs real money.

---

## Designing Defence in Depth Architecture

No single security control should ever be the only thing standing between an attacker and your data. **Defence in depth** means layering multiple, independent controls so that if one fails, another one is still standing guard.

This is the same principle as a bank - a guard at the door, a locked vault, a safe inside the vault, and a silent alarm connected to all three. Defeating one layer does not defeat the whole system.

A standard three-tier defence in depth pattern on AWS looks like this:

    Internet
        |
    AWS Shield (DDoS protection - always on)
        |
    AWS WAF (blocks SQLi, XSS, rate-limits abuse)
        |
    Public Subnet: ALB (Security Group allows 443 from 0.0.0.0/0 only)
        |
    Private Subnet: App Tier (Security Group allows traffic ONLY from ALB's SG)
        |
    Private Subnet: Database Tier (Security Group allows traffic ONLY from App tier's SG)
        |
    VPC Flow Logs recording every connection attempt at every layer
        |
    GuardDuty watching Flow Logs + CloudTrail for anomalies across all of it

Each layer assumes the layer above it might fail. The database security group does not trust "traffic came from inside the VPC" - it only trusts traffic specifically from the app tier's security group, by reference, not by IP range. If an attacker somehow lands a foothold in the public subnet, they still cannot reach the database directly because the database's security group was never configured to trust that subnet at all.

> 🔴 **Common Mistake:** A common failure is using broad CIDR ranges in security group rules instead of referencing other security groups. `Allow 10.0.0.0/16 on port 5432` lets anything in the VPC reach the database. `Allow sg-app-tier on port 5432` only lets instances with that specific security group attached reach it - even if new subnets get added to the VPC later.

---

## Implementing Zero Trust Service-to-Service Authentication

Traditional network security assumes anything inside your perimeter is trustworthy. **Zero Trust** rejects that assumption entirely - every request, whether it comes from the internet or from another service sitting right next to it in the same VPC, must prove who it is.

The most common mistake here is using long-lived credentials - an access key and secret key baked into an environment variable - for one service to talk to another. If that credential leaks, it works forever until someone manually revokes it, and it works from anywhere in the world, not just from the service that was supposed to use it.

The AWS-native alternative is **IAM roles** instead of static credentials.

    Bad pattern:
      Service A has AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY
      baked into its environment or code
      -> if leaked, works forever, from anywhere

    Zero Trust pattern:
      Service A (EC2 instance / ECS task / Lambda) has an IAM Role attached
      -> temporary credentials automatically issued and rotated by AWS STS
      -> credentials only work from that specific compute resource
      -> if the underlying instance is destroyed, the credentials are gone

For EC2, this means attaching an **Instance Profile** with a role instead of storing keys. For Lambda, this means an **execution role**. For containers on EKS, this means **IRSA (IAM Roles for Service Accounts)**, which lets a specific Kubernetes pod assume an IAM role without any static credentials touching the container image at all.

```bash
## Check what identity a resource is actually using at runtime
## This works the same way whether it's called from EC2, Lambda, or ECS
aws sts get-caller-identity
```

> **Note:** `get-caller-identity` returns the account ID, user ID, and ARN of whatever credentials are currently active. Running this from inside an EC2 instance with an instance role attached - instead of hardcoded keys - is how you verify Zero Trust is actually working, not just configured.

> 📌 **Remember:** Zero Trust for service-to-service auth on AWS means IAM roles and temporary STS credentials, never long-lived access keys. If a service can talk to another AWS service, it should be doing so through a role, not a secret sitting in an environment variable.

---

## Responding to a Security Incident in AWS

Detection is only half the job. When GuardDuty fires a High severity finding at 3 AM, what you do in the next ten minutes determines whether this becomes a contained incident or a headline.

The response follows a consistent sequence regardless of what triggered it: isolate, preserve, revoke, investigate.

### Step 1: Isolate the Compromised Resource

The immediate goal is stopping the resource from doing more damage or exfiltrating more data - without destroying evidence of what already happened.

```bash
## Move the compromised instance into an isolation security group
## This group has deliberately restrictive inbound and outbound rules
aws ec2 modify-instance-attribute \
  --instance-id i-0abcd1234efgh5678 \
  --groups sg-isolation-noaccess
```

> **Note:** Changing the security group is a fast first step, but it does not by itself guarantee complete forensic isolation in every architecture - a resource could still reach other paths depending on VPC routing, peering, or endpoints. Follow your incident-response runbook for additional containment controls such as NACLs, route table changes, or endpoint isolation where the architecture calls for it.

> ⚠️ **Security:** Do NOT terminate the instance immediately. Termination ends the running system and, depending on the volume's `DeleteOnTermination` setting, can also delete its EBS volume - either way, it removes your ability to investigate the live, running state that shows how the attacker got in. Isolation preserves the running system and gives responders time to collect evidence before anything is destroyed.

### Step 2: Preserve Evidence

```bash
## Snapshot the EBS volume before doing anything else invasive
## This preserves a forensic copy independent of what happens to the instance
aws ec2 create-snapshot \
  --volume-id vol-0a1b2c3d4e5f67890 \
  --description "forensic-snapshot-incident-2024-01-15"
```

### Step 3: Revoke Compromised Credentials

If the finding involves an IAM user or role, assume its credentials are compromised and cut them off immediately.

```bash
## Deactivate the access key immediately - stops further API calls using it
aws iam update-access-key \
  --access-key-id AKIAEXAMPLE12345678 \
  --user-name rahul-svc-account \
  --status Inactive

## If it's a role being assumed maliciously, attach an explicit Deny
## This overrides any Allow the attacker's session might have inherited
aws iam put-role-policy \
  --role-name compromised-app-role \
  --policy-name EmergencyDeny \
  --policy-document file://deny-all.json
```

> **Note:** An explicit `Deny` in IAM always wins over any `Allow`, no matter which policy grants it. Attaching an emergency Deny policy is the fastest way to cut off a role's permissions without deleting the role itself, which would break your application's ability to investigate what that role touched.

### Step 4: Investigate with Detective

Once the bleeding has stopped, use Detective to build the timeline - what API calls were made, what other resources were touched, whether this credential was used from any other location in the preceding days.

> 📌 **Remember:** The order matters - isolate, preserve, revoke, investigate. Isolating first stops ongoing damage. Preserving evidence before you start changing things protects your ability to understand the incident. Only after both of those do you dig into root cause.

---

## Running Continuous Compliance with Security Hub and CIS Benchmark

Manually checking "is MFA enabled on the root account" and "is CloudTrail logging in every region" across dozens of accounts does not scale. The **CIS AWS Foundations Benchmark**, run automatically through Security Hub, checks these standards continuously and gives you a pass/fail scorecard.

    Security Hub enabled
        |
    CIS AWS Foundations Benchmark standard turned on
        |
    Continuously checks ~50 controls, examples:
      - Root account has no active access keys
      - IAM password policy requires minimum length and rotation
      - CloudTrail is enabled in all regions
      - VPC default security group restricts all traffic
      - S3 buckets are not publicly accessible
        |
    Each control: PASSED or FAILED, with remediation steps provided

This turns compliance from a quarterly audit fire drill into a dashboard you check the same way you check CPU utilization - continuously, with alerts when something drifts out of compliance.

> 💡 **Tip:** For multi-account environments, centrally manage Security Hub across the AWS Organization using a delegated administrator account and Security Hub's centralized configuration capabilities, rather than enabling and checking it per account. This gives you one aggregated compliance view across every account instead of checking each one manually.

---

## Choosing the Right Service for a Security Problem

By this point you have met ten security services. In an interview or a real architecture review, the skill that matters is picking the right one fast when someone describes a problem in plain English. Use this table as your lookup.

| Problem | Primary service | Supporting services |
|:---|:---|:---|
| Encrypt data at rest | KMS | CloudTrail, IAM |
| Store and rotate secrets | Secrets Manager | KMS, IAM |
| Store non-rotating config values | Parameter Store | IAM |
| Detect active threats in real time | GuardDuty | EventBridge, CloudTrail |
| Find vulnerable software before it is exploited | Inspector | ECR, SSM |
| Discover sensitive data hiding in S3 | Macie | S3, EventBridge |
| Protect a web app from SQLi and XSS | WAF | CloudFront, ALB |
| Defend against DDoS attacks | Shield | CloudFront, Route 53 |
| Centralize findings and compliance posture | Security Hub | GuardDuty, Inspector, Macie |
| Investigate the full story behind an incident | Detective | GuardDuty, CloudTrail |
| Manage TLS certificates | ACM | ALB, CloudFront, API Gateway |

> 💡 **Tip:** When a scenario names a symptom rather than a service ("we keep finding customer PAN numbers in random S3 buckets" or "someone is hitting our login endpoint thousands of times a minute"), match the symptom to the *problem* column first, then read across. That is the exact translation step interviewers are testing.

---

## Hands-on Lab: A Security Incident Simulation

Real security work rarely looks like a list of unrelated commands. It looks like one scenario, moving through detection, containment, and recovery in order - with a separate, ongoing concern of keeping application secrets safe underneath all of it. This lab is structured as two connected tracks: an incident simulation, and a secrets hardening exercise you set up in parallel.

**Track 1 - Incident Simulation**

    EC2 instance
        |
    Suspicious outbound traffic (simulated via a sample finding)
        |
    GuardDuty finding generated
        |
    EventBridge rule matches on severity
        |
    SNS notifies the response channel
        |
    Isolation security group applied
        |
    EBS snapshot taken for forensics
        |
    Compromised credential deactivated
        |
    Detective available to investigate the full timeline
        |
    Security Hub reviewed for related compliance drift

1. Enable GuardDuty in your account:

```bash
## Enable GuardDuty - starts analyzing Flow Logs, CloudTrail, and DNS logs immediately
aws guardduty create-detector --enable
```

2. Generate a sample finding to see what a real alert looks like:

```bash
## Get your detector ID first
aws guardduty list-detectors

## Generate sample findings across all finding types - safe, does not affect real resources
aws guardduty create-sample-findings \
  --detector-id 3a4b5c6d7e8f9g0h1i2j3k4l5m6n7o8p
```

3. Route High severity findings to an SNS topic (which you can connect to Slack later):

```bash
## Create the SNS topic that will receive alerts
aws sns create-topic --name guardduty-high-severity-alerts

## Create an EventBridge rule matching only High severity GuardDuty findings
aws events put-rule \
  --name guardduty-high-severity \
  --event-pattern '{"source":["aws.guardduty"],"detail":{"severity":[{"numeric":[">=",7]}]}}'
```

> **Note:** The `event-pattern` here filters so this rule only fires for findings scored 7.0 or higher. Lower severity findings are still logged in GuardDuty but will not trigger this specific alert path - preventing alert fatigue from low-priority findings.

**Track 1 continued - contain the simulated incident**

4. Practice the isolation step from the incident response section on a test instance (never run this on a real production instance during this lab):

```bash
## Create an isolation security group with deliberately restrictive rules
aws ec2 create-security-group \
  --group-name incident-isolation-sg \
  --description "Deliberately restrictive - incident isolation" \
  --vpc-id vpc-0a1b2c3d4e5f67890

## Simulate isolating a test instance by swapping its security group
aws ec2 modify-instance-attribute \
  --instance-id i-0testinstance12345 \
  --groups sg-incidentisolation
```

5. Simulate revoking a compromised credential on the same test principal used in the isolation step:

```bash
## Deactivate a test IAM access key as if it belonged to the compromised role
aws iam update-access-key \
  --access-key-id AKIAEXAMPLE12345678 \
  --user-name test-svc-account \
  --status Inactive
```

**Track 2 - Secrets hardening (run alongside Track 1, not dependent on it)**

6. Create a customer managed KMS key you fully control:

```bash
aws kms create-key \
  --description "prod-mumbai-app-secrets-key" \
  --tags TagKey=Environment,TagValue=prod-mumbai
```

7. Store a database credential in Secrets Manager, encrypted with the key from step 6, with rotation enabled:

```bash
## Create the secret using the KMS key created above
aws secretsmanager create-secret \
  --name prod-mumbai/app-db-credential \
  --kms-key-id alias/prod-mumbai-app-secrets-key \
  --secret-string '{"username":"appuser","password":"initial-temp-pw-123"}'

## Enable automatic rotation on a schedule
aws secretsmanager rotate-secret \
  --secret-id prod-mumbai/app-db-credential \
  --rotation-lambda-arn arn:aws:lambda:ap-south-1:123456789012:function:SecretsManagerRDSRotation \
  --rotation-rules AutomaticallyAfterDays=30
```

**Bringing both tracks together**

8. Check overall compliance status with Security Hub - this is where an incident's downstream effects on your posture score would surface:

```bash
## Enable Security Hub with the CIS AWS Foundations Benchmark standard
aws securityhub enable-security-hub \
  --enable-default-standards

## List failed controls to see what needs remediation
aws securityhub get-findings \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}'
```

9. Cleanup for both tracks:

```bash
## Track 1 cleanup
aws guardduty delete-detector --detector-id 3a4b5c6d7e8f9g0h1i2j3k4l5m6n7o8p
aws ec2 delete-security-group --group-id sg-incidentisolation

## Track 2 cleanup
aws secretsmanager delete-secret \
  --secret-id prod-mumbai/app-db-credential \
  --force-delete-without-recovery

## Schedule KMS key deletion (minimum 7 day waiting period)
aws kms schedule-key-deletion \
  --key-id alias/prod-mumbai-app-secrets-key \
  --pending-window-in-days 7
```

### Security Engineering Quick Reference

| Task | Command |
|:---|:---|
| Enable GuardDuty | `aws guardduty create-detector --enable` |
| List GuardDuty findings | `aws guardduty list-findings` |
| Create a customer managed key | `aws kms create-key` |
| Create a rotating secret | `aws secretsmanager create-secret` |
| Force secret rotation | `aws secretsmanager rotate-secret` |
| Deactivate an IAM access key | `aws iam update-access-key --status Inactive` |
| Enable Security Hub + CIS | `aws securityhub enable-security-hub --enable-default-standards` |
| Check current identity | `aws sts get-caller-identity` |

### Common Mistakes in AWS Security Engineering

Assuming GuardDuty replaces the need for Inspector is a frequent architecture mistake. GuardDuty watches for active malicious behavior happening right now, while Inspector scans for passive vulnerabilities that could be exploited later. An account with GuardDuty enabled but no Inspector scanning can still be running EC2 instances full of known, unpatched CVEs with nobody aware of it.

Creating a Customer Managed Key for every single workload without a real requirement adds operational overhead with no security benefit over an AWS Managed Key. Reserve Customer Managed Keys for situations that actually need custom rotation schedules, cross-account sharing, or fine-grained key policies. Everything else is well served by the AWS Managed Key AWS already creates for you.

Storing long-lived access keys in environment variables for service-to-service calls defeats the purpose of being on AWS at all. Every compute service - EC2, Lambda, ECS, EKS - has a native way to attach an IAM role and get automatically rotated temporary credentials instead. If you find yourself typing `AWS_SECRET_ACCESS_KEY` into a config file for a service that runs on AWS compute, that is almost always the wrong pattern.

Terminating a compromised EC2 instance immediately after detecting an incident destroys forensic evidence you need to understand the attack. Isolate the instance into a security group with no rules first, snapshot its EBS volume for evidence, then investigate - termination comes last, once you understand what happened and no longer need the live resource.

Deploying a new WAF rule directly in Block mode without testing risks blocking legitimate customer traffic on a rule you have not verified yet. Always deploy new rules in Count mode first, review the logs to confirm only malicious traffic would have been blocked, and switch to Block mode only once you trust the rule's accuracy.

Confusing Shield Standard with Shield Advanced leads to a false sense of security at scale. Shield Standard is free and automatic but only covers common, frequently occurring network-layer attacks. High-value targets - payment platforms, large e-commerce sites during sale events - need Shield Advanced for protection against larger attacks and access to the DDoS Response Team.

Treating Security Hub as a detection tool instead of an aggregation tool causes confusion during incidents. Security Hub does not generate its own findings for threats - it centralizes findings from GuardDuty, Inspector, and Macie into one dashboard and runs compliance checks like the CIS Benchmark. The actual detection work still happens in the underlying services.

