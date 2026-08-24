---
term: Atlantis
slug: atlantis
cluster: terraform
---
Atlantis is an open-source tool that automates Terraform pull request workflows — running terraform plan automatically when a PR is opened and posting the output as a comment, then running terraform apply when an approved reviewer comments 'atlantis apply'.

+++
## What Is Atlantis?

Atlantis is a self-hosted bot that lives in front of your Terraform repository and runs Terraform for you whenever someone opens a pull request. Instead of an engineer running `terraform plan` on their own laptop and pasting the output into a Slack message for review, Atlantis runs the plan itself and posts the exact output as a comment directly on the pull request — where every reviewer can see it, right next to the code change that caused it.

Think of Atlantis as a very disciplined coworker who refuses to let anyone apply infrastructure changes without first showing everyone the diff in writing, getting an actual approval, and then only running `apply` when someone explicitly types the magic words in a comment.

At Razorpay, before Atlantis, infrastructure pull requests were approved based on reading the `.tf` file diff alone — which tells you what changed in the code, but not what will actually happen in AWS. After adopting Atlantis, every PR shows the real `terraform plan` output as a comment before anyone approves. Reviewers caught several near-misses in the first month alone — changes that looked harmless in the diff but would have force-replaced a production RDS instance.

### How Atlantis Fits Into Your Workflow

```text
+------------------------------------------------+
| 1. Engineer opens a Pull Request                |
|    changing a .tf file                          |
+------------------------------------------------+
                    |
        GitHub webhook fires to Atlantis
                    |
                    v
+------------------------------------------------+
| 2. Atlantis runs `terraform plan` automatically  |
|    and posts the FULL output as a PR comment     |
+------------------------------------------------+
                    |
        Reviewer reads the plan, approves the PR
                    |
                    v
+------------------------------------------------+
| 3. Reviewer comments: "atlantis apply"           |
+------------------------------------------------+
                    |
                    v
+------------------------------------------------+
| 4. Atlantis runs `terraform apply`, posts the     |
|    result, and the PR can now be merged          |
+------------------------------------------------+
```

### Installing Atlantis on Kubernetes (Helm)

```bash
helm repo add runatlantis https://runatlantis.github.io/helm-charts
helm install atlantis runatlantis/atlantis \
  --set github.user=razorpay-infra-bot \
  --set github.token=$GITHUB_TOKEN \
  --set github.webhookSecret=$WEBHOOK_SECRET
```

### atlantis.yaml Configuration

```yaml
# atlantis.yaml at the repo root — tells Atlantis where projects live
version: 3
projects:
  - name: prod-vpc
    dir: environments/prod/vpc          # which folder this project covers
    workflow: default
    apply_requirements: [approved]       # apply is blocked until a reviewer approves

  - name: prod-ecs
    dir: environments/prod/ecs-service
    workflow: default
    apply_requirements: [approved]
```

### Plan and Apply via PR Comments

```text
# A reviewer types these directly as PR comments — Atlantis listens for them

atlantis plan          # re-runs plan for every project changed in the PR
atlantis plan -p prod-vpc   # re-runs plan for one specific named project only
atlantis apply          # applies every project that has been planned and approved
atlantis apply -p prod-vpc  # applies just one specific project
```

### Locking — Preventing Concurrent Applies

> Common mistake to avoid: without any lock, two open PRs touching the same Terraform directory could both run `apply` and silently overwrite each other's state changes. Atlantis automatically locks a project's working directory the moment a plan runs on it — any other PR touching the same directory must wait until the first PR is merged or closed.

### Custom Workflows

```yaml
workflows:
  default:
    plan:
      steps:
        - run: tflint                # lint BEFORE plan, fail fast on bad syntax
        - init
        - plan
    apply:
      steps:
        - apply
```

### Atlantis vs GitHub Actions for Terraform

| | Atlantis | GitHub Actions |
| :--- | :--- | :--- |
| Hosting | Self-hosted (you run the server) | Fully managed by GitHub |
| Workflow | PR-comment driven (`atlantis apply`) | YAML pipeline, runs on merge/push events |
| Locking | Built-in, automatic per directory | You must build it yourself (e.g., with DynamoDB) |
| Best for | Teams wanting an interactive PR-based approval loop | Teams already standardised on GitHub Actions for everything |

### Quick Reference

| Command (as PR comment) | What It Does |
| :--- | :--- |
| `atlantis plan` | Plans every changed project in the PR |
| `atlantis apply` | Applies every planned, approved project |
| `atlantis unlock` | Manually releases a stuck project lock |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `This project is currently locked` | Another open PR holds the lock on the same directory | Wait for that PR to merge/close, or have an admin run `atlantis unlock` |
| Atlantis never comments on a new PR | Webhook not configured or wrong secret | Re-check the GitHub webhook URL and secret against the Atlantis server config |
| `apply_requirements not met` | PR lacks the required approval | Get the PR approved by a reviewer before commenting `atlantis apply` |
| Plan succeeds but apply fails with credential errors | Atlantis server's IAM role lacks permissions for the new resource type | Update the IAM policy attached to the Atlantis server/pod |
===
---
term: Count and For Each
slug: terraform-count-for-each
cluster: terraform
---
Terraform count and for_each are meta-arguments that create multiple instances of a resource or module from a single block. Count creates N identical copies using a numeric index. For_each creates one instance per item in a map or set, giving each instance a meaningful key instead of a number.

+++
## What Are Count and For Each in Terraform?

`count` and `for_each` are meta-arguments — special arguments that work on any resource or module block, regardless of its type — that let you create more than one copy of that resource from a single block of code, instead of copy-pasting the same block five times with different names.

Picture it like a print job. `count` is like printing five identical pages numbered 1 through 5 — same content, just numbered. `for_each` is like printing one labelled folder per employee name from a list — each copy is tied to something meaningful, not just a number.

At CRED, the platform team needed eight S3 buckets — one per data domain: transactions, rewards, kyc, analytics, and so on. Writing eight separate `resource "aws_s3_bucket"` blocks would mean eight places to fix a bug later. Using `for_each` over a list of bucket names, they wrote the block once. Adding a ninth bucket later meant adding one line to a list — not writing a new resource block.

### Count — Identical Copies by Number

`count` takes a number and creates that many copies. Inside the block, `count.index` gives you the current copy's position, starting at 0:

```hcl
resource "aws_instance" "worker" {
  count = 3   # creates 3 identical EC2 instances

  ami           = "ami-0f5ee92e2d63afc18"
  instance_type = "t3.medium"

  tags = {
    Name = "worker-${count.index}"   # worker-0, worker-1, worker-2
  }
}
```

Each instance is addressed in state by its index: `aws_instance.worker[0]`, `aws_instance.worker[1]`, `aws_instance.worker[2]`.

> Common mistake: removing an item from the middle of a `count`-based list. If you delete `worker-1` from a list that feeds `count`, Terraform does not just remove that one instance — it shifts every index after it down by one, which means it destroys and recreates everything that came after. This is the single biggest reason engineers switch from `count` to `for_each`.

### For Each — Keyed Copies from a Map or Set

`for_each` takes a map or a set of strings. Inside the block, `each.key` and `each.value` give you the current item:

```hcl
locals {
  data_buckets = toset([
    "transactions",
    "rewards",
    "kyc",
    "analytics"
  ])
}

resource "aws_s3_bucket" "domain_data" {
  for_each = local.data_buckets   # one bucket PER item in the set

  bucket = "cred-${each.value}-data-prod"   # each.value is the string itself for a set
}
```

With a map, `each.key` is the map key and `each.value` is the map's value — useful when each item needs more than one piece of data:

```hcl
locals {
  services = {
    orders   = { cpu = 512, memory = 1024 }
    payments = { cpu = 1024, memory = 2048 }
    kyc      = { cpu = 256, memory = 512 }
  }
}

resource "aws_ecs_task_definition" "service" {
  for_each = local.services

  family = each.key                 # "orders", "payments", "kyc"
  cpu    = each.value.cpu           # reads the nested cpu value
  memory = each.value.memory        # reads the nested memory value
}
```

Each instance is addressed in state by its key, not a number: `aws_ecs_task_definition.service["payments"]`. Remove `"kyc"` from the map and only the `kyc` task definition is destroyed — everything else stays exactly as it is.

### When to Use Count vs For Each

| Situation | Use |
| :--- | :--- |
| You need N identical, interchangeable copies | `count` |
| Items have meaningful names you want preserved in state | `for_each` |
| You will ever delete an item from the middle of the list | `for_each` — avoids the index-shift recreate problem |
| Creating zero or one of a resource conditionally | `count = var.create_resource ? 1 : 0` |

### Conditional Resources with Count

A very common pattern is using `count` to create a resource only when a condition is true:

```hcl
resource "aws_instance" "bastion" {
  count = var.create_bastion_host ? 1 : 0   # 1 if true, 0 if false — creates it or skips it

  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}
```

### Using For Each with Modules

`for_each` works on `module` blocks too — useful when you need the same module pattern applied to several environments or services at once:

```hcl
module "ecs_service" {
  for_each = local.services

  source       = "./modules/ecs-service"
  service_name = each.key
  cpu          = each.value.cpu
}
```

### Converting Between Count and For Each

> Security/safety note: switching an existing resource from `count` to `for_each` (or back) is NOT a simple find-and-replace. Terraform sees it as destroying the old indexed resources and creating brand-new keyed ones — because the resource address changes completely. Always run `terraform plan` first and review carefully; for stateful resources like databases, use `terraform state mv` to rename the address in state instead of letting Terraform destroy and recreate.

```bash
# Renaming state address after switching count to for_each — avoids destroy/recreate
terraform state mv 'aws_instance.worker[0]' 'aws_instance.worker["orders"]'
```

### Quick Reference

| Syntax | Refers To |
| :--- | :--- |
| `count.index` | Current copy's number (0, 1, 2...) inside a `count` block |
| `each.key` | Current item's map key (or value itself, for a set) inside `for_each` |
| `each.value` | Current item's map value inside `for_each` |
| `resource_type.name[0]` | Addressing a specific `count` instance |
| `resource_type.name["key"]` | Addressing a specific `for_each` instance |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Invalid for_each argument` | Used a list instead of a map or set | Wrap the list in `toset()` first |
| Plan shows unrelated resources being destroyed | Removed an item from the middle of a `count` list | Switch to `for_each`, or use `terraform state mv` to fix addressing |
| `each.value` is null | Map value missing for that key | Check every key in your map has a value defined |
| `Duplicate object key` | Two items resolve to the same map key | Make sure your `for_each` map/set has unique keys |
===
---
term: Depends On
slug: terraform-depends-on
cluster: terraform
---
The depends_on meta-argument in Terraform explicitly declares that one resource must be created before another, even when there is no direct reference between them. Terraform normally infers dependencies automatically from references — depends_on handles the rare cases where the dependency is implicit and invisible to Terraform.

+++
## What Is Depends On in Terraform?

`depends_on` is a meta-argument you add inside a resource or module block to tell Terraform "create this only after that other thing is fully created" — even when nothing in the configuration's actual arguments points to that other thing.

Here is the part most tutorials skip: Terraform almost never needs you to specify order manually. If `resource_b` uses `resource_a.id` anywhere inside its arguments, Terraform automatically knows `resource_a` must exist first and builds that into its dependency graph behind the scenes. `depends_on` exists only for the rare cases where a dependency is real but invisible — nothing in the code references the other resource directly, yet the order genuinely matters.

At Hotstar, an engineer once created an EC2 instance with an IAM instance profile attached, right after creating the IAM role and policy in the same apply. The apply succeeded — Terraform created the role, then the instance. But the instance failed to read from S3 for the first 90 seconds, because AWS IAM permissions take a few seconds to propagate globally after creation, even though Terraform considers the role "done." Terraform had finished — AWS had not. `depends_on` cannot fix propagation delay by itself, but the same lesson — that "Terraform finished" and "AWS is ready" are not always the same moment — is exactly the class of invisible-dependency problem `depends_on` is meant for.

### Implicit Dependency — What Terraform Figures Out on Its Own

Whenever you reference one resource's attribute inside another resource's arguments, Terraform builds the dependency automatically. No `depends_on` needed:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id   # <-- this reference IS the dependency
  cidr_block = "10.0.1.0/24"
}
# Terraform automatically creates aws_vpc.main BEFORE aws_subnet.private
# because the subnet's vpc_id reads an attribute from the VPC.
```

### Explicit Dependency — When You Need depends_on

Sometimes two resources have a real ordering requirement but no argument actually references the other resource. This is when you reach for `depends_on`:

```hcl
resource "aws_iam_role_policy" "lambda_s3_access" {
  name   = "lambda-s3-access"
  role   = aws_iam_role.lambda.id
  policy = data.aws_iam_policy_document.s3_read.json
}

resource "aws_lambda_function" "processor" {
  function_name = "order-processor"
  role          = aws_iam_role.lambda.arn   # implicit dependency on the ROLE exists already

  # but the lambda also needs the POLICY attached before it can run successfully,
  # and nothing in this block actually references the policy resource directly
  depends_on = [aws_iam_role_policy.lambda_s3_access]   # explicit dependency added here
}
```

Without the `depends_on` line, Terraform might create the role and the Lambda function in parallel — and the Lambda could attempt its first invocation before the policy is attached, even though the role itself already exists.

### Depends On with Modules

`depends_on` works on entire `module` blocks too — useful when a module's internal resources have no direct reference to another module's resources, but still need to wait for them:

```hcl
module "vpc" {
  source = "./modules/vpc"
}

module "monitoring" {
  source = "./modules/monitoring"

  # the monitoring module's resources don't reference the VPC module's outputs directly,
  # but CloudWatch alarms inside it are useless until the VPC's flow logs exist
  depends_on = [module.vpc]
}
```

### The Performance Cost of Depends On

> Tip from a senior engineer: `depends_on` is not free. Terraform normally creates independent resources in parallel — speeding up applies significantly on large configs. Every `depends_on` you add forces those resources into a strict sequential order, even resources that have nothing to do with each other. Adding it "just to be safe" on ten resources can turn a two-minute apply into a fifteen-minute apply.

### Common Over-Use of Depends On

> Common mistake: reaching for `depends_on` to fix a plan error before checking whether a normal reference would solve it instead. Nine times out of ten, the real fix is referencing an attribute — like `aws_iam_role.lambda.arn` — which gives Terraform both the correct value AND the correct ordering for free. Only use `depends_on` when there is truly no attribute to reference.

```hcl
# WRONG — using depends_on when a reference would do the job better
resource "aws_instance" "app" {
  depends_on = [aws_security_group.app]   # works, but tells Terraform nothing about WHY
}

# RIGHT — referencing the security group's ID does the same ordering job
# AND actually attaches the security group, which depends_on alone does not do
resource "aws_instance" "app" {
  vpc_security_group_ids = [aws_security_group.app.id]   # implicit dependency + correct config
}
```

### Quick Reference

| Type | How Terraform Learns It | Example |
| :--- | :--- | :--- |
| Implicit dependency | Automatically, from an attribute reference | `vpc_id = aws_vpc.main.id` |
| Explicit dependency | You declare it manually | `depends_on = [aws_iam_role_policy.x]` |

| Error / Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| Resource fails intermittently right after creation | IAM/network propagation delay, not a true ordering bug | Add `depends_on`, but also consider a short retry/wait in app code — depends_on does not add a delay, only an order |
| Apply takes far longer than expected | Excessive `depends_on` forcing sequential creation | Remove `depends_on` where a real attribute reference can replace it |
| `Cycle: resource depends on itself` | Two resources `depends_on` each other, directly or indirectly | Break the cycle — one of the two dependencies is usually unnecessary |
| Resources created in unexpected order despite `depends_on` | `depends_on` was added to the wrong block (e.g., the dependent instead of the dependency) | Double-check which resource needs to wait for which |
===
---
term: Drift
slug: terraform-drift
cluster: terraform
---
Infrastructure drift in Terraform occurs when real cloud resources are changed outside of Terraform — by clicking in the AWS console, running AWS CLI commands, or making emergency fixes — causing the actual infrastructure to no longer match what Terraform expects from its state file.

