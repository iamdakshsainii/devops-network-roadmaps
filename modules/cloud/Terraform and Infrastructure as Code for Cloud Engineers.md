---
title: "Terraform and Infrastructure as Code for Cloud Engineers"
slug: "iac-cloud-engineering"
tags: "TERRAFORM,IAC,REMOTE-STATE,CLOUDFORMATION,TERRAFORM-MODULE,CDK"
description: "Learn Terraform's core workflow, state management, modules, remote backends, environment strategies, and AWS-native IaC with CloudFormation and CDK."
primaryKeyword: "terraform infrastructure as code"
---

## Understanding Why Console Clicking Breaks at Scale

It is 11 PM at a company like Zerodha. Production is down. An engineer opens the AWS console to check the load balancer configuration, and nothing matches what is in the runbook. Someone changed a security group rule three weeks ago, by hand, to unblock a deploy, and never wrote it down. Nobody remembers who. Nobody remembers why.

This is **configuration drift** - the gap between what your infrastructure actually is and what anyone believes it to be. Console clicking has no history, no review step, and no way to reliably reproduce what you built. It works fine for one engineer exploring one service. It fails the moment a team, a second environment, or a 2 AM incident enters the picture.

**Infrastructure as Code (IaC)** means describing your infrastructure in text files that a tool can read and apply, instead of clicking buttons by hand. The files live in version control. Changes go through a pull request, just like application code. A tool computes what would change before anything actually changes.

    Console clicking                    Infrastructure as Code
    -----------------                   -----------------------
    No reliable history                 Full git history
    No review before applying           Pull request review
    Hard to reproduce an environment    Reproducible from files
    Drift can remain hidden             Drift can be detected by plan

> **Note:** This module assumes you already know AWS core concepts (regions, AZs, shared responsibility) from the cloud fundamentals module, and that you are comfortable with basic AWS services like EC2 and VPC at a conceptual level. This module does not re-teach those.

### What you should be able to do after this module

* Explain what problem IaC solves that console clicking and scripting cannot
* Run the Terraform core workflow (`init`, `plan`, `apply`, `destroy`) and explain what each step actually does
* Distinguish a Terraform resource from a data source, and configure a provider
* Explain why local state breaks in a team and set up remote state with S3 and DynamoDB locking
* Write reusable configuration using variables, outputs, and locals
* Package a reusable pattern as a Terraform module
* Choose between Terraform workspaces and separate state files for managing multiple environments
* Recognize CloudFormation's template structure and know when a team would reach for it or CDK instead of Terraform

-

## Understanding the Terraform Core Workflow

**Terraform** is a tool that reads text files describing desired infrastructure and figures out what API calls to make to get AWS (or any other provider) into that state. You do not write the steps - you describe the destination, and Terraform works out the path.

The full professional workflow is `fmt`, `validate`, `init`, `plan`, `apply`, `destroy` - not just the last four.

### What fmt and validate actually do

`terraform fmt` rewrites your files into Terraform's standard formatting, so every engineer's diffs stay clean and reviewable. `terraform validate` checks that your configuration is syntactically correct and internally consistent, without checking it against real AWS state.

```bash
## Rewrites files into consistent formatting - run before every commit
terraform fmt

## Checks syntax and internal consistency - catches typos early
terraform validate
```

> **Note:** `fmt` and `validate` are cheap, fast checks that catch mistakes before you ever call AWS's APIs. Most CI/CD pipelines run both before `plan`, since a badly formatted or invalid config wastes a plan cycle.

### What init actually does

`terraform init` prepares a working directory for use. It downloads the provider plugins your configuration references (like the AWS provider), and sets up the backend where state will be stored.

```bash
## Run this once per working directory, and again after
## adding a new provider or changing the backend config
terraform init
```

> **Note:** A **provider** is a plugin that translates Terraform's generic resource language into actual API calls for a specific platform - the AWS provider knows how to call EC2 and S3 APIs, the Google provider knows how to call GCP APIs.

