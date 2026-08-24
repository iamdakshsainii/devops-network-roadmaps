roadmap: DevOps Roadmap
description: Dive into a complete beginner-friendly roadmap spanning local Linux foundations, version control, build streams, pipeline automation and cloud deployments securely.
color: #EC4899

# How to Use This Roadmap
group: Start Here
status: Live
This roadmap takes you from zero to job-ready DevOps engineer. You do not need to follow every step — pick the entry point that matches where you are right now and work forward from there.

## 🌱 I'm Completely New to Tech
* Start at Foundations — no prior experience needed
* Work through every step in order, top to bottom
* Each step builds directly on the one before it
* Budget roughly 6 to 12 months of consistent study and practice
* Focus on understanding concepts before memorizing commands
* You will be job-ready at the DevOps Engineer level by the end

## 🚀 I Know Programming but New to DevOps
* Skip Foundations if you are already comfortable with Linux and the terminal
* Start at Version Control and work forward from there
* Pay close attention to Docker, Kubernetes, and CI/CD — these are the core DevOps skills
* Budget roughly 3 to 5 months to complete the roadmap from this entry point

## ☁️ I Know DevOps, Want to Fill Gaps
* Skim the Beginner tier quickly — you likely know most of it
* Focus on the Intermediate tier — Cloud, IaC, and Monitoring are where most engineers have gaps
* The Interview Prep section is your final destination
* Budget roughly 1 to 2 months of focused study

## 🎯 I'm Preparing for Interviews
* Jump directly to the Interview Prep section
* Use the Beginner and Intermediate tiers as reference when you need to review a concept
* Practice building real projects — interviewers test what you can actually do, not what you have memorized

# Foundations (Start Here – Non-Negotiable)
group: Beginner
status: Live
Before touching DevOps tools, build your base:

# Version Control (Git) for devops
group: Beginner
status: Live
Complete notes from zero to professional - everything a DevOps engineer needs to know.

## What is Version Control
Picture this: you are building an automated deployment tool for a fintech company. You make one change to the rollback logic, push it to the server, and suddenly payments stop processing. You need to undo that change — but you have no idea what it looked like before you touched it.

So you resort to naming files like `deploy-tool.sh`, `deploy-tool-backup.sh`, `deploy-tool-FINAL.sh`, `deploy-tool-FINAL-v2.sh`. Sound familiar? That is not version control. That is panic-driven file management.

**Version control** is a system that records every change to your files over time — who made it, when, and why. You can travel back to any point in history, compare any two versions, and work with an entire team without anyone overwriting each other.

For a DevOps engineer, version control is the bedrock. Every shell script, every pipeline config, every Dockerfile, every Terraform module lives in version control. Nothing gets deployed from someone's laptop. Everything goes through the repository.

**The daily problems version control solves:**
* No history — you change something, it breaks, and there is no record of what it looked like before
* Overwriting work — two engineers edit the same config file, one saves last, the other's changes vanish
* No accountability — something blows up in production and nobody can trace who changed what
* Fear of change — engineers refuse to touch working code because there is no safety net
* Folder-based backups — copying directories with dates in the name, which is messy and unreliable

## Centralized vs Distributed Version Control
There are two architectural approaches. Understanding this is important because Git is distributed — and that distinction matters.

* Centralized (e.g. SVN): History lives only on a central server, requires network for every operation, server going down stops the team
* Distributed (e.g. Git): Every developer has full history locally, works offline, every clone is a complete backup
* Git is faster — most operations never touch the network
* Industry today: centralized is legacy only, distributed is the universal standard

Because Git is distributed, every engineer has the complete project history on their laptop. Delete the server and lose nothing — every developer's clone is a full copy of every commit ever made.

## What is Git
Git is a free, open-source distributed version control system written by **Linus Torvalds in 2005** — the same person who created the Linux kernel. He built it specifically for managing Linux kernel development, where thousands of contributors submit changes simultaneously.

Today it is the universal standard. Every company from two-person startups to Google, Netflix, and NASA uses Git.

**Git vs GitHub — Completely Different Things**

This confuses almost every beginner. They are not the same product.

* Git: version control software that runs locally on your machine, created by Linus Torvalds in 2005, fully offline capable
* GitHub: cloud hosting platform for Git repos, runs on Microsoft's servers, acquired by Microsoft in 2018
* Git does not need GitHub — it is fully offline capable
* GitHub alternatives include GitLab, Bitbucket, Gitea, and Azure Repos