+++
## What Is Infrastructure Drift?

Drift is the gap between what Terraform thinks exists and what actually exists in the cloud.

Terraform's state file is a snapshot taken at the last apply. The moment someone logs into the AWS console and changes a security group rule, adjusts an instance type, or deletes a bucket — without going through Terraform — the real world and the state file diverge. That gap is drift.

Drift happens at the best companies, on the best teams. An incident fires at 2am. The on-call engineer adds a temporary security group rule from the console to restore service. The incident is resolved, the rule is forgotten. Six months later, Terraform thinks that rule does not exist. The next apply removes it — and the same incident fires again.

```text
+------------------------------------------+
| Terraform state (what Terraform thinks)  |
| security_group.web:                      |
|   ingress: 443 from 0.0.0.0/0            |
|   ingress: 80  from 0.0.0.0/0            |
+------------------------------------------+

     <- someone adds port 22 in console ->

+------------------------------------------+
| Real AWS resource (what actually exists) |
| security_group.web:                      |
|   ingress: 443 from 0.0.0.0/0            |
|   ingress: 80  from 0.0.0.0/0            |
|   ingress: 22  from 0.0.0.0/0  <- DRIFT  |
+------------------------------------------+
```

### Detecting Drift with terraform plan

Every `terraform plan` performs a refresh by default — it reads real infrastructure and compares to the state file and your configuration. Drift shows up as unexpected changes:

```bash
terraform plan

# ~ aws_security_group.web will be updated in-place
#   ~ ingress = [
#       - {
#           from_port   = 22             <- Terraform will REMOVE this
#           to_port     = 22             <- it is not in your .tf files
#           protocol    = "tcp"
#           cidr_blocks = ["0.0.0.0/0"]
#         },
#     ]
#
# Plan: 0 to add, 1 to change, 0 to destroy.
# This "change" is Terraform reverting the manual port 22 rule
```

### Three Ways to Respond to Drift

**Option 1 — Revert the drift (apply normally).** The manual change was wrong or temporary. Run `terraform apply` and let Terraform restore the correct state.

```bash
terraform apply
# Reverts the manual change — removes port 22 from the security group
```

**Option 2 — Accept the drift (update your code).** The manual change was intentional and correct. Update your `.tf` files to include the change, then apply so the config, state, and reality all match.

```hcl
# Add the port 22 rule to your security group in main.tf
ingress {
  description = "SSH from VPN — added after incident-247"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["10.0.0.0/8"]   # lock it down to VPN CIDR, not 0.0.0.0/0
}
```

**Option 3 — Accept the drift without changing infrastructure (refresh-only).** You want to update the state file to record the manual change without making any infrastructure changes.

```bash
terraform apply -refresh-only
# Updates state to record the port 22 rule without changing real infrastructure
# Now Terraform knows about it and will not revert it on the next apply
```

### Automated Drift Detection in CI/CD

Schedule a `terraform plan -refresh-only` job to run daily. If the plan is non-empty, drift exists — alert the team:

```yaml
# GitHub Actions — daily drift detection
name: Drift Detection
on:
  schedule:
    - cron: "0 9 * * 1-5"   # 9am weekdays

jobs:
  detect-drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.6.3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/terraform-drift-detector
          aws-region: ap-south-1

      - name: Terraform Init
        run: terraform init

      - name: Detect Drift
        id: plan
        run: |
          terraform plan -refresh-only -detailed-exitcode
        # Exit code 0 = no drift
        # Exit code 1 = error
        # Exit code 2 = drift detected (changes exist)
        continue-on-error: true

      - name: Alert on Drift
        if: steps.plan.outputs.exitcode == '2'
        run: |
          echo "DRIFT DETECTED in production infrastructure"
          echo "Review the plan output above and reconcile the changes"
          exit 1   # fail the job to trigger a Slack/email alert
```

### Preventing Drift with IAM Policies

The best drift prevention is preventing manual changes from happening in the first place. Use IAM policies to restrict who can modify Terraform-managed resources directly:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "ec2:ModifyInstanceAttribute",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupIngress"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalArn": [
            "arn:aws:iam::123456789012:role/terraform-apply-role",
            "arn:aws:iam::123456789012:role/break-glass-emergency-role"
          ]
        }
      }
    }
  ]
}
```

This denies EC2 modifications to everyone except the Terraform apply role and a break-glass emergency role — making drift nearly impossible outside of exceptional circumstances.

### Troubleshooting Drift

| Situation | Root Cause | Fix |
| :--- | :--- | :--- |
| Unexpected changes in every plan | Ongoing manual changes by the team | Find who is making console changes, enforce IaC policy |
| Drift reappears after applying | Automated process keeps changing the resource | Identify the automation and either stop it or model it in Terraform |
| Cannot determine what drifted | Too many changes accumulated | Run `terraform state show <resource>` and compare to console |
| Drift causes apply failures | Manual change put resource in unrecoverable state | Use `terraform taint` to force recreation, or manually fix then import |

> 🔴 **Common Mistake:** Treating drift as a one-time fix rather than a process failure. If drift keeps appearing, the root cause is a team culture or access control issue — engineers are making changes outside Terraform. Fix the process, not just the state.
===
---
term: HCL
slug: hcl
cluster: terraform
---
HCL (HashiCorp Configuration Language) is the configuration language Terraform uses to define infrastructure. It is designed to be human-readable and machine-parseable — more readable than JSON and simpler than a full programming language.

+++
## What Is HCL?

HCL stands for HashiCorp Configuration Language. It is the language you write Terraform configurations in. Every `.tf` file in a Terraform project is written in HCL. The goal of HCL is to sit in the sweet spot between JSON (machine-friendly but hard to read) and a full programming language (powerful but complex for configuration).

HCL is also used by other HashiCorp tools — Packer, Vault, Consul, and Nomad all use HCL for their configuration files.

### HCL Syntax Basics

```hcl
# This is a comment

# A block has a type, optional labels, and a body
resource "aws_s3_bucket" "order_images" {   # type=resource, labels="aws_s3_bucket" "order_images"
  bucket = "swiggy-order-images-prod"        # argument: name = value
  
  tags = {                                   # map value
    Environment = "production"
    Team        = "platform"
  }
}

# String interpolation
locals {
  bucket_name = "swiggy-${var.environment}-images"   # ${} for interpolation
}

# Multiline string (heredoc)
resource "aws_instance" "web" {
  user_data = <<-EOF
    #!/bin/bash
    echo "Hello from ${var.environment}" > /tmp/init.txt
    apt-get update -y
  EOF
}
```

### HCL vs JSON

Terraform accepts both HCL (`.tf`) and JSON (`.tf.json`). HCL is preferred for human-written files:

```hcl
# HCL — readable, supports comments
resource "aws_s3_bucket" "example" {
  bucket = "my-bucket"
  tags   = { Environment = "prod" }
}
```

```json
// JSON equivalent — verbose, no comments
{
  "resource": {
    "aws_s3_bucket": {
      "example": {
        "bucket": "my-bucket",
        "tags": { "Environment": "prod" }
      }
    }
  }
}
```

### Types in HCL

```hcl
variable "examples" {
  # Primitive types
  # string  = "ap-south-1"
  # number  = 3
  # bool    = true

  # Collection types
  # list(string)  = ["a", "b", "c"]
  # map(string)   = { key = "value" }
  # set(string)   = toset(["a", "b"])

  # Structural types
  # object({ name = string, count = number })
  # tuple([string, number, bool])
}
```

### Expressions and Functions

```hcl
locals {
  # Conditional expression (ternary)
  instance_type = var.environment == "prod" ? "t3.large" : "t3.small"

  # Built-in functions
  upper_env  = upper(var.environment)           # "PROD"
  joined     = join("-", ["zerodha", "prod"])   # "zerodha-prod"
  has_items  = length(var.subnet_ids) > 0       # true/false

  # For expression — transform a list
  upper_tags = [for tag in var.tags : upper(tag)]

  # For expression — transform a map
  tag_map = { for k, v in var.raw_tags : k => lower(v) }
}
```

### Dynamic Blocks

```hcl
# Instead of repeating ingress blocks manually:
resource "aws_security_group" "app" {
  name = "app-sg"

  # Generate multiple ingress rules from a variable
  dynamic "ingress" {
    for_each = var.allowed_ports   # e.g., [80, 443, 8080]
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

### HCL Formatting

```bash
# Format all .tf files to standard style
terraform fmt

# Check formatting without changing files (use in CI)
terraform fmt -check

# Format recursively through subdirectories
terraform fmt -recursive
```

> 💡 **Tip:** Run `terraform fmt` before every commit. Add `terraform fmt -check` to your CI pipeline to reject unformatted code. This keeps the codebase consistent across engineers.

> 📌 **Remember:** HCL is not a general-purpose programming language. It has no loops in the traditional sense (use `for_each` and `for` expressions), no if/else blocks (use ternary), and no functions you can define. For complex logic, you need to think in HCL's declarative model.
===
---
term: Infracost
slug: infracost
cluster: terraform
---
Infracost is an open-source tool that estimates the monthly cloud cost of a Terraform plan before you apply it — showing a cost breakdown per resource and the cost difference between your current and proposed infrastructure.

+++
## What Is Infracost?

Infracost is a command-line tool that reads your Terraform plan and tells you, in real currency, how much the infrastructure you are about to create will cost per month — before you ever run `apply`. It works by parsing the resources in your plan and matching them against live cloud provider pricing.

Imagine being able to see the total bill on a receipt before you actually buy anything, instead of finding out at the end of the month when the credit card statement arrives. That is exactly the gap Infracost closes for infrastructure changes.

At Meesho, an engineer once submitted a pull request to "right-size" a Kafka cluster for better throughput — changing the instance type from `r6g.xlarge` to `r6g.4xlarge` across nine brokers. The Terraform diff looked like a one-line change. Infracost's comment on the PR showed it would add roughly four lakh rupees a month to the AWS bill. The PR was revised to scale only the brokers that actually needed it, catching the cost impact before a single dollar was spent — not after the next invoice.

### How Infracost Works

```text
+------------------------------------------+
| terraform plan -out=plan.tfplan           |
+------------------------------------------+
                |
                v
+------------------------------------------+
| infracost breakdown --path=plan.tfplan     |
| reads every resource in the plan           |
+------------------------------------------+
                |
                v
+------------------------------------------+
| Queries Infracost's pricing API (built     |
| from AWS/GCP/Azure public pricing data)    |
+------------------------------------------+
                |
                v
+------------------------------------------+
| Prints a per-resource monthly cost table   |
| and a total estimated monthly cost         |
+------------------------------------------+
```

### infracost breakdown — Total Cost Estimate

```bash
# Generate a Terraform plan file first
terraform plan -out=plan.tfplan

# Ask Infracost to break down the cost of that exact plan
infracost breakdown --path=plan.tfplan

# Example output:
# NAME                                MONTHLY QTY  UNIT      MONTHLY COST
# aws_instance.app[0]
# ├─ Instance usage (Linux/UNIX, on-demand, t3.large)
# │                                        730  hours        $60.74
# aws_db_instance.main
# ├─ Database instance (on-demand, db.r6g.large)
# │                                        730  hours        $233.60
#
# OVERALL TOTAL                                              $294.34
```

### infracost diff — Cost Difference for a PR

This is the command most teams actually run in CI — it shows only what is CHANGING, not the entire infrastructure's cost:

```bash
infracost diff --path=plan.tfplan --compare-to=infracost-base.json

# Example output:
# Project: payments-infra
# ~ aws_db_instance.main
#     +$155.20 ($78.40 -> $233.60)   <-- this line is what gets posted on the PR
#
# Monthly cost change: +$155.20 (+198%)
```

### GitHub Actions Integration

```yaml
# .github/workflows/infracost.yml
- name: Setup Infracost
  uses: infracost/actions/setup@v3
  with:
    api-key: ${{ secrets.INFRACOST_API_KEY }}

- name: Generate Infracost diff
  run: |
    infracost diff --path=. \
      --format=json \
      --out-file=infracost-diff.json

- name: Post Infracost comment
  uses: infracost/actions/comment@v3
  with:
    path: infracost-diff.json
    behavior: update   # updates the same comment instead of spamming a new one per push
```

### Supported Resources and Limitations

> Tip from a senior engineer: Infracost covers the most common billable resources extremely well — EC2, RDS, S3, Lambda, EKS, and their GCP/Azure equivalents. It does NOT account for usage-based costs that depend on runtime behavior, like actual S3 data transfer volume or Lambda invocation counts — those numbers don't exist until the resource is actually used. Treat Infracost's number as the cost of the infrastructure shape, not a guarantee of the final bill.

### Cost Policies

Some teams set a threshold and fail the CI pipeline if a PR crosses it:

```bash
# Fails the pipeline if monthly cost increases by more than $500
infracost diff --path=plan.tfplan | infracost comment --policy-fail-on-percentage=20
```

### Quick Reference

| Command | What It Does |
| :--- | :--- |
| `infracost breakdown --path=<plan>` | Shows total estimated monthly cost |
| `infracost diff --path=<plan> --compare-to=<base>` | Shows cost CHANGE vs a baseline |
| `infracost comment` | Posts the cost diff as a PR/MR comment |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `No resources found in plan` | Plan file path wrong, or plan has zero changes | Verify the `--path` points at the actual `.tfplan` or plan JSON file |
| Cost shows as `$0.00` for a known resource | Resource type not yet supported in Infracost's pricing catalog | Check Infracost's supported resources list, fall back to manual estimate |
| `Invalid API key` | Missing or expired `INFRACOST_API_KEY` | Regenerate the key from the Infracost dashboard and update the CI secret |
| Diff comment not appearing on PR | CI token lacks PR comment permission | Check that the workflow's GitHub token has `pull-requests: write` permission |
===
---
term: Input Variable
slug: terraform-variable
cluster: terraform
---
A Terraform input variable is a parameter that makes a module or configuration reusable by letting callers pass in different values at runtime. Variables are declared with a variable block and can have a type, default value, description, and validation rules.

+++
## What Is a Terraform Input Variable?

A Terraform input variable is the way you parameterise your configuration. Instead of hardcoding `"ap-south-1"` in ten places, you declare it once as `variable "aws_region"` and reference it everywhere as `var.aws_region`. When you want to change the region, you change one value — not ten.

Think of variables as the blanks in a template. Your Terraform configuration is the template — write it once. The `.tfvars` file fills in the blanks differently for dev, staging, and production.

At Zerodha, the same Terraform configuration provisions the payments API infrastructure in three environments. The only difference between environments is the variable values: smaller instances in dev, larger in prod, deletion protection off in dev, on in prod. Variables make this zero-duplication.

```text
+------------------------------------------+
| dev.tfvars                               |
| environment     = "dev"                  |
| instance_type   = "t3.micro"             |
+------------------------------------------+
                    |
+------------------------------------------+
| prod.tfvars                              |
| environment     = "prod"                 |
| instance_type   = "t3.large"            |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| variable "environment" { type = string } |
| variable "instance_type" { type = string}|
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| resource "aws_instance" "app" {          |
|   instance_type = var.instance_type      |
| }                                        |
+------------------------------------------+
```

### Declaring Variables

Every variable must be declared in a `variable` block before it can be used:

```hcl
# variables.tf

# Minimum declaration — just a name and type
variable "aws_region" {
  type = string
}

# Full declaration — best practice
variable "environment" {
  description = "Deployment environment — controls naming, sizing, and protection"
  type        = string
  default     = "dev"   # used if no value is provided by the caller

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Must be dev, staging, or prod."
  }
}
```

### Variable Types

```hcl
# Primitive types
variable "region"      { type = string }   # "ap-south-1"
variable "port"        { type = number }   # 8080
variable "enable_logs" { type = bool   }   # true or false

# Collection types
variable "azs" {
  type    = list(string)
  default = ["ap-south-1a", "ap-south-1b"]
}

variable "instance_types" {
  type = map(string)
  default = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}

variable "allowed_ports" {
  type    = set(number)   # set = no duplicates
  default = [80, 443, 8080]
}

# Structural types — named attributes with different types
variable "database" {
  type = object({
    engine        = string
    instance_class = string
    storage_gb    = number
    multi_az      = bool
  })
  default = {
    engine        = "postgres"
    instance_class = "db.t3.medium"
    storage_gb    = 20
    multi_az      = false
  }
}

# List of objects — for dynamic blocks
variable "ingress_rules" {
  type = list(object({
    port        = number
    description = string
    cidr_blocks = list(string)
  }))
  default = []
}

# any — Terraform infers the type from the value
variable "flexible" {
  type = any
}
```

### Variable Validation

```hcl
variable "project_name" {
  type = string

  # Multiple validation blocks are allowed
  validation {
    condition     = can(regex("^[a-z0-9-]+$", var.project_name))
    error_message = "Project name: only lowercase letters, numbers, hyphens."
  }

  validation {
    condition     = length(var.project_name) <= 20
    error_message = "Project name must be 20 characters or fewer."
  }
}

variable "vpc_cidr" {
  type = string
  validation {
    # can() returns true if the expression succeeds without error
    condition     = can(cidrnetmask(var.vpc_cidr))
    error_message = "Must be a valid CIDR block (e.g., 10.0.0.0/16)."
  }
}
```

### Sensitive Variables

```hcl
variable "db_password" {
  description = "Database master password — pass via TF_VAR_db_password env var"
  type        = string
  sensitive   = true   # value is hidden in plan output and logs

  # IMPORTANT: sensitive = true hides the value in terminal output
  # It does NOT prevent the value being stored in the state file
  # Always use an encrypted remote backend with restricted access
}
```

### Referencing Variables

```hcl
resource "aws_instance" "app" {
  # Reference with var.<name>
  instance_type = var.instance_type

  # Access list item
  availability_zone = var.azs[0]

  # Access map value
  instance_type = var.instance_types[var.environment]

  # Access object attribute
  tags = { Engine = var.database.engine }
}
```

### Passing Values to Variables

```bash
# 1. Default value in variable block — used if nothing else provided
# 2. terraform.tfvars (auto-loaded if it exists)
# 3. *.auto.tfvars (auto-loaded, alphabetical order)
# 4. -var-file flag
terraform plan -var-file=prod.tfvars

# 5. TF_VAR_ environment variables
export TF_VAR_db_password="S3cr3tP@ss"
export TF_VAR_environment="prod"

# 6. -var flag — highest priority, overrides everything
terraform plan -var="environment=prod" -var="instance_type=t3.large"
```

### Troubleshooting Variables

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error: No value for required variable` | Variable has no default and no value was provided | Add a `default` or pass a value via tfvars or -var |
| `Error: Invalid value for variable` | Validation condition returned false | Read the error_message in the validation block |
| `Error: Variables not allowed` | Using var.x inside a backend block | Backend blocks cannot use variables — hardcode or use partial config |
| `Error: Unsupported attribute "x"` | Wrong key name in object type | Check the object type definition |
| Value shows `(sensitive value)` in plan | Variable has sensitive = true | Expected — use terraform output -raw to read sensitive outputs |

> 📌 **Remember:** Variable declarations in `variable {}` blocks are like function signatures — they define what can be passed. Values in `.tfvars` files or `TF_VAR_` env vars are like function arguments — they provide the actual data.

> 🔴 **Common Mistake:** Putting database passwords in `terraform.tfvars` and committing it to Git. Anyone with repo access then has the production database password. Use `TF_VAR_` environment variables for all secrets, or read them from AWS Secrets Manager at apply time.
===
---
term: Local Value
slug: terraform-locals
cluster: terraform
---
A Terraform local value is a named expression that you compute once and reuse throughout a configuration without repeating the calculation. Locals are like constants or intermediate variables — they are not input parameters and cannot be set by callers.

+++
## What Is a Terraform Local Value?

A local value is scratch paper. You write a calculation once — like `"${var.project}-${var.environment}"` — give it a name (`name_prefix`), and reference that name everywhere you need the result instead of repeating the calculation.

Locals are the DRY (Don't Repeat Yourself) principle for Terraform expressions. If you find yourself writing the same expression in three resource blocks, that expression belongs in a local.

At Swiggy, the infrastructure team uses a single `common_tags` local that applies consistently to every resource. When the cost accounting team needs a new tag, one line changes in the locals block — not sixty lines across sixty resources.

```text
+------------------------------------------+
| Without locals — expression repeated:    |
| bucket = "swiggy-${var.env}-data"        |  <- in S3 resource
| name   = "swiggy-${var.env}-app"         |  <- in EC2 resource
| id     = "swiggy-${var.env}-rds"         |  <- in RDS resource
| 3 places to update when naming changes   |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| With locals — computed once:             |
| locals {                                 |
|   prefix = "swiggy-${var.environment}"   |
| }                                        |
| bucket = "${local.prefix}-data"          |
| name   = "${local.prefix}-app"           |
| id     = "${local.prefix}-rds"           |
| 1 place to update                        |
+------------------------------------------+
```

### Locals Block Syntax

```hcl
# locals.tf — or add locals block anywhere in .tf files
# All locals in one block are evaluated together

locals {
  # ── String construction ────────────────────────────────────────────────
  name_prefix = "${var.project}-${var.environment}"   # swiggy-payments-prod

  # ── Tagging ───────────────────────────────────────────────────────────
  # Define once, use on every resource
  common_tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
    Repository  = "github.com/swiggy/infrastructure"
    CostCenter  = "platform-${var.environment}"
  }

  # ── Conditional logic ──────────────────────────────────────────────────
  is_production   = var.environment == "prod"
  instance_type   = local.is_production ? "t3.large" : "t3.micro"
  backup_retention = local.is_production ? 30 : 3
  multi_az        = local.is_production

  # ── Map lookups ────────────────────────────────────────────────────────
  # Look up instance type for the current environment
  ec2_size = lookup(var.instance_types_map, var.environment, "t3.micro")

  # ── Computed names ──────────────────────────────────────────────────────
  # Locals CAN reference other locals in the same block
  s3_bucket_name = "${local.name_prefix}-data-${data.aws_caller_identity.current.account_id}"
  rds_id         = "${local.name_prefix}-postgres"
  sg_name        = "${local.name_prefix}-app-sg"
  log_group      = "/aws/${data.aws_region.current.name}/${local.name_prefix}/app"

  # ── List manipulation ──────────────────────────────────────────────────
  az_count = length(data.aws_availability_zones.available.names)
  azs      = slice(data.aws_availability_zones.available.names, 0, 2)

  # Flatten list of lists into one list
  all_private_cidrs = flatten([var.private_subnet_cidrs, var.db_subnet_cidrs])

  # ── Map operations ──────────────────────────────────────────────────────
  # Merge common tags with resource-specific tags
  rds_tags = merge(local.common_tags, {
    Name      = local.rds_id
    Component = "database"
    Engine    = "postgres"
  })
}
```

### Using Locals in Resources

```hcl
# main.tf — locals keep resource blocks clean and DRY

resource "aws_s3_bucket" "data" {
  bucket = local.s3_bucket_name   # computed once in locals
  tags   = local.common_tags      # map from locals — not repeated here
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = local.instance_type   # conditional — large in prod, micro in dev

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-app"
  })
}

