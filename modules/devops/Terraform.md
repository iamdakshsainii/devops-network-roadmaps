---
title: "Terraform"
slug: "terraform-cmn4t4"
tags: " STATE-MANAGEMENT,INFRASTRUCTURE-AS-CODE, TERRAFORM, ANSIBLE, CLOUDFORMATION, IAC, AUTOMATION"
description: "Learn how to stop clicking through cloud consoles and start managing servers, networks, and databases with code - the way every modern DevOps team does it."
primaryKeyword: "terraform iac"
---

## How to use these notes:

> The goal here is NOT to memorize every command or every code block. Syntax changes, flags get updated, and the official Terraform docs are always one search away. What you actually need to walk away with is **how Terraform thinks** — the write → plan → apply flow, what state is and why it matters, how providers work, why modules exist, and how teams use it safely in production. Once that mental model clicks, you can look up any specific syntax in seconds. Read these notes to understand the concepts and the workflow. Use the official docs at [developer.hashicorp.com/terraform](https://developer.hashicorp.com/terraform) whenever you need the exact syntax for something specific.

-

## What is Terraform and Why Should You Care

Before Terraform existed, setting up a server meant logging into the AWS console, clicking through menus, filling in forms, and hoping you remember every setting next time. That process was slow, error-prone, and impossible to repeat exactly. If something broke, you had no record of what you built.

Terraform changes this completely. Instead of clicking buttons, you write a simple text file describing what infrastructure you want. Terraform reads that file and creates everything automatically. Want 5 servers, a database, and a load balancer? Write it once, run one command, done. Want to recreate the exact same setup in a different region or for a different client? Run the same file again.

This approach is called Infrastructure as Code, or IaC. It means your infrastructure is treated just like your application code — it lives in a file, you can track every change with Git, your whole team can review it, and you can reproduce it exactly any number of times.

Why does every DevOps team use Terraform? Because manual infrastructure doesn't scale. When you have dozens of servers, databases, and networks to manage, clicking through consoles becomes a full-time job with constant human errors. Terraform turns that into a few files that machines manage reliably.

![Terraform infrastructure as code overview](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

### Infrastructure as Code — The Core Idea

![Add image here: side-by-side comparison — left shows person clicking through AWS console manually, right shows a simple text file with code replacing all those clicks]()

Think of it like this. A chef can cook a meal from memory, but they can't guarantee the dish will be identical every time. A chef working from a written recipe produces the same dish reliably, every cook, every kitchen. Terraform is the recipe for your infrastructure.

With IaC you get:

| Benefit | What It Means in Practice |
|---|---|
| **Repeatability** | Run the same config in dev, staging, and prod — identical every time |
| **Version control** | Track every infra change in Git just like code |
| **Collaboration** | Team reviews infrastructure changes in pull requests |
| **Speed** | Spin up a whole environment in minutes, not days |
| **Recovery** | Infra destroyed? Just run apply again from the same file |

### Declarative vs Imperative — What's the Difference

This is an important concept. There are two ways to tell a system what to do.

**Imperative** means you write step-by-step instructions: "First create a VPC, then create a subnet inside it, then create an EC2 instance inside that subnet." You are telling it HOW to do things, in order.

**Declarative** means you describe the end result you want: "I want a VPC with a subnet and an EC2 instance inside it." You tell it WHAT you want, and the tool figures out the HOW.

Terraform is declarative. You describe the desired state, and Terraform calculates the exact steps needed to get there. This is much cleaner because you don't have to think about order or dependencies — Terraform handles all of that automatically.

### Terraform vs Other IaC Tools

| Tool | Works With | Language | State Management |
|---|---|---|---|
| **Terraform** | Any cloud (AWS, Azure, GCP, +1000 more) | HCL — clean and readable | You manage it (local or remote) |
| **AWS CloudFormation** | AWS only | JSON or YAML — very verbose | AWS manages it automatically |
| **Ansible** | Any system | YAML | No state — stateless |
| **Pulumi** | Any cloud | Python, Go, TypeScript | Pulumi Cloud manages it |

Terraform wins for multi-cloud and flexibility. CloudFormation wins if you are AWS-only and want zero state management hassle. Ansible is better for configuring software on existing servers, not creating the servers themselves.

-

## How Terraform Works — The Core Concepts

Understanding how Terraform thinks is the key to using it confidently. Many beginners jump straight into writing code without understanding the architecture, and then get confused when things don't work as expected.

Terraform has three layers working together: the core engine on your machine, providers that talk to cloud APIs, and a state file that tracks what exists in the real world. Once you understand these three pieces and how they interact, everything else makes sense.

The entire Terraform workflow is built around one simple idea: compare what EXISTS (current state) with what you WANT (your config files), then make exactly the changes needed to close that gap. Nothing more, nothing less.

![Terraform architecture and workflow](https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=800&q=80)

### The Three Core Components

**The Core (the Terraform binary)** is the program you install on your laptop. It reads your `.tf` configuration files, reads the current state from the state file, compares them, and builds a plan of what needs to change. It never talks to AWS or Azure directly.

**Providers** are plugins that translate Terraform code into actual API calls for a specific platform. The AWS provider knows how to talk to AWS. The Azure provider knows how to talk to Azure. Terraform downloads the right providers when you run `terraform init`. There are over 1,000 providers — AWS, Azure, GCP, Kubernetes, GitHub, Datadog, Cloudflare, and more.

**The State File** (`terraform.tfstate`) is Terraform's memory. It keeps a record of every resource Terraform has ever created — the resource ID, its current settings, and how it maps to your code. When you want to update or delete something, Terraform looks up the real resource ID from the state file.

### The Workflow — Write, Plan, Apply

![Add image here: three-step flow diagram — Write .tf file → terraform plan (shows preview) → terraform apply (infrastructure created), with arrows between each step]()

Every Terraform workflow follows the same three steps:

```
Write your .tf files        →    terraform plan        →    terraform apply
(describe what you want)         (preview changes)          (make it happen)
```

```bash
# Step 1: Initialize — downloads providers and sets up the workspace
terraform init

# Step 2: Plan — shows you exactly what will be created, changed, or destroyed
# NOTHING happens to your real infrastructure at this step
terraform plan

# Step 3: Apply — executes the plan and builds the actual infrastructure
terraform apply

# Step 4: Destroy — tears everything down when you're done
terraform destroy
```

The plan step is incredibly valuable. Before touching any real infrastructure, Terraform shows you a preview: "I will create 3 resources and modify 1." You can review this and catch mistakes before anything actually changes. This is one of the most important safety features in Terraform.

### HCL — The Language Terraform Uses

Terraform uses HCL (HashiCorp Configuration Language). It is designed to be human-readable. If you can read English, you can understand HCL.

```hcl
# This is a comment in HCL

# A "resource" block creates a real piece of infrastructure
resource "aws_instance" "my_server" {    # resource type + your chosen name
  ami           = "ami-0c55b159cbfafe1f0"  # which machine image to use
  instance_type = "t2.micro"               # how powerful the server is

  tags = {
    Name = "DevOps-Server"                 # label it in the AWS console
  }
}
```

The syntax is: `resource "TYPE" "NAME" { settings }`. The type comes from the provider (like `aws_instance` from the AWS provider). The name is what YOU choose to identify this resource inside your Terraform code.

-

## Installing Terraform and First Setup

Getting Terraform running on your machine takes about five minutes. It's a single binary — no complex installation, no dependencies to manage.

The most important thing to understand before you start: Terraform needs credentials to talk to your cloud provider. For AWS, this means an Access Key ID and Secret Access Key. Terraform uses the same credentials as the AWS CLI, so if you've already set up the AWS CLI, Terraform will automatically pick up those credentials.

![Installing and setting up Terraform](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

### Installing Terraform

```bash
# On macOS (using Homebrew)
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# On Ubuntu/Debian Linux
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

# On Windows (using Chocolatey)
choco install terraform

# Verify it installed correctly
terraform -version
# Should print: Terraform v1.x.x
```

### Setting Up AWS Credentials

```bash
# Option 1: Environment variables (recommended for local dev)
export AWS_ACCESS_KEY_ID="your-access-key-here"
export AWS_SECRET_ACCESS_KEY="your-secret-key-here"
export AWS_DEFAULT_REGION="us-east-1"

# Option 2: AWS CLI config (if you have AWS CLI installed)
aws configure
# It will ask for: Access Key, Secret Key, Region, Output format

# Verify your credentials work
aws sts get-caller-identity
# Should return your AWS account info
```

Never put real AWS credentials directly inside your `.tf` files. They belong in environment variables or AWS config — never in code that gets committed to Git.

### Your First Terraform Project — File Structure

Terraform automatically loads all `.tf` files in the current directory. You can organize them however you want, but there is a conventional structure that most teams follow.

```
my-first-terraform/
  terraform.tf      ← Terraform settings and provider versions
  main.tf           ← Your main infrastructure resources
  variables.tf      ← Input variable definitions
  outputs.tf        ← Output value definitions
  terraform.tfvars  ← Actual values for your variables (don't commit secrets!)
```

### terraform.tf — The Configuration Block

```hcl
# terraform.tf
# This file tells Terraform which version of itself and which providers to use

terraform {
  required_version = ">= 1.2"           # Minimum Terraform version required

  required_providers {
    aws = {
      source  = "hashicorp/aws"          # Where to download the AWS provider from
      version = "~> 5.0"                 # Allow 5.x versions but not 6.x
      # ~> means "pessimistic constraint" — allow minor updates but not major
    }
  }
}

provider "aws" {
  region = "us-east-1"                   # All resources go in this region by default
}
```

Always pin your provider versions. If you leave this out, Terraform uses the latest version — and new major versions can introduce breaking changes that silently break your infrastructure.

-

## Resources, Data Sources, and Variables

These are the three building blocks you will use in literally every Terraform configuration. Resources create things. Data sources read existing things. Variables make your config flexible and reusable.

Understanding the difference between a resource and a data source confuses many beginners. Think of it this way: a resource is something Terraform owns and manages (it created it, it can modify or delete it). A data source is something Terraform reads but does not own — it just looks up existing information to use in other resources.

### Resources — Creating Infrastructure

A resource block tells Terraform to create a real piece of infrastructure and keep it in the state file.

```hcl
# Create an EC2 instance (a virtual server on AWS)
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"   # Ubuntu machine image ID
  instance_type = "t2.micro"                # Free-tier eligible server size

  tags = {
    Name        = "my-web-server"
    Environment = "production"
    ManagedBy   = "Terraform"               # Always tag so you know Terraform made this
  }
}

# Create an S3 bucket (cloud storage)
resource "aws_s3_bucket" "app_storage" {
  bucket = "my-app-storage-2025"            # Bucket names must be globally unique on AWS

  tags = {
    Name = "App Storage"
  }
}

# Reference one resource from another
resource "aws_s3_bucket_versioning" "app_storage" {
  bucket = aws_s3_bucket.app_storage.id    # aws_s3_bucket.NAME.ATTRIBUTE
  versioning_configuration {
    status = "Enabled"
  }
}
```

The reference syntax `aws_s3_bucket.app_storage.id` is how you connect resources together. Terraform automatically detects this dependency and creates the bucket before the versioning config.

### Data Sources — Reading Existing Resources

A data source block reads information from your cloud provider without creating anything new. Common use: look up the latest Ubuntu AMI ID so you don't have to hardcode it.

```hcl
# Read the latest Ubuntu AMI — no hardcoded AMI ID needed
data "aws_ami" "ubuntu" {
  most_recent = true                        # Get the newest matching image

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-*-22.04-amd64-server-*"]
  }

  owners = ["099720109477"]                 # Canonical (official Ubuntu publisher)
}

# Now use the data source in a resource
resource "aws_instance" "web_server" {
  ami           = data.aws_ami.ubuntu.id    # data.TYPE.NAME.ATTRIBUTE
  instance_type = "t2.micro"
}
```

### Variables — Making Config Reusable

Without variables, you would have to hardcode values like region, instance type, and environment name. Variables let you write one config that works everywhere.

```hcl
# variables.tf — define what inputs the config accepts

variable "environment" {
  description = "Which environment: dev, staging, or prod"
  type        = string
  default     = "dev"                       # Used if no value is provided

  validation {                              # Optional: reject invalid inputs
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Must be dev, staging, or prod."
  }
}

variable "instance_type" {
  description = "EC2 instance size"
  type        = string
  default     = "t2.micro"
}

variable "instance_count" {
  description = "How many servers to create"
  type        = number
  default     = 1
}

variable "allowed_ips" {
  description = "IPs allowed to access the server"
  type        = list(string)
  default     = ["0.0.0.0/0"]
}
```

```hcl
# main.tf — use variables with var.NAME syntax

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type         # use var.VARIABLE_NAME

  tags = {
    Name        = "server-${var.environment}"  # string interpolation
    Environment = var.environment
  }
}
```

### Setting Variable Values

```bash
# Method 1: Command line flag
terraform apply -var="environment=prod" -var="instance_type=t3.large"

# Method 2: terraform.tfvars file (auto-loaded)
# Create terraform.tfvars:
environment    = "prod"
instance_type  = "t3.large"
instance_count = 3

# Method 3: Environment variables (useful in CI/CD)
export TF_VAR_environment="prod"
export TF_VAR_instance_type="t3.large"
terraform apply

# Method 4: Named .tfvars file (pass with -var-file)
terraform apply -var-file="prod.tfvars"
```

Variable precedence order (highest wins): CLI `-var` flag → `.tfvars` file → `*.auto.tfvars` → `terraform.tfvars` → environment variables → default value.

### Outputs — Exposing Useful Information

After Terraform creates resources, outputs let you print important values like the server's IP address or the database endpoint.

```hcl
# outputs.tf

output "server_ip" {
  description = "Public IP address of the web server"
  value       = aws_instance.web.public_ip    # grabs the IP after creation
}

output "server_dns" {
  description = "Public DNS name of the web server"
  value       = aws_instance.web.public_dns
}

output "bucket_name" {
  description = "Name of the S3 bucket"
  value       = aws_s3_bucket.app_storage.bucket
}

output "db_password" {
  description = "Database password"
  value       = var.db_password
  sensitive   = true              # Hides value in terminal output — shows as <sensitive>
}
```

```bash
# See output values after apply
terraform output

# See a specific output
terraform output server_ip

# Get all outputs as JSON (useful in scripts)
terraform output -json
```

-

## Terraform State — The Most Important Concept

State is what makes Terraform fundamentally different from a simple script. Understanding state is the difference between using Terraform confidently and being confused why things aren't working.

Every time Terraform creates a resource, it writes the details into a file called `terraform.tfstate`. This file is Terraform's memory. The next time you run `terraform plan`, it reads this file to know what already exists, compares it to your current `.tf` files, and shows only the changes needed.

Without state, Terraform would have no way to know that the server it created last week is the same server referenced in your current config. It would try to create a new one every time. State is what gives Terraform the ability to update and delete — not just create.

![Terraform state management](https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=800&q=80)

### Local State vs Remote State

![Add image here: diagram showing two developers on laptops both connected to a shared S3 bucket in the middle labeled "Remote State", with a DynamoDB lock icon showing only one can write at a time]()

By default, Terraform stores state in a `terraform.tfstate` file in your project directory. This works fine when you are working alone, but it breaks down the moment you work with a team.

**Problems with local state:**
- Only you have the file — your teammate can't run Terraform
- If you delete the file, Terraform loses track of everything it created
- Two people running Terraform at the same time = corrupt state

**Remote state** stores the state file in a shared location everyone can access, with locking to prevent simultaneous writes.

```hcl
# backend.tf — configure S3 as the remote state backend

terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"    # S3 bucket to store state
    key            = "prod/terraform.tfstate"        # path inside the bucket
    region         = "us-east-1"
    encrypt        = true                            # encrypt the state file at rest
    dynamodb_table = "terraform-state-lock"          # DynamoDB table for locking
    # Locking prevents two people from running apply at the same time
  }
}
```

After adding a backend config, run `terraform init` to migrate your local state to the remote backend.

### State Commands — Working With State

```bash
# List all resources Terraform knows about
terraform state list

# Show full details of a specific resource
terraform state show aws_instance.web_server

# Inspect the entire state file in a readable format
terraform show

# Remove a resource from state WITHOUT destroying the real resource
# Use this when you want to "forget" a resource without deleting it
terraform state rm aws_instance.web_server

# Move a resource to a new name in state (rename without recreating)
terraform state mv aws_instance.old_name aws_instance.new_name

# Download the remote state to inspect locally
terraform state pull > state-backup.json
```

**Critical rules about state:**
- Never edit the `.tfstate` file by hand — always use `terraform state` commands
- Never commit a state file containing secrets to Git
- Always use remote state with locking when working in a team

### Workspaces — Multiple Environments

Workspaces let you use the same configuration for multiple environments (dev, staging, prod) each with their own separate state.

```bash
# Create a new workspace
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Switch to a workspace
terraform workspace select prod

# See which workspace you're currently in
terraform workspace show

# List all workspaces
terraform workspace list
```

```hcl
# Reference the current workspace in your config
resource "aws_instance" "web" {
  # Use a bigger server in prod, smaller in dev
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t2.micro"

  tags = {
    Environment = terraform.workspace    # auto-set to current workspace name
  }
}
```

-

## Modules — Reusable Infrastructure Blocks

As your infrastructure grows, you will notice yourself writing the same patterns over and over. Every time you set up a web application, you create a VPC, subnets, security groups, EC2 instances, and a load balancer. Writing this from scratch every time is wasteful and inconsistent.

Modules are Terraform's solution to this. A module is simply a folder containing `.tf` files that you can call from other configurations, just like a function in programming. You define the module once, then call it with different inputs each time — one call for dev, one for prod, one for a new client.

Modules are also how the Terraform community shares infrastructure patterns. The Terraform Registry has thousands of free modules for common setups — VPCs, EKS clusters, RDS databases, and more. Instead of building from scratch, you use a battle-tested community module.

### Module Structure

![Add image here: folder tree diagram showing modules/ directory with vpc/, web-server/, rds/ subfolders, each containing main.tf variables.tf outputs.tf — like Lego blocks that snap together]()

```
modules/
  vpc/
    main.tf         ← The actual VPC resources
    variables.tf    ← What inputs the module accepts
    outputs.tf      ← What values the module returns
    README.md       ← Document what the module does

  web-server/
    main.tf
    variables.tf
    outputs.tf
```

### Writing a Simple Module

```hcl
# modules/web-server/variables.tf
variable "environment" {
  description = "Environment name (dev, prod)"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance size"
  type        = string
  default     = "t2.micro"
}

variable "vpc_id" {
  description = "VPC to launch the server in"
  type        = string
}
```

```hcl
# modules/web-server/main.tf
resource "aws_instance" "server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  tags = {
    Name        = "${var.environment}-web-server"
    Environment = var.environment
  }
}

resource "aws_security_group" "web" {
  name   = "${var.environment}-web-sg"
  vpc_id = var.vpc_id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

```hcl
# modules/web-server/outputs.tf
output "server_ip" {
  value = aws_instance.server.public_ip
}

output "security_group_id" {
  value = aws_security_group.web.id
}
```

### Calling a Module

```hcl
# root main.tf — calling the module
module "dev_server" {
  source        = "./modules/web-server"    # path to local module
  environment   = "dev"
  instance_type = "t2.micro"
  vpc_id        = aws_vpc.main.id
}

module "prod_server" {
  source        = "./modules/web-server"    # same module, different inputs
  environment   = "prod"
  instance_type = "t3.large"
  vpc_id        = aws_vpc.main.id
}

# Use module outputs
output "dev_server_ip" {
  value = module.dev_server.server_ip       # module.NAME.OUTPUT_NAME
}
```

### Using Public Registry Modules

```hcl
# Use the official AWS VPC module from the Terraform Registry
# No need to build a VPC from scratch — this module handles everything
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"    # registry address
  version = "~> 5.0"                           # pin the version

  name = "my-production-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
}

# Use the VPC module's output in another resource
resource "aws_instance" "app" {
  subnet_id = module.vpc.private_subnets[0]   # put server in first private subnet
}
```

```bash
# After adding a module, always re-run init to download it
terraform init
```

-

## Terraform CLI Commands Deep Dive

Every Terraform operation happens through the CLI. Knowing these commands well — what they do, when to use them, and what options they accept — makes you significantly faster and more confident.

The most important thing to understand: `terraform plan` and `terraform apply` are your primary commands. Init is just setup. Destroy is for cleanup. The other commands are for inspection and management. Build the habit of always running plan before apply — it is your safety net.

### Essential Commands

```bash
# terraform init — ALWAYS the first command in any project
# Downloads providers, sets up backends, installs modules
terraform init

# If you change provider versions or add a new module, run:
terraform init -upgrade

# terraform validate — check your HCL syntax is correct
# Fast, local check — no cloud calls needed
terraform validate
# Success! The configuration is valid.

# terraform fmt — auto-format your .tf files to standard style
terraform fmt                     # format all files in current directory
terraform fmt -check              # check if files need formatting (exit 1 if yes)
terraform fmt -recursive          # format all subdirectories too
```

### Plan and Apply in Detail

```bash
# terraform plan — preview what will change
terraform plan

# Save the plan to a file (ensures apply runs EXACTLY what was planned)
terraform plan -out=tfplan

# Apply the saved plan — no confirmation prompt needed (great for CI/CD)
terraform apply tfplan

# Plan for a specific resource only — useful when debugging
terraform plan -target=aws_instance.web_server

# Pass variable values at plan time
terraform plan -var="environment=prod" -var-file="prod.tfvars"

# Show what WOULD be destroyed (without actually destroying)
terraform plan -destroy

# terraform apply — run the plan and create/modify/destroy resources
terraform apply                   # interactive — asks for confirmation
terraform apply -auto-approve     # skip the yes/no prompt (use in automation)
terraform apply -target=module.vpc # only apply changes to one module
```

### Destroy Commands

```bash
# Destroy ALL resources managed by this configuration
terraform destroy

# Auto-approve without confirmation (dangerous — double check before using)
terraform destroy -auto-approve

# Destroy only specific resources
terraform destroy -target=aws_instance.old_server
```

### Inspection Commands

```bash
# Show current state in human-readable format
terraform show

# Show a specific saved plan file
terraform show tfplan

# List all resources in state
terraform state list

# Show details of one resource
terraform state show aws_instance.web_server

# Show all output values
terraform output

# Get one specific output
terraform output server_ip

# Get outputs as JSON (for scripts)
terraform output -json

# Sync state with real infrastructure (detect manual changes)
terraform apply -refresh-only
```

### Import Existing Resources

If you have infrastructure that was created manually (before you started using Terraform), you can import it into Terraform state so Terraform starts managing it.

```bash
# Import a manually created EC2 instance
terraform import aws_instance.web_server i-1234567890abcdef0

# Import a resource inside a module
terraform import module.vpc.aws_vpc.this vpc-0abc123def456

# Terraform 1.5+ can generate config for you
terraform plan -generate-config-out=imported.tf
```

### Debugging

```bash
# Enable detailed logging
export TF_LOG=DEBUG
terraform apply

# Save logs to a file
export TF_LOG_PATH=./terraform-debug.log
terraform apply

# Turn off logging
unset TF_LOG
```

-

## Expressions, Loops, and Dynamic Config

HCL is not just a static config language — it has logic built in. You can loop over lists, use conditional expressions, call functions, and generate dynamic blocks. These features let you write compact, flexible configurations instead of repeating the same blocks over and over.

This is where beginners often feel overwhelmed, but the patterns are simple once you see them. Master `count`, `for_each`, and `for` expressions and you can handle almost any real-world configuration.

### count — Create Multiple Resources

```hcl
# Create 3 EC2 instances with a single resource block
resource "aws_instance" "web" {
  count         = 3                            # creates web[0], web[1], web[2]
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"

  tags = {
    Name = "web-server-${count.index + 1}"    # web-server-1, web-server-2, web-server-3
  }
}

# Reference a specific instance
output "first_server_ip" {
  value = aws_instance.web[0].public_ip
}

# Reference all IPs as a list
output "all_server_ips" {
  value = aws_instance.web[*].public_ip       # [*] is the splat operator — grabs all
}
```

### for_each — Better Than count for Most Cases

`count` uses numeric indexes (0, 1, 2). `for_each` uses meaningful keys, which makes state management safer — deleting one item doesn't shift all the indexes.

```hcl
# Create an IAM user for each name in the set
resource "aws_iam_user" "team" {
  for_each = toset(["alice", "bob", "charlie"])    # toset() removes duplicates

  name = each.key                                   # "alice", "bob", "charlie"
}

# for_each with a map — key and value both available
variable "servers" {
  default = {
    web  = "t2.micro"
    api  = "t3.small"
    db   = "t3.medium"
  }
}

resource "aws_instance" "servers" {
  for_each      = var.servers

  ami           = data.aws_ami.ubuntu.id
  instance_type = each.value                      # t2.micro, t3.small, t3.medium

  tags = {
    Name = each.key                               # "web", "api", "db"
  }
}
```

### for Expressions — Transform Lists and Maps

```hcl
locals {
  # Transform a list: make all names uppercase
  upper_names = [for name in ["alice", "bob"] : upper(name)]
  # Result: ["ALICE", "BOB"]

  # Filter a list: only keep items matching a condition
  prod_servers = [for s in var.servers : s if s.env == "prod"]

  # Build a map from a list
  name_to_type = { for s in var.servers : s.name => s.instance_type }
}
```

### Conditional Expressions

```hcl
# Syntax: condition ? value_if_true : value_if_false
# Same as a ternary operator in most programming languages

resource "aws_instance" "web" {
  instance_type = var.environment == "prod" ? "t3.large" : "t2.micro"
  # Use t3.large in prod, t2.micro in everything else
}

# Conditionally create a resource (count = 1 creates it, count = 0 skips it)
resource "aws_eip" "nat" {
  count = var.environment == "prod" ? 1 : 0   # Only create an Elastic IP in prod
}
```

### locals — Compute Values Once, Use Everywhere

```hcl
locals {
  # Compute once, reference anywhere with local.NAME
  name_prefix  = "${var.project}-${var.environment}"    # "myapp-prod"
  common_tags  = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_instance" "web" {
  tags = merge(local.common_tags, { Name = "${local.name_prefix}-web" })
  # merge() combines two maps — common_tags + the extra Name tag
}
```

### Dynamic Blocks — Generate Repeated Nested Blocks

Sometimes a resource has a configuration block that can appear multiple times — like multiple ingress rules in a security group. Instead of writing each one by hand, use `dynamic`.

```hcl
variable "ingress_rules" {
  default = [
    { port = 80,  description = "HTTP" },
    { port = 443, description = "HTTPS" },
    { port = 22,  description = "SSH" },
  ]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules              # one ingress block per rule
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
      description = ingress.value.description
    }
  }
}
```

-

## Lifecycle Rules and Resource Protection

The lifecycle block gives you fine-grained control over how Terraform handles specific resources. This is essential in production environments where you absolutely cannot afford to accidentally delete a database or cause downtime during an update.

Every production database should have `prevent_destroy = true`. Every high-traffic resource that can be updated without downtime should use `create_before_destroy`. These are not optional — they are the difference between safe production infrastructure and dangerous infrastructure.

### The lifecycle Block

```hcl
resource "aws_db_instance" "production_db" {
  identifier = "prod-postgres"
  engine     = "postgres"
  instance_class = "db.t3.medium"

  lifecycle {
    # NEVER destroy this resource, even if you run terraform destroy
    # Terraform will throw an error if you try
    prevent_destroy = true

    # Create the replacement FIRST, then destroy the old one
    # This gives you zero-downtime updates
    create_before_destroy = true

    # Ignore changes to these attributes made outside Terraform
    # Useful when AWS auto-updates things like engine_version
    ignore_changes = [
      engine_version,       # AWS handles minor version upgrades
      snapshot_identifier,  # set during restore, not managed after
    ]

    # Validate config before applying — fail early with a clear error
    precondition {
      condition     = var.environment == "prod" ? var.instance_class != "db.t3.micro" : true
      error_message = "Production databases cannot use db.t3.micro — too small."
    }
  }
}
```

### Explicit Dependencies

Terraform automatically detects dependencies when you reference one resource's attribute in another. But sometimes there is a dependency Terraform can't see — for example, an IAM policy must be attached before a server tries to use it.

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"

  # Explicitly tell Terraform: don't create this until the IAM role is ready
  depends_on = [
    aws_iam_role.app_role,
    aws_iam_role_policy_attachment.app_policy,
  ]
}
```