Think of **Git** as the database engine and **GitHub** as the web application built on top of it. Git does all the actual version control work. GitHub is just a convenient place to store and share Git repositories online.

## Installing and Configuring Git
```bash
# Check if already installed
git --version

# Install on Ubuntu / Debian
sudo apt update && sudo apt install git

# Install on macOS
brew install git

# Install on Windows — download from git-scm.com
```

After installing, configure your identity. Git attaches your name and email to every commit — this is required before Git lets you commit anything.

```bash
# Set your identity (stored in ~/.gitconfig)
git config --global user.name "Priya Sharma"
git config --global user.email "priya@cloudops.dev"
git config --global core.editor "nano"
git config --global init.defaultBranch main
git config --global pull.rebase false

# Verify all settings
git config --list

# See the actual config file
cat ~/.gitconfig
```

The `--global` flag applies to all repos on your machine. To override for a single repo, run the same commands inside that repo without `--global`.

## The .git Folder — What Actually Is It
When you run `git init`, Git creates a hidden `.git` directory inside your project. This folder **is** the repository. Your actual project files are just the working copies — the real database lives in `.git`.

```bash
ls -la .git/
```

```
.git/
├── HEAD            → points to your current branch
├── config          → repo-level git configuration
├── objects/        → all your commits, file snapshots, trees
├── refs/
│   ├── heads/      → branch pointers
│   └── tags/       → tag pointers
└── hooks/          → scripts that fire on git events
```

**Never manually edit or delete `.git/`.** If you delete this folder, you lose all history permanently — your project files stay but every commit is gone. To "un-git" a project cleanly, just run `rm -rf .git` — files are untouched, only the history disappears.

## The Three States of Git
Every file in a Git project lives in one of three states. This is the single most important concept for understanding how Git works.

```
Working Directory       Staging Area          Repository (.git)
─────────────────       ────────────          ─────────────────
You edit files here  →  git add stages    →   git commit saves
                        specific changes       permanent snapshot
```

* **Modified**: You changed the file — Git sees the difference but hasn't recorded it
* **Staged**: You ran `git add` — Git has queued this change for the next commit
* **Committed**: The snapshot is permanently stored in `.git/objects/`

The staging area exists so you can craft precise commits. If you changed 10 files but only 3 belong together logically, stage those 3 and commit them as a unit. The other 7 wait for the next commit.

## Core Git Workflow
This is the loop you will repeat every working day.

```bash
# Initialize a new repository
git init

# Check what has changed
git status
git diff
git diff --staged

# Stage changes
git add .
git add src/healthcheck.sh
git add config/
git add -p

# Commit the snapshot
git commit -m "feat: add container healthcheck endpoint"

# See history
git log
git log --oneline
git log --oneline --graph --all
git log --oneline --since="3 days ago"
```

## Writing Good Commit Messages
A commit message is a letter to your future self — or to the engineer who has to debug this code at 2am six months from now.

**Commit messages that tell you nothing:**
```
update
fix
changes
wip
misc
```

**Commit messages that actually help:**
```
feat: add retry logic to webhook delivery service
fix: prevent race condition in cache invalidation under high load
chore: upgrade postgres driver from 4.2 to 4.8 for security patch
docs: add runbook for rotating database credentials
ci: parallelize test suite across 4 workers to cut runtime in half
```

**Conventional Commits — The Industry Standard**

Format: `type(optional-scope): description`

* `feat` — New feature or capability
* `fix` — Bug fix
* `chore` — Maintenance, dependency updates, config, tooling
* `docs` — Documentation only
* `refactor` — Code restructure with no behavior change
* `test` — Adding or fixing tests
* `ci` — CI/CD pipeline changes
* `perf` — Performance improvement
* `revert` — Reverting a previous commit

This is not just style. Tools like `semantic-release` and `standard-version` read these prefixes to automatically bump version numbers and generate changelogs.

## Connecting to Remote Repos — SSH vs HTTPS
Two authentication methods. SSH is the professional standard for engineers who push code daily.

**HTTPS — Simple to Start, Tedious Daily**
```bash
git clone https://github.com/cloudops-team/infra-scripts.git
# Prompts for username and personal access token on every push
```