resource "aws_db_instance" "main" {
  identifier      = local.rds_id
  multi_az        = local.multi_az         # true in prod, false in dev
  backup_retention_period = local.backup_retention
  tags            = local.rds_tags
}
```

### Locals vs Variables — When to Use Which

```text
+------------------------------------------+
| Use VARIABLES when:                      |
| - The caller needs to set the value      |
| - The value differs per environment      |
| - Example: instance_type, environment,   |
|   db_password, project_name              |
+------------------------------------------+

+------------------------------------------+
| Use LOCALS when:                         |
| - Value is computed from other values    |
| - Not settable by the caller             |
| - Used in more than one place            |
| - Example: name_prefix, common_tags,     |
|   is_production, s3_bucket_name          |
+------------------------------------------+
```

### Advanced Locals Patterns

```hcl
locals {
  # For expressions inside locals
  upper_envs = [for env in ["dev", "staging", "prod"] : upper(env)]

  # Convert list to set for for_each
  environment_set = toset(["dev", "staging", "prod"])

  # Complex conditional
  log_level = (
    var.environment == "prod" ? "warn" :
    var.environment == "staging" ? "info" :
    "debug"   # dev
  )

  # Build IAM policy ARNs dynamically
  ssm_policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"

  # CIDR math
  public_subnets = [
    for i in range(2) : cidrsubnet(var.vpc_cidr, 8, i + 1)
  ]
  # Result: ["10.0.1.0/24", "10.0.2.0/24"] when vpc_cidr = "10.0.0.0/16"
}
```

### Troubleshooting Locals

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error: Cycle: local.x -> local.y -> local.x` | Two locals referencing each other in a loop | Restructure — one must not depend on the other |
| `Error: local.x is not defined` | Typo in local name or missing declaration | Check spelling in locals block |
| `local.x` returns wrong type | Expression result type mismatch | Use `tostring()`, `tolist()`, or `toset()` for type coercion |
| Large locals block is hard to read | All locals in one block | Split into multiple locals blocks — they can appear anywhere in .tf files |

> 💡 **Tip:** Add a comment above each local explaining why it exists — not what it computes. `# common tags applied to every resource` is more useful than `# tags map` as a comment on the `common_tags` local.

> 📌 **Remember:** Locals cannot be set by callers. If a value needs to be configurable by the person running Terraform (or a CI/CD pipeline), it must be a variable. If it is computed internally from other values, it is a local.
===
---
term: Module Source
slug: terraform-module-source
cluster: terraform
---
The source argument in a Terraform module block tells Terraform where to find the module code — a local relative path, a Terraform Registry address, a GitHub URL, or a private registry. The source determines how Terraform downloads and versions the module.

+++
## What Is a Terraform Module Source?

The `source` argument is the address inside a `module` block that tells Terraform exactly where to go and fetch the module's code from. It is the only required argument in any module call — without it, Terraform has no idea what you are trying to use.

Think of `source` like the address line on a delivery — it can point to a folder right next to your code, a published package in a public catalog, or a specific commit in a private company repository. Each format has its own rules for versioning.

At Zerodha, the security team maintains a private Git repository of approved modules — `terraform-security-baseline`. Every team's root module must source its IAM role module from that one repository and pin it to a tag. This is how the security team enforces that nobody accidentally creates an IAM role with `*` permissions — the approved module simply does not allow it.

### Local Path Source

Used when the module lives inside the same repository as the code calling it. Always starts with `./` or `../`:

```hcl
module "vpc" {
  source = "./modules/vpc"   # relative to the calling .tf file's directory
}

module "shared_tags" {
  source = "../../shared-modules/tags"   # going up two directories first
}
```

Local sources do not support a `version` argument — there is nothing to version. Whatever is in that folder right now is what gets used.

### Terraform Registry Source

The public registry uses a short three-part address: `<NAMESPACE>/<NAME>/<PROVIDER>`. This is the format you see for community modules like `terraform-aws-modules`:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"   # namespace / name / provider
  version = "~> 5.0"                          # registry modules SHOULD always pin a version
}
```

### GitHub / Git Source

For modules hosted directly on GitHub or any Git server, prefix with `git::` and the full clone URL. Use `?ref=` to pin to a tag, branch, or commit SHA:

```hcl
module "ecs_service" {
  source = "git::https://github.com/swiggy-platform/tf-modules.git?ref=v3.1.0"
  #                                                                ^^^^^^^^^^^
  #                                              tag, branch, or full commit SHA
}

# Pulling a module from a SUBDIRECTORY inside a larger repo — use a double slash
module "vpc" {
  source = "git::https://github.com/swiggy-platform/tf-modules.git//networking/vpc?ref=v3.1.0"
  #                                                                ^^ subdirectory path after //
}

# Pinning to a specific commit SHA instead of a tag — useful for maximum reproducibility
module "rds" {
  source = "git::https://github.com/swiggy-platform/tf-modules.git//database?ref=a1b2c3d4"
}
```

### Tag vs Branch vs Commit — Which Should You Pin To?

> Tip from a senior engineer: never, ever point `ref=` at `main` or `master` in a production root module. A teammate can merge a breaking change to that branch at 2pm and your `terraform init -upgrade` at 3pm silently pulls it in.

| Pin Type | Stability | When to Use |
| :--- | :--- | :--- |
| Git tag (`ref=v2.1.0`) | Highest — tags do not move | Production root modules — always |
| Commit SHA (`ref=a1b2c3d`) | Highest — exact snapshot | When you need byte-for-byte reproducibility |
| Branch (`ref=main`) | Lowest — moves underneath you | Only inside the module repo's own CI testing |

### Private Registry Source

Terraform Cloud and Terraform Enterprise host private registries with a four-part address that includes your organisation's hostname:

```hcl
module "payments_vpc" {
  source  = "app.terraform.io/phonepay-org/vpc/aws"
  #          ^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^
  #          private registry  organisation namespace
  version = "1.4.2"
}
```

### SSH Source for Private Git Repos

If your company's Git server requires SSH authentication instead of HTTPS tokens, use the `git::` prefix with an SSH URL:

```hcl
module "internal_module" {
  source = "git::ssh://git@github.com/cred-platform/tf-modules.git//iam-role?ref=v1.0.0"
}
```

This requires your CI runner or laptop to already have an SSH key registered with access to that repository.

### Quick Reference

| Source Format | Example | Supports `version`? |
| :--- | :--- | :--- |
| Local path | `./modules/vpc` | No |
| Public registry | `terraform-aws-modules/vpc/aws` | Yes |
| Git (HTTPS) | `git::https://github.com/org/repo.git?ref=v1.0.0` | No — use `ref` instead |
| Git (SSH) | `git::ssh://git@github.com/org/repo.git?ref=v1.0.0` | No — use `ref` instead |
| Private registry | `app.terraform.io/org/module/provider` | Yes |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error downloading module` | Git URL typo or no network access | Double-check the exact clone URL and your VPN/runner network access |
| `Module source has changed` | Source string was edited | Run `terraform init` again — Terraform refuses to proceed silently |
| `git exited with 128` | SSH key not authorized for the repo | Add your deploy key or personal key to the Git server |
| `Could not find module` in registry | Wrong namespace/name/provider order | Re-check the exact three-part address on registry.terraform.io |
===
---
term: Output Value
slug: terraform-output
cluster: terraform
---
A Terraform output value exposes specific attributes from your infrastructure after an apply — like an EC2 instance's IP address or an S3 bucket's name. Outputs are printed to the terminal after apply and can be read by other Terraform configurations through remote state data sources.

+++
## What Is a Terraform Output Value?

A Terraform output value is how your configuration shares information with the outside world. After `terraform apply` creates resources, outputs print the values you care about — the RDS endpoint to put in your application config, the S3 bucket name to set as an environment variable, the VPC ID for another Terraform configuration to reference.

Think of outputs as the return values of your Terraform configuration. Just as a function returns a value for its caller to use, an output makes an infrastructure attribute available for humans and other systems to consume.

At Hotstar, the networking team's Terraform configuration outputs the VPC ID and subnet IDs. The platform team's configuration reads those outputs via `terraform_remote_state` to know where to place EC2 instances — without duplicating or hardcoding any IDs.

```text
+------------------------------------------+
| resource "aws_db_instance" "main" {      |
|   identifier = "hotstar-prod-postgres"   |
| }                                        |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| output "rds_endpoint" {                  |
|   value = aws_db_instance.main.address   |
| }                                        |
+------------------------------------------+
                    |
        +-----------+-----------+
        |                       |
        v                       v