-

## CI/CD with GitHub Actions

Running Terraform locally is fine when you are learning, but in real teams, everyone needs to be able to run infrastructure changes in a controlled, auditable way. That is where CI/CD comes in.

With GitHub Actions, you can automatically run `terraform plan` on every pull request so reviewers can see exactly what infrastructure changes are being proposed. Then when the PR merges, the pipeline automatically runs `terraform apply`. No one has to remember to run Terraform from their laptop. No credentials live on anyone's machine.

![Terraform in CI/CD pipelines](https://images.unsplash.com/photo-1537884944318-390069bb8665?auto=format&fit=crop&w=800&q=80)

### Complete GitHub Actions Terraform Pipeline

```yaml
# .github/workflows/terraform.yml
name: Terraform CI/CD

on:
  push:
    branches: [main]
    paths: ['infrastructure/**']    # Only run when infra files change
  pull_request:
    branches: [main]
    paths: ['infrastructure/**']

permissions:
  id-token: write                   # Required for OIDC AWS auth (no long-lived keys)
  contents: read
  pull-requests: write              # Required to post plan output as PR comment

env:
  TF_VERSION: "1.7.5"
  AWS_REGION: "us-east-1"
  WORKING_DIR: "infrastructure/prod"

jobs:
  terraform:
    runs-on: ubuntu-latest
    environment: production
    defaults:
      run:
        working-directory: ${{ env.WORKING_DIR }}

    steps:
      - uses: actions/checkout@v4

      # Authenticate with AWS using OIDC — no access keys stored as secrets
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsRole
          aws-region: ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Format Check
        run: terraform fmt -check -recursive

      - name: Terraform Init
        run: terraform init

      - name: Terraform Validate
        run: terraform validate

      - name: Terraform Plan
        id: plan
        run: terraform plan -out=tfplan -no-color

      # Post the plan output as a comment on the Pull Request
      - name: Comment Plan on PR
        uses: actions/github-script@v7
        if: github.event_name == 'pull_request'
        with:
          script: |
            const output = `#### Terraform Plan
            \`\`\`
            ${{ steps.plan.outputs.stdout }}
            \`\`\``;
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            });

      # Only apply on merge to main — not on PRs
      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: terraform apply -auto-approve tfplan