### What plan actually does

`terraform plan` compares three things: your configuration files, the current state file, and the real infrastructure via API calls. It then prints exactly what it would create, change, or destroy - without touching anything yet.

```bash
## Shows a diff of what would change - nothing is applied
terraform plan
```

```text
Terraform will perform the following actions:

  # aws_instance.web will be created
  + resource "aws_instance" "web" {
      + ami           = "ami-0abcdef1234567890"
      + instance_type = "t3.micro"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

> 📌 **Remember:** `plan` is the review step that console clicking never gave you. Reading the plan output before every apply is the single habit that prevents most IaC incidents - a plan that says "1 to destroy" when you expected zero changes is your last chance to stop before it happens.

### What apply and destroy actually do

`terraform apply` runs a plan, asks for confirmation, and then makes the real API calls to create the diff. `terraform destroy` does the same thing in reverse - it plans and then removes every resource Terraform is tracking in that state.

```bash
## Applies the plan after you type "yes" to confirm
terraform apply

## Tears down everything Terraform manages in this state
## Use with real caution - this is not reversible
terraform destroy
```

> ⚠️ **Security:** Never run `terraform destroy` against a production state file without triple-checking which directory and which backend you are pointed at. Two engineers have taken down production by running destroy in the wrong terminal tab.

-

## Understanding Providers, Resources, and Data Sources

### Configuring the AWS provider

Every Terraform configuration that talks to AWS needs a provider block telling Terraform which region and credentials to use.

```hcl
provider "aws" {
  region = "ap-south-1"   ## Mumbai region - keeps latency low for Indian users
}
```

> **Note:** Terraform picks up AWS credentials the same way the AWS CLI does - environment variables, a shared credentials file, or an IAM role if running on EC2. Never hardcode access keys directly in a `.tf` file, since those files are usually committed to git.

### Pinning provider versions

Without a version constraint, Terraform can pull in a newer provider release that changes behavior underneath you. A **required_providers** block pins the provider source and version range so upgrades are a deliberate choice, not a surprise.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"   ## allows 5.x, blocks a breaking 6.0 upgrade
    }
  }
}
```

> 📌 **Remember:** Pin provider versions on any configuration more than one person touches. An unpinned provider means `terraform init` can silently fetch a different version on your teammate's laptop than on yours.

### Resources - things Terraform creates and manages

A **resource** block tells Terraform to create and manage a real object - an EC2 instance, an S3 bucket, a security group. Terraform owns the full lifecycle of anything declared as a resource.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  tags = {
    Name = "prod-mumbai-web-01"
  }
}
```

### Data sources - things Terraform only reads

A **data source** reads information about something that already exists, without creating or managing it. Use this to reference an existing VPC, an existing AMI, or an existing Route 53 zone that some other process owns.

```hcl
data "aws_vpc" "existing" {
  tags = {
    Name = "prod-mumbai-vpc"   ## Looks up a VPC that already exists
  }
}
```

> 🔴 **Common Mistake:** Declaring something as a `resource` when it actually already exists and is managed elsewhere. This causes Terraform to try to create a duplicate, or worse, to "adopt" and later destroy infrastructure another team depends on. If you are only referencing something, use a `data` block, not a `resource` block.

### Understanding dependencies between resources

Terraform builds a **dependency graph** from your configuration and creates or destroys resources in the correct order automatically, without you writing any steps.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id   ## referencing this creates an implicit dependency
  cidr_block = "10.0.1.0/24"
}
```

> **Note:** This is called an **implicit dependency** - Terraform sees `aws_vpc.main.id` referenced inside the subnet block and knows the VPC must exist first. Most dependencies in real configurations are implicit and need no extra code.