+---------------+   +---------------------------+
| Terminal      |   | Other Terraform config    |
| after apply:  |   | data "terraform_remote_   |
| rds_endpoint  |   | state" "network" {}       |
| = "abc.rds.." |   | data.terraform_remote_    |
|               |   | state.network.outputs     |
|               |   | .rds_endpoint             |
+---------------+   +---------------------------+
```

### Declaring Outputs

```hcl
# outputs.tf

# Basic string output
output "s3_bucket_name" {
  description = "S3 bucket name — set as APP_DATA_BUCKET environment variable"
  value       = aws_s3_bucket.app_data.id   # .id is the bucket name for S3
}

# ARN output — for use in IAM policies
output "s3_bucket_arn" {
  description = "S3 bucket ARN — reference in IAM policy resource fields"
  value       = aws_s3_bucket.app_data.arn
}

# Sensitive output — hidden in terminal, requires explicit flag to read
output "db_connection_string" {
  description = "Full PostgreSQL connection string"
  value       = "postgres://${aws_db_instance.main.username}@${aws_db_instance.main.endpoint}/${aws_db_instance.main.db_name}"
  sensitive   = true
}

# Map output — group related values
output "database" {
  description = "Database connection parameters for application configuration"
  value = {
    host     = aws_db_instance.main.address
    port     = aws_db_instance.main.port
    name     = aws_db_instance.main.db_name
    endpoint = aws_db_instance.main.endpoint
  }
}

# List output — from count or for_each resources
output "private_subnet_ids" {
  description = "Private subnet IDs — use in RDS subnet groups and EC2 placement"
  value       = aws_subnet.private[*].id
}

# Computed output — derived from resource attributes
output "app_url" {
  description = "Application URL — add this to your DNS records"
  value       = "https://${aws_lb.main.dns_name}"
}
```

### Reading Outputs

```bash
# Print all outputs after apply
terraform output

# Print one specific output (with type info and quotes)
terraform output rds_endpoint

# Print raw value — no quotes, for use in shell scripts
RDS_HOST=$(terraform output -raw rds_endpoint)
echo "Database host: $RDS_HOST"

# Print all outputs as machine-readable JSON
terraform output -json

# Read a sensitive output — requires -raw or -json
terraform output -raw db_connection_string

# Use output in a script
BUCKET=$(terraform output -raw s3_bucket_name)
aws s3 cp myfile.txt s3://$BUCKET/
```

### Outputs Between Configurations (Remote State)

Outputs are the mechanism for sharing infrastructure data between separate Terraform configurations:

```hcl
# networking/outputs.tf — networking team exposes VPC details
output "vpc_id" {
  value = aws_vpc.main.id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}
```

```hcl
# compute/main.tf — platform team reads networking outputs via remote state
data "terraform_remote_state" "networking" {
  backend = "s3"
  config = {
    bucket = "razorpay-terraform-state"
    key    = "prod/networking/terraform.tfstate"
    region = "ap-south-1"
  }
}

resource "aws_instance" "app" {
  subnet_id = data.terraform_remote_state.networking.outputs.private_subnet_ids[0]
  # No hardcoded subnet IDs — always current from the networking state
}
```

### Output Formatting Tips

```hcl
# Output that includes computed expression
output "s3_console_url" {
  description = "Direct link to the S3 bucket in the AWS console"
  value       = "https://s3.console.aws.amazon.com/s3/buckets/${aws_s3_bucket.data.id}"
}

# Output structured connection info as a JSON-friendly map
output "app_config" {
  description = "Environment variables to set in the application"
  value = {
    DB_HOST     = aws_db_instance.main.address
    DB_PORT     = tostring(aws_db_instance.main.port)
    S3_BUCKET   = aws_s3_bucket.data.id
    AWS_REGION  = data.aws_region.current.name
    ENVIRONMENT = var.environment
  }
}
```

### Troubleshooting Outputs

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error: Output refers to an undeclared resource` | Typo in resource address | Check resource type and name spelling |
| Output shows `(sensitive value)` | Output has `sensitive = true` | Use `terraform output -raw <name>` |
| `Error: Unsupported attribute` | Wrong attribute name on resource | Check provider docs for valid attributes |
| Output missing after apply | Output block not in any .tf file | Add output block to outputs.tf and reapply |
| Remote state output not found | Spelling mismatch between configs | Check exact output name in source config |

> 💡 **Tip:** Add `terraform output -json` at the end of your CI/CD apply step and store the JSON as a build artifact. Downstream pipelines can read infrastructure values without re-running Terraform.

> 🔴 **Common Mistake:** Outputting sensitive values without `sensitive = true`. Database passwords and connection strings will be printed to the terminal and logged in CI/CD unless marked sensitive. Always mark outputs that contain secrets.
===
---
term: Remote State
slug: terraform-remote-state
cluster: terraform
---
Terraform remote state stores the terraform.tfstate file on a shared backend — like AWS S3 or Terraform Cloud — instead of on a local disk. Remote state allows a whole team to share infrastructure state safely and enables one Terraform configuration to read outputs from another.

+++
## What Is Terraform Remote State?

The state file is Terraform's memory. It records every resource Terraform has ever created — the EC2 instance ID, the S3 bucket name, the RDS endpoint. Without it, Terraform has no idea what exists in the real world.

By default, that memory lives in a file called `terraform.tfstate` on the laptop of whoever ran `terraform apply` last. That works fine when you are the only engineer. The moment a second engineer joins, you have a problem — they have a different state file, or no state file at all. Two engineers working against different state files is how infrastructure gets duplicated, orphaned, or broken.

Remote state solves this by moving the state file off individual laptops and into a shared, durable location that every engineer and every CI/CD pipeline reads from and writes to.

At Zerodha, the infrastructure team keeps state in an S3 bucket in ap-south-1. Every engineer runs `terraform plan` against the same state. Every CI/CD pipeline applies against the same state. Nobody can accidentally work against a stale local copy.

```text
+------------------------------------------+
| WITHOUT remote state (dangerous)         |
|                                          |
| Engineer A laptop: terraform.tfstate     |
| Engineer B laptop: terraform.tfstate     |
| CI/CD pipeline:    no state file         |
| Result: three different views of         |
| infrastructure, conflicts guaranteed     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| WITH remote state (safe)                 |
|                                          |
| Engineer A ---+                          |
| Engineer B ---+---> S3 terraform.tfstate |
| CI/CD      ---+                          |
| Result: one shared source of truth       |
+------------------------------------------+
```

### Setting Up Remote State on AWS S3

You need two AWS resources before configuring remote state: an S3 bucket to store the state file, and a DynamoDB table to handle locking (covered in the State Lock glossary term).

```hcl
# bootstrap/main.tf
# Create these resources ONCE manually or with a separate bootstrap config
# Never store the state of your state bucket in itself

resource "aws_s3_bucket" "terraform_state" {
  bucket = "razorpay-terraform-state-ap-south-1"   # must be globally unique

  # Prevent accidental deletion of this critical bucket
  lifecycle {
    prevent_destroy = true
  }
}

# Enable versioning — recover any previous state file version if corruption occurs
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Encrypt state at rest — state files contain sensitive values in plaintext
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"   # KMS for state — stronger than AES256
    }
  }
}

# Block all public access — state files must never be public
resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# DynamoDB table for state locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"   # no capacity planning needed
  hash_key     = "LockID"            # exact key name Terraform expects

  attribute {
    name = "LockID"
    type = "S"   # string
  }
}
```

### Configuring the Backend

Once the S3 bucket and DynamoDB table exist, add the backend block to your Terraform configuration:

```hcl
# versions.tf
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "razorpay-terraform-state-ap-south-1"
    key            = "prod/payments-api/terraform.tfstate"   # path inside the bucket
    region         = "ap-south-1"
    dynamodb_table = "terraform-state-lock"   # enables locking
    encrypt        = true                     # encrypt the state file at rest
  }
}
```

The `key` argument is the path inside the bucket where Terraform stores the state file. Use a hierarchy that reflects your organisation:

```text
s3://razorpay-terraform-state-ap-south-1/
  prod/
    payments-api/terraform.tfstate
    notifications/terraform.tfstate
    shared-networking/terraform.tfstate
  staging/
    payments-api/terraform.tfstate
  dev/
    payments-api/terraform.tfstate
```

### Running terraform init After Adding a Backend

After adding the backend block for the first time, run `terraform init`. Terraform detects the new backend and offers to migrate any existing local state to S3:

```bash
terraform init

# Initializing the backend...
# Do you want to copy existing state to the new backend?
#   Pre-existing state was found while migrating the previous backend.
#   Would you like to copy this state to the new backend?
#   Enter a value: yes
#
# Successfully configured the backend "s3"!
# Terraform will automatically use this backend unless the backend
# configuration changes.
```

### Reading Remote State From Another Configuration

The most powerful feature of remote state is cross-configuration references. The networking team's Terraform configuration outputs the VPC ID. The compute team's configuration reads that output without needing to hardcode or duplicate the value.

```hcl
# In the networking configuration — outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}
```

```hcl
# In the compute configuration — reads networking outputs via remote state
data "terraform_remote_state" "networking" {
  backend = "s3"
  config = {
    bucket = "razorpay-terraform-state-ap-south-1"
    key    = "prod/shared-networking/terraform.tfstate"
    region = "ap-south-1"
  }
}

resource "aws_instance" "app" {
  # Reference the VPC output from the networking team's state
  subnet_id = data.terraform_remote_state.networking.outputs.private_subnet_ids[0]
  # No hardcoded subnet ID — always reads the current value from state
}
```

### Troubleshooting Remote State

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `NoSuchBucket: The specified bucket does not exist` | S3 bucket not created yet | Create the bucket before running `terraform init` |
| `AccessDenied` on S3 | IAM permissions missing | Add `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket` |
| `ResourceNotFoundException` on DynamoDB | Lock table not created | Create the DynamoDB table with `LockID` as partition key |
| `Error: Backend configuration changed` | Backend block was modified | Run `terraform init -reconfigure` |
| `Error: Failed to read state` | State file corrupted | Restore from S3 versioned backup |

> 📌 **Remember:** The S3 bucket for state must exist before you run `terraform init` with the backend configured. You cannot use Terraform to create the bucket that stores its own state — bootstrap it manually or with a separate one-time script.

> 🔴 **Common Mistake:** Putting the backend configuration in a `terraform.tfvars` file or using variables inside the backend block. Backend blocks cannot use variables — all values must be hardcoded literals or passed via `-backend-config` flags.
===
---
term: State Lock
slug: terraform-state-lock
cluster: terraform
---
A Terraform state lock prevents multiple terraform apply operations from running against the same state file simultaneously. When one engineer runs terraform apply, the state is locked — any other apply attempt waits or fails until the lock is released.

+++
## What Is a Terraform State Lock?

Imagine two engineers at Swiggy both notice the same infrastructure issue at 9am on Monday. Both run `terraform apply` at almost the same time. Both see a clean plan. Both hit enter. Without locking, both applies run simultaneously — both read the same state, both make changes, both write back a new state file. The second write overwrites the first. Resources get created twice. State ends up describing infrastructure that does not match reality. Nobody knows what actually exists.

A state lock prevents exactly this. The moment an apply starts, Terraform writes a lock record to DynamoDB. Any other `terraform apply` that tries to start reads that lock record and waits — or fails with a clear error explaining who holds the lock and when they acquired it.

```text
+------------------------------------------+
| Engineer A runs terraform apply          |
| Lock acquired: LockID written to DynamoDB|
+------------------------------------------+
                    |
        +-----------+-----------+
        |                       |
        v                       v
+------------------+   +-------------------+
| Engineer A       |   | Engineer B        |
| Apply proceeds   |   | terraform apply   |
| normally         |   | Error: state is   |
|                  |   | locked by A since |
|                  |   | 09:03:14 UTC      |
+------------------+   +-------------------+
        |
        v
+------------------------------------------+
| Apply complete                           |
| Lock released: LockID deleted from table |
| Engineer B can now run apply             |
+------------------------------------------+
```

### How Locking Works with S3 and DynamoDB

When using the S3 backend with DynamoDB, Terraform performs these steps:

1. Before apply starts: write a lock item to DynamoDB with key `LockID = <bucket>/<key>`
2. If that item already exists: another process holds the lock — fail or wait
3. During apply: the lock item stays in DynamoDB
4. After apply completes (success or failure): delete the lock item

The lock item contains who holds it, when they acquired it, and what operation they are running — visible if you look in the DynamoDB table directly.

```bash
# What a lock looks like when another apply is running
terraform apply

# Error: Error acquiring the state lock
#
# Error message: ConditionalCheckFailedException: The conditional request failed
# Lock Info:
#   ID:        8a3c2f91-4b5d-4e6f-9a2b-1c3d4e5f6a7b
#   Path:      razorpay-terraform-state-ap-south-1/prod/payments-api/terraform.tfstate
#   Operation: OperationTypeApply
#   Who:       priya@razorpay.com
#   Version:   1.6.3
#   Created:   2024-01-15 09:03:14.782341 +0000 UTC
#   Info:
#
# Terraform acquires a state lock to protect the state from being written
# by multiple users at the same time. Please resolve the issue above and try
# again. For most commands, you can disable locking with the "-lock=false"
# flag, but this is not recommended.
```

### Breaking a Stuck Lock

Sometimes a lock is left behind — the engineer's laptop died mid-apply, the CI/CD runner was killed, or the network dropped. The lock item stays in DynamoDB but nobody is actually running an apply.

Before breaking a lock, verify that no apply is actually running:

```bash
# Check who holds the lock — look at the Created timestamp
# If it is hours or days old and you confirmed no apply is running, break it

terraform force-unlock <LOCK-ID>
# The LOCK-ID is the ID shown in the error message above
# Example:
terraform force-unlock 8a3c2f91-4b5d-4e6f-9a2b-1c3d4e5f6a7b

# Terraform will ask for confirmation:
# Do you really want to force-unlock?
#   Terraform will remove the lock on the remote state.
#   This will allow local Terraform commands to modify this state, even though it
#   may still be used by a running Terraform process.
#   There is no undo. Only 'yes' will be accepted to confirm.
# Enter a value: yes
```

> ⚠️ **Security:** Never run `terraform force-unlock` while an apply might actually be in progress. Force-unlocking an active apply causes both applies to proceed simultaneously — exactly the race condition locking is designed to prevent. Confirm the original apply is dead before unlocking.

### DynamoDB Table Requirements

The DynamoDB table for state locking must have exactly one attribute — `LockID` as the partition key of type String. Nothing else is required.

```hcl
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"   # locks are infrequent — pay-per-request is cheapest
  hash_key     = "LockID"            # MUST be exactly "LockID" — Terraform expects this name

  attribute {
    name = "LockID"
    type = "S"
  }

  tags = {
    ManagedBy = "terraform"
    Purpose   = "terraform-state-locking"
  }
}
```

### Locking in Terraform Cloud

If you use Terraform Cloud as your backend, locking is built in — no DynamoDB table needed. Terraform Cloud handles locking automatically for every plan and apply, with a UI that shows who holds the lock and lets workspace admins force-unlock.