```

-

## Best Practices and Production Checklist

Learning Terraform is one thing. Using it safely in production is another. These are the habits that separate engineers who have had production incidents from engineers who haven't.

Most production Terraform mistakes come down to three things: not using remote state (causes team conflicts), not pinning versions (causes surprise breaking changes), and not reviewing plans carefully (causes accidental deletions). Follow the checklist below and you avoid 90% of common Terraform problems.

### The Golden Rules

```hcl
# 1. Always pin provider versions — never let them float
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"         # OK: allows 5.x patch updates
      # AVOID: version = "latest" or no version at all
    }
  }
}

# 2. Use remote state — never work with local state in a team
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}

# 3. Protect critical resources from accidental deletion
resource "aws_db_instance" "main" {
  lifecycle {
    prevent_destroy = true
  }
}

# 4. Mark sensitive outputs — prevents secrets leaking in logs
output "db_password" {
  value     = random_password.db.result
  sensitive = true
}

# 5. Tag EVERYTHING — essential for cost tracking and debugging
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
    Owner       = var.team_name
  }
}
```

### Secrets Management

Never put passwords or API keys in your `.tf` files. Terraform has several safe ways to handle secrets.

```hcl
# Option 1: Pull from AWS Secrets Manager at runtime
data "aws_secretsmanager_secret_version" "db_creds" {
  secret_id = "prod/database/credentials"
}