Occasionally a dependency exists that Terraform cannot see through a reference - like an IAM policy that must exist before an application can start, with no attribute connecting the two blocks. `depends_on` makes that hidden dependency explicit.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  depends_on = [aws_iam_role_policy.web_policy]   ## no attribute reference exists otherwise
}
```

> 🔴 **Common Mistake:** Reaching for `depends_on` as a default habit. It should be rare - almost every real dependency is already implicit through an attribute reference. Adding it everywhere makes the dependency graph harder to read without adding real safety.

### Managing multiple similar resources with count and for_each

**count** creates a fixed number of indexed copies of a resource. **for_each** creates one resource per entry in a map or set, each addressed by a key instead of a number.

```hcl
## count - indexed instances, referenced as aws_instance.web[0], [1], [2]
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
}

## for_each - keyed instances, referenced by name, not position
resource "aws_subnet" "private" {
  for_each          = var.subnets
  cidr_block        = each.value.cidr
  availability_zone = each.value.az
}
```

> **Note:** Prefer `for_each` over `count` whenever items have meaningful names, like subnets per Availability Zone. With `count`, removing item `[1]` from the middle of a list shifts every index after it, which can make Terraform destroy and recreate resources that did not actually change. `for_each` keys are stable, so removing one entry only affects that entry.

-

## Understanding State Management

### Why state exists at all

Terraform needs to track which real-world objects correspond to which resource blocks in your configuration. That mapping is called **state**, and by default it is written to a local file called `terraform.tfstate`.

```text
Your .tf files          Terraform state           Real AWS infrastructure
(desired)          <->  (last known mapping)  <->  (actual resources)
```

### Why local state breaks the moment a team is involved

A local state file lives on one engineer's laptop. The moment a second engineer runs `terraform apply` from their own laptop, they have no idea what the first engineer already created, and Terraform has no way to prevent two applies from running at the same time and corrupting each other's changes.

> 🔴 **Common Mistake:** Committing `terraform.tfstate` to git as a way to "share" it. State files often contain sensitive values in plain text, and git gives you no locking - two people can still edit and push conflicting state at the same time, corrupting it.

### Remote state with an S3 backend

The standard fix is a **remote backend**: state lives in an S3 bucket instead of on a laptop, so every engineer and every CI job reads and writes the same state.

```hcl
terraform {
  backend "s3" {
    bucket       = "zerodha-terraform-state-mumbai"
    key          = "prod/network/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true   ## native S3 locking - current recommended approach
  }
}
```

> **Note:** Modern Terraform supports native S3 state locking (`use_lockfile`), which uses a lock file inside the same S3 bucket instead of a separate service. This is the current recommended approach for new configurations, since it means one less piece of infrastructure to run.

    Engineer A: terraform apply
      |
      +-- Acquires lock file in S3
      |
    Engineer B: terraform apply (same state)
      |
      +-- Blocked until Engineer A's lock releases

### DynamoDB locking - the older pattern you will still see

Before native S3 locking existed, the standard pattern was a separate DynamoDB table holding lock records, and you will still encounter this in older codebases and most existing tutorials.

```hcl
terraform {
  backend "s3" {
    bucket         = "zerodha-terraform-state-mumbai"
    key            = "prod/network/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-locks"   ## legacy locking mechanism
    encrypt        = true
  }
}
```

> 💡 **Tip:** If you are starting a new configuration today, prefer native S3 locking over standing up a DynamoDB table. If you are working in an existing codebase that already uses `dynamodb_table`, there is no urgent need to migrate it - both mechanisms prevent the same concurrent-apply problem.

### State is sensitive infrastructure data, not an implementation detail

State files frequently contain plaintext values pulled from resource attributes - database endpoints, sometimes even passwords set via Terraform - so the S3 bucket holding state needs the same protection as any other sensitive data store.

    Terraform
      |
      v
    S3 State Bucket
      |
      +-- Encryption at rest
      +-- Versioning enabled
      +-- Least-privilege IAM access
      +-- Public access blocked
      +-- Access logging enabled

> ⚠️ **Security:** Enable S3 bucket versioning on your state bucket. If state ever gets corrupted or an apply goes wrong, versioning lets you recover the previous state file instead of losing your entire mapping between configuration and real infrastructure. Combine this with blocking all public access on the bucket and granting access through least-privilege IAM policies, not broad account-wide permissions.

### State inspection and operations

Beyond `terraform state list`, Terraform ships other state subcommands for inspecting and, carefully, editing what is tracked.

```bash
## Show full details of one tracked resource
terraform state show aws_instance.web