### Troubleshooting State Locks

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error acquiring the state lock` | Another apply is running | Wait for it to complete, or verify it is stuck and force-unlock |
| `ConditionalCheckFailedException` | DynamoDB locking conflict | Normal — another process holds the lock |
| `ResourceNotFoundException` on lock table | DynamoDB table does not exist | Create the table with `LockID` as partition key |
| `AccessDenied` on DynamoDB | Missing IAM permissions | Add `dynamodb:GetItem`, `dynamodb:PutItem`, `dynamodb:DeleteItem` |
| Lock stuck for hours | Apply crashed without releasing | Confirm no apply is running, then `terraform force-unlock <ID>` |

> 📌 **Remember:** The `-lock=false` flag disables locking entirely. Never use it in a shared team environment — it removes the only protection against simultaneous applies. It is only acceptable for read-only operations or in a single-engineer local setup.
===
---
term: Terraform Apply
slug: terraform-apply
cluster: terraform
---
The terraform apply command executes the changes shown in a plan — creating, updating, or destroying real infrastructure to match your Terraform configuration. It updates the state file after each successful change.

+++
## What Is Terraform Apply?

Terraform apply is the command that makes real changes. It takes the plan Terraform calculated, executes each action against the cloud provider API, and updates the state file to record what was created. Everything before apply is just reading and planning — apply is where infrastructure actually changes.

At Swiggy, `terraform apply` only runs from a CI/CD pipeline after a pull request is reviewed and approved. No engineer runs apply directly from a laptop against production.

### Running Terraform Apply

```bash
# Interactive apply — shows plan, asks for confirmation
terraform apply

# Apply a saved plan file — no re-evaluation, no confirmation prompt
terraform apply tfplan.binary

# Non-interactive apply — skips confirmation (use in CI/CD only)
terraform apply -auto-approve

# Apply with a specific variable file
terraform apply -var-file=prod.tfvars

# Apply targeting one specific resource (use sparingly)
terraform apply -target=aws_s3_bucket.order_images
```

### What Happens During Apply

```text
+------------------------------------------+
| 1. Re-evaluate plan (unless using -out)  |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 2. Show diff and ask for confirmation    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 3. Execute changes against cloud API     |
| (parallel where dependencies allow)     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 4. Update state file after each change   |
+------------------------------------------+
```

### Apply Output

```bash
aws_s3_bucket.order_images: Creating...
aws_s3_bucket.order_images: Creation complete after 3s [id=swiggy-order-images-prod]
aws_instance.web: Creating...
aws_instance.web: Still creating... [10s elapsed]
aws_instance.web: Creation complete after 23s [id=i-0a1b2c3d4e5f]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:

instance_ip = "10.0.1.50"
bucket_arn  = "arn:aws:s3:::swiggy-order-images-prod"
```

### Partial Apply Failures

If apply fails halfway through, Terraform saves the state for everything that succeeded. The state file will not be empty — it will contain the resources that were created before the failure.

```bash
# After a partial failure:
terraform state list           # see what was created
terraform plan                 # see what still needs to be done
terraform apply                # continue — only applies remaining changes
```

### Parallelism

Terraform creates independent resources in parallel by default (10 at a time). You can control this:

```bash
# Reduce parallelism if hitting API rate limits
terraform apply -parallelism=5

# Serialize all operations (slowest, most safe)
terraform apply -parallelism=1
```

### Targeted Apply — Use With Caution

```bash
# Apply only one specific resource
terraform apply -target=aws_s3_bucket.order_images

# WARNING: -target skips dependency checks
# Only use for emergency fixes — always run a full apply after
```

> ⚠️ **Security:** Never use `-auto-approve` in production without a human review step. In CI/CD, run `terraform plan -out=tfplan` in the PR stage and `terraform apply tfplan` in the merge stage — the saved plan ensures exactly what was reviewed gets applied.

### Troubleshooting Apply

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Error: Error acquiring the state lock` | Another apply running or crashed | Wait or `terraform force-unlock <lock-id>` |
| `Error: creating S3 Bucket: BucketAlreadyExists` | Bucket name taken globally | Choose a unique bucket name |
| `Error: Unsupported argument` | Provider version mismatch | Run `terraform init -upgrade` |
| Apply succeeds but resource not visible | Resource in different region | Check provider `region` argument |

> 🔴 **Common Mistake:** Running `terraform apply` from your laptop against production with your personal AWS credentials. When the apply fails halfway and you close your laptop, the state lock may remain and block the next apply. Use CI/CD pipelines where the apply runs to completion in a controlled environment.
===
---
term: Terraform Backend
slug: terraform-backend
cluster: terraform
---
A Terraform backend defines where Terraform stores its state file and how operations like plan and apply are executed. The default backend stores state locally on disk — production teams use remote backends like S3 or Terraform Cloud to share state safely across a team.

+++
## What Is a Terraform Backend?

The backend answers two questions: where does the state file live, and where does Terraform run its operations? By default, state lives on your laptop in `terraform.tfstate`. The moment a second engineer joins your team, that stops working — you need a remote backend that everyone can access, with locking to prevent concurrent applies.

Think of the backend as the shared filing cabinet for your team's infrastructure records. The local backend is your personal desk drawer — fine when you work alone, unusable for a team.

### Local Backend (Default)

```hcl
# No backend block = local backend
# State stored at ./terraform.tfstate
# Fine for learning, bad for teams
```

### S3 Remote Backend (Standard for AWS Teams)

```hcl
# versions.tf
terraform {
  backend "s3" {
    bucket         = "razorpay-terraform-state"   # S3 bucket for state
    key            = "prod/api-service/terraform.tfstate"  # path within bucket
    region         = "ap-south-1"
    encrypt        = true                         # SSE encryption for state
    dynamodb_table = "terraform-state-lock"       # DynamoDB table for locking
  }
}
```

### Setting Up the S3 Backend Prerequisites

```bash
# Create S3 bucket with versioning
aws s3api create-bucket \
  --bucket razorpay-terraform-state \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

# Enable versioning so you can recover old state
aws s3api put-bucket-versioning \
  --bucket razorpay-terraform-state \
  --versioning-configuration Status=Enabled

# Create DynamoDB table for state locking
aws dynamodb create-table \
  --table-name terraform-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region ap-south-1
```

### Initialising a Backend

```bash
# After adding or changing the backend block:
terraform init

# Terraform will ask: "Do you want to copy existing state to the new backend?"
# Answer yes to migrate local state to S3

# If you change backend config without changing the backend type:
terraform init -reconfigure

# Migrate state from one backend to another:
terraform init -migrate-state
```

### Partial Backend Configuration

Hardcoding bucket names in the backend block makes it hard to reuse across environments. Use partial config:

```hcl
# versions.tf — only the backend type, no values
terraform {
  backend "s3" {}
}
```

```bash
# Pass values at init time — different per environment
terraform init \
  -backend-config="bucket=razorpay-terraform-state" \
  -backend-config="key=prod/payments/terraform.tfstate" \
  -backend-config="region=ap-south-1" \
  -backend-config="dynamodb_table=terraform-state-lock"
```

### Terraform Cloud Backend

```hcl
terraform {
  cloud {
    organization = "razorpay"
    workspaces {
      name = "payments-prod"
    }
  }
}
```

### Backend Comparison

| Backend | State Storage | Locking | Best For |
| :--- | :--- | :--- | :--- |
| local | Local disk | None | Solo learning only |
| s3 | AWS S3 | DynamoDB | AWS teams |
| gcs | GCP Cloud Storage | Built-in | GCP teams |
| azurerm | Azure Blob | Built-in | Azure teams |
| Terraform Cloud | Managed | Built-in | Any team, managed |

> ⚠️ **Security:** Restrict who has access to the S3 state bucket. The state file contains plaintext sensitive values. Use a bucket policy that allows only the CI/CD role and senior engineers to read the bucket directly.

> 🔴 **Common Mistake:** Putting the backend S3 bucket and DynamoDB table inside the same Terraform configuration they are used for. You cannot use Terraform to create the bucket that stores its own state. Create these resources manually or with a separate bootstrap configuration.
===
---
term: Terraform Import
slug: terraform-import
cluster: terraform
---
The terraform import command brings an existing cloud resource that was created outside of Terraform under Terraform management by adding it to the state file. After importing, Terraform can plan and apply changes to that resource without recreating it.

+++
## What Is Terraform Import?

You joined a company where the entire AWS account was built by clicking in the console over three years. There are 200 EC2 instances, 50 S3 buckets, and a VPC with 30 subnets — none of it managed by Terraform. The team wants to adopt Terraform without destroying and recreating everything.

`terraform import` is how you do it. It reads an existing cloud resource and writes its current state into the Terraform state file. Once imported, Terraform knows the resource exists. You can then write HCL that matches it, and Terraform will manage all future changes through code.

> 📌 **Remember:** `terraform import` adds the resource to state — it does NOT write the HCL configuration for you (except with the newer `-generate-config-out` flag in Terraform 1.5+). You still need to write the resource block yourself.

### The Classic Two-Step Import Process

#### Step 1 — Write the Resource Configuration

Write a resource block in your `.tf` files that matches the existing resource. You do not need every argument yet — just enough to make Terraform accept the block:

```hcl
# main.tf — write this BEFORE running terraform import
resource "aws_instance" "payments_api" {
  # Arguments will be filled in after import
  # The block just needs to exist for import to work
  ami           = "ami-0f5ee92e2d63afc18"   # fill in the real values
  instance_type = "t3.medium"

  tags = {
    Name = "razorpay-payments-api-prod"
  }
}
```

#### Step 2 — Run terraform import

```bash
# Syntax: terraform import <resource_type>.<resource_name> <real_resource_id>
terraform import aws_instance.payments_api i-0a1b2c3d4e5f6789

# aws_instance.payments_api: Importing from ID "i-0a1b2c3d4e5f6789"...
# aws_instance.payments_api: Import prepared!
#   Prepared aws_instance for import
# aws_instance.payments_api: Refreshing state... [id=i-0a1b2c3d4e5f6789]
#
# Import successful!
# The resources that were imported are shown above. These resources are now in
# your Terraform state and will henceforth be managed by Terraform.
```

#### Step 3 — Run terraform plan and Fix Mismatches

After import, run `terraform plan`. It will show differences between what you wrote in HCL and what is actually on the resource. Fix each difference:

```bash
terraform plan

# ~ aws_instance.payments_api will be updated in-place
#   ~ instance_type = "t3.medium" -> "t3.large"   <- real instance is t3.large
#   ~ monitoring = false -> true                   <- real instance has monitoring on
#
# Fix your HCL to match the real resource, then re-plan until the output is:
# No changes. Your infrastructure matches the configuration.
```

### Finding the Resource ID for Common AWS Resources

```bash
# EC2 Instance
aws ec2 describe-instances --filters "Name=tag:Name,Values=razorpay-payments-api"
# ID format: i-0a1b2c3d4e5f6789
terraform import aws_instance.payments_api i-0a1b2c3d4e5f6789

# S3 Bucket
# ID is just the bucket name
terraform import aws_s3_bucket.assets razorpay-assets-prod

# Security Group
aws ec2 describe-security-groups --filters "Name=group-name,Values=payments-api-sg"
# ID format: sg-0a1b2c3d4e5f6789
terraform import aws_security_group.payments sg-0a1b2c3d4e5f6789

# RDS Instance
# ID is the DB identifier
terraform import aws_db_instance.main razorpay-payments-postgres-prod

# IAM Role
# ID is the role name
terraform import aws_iam_role.app_role razorpay-payments-api-role

# VPC
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=razorpay-prod-vpc"
# ID format: vpc-0a1b2c3d4e5f
terraform import aws_vpc.main vpc-0a1b2c3d4e5f
```

### The New Import Block (Terraform 1.5+)

Terraform 1.5 introduced a declarative import block that lives in your `.tf` files — no CLI command needed. Import happens automatically during `terraform apply`:

```hcl
# imports.tf — declarative import (Terraform 1.5+)
import {
  to = aws_instance.payments_api
  id = "i-0a1b2c3d4e5f6789"
}

import {
  to = aws_s3_bucket.assets
  id = "razorpay-assets-prod"
}
```

### Auto-Generating HCL with -generate-config-out (Terraform 1.5+)

Terraform 1.5 can generate the HCL resource block automatically from an import block:

```bash
# Add an import block with no corresponding resource block
# Then run:
terraform plan -generate-config-out=generated.tf

# Terraform reads the real resource and writes HCL into generated.tf
# Review and clean up generated.tf — it includes every attribute
# including computed ones you do not need to specify
```

### Troubleshooting Import

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Resource already managed by Terraform` | Resource already in state | Check `terraform state list` — may already be imported |
| `Cannot import non-existent remote object` | Wrong resource ID | Verify the ID in the AWS console or CLI |
| `Error: Resource type does not support import` | Provider does not support import | Check the provider docs — not all resources are importable |
| Plan shows large diff after import | HCL does not match real resource | Run `terraform state show` to see all attributes, update HCL to match |
| `InvalidInstanceID.NotFound` | Wrong EC2 instance ID format | Must start with `i-` followed by hex characters |

> 🔴 **Common Mistake:** Running `terraform apply` immediately after import without checking the plan. If your HCL does not exactly match the real resource, apply will change the resource to match your code — potentially disabling security settings or changing production configuration.
===
---
term: Terraform Init
slug: terraform-init
cluster: terraform
---
The terraform init command initialises a Terraform working directory — downloading required provider plugins, configuring the backend, and installing module dependencies. You must run terraform init before any other Terraform command when working in a new directory or after adding a new provider or module.

+++
## What Is Terraform Init?

Terraform init is the setup command. Before Terraform can do anything — plan, apply, or even validate — it needs to download the provider plugins your configuration requires and set up the backend where state will be stored. Init does all of this in one command.

Think of it like `npm install`. Your `package.json` declares dependencies; `npm install` downloads them. Your `required_providers` block declares providers; `terraform init` downloads them.

### Running Terraform Init

```bash
# Basic init — downloads providers, configures backend, installs modules
terraform init

# Upgrade providers to latest allowed version (respects version constraints)
terraform init -upgrade

# Reinitialise without migrating state (when backend config changes)
terraform init -reconfigure

# Migrate state from old backend to new backend
terraform init -migrate-state
```

### What Init Does — Step by Step

```text
+------------------------------------------+
| 1. Read required_providers block         |
| Finds: hashicorp/aws ~> 5.0              |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 2. Download provider plugins             |
| From: registry.terraform.io              |
| To:   .terraform/providers/              |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 3. Configure backend                     |
| Sets up S3 remote state connection       |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 4. Install modules                       |
| Downloads any modules from source        |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| 5. Write .terraform.lock.hcl             |
| Locks exact provider versions + hashes   |
+------------------------------------------+
```

### The .terraform Directory

```bash
.terraform/
  providers/
    registry.terraform.io/
      hashicorp/
        aws/
          5.31.0/
            linux_amd64/
              terraform-provider-aws_v5.31.0_x5   # binary plugin
  modules/
    vpc/                  # downloaded module source
  terraform.tfstate       # backend config cache
```

```bash
# This directory should ALWAYS be in .gitignore
echo ".terraform/" >> .gitignore
```

### The Lock File

```hcl
# .terraform.lock.hcl — commit this to Git
# Records the exact provider version and platform hashes
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.31.0"
  constraints = "~> 5.0"
  hashes = [
    "h1:abc123...",   # hash for linux_amd64
    "h1:def456...",   # hash for darwin_arm64
  ]
}
```

> 📌 **Remember:** Commit `.terraform.lock.hcl` to Git. This file ensures every engineer and CI/CD pipeline downloads the exact same provider version with verified hashes. Without it, a provider upgrade could silently change behaviour for one engineer but not another.

### When to Re-run Init

```bash
# Always re-run init after:
# 1. Adding or changing a provider
# 2. Adding or changing a module source
# 3. Changing the backend configuration
# 4. Cloning the repo fresh on a new machine
# 5. Changing the required Terraform version
```

### Init in CI/CD

```yaml
# GitHub Actions example
- name: Terraform Init
  run: terraform init
  env:
    AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
    AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

# Or with OIDC (preferred — no long-lived keys)
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456789012:role/terraform-ci
    aws-region: ap-south-1

- name: Terraform Init
  run: terraform init
```

### Troubleshooting Init

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Failed to query available provider packages` | Network issue or registry down | Check internet connection; use `-plugin-dir` offline |
| `Error: Failed to install provider` | Disk full or permissions issue | Check `df -h` and directory write permissions |
| `The argument -reconfigure is deprecated` | Old Terraform version | Upgrade Terraform |
| `Inconsistent dependency lock file` | Lock file out of sync with providers block | Run `terraform init -upgrade` |
| `Backend configuration changed` | Modified backend block | Run `terraform init -reconfigure` |