locals {
  db_creds = jsondecode(data.aws_secretsmanager_secret_version.db_creds.secret_string)
}

resource "aws_db_instance" "main" {
  username = local.db_creds.username
  password = local.db_creds.password
}

# Option 2: Pass sensitive values via environment variables (in CI/CD)
# export TF_VAR_db_password="super_secret"
# terraform apply
# Never in the .tf file itself
```

### Pre-Apply Checklist

Before running `terraform apply` on production, always go through this checklist:

| Check | Command | What to Look For |
|---|---|---|
| Format files | `terraform fmt -check` | No formatting issues |
| Validate syntax | `terraform validate` | "Success! The configuration is valid." |
| Review the plan | `terraform plan` | Expected changes only — no surprise destroys |
| Check destroy count | look at plan output | Should usually be 0 destroys |
| Verify target | check `workspace show` | You're in the right workspace |
| Secret safety | search for sensitive values | No hardcoded secrets |

-

## Atlantis, Drift Detection, and Cross-Team State

Three concepts you will encounter quickly once you move beyond solo Terraform work. You do not need to master these on day one, but knowing they exist and what problem each one solves will save you a lot of confusion when you join a team or work on a real project.

Atlantis is the standard way teams run Terraform without anyone needing credentials on their laptop. Drift detection is how you catch when someone manually changed infrastructure outside Terraform. Remote state data sources are how separate Terraform projects talk to each other.

All three are about the same core theme: Terraform works best when it is the single source of truth, changes go through a controlled process, and teams can share infrastructure cleanly.

![Team collaboration and Terraform automation](https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80)

### Atlantis — Pull Request Automation

Running Terraform from your laptop is fine for learning. But in a real team, you need a process where every infrastructure change goes through a pull request, gets reviewed, and is applied automatically on merge — with no one needing AWS credentials on their personal machine.

Atlantis is a self-hosted tool that does exactly this. When someone opens a PR that changes a `.tf` file, Atlantis automatically runs `terraform plan` and posts the output as a comment. Reviewers see the exact changes before approving. On merge, Atlantis runs `terraform apply`. Every change is tracked in Git with a full audit trail.

```yaml
# atlantis.yaml — tells Atlantis which directories to watch
version: 3