## Move a resource to a new address without destroying/recreating it
terraform state mv aws_instance.web aws_instance.web_primary

## Remove a resource from state without destroying the real infrastructure
terraform state rm aws_instance.old
```

> 🔴 **Common Mistake:** Editing state directly to "fix" a problem without understanding what each subcommand actually does. `state rm` does not delete the real AWS resource - it only stops Terraform from tracking it, which means a future `apply` may try to recreate something that still exists. Treat manual state edits as a last resort, not a routine tool.

-

## Understanding Secrets and Credentials in Terraform

### Why "don't hardcode access keys" is not enough

Knowing not to hardcode credentials only answers half the question - Cloud Engineers also need to know what to use instead, both for authenticating Terraform itself and for secrets that end up inside the infrastructure it creates.

    Terraform
      |
      +--> AWS IAM Role (authenticates Terraform to AWS)
      |
      +--> Secrets Manager (app secrets, rotated)
      |
      +--> SSM Parameter Store (config values, some encrypted)

### Referencing a secret instead of writing it into configuration

```hcl
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "prod-mumbai-rds-password"   ## looks up the secret at apply time
}

resource "aws_db_instance" "primary" {
  password = data.aws_secretsmanager_secret_version.db_password.secret_string
}
```

> 🔴 **Common Mistake:** Putting a database password or API key directly into a Terraform variable or a `.tfvars` file, reasoning that the file is not committed to git. That value still lands in plaintext inside the state file, and `.tfvars` files get committed by accident far more often than teams expect. Pull secrets from Secrets Manager or SSM Parameter Store at apply time instead of writing them into any `.tf` or `.tfvars` file.

-

## Understanding Variables, Outputs, and Locals

### Variables - making configuration reusable

A **variable** lets you parameterize configuration instead of hardcoding values, so the same files can be reused across environments.

```hcl
variable "instance_type" {
  description = "EC2 instance type for the web tier"
  type        = string
  default     = "t3.micro"
}

resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = var.instance_type   ## references the variable above
}
```

### Outputs - exposing values to other configs or humans

An **output** exposes a value after apply completes - useful for values you need to hand off, like an instance's public IP, or as input to another Terraform configuration.

```hcl
output "web_instance_ip" {
  value = aws_instance.web.public_ip   ## printed after terraform apply
}
```

### Locals - naming a computed value once

A **local** lets you compute or name a value once and reuse it, instead of repeating the same expression across multiple resource blocks.

```hcl
locals {
  common_tags = {
    Environment = "prod"
    ManagedBy   = "terraform"
  }
}

resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = var.instance_type
  tags          = local.common_tags   ## reused across many resources
}
```

-

## Understanding Terraform Modules

### Why modules exist

A **module** is a reusable, packaged set of Terraform configuration - like a function in a programming language, but for infrastructure. Instead of copy-pasting the same VPC configuration into every project, you write it once as a module and call it wherever you need a VPC.

```text
modules/
  vpc/
    main.tf       ## resource blocks for VPC, subnets, route tables
    variables.tf  ## inputs the module accepts
    outputs.tf    ## values the module exposes
```

### Calling a module

```hcl
module "prod_vpc" {
  source = "./modules/vpc"