> 🔴 **Common Mistake:** Running `terraform plan` or `terraform apply` in a freshly cloned repo without running `terraform init` first. Terraform will error immediately: `Error: Required plugins are not installed`. Always run `terraform init` first in any new directory or after any CI/CD clone.
===
---
term: Terraform Module
slug: terraform-module
cluster: terraform
---
A Terraform module is a container for multiple Terraform resources that are used together. Every Terraform configuration is technically a module — but the term usually refers to reusable child modules that are called from a root module to create a specific piece of infrastructure.

+++
## What Is a Terraform Module?

A Terraform module is a folder containing one or more `.tf` files that work together to create a single, reusable piece of infrastructure — like a VPC, a database, or an EKS cluster. Think of it as a recipe card: you write the recipe once, and anyone on your team can cook the same dish just by changing the ingredients — the input variables.

Here is something most beginners do not realise: every Terraform configuration you have ever written is technically a module. The folder where you run `terraform apply` is called the root module. Any folder you call from inside that root module using a `module` block is called a child module. When engineers say "write a module," they almost always mean a reusable child module.

At Swiggy, the platform team writes one module called `ecs-service` that creates an ECS task definition, a service, a target group, and the right IAM role together. Every team that needs a new microservice — orders, payments, delivery-tracking — calls that same module instead of writing 200 lines of ECS configuration from scratch. One module, fifty services, zero copy-paste bugs.

### Root Module vs Child Module

The root module is the entry point — the directory where you run Terraform commands. It usually contains a `module` block that calls one or more child modules:

```hcl
# main.tf — this is the ROOT module
module "vpc" {
  source = "./modules/vpc"   # this is a CHILD module
  cidr_block = "10.0.0.0/16"
}

module "ecs_service" {
  source = "./modules/ecs-service"   # another CHILD module
  service_name = "orders-api"
  vpc_id       = module.vpc.vpc_id   # output from one module feeds into another
}
```

The child module itself looks like a normal Terraform configuration — it has resources, variables, and outputs — but it never runs `terraform apply` on its own. It is only ever called.

### Calling a Module — Source, Version, Inputs

Every `module` block needs a `source` argument that tells Terraform where to find the module code. Everything else inside the block is an input variable being passed in:

```hcl
module "rds_postgres" {
  source  = "terraform-aws-modules/rds/aws"   # a registry module
  version = "~> 6.0"                          # pin the version — never leave this out

  identifier        = "phonepay-payments-db"
  engine            = "postgres"
  engine_version    = "15.4"
  instance_class    = "db.r6g.large"
  allocated_storage = 100

  db_name  = "payments"
  username = "payments_admin"
  password = var.db_password   # never hardcode this — see terraform-secrets-management

  vpc_security_group_ids = [aws_security_group.rds.id]
  subnet_ids              = module.vpc.private_subnets
}
```

### Using Module Outputs

A module's `outputs.tf` decides what values it exposes to the caller. You reference them with `module.<name>.<output>`:

```hcl
# Inside the module: modules/vpc/outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}

output "private_subnets" {
  value = aws_subnet.private[*].id
}
```

```hcl
# In the root module, calling that output
resource "aws_instance" "app" {
  subnet_id = module.vpc.private_subnets[0]   # using the module's output
}
```

### Module Versioning with Git Tags

When you pull a module from a Git repository instead of the public registry, pin it to a tag — never to a branch like `main`. A branch can change underneath you without warning:

```hcl
module "networking" {
  source = "git::https://github.com/razorpay-platform/terraform-modules.git//vpc?ref=v2.3.0"
  #                                                                         ^^^^^^^^^^^^^^^^
  #                                                              pinned to an exact release tag
}
```

If `v2.3.0` of the module changes its security group rules tomorrow, your infrastructure does not move — you control exactly when you upgrade by bumping the `ref` value yourself.

### The Module Composition Pattern

Large platform teams rarely write one giant module. Instead, they compose small, focused modules together — a networking module, a compute module, a database module — and a thin root module wires them up:

```text
+----------------------------------------------------------+
|                      ROOT MODULE                          |
|                  (environments/prod/main.tf)               |
+----------------------------------------------------------+
            |                  |                   |
            v                  v                   v
   +----------------+  +----------------+  +----------------+
   |  modules/vpc   |  | modules/ecs    |  | modules/rds    |
   |  (networking)  |  | (compute)      |  | (database)     |
   +----------------+  +----------------+  +----------------+
            |                  ^                   ^
            +------ vpc_id ----+------ vpc_id ------+
                  (output from vpc feeds into both)
```

Each module does one job well. The root module's only responsibility is connecting their inputs and outputs.

### When to Write a Module vs a Flat Configuration

> Common mistake: turning every single resource into its own module. A module is for things you create more than once. If you are building one VPC for one account that will never be copied, a flat configuration is fine — and far easier to read than chasing five module folders to find one security group rule.

Write a module when at least one of these is true:
- The same group of resources will be created two or more times (dev, staging, prod — or service A, B, C)
- A different team needs to use this infrastructure pattern without learning its internals
- You want a single, tested, versioned source of truth for a pattern (like "how we create an RDS instance at our company")

### Quick Reference

| Concept | What It Means |
| :--- | :--- |
| Root module | The directory where you run `terraform apply` |
| Child module | A reusable folder called via a `module` block |
| `source` | Where Terraform finds the module code |
| `version` | Pins a registry module to a specific release |
| `module.<name>.<output>` | How you reference a module's exposed value |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Module not installed` | You added a module but never ran init | Run `terraform init` to download it |
| `Unsupported argument` inside module call | Passing a variable the module does not declare | Check the module's `variables.tf` for the exact name |
| `Output "x" not found` | Referencing an output the module does not expose | Check the module's `outputs.tf` |
| Module changes did not apply | Source path changed but `.terraform` cache is stale | Run `terraform init -upgrade` |
===
---
term: Terraform Plan
slug: terraform-plan
cluster: terraform
---
The terraform plan command shows you exactly what Terraform will create, change, or destroy before it does anything. It reads your configuration files, compares them to the current state file, and prints a diff — giving you a safe preview before you apply.

+++
## What Is Terraform Plan?

Terraform plan is the review step before any infrastructure change. It reads your `.tf` files, looks at the current state file, checks what actually exists in the cloud, and prints a precise diff showing what will be created, modified, or destroyed. Nothing changes when you run plan — it is entirely read-only.

At Razorpay, no infrastructure change gets applied without a plan output reviewed in a pull request. Plan is the safety check that catches mistakes before they cost money or cause downtime.

### Running Terraform Plan

```bash
# Basic plan — shows what will change
terraform plan

# Save the plan to a file (recommended for CI/CD)
terraform plan -out=tfplan

# Apply exactly the saved plan later (no re-evaluation)
terraform apply tfplan

# Plan for a specific variable file
terraform plan -var-file=prod.tfvars

# Plan targeting a specific resource only
terraform plan -target=aws_s3_bucket.order_images
```

### Reading Plan Output

```text
Terraform will perform the following actions:

  # aws_s3_bucket.order_images will be created
  + resource "aws_s3_bucket" "order_images" {    # + means CREATE
      + bucket = "swiggy-order-images-prod"
      + region = (known after apply)              # only known once created
    }

  # aws_instance.web will be updated in-place
  ~ resource "aws_instance" "web" {              # ~ means UPDATE
      ~ instance_type = "t3.small" -> "t3.medium" # old -> new
        id            = "i-0a1b2c3d4e5f"
    }

  # aws_db_instance.payments must be replaced
  -/+ resource "aws_db_instance" "payments" {   # -/+ means DESTROY then CREATE
      ~ engine_version = "13.4" -> "14.0"       # forces replacement
      - identifier     = "payments-prod"         # - means attribute removed
    }

  # aws_s3_bucket.old_bucket will be destroyed
  - resource "aws_s3_bucket" "old_bucket" {     # - means DESTROY
      - bucket = "swiggy-old-data"
    }

Plan: 1 to add, 1 to change, 1 to destroy.
```

### Plan Symbol Reference

| Symbol | Meaning | Risk |
| :--- | :--- | :--- |
| `+` | Resource will be created | Low — new resource |
| `~` | Resource will be updated in-place | Low — no recreation |
| `-/+` | Resource will be destroyed and recreated | High — downtime possible |
| `-` | Resource will be destroyed | High — data loss risk |
| `<=` | Data source will be read | None — read-only |

### Saving and Using Plan Files

```bash
# In CI/CD — save plan during PR check
terraform plan -out=tfplan.binary

# Show the saved plan in human-readable form
terraform show tfplan.binary

# Show the saved plan as JSON (for cost estimation tools)
terraform show -json tfplan.binary > tfplan.json

# Apply exactly what was planned — no re-evaluation, no surprises
terraform apply tfplan.binary
```

> 💡 **Tip:** Always use `-out` in CI/CD pipelines. Without it, the apply stage re-evaluates the plan, which can differ from what was reviewed if infrastructure changed between the PR check and the merge.

### What Plan Does NOT Show

```bash
# Plan does not detect changes made outside Terraform by default
# If someone changed an EC2 instance type in the console, plan may not show it
# Use -refresh=true (default) or apply -refresh-only to sync state first
terraform plan -refresh=true
```

### Troubleshooting Plan

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Error: No configuration files` | Running plan in wrong directory | `cd` to directory containing `.tf` files |
| `Error: Backend configuration changed` | Backend block modified | Run `terraform init -reconfigure` |
| `Error acquiring the state lock` | Another apply running | Wait or run `terraform force-unlock <ID>` |
| Plan shows -/+ unexpectedly | Argument forces replacement | Check provider docs — some changes always recreate |

> 🔴 **Common Mistake:** Seeing a `-/+ replace` for a database and applying without reading why. Some changes — like changing an RDS engine version — force Terraform to destroy and recreate the instance. Always read the reason shown in parentheses after the replacement symbol.
===
---
term: Terraform Provider
slug: terraform-provider
cluster: terraform
---
A Terraform provider is a plugin that gives Terraform the ability to create, read, update, and delete resources in a specific platform — such as AWS, GCP, Azure, or GitHub. Each provider translates your HCL configuration into real API calls for that platform.

+++
## What Is a Terraform Provider?

A Terraform provider is the bridge between your HCL configuration and a real cloud platform. When you write `resource "aws_instance" "web"`, Terraform does not know how to talk to AWS by itself — the AWS provider plugin does. The provider handles authentication, API calls, error handling, and translating Terraform's plan into real infrastructure changes.

Think of it like a driver in your operating system. Your OS does not know how to talk to every printer — it loads the right driver for each one. Terraform loads the right provider for each platform.

```text
+------------------------------------------+
| Your HCL Configuration (.tf files)       |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Terraform Core (reads config, plans)     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Provider Plugin (e.g., AWS Provider)     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Cloud Platform API (e.g., AWS EC2 API)   |
+------------------------------------------+
```

### How to Declare a Provider

Every provider must be declared in a `required_providers` block and configured with a `provider` block:

```hcl
# versions.tf — always pin your provider versions
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"   # registry address
      version = "~> 5.0"          # allow 5.x but not 6.0
    }
  }
}

# provider.tf — configure the provider
provider "aws" {
  region = "ap-south-1"   # Mumbai region for Indian workloads
}
```

### Provider Authentication

Providers need credentials to call cloud APIs. Never hardcode credentials in your .tf files.

```hcl
# WRONG — never do this
provider "aws" {
  region     = "ap-south-1"
  access_key = "AKIAIOSFODNN7EXAMPLE"   # hardcoded key — never
  secret_key = "wJalrXUtnFEMI/K7MDENG" # will end up in Git
}

# RIGHT — use environment variables or IAM roles
# export AWS_ACCESS_KEY_ID=...
# export AWS_SECRET_ACCESS_KEY=...
# Or use an EC2 instance profile / ECS task role
provider "aws" {
  region = "ap-south-1"   # credentials come from environment
}
```

### Provider Version Pinning

Always pin provider versions. An unpinned provider will upgrade automatically and may introduce breaking changes.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"   # ~> means >= 5.0 and < 6.0
    }
    github = {
      source  = "integrations/github"
      version = "~> 5.0"
    }
  }
}
```

### Multiple Providers and Provider Aliases

You can use multiple providers in one configuration — or use the same provider twice with an alias (common for multi-region setups):

```hcl
# Primary region
provider "aws" {
  region = "ap-south-1"   # Mumbai
}

# DR region — uses an alias
provider "aws" {
  alias  = "us_east"      # referenced as provider = aws.us_east
  region = "us-east-1"
}

# Use the aliased provider for DR resources
resource "aws_s3_bucket" "dr_backup" {
  provider = aws.us_east   # this bucket goes to US East
  bucket   = "razorpay-dr-backup-2024"
}
```

### Where Providers Come From

When you run `terraform init`, Terraform downloads providers from the Terraform Registry (`registry.terraform.io`) into the `.terraform/` directory. This directory should be in your `.gitignore`.

```bash
# After adding a new provider, always run:
terraform init

# To upgrade providers to the latest allowed version:
terraform init -upgrade
```

### Troubleshooting Providers

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Failed to query available provider packages` | No internet or registry unreachable | Check network, use `-plugin-dir` for air-gapped |
| `Error: Inconsistent dependency lock file` | `.terraform.lock.hcl` out of sync | Run `terraform init -upgrade` |
| `No valid credential sources found` | Missing AWS credentials | Set `AWS_ACCESS_KEY_ID` env var or attach IAM role |
| `Error: configuring Terraform AWS Provider: no valid credential sources` | Wrong region or missing profile | Check `AWS_PROFILE` or `AWS_DEFAULT_REGION` |

> 📌 **Remember:** The `.terraform.lock.hcl` file records the exact provider version and hash that was downloaded. Commit this file to Git so every team member uses the same provider version.

> 🔴 **Common Mistake:** Forgetting to run `terraform init` after adding a new provider. Terraform will error with `Provider registry.terraform.io/hashicorp/X not installed` until you initialise.
===
---
term: Terraform Refresh
slug: terraform-refresh
cluster: terraform
---
Terraform refresh updates the state file to match the current real state of your infrastructure — detecting changes made outside of Terraform. In modern Terraform (1.0+), refresh behaviour is built into every plan and apply by default.

+++
## What Is Terraform Refresh?

Terraform's state file is a snapshot of your infrastructure at the time of the last apply. But the real world keeps changing — someone modifies a security group in the AWS console, an auto-scaling group replaces an instance, or a manual CLI command changes a tag.

Terraform refresh reads the current real state of every resource in the state file from the cloud provider's API and updates the state file to match what actually exists. It is how Terraform syncs its memory with reality before deciding what changes to make.

In Terraform 1.0 and later, refresh happens automatically at the start of every `terraform plan` and `terraform apply`. You rarely need to run it manually.

```text
+------------------------------------------+
| terraform.tfstate (last apply)           |
| security_group.web:                      |
|   ingress port 443: 0.0.0.0/0            |
+------------------------------------------+
                    |
                    v (terraform refresh)
+------------------------------------------+
| Read real AWS resource via API           |
| security_group.web:                      |
|   ingress port 443: 0.0.0.0/0            |
|   ingress port 22: 0.0.0.0/0  <- NEW     |
|   (someone added this in the console)    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Updated terraform.tfstate                |
| security_group.web:                      |
|   ingress port 443: 0.0.0.0/0            |
|   ingress port 22: 0.0.0.0/0  <- added  |
| State now reflects reality               |
+------------------------------------------+
```

### How Refresh Fits Into Modern Terraform

```bash
# terraform plan already refreshes state automatically
# It reads real infrastructure before calculating the diff
terraform plan
# Refreshing state... aws_instance.web
# Refreshing state... aws_s3_bucket.assets
# Refreshing state... aws_security_group.web
# (then shows the plan)