projects:
  - name: prod-app
    dir: infrastructure/environments/prod/app   # watch this folder
    workspace: default
    autoplan:
      when_modified: ["**/*.tf", "**/*.tfvars"] # trigger on .tf file changes
      enabled: true
    apply_requirements:
      - approved      # at least 1 PR approval required before apply
      - mergeable     # PR must have no conflicts
```

The result: no one types `terraform apply` locally against production ever again. Everything goes through Git → PR → review → merge → auto-apply. This is the workflow at most mature engineering teams.

### Drift Detection — When Reality Diverges from Code

Drift happens when someone manually changes infrastructure outside of Terraform — for example, logging into the AWS console and changing a security group rule by hand. Now the real infrastructure no longer matches what your `.tf` files describe. This is called **configuration drift**, and it causes mysterious plan failures and unexpected behavior.

```bash
# Check if real infrastructure matches your Terraform state
# This reads from your cloud provider and shows any differences
terraform plan -refresh-only

# Example output when drift is detected:
# ~ aws_security_group.web will be updated in-place
#   ~ ingress {
#       + cidr_blocks = ["203.0.113.5/32"]  # someone added this manually
#     }

# If you want to accept the drift and update state to match reality:
terraform apply -refresh-only

# If you want to revert the manual change and restore what Terraform defines:
terraform apply   # normal apply overwrites the manual change
```

The key habit: if you ever change infrastructure manually in the console for any reason, immediately update your `.tf` files to match, or run `terraform apply` to restore the correct state. Never let drift accumulate.

### Remote State Data Source — Sharing Between Teams

In larger organizations, different teams manage different parts of infrastructure in separate Terraform projects with separate state files. The networking team manages VPCs and subnets. The application team manages EC2 and RDS. The app team needs the VPC ID from the networking team's state — but they should not need to copy-paste it or hardcode it.

The remote state data source solves this cleanly. One team's outputs become another team's inputs.

```hcl
# In the app team's configuration — read outputs from the networking team's state
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "company-terraform-state"
    key    = "prod/network/terraform.tfstate"   # path to the networking team's state
    region = "us-east-1"
  }
}