**SSH — One-Time Setup, Never Enter Credentials Again**
```bash
# Step 1 — Generate a key pair (one time per machine)
ssh-keygen -t ed25519 -C "priya@cloudops.dev"

# Step 2 — View and copy your public key
cat ~/.ssh/id_ed25519.pub

# Step 3 — Add to GitHub
# Profile → Settings → SSH and GPG keys → New SSH key → paste and save

# Step 4 — Test the connection
ssh -T git@github.com

# Step 5 — Clone using SSH URL
git clone git@github.com:cloudops-team/infra-scripts.git
```

Your private key never leaves your machine. The public key is what you add to GitHub. They work as a pair — GitHub verifies your identity without ever knowing your password.

## Working with Remote Repositories
```bash
# Clone an existing repo
git clone git@github.com:cloudops-team/infra-scripts.git

# Connect a local repo to a remote
git remote add origin git@github.com:cloudops-team/infra-scripts.git

# See configured remotes
git remote -v

# Push commits to GitHub
git push origin main
git push -u origin main
git push
git push origin --tags

# Get changes from GitHub
git fetch
git pull
git pull --rebase
```

* `git fetch` — download all changes, touch nothing locally
* `git pull` — fetch and merge into current branch immediately

Many experienced engineers prefer `git fetch` first to review what changed before applying it.

## Branches — Parallel Lines of Work
A branch is an independent line of development. The default is `main`. When you work on a feature or fix, you create a branch — your changes are isolated and cannot affect `main` until you deliberately merge them.

```
main:           A ── B ── C ─────────────── G
                           \               /
feat/payment-v2:            D ── E ── F ──
```

```bash
# Create and switch to a new branch
git checkout -b feat/rate-limiter
git switch -c feat/rate-limiter

# List all branches
git branch
git branch -r
git branch -a
git branch -v

# Switch branches
git switch main

# Merge a branch into current branch
git checkout main
git merge feat/rate-limiter

# Delete a branch
git branch -d feat/rate-limiter
git branch -D feat/rate-limiter
git push origin --delete feat/rate-limiter
```

**Branch naming conventions:**
```
feat/jwt-token-refresh
fix/memory-leak-in-worker-pool
hotfix/critical-xss-vulnerability
chore/migrate-to-node-20
release/v3.1.0
```

## Merging and Rebasing
Two ways to combine branch histories. Both are important and both have the right time and place.

**Merge — Full History, Merge Commit**
```bash
git checkout main
git merge feat/rate-limiter
```

Creates a merge commit that joins the two branch histories. Every individual commit from the feature branch is preserved.

**Rebase — Linear History, No Merge Commit**
```bash
git checkout feat/rate-limiter
git rebase main
```

Rebase takes your feature commits and replays them one by one on top of the current tip of `main`. The result is a clean, straight, unbroken history.

* Merge: branches and merge commits visible, safe on shared branches, use when integrating a finished feature
* Rebase: linear straight timeline, **never rebase shared or pushed branches**, use for keeping local branch current

**The single most important rebase rule:** Never rebase commits that other people have already pulled. Rebasing rewrites history.

**Interactive Rebase — Cleaning Up Before Merging**
```bash
git rebase -i HEAD~5
```

Change `pick` to `squash`, `reword`, `drop`, or `fixup` to clean up messy WIP commits before merging a PR.

## Resolving Merge Conflicts
A conflict happens when two people edited the same lines in the same file and Git cannot automatically decide which version is correct.

```bash
git merge feat/notification-service
# CONFLICT (content): Merge conflict in src/mailer/config.js
```

Git marks the conflict clearly in the file:
```
<<<<<<< HEAD
  const MAX_RETRIES = 3;
  const RETRY_DELAY_MS = 1000;
=======
  const MAX_RETRIES = 5;
  const RETRY_DELAY_MS = 500;
>>>>>>> feat/notification-service
```

Delete the markers, keep what is correct, then:
```bash
git add .
git commit -m "merge: resolve conflict in mailer retry config"
```

## Undoing Things in Git
* Discard unstaged changes to one file: `git checkout -- src/config.js`
* Discard all unstaged changes: `git checkout -- .`
* Unstage a file (keep the changes): `git restore --staged src/config.js`
* Edit the last commit message: `git commit --amend -m "new message"`
* Undo last commit, keep changes staged: `git reset --soft HEAD~1`
* Undo last commit, keep changes unstaged: `git reset HEAD~1`
* Undo last commit, discard changes entirely: `git reset --hard HEAD~1`
* Safely undo a pushed commit: `git revert abc1234`
* Save work without committing: `git stash`
* Restore stashed work: `git stash pop`
* Apply one commit from another branch: `git cherry-pick abc1234`