  cidr_block  = "10.0.0.0/16"
  environment = "prod"
}
```

> 💡 **Tip:** Start by writing configuration directly, without a module, for the first environment. Only extract it into a module once you actually need to reuse it a second time - premature modules add indirection without paying for themselves yet.

### Module composition

Larger architectures compose smaller modules together - a networking module, an EC2 module, and a database module, wired together by passing one module's outputs as another module's inputs.

    module "vpc"  ---- vpc_id --->  module "ec2"
                                       |
                                  subnet_id
                                       |
                                       v
                                module "rds"

-

## Understanding Terraform Import for Existing Infrastructure

### The realistic scenario this solves

A company like Razorpay often has real AWS infrastructure that was built by hand months or years before anyone decided to adopt Terraform. Rewriting all of it from scratch and hoping the new config matches reality exactly is risky. **Terraform import** brings existing infrastructure under Terraform's management instead.

    Existing AWS infrastructure
              |
              v
    terraform import
              |
              v
    Matching Terraform configuration written by hand
              |
              v
    Terraform now manages it going forward

```bash
## Import an existing EC2 instance into state under this resource address
terraform import aws_instance.web i-0abcdef1234567890
```

> **Note:** `import` only populates state - it does not generate the matching `.tf` configuration for you. You still have to write a `resource` block that matches the real resource's attributes closely enough that the next `terraform plan` shows no unexpected changes. Some newer Terraform versions can generate a starting configuration automatically, but reviewing it carefully is still required.

> 🔴 **Common Mistake:** Running `import` and then immediately `apply` without running `plan` first. If your hand-written configuration does not exactly match the real resource, Terraform may try to "correct" real attributes to match your config - potentially changing or replacing production infrastructure you meant to only adopt, not modify.

-

## Understanding Workspaces vs Separate State Files

Both patterns solve the same problem - managing dev, staging, and prod without one environment accidentally affecting another - but they trade off differently.

### Terraform workspaces

A **workspace** lets one set of configuration files manage multiple named states, switched with a command. The `.tf` files stay identical; only the state differs per workspace.

```bash
## Create and switch to a workspace for staging
terraform workspace new staging

## Switch back to the default (often prod) workspace
terraform workspace select default
```

> 🔴 **Common Mistake:** Forgetting which workspace is currently active before running `apply`. Run `terraform workspace show` before every apply in a shared repository - applying staging changes while sitting in the prod workspace is a real, repeated incident pattern.

### Separate state files (directory-per-environment)

The alternative is a separate directory (and separate backend `key`) per environment, each with its own `.tfvars` file for environment-specific values.

```text
environments/
  dev/      -> backend key: dev/terraform.tfstate
  staging/  -> backend key: staging/terraform.tfstate
  prod/     -> backend key: prod/terraform.tfstate
```

### Choosing between them

| Pattern | Best fit |
|:---|:---|
| Workspaces | Environments that are nearly identical, few overrides |
| Separate state files | Environments that genuinely diverge (different regions, scaling, compliance) |

> **Note:** Many teams start with workspaces for simplicity and move to separate state files once prod needs meaningfully different configuration than dev - more Availability Zones, larger instance types, stricter security groups. Neither pattern is universally correct.

### Why separate state usually wins for real AWS environments

For a professional AWS setup, workspaces are not automatically the strongest isolation mechanism. The stronger conceptual model most Cloud Engineering teams converge on is separate state per environment, often paired with separate AWS accounts entirely.

    dev
      +-- separate state
      +-- separate AWS account

    staging
      +-- separate state
      +-- separate AWS account

    prod
      +-- separate state
      +-- separate AWS account

> 📌 **Remember:** Workspaces share the same backend and often the same AWS account and IAM permissions across environments - a mistake in the wrong workspace can still touch prod credentials. Separate state directories combined with separate AWS accounts mean a mistake in dev cannot reach prod even if someone runs the wrong command, because the credentials themselves are scoped to a different account. Reach for account-level separation once prod has real compliance, blast-radius, or permission requirements dev does not.

-

## Understanding CloudFormation for AWS-Native Teams

**CloudFormation** is AWS's own native IaC service - templates in YAML or JSON that AWS itself parses and applies. CloudFormation is AWS's managed IaC service: AWS maintains the stack's deployment state internally, so teams don't operate a separate Terraform-style state backend.

### Template structure

```yaml
AWSTemplateFormatVersion: "2010-09-09"