# Now use the VPC ID directly — no hardcoding, always up to date
resource "aws_instance" "app_server" {
  ami       = data.aws_ami.ubuntu.id
  subnet_id = data.terraform_remote_state.network.outputs.private_subnet_ids[0]
  # outputs.WHATEVER matches what the networking team defined in their outputs.tf
}
```

This pattern keeps teams independent — the networking team can update their infrastructure, and the app team automatically gets the new values on next apply without any manual coordination.

-

## Quick Reference

### Core Commands

| Command | What It Does |
|---|---|
| `terraform init` | Initialize workspace, download providers and modules |
| `terraform validate` | Check syntax without contacting cloud provider |
| `terraform fmt` | Auto-format all .tf files |
| `terraform plan` | Preview what will change |
| `terraform apply` | Execute the plan and make real changes |
| `terraform destroy` | Delete all managed resources |
| `terraform output` | Show output values |
| `terraform state list` | List all resources in state |
| `terraform import` | Import existing infrastructure into state |

### HCL Block Types

| Block | Purpose | Example |
|---|---|---|
| `resource` | Create and manage infrastructure | `resource "aws_instance" "web" {}` |
| `data` | Read existing resources (read-only) | `data "aws_ami" "ubuntu" {}` |
| `variable` | Define input parameters | `variable "env" { type = string }` |
| `output` | Expose values after apply | `output "ip" { value = aws_instance.web.public_ip }` |
| `locals` | Compute reusable values | `locals { prefix = "app-prod" }` |
| `module` | Call a reusable module | `module "vpc" { source = "./modules/vpc" }` |
| `terraform` | Configure Terraform itself | `terraform { required_version = ">= 1.2" }` |
| `provider` | Configure a provider | `provider "aws" { region = "us-east-1" }` |

### Comparison: Terraform vs AWS CloudFormation

| Feature | Terraform | AWS CloudFormation |
|---|---|---|
| Works with | Any cloud (AWS, Azure, GCP, 1000+ more) | AWS only |
| Language | HCL — clean and readable | JSON or YAML — can get very verbose |
| State | You manage it (S3 + DynamoDB recommended) | AWS manages it automatically |
| Community | Huge — thousands of Registry modules | Smaller — AWS Service Catalog only |
| Multi-cloud | Yes — single workflow for all providers | No |
| Plan preview | `terraform plan` built-in | Change Sets (similar but more setup) |

### Common Variable Types

```hcl
variable "name"   { type = string }
variable "count"  { type = number }
variable "flag"   { type = bool }
variable "items"  { type = list(string) }
variable "config" { type = map(string) }
variable "server" {
  type = object({
    name          = string
    instance_type = string
    count         = number
  })
}
```

-