**Reset vs Revert — The Critical Difference**

`git reset` rewinds history — rewrites the timeline. NEVER use on shared or already-pushed branches.

`git revert` creates a NEW commit that undoes a previous one — history is preserved — safe on shared branches.

**Stash — Your Temporary Shelf**
```bash
git stash
git stash save "half-done rate limiter"
git stash list
git stash pop
git stash apply stash@{2}
git stash drop stash@{0}
git stash clear
```

## Useful Git Commands for Daily DevOps Work
```bash
# Find WHO changed WHAT line and WHEN
git blame src/deploy-manager.js
git blame -L 40,60 src/deploy-manager.js

# Search through history
git log --oneline --grep="rate limit"
git log --author="Ravi"
git log --since="1 week ago"
git log --oneline -- src/mailer.js

# Inspect a specific commit
git show a3f9c12
git show a3f9c12 --stat

# Binary search to find when a bug was introduced
git bisect start
git bisect bad
git bisect good v2.1.0
git bisect reset

# Compare branches
git diff main..feat/audit-logs

# Tags
git tag v2.3.0
git tag -a v2.3.0 -m "Stable release"
git push origin v2.3.0
git push origin --tags
```

## The .gitignore File
A `.gitignore` file tells Git which files and directories to never track. Without it, secrets, compiled binaries, and system junk end up permanently in your repository history.

```gitignore
# Dependencies
node_modules/
vendor/
.venv/
__pycache__/

# Secrets and credentials
.env
.env.local
*.pem
*.key
serviceaccount.json

# Build output
dist/
build/
out/

# Logs
*.log
logs/

# OS and editor junk
.DS_Store
.vscode/
.idea/

# Infrastructure state
terraform.tfstate
terraform.tfstate.backup
.terraform/
*.tfvars
```

**Critical warning:** If you accidentally commit a secret to any repository — even a private one — rotate it immediately. Deleting the secret in the next commit does NOT remove it from Git history.

## What is GitHub
GitHub is a cloud platform that hosts Git repositories. It gives your local Git history a home on the internet and adds collaboration features — pull requests, code review, issue tracking, project boards, and CI/CD via GitHub Actions.

In modern DevOps, GitHub is not just storage. It is the event source that triggers the entire delivery pipeline.

**Key GitHub Features for DevOps Engineers:**
* Repositories — host code with full Git history and web UI
* Pull Requests — propose and review changes before merging
* Branch Protection — enforce quality gates, require reviews, passing CI
* GitHub Actions — built-in CI/CD triggered by repository events
* Secrets — encrypted storage for credentials used in workflows
* Packages (GHCR) — host Docker images alongside your code
* Dependabot — automated dependency updates and security alerts
* GitHub CLI — full control from the terminal
* Environments — deployment targets with approval gates

## Pull Requests — Code Review Workflow
A Pull Request (PR) is GitHub's mechanism for proposing changes before they enter `main`. This is how every professional engineering team works — nothing reaches production without a review, and CI must pass.

```
1.  Create a feature branch locally
2.  Write code, make commits
3.  Push the branch to GitHub
4.  Open a Pull Request on GitHub
5.  Teammates review the diff, leave comments
6.  Author addresses feedback, pushes new commits
7.  CI pipeline runs automatically on every push to the PR
8.  Reviewer approves when satisfied
9.  Merge into main
10. Branch deleted automatically
```

```bash
# Create a PR via GitHub CLI
gh pr create \
  --title "feat: add distributed rate limiter" \
  --body "Implements token bucket algorithm using Redis. Closes #88" \
  --reviewer devteam/backend-reviewers

gh pr list
gh pr view 34
gh pr checkout 34
gh pr review 34 --approve
gh pr merge 34 --squash --delete-branch
```

**Merge Strategies:**
* Merge commit — preserves all commits and branch structure, use when you want complete history
* Squash and merge — all PR commits combined into one, use when PR has messy WIP commits
* Rebase and merge — linear history, no merge commit, use when you want a clean timeline

## Forks — Contributing Without Direct Access
A fork is your personal copy of someone else's repository on your own GitHub account.