Parameters:
  InstanceType:
    Type: String
    Default: t3.micro   ## Overridable at deploy time

Mappings:
  RegionMap:
    ap-south-1:
      AMI: ami-0abcdef1234567890

Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      ImageId: !FindInMap [RegionMap, !Ref "AWS::Region", AMI]

Outputs:
  InstanceId:
    Value: !Ref WebServer
```

> **Note:** `Parameters` are CloudFormation's equivalent of Terraform variables. `Mappings` are static lookup tables, often used for per-region values like AMI IDs. `!Ref` and `!FindInMap` are intrinsic functions - built-in shortcuts for referencing other parts of the template.

### Change Sets - CloudFormation's version of plan

A **Change Set** previews what a template update would actually change before it is applied, the same role `terraform plan` plays for Terraform.

```bash
## Preview changes without applying them
aws cloudformation create-change-set \
  --stack-name prod-mumbai-web \
  --template-body file://template.yaml \
  --change-set-name preview-01
```

### Drift Detection

CloudFormation can also compare a stack's template against the real resources and report **drift** - manual changes made outside CloudFormation that the template does not know about.

> 🔴 **Common Mistake:** Assuming a CloudFormation stack is guaranteed to match reality just because it was created via CloudFormation. Someone can still edit a resource by hand in the console afterward - run drift detection periodically rather than assuming it never happens.

-

## Understanding CDK for Teams That Want a Programming Language

The **AWS Cloud Development Kit (CDK)** lets you write infrastructure in Python, TypeScript, or other general-purpose languages. CDK is not simply "CloudFormation with a programming language" - it is a higher-level infrastructure abstraction that synthesizes down to a CloudFormation template for actual deployment.

```python
from aws_cdk import Stack, aws_ec2 as ec2

class WebStack(Stack):
    def __init__(self, scope, id, **kwargs):
        super().__init__(scope, id, **kwargs)

        # CDK synthesizes this into a CloudFormation template at build time
        ec2.Instance(
            self, "WebServer",
            instance_type=ec2.InstanceType("t3.micro"),
            machine_image=ec2.MachineImage.latest_amazon_linux2(),
        )