# Skip refresh if you know nothing changed externally (faster for large configs)
terraform plan -refresh=false

# Refresh state and show what drifted — WITHOUT making any infrastructure changes
terraform apply -refresh-only
# This updates your state file to match reality
# It does NOT modify any real infrastructure
# Useful for acknowledging manual changes you want to keep

# Preview what refresh-only would change before committing
terraform plan -refresh-only
```

### When to Use apply -refresh-only

The `terraform apply -refresh-only` command is the modern replacement for the old standalone `terraform refresh` command (which is deprecated). Use it when:

* Someone made a manual change in the console that you want to keep — refresh-only updates state to accept it without reverting it
* Your state file is out of sync with reality and you want to resync without making infrastructure changes
* You are debugging drift and want to see what changed before deciding what to do

```bash
# Scenario: an engineer added a tag manually in the AWS console
# You want to accept this change without reverting it

terraform plan -refresh-only
# ~ aws_instance.web will be updated in state
#   ~ tags["TemporaryFix"] = null -> "incident-24-resolved"
# Would update Terraform state to reflect these changes.
# Note: this plan does not change any real infrastructure.

terraform apply -refresh-only
# State updated. No infrastructure was changed.
# The manual tag is now recorded in state.
```

### The Deprecated terraform refresh Command

```bash
# This command still exists but is deprecated in Terraform 1.x
# Do not use it in new workflows
terraform refresh
# Deprecated: use terraform apply -refresh-only instead
```

### Disabling Refresh for Speed

For large configurations with hundreds of resources, the refresh step can take minutes — each resource requires an API call to the cloud provider. If you are confident nothing has changed externally, skip refresh:

```bash
# Skip refresh — plan uses state file as-is without checking real infrastructure
# Only use this when you are certain no external changes have been made
terraform plan -refresh=false
terraform apply -refresh=false
```

### Troubleshooting Refresh

| Situation | What It Means | What to Do |
| :--- | :--- | :--- |
| Plan shows unexpected changes after refresh | State was out of sync — someone changed a resource externally | Review the changes — revert them with apply, or accept them with apply -refresh-only |
| Refresh is very slow | Large number of resources, each requires an API call | Use `-refresh=false` if you trust nothing changed externally |
| Resource shows as deleted after refresh | Resource was manually deleted in the console | Remove from state with `terraform state rm` or recreate with `terraform apply` |
| `Error: Inconsistent dependency lock file` | Lock file mismatch | Run `terraform init -upgrade` |

> 💡 **Tip:** Run `terraform plan -refresh-only` as a scheduled job (daily or weekly) in CI/CD to detect drift automatically. If the plan shows any changes, alert the team that someone has modified infrastructure outside of Terraform.
===
---
term: Terraform Resource
slug: terraform-resource
cluster: terraform
---
A Terraform resource is a block of HCL configuration that declares one piece of infrastructure — like an EC2 instance, an S3 bucket, or a DNS record. Terraform creates, updates, and deletes the real-world object to match the resource declaration.

+++
## What Is a Terraform Resource?

A resource is the most important block in Terraform. Every piece of infrastructure you want to exist — an EC2 instance, an S3 bucket, a Route 53 record, a GitHub repository — is declared as a resource block. Terraform's entire job is to make the real world match what your resource blocks say.

Think of a resource block as a specification: "I want an S3 bucket named `swiggy-order-images-prod` with versioning enabled and public access blocked." Terraform reads that spec, compares it to what actually exists, and makes the minimum changes needed.

### Resource Block Anatomy

```hcl
# resource "<TYPE>" "<NAME>" — both parts together form the address
resource "aws_s3_bucket" "order_images" {
  # Arguments — specific to this resource type
  bucket = "swiggy-order-images-prod"   # the S3 bucket name

  tags = {
    Environment = "production"
    Team        = "platform"
  }
}
```

The resource address `aws_s3_bucket.order_images` is how you reference this resource from other parts of your configuration.

### Referencing Resource Attributes

After Terraform creates a resource, you can read its attributes in other resource blocks:

```hcl
resource "aws_s3_bucket" "order_images" {
  bucket = "swiggy-order-images-prod"
}

resource "aws_s3_bucket_versioning" "order_images" {
  bucket = aws_s3_bucket.order_images.id   # reads the bucket ID after creation

  versioning_configuration {
    status = "Enabled"
  }
}
```

This reference also creates an implicit dependency — Terraform knows to create the bucket before the versioning config.

### Meta-Arguments

Meta-arguments are special arguments that work on any resource type, regardless of provider:

```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-0f5ee92e2d63afc18"
  instance_type = "t3.medium"

  # count — create multiple identical instances
  count = 3   # creates app_server[0], app_server[1], app_server[2]

  # depends_on — explicit dependency when there is no attribute reference
  depends_on = [aws_iam_instance_profile.app_profile]

  # lifecycle — control replace/destroy behaviour
  lifecycle {
    create_before_destroy = true   # spin up replacement before killing old one
    prevent_destroy       = true   # block terraform destroy for this resource
  }

  # provider — use a non-default provider
  provider = aws.us_east

  tags = { Name = "app-server-${count.index}" }
}
```

### for_each — Creating Resources from a Map

```hcl
# Create one S3 bucket per environment
resource "aws_s3_bucket" "env_buckets" {
  for_each = toset(["dev", "staging", "prod"])   # set of strings

  bucket = "zerodha-data-${each.key}"   # each.key = dev / staging / prod

  tags = { Environment = each.key }
}
# Creates: aws_s3_bucket.env_buckets["dev"]
#          aws_s3_bucket.env_buckets["staging"]
#          aws_s3_bucket.env_buckets["prod"]
```

### Lifecycle Rules

```hcl
resource "aws_db_instance" "payments_db" {
  identifier     = "payments-prod"
  engine         = "postgres"
  instance_class = "db.t3.medium"
  username       = "admin"
  password       = var.db_password

  lifecycle {
    prevent_destroy       = true    # block accidental terraform destroy
    create_before_destroy = true    # for zero-downtime replacement
    ignore_changes        = [password]  # don't revert manual password rotations
  }
}
```

### Troubleshooting Resources

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Error: Reference to undeclared resource` | Typo in resource address | Check `resource_type.resource_name` spelling |
| `Error: Unsupported argument` | Wrong argument name for this resource type | Check provider documentation for valid arguments |
| `Error: Resource already exists` | Resource exists in AWS but not in state | Use `terraform import` to bring it into state |
| `Error: timeout while waiting for resource` | AWS API slow or limits hit | Increase timeout in `timeouts` block |

> 💡 **Tip:** Use `terraform state list` to see every resource Terraform is tracking. Use `terraform state show aws_s3_bucket.order_images` to inspect all attributes of a specific resource.

> 🔴 **Common Mistake:** Using `count` when you should use `for_each`. If you have `count = 3` and remove the first item, Terraform renumbers all resources and may destroy and recreate resources you did not intend to touch. Use `for_each` with a map for any resource you might add or remove from.
===
---
term: Terraform State File
slug: terraform-state-file
cluster: terraform
---
The terraform.tfstate file is a JSON file that Terraform uses to track the real-world infrastructure it has created. It maps each resource in your configuration to its actual ID in the cloud provider — like an EC2 instance ID or an S3 bucket name.

+++
## What Is the Terraform State File?

The state file is Terraform's memory. Without it, Terraform has no idea what infrastructure it created last time — it would try to create everything again on the next apply, hitting naming conflicts and leaving your environment broken. The state file is the single source of truth that lets Terraform calculate exactly what needs to change.

Think of it like a receipt from a hardware store. The receipt records every item you bought (resource type), the item number (cloud resource ID), and what you paid (configuration at time of purchase). Without the receipt, you cannot return or exchange anything.

```text
+------------------------------------------+
| Your HCL Config (.tf files)              |
| aws_instance "web" { t3.medium }         |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| terraform.tfstate (JSON)                 |
| "id": "i-0a1b2c3d4e5f"                  | <- real EC2 instance ID
| "instance_type": "t3.medium"             |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Real AWS Infrastructure                  |
| EC2: i-0a1b2c3d4e5f (t3.medium)         |
+------------------------------------------+
```

### What the State File Contains

The state file is a JSON document. Here is a simplified excerpt:

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "resources": [
    {
      "type": "aws_s3_bucket",
      "name": "order_images",
      "instances": [
        {
          "attributes": {
            "id": "swiggy-order-images-prod",
            "bucket": "swiggy-order-images-prod",
            "region": "ap-south-1",
            "arn": "arn:aws:s3:::swiggy-order-images-prod"
          }
        }
      ]
    }
  ]
}
```

### State File Commands

```bash
# List all resources Terraform is tracking
terraform state list

# Inspect a specific resource — shows all tracked attributes
terraform state show aws_s3_bucket.order_images

# Move a resource to a new address (e.g., after renaming)
terraform state mv aws_s3_bucket.old_name aws_s3_bucket.new_name

# Remove a resource from state WITHOUT destroying it
# Use when you want Terraform to stop managing something
terraform state rm aws_s3_bucket.order_images
```

### Why You Must Never Edit the State File by Hand

The state file contains checksums and dependency graphs. Manually editing it breaks the internal consistency Terraform relies on.

> ⚠️ **Security:** The state file stores sensitive values in plaintext — database passwords, private keys, connection strings. Always encrypt your state backend (S3 with SSE) and restrict who has read access to the bucket.

### State File Safety Rules

```bash
# ALWAYS add this to .gitignore — never commit state to Git
terraform.tfstate
terraform.tfstate.backup
.terraform/
```

### Sensitive Values in State

```hcl
resource "aws_db_instance" "payments" {
  identifier = "payments-prod"
  password   = var.db_password   # marked sensitive in variable block
}
# WARNING: db_password is stored in plaintext in terraform.tfstate
# Use remote state with encryption and strict bucket policies
```

### Troubleshooting State

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| `Error: state snapshot was created by a newer version` | State written by newer Terraform | Upgrade Terraform to match the version that wrote state |
| Resource shows as drift every plan | Resource modified outside Terraform | Update config to match reality or run `apply -refresh-only` |
| `terraform state list` shows nothing | Wrong workspace or wrong backend | Check `terraform workspace show` and backend config |
| `terraform.tfstate` missing | Deleted or wrong directory | Restore from S3 version history or backup |

> 📌 **Remember:** Terraform automatically creates a `terraform.tfstate.backup` file before every apply. If something goes wrong, this is your first recovery option.

> 🔴 **Common Mistake:** Storing `terraform.tfstate` in Git. The file contains sensitive values in plaintext and will cause state conflicts when multiple engineers pull and apply. Use a remote backend from day one.
===
---
term: Terraform Validate and Tflint
slug: terraform-validate-tflint
cluster: terraform
---
terraform validate checks that a Terraform configuration is syntactically correct and internally consistent — catching errors before plan or apply. Tflint is a Terraform linter that catches additional issues like deprecated syntax, missing required provider version constraints, and provider-specific rule violations.

+++
## What Is terraform validate?

`terraform validate` checks that your Terraform files are syntactically correct HCL and internally consistent — meaning every resource reference points to something that actually exists in the configuration — without needing any cloud credentials at all. It is the fastest possible check you can run, because it never talks to AWS, GCP, or any API.

Think of it as a spell-checker for your Terraform code. It catches typos in block syntax, missing required arguments, and references to undeclared variables. What it cannot tell you is whether AWS will actually accept the values you have given it — that is what `plan` is for.

### What Is Tflint?

Tflint goes a step further than `validate` — it is a dedicated linter that understands provider-specific rules. `validate` will happily pass a configuration that uses a deprecated EC2 instance type or forgets a recommended tag, because that is not a syntax error. Tflint catches exactly these kinds of "technically valid, practically wrong" issues.

At PhonePe, the CI pipeline runs both tools in sequence on every pull request, before anything resembling a real `terraform plan` against AWS credentials happens. This catches roughly 80% of the obviously broken PRs — a missing closing brace, a renamed variable nobody updated, a deprecated AWS instance family — in under five seconds, instead of waiting two minutes for a full provider-authenticated plan to fail with the same error.

### Validate vs Plan — Knowing the Difference

```text
terraform validate                    terraform plan
- Runs OFFLINE, no credentials needed  - Needs real cloud credentials
- Checks syntax and internal refs      - Checks against REAL infrastructure
- Takes under 1 second                 - Takes seconds to minutes
- Catches: typos, missing arguments,   - Catches: invalid AMI IDs, IAM
  undeclared variable references        permission errors, quota limits
```

### Running terraform validate

```bash
terraform init -backend=false   # skip backend setup — validate doesn't need state
terraform validate

# Success output:
# Success! The configuration is valid.

# Failure output (an actual undeclared variable reference):
# Error: Reference to undeclared input variable
#   on main.tf line 12, in resource "aws_instance" "app":
#   12:   instance_type = var.intsance_type
# An input variable with the name "intsance_type" has not been declared.
#                          ^^^^^^^^^^^^^^^^ typo — should be instance_type
```

### What validate Catches vs What It Misses

> Common mistake: assuming a clean `terraform validate` means your code is correct. It only proves the HCL is well-formed. It will not catch an AMI ID that does not exist in your target region, an IAM policy that grants no actual permissions, or a CIDR block that overlaps with an existing subnet — all of those only surface during `plan` or `apply`, because they require real cloud-side knowledge.

### Installing and Configuring Tflint

```bash
# Install tflint (macOS/Linux via the official install script)
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash

# Initialize tflint in your project — downloads any configured plugins
tflint --init
```

```hcl
# .tflint.hcl — configuration file at the repo root
plugin "aws" {
  enabled = true
  version = "0.31.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

rule "terraform_required_version" {
  enabled = true   # forces every module to declare required_version
}

rule "terraform_required_providers" {
  enabled = true   # forces every module to pin its provider versions
}
```

### Running Tflint with the AWS Plugin

```bash
tflint

# Example output catching a deprecated instance type:
# main.tf
#   12:12  warning  "t2.micro" is previous generation. Consider using "t3.micro" instead.
#                    (aws_instance_previous_type)
#
#   18:3   error    "ap-south1" is an invalid value for region. (aws_instance_invalid_ami)
#                    typo caught — should be "ap-south-1"
```

### Integrating Both into a CI Pipeline

```yaml
# .github/workflows/terraform-lint.yml
- name: Terraform Format Check
  run: terraform fmt -check -recursive

- name: Terraform Validate
  run: |
    terraform init -backend=false
    terraform validate

- name: Tflint
  run: |
    tflint --init
    tflint --recursive
```

> Tip from a senior engineer: order matters in CI. Run `fmt -check`, then `validate`, then `tflint`, then only after all three pass, run the real authenticated `plan`. Each stage is progressively more expensive — fail on the cheapest check first and you save real CI minutes (and money) on every broken PR.

### Quick Reference

| Tool | Needs Credentials? | Catches |
| :--- | :--- | :--- |
| `terraform fmt -check` | No | Formatting/style inconsistencies only |
| `terraform validate` | No | Syntax errors, undeclared references |
| `tflint` | No | Deprecated syntax, provider-specific rule violations |
| `terraform plan` | Yes | Real cloud-side errors — invalid AMIs, IAM issues, quota limits |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error: Unsupported argument` | Argument name doesn't exist on that resource type | Check the provider documentation for the exact argument name |
| `Error: Missing required argument` | A required field was left out of the resource block | Add the missing argument — the error names it explicitly |
| Tflint reports rule violations validate did not catch | This is expected — they check different things | Treat tflint failures seriously even when validate passed cleanly |
| `Failed to load plugins` in tflint | Plugin version in `.tflint.hcl` doesn't match what `tflint --init` downloaded | Re-run `tflint --init` after updating the plugin version |
===
---
term: Terraform Workspace
slug: terraform-workspace
cluster: terraform
---
A Terraform workspace is a named instance of state within a single backend configuration. Workspaces allow running the same Terraform configuration against separate state files — often used to manage dev, staging, and production environments from one codebase.

+++
## What Is a Terraform Workspace?

A Terraform workspace is a way to run the same configuration multiple times with separate state files — without duplicating any code.

Every Terraform configuration starts in a workspace called `default`. When you create a new workspace called `staging`, Terraform creates a second, completely separate state file. Your configuration code stays identical — only which state file Terraform reads and writes changes depending on which workspace is active.

Think of workspaces as named slots for state. Same code, different state slot, different real infrastructure.

```text
+------------------------------------------+
| One S3 backend bucket                    |
|                                          |
| env:/                                    |
|   dev/                                   |
|     payments-api/terraform.tfstate       |
|   staging/                               |
|     payments-api/terraform.tfstate       |
|   prod/                                  |
|     payments-api/terraform.tfstate       |
| payments-api/terraform.tfstate (default) |
+------------------------------------------+
```

### Workspace Commands

```bash
# List all workspaces — asterisk marks the active one
terraform workspace list
# * default
#   dev
#   staging
#   prod

# Create a new workspace
terraform workspace new staging
# Created and switched to workspace "staging"!
# You are now on a new, empty workspace. Workspaces isolate their state,
# so if you run "terraform plan" Terraform will not see any existing state
# for this configuration.

# Switch to an existing workspace
terraform workspace select prod
# Switched to workspace "prod".

# Show the current workspace
terraform workspace show
# prod

# Delete a workspace (must be empty — no resources in state)
terraform workspace delete dev
```

### Using terraform.workspace in Configuration

The built-in `terraform.workspace` variable returns the name of the active workspace. Use it to drive environment-specific values:

```hcl
# main.tf

locals {
  # Different instance sizes per workspace
  instance_type = {
    default = "t3.micro"
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "t3.large"
  }

  # Different replica counts per workspace
  db_replica_count = {
    default = 0
    dev     = 0
    staging = 0
    prod    = 1
  }
}

resource "aws_instance" "app" {
  instance_type = local.instance_type[terraform.workspace]
  # In dev workspace:  t3.micro
  # In prod workspace: t3.large

  tags = {
    Environment = terraform.workspace
    Name        = "swiggy-api-${terraform.workspace}-server"
  }
}

resource "aws_db_instance" "main" {
  replicas = local.db_replica_count[terraform.workspace]
}
```

### Workspace Limitations — When NOT to Use Them

Workspaces are useful for short-lived environments (feature branches, PR previews) but have real limitations for permanent environment separation:

```text
+------------------------------------------+
| Workspace limitations                    |
|                                          |
| Shared backend permissions:              |
| If an engineer can access the backend,   |
| they can access ALL workspace state      |
| files — dev and prod alike               |
|                                          |
| No per-workspace access control:         |
| You cannot restrict who can apply to     |
| the prod workspace at the backend level  |
|                                          |
| Single backend configuration:            |
| All workspaces share the same S3 bucket, |
| DynamoDB table, and IAM role             |
+------------------------------------------+
```

For permanent environment separation (dev/staging/prod at a serious company), most teams prefer the **directory-per-environment** pattern:

```text
infrastructure/
  environments/
    dev/
      main.tf          <- backend key: dev/terraform.tfstate
      terraform.tfvars
    staging/
      main.tf          <- backend key: staging/terraform.tfstate
      terraform.tfvars
    prod/
      main.tf          <- backend key: prod/terraform.tfstate
      terraform.tfvars
  modules/
    vpc/
    compute/
    database/
```

Each environment directory has its own backend key, its own variable values, and can use separate AWS accounts with separate IAM permissions. A developer cannot accidentally apply to prod when working in the dev directory.

### When Workspaces Are the Right Tool

* **Feature branch environments** — spin up a temporary copy of staging for a PR, destroy it when the PR merges
* **Developer sandboxes** — each engineer gets their own workspace to test changes
* **Short-lived test environments** — load testing, chaos experiments, demo environments

### Troubleshooting Workspaces

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Workspace does not exist` | Wrong workspace name | Run `terraform workspace list` to see available workspaces |
| `Cannot delete workspace with resources` | State is not empty | Run `terraform destroy` in that workspace first |
| Resources look wrong after workspace switch | Forgot to switch workspace | Run `terraform workspace show` to confirm active workspace |
| `terraform.workspace` returns `default` | Never created named workspaces | Run `terraform workspace new <name>` |

> 🔴 **Common Mistake:** Using workspaces as the primary mechanism to separate prod from dev in a large team. Workspaces share backend permissions — anyone who can apply to dev can also apply to prod. For strict environment isolation, use separate directories with separate backend keys and, ideally, separate AWS accounts.
===
---
term: Terragrunt
slug: terragrunt
cluster: terraform
---
Terragrunt is a thin wrapper around Terraform that adds features for DRY (Don't Repeat Yourself) configurations — automatically configuring remote state backends, enabling module dependency management, and reducing copy-paste across environments.

+++
## What Is Terragrunt?

Terragrunt is a small command-line wrapper that sits on top of Terraform — it does not replace Terraform, it calls Terraform for you with extra setup done automatically first. Its entire reason for existing is one observation: if you have five environments, you almost certainly have five nearly-identical `backend.tf` blocks, and copy-pasting that block five times means fixing a typo five times too.

Think of Terragrunt like a build script that runs before your actual build. Before it calls `terraform apply`, it generates the right backend configuration for whichever folder you are standing in, resolves any dependencies on other modules, and only then hands control to the real `terraform` binary underneath.

At CRED, the platform team manages 14 separate Terraform modules — networking, six microservices, two databases, monitoring, and a few shared IAM roles — across three environments. That is 42 potential `backend.tf` files if written natively. With Terragrunt, there is exactly one `remote_state` block at the root of the repository, and every one of those 42 folders inherits it automatically.

### The Problem Terragrunt Solves

```hcl
# WITHOUT Terragrunt — this exact block, with only the "key" changed,
# has to be copy-pasted into every single environment folder
terraform {
  backend "s3" {
    bucket         = "cred-terraform-state"
    key            = "prod/ecs-service/terraform.tfstate"   # only this line differs per folder
    region         = "ap-south-1"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```

```hcl
# WITH Terragrunt — write this ONCE at the repo root
remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite"   # Terragrunt writes the backend.tf file for you, every time
  }
  config = {
    bucket         = "cred-terraform-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"   # auto-fills the path
    region         = "ap-south-1"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```

### terragrunt.hcl Structure

```hcl
# environments/prod/ecs-service/terragrunt.hcl

include "root" {
  path = find_in_parent_folders()   # pulls in the remote_state block from the repo root
}

terraform {
  source = "../../../modules//ecs-service"   # points at the actual Terraform module
}

inputs = {
  service_name = "orders-api"
  cpu          = 1024
  memory       = 2048
}
```

### The dependency Block

```hcl
# This module needs the VPC module's outputs before it can run
dependency "vpc" {
  config_path = "../vpc"
}

inputs = {
  vpc_id     = dependency.vpc.outputs.vpc_id
  subnet_ids = dependency.vpc.outputs.private_subnets
}
```

### The generate Block

Beyond backends, `generate` can write any file — commonly used for provider configuration that would otherwise be duplicated across every module:

```hcl
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite"
  contents  = <<-EOF
    provider "aws" {
      region = "ap-south-1"
      default_tags {
        tags = { ManagedBy = "terragrunt" }
      }
    }
  EOF
}
```

### run-all Commands

```bash
# Plans every Terragrunt module under the current directory, in dependency order
terragrunt run-all plan

# Applies every module under the current directory — VPC before ECS service, automatically
terragrunt run-all apply

# Destroys in REVERSE dependency order — ECS service before VPC, so nothing is orphaned
terragrunt run-all destroy
```

> Tip from a senior engineer: `run-all apply` is powerful and dangerous in the same breath. On a large repo it can apply twenty modules unattended. Always run `run-all plan` first and actually read the combined output before trusting `run-all apply` against production.

### Quick Reference

| Terragrunt Concept | What It Does |
| :--- | :--- |
| `remote_state` | Defines the backend once, generates `backend.tf` everywhere it's included |
| `include` | Pulls configuration from a parent `terragrunt.hcl` |
| `dependency` | Reads another module's outputs before this one runs |
| `generate` | Writes any file (providers, backend) automatically per folder |
| `inputs` | Passes variables into the underlying Terraform module |

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Could not find terragrunt.hcl` | Running `terragrunt` from outside a Terragrunt-managed folder | `cd` into a folder containing a `terragrunt.hcl` file |
| `dependency.x.outputs` is empty | Dependency module not yet applied | Use `run-all apply` so dependencies apply in correct order first |
| Version mismatch errors | Terragrunt and Terraform versions incompatible | Check Terragrunt's release notes for its tested Terraform version range |
| Generated `backend.tf` not updating | Stale file from `if_exists = "skip"` | Set `if_exists = "overwrite"` in the `generate` block |
===
---
term: tfvars File
slug: tfvars-file
cluster: terraform
---
A .tfvars file (terraform.tfvars or *.auto.tfvars) contains values for Terraform input variables, keeping configuration values separate from variable declarations. Different .tfvars files for dev, staging, and production let you reuse the same infrastructure code with environment-specific settings.

+++
## What Is a Terraform tfvars File?

A `.tfvars` file is where you set the actual values for your Terraform variables. Your `variables.tf` declares what variables exist and what types they are. Your `.tfvars` file fills in the values for a specific environment or context.

Think of it as the difference between a form template and a filled-in form. `variables.tf` is the blank form with field names and rules. `prod.tfvars` is the form filled out with production values.

At Razorpay, the CI/CD pipeline runs `terraform apply -var-file=prod.tfvars` for production and `terraform apply -var-file=dev.tfvars` for development. The infrastructure code is identical — only the variable files differ. When a new environment is needed, create a new `.tfvars` file.

```text
+------------------------------------------+
| variables.tf (declarations)              |
| variable "environment" { type = string } |
| variable "instance_type" { type = string}|
| variable "replica_count" { type = number}|
+------------------------------------------+
                    |
        +-----------+-----------+
        |                       |
        v                       v
+------------------+   +-------------------+
| dev.tfvars       |   | prod.tfvars       |
| environment      |   | environment       |
|   = "dev"        |   |   = "prod"        |
| instance_type    |   | instance_type     |
|   = "t3.micro"   |   |   = "t3.large"   |
| replica_count    |   | replica_count     |
|   = 1            |   |   = 3            |
+------------------+   +-------------------+
```

### tfvars File Format

```hcl
# terraform.tfvars — basic syntax

# Strings
environment    = "dev"
aws_region     = "ap-south-1"
project_name   = "razorpay-payments"

# Numbers
replica_count         = 2
rds_allocated_storage = 20

# Booleans
enable_multi_az        = false
enable_deletion_protection = false

# Lists
availability_zones = ["ap-south-1a", "ap-south-1b"]
allowed_cidr_blocks = [
  "10.0.0.0/8",
  "172.16.0.0/12",
]

# Maps
instance_types = {
  dev     = "t3.micro"
  staging = "t3.small"
  prod    = "t3.large"
}

# Objects — match the variable type exactly
database_config = {
  engine               = "postgres"
  engine_version       = "14.9"
  instance_class       = "db.t3.micro"
  allocated_storage_gb = 20
  multi_az             = false
  backup_retention_days = 3
}
```

### Auto-Loading vs Explicit Loading

```bash
# These files are auto-loaded — Terraform reads them without being told
terraform.tfvars           # always auto-loaded if present
terraform.tfvars.json      # JSON format, also auto-loaded
*.auto.tfvars              # any file ending in .auto.tfvars
# e.g.: common.auto.tfvars, secrets.auto.tfvars

# Explicit load — you must pass these with -var-file
terraform plan -var-file=dev.tfvars
terraform plan -var-file=prod.tfvars
terraform apply -var-file=staging.tfvars
```

### Per-Environment File Pattern

```bash
# Recommended directory structure
.
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
├── terraform.tfvars          # default/dev values (auto-loaded)
├── dev.tfvars                # override for dev
├── staging.tfvars            # override for staging
├── prod.tfvars               # override for prod
└── terraform.tfvars.example  # template showing all required variables
```

```bash
# CI/CD pipeline
# Dev deploy
terraform apply -var-file=dev.tfvars

# Staging deploy
terraform apply -var-file=staging.tfvars

# Production deploy
terraform apply -var-file=prod.tfvars
```

### What NOT to Put in tfvars Files

```hcl
# BAD — do not put secrets in tfvars files committed to Git
db_master_password = "S3cr3tP@ss"     # NEVER in .tfvars committed to Git
api_key            = "sk-abc123xyz"   # NEVER in .tfvars committed to Git

# GOOD — use environment variables for secrets
# export TF_VAR_db_master_password="S3cr3tP@ss"
# export TF_VAR_api_key="sk-abc123xyz"
# Then terraform apply reads TF_VAR_ automatically
```

### The .tfvars.example Pattern

```hcl
# terraform.tfvars.example — commit this to Git
# Shows all required variables without values
# New engineers copy this and fill in their values

aws_region     = ""             # e.g., "ap-south-1"
environment    = ""             # dev, staging, or prod
project_name   = ""             # e.g., "razorpay-payments"

database_config = {
  engine               = "postgres"   # do not change
  engine_version       = "14.9"       # do not change
  instance_class       = ""           # e.g., "db.t3.medium"
  allocated_storage_gb = 20
  multi_az             = false        # set true for prod
  backup_retention_days = 7
}

# db_master_password — DO NOT set here
# Set via: export TF_VAR_db_master_password="your-password"
```

### .gitignore Rules for tfvars Files

```bash
# .gitignore — what to exclude

# Never commit state files
terraform.tfstate
terraform.tfstate.backup
*.tfstate
*.tfstate.backup

# Never commit the .terraform directory (downloaded providers/modules)
.terraform/
.terraform.lock.hcl  # DO commit this — it locks provider versions

# Never commit auto.tfvars files that may contain secrets
*.auto.tfvars
*.auto.tfvars.json

# You CAN commit terraform.tfvars if it has no secrets
# You CAN commit dev.tfvars, staging.tfvars, prod.tfvars if they have no secrets
# You MUST commit terraform.tfvars.example for documentation
```

### Variable Precedence — Where tfvars Files Fit

```text
Priority order (highest wins):

1. -var flag on command line
   terraform plan -var="environment=prod"

2. TF_VAR_ environment variables
   export TF_VAR_environment="prod"

3. *.auto.tfvars (alphabetical)
   common.auto.tfvars

4. terraform.tfvars (auto-loaded)

5. default values in variable {} blocks
   variable "environment" { default = "dev" }
```

### Troubleshooting tfvars Files

| Error | Root Cause | Fix |
| :--- | :--- | :--- |
| `Error: No value for required variable` | Variable has no default and not in any tfvars | Add value to tfvars or set TF_VAR_ |
| `Error: Invalid expression` | Syntax error in tfvars | Check for missing quotes or commas |
| `Error: Variables not allowed` | Trying to use `var.x` inside tfvars | tfvars values are literals, not expressions |
| Values not loading | Wrong filename or wrong directory | Confirm filename ends in `.tfvars`, run from correct directory |
| Object type mismatch | tfvars object has wrong keys | Match keys exactly to the `object({})` type in variables.tf |

> 📌 **Remember:** Commit `terraform.tfvars.example` to Git as a template, but be careful with `terraform.tfvars` — auto-load means it applies to every `terraform plan` and `apply` run in that directory. If it has environment-specific values, switching environments requires editing or replacing the file.

> 🔴 **Common Mistake:** Creating `.auto.tfvars` files for secrets. Any file ending in `.auto.tfvars` is loaded automatically — if you create `secrets.auto.tfvars` with passwords and commit it to Git, those secrets are now in your repository history permanently. Use `TF_VAR_` environment variables for all secret values.
===