```bash
# Clone your fork
git clone git@github.com:your-username/infra-scripts.git
cd infra-scripts

# Add the original repo as upstream
git remote add upstream git@github.com:original-org/infra-scripts.git

# Keep your fork current
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

## Branch Protection Rules
Branch protection prevents broken, unreviewed code from reaching `main`. Configure at: Repository → Settings → Branches → Add rule.

**What you can require:**
* At least N pull request reviews before merging
* Specific CI status checks must pass
* Branch must be up to date before merging
* No direct pushes — everyone must use a PR
* No force pushes
* Require signed commits
* Restrict who can push or merge

## Branching Strategies
**Trunk-Based Development (Modern Standard)**

Everyone commits to `main` via short-lived branches that last hours or at most one to two days. CI runs on every push. Deployments happen automatically when CI passes. Feature flags hide unfinished work from users while code ships continuously.

**GitFlow (Scheduled Releases)**

Structured model with dedicated branches for features, releases, and emergency hotfixes. Suits teams with versioned software and planned release windows.

```
main         → production code, tagged with semantic versions
develop      → integration branch, features merge here first
feature/*    → one branch per feature, branched from develop
release/*    → final stabilization before production
hotfix/*     → emergency fix branched directly from main
```

* GitFlow: branch lifespan days to weeks, scheduled release cadence, best for desktop apps and versioned APIs
* Trunk-Based: branch lifespan hours to 2 days, continuous deployment, best for SaaS and microservices

## GitHub Actions — CI/CD Built Into GitHub
GitHub Actions is GitHub's built-in automation platform. Workflows are YAML files stored in `.github/workflows/` that run on GitHub-managed virtual machines whenever a trigger fires.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  run-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test
```

## Secrets Management in GitHub
Credentials needed by workflows must never be hardcoded in YAML files or anywhere in the repository.

Store them at: Repository → Settings → Secrets and variables → Actions → New repository secret

```bash
gh secret set REGISTRY_TOKEN --body "your-token-value"
gh secret list
```

```yaml
steps:
  - name: Push image to registry
    env:
      REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
    run: |
      echo "$REGISTRY_TOKEN" | docker login registry.example.com -u ci --password-stdin
      docker push registry.example.com/my-app:${{ github.sha }}
```

Secrets are encrypted at rest, masked in all logs, and never exposed after saving.

## Dependabot — Automated Dependency Updates
Dependabot scans your dependency files and opens PRs automatically when packages have newer versions or known security vulnerabilities.

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5

  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

## GitHub CLI — Everything from the Terminal
```bash
# Repositories
gh repo create infra-scripts --private
gh repo clone org-name/infra-scripts

# Pull Requests
gh pr create --title "feat: add distributed cache" --body "Redis-backed"
gh pr list
gh pr checkout 44
gh pr merge 44 --squash --delete-branch

# Issues
gh issue create --title "Memory leak in job scheduler" --label "bug,high-priority"
gh issue list --label "bug"

# Workflow runs
gh run list
gh run watch
gh run rerun 987654321 --failed

# Releases
gh release create v3.0.0 \
  --title "v3.0.0 — Distributed Rate Limiter" \
  --notes "See CHANGELOG.md for full details"
```

## How GitHub Fits Into the Full DevOps Pipeline
GitHub is not just where code is stored. It is the event source that drives the entire delivery system.

```
Engineer pushes code or merges a PR on GitHub
        ↓
GitHub Actions CI triggers automatically
lint → test → build Docker image → scan for vulnerabilities
        ↓
Image pushed to GitHub Container Registry (GHCR)
        ↓
ArgoCD detects the new image tag in the Helm chart
        ↓
Kubernetes deployment rolls out the new version
        ↓
Prometheus confirms pod health, Grafana shows metrics
        ↓
Slack notification: "✅ v3.0.1 deployed to production"
```

## Daily Git Command Reference
```bash
# Status and inspection
git status
git log --oneline --graph --all
git diff
git diff --staged
git blame src/scheduler.js
git show a3f9c12

# Staging and committing
git add .
git add -p
git commit -m "feat: description"
git commit --amend

# Branches
git switch -c feat/job-queue
git branch -a
git merge feat/job-queue
git rebase main
git rebase -i HEAD~3

# Remote operations
git remote -v
git fetch
git pull
git push origin branch-name
git push origin --tags

# Undoing
git stash
git stash pop
git revert a3f9c12
git reset --hard HEAD
git cherry-pick a3f9c12

# Tags
git tag v3.0.0
git push origin v3.0.0
```

## Quick Reference Card
**The Three States**
```
Modified → (git add) → Staged → (git commit) → Committed
```

**The Daily Loop**
```
git pull → make changes → git add → git commit → git push
```

**Safe vs Dangerous Commands:**
* Safe: `git revert`, `git merge`, `git stash`, `git fetch`, `git cherry-pick`
* Dangerous: `git reset --hard`, `git rebase` on shared branches, `git commit --amend` after pushing, `git push --force`

# Build & Package Management
group: Beginner
status: Live
Understand how apps are built and dependencies are managed.

## Package Managers
Learn how apps are built:
* Maven / Gradle (Java)
* npm / yarn (Node.js)

# Containers (Core DevOps Skill)
group: Beginner
status: Live
Learn what containerization is using Docker.

## 1. What is Docker & Containerization?
Docker is an open-source platform that packages applications and all their dependencies into standardized units called **containers**. Containers run consistently across any environment — developer laptops, CI servers, and cloud infrastructure — eliminating the classic "it works on my machine" problem.

Docker was released in **2013** by Solomon Hykes at dotCloud. It is built on top of existing Linux kernel primitives — **namespaces** and **cgroups** — and wraps them in a developer-friendly CLI and image format.

## 2. Installing & Core Components

## 3. Standard Operations & CLI Syntax

## 4. Crafting Custom Dockerfiles
A `Dockerfile` is a text file containing sequential instructions that Docker reads to build an image, layer by layer.

## 5. Docker Networking & Volume Persistence

## 6. Docker Compose Multi-Container Sets
Docker Compose is a tool for defining and running multi-container applications. All services, networks, and volumes are declared in a single `docker-compose.yml` file.

## 7. Enterprise Security & Image Reduction
Security is non-negotiable in production container workloads.

# Container Orchestration
group: Intermediate
status: Live
Scale containers like an expert with Kubernetes.

## Kubernetes Concepts
Learn Kubernetes (VERY important)

Concepts:
* Pods
* Services
* Deployments
* ConfigMaps & Secrets

# CI/CD (Automation Pipeline)
group: Intermediate
status: Live
This is the heart of DevOps, automate the pipeline.

## Continuous Integration
Tools:
* Jenkins (most popular)
* GitHub Actions (easier for beginners)

Learn:
* Pipelines
* Automated build, test, deploy

# Cloud Platforms (Pick One First)
group: Intermediate
status: Live
Start with AWS (most in-demand).

## AWS Core
Learn:
* EC2 (servers)
* S3 (storage)
* IAM (permissions)
* VPC (networking basics)

# Infrastructure as Code (IaC)
group: Intermediate
status: Live
Automate infrastructure builds accurately.

## 1. What is Terraform & Infrastructure as Code?
Terraform is an open-source **Infrastructure as Code (IaC)** tool created by HashiCorp in 2014. It allows you to define, provision, and manage infrastructure across any cloud provider — AWS, GCP, Azure, and hundreds of others — using a declarative configuration language called **HCL (HashiCorp Configuration Language)**.

Instead of clicking through cloud consoles or writing imperative shell scripts, you describe the **desired end state** of your infrastructure. Terraform figures out how to get there, what to create, what to modify, and what to destroy.

## 2. Core Concepts & Architecture

## 3. HCL Syntax & Configuration Language

## 4. Remote State & Backends
Managing state remotely is non-negotiable for team environments. Local state causes conflicts, data loss, and has no locking mechanism.

## 5. Modules — Reusable Infrastructure Components
Modules are the primary mechanism for code reuse in Terraform. A module is any directory containing `.tf` files. Every Terraform configuration is technically a module (the root module).

## 6. Terraform CLI Workflow & Commands

## 7. Production Patterns & Enterprise Best Practices

## 8. CI/CD Integration & Automation
Terraform in CI/CD pipelines requires careful handling of secrets, state locking, and plan approval gates for production changes.

## 9. Security, Secrets & Policy as Code

## 10. Advanced Patterns & Performance

# Monitoring & Logging
group: Intermediate
status: Live
Know how systems are tracked with dashboards.

## Grafana & Prometheus
Tools:
* Prometheus (metrics)
* Grafana (dashboards)
* ELK Stack (logs)

# Security Basics (DevSecOps Intro)
group: Intermediate
status: Live
Safeguard continuous workflows easily.

## Defensive Posture
* SSH keys
* Secrets management
* Basic cloud security

# Interview
group: Interview Prep
status: Live
Interview Experiences and Question/Answers