---
title: "Terraform - Command Line Quick Reference"
slug: "terraform-command-line-quick-reference"
category: "Terraform"
difficulty: "INTERMEDIATE"
readTime: 12
tags: "terraform, iac, hashicorp, state-management, devops"
status: "PUBLISHED"
accentColor: "#7B42BC"
description: "Terraform CLI quick reference — init, plan, apply, state management, workspaces, import, and troubleshooting commands for daily IaC work."
---

Terraform CLI quick reference — init, plan, apply, state management, workspaces, import, and troubleshooting commands for daily IaC work.

---

## Terraform — Command Line Quick Reference

### Init and Providers

Set up a working directory before anything else.

```bash
terraform init                          ## download providers, set up backend
terraform init -upgrade                 ## upgrade providers to latest allowed version
terraform init -reconfigure             ## reinitialize backend without migrating state
terraform version                       ## Terraform + provider versions
terraform providers                     ## list providers required by this config
```

**Parameter Breakdown:**
* `-upgrade`: Pulls newer provider versions within your version constraints
* `-reconfigure`: Use when switching backends without wanting to migrate existing state
* Always run `init` after pulling changes that touch `required_providers`

### Plan and Apply

Preview and execute infrastructure changes.

```bash
terraform plan                          ## preview changes
terraform plan -out=tfplan               ## save plan to apply later, exact match
terraform apply tfplan                  ## apply a saved plan, no prompt
terraform apply                         ## plan + prompt + apply in one step
terraform apply -auto-approve           ## skip the confirmation prompt
terraform plan -var="environment=staging"
terraform plan -var-file="staging.tfvars"
```

**Parameter Breakdown:**
* `-out=tfplan`: Guarantees the exact reviewed plan is what gets applied — preferred for CI/CD
* `-auto-approve`: Only use in automated pipelines with proper review gates upstream
* `-var-file`: Loads multiple variables from a file instead of individual `-var` flags

### State Management

Inspect and manipulate the state file directly.

```bash
terraform state list                    ## list every resource in state
terraform state show aws_instance.orders_api
terraform state mv aws_instance.old aws_instance.new
terraform state rm aws_instance.orphaned   ## remove from state, not from cloud
terraform state pull > backup.tfstate   ## download remote state locally
terraform state push backup.tfstate     ## upload local state to remote backend
```

**Parameter Breakdown:**
* `state rm`: Only removes Terraform's tracking — the real resource keeps running
* `state mv`: Renames a resource in state without destroying and recreating it
* `state pull` / `push`: Use for manual recovery — always back up before `push`

### Workspaces

Manage multiple environments from one configuration.

```bash
terraform workspace list
terraform workspace new staging
terraform workspace select staging
terraform workspace show                ## current active workspace
terraform workspace delete staging
```

**Parameter Breakdown:**
* Workspaces share the same `.tf` files but keep separate state per environment
* For meaningfully different environments (prod vs staging), separate directories are usually safer than workspaces
* `workspace delete`: Fails if the workspace still has resources tracked in its state

### Import

Bring existing infrastructure under Terraform management.

```bash
terraform import aws_instance.orders_api i-0a1b2c3d4e5f67890
terraform import 'aws_s3_bucket.backups' razorpay-prod-backups
terraform plan                          ## verify config now matches imported state
```

**Parameter Breakdown:**
* Import only populates state — you still must write the matching `.tf` resource block yourself
* Always run `plan` immediately after import to confirm config and real infrastructure match
* Quote resource addresses that contain special characters

### Output and Variables

Read computed values and pass inputs in.

```bash
terraform output                        ## all outputs
terraform output vpc_id                 ## one specific output
terraform output -json                  ## machine-readable for scripting
terraform output -raw db_endpoint       ## raw string, no quotes, for piping

export TF_VAR_environment=staging       ## env var picked up automatically
terraform apply -var="instance_count=3"
```

**Parameter Breakdown:**
* `TF_VAR_<name>`: Environment variable prefix Terraform reads automatically — useful in CI/CD
* `-json`: Required if piping output into `jq` or another tool
* `-raw`: Strips quotes, ideal for shell variable assignment

### Validate and Format

Catch errors before you ever run `plan`.

```bash
terraform validate                      ## syntax and internal consistency check
terraform fmt                           ## auto-format files in current dir
terraform fmt -recursive                ## format every .tf file in subdirectories
terraform fmt -check                    ## fail if formatting is needed, no changes made
terraform -version                      ## quick sanity check before running anything
```

**Parameter Breakdown:**
* `validate`: Does not check against the actual cloud provider — purely local consistency
* `fmt -check`: The version to run in CI — fails the build instead of silently rewriting files
* Run `validate` and `fmt -check` as pre-commit hooks to catch issues before a PR

### Destroy and Targeted Operations

Remove infrastructure, fully or selectively.

```bash
terraform destroy                       ## destroy everything in this state
terraform destroy -target=aws_instance.orders_api
terraform plan -destroy                 ## preview what destroy would remove
terraform apply -target=aws_instance.orders_api  ## apply changes to one resource only
```

**Parameter Breakdown:**
* `-target`: Scopes the operation to one resource — useful for emergencies, not routine workflow
* Repeated `-target` use is a sign your configuration should be split into smaller modules
* `plan -destroy`: Always preview before running a real `destroy` on shared infrastructure

### Troubleshooting

What to check when Terraform behaves unexpectedly.

```bash
## State lock stuck after a crashed run
terraform force-unlock LOCK_ID

## Provider version conflict
terraform init -upgrade

## Drift between state and real infrastructure
terraform plan -refresh-only
terraform apply -refresh-only

## Debug verbose provider/API calls
TF_LOG=DEBUG terraform plan 2> debug.log
```

**Parameter Breakdown:**
* `force-unlock`: Only run this if you've confirmed no other apply is actually in progress
* `-refresh-only`: Updates state to match real infrastructure without proposing other changes
* `TF_LOG=DEBUG`: Floods output with provider API calls — redirect to a file, don't read it raw

### Useful Flags and One-Liners

Shortcuts worth knowing for daily use.

```bash
terraform plan -compact-warnings        ## hide repetitive warning noise
terraform apply -parallelism=5          ## limit concurrent resource operations
terraform show -json tfplan | jq '.resource_changes[].address'

## List resources that would be destroyed in the next apply
terraform plan -out=tfplan && \
  terraform show -json tfplan | \
  jq -r '.resource_changes[] | select(.change.actions[]=="delete") | .address'
```