```

> **Note:** CDK is worth reaching for when your team already thinks in a programming language and wants loops, conditionals, and functions natively, rather than HCL's or YAML's more limited expressions. It is still CloudFormation underneath, so Change Sets and drift detection still apply.

-

## Understanding CI/CD Integration for Terraform

A short preview here - the dedicated CI/CD module covers this in depth. The core pattern almost every team converges on:

    Pull request opened
      |
      v
    fmt + validate
      |
      v
    security / policy scan
      |
      v
    CI runs `terraform plan`  --> posted as a PR comment for review
      |
      v
    PR approved and merged
      |
      v
    CI runs `terraform apply`  --> only on the merge to main

> 📌 **Remember:** Nobody should run `terraform apply` from their own laptop against a shared production state once CI/CD is in place. The whole point is that every change to production infrastructure goes through the same reviewed, logged path - no exceptions for "just this once."

### The production architecture behind that diagram

A handful of details separate a toy CI/CD pipeline from one a Cloud Engineering team would actually trust with production:

* **Credentials via OIDC or roles, not long-lived keys** - CI authenticates to AWS using short-lived, federated credentials tied to the pipeline run, not a static AWS access key stored as a secret forever.
* **Separate AWS roles or accounts per environment** - the pipeline job that applies to dev should not hold credentials capable of touching prod.
* **Plan artifacts** - the exact plan that was reviewed and approved is the one that gets applied, rather than re-running `plan` right before `apply` and trusting nothing changed in between.
* **Approval gates for production** - an explicit human approval step before `apply` runs against prod, even though dev may apply automatically.
* **State locking** - already covered above, but it matters doubly in CI, where two pipeline runs could otherwise trigger concurrently.

> **Note:** You do not need to implement all of this yourself yet - the CI/CD module covers the implementation. What matters here is recognizing that "PR triggers plan, merge triggers apply" is the skeleton, and OIDC credentials, environment-scoped roles, and approval gates are what make that skeleton production-safe.

### Security and policy scanning

Beyond `validate`, which only checks syntax, IaC security scanning tools check your configuration for real misconfigurations before they ever reach AWS - a security group open to the world, an unencrypted S3 bucket, an overly permissive IAM policy.

    Terraform
      |
      v
    validate
      |
      v
    security / policy checks   <- catches misconfigurations, exposed secrets
      |
      v
    plan
      |
      v
    review
      |
      v
    apply

> **Note:** This category is often called **policy-as-code** - encoding your security and compliance rules as automated checks that run in the pipeline, the same way `validate` checks syntax. Deep implementation of specific scanning tools belongs in the dedicated security module; the point here is knowing this stage exists and where it sits in the pipeline.

-

## Choosing Between Terraform, CloudFormation, and CDK

| Factor | Favors Terraform | Favors CloudFormation/CDK |
|:---|:---|:---|
| Multi-cloud or hybrid | Yes - one tool, many providers | No - AWS only |
| Team already deep in AWS-only | Either works | CDK if team prefers a real language |
| No separate state to manage | No - needs a backend | Yes - AWS tracks state for you |
| Largest module/provider ecosystem | Yes | Smaller, AWS-specific |

> **Note:** There is no universally correct answer here. A team already fully committed to AWS with no multi-cloud plans loses little by using CloudFormation or CDK and gains one less piece of infrastructure (no S3 backend, no DynamoDB lock table) to manage. A team with any multi-cloud or hybrid reality usually standardizes on Terraform instead.

-

## Building the Hands-On Lab

1. **Install Terraform and initialize a working directory.**
   ```bash
   ## Verify Terraform is installed and check the version
   terraform version

   ## Initialize the working directory - downloads the AWS provider
   terraform init
   ```
   Success looks like: `init` completes with "Terraform has been successfully initialized!"

2. **Write a minimal EC2 configuration and review the plan.** Create a `main.tf` with a provider block for `ap-south-1` and one `aws_instance` resource, then run `terraform plan` and read every line of the output before applying anything.
   Success looks like: plan output shows exactly `1 to add, 0 to change, 0 to destroy`.

3. **Apply, then destroy, and confirm state tracked it correctly.**
   ```bash
   terraform apply     ## type "yes" when prompted
   terraform state list   ## confirm the resource is tracked
   terraform destroy   ## clean up - type "yes" when prompted
   ```
   Success looks like: `state list` shows your instance before destroy, and AWS console confirms it is gone after.

4. **Set up a remote backend with S3 native locking, versioning, and encryption.** Create an S3 bucket with versioning and encryption enabled and public access blocked, add a `backend "s3"` block with `use_lockfile = true`, then re-run `terraform init` to migrate state.
   Success looks like: Terraform asks to copy existing state to the new backend, and the state file appears in your S3 bucket afterward with versioning showing at least one prior version after a second apply.

5. **Parameterize your configuration with variables and extract a module.** Turn the hardcoded instance type into a `variable`, add an `output` for the public IP, then move the EC2 resource into a `modules/web/` directory and call it from your root configuration.
   Success looks like: `terraform plan` from the root directory shows no changes, proving the refactor into a module did not alter what would be created.

6. **Import an existing resource into state.** Manually create an S3 bucket through the console (simulating pre-existing infrastructure), write a matching `resource "aws_s3_bucket"` block, then run `terraform import` and confirm `terraform plan` shows no changes.
   Success looks like: `plan` reports `0 to add, 0 to change, 0 to destroy` after the import, proving your configuration matches the real resource exactly.

7. **Design a multi-environment strategy.** Without deploying anything, write down whether you would use Terraform workspaces or separate state directories (and separate AWS accounts) for a company with dev, staging, and prod environments where prod runs across two Availability Zones and dev runs in one, and justify the choice using the decision table above.
   Success looks like: a short written answer naming the chosen pattern and citing the specific divergence (AZ count, and account-level blast-radius) that drove the decision.

-

## Quick Reference

| Command/Concept | What it does |
|:---|:---|
| `terraform fmt` | Rewrites files into consistent formatting |
| `terraform validate` | Checks syntax and internal consistency |
| `terraform init` | Downloads providers, sets up the backend |
| `terraform plan` | Shows what would change, changes nothing |
| `terraform apply` | Applies the plan after confirmation |
| `terraform destroy` | Removes everything Terraform manages in that state |
| `terraform import` | Brings existing infrastructure under Terraform management |
| `resource` block | Terraform creates and owns this object |
| `data` block | Terraform only reads this, does not manage it |
| `for_each` | Creates one resource per key - stable, preferred over `count` |
| `depends_on` | Forces an explicit dependency with no attribute reference |
| Remote backend (S3, native locking) | Shared state with locking for teams |
| Module | Reusable, packaged Terraform configuration |
| Change Set | CloudFormation's equivalent of `terraform plan` |

### Common mistakes engineers make with Terraform and IaC

Committing a local `terraform.tfstate` file to git instead of setting up a remote backend seems harmless for a solo project, but it breaks the moment a second engineer touches the same infrastructure - state gets corrupted by concurrent applies with no locking to stop it. Set up an S3 backend with DynamoDB locking before a second person ever runs `apply`.

Running `terraform apply` without reading the `plan` output first is how engineers accidentally destroy resources they meant to keep - a typo in a resource name can make Terraform think the old resource should be deleted and a new one created. Always read what plan says it will destroy, not just what it will add.

Declaring existing, team-owned infrastructure as a `resource` instead of a `data` source causes Terraform to think it owns something it does not, risking an accidental destroy later. If you are only referencing something another process manages, use `data`, never `resource`.

Losing track of which Terraform workspace is currently active before running apply leads to applying dev-sized changes while sitting in the prod workspace, or vice versa. Run `terraform workspace show` as a habit before every apply in any repository that uses workspaces.

Extracting a module before you actually need to reuse the configuration a second time adds indirection that slows down a solo project for no real benefit yet. Write configuration directly first, and only extract a module once a second real use case appears.

Assuming a CloudFormation or Terraform-managed resource can never drift just because it was created through IaC ignores that someone can still edit it by hand afterward. Run drift detection (CloudFormation) or periodic `terraform plan` checks (Terraform) to catch manual changes before they cause an incident.

Treating Terraform and CloudFormation/CDK as a permanent, irreversible choice for the whole company leads to unnecessary debate - the real driver is usually simple: multi-cloud or hybrid infrastructure favors Terraform, and an AWS-only team with a strong language preference is well served by CDK, with CloudFormation as the simplest AWS-native default.

Writing database passwords or API keys into a `.tfvars` file because it "isn't committed to git" ignores that the value still lands in plaintext inside the state file, and `.tfvars` files get committed by accident more often than teams expect - pull secrets from Secrets Manager or SSM Parameter Store at apply time instead.

Reaching for `depends_on` as a default habit instead of trusting Terraform's implicit dependency graph makes configuration harder to read without adding real safety - almost every genuine dependency is already visible through an attribute reference, and `depends_on` should be reserved for the rare case where no such reference exists.

Using `count` for a list of named resources like subnets, instead of `for_each`, means removing one item from the middle of the list shifts every index after it - Terraform then destroys and recreates resources that never actually changed. Prefer `for_each` whenever items have meaningful, stable names.

Leaving provider versions unpinned means `terraform init` can silently fetch a different provider release on a teammate's machine than on yours, occasionally with breaking behavior changes. Pin provider versions with a `required_providers` block on any configuration more than one person touches.

