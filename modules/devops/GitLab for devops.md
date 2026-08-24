---
title: "GitLab"
slug: "gitlab"
tags: "ci/cd, git, gitlab, CI-CD, GITLAB-PIPELINES, GIT, DEVOPS-TOOLS, GITLAB-RUNNER"
description: "A complete guide to GitLab - from version control and merge requests to building production-grade CI/CD pipelines, container registry, security scanning, and deployment automation.\n"
primaryKeyword: "gitlab for devops"
---

## What is GitLab & Why It Exists

Imagine your team is building a web application. You have five developers, all writing code on their own laptops. Without a central system, chaos happens fast — two people edit the same file and one overwrites the other, nobody knows who changed what, deploying to the server means manually copying files and hoping nothing breaks, and testing only happens when someone remembers to do it manually.

GitLab solves all of this in one place. It is a complete platform where your code lives, your team collaborates, your tests run automatically, and your deployments happen consistently — without manual work.

At its core, GitLab is a **Git repository hosting platform** — it stores your code and the complete history of every change ever made. But it goes far beyond storage. It connects version control, code review, issue tracking, automated testing, and deployment into a single workflow.

```
Developer writes code on their laptop
          ↓
Pushes to GitLab (code stored and versioned safely)
          ↓
GitLab automatically runs tests (catches bugs immediately)
          ↓
Team reviews the code in a Merge Request
          ↓
Code is merged → GitLab deploys it automatically
          ↓
Production updated — safely, consistently, with full audit trail
```

GitLab was founded by **Dmitriy Zaporozhets and Valery Sizov in October 2011**. It is open-source (Community Edition) and can be installed on your own servers — one of its biggest advantages over alternatives.

---

### GitLab vs GitHub vs Bitbucket

All three host Git repositories. The differences matter when choosing the right tool for your team.

| Feature | GitHub | GitLab | Bitbucket |
|---|---|---|---|
| Best known for | Open source community | DevOps, self-hosting | Atlassian/Jira ecosystem |
| Self-hosting | Paid (Enterprise) | Free (Community Edition) | Paid (Server) |
| CI/CD | GitHub Actions | Built-in (no extra tool) | Bitbucket Pipelines |
| Container Registry | Yes (GHCR) | Yes (built-in) | No |
| Unlimited private repos | Free (limited features) | Free | Free (limited) |
| Review Apps | Needs custom setup | Native built-in feature | No |
| Best for | Open source, Microsoft ecosystem | Full DevOps control | Teams using Jira |

**Choose GitLab when:**
- Your team needs full control over where code lives (compliance, security)
- You want CI/CD, registry, and issue tracking without stitching tools together
- You are self-hosting on your own infrastructure
- You need unlimited private repositories for free

---

### GitLab Editions

| Edition | Cost | Who Uses It |
|---|---|---|
| GitLab.com Free | Free | Individuals, open source, learning |
| GitLab.com Premium | Paid per user | Teams needing advanced CI/CD |
| GitLab.com Ultimate | Paid per user | Enterprise security and compliance |
| Community Edition (CE) | Free, self-hosted | Organizations wanting full control |
| Enterprise Edition (EE) | Paid, self-hosted | Enterprises with compliance needs |

> **Start here:** Create a free account at gitlab.com. You get unlimited private repos, CI/CD pipelines with 400 free minutes/month, and a container registry. No installation needed.

---

### How GitLab Fits into DevOps

GitLab is not just a code storage tool. It is the trigger point for your entire delivery pipeline. Every push, every merged request, every new tag fires events that other tools react to.

```
Code pushed to GitLab
          ↓
GitLab CI runs: tests → build → Docker image → security scan
          ↓
Image pushed to GitLab Container Registry
          ↓
ArgoCD or Flux detects new image tag
          ↓
Kubernetes rolls out the update
          ↓
Prometheus monitors health, Grafana shows metrics
          ↓
Team notified in Slack: deployment complete
```

Master GitLab and you master the starting point of every modern DevOps pipeline.

---

## Git Fundamentals (Inside GitLab Context)

GitLab is built on top of Git. You cannot use GitLab effectively without understanding Git first. This section covers exactly what you need — no more, no less.

Git is a system that tracks every change to your files. Every time you save a snapshot (called a **commit**), Git records what changed, who changed it, and when. You can go back to any previous state, compare any two versions, and work on multiple versions simultaneously using branches.

---

### The Three States of Git

Every file in a Git project is always in one of three states. This is the most important concept to understand.

```
Working Directory      Staging Area         Repository
─────────────────      ────────────         ──────────
You edit files here → git add stages   → git commit saves
                       chosen changes      permanent snapshot
```

| State | What It Means |
|---|---|
| **Modified** | You changed the file — Git sees the difference but has not recorded it |
| **Staged** | You ran `git add` — Git has queued this change for the next commit |
| **Committed** | The snapshot is permanently saved in Git history |

The staging area exists so you can craft precise commits. If you changed 10 files but only 3 belong together logically, stage those 3 and commit them as one unit. The other 7 wait.

---

### The .git Folder — What It Actually Is

When you run `git init`, Git creates a hidden `.git` folder in your project. This folder **is** the repository. Everything Git knows — all history, all branches, all commits — lives here.

```
.git/
├── HEAD          → points to your current branch
├── config        → repo-level git configuration
├── objects/      → all your commits and file snapshots stored compressed
├── refs/
│   ├── heads/    → one file per branch, containing the latest commit SHA
│   └── tags/     → version tags
└── hooks/        → scripts that fire on git events (pre-commit, post-push, etc.)
```

Never manually edit or delete `.git/`. Deleting it loses all history permanently — your project files stay but every commit disappears.

---

### Core Git Workflow

This is the loop you repeat every working day.

```bash
# Check what has changed since the last commit
git status

# See exact line-by-line changes
git diff                          # unstaged changes
git diff --staged                 # staged changes ready to commit

# Stage changes
git add .                         # stage everything
git add src/server.js             # stage one specific file
git add -p                        # interactively choose which chunks to stage

# Commit the snapshot
git commit -m "feat: add healthcheck endpoint"

# See history
git log --oneline                 # compact one-line per commit
git log --oneline --graph --all   # visual branch graph — use this daily
```

---

### Writing Good Commit Messages

A commit message is a note to your future self — or to the engineer debugging this at 2am six months from now.

**Useless messages:**
```
update
fix
wip
changes
asdfgh
```

**Useful messages:**
```
feat: add retry logic to the email delivery service
fix: prevent crash when config file is missing on startup
chore: upgrade postgres driver to v4.8 for security patch
docs: add runbook for rotating API credentials
refactor: extract notification logic into separate module
```

### Conventional Commits Standard

Most teams use this format: `type: short description`

| Type | When to Use |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `chore` | Maintenance, dependency updates, config changes |
| `docs` | Documentation only |
| `refactor` | Code restructure — no behavior change |
| `test` | Adding or fixing tests |
| `ci` | Pipeline changes |
| `perf` | Performance improvement |

Tools like `semantic-release` read these prefixes to automatically generate changelogs and bump version numbers.

---

### Branches — What and Why

A branch is an independent line of development. The default is `main`. When you work on a feature or fix, you create a branch — your changes cannot affect `main` until you deliberately merge.

```
main:       A ── B ── C ──────────────── G  ← merge commit
                       \               /
feat/login:             D ── E ── F ──
```

Ten engineers on ten branches simultaneously — no one steps on each other. When features are complete, they merge through review one at a time.

```bash
# Create and switch to a new branch
git checkout -b feat/user-login
git switch -c feat/user-login        # modern syntax — same result

# List branches
git branch                           # local branches
git branch -a                        # all including remote

# Switch branches
git checkout main
git switch main

# Delete a branch after merging
git branch -d feat/user-login        # safe delete
git branch -D feat/user-login        # force delete
git push origin --delete feat/user-login  # delete from GitLab too
```

**Branch naming conventions:**
```
feat/payment-gateway-integration
fix/null-pointer-in-worker-pool
hotfix/critical-auth-vulnerability
chore/upgrade-to-node-20
release/v2.4.0
```

---

## Installation & Setup

### Option 1 — GitLab.com (Start Here)

Go to `https://gitlab.com`, create a free account, and you are ready. This is how most people start — no servers to manage, no installation needed. Everything in this guide works on gitlab.com.

---

### Option 2 — Self-Hosted on Ubuntu

The Omnibus package is the recommended way to install GitLab on your own server. It bundles everything GitLab needs — Ruby, PostgreSQL, Redis, Nginx — into one installer. You do not install these separately.

```bash
# Step 1 — Install dependencies
sudo apt-get update
sudo apt-get install -y curl openssh-server ca-certificates postfix
# postfix handles GitLab's email notifications

# Step 2 — Add the GitLab package repository
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash

# Step 3 — Install GitLab Community Edition
# Replace your-server-ip with your actual server IP or domain
sudo EXTERNAL_URL="http://your-server-ip" apt-get install gitlab-ce

# Step 4 — Apply configuration and start all services
sudo gitlab-ctl reconfigure

# Step 5 — Verify everything is running
sudo gitlab-ctl status
```

Open your browser at `http://your-server-ip`. On first visit, GitLab prompts you to set the `root` admin password.

**Managing your GitLab server:**

```bash
sudo gitlab-ctl reconfigure    # apply config changes from /etc/gitlab/gitlab.rb
sudo gitlab-ctl restart        # restart all GitLab services
sudo gitlab-ctl stop           # stop GitLab completely
sudo gitlab-ctl start          # start GitLab
sudo gitlab-ctl status         # check status of every service
sudo gitlab-ctl tail           # watch all logs in real time
```

---

### GitLab Runner Setup

The GitLab Runner is the agent that executes your CI/CD pipeline jobs. Without a runner, pipelines queue but never run.

**On Ubuntu:**

```bash
# Install the runner
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt-get install gitlab-runner

# Register the runner
sudo gitlab-runner register
# It asks:
# URL: https://gitlab.com
# Token: from Project → Settings → CI/CD → Runners
# Description: my-ubuntu-runner
# Tags: linux, docker
# Executor: docker
# Default image: alpine:latest

# Start as a background service
sudo gitlab-runner start
sudo gitlab-runner status
```

**On Windows:**

```bash
# Step 1 — Create a folder
mkdir C:\DevOps\GitLab-Runner

# Step 2 — Download the runner binary for amd64
# Rename downloaded file to gitlab-runner.exe

# Step 3 — Register from Command Prompt in that folder
gitlab-runner.exe register
# Same prompts as Ubuntu above

# Step 4 — Install and start as a Windows service
gitlab-runner.exe install
gitlab-runner.exe start
```

---

## SSH Key Setup

SSH keys let you authenticate with GitLab without entering a password every time you push or pull. Set this up once and you never need credentials again.

### How SSH Authentication Works

You generate a pair of mathematically linked keys. The **private key** stays on your machine and never leaves. The **public key** goes on GitLab. When you connect, your machine proves it has the private key without ever sending it. GitLab checks against the stored public key — match means you are in.

```
Your Machine                    GitLab
────────────────                ──────────────────────
Private key (stays here)   →   Public key (stored in your account)
Proves identity without         Verifies without knowing the private key
ever sending the key
```

---

### Generating and Adding Your Key

```bash
# Step 1 — Generate a key pair (run once per machine)
ssh-keygen -t ed25519 -C "you@yourcompany.com"
# -t ed25519 = modern, secure algorithm
# -C = comment label (your email by convention)
# Press Enter to accept default save location
# Optionally set a passphrase for extra security

# Two files are created:
# ~/.ssh/id_ed25519     → PRIVATE key — never share this with anyone
# ~/.ssh/id_ed25519.pub → PUBLIC key — this goes on GitLab

# Step 2 — View and copy your public key
cat ~/.ssh/id_ed25519.pub
# Copy the entire output line
```

**Add to GitLab:**
1. Click your profile picture (top right) → **Preferences**
2. Left sidebar → **SSH Keys**
3. Paste your public key into the Key field
4. Give it a title like "Work Laptop"
5. Click **Add key**

```bash
# Step 3 — Test the connection
ssh -T git@gitlab.com
# Expected: Welcome to GitLab, @yourusername!

# Step 4 — Clone using SSH from now on
git clone git@gitlab.com:username/project-name.git
```

---

## Creating and Managing Projects

### Creating a New Project

1. Click **+** in the top navigation → **New project**
2. Choose your creation method:
   - **Blank project** — start from scratch
   - **Create from template** — use a pre-built structure (Rails, Node.js, Spring, etc.)
   - **Import project** — bring in from GitHub, Bitbucket, or another GitLab
3. Fill in project name, optional description, and visibility level
4. Optionally initialize with README, .gitignore, and License
5. Click **Create project**

**Visibility levels:**

| Level | Who Can See It |
|---|---|
| Private | Only you and invited members |
| Internal | Any logged-in user on that GitLab instance |
| Public | Anyone on the internet, no account needed |

---

### Pushing an Existing Local Project to GitLab

If you already have a project on your machine:

```bash
cd your-project/

git init
git add .
git commit -m "Initial commit"

# Connect to GitLab
git remote add origin git@gitlab.com:username/project-name.git

# Push — -u sets upstream tracking so future pushes just need "git push"
git push -u origin main
```

---

### Cloning a Project

```bash
# Clone via SSH (preferred — no password prompts)
git clone git@gitlab.com:username/project-name.git

# Clone via HTTPS (needs token or password)
git clone https://gitlab.com/username/project-name.git

cd project-name
```

---

### Adding a File

**Via Command Line:**

```bash
# Navigate into your project
cd project-name

# Create a new file
touch deployment-notes.md

# Add content
echo "# Deployment Notes" >> deployment-notes.md

# Stage, commit, push
git add deployment-notes.md
git commit -m "docs: add deployment notes file"
git push origin main
```

**Via GitLab Web UI:**
1. Go to your project on GitLab
2. Click the **+** button next to the branch selector
3. Select **New file**
4. Enter the filename and write your content
5. Write a commit message at the bottom
6. Click **Commit changes**

Both methods result in the same thing — a new file committed to your repository. The web UI is convenient for quick edits without needing your local machine.

---

## Forking a Project

A fork is your own independent copy of someone else's repository, living in your GitLab account. You can make any changes in your fork without affecting the original.

**When you need a fork:**
- Contributing to a project you do not have write access to
- Experimenting with someone else's code without risk
- Using a project as a starting point for your own work

### Fork Workflow Step by Step

```
Original project (you have no write access)
          ↓ click Fork
Your fork on GitLab (you own this — work freely)
          ↓ clone
Your local machine
          ↓ create branch, make changes, push
Your fork on GitLab
          ↓ open Merge Request back to original
Original project reviews and merges your contribution
```

**In GitLab:**
1. Open any project → click the **Fork** button (top right area)
2. Choose your namespace (your account or a group)
3. Click **Fork project**
4. Clone your fork locally:

```bash
git clone git@gitlab.com:your-username/project-name.git
cd project-name

# Add the original project as "upstream" so you can pull future updates
git remote add upstream git@gitlab.com:original-owner/project-name.git

# Verify your remotes
git remote -v
# origin    git@gitlab.com:your-username/project-name.git
# upstream  git@gitlab.com:original-owner/project-name.git
```

### Keeping Your Fork Updated

```bash
# Get the latest changes from the original project
git fetch upstream

# Merge them into your main branch
git checkout main
git merge upstream/main

# Push the updated main to your fork
git push origin main
```

Do this regularly so your fork does not fall far behind the original.

---

## Branches & Protected Branches

### Creating Branches

```bash
# Create and switch to a new branch locally
git checkout -b feat/rate-limiter
git push origin feat/rate-limiter

# Or create directly in GitLab UI:
# Repository → Branches → New branch
# Enter name and choose which branch to branch off from
```

---

### Protected Branches — The Most Important Workflow Concept

In professional teams, nobody pushes directly to `main`. All changes go through Merge Requests, which get reviewed and must pass CI before merging. **Protected branches** enforce this automatically.

```
Without protection:                  With protection:
Developer pushes broken code    →    Developer must open a Merge Request
directly to main                     CI must pass → team reviews
Production breaks immediately        Only then can it merge to main
```

**Setting up branch protection:**
1. Project → **Settings** → **Repository**
2. Expand **Protected Branches**
3. In the dropdown, select `main`
4. Set **Allowed to merge**: Maintainers
5. Set **Allowed to push and merge**: No one
6. Click **Protect**

Now nobody — including project owners — can push directly to `main`. Everyone must go through the Merge Request process.

**What you can enforce per protected branch:**
- Who can merge (role level)
- Who can push (usually nobody for main)
- Require a passing pipeline before merge
- Require a minimum number of approvals
- Prevent force pushes

---

## Rebase Operation

### What Rebase Does

Rebase is a way to integrate changes from one branch into another by replaying your commits on top of the latest version of the target branch. The result is a clean, linear history with no merge commits.

```
Before rebase:
main:           A ── B ── C
feat/analytics:     D ── E

After rebasing feat/analytics onto main:
main:           A ── B ── C
feat/analytics:            D' ── E'   ← replayed on top of C
```

Your commits `D` and `E` become `D'` and `E'` — same changes, new position in history. It looks like you branched off today rather than days ago.

---

### Step-by-Step Rebase Walkthrough

```bash
# Step 1 — You are on your feature branch with some commits
git checkout -b feat/analytics
# ... make some changes ...
git add .
git commit -m "feat: add user activity tracking"

# Step 2 — Meanwhile, main has moved forward with new commits
# Switch to main and pull latest
git checkout main
git pull origin main

# Step 3 — Someone else added a new file to main
touch reporting-config.json
git add reporting-config.json
git commit -m "chore: add reporting config"
git push origin main

# Step 4 — Go back to your feature branch
git checkout feat/analytics

# Step 5 — Rebase your branch on top of the latest main
git rebase main
# Git replays your commits on top of the latest main
# Your changes now sit cleanly after all of main's latest commits

# Step 6 — Push your rebased branch
git push origin feat/analytics
# If the branch was already pushed before, you may need:
git push origin feat/analytics --force-with-lease
# --force-with-lease is safer than --force — it checks nobody else pushed
```

---

### Merge vs Rebase

| | Merge | Rebase |
|---|---|---|
| History | Shows branches and merge commits | Linear, straight timeline |
| Commits preserved | Yes — exactly as created | Replayed — same changes, new SHAs |
| Safety on shared branches | Always safe | **Never rebase commits others have pulled** |
| Use when | Integrating a finished feature | Keeping your local branch current |

> **The golden rule of rebase:** Never rebase commits that other people have already pulled. Rebase rewrites history — if someone based work on your old commits, their copy becomes incompatible with yours.

---

## Squashing Commits

### Why Squash

During development you naturally make many small commits: "add form", "fix validation", "fix validation again", "ok actually fix", "add tests", "fix tests". Before merging, squashing combines all of these into one clean, meaningful commit.

```
Before squash:              After squash:
abc1234 fix validation  →   a1b2c3d feat: add user registration with validation
def5678 fix again
ghi9012 add tests
jkl0123 fix tests
```

The merge request history stays clean and `git log` on `main` stays readable.

---

### Step-by-Step Squash Walkthrough

```bash
# Step 1 — Check out a new branch
git checkout -b feat/user-registration

# Step 2 — Make several commits during development
touch registration-form.html
git add registration-form.html
git commit -m "add registration form"

echo "validate email" >> registration-form.html
git add registration-form.html
git commit -m "fix validation"

echo "add tests" >> registration-form.html
git add registration-form.html
git commit -m "add tests"

# Step 3 — Check how many commits to squash
git log --oneline
# abc1234 add tests
# def5678 fix validation
# ghi9012 add registration form

# Step 4 — Squash last 3 commits interactively
git rebase -i HEAD~3
```

An editor opens showing your commits:

```
pick ghi9012 add registration form
pick def5678 fix validation
pick abc1234 add tests
```

Change `pick` to `squash` (or just `s`) for the commits you want to combine:

```
pick ghi9012 add registration form
squash def5678 fix validation
squash abc1234 add tests
```

Save and close the editor. Git opens another editor for the final commit message — write the clean message you want:

```
feat: add user registration form with email validation and tests
```

Save. Done. You now have one clean commit.

```bash
# Step 5 — Push the squashed branch
git push origin feat/user-registration
# If already pushed before:
git push origin feat/user-registration --force-with-lease
```

> **Note:** You need at least 2 commits to squash. You cannot squash a single commit.

---

## Users, Groups and Permissions

### User Permission Levels

GitLab has five permission levels. Every project member is assigned exactly one role.

| Permission | Guest | Reporter | Developer | Maintainer | Owner |
|---|---|---|---|---|---|
| View project and issues | ✓ | ✓ | ✓ | ✓ | ✓ |
| Create issues and comments | ✓ | ✓ | ✓ | ✓ | ✓ |
| Pull and download code | — | ✓ | ✓ | ✓ | ✓ |
| Write code snippets | — | ✓ | ✓ | ✓ | ✓ |
| Push to branches | — | — | ✓ | ✓ | ✓ |
| Create merge requests | — | — | ✓ | ✓ | ✓ |
| Cancel and retry jobs | — | — | ✓ | ✓ | ✓ |
| Create environments | — | — | ✓ | ✓ | ✓ |
| Write wiki pages | — | — | ✓ | ✓ | ✓ |
| Add team members | — | — | — | ✓ | ✓ |
| Edit project settings | — | — | — | ✓ | ✓ |
| Push to protected branches | — | — | — | ✓ | ✓ |
| Manage runners and variables | — | — | — | ✓ | ✓ |
| Add deploy keys | — | — | — | ✓ | ✓ |
| Enable/disable branch protection | — | — | — | ✓ | ✓ |
| Delete the project | — | — | — | — | ✓ |

---

### Adding Users

1. Project → **Settings** → **Members**
2. Search for the user by name or email
3. Select their role from the dropdown
4. Optionally set an expiration date (useful for contractors)
5. Click **Invite**

You can also import all members from another project:
- Settings → Members → **Import** → select source project → **Import project members**

**Via API (for automation):**

```bash
curl --request POST \
  --header "PRIVATE-TOKEN: your_personal_access_token" \
  --data "user_id=12&access_level=30" \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/members"

# Access level numbers:
# 10 = Guest
# 20 = Reporter
# 30 = Developer
# 40 = Maintainer
# 50 = Owner
```

---

### Removing Users

1. Project → **Settings** → **Members**
2. Find the user in the **Existing members** list
3. Click the trash icon on the right
4. Confirm removal in the popup

The user immediately loses all access. Any code they pushed stays in the repository — removing a member does not delete their contributions.

---

### Creating Groups

A group lets you manage multiple projects and users together. Add someone to a group once and they get access to all projects inside it — no need to add them to each project individually.

**Creating a group:**
1. Top navigation → **+** → **New group**
2. Set group name, description, and visibility
3. Add members at the group level with their roles
4. Click **Create group**

**Group hierarchy — subgroups:**

```
aurora-tech/                    ← top-level group
├── backend/                    ← subgroup
│   ├── payments-service        ← project
│   └── user-service            ← project
└── frontend/                   ← subgroup
    ├── web-portal              ← project
    └── mobile-app              ← project
```

A member added to `aurora-tech` automatically gets access to all subgroups and projects underneath at the role level assigned. This scales cleanly to large organizations — one change propagates everywhere.

**Group-level settings you can configure:**
- Group-level CI/CD variables (available to all projects in the group)
- Group-level runners (shared across all group projects)
- Group-level webhooks
- Default branch protection rules for all projects

---

## Issue Tracker

GitLab has a full built-in issue tracker — no need for Jira or Trello for most teams. Everything stays in the same place as your code.

### Creating an Issue

1. Project → **Issues** → **New issue**
2. Fill in:
   - **Title** — clear, one-line description of the problem or request
   - **Description** — details, steps to reproduce, expected behavior
   - **Assignee** — who is responsible
   - **Labels** — categories (bug, feature, blocked, etc.)
   - **Milestone** — which sprint or release this belongs to
3. Click **Create issue**

Every issue gets a unique number (`#1`, `#2`, etc.) that you can reference from commits and merge requests.

---

### Labels

Labels categorize and filter issues. Create labels that match your team's workflow.

Common label sets:
- **Type:** `bug`, `feature`, `tech-debt`, `documentation`
- **Status:** `in-progress`, `blocked`, `needs-review`, `ready-to-merge`
- **Priority:** `critical`, `high`, `low`

**Creating labels:** Project → **Issues** → **Labels** → **New label** → pick a name and color.

Apply multiple labels to one issue. Filter the issue list by any label combination.

---

### Milestones — Organizing Work into Sprints

A milestone groups issues and merge requests into a time-boxed goal with a start and due date.

1. Project → **Issues** → **Milestones** → **New milestone**
2. Set title (e.g. "Sprint 4" or "v2.1.0 Release"), description, start date, due date
3. Click **Create milestone**
4. Assign issues to the milestone from each issue's sidebar

The milestone page shows a progress bar — what percentage of issues are closed. This gives an instant health check on your sprint without needing to count manually.

---

### Referencing Issues in Commits

```bash
git commit -m "fix: prevent crash on empty config - Closes #42"
# When this MR is merged, issue #42 closes automatically

git commit -m "feat: add dark mode toggle - Related to #88"
# "Related to" creates a link but does NOT auto-close the issue
```

Keywords that auto-close: `Closes`, `Fixes`, `Resolves` — followed by the issue number.

GitLab creates cross-links automatically — the issue shows the commit that fixed it, and the commit shows the issue it addressed. This creates a full audit trail from problem to solution.

---

### Merge Requests — The Full Team Workflow

A Merge Request (MR) is a formal proposal to merge code from one branch into another. GitHub calls these Pull Requests — same concept, different name.

The MR is where code review happens, where CI results are visible, and where the decision to merge or reject is made.

```
1.  Create a branch from main
2.  Write code, make commits on your branch
3.  Push branch to GitLab
4.  Open a Merge Request (your branch → main)
5.  GitLab CI pipeline runs automatically
6.  Team reviews the code diff, leaves comments
7.  You address feedback and push more commits
8.  All discussions resolved, CI passes, approvals given
9.  MR is merged into main
10. Deployment pipeline triggers automatically
```

**Opening a Merge Request:**

After pushing a branch, GitLab shows a yellow banner: "You pushed to branch X — create Merge Request". Click it. Or go to **Merge Requests** → **New merge request**.

Fill in:
- **Title** — what does this MR do?
- **Description** — why this change, what approach, what reviewers should know
- Use `Closes #42` to auto-close related issues on merge
- **Assignee** — who is doing the work (usually yourself)
- **Reviewers** — who should review

**What reviewers can do:**
- See the full diff — every line added (green) and removed (red)
- Click any line to leave an inline comment
- Start threads that must be resolved before merging
- Approve the MR (when approvals are required)
- See CI pipeline status right in the MR — green check or red X

**Merge options:**

| Option | What It Does | When to Use |
|---|---|---|
| Merge commit | Creates a merge commit — full branch history preserved | When you want complete history |
| Squash and merge | All commits combined into one clean commit | When branch has messy WIP commits |
| Fast-forward merge | Linear history — no merge commit | When you want the cleanest timeline |

---

### Referencing Issues in MRs

Write `Closes #42` anywhere in your MR description. When the MR is merged, issue #42 closes automatically. No manual closing needed.

```
# In MR description:
Closes #42
Fixes #15, #22
Related to #100   ← creates a link but does NOT auto-close
```

---

### Wiki Pages

Every GitLab project has a built-in Wiki for documentation that does not belong in the code repository. Architecture decisions, onboarding guides, deployment runbooks, API references — all of this fits naturally in the wiki and lives alongside the code it describes.

**Creating a wiki page:**
1. Project → **Wiki** → **New page**
2. Enter a page name (becomes the URL slug)
3. Write content in Markdown
4. Add a commit message
5. Click **Create page**

Create hierarchy using slashes in page names — `backend/api-reference` nests under a `backend/` section. The sidebar shows this structure automatically.

**Editing the wiki via Git:**

The wiki is its own separate Git repository. You can clone and edit it locally:

```bash
# Clone the wiki repo
git clone git@gitlab.com:username/project-name.wiki.git

# Edit files locally, then push
git add .
git commit -m "add deployment runbook"
git push origin main
# Changes appear immediately in the GitLab wiki UI
```

**What goes where:**

| Content Type | Location |
|---|---|
| Quick start for contributors | README in the repo |
| Architecture overview | Wiki |
| Deployment runbooks | Wiki |
| Team onboarding guide | Wiki |
| API reference | Wiki or `/docs` folder |
| Changelog | `CHANGELOG.md` in the repo |

---

## Instance Management (Self-Hosted)

### Creating a Backup

```bash
# Create a full backup — database, repositories, uploads, CI artifacts
sudo gitlab-rake gitlab:backup:create

# Backup is saved to /var/opt/gitlab/backups/
# Filename: TIMESTAMP_YYYY_MM_DD_VERSION_gitlab_backup.tar
ls -l /var/opt/gitlab/backups/

# Skip specific data if full backup is too large
sudo gitlab-rake gitlab:backup:create SKIP=uploads
sudo gitlab-rake gitlab:backup:create SKIP=db,uploads
```

**The secrets file — the most important thing to back up separately:**

The backup command does NOT include two critical files:
- `/etc/gitlab/gitlab.rb` — your configuration
- `/etc/gitlab/gitlab-secrets.json` — encryption keys

> Without the secrets file, you cannot decrypt the database after a restore. Back these up separately and store them securely. Losing the secrets file means all encrypted data — CI/CD variables, two-factor tokens, runner credentials — is permanently unreadable with no recovery path.

```bash
# Back these up separately to a secure location
sudo cp /etc/gitlab/gitlab.rb /secure-storage/
sudo cp /etc/gitlab/gitlab-secrets.json /secure-storage/
```

---

### Restoring a Backup

```bash
# Step 1 — Stop the services that use the database
sudo gitlab-ctl stop puma
sudo gitlab-ctl stop sidekiq

# Step 2 — Verify your backup file is in the backups directory
ls /var/opt/gitlab/backups/

# Step 3 — Restore using the timestamp from the backup filename
sudo gitlab-rake gitlab:backup:restore BACKUP=1715698234_2024_05_14_16.11.3

# Step 4 — Restart all GitLab services
sudo gitlab-ctl restart

# Step 5 — Verify the installation is healthy
sudo gitlab-rake gitlab:check SANITIZE=true
# SANITIZE=true removes email addresses and secrets from the check output
```

---

### Importing a Repository

You can import existing repositories from GitHub, Bitbucket, or other GitLab instances without losing history.

**From GitHub:**
1. New project → **Import project** → **GitHub**
2. Authorize GitLab to access your GitHub account
3. Select which repositories to import
4. GitLab copies everything — full commit history, branches, issues, pull requests

**From Bitbucket Cloud:**
1. New project → **Import project** → **Bitbucket Cloud**
2. Authorize access
3. Select repositories → import

**From a URL (any public Git repo):**
1. New project → **Import project** → **Repository by URL**
2. Paste the HTTPS clone URL
3. GitLab clones it and creates a new project with full history

**After importing, update your local remote:**

```bash
git remote set-url origin git@gitlab.com:username/new-project-name.git
git push origin --all    # push all branches
git push origin --tags   # push all tags
```

## CI/CD and Advanced Concepts

### What you will learn in this Part 

* What CI and CD actually mean and why exit codes are the mechanic that makes everything work
* How to write your first pipeline file and understand every part of it
* How GitLab Runners work — shared vs specific, tags, executors, registering your own
* How to use variables safely — types, scopes, secrets, and the full built-in variables table
* How to control exactly when jobs run — rules, workflow, when values, allow_failure
* How to define and track deployment environments including review apps and rollbacks
* How to pass files between jobs with artifacts and speed up pipelines with caching
* Advanced pipeline features — DAG with needs, extends, YAML anchors, include
* Scheduled pipelines and API-triggered pipelines
* Container Registry — building and pushing Docker images inside CI
* Cycle Analytics — measuring your actual delivery speed
* Common mistakes and exactly how to fix each one
* Hands-on project — a complete pipeline from scratch, end to end, holding your hand at every step

> 📌 **Remember:** Part 2 builds directly on Part 1. If you have not read Part 1 yet — SSH setup, creating projects, branches, merge requests, users, and groups — do that first. Everything here assumes that foundation.

---

## What is CI/CD - The Concept First

Before writing a single line of YAML, you need to understand what problem CI/CD actually solves. If you skip this, pipeline errors will confuse you because you will not understand what the system is trying to do.

### Without CI/CD — the painful reality

Imagine a team of five developers all working on the same codebase. Without automation, the workflow looks like this:

    Developer finishes a feature
              ↓
    Manually runs tests on their laptop — or skips them
              ↓
    Zips up the project and copies files to the server by hand
              ↓
    Discovers it broke production — config was different on the server
              ↓
    Spends three hours debugging while the site is down
              ↓
    Nobody knows exactly what changed or when

This is how teams worked before CI/CD. It was slow, error-prone, and terrifying. Every deployment was a gamble.

### With CI/CD — automation takes over

    Developer pushes code to GitLab
              ↓
    GitLab automatically runs all tests within seconds
              ↓
    If tests pass → automatically builds the application
              ↓
    If build passes → automatically deploys to a staging environment
              ↓
    Team reviews staging → one click to deploy to production
              ↓
    Deployment is consistent, logged, and reversible

The difference is not just speed. It is confidence. Every deployment goes through the exact same process every time. No surprises. No "works on my machine."

### CI vs CD — what each word means

**CI — Continuous Integration** is the practice of frequently merging code from all developers into a shared branch and automatically testing it on every push. The goal is catching problems immediately when they are small and cheap to fix, rather than discovering them days later when dozens of changes have piled up and nobody knows which one caused the issue.

**CD — Continuous Delivery** means every commit that passes CI is automatically packaged and ready to deploy with one click. A human still makes the final deployment decision.

**CD — Continuous Deployment** goes one step further — every commit that passes CI is automatically deployed to production with no human involved. Only high-confidence teams with excellent test coverage do full continuous deployment.

Most teams practice Continuous Delivery — automatic everything up to production, then a human approves the final step.

### Exit codes — the mechanic that makes everything work

This is the single most important concept for understanding why pipelines behave the way they do. Every command on Linux and macOS exits with a number when it finishes:

* **Exit code 0** means success — everything worked correctly
* **Exit code 1** (or any non-zero number) means failure — something went wrong

GitLab checks the exit code of every single command in your pipeline. If any command exits non-zero, the job immediately stops and is marked as failed. If a job fails, any jobs that depend on it do not run. This is how broken code is prevented from reaching production — the pipeline simply stops.

```bash
## This command exits 0 if all tests pass — job continues
npm test

## This command exits 1 if any test fails — job stops immediately
## The deploy job never runs — broken code never reaches production
```

This is why `set -e` matters at the top of shell scripts used in pipelines:

```bash
#!/bin/bash
set -e    ## Exit immediately if ANY command fails
set -u    ## Treat unset variables as an error — catches typos in variable names

## Without set -e, a failed mkdir or curl would be silently ignored
## The script would keep running and you would not know something went wrong
```

> 🔴 **Common Mistake:** Writing a pipeline script without `set -e` and wondering why the job shows green even though something clearly went wrong halfway through. Always add `set -e` to the top of any non-trivial bash script in your pipeline.

---

## Your First .gitlab-ci.yml

Every GitLab pipeline is defined in a single file called `.gitlab-ci.yml` placed at the root of your repository — the same level as your README. When you push code, GitLab reads this file and automatically creates and runs a pipeline. No clicking, no manual triggers needed.

### The pipeline execution model — what actually happens

Understanding this sequence is essential for debugging:

    You push a commit to GitLab
              ↓
    GitLab reads .gitlab-ci.yml from your repo
              ↓
    GitLab creates a pipeline with all the jobs defined in the file
              ↓
    A Runner picks up the first available job from the queue
              ↓
    Runner clones your repo into a completely fresh, clean environment
              ↓
    Runner executes the commands listed in "script:" one by one
              ↓
    Each command's exit code determines pass or fail
              ↓
    Results are reported back — green check or red X on the commit and MR

Two things to understand that beginners always get wrong:

First — every job starts in a completely clean environment. There is no shared state between jobs. Files you create in one job do not automatically exist in the next job. If your build job creates a `dist/` folder, your deploy job cannot see it unless you explicitly declare it as an artifact.

Second — the runner clones your entire repository fresh for every job. This means job 3 does not "know" what job 1 did. They are completely isolated.

### Core concepts

| Concept | What It Is |
|---|---|
| **Pipeline** | One complete automated run, triggered by a push or other event |
| **Stage** | A phase of the pipeline — stages run in order |
| **Job** | A task inside a stage — jobs in the same stage run in parallel |
| **Runner** | The machine that actually executes your job's commands |
| **Artifact** | A file produced by a job that gets passed to later jobs |
| **Cache** | Files saved between pipeline runs to speed things up |

### Basic pipeline structure

```yaml
## .gitlab-ci.yml — place this at the root of your repository

stages:           ## Define your stages and their order
  - build         ## Stage 1 — all build jobs run first
  - test          ## Stage 2 — all test jobs run after all build jobs pass
  - deploy        ## Stage 3 — all deploy jobs run after all test jobs pass

build-job:
  stage: build                          ## This job belongs to the build stage
  image: node:20                        ## Run this job inside a Node.js 20 container
  script:                               ## Commands to run — in order
    - echo "Starting build..."
    - npm install                       ## Install dependencies
    - npm run build                     ## Build the application
  artifacts:
    paths:
      - dist/                           ## Save the build output for later jobs

test-job:
  stage: test
  image: node:20
  script:
    - npm install
    - npm test                          ## Run the test suite

deploy-job:
  stage: deploy
  script:
    - echo "Deploying to production..."
    - ./scripts/deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"   ## Only deploy when pushing to main branch
```

Push this file to your repository and go to **CI/CD → Pipelines** in GitLab. You will see your pipeline running live.

### Complete real-world pipeline — Node.js application

This is what a production-grade pipeline looks like. Read through each section — every part is explained.

```yaml
stages:
  - install
  - quality
  - test
  - build
  - deploy

variables:
  NODE_ENV: "production"
  APP_NAME: "cloudplatform"             ## Reuse this variable throughout the pipeline

default:
  image: node:20                        ## All jobs use this Docker image unless overridden
  cache:
    key:
      files:
        - package-lock.json             ## Cache key changes when lock file changes
    paths:
      - node_modules/                   ## Cache node_modules between runs — saves minutes

## ─── Stage 1: Install ─────────────────────────────────────────────────────

install-dependencies:
  stage: install
  script:
    - npm ci                            ## ci = clean install, faster and more reliable
    - echo "Dependencies installed"

## ─── Stage 2: Quality Checks ──────────────────────────────────────────────

lint-code:
  stage: quality
  script:
    - npm run lint
    - echo "Linting passed"

type-check:
  stage: quality                        ## Runs in PARALLEL with lint-code
  script:
    - npm run type-check

## ─── Stage 3: Tests ───────────────────────────────────────────────────────

unit-tests:
  stage: test
  script:
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'  ## Regex to extract coverage % from output
  artifacts:
    reports:
      junit: test-results.xml           ## GitLab shows test results directly in the MR
    paths:
      - coverage/
    expire_in: 1 week

## ─── Stage 4: Build ───────────────────────────────────────────────────────

build-app:
  stage: build
  script:
    - npm run build
    - echo "Build complete — version $CI_COMMIT_SHORT_SHA"
  artifacts:
    paths:
      - dist/                           ## Save build output — deploy job will use this
    expire_in: 1 hour

## ─── Stage 5: Deploy ──────────────────────────────────────────────────────

deploy-staging:
  stage: deploy
  script:
    - echo "Deploying $APP_NAME to staging..."
    - ./scripts/deploy.sh staging $CI_COMMIT_SHA
  environment:
    name: staging
    url: https://staging.cloudplatform.io
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"  ## Auto-deploy on develop branch

deploy-production:
  stage: deploy
  script:
    - echo "Deploying $APP_NAME to production..."
    - ./scripts/deploy.sh production $CI_COMMIT_SHA
  environment:
    name: production
    url: https://cloudplatform.io
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  when: manual                          ## Human must click Play — never accidental
```

> 💡 **Tip:** Start with three stages and three jobs. Add complexity only when you actually need it. A working simple pipeline is worth more than a broken complex one.

---

## GitLab Runners - How Jobs Actually Run

A **runner** is the agent that picks up jobs from the pipeline queue and executes them. Without a runner, your pipeline shows "pending" forever and nothing happens. Understanding runners is essential — they are the most common source of confusion when pipelines do not behave as expected.

### Shared vs specific runners

| | Shared Runners | Specific Runners |
|---|---|---|
| Who can use them | All projects on that GitLab instance | Only the project or group you assign |
| Managed by | GitLab.com or your admin | You |
| When to use | Standard builds, most everyday work | Special hardware, private networks, specific OS |
| Cost on gitlab.com | Counted against your free CI minutes | Free — you pay for the machine |

On **gitlab.com**, shared runners are available immediately with zero setup. On **self-hosted GitLab**, you must configure your own runners — shared runners are not provided.

### Runner tags — the most misunderstood concept

Tags are labels you put on runners. You reference those labels in jobs. A job with `tags: [production]` will only run on a runner that has the `production` tag. A job with no tags will run on any available runner.

```yaml
deploy-production:
  stage: deploy
  tags:
    - production          ## Only runs on runners tagged "production"
    - linux               ## Runner must have BOTH tags to be eligible
  script:
    - ./deploy.sh
```

If no runner with the matching tags is online and available, the job sits in "pending" indefinitely. This is the number one cause of stuck pipelines. If your job is pending and not starting, check runner tags first.

> 🔴 **Common Mistake:** Creating a job with `tags: [production]` but the production runner is offline or unregistered. The job silently waits forever. Always verify your runners are active in Project → Settings → CI/CD → Runners.

### Runner executor types

The executor determines how the job environment is created. You choose this when registering the runner.

| Executor | How It Works | Best For |
|---|---|---|
| `docker` | Each job runs in a fresh Docker container | Most CI work — clean, isolated, reproducible |
| `shell` | Jobs run directly on the runner machine | Simple scripts, when Docker is unavailable |
| `docker+machine` | Spins up cloud VMs on demand per job | Large teams with variable load |
| `kubernetes` | Jobs run as Kubernetes pods | Teams already running Kubernetes |

The **docker executor is strongly recommended**. Every job starts in a completely clean container using whatever Docker image you specify. Dependencies cannot leak between jobs. You can use any public or private Docker image as your job environment.

### Registering a specific runner on Ubuntu

```bash
## Step 1 — Install the runner package
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt-get install gitlab-runner

## Step 2 — Register the runner with your GitLab project
sudo gitlab-runner register
## It asks a series of questions:
## GitLab URL: https://gitlab.com
## Registration token: from Project → Settings → CI/CD → Runners
## Description: my-ubuntu-runner
## Tags: linux, docker, build
## Executor: docker
## Default image: alpine:latest

## Step 3 — Start the runner as a background service
sudo gitlab-runner start

## Step 4 — Verify it is running
sudo gitlab-runner status
## After a moment, check Project → Settings → CI/CD → Runners
## Your runner should appear as green and active
```

### Registering a runner on Windows

```bash
## Step 1 — Create a folder
mkdir C:\DevOps\GitLab-Runner

## Step 2 — Download gitlab-runner.exe for amd64 from the GitLab runner releases page
## Rename the downloaded file to gitlab-runner.exe and place it in the folder above

## Step 3 — Open Command Prompt in that folder and register
gitlab-runner.exe register
## Same questions as Ubuntu above

## Step 4 — Install and start as a Windows service
gitlab-runner.exe install
gitlab-runner.exe start

## Step 5 — Verify
gitlab-runner.exe status
```

### Locking and protecting runners

**Lock to project** — prevents a runner from being used by other projects. Useful when a runner has project-specific tools or credentials installed. Edit runner → check "Lock to current projects."

**Protected runner** — only runs jobs triggered by protected branches or tags. This is a critical security feature. If your production runner has SSH keys or cloud credentials to your production environment, mark it as protected. Unreviewed code from feature branches will never execute on it — only code from your protected `main` branch.

### Runner management commands

```bash
sudo gitlab-runner status              ## Is the service running?
sudo gitlab-runner list                ## List all runners registered on this machine
sudo gitlab-runner register            ## Register a new runner interactively
sudo gitlab-runner unregister --name "runner-name"   ## Remove a runner
sudo gitlab-runner restart             ## Restart the service
sudo gitlab-runner run                 ## Run in foreground — useful for debugging
```

---

## CI/CD Variables - Configuration and Secrets

Variables pass configuration values and secrets into your pipeline jobs. Never hardcode passwords, API keys, SSH keys, or server addresses directly in `.gitlab-ci.yml` — they end up in your Git history and are visible to everyone who can read the repository.

### Setting variables in the GitLab UI

Project → **Settings** → **CI/CD** → expand **Variables** → **Add variable**

### Variable types and options

| Option | What It Does |
|---|---|
| **Masked** | Hides the value in all job logs — shows as `[MASKED]` even if accidentally printed |
| **Protected** | Only available in jobs running on protected branches or protected tags |
| **Expanded** | Allows the value to reference other variables using `$VARIABLE_NAME` syntax |
| **File** | GitLab writes the value to a temporary file — the variable contains the file path |

Use the **File** type for multi-line secrets like kubeconfig files, SSL certificates, and SSH private keys. The file type is much safer than trying to stuff a multi-line value into a regular variable.

### Variable scope levels

Variables can be defined at three levels. More specific levels override less specific ones:

    Instance level (GitLab admin sets these — available to all projects on the instance)
              ↓ overridden by
    Group level (available to all projects in that group and its subgroups)
              ↓ overridden by
    Project level (only available to jobs in that specific project)

This means you can define a `DATABASE_URL` at the group level for all projects to share, and then override it at the project level for projects that need a different database.

### Using variables in jobs

```yaml
deploy:
  stage: deploy
  script:
    - echo "Deploying to $DEPLOY_ENV on $SERVER_HOST"
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - scp -i $DEPLOY_KEY_FILE dist/ deploy@$SERVER_HOST:/var/www/app/
    - ssh -i $DEPLOY_KEY_FILE deploy@$SERVER_HOST "systemctl restart app"
```

`$DEPLOY_KEY_FILE` here would be a File-type variable — GitLab writes your private key to a temp file and gives you the path. Much cleaner than trying to pass a multi-line key as a string.

### Protected variables in practice

A common pattern is having two sets of credentials: staging credentials that any branch can use, and production credentials that only the `main` branch can access.

Set your staging `DEPLOY_KEY` without the Protected flag — all branches can use it to deploy to staging. Set your production `PROD_DEPLOY_KEY` with the Protected flag — only jobs running on `main` (which is a protected branch) can access it. Unreviewed code from feature branches literally cannot access your production secrets.

### CI_JOB_TOKEN — the automatic secret

Every job automatically gets a `CI_JOB_TOKEN` variable injected by GitLab. This token:

* Has read access to the current project's container registry
* Can authenticate with the GitLab API for the duration of the job
* Expires when the job finishes — no long-lived credentials needed

```yaml
build-image:
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_JOB_TOKEN $CI_REGISTRY
    ## CI_JOB_TOKEN works as the password — no stored credentials needed
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
```

### Built-in GitLab CI/CD variables

GitLab automatically injects these into every single job. You never define them — they are always there.

| Variable | What It Contains |
|---|---|
| `CI_COMMIT_SHA` | Full 40-character SHA of the commit that triggered the pipeline |
| `CI_COMMIT_SHORT_SHA` | First 8 characters of the commit SHA — useful for image tags |
| `CI_COMMIT_REF_NAME` | Branch or tag name — e.g. `main`, `develop`, `v2.1.0` |
| `CI_COMMIT_REF_SLUG` | Branch name safe for use in URLs — slashes replaced with dashes |
| `CI_COMMIT_TAG` | Tag name if triggered by a tag push — empty otherwise |
| `CI_COMMIT_MESSAGE` | The full commit message |
| `CI_PIPELINE_ID` | Unique numeric ID of the current pipeline |
| `CI_PIPELINE_SOURCE` | What triggered the pipeline: `push`, `merge_request_event`, `schedule`, `api` |
| `CI_JOB_ID` | Unique numeric ID of the current job |
| `CI_JOB_NAME` | Name of the current job as written in the YAML |
| `CI_JOB_STAGE` | Stage name of the current job |
| `CI_JOB_TOKEN` | Automatically generated token for registry and API access |
| `CI_PROJECT_ID` | Numeric ID of the project |
| `CI_PROJECT_NAME` | Name of the project |
| `CI_PROJECT_PATH` | Namespace and project — e.g. `myorg/myapp` |
| `CI_PROJECT_URL` | Full URL to the project on GitLab |
| `CI_REGISTRY` | GitLab Container Registry hostname |
| `CI_REGISTRY_IMAGE` | Registry URL for this project — e.g. `registry.gitlab.com/myorg/myapp` |
| `CI_REGISTRY_USER` | Username for registry authentication |
| `CI_REGISTRY_PASSWORD` | Password for registry authentication |
| `CI_ENVIRONMENT_NAME` | Name of the deployment environment (when using environments) |
| `CI_ENVIRONMENT_URL` | URL of the deployment environment |
| `CI_MERGE_REQUEST_ID` | ID of the merge request — only set in MR pipelines |
| `CI_MERGE_REQUEST_IID` | Internal IID of the merge request |
| `CI_MERGE_REQUEST_SOURCE_BRANCH_NAME` | The source branch of the MR |
| `CI_MERGE_REQUEST_TARGET_BRANCH_NAME` | The target branch of the MR |
| `GITLAB_USER_EMAIL` | Email of the user who triggered the pipeline |
| `GITLAB_USER_NAME` | Name of the user who triggered the pipeline |
| `GITLAB_USER_LOGIN` | Username of the user who triggered the pipeline |

> 💡 **Tip:** Use `CI_COMMIT_SHORT_SHA` to tag your Docker images. Every image gets a unique tag tied directly to the commit that built it. When something breaks in production, you can immediately tell which commit is deployed and roll back to the exact previous commit's image.

---

## CI/CD Permissions

### Who can do what in CI/CD

| Action | Guest | Reporter | Developer | Maintainer | Owner |
|---|---|---|---|---|---|
| See pipeline status | ✓ | ✓ | ✓ | ✓ | ✓ |
| Download artifacts | ✓ | ✓ | ✓ | ✓ | ✓ |
| View job logs | — | ✓ | ✓ | ✓ | ✓ |
| Retry a failed job | — | — | ✓ | ✓ | ✓ |
| Cancel a running job | — | — | ✓ | ✓ | ✓ |
| Trigger manual jobs | — | — | ✓ | ✓ | ✓ |
| Create pipeline schedules | — | — | ✓ | ✓ | ✓ |
| Manage CI/CD variables | — | — | — | ✓ | ✓ |
| Register and manage runners | — | — | — | ✓ | ✓ |
| Modify protected variable settings | — | — | — | ✓ | ✓ |

---

## Controlling When Jobs Run

This is where most of the complexity in real pipelines lives. You do not want every job running on every push. You want tests to run on every push, staging deployment on the develop branch, production deployment only on main, and only when a human approves.

### rules — the modern and preferred way

`rules` lets you define precise conditions for when a job runs. Each rule is evaluated in order — the first matching rule wins.

```yaml
deploy-production:
  stage: deploy
  script:
    - ./deploy.sh production
  rules:
    - if: $CI_COMMIT_BRANCH == "main"          ## Only on the main branch
      when: manual                             ## And only when a human clicks Play
    - when: never                              ## Skip in all other cases
```

```yaml
## Common rule patterns you will use constantly

run-on-merge-request:
  rules:
    - if: $CI_MERGE_REQUEST_ID               ## Only in MR pipelines

run-on-tag:
  rules:
    - if: $CI_COMMIT_TAG                     ## Only when a version tag is pushed

run-on-feature-branches:
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^feat\//'   ## Only on branches starting with feat/

run-on-file-change:
  rules:
    - changes:                               ## Only if these specific files changed
        - src/**/*
        - package.json
        - package-lock.json

skip-on-schedule:
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
      when: never
    - when: on_success
```

### workflow rules — preventing duplicate pipelines

Without `workflow: rules`, every push creates multiple pipelines. When you push a branch that has an open MR, GitLab creates both a branch pipeline and an MR pipeline — running all your jobs twice for the same commit. This wastes CI minutes and creates confusing duplicate results.

Add this to the very top of your `.gitlab-ci.yml`:

```yaml
workflow:
  rules:
    - if: $CI_MERGE_REQUEST_ID              ## Run pipeline for merge requests
    - if: $CI_COMMIT_BRANCH == "main"       ## Run pipeline for pushes to main
    - if: $CI_COMMIT_BRANCH == "develop"    ## Run pipeline for pushes to develop
    - if: $CI_COMMIT_TAG                    ## Run pipeline for version tags
                                            ## Everything else gets no pipeline
```

This is considered best practice for any real project. Add it to every `.gitlab-ci.yml` you create.

> 🔴 **Common Mistake:** Not adding `workflow: rules` and wondering why every MR shows double pipeline results and CI minutes are being used twice as fast as expected.

### only and except — the older syntax

You will see these in older pipelines and tutorials. They still work, but `rules` is more powerful and handles edge cases better. For new pipelines, always use `rules`.

```yaml
deploy:
  script:
    - ./deploy.sh
  only:
    - main          ## Only run when pushing to main
  except:
    - schedules     ## But not when triggered by a schedule
```

> 📌 **Remember:** You cannot use `only`/`except` and `rules` in the same job. They are mutually exclusive. Pick one approach per job.

### allow_failure — letting non-critical jobs fail

Sometimes a job failing should not block the whole pipeline. A code style check or an optional security scan should warn you but not prevent deployment.

```yaml
code-style-check:
  stage: quality
  script:
    - npm run style-check
  allow_failure: true               ## Job can fail — pipeline continues anyway
                                    ## GitLab shows a warning icon, not a red X

security-scan:
  stage: quality
  script:
    - ./run-security-scan.sh
  allow_failure:
    exit_codes: 1                   ## Only this specific exit code is allowed to fail
                                    ## Any other exit code still fails the pipeline
```

### Job when values — complete reference

| Value | When the Job Runs |
|---|---|
| `on_success` | Only if all previous stage jobs passed — this is the default |
| `on_failure` | Only if a previous job failed — useful for cleanup or alert jobs |
| `always` | Runs regardless of what previous jobs did |
| `manual` | Only when a human clicks the Play button in the GitLab UI |
| `delayed` | After a time delay — specify with `start_in: 30 minutes` |
| `never` | Never runs — used inside `rules` to explicitly skip |

```yaml
## Example using when values

notify-failure:
  stage: notify
  script:
    - ./send-alert.sh "Pipeline failed on $CI_COMMIT_REF_NAME"
  when: on_failure                  ## Only runs when something earlier failed

cleanup-resources:
  stage: cleanup
  script:
    - ./cleanup.sh
  when: always                      ## Always runs — cleans up even after failures

deploy-to-production:
  stage: deploy
  script:
    - ./deploy.sh production
  when: manual                      ## Human decision required
  environment:
    name: production
```

---

## DAG Pipelines with needs - Running Jobs in Parallel

By default, every job in stage 3 waits for every job in stage 2 to finish, which waits for every job in stage 1. This creates a bottleneck — a slow integration test blocks a fast security scan that has nothing to do with it.

The `needs` keyword lets you define direct dependencies between specific jobs, bypassing the stage ordering entirely. A job runs as soon as its listed dependencies finish — not when the entire stage finishes.

### Without needs — slow and sequential

    install (2 min)
         ↓ waits for install
    lint (1 min) AND unit-tests (5 min) run in parallel
         ↓ waits for BOTH lint AND unit-tests to finish
    build (2 min)
         ↓ waits for build
    deploy (1 min)
    Total: ~11 minutes

### With needs — parallel where possible

    install (2 min)
         ↓
    lint AND unit-tests start simultaneously
         ↓
    build starts as soon as unit-tests pass — does NOT wait for lint
         ↓
    deploy starts as soon as build finishes
    Total: ~8 minutes — build and deploy no longer blocked by lint

```yaml
stages:
  - install
  - quality
  - test
  - build
  - deploy

install-deps:
  stage: install
  script:
    - npm ci
  artifacts:
    paths:
      - node_modules/
    expire_in: 1 hour

lint:
  stage: quality
  needs: ["install-deps"]               ## Starts as soon as install-deps passes
  script:
    - npm run lint

unit-tests:
  stage: test
  needs: ["install-deps"]               ## Also starts as soon as install-deps passes
  script:
    - npm test                          ## Runs in parallel with lint
  artifacts:
    reports:
      junit: test-results.xml

build:
  stage: build
  needs: ["unit-tests"]                 ## Starts as soon as tests pass
  script:                               ## Does NOT wait for lint to finish
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 2 hours

deploy-staging:
  stage: deploy
  needs: ["build"]                      ## Starts as soon as build finishes
  script:
    - ./scripts/deploy.sh staging
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
```

> 💡 **Tip:** Use `needs` for any job where you know exactly which previous jobs it depends on. The more specific your dependency graph, the faster your pipelines run. On large projects, DAG pipelines can cut CI time by 30-50%.

---

## Artifacts and Caching

These two features are often confused because they both involve saving files. They serve completely different purposes.

### Artifacts — passing files between jobs

Jobs run in separate containers and do not share a filesystem. If your build job creates a compiled binary or a `dist/` folder, the deploy job cannot see it unless you explicitly declare it as an artifact. GitLab uploads artifacts to its storage after a job finishes and makes them available to subsequent jobs.

```yaml
build:
  stage: build
  script:
    - npm run build
    - ls dist/                          ## Verify the output exists
  artifacts:
    paths:
      - dist/                           ## Upload this folder after the job
      - coverage/                       ## Can list multiple paths
    expire_in: 1 week                   ## Auto-delete after 1 week — saves storage
    when: always                        ## Save even if the job fails
                                        ## Useful for seeing error logs from failed builds

test:
  stage: test
  script:
    - npm test -- --coverage
  artifacts:
    reports:
      junit: test-results.xml           ## GitLab reads this and shows test results in MR
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura.xml    ## Coverage percentage shown on MR diff lines

deploy:
  stage: deploy
  needs: ["build"]
  script:
    - ls dist/                          ## The dist/ folder from build is available here
    - ./deploy.sh dist/
```

### Caching — speeding up repeated work

Cache saves files from one pipeline run and restores them at the start of the next run. The most common use is caching package manager directories — `node_modules/`, pip's cache, Go's module cache — so you are not downloading hundreds of packages from the internet on every single pipeline run.

Unlike artifacts, cache is not guaranteed. If the cache is unavailable or expired, the job downloads everything fresh. Your pipeline must still work without the cache — it just runs slower.

```yaml
default:
  cache:
    key:
      files:
        - package-lock.json             ## Cache key is derived from this file's content
                                        ## When package-lock.json changes, cache is invalidated
                                        ## Fresh install happens automatically
    paths:
      - node_modules/                   ## What to save and restore

## Per-job cache override
build:
  cache:
    key: build-$CI_COMMIT_REF_SLUG     ## Different cache key per branch
    paths:
      - .build-cache/
    policy: pull                        ## Only restore — do not upload new cache
                                        ## Useful for jobs that only read, not write
```

### Artifacts vs Cache — when to use which

| | Artifacts | Cache |
|---|---|---|
| Purpose | Pass files between jobs in one pipeline | Speed up repeated installs across pipelines |
| Scope | Single pipeline run | Multiple pipeline runs over time |
| Guaranteed to be there | Yes | No — best effort |
| Uploaded to GitLab | Yes — stored in GitLab storage | Yes — stored separately |
| Best for | Build output, test reports, compiled binaries | `node_modules`, pip cache, Go modules |

---

## Environments and Deployments

Environments give you visibility into where your application is deployed and what version is running. They also give you one-click rollbacks when something goes wrong.

### Defining environments in your pipeline

```yaml
deploy-staging:
  stage: deploy
  script:
    - echo "Deploying version $CI_COMMIT_SHORT_SHA to staging"
    - ./scripts/deploy.sh staging
  environment:
    name: staging
    url: https://staging.myapp.io      ## Shown as a clickable link in the GitLab UI

deploy-production:
  stage: deploy
  script:
    - echo "Deploying version $CI_COMMIT_SHORT_SHA to production"
    - ./scripts/deploy.sh production
  environment:
    name: production
    url: https://myapp.io
  when: manual                         ## A human must click Play to deploy to production
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

Go to **Deployments → Environments** to see every environment, the version currently deployed, who deployed it, when, and the full history. Click any previous deployment and hit the rollback button to immediately re-deploy that exact version.

### Environment protection rules

You can require approval before any job deploys to a specific environment. This is the GitLab equivalent of a deployment gate — nobody deploys to production without a senior engineer explicitly clicking Approve.

Project → **Settings** → **CI/CD** → **Environments** → click the environment → configure protection rules.

What you can require:
* Minimum number of approvals before deployment runs
* Specific users or groups who are allowed to approve
* Restrict which branches can deploy to this environment

### Dynamic environments — review apps

Review apps automatically create a temporary live environment for every Merge Request. Instead of reviewers reading a diff and imagining what the feature looks like, they get a real running URL to test.

```yaml
review-app:
  stage: deploy
  script:
    - ./scripts/deploy-review.sh $CI_COMMIT_REF_SLUG
  environment:
    name: review/$CI_COMMIT_REF_SLUG            ## Unique environment per branch
    url: https://$CI_COMMIT_REF_SLUG.review.myapp.io
    on_stop: stop-review-app                    ## Which job destroys this environment
  rules:
    - if: $CI_MERGE_REQUEST_ID                  ## Only for MR pipelines

stop-review-app:
  stage: deploy
  script:
    - ./scripts/destroy-review.sh $CI_COMMIT_REF_SLUG
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop                                ## This job stops the environment
  when: manual
  rules:
    - if: $CI_MERGE_REQUEST_ID
```

When the MR is merged or closed, the reviewer clicks the stop button and the temporary environment is destroyed. No dangling resources left running.

---

## Advanced Pipeline Features

### Scheduled pipelines — running on a timer

Run pipelines automatically on a schedule without anyone pushing code. Perfect for nightly builds, weekly dependency audits, database backups, or any recurring task.

Project → **CI/CD** → **Schedules** → **New schedule**

Set a description, a cron expression, the target branch, and any variables specific to that scheduled run.

```bash
## Cron expression format: minute  hour  day-of-month  month  day-of-week

0 2 * * *        ## Every day at 2:00 AM
0 9 * * 1        ## Every Monday at 9:00 AM
0 0 1 * *        ## First day of every month at midnight
0 */6 * * *      ## Every 6 hours
*/15 * * * *     ## Every 15 minutes
```

In your pipeline, you can detect scheduled runs and behave differently:

```yaml
security-scan:
  stage: quality
  script:
    - ./run-full-security-scan.sh     ## Expensive — only run on schedule
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
```

### Pipeline triggers — starting pipelines via API

A trigger token lets an external system start a pipeline in your project via an HTTP request. This is how one project's build can kick off another project's deployment.

Create a trigger: Project → **Settings** → **CI/CD** → **Pipeline triggers** → **Add trigger**

```bash
## Trigger a pipeline on the main branch
curl -X POST \
  --form token=YOUR_TRIGGER_TOKEN \
  --form ref=main \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/trigger/pipeline"

## Trigger and pass variables into the pipeline
curl -X POST \
  --form token=YOUR_TRIGGER_TOKEN \
  --form ref=main \
  --form "variables[DEPLOY_ENV]=production" \
  --form "variables[IMAGE_TAG]=v2.1.4" \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/trigger/pipeline"
```

### extends and YAML anchors — eliminating repetition

In large pipelines, many jobs share the same `image`, `cache`, `before_script`, and `tags`. Instead of copying these into every single job, use `extends` to inherit from a template.

Jobs whose names start with `.` are template jobs — they are never executed themselves, only used as templates.

```yaml
.base-node-job:                        ## Template job — starts with dot, never runs alone
  image: node:20
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
  before_script:
    - npm ci                           ## Install deps before every job that extends this
  tags:
    - linux
    - docker

lint:
  extends: .base-node-job              ## Inherits everything from the template
  stage: quality
  script:
    - npm run lint                     ## Only need to define what is unique to this job

unit-tests:
  extends: .base-node-job              ## Same base — no repetition
  stage: test
  script:
    - npm test

build:
  extends: .base-node-job
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
```

YAML anchors work at the YAML level — useful for reusing small pieces of configuration:

```yaml
.default-tags: &default-tags           ## & defines the anchor name
  tags:
    - linux
    - docker

deploy-staging:
  <<: *default-tags                    ## << merges the anchor content into this job
  stage: deploy
  script:
    - ./deploy.sh staging

deploy-production:
  <<: *default-tags                    ## Reuse without copying
  stage: deploy
  script:
    - ./deploy.sh production
```

### include — splitting large pipeline files

As your project grows, one `.gitlab-ci.yml` file with 500 lines becomes hard to maintain. Split it into multiple files organized by concern.

```yaml
## Main .gitlab-ci.yml — just references the other files
include:
  - local: '.gitlab/ci/install.yml'        ## Another file in your repo
  - local: '.gitlab/ci/test.yml'
  - local: '.gitlab/ci/build.yml'
  - local: '.gitlab/ci/deploy.yml'
  - project: 'myorg/shared-ci-templates'   ## From another GitLab project
    ref: main
    file: '/templates/docker-build.yml'
  - template: 'Security/SAST.gitlab-ci.yml' ## Official GitLab-provided template
```

Each included file is a normal `.gitlab-ci.yml` that defines jobs and stages. GitLab merges them all together at runtime.

---

## Container Registry

GitLab includes a Docker image registry for every project. Your images live in the same place as your code. No Docker Hub account needed, no extra service to manage, and access is controlled by your existing GitLab permissions.

### Your registry URL

Every project's registry is at: `registry.gitlab.com/your-namespace/your-project`

Find it in: Project → **Packages and registries** → **Container registry**

### Building and pushing images in CI/CD

```yaml
build-docker-image:
  stage: build
  image: docker:24                      ## Use the Docker CLI image
  services:
    - docker:24-dind                    ## Docker-in-Docker — allows running docker commands
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    ## Tag with commit SHA for traceability — which exact code built this image
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .

    ## Also tag as latest for convenience
    - docker build -t $CI_REGISTRY_IMAGE:latest .

    ## Push both tags
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-with-image:
  stage: deploy
  needs: ["build-docker-image"]
  script:
    ## Pull and run the exact image built from this commit
    - docker pull $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker stop myapp || true          ## Stop current container if running
    - docker run -d --name myapp $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
```

### Pulling images from your registry locally

```bash
## Log in to your project's registry
docker login registry.gitlab.com

## Pull a specific image
docker pull registry.gitlab.com/your-namespace/your-project:latest
docker pull registry.gitlab.com/your-namespace/your-project:abc12345
```

### Registry cleanup policy

Old images accumulate and consume storage. Set up a cleanup policy to automatically remove old image tags:

Project → **Settings** → **Packages and registries** → **Cleanup policy**

Configure rules like "delete tags older than 30 days" or "keep only the last 10 tags" — GitLab runs the cleanup automatically on a schedule.

---

## Cycle Analytics - Measuring Your Delivery Speed

Cycle Analytics measures exactly how long each phase of your development process takes — from the moment an issue is created to the moment code is running in production. It turns "our deployments feel slow" into "our code review stage averages 3.2 days, which is the bottleneck."

Find it at: Project → **Analytics** → **Value stream**

### What each stage measures

| Stage | What It Measures |
|---|---|
| **Issue** | Time from issue creation to the first commit that references it |
| **Plan** | Time from that first commit to the merge request being created |
| **Code** | Time from MR creation to the MR being merged |
| **Test** | Time GitLab CI takes to run all tests |
| **Review** | Time an MR spends waiting for human review and approval |
| **Staging** | Time from merge to deployment on the staging environment |
| **Production** | Total end-to-end time — issue creation to production deployment |

### How to use this data

If **Review** is consistently high, code review is your bottleneck. Solutions: enforce smaller MRs, set SLAs for review response time, or add more reviewers.

If **Test** is high, your CI pipeline is too slow. Solutions: add caching, use parallel jobs with `needs`, or split tests into faster suites.

If **Staging** is high, your deployment process is slow or environments are flaky. Solutions: faster deployment scripts, better infrastructure, environment health checks.

This data turns process improvement from gut feeling into measurable decisions.

---

## GitLab vs GitHub Actions - Quick Comparison

| | GitLab CI/CD | GitHub Actions |
|---|---|---|
| Config file | `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| Trigger syntax | `rules:` and `workflow:` | `on:` |
| Parallel jobs | Same-stage jobs run in parallel | Matrix strategy |
| Built-in registry | Yes | Yes (GHCR) |
| Self-hosted runners | Yes | Yes |
| Environments with history | Built in | Built in |
| Review apps | Native feature | Requires custom setup |
| Free CI minutes | 400 per month | 2000 per month |
| Best for | Self-hosted, full DevOps platform | GitHub-hosted open source projects |

---

## Common Mistakes and Fixes

* **Job stuck in pending forever** — Runner tags do not match. Check Project → Settings → CI/CD → Runners. The runner you expect to pick up the job may be offline or have different tags than the job requires.

* **"Command not found" error in a job** — The Docker image you chose does not have that tool installed. Either switch to an image that includes it, or add an installation step in `before_script`.

* **Files missing in a later job** — You forgot to declare them as `artifacts`. Jobs run in separate containers — files must be explicitly uploaded and declared to be available in subsequent jobs.

* **Pipeline runs twice for every MR push** — Add `workflow: rules` to your `.gitlab-ci.yml`. Without it, GitLab creates both a branch pipeline and an MR pipeline for the same commit.

* **Secrets showing up in job logs** — Mark the CI/CD variable as Masked in Settings → CI/CD → Variables. Never pass secrets as command-line arguments — they appear in logs. Use environment variables instead.

* **Job shows green but deployment was broken** — Your script is missing `set -e`. Without it, a failed command in the middle of a script is silently ignored and the script continues. Add `set -e` to the top of every bash script used in pipelines.

* **`only` and `rules` conflict** — You cannot use both in the same job. Pick one. For new pipelines always use `rules`.

* **Cache never seems to work** — Cache keys that are too broad can serve stale content. Cache keys that change every commit are never reused. Use `key: { files: [package-lock.json] }` for dependency caches — this invalidates only when the lock file actually changes.

* **Restore fails after replacing self-hosted server** — You are missing the GitLab secrets file. You must restore `/etc/gitlab/gitlab-secrets.json` from the same backup era as the data backup. Without the matching secrets file, all encrypted data in the database is unreadable.

* **Review app environment never stops** — You defined `on_stop` but forgot the `stop` job or it has wrong `rules`. The stop job must match the same `rules` condition as the deploy job, otherwise it never appears in the pipeline.

---

## Advanced Concepts - Read After You Are Comfortable

These topics exist and are worth knowing about, but do not try to learn them before the rest of Part 2 is solid. They are here so you know they exist and can come back when you need them.

### OpenID Connect (OIDC) — keyless cloud authentication

Instead of storing long-lived cloud credentials as CI/CD variables, OIDC lets your pipeline authenticate directly with AWS, GCP, or Azure using short-lived tokens. GitLab issues a JWT token for each job, and your cloud provider verifies it.

This means no `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` stored anywhere — no credentials to rotate, no credentials to leak. The token is scoped to one job and expires when the job ends.

GitLab docs: CI/CD → OpenID Connect

### Kubernetes integration

GitLab can connect directly to a Kubernetes cluster. Once connected, you can:

* Deploy directly from pipelines using `kubectl` or Helm
* Use Kubernetes agents for GitOps-style deployments
* Create review app environments automatically in the cluster
* See pod and deployment health from within GitLab

GitLab docs: Infrastructure → Kubernetes clusters

### GitLab API automation

Everything you can do in the GitLab UI can also be done via the API. Common uses:

```bash
## List all open MRs
curl --header "PRIVATE-TOKEN: your_token" \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/merge_requests?state=opened"

## Trigger a pipeline
curl -X POST \
  --header "PRIVATE-TOKEN: your_token" \
  --form ref=main \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/pipeline"

## Create an issue
curl -X POST \
  --header "PRIVATE-TOKEN: your_token" \
  --form "title=Bug: login fails on mobile" \
  --form "labels=bug,mobile" \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/issues"
```

GitLab docs: API → REST API reference

---

## Hands-on Project - Complete Pipeline End to End

This lab builds a real project with a complete CI/CD pipeline from scratch. Every step is explained. By the end you will have a working pipeline that installs, lints, tests, builds, and deploys a Node.js application — with staging and production environments, Docker image publishing, and a manual approval gate before production.

**What you need:** A GitLab.com account, Git installed, Node.js installed, Docker installed.

---

### Step 1 — Create the project on GitLab

Go to GitLab.com → **New project** → **Blank project**

* Name: `devops-pipeline-lab`
* Visibility: Private
* Initialize with README: checked

Click **Create project**. Clone it to your machine:

```bash
git clone git@gitlab.com:your-username/devops-pipeline-lab.git
cd devops-pipeline-lab
```

---

### Step 2 — Create a simple Node.js application

```bash
## Initialize npm
npm init -y

## Install a simple web server
npm install express

## Install test and lint tools
npm install --save-dev jest eslint
```

Create `src/app.js`:

```bash
cat > src/app.js << 'APPEOF'
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.json({
    message: 'CloudPlatform API running',
    version: process.env.APP_VERSION || 'dev',
    environment: process.env.NODE_ENV || 'development'
  });
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

module.exports = app;

if (require.main === module) {
  app.listen(PORT, () => console.log('Server running on port', PORT));
}
APPEOF
```

Create `src/app.test.js`:

```bash
cat > src/app.test.js << 'TESTEOF'
const request = require('supertest');
const app = require('./app');

test('GET / returns application info', async () => {
  const response = await request(app).get('/');
  expect(response.status).toBe(200);
  expect(response.body.message).toBe('CloudPlatform API running');
});

test('GET /health returns ok status', async () => {
  const response = await request(app).get('/health');
  expect(response.status).toBe(200);
  expect(response.body.status).toBe('ok');
});
TESTEOF

npm install --save-dev supertest
```

Add test and lint scripts to `package.json`:

```bash
## Edit package.json scripts section to include:
## "test": "jest --coverage",
## "lint": "eslint src/"
```

Create `.eslintrc.json`:

```bash
cat > .eslintrc.json << 'ESLINTEOF'
{
  "env": { "node": true, "es2021": true },
  "extends": "eslint:recommended",
  "rules": { "no-console": "warn" }
}
ESLINTEOF
```

Create a `Dockerfile`:

```bash
cat > Dockerfile << 'DOCKEREOF'
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY src/ ./src/

EXPOSE 3000

CMD ["node", "src/app.js"]
DOCKEREOF
```

Create `.gitignore`:

```bash
cat > .gitignore << 'IGNEOF'
node_modules/
coverage/
.env
*.log
IGNEOF
```

Commit everything:

```bash
git add .
git commit -m "feat: add initial Node.js API application"
git push origin main
```

---

### Step 3 — Add your first pipeline

Create `.gitlab-ci.yml`:

```bash
cat > .gitlab-ci.yml << 'CIEOF'
workflow:
  rules:
    - if: $CI_MERGE_REQUEST_ID
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_TAG

stages:
  - install
  - quality
  - test
  - build
  - deploy

variables:
  APP_NAME: "cloudplatform-api"
  NODE_VERSION: "20"

default:
  image: node:20-alpine
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/

install-deps:
  stage: install
  script:
    - npm ci
    - echo "Dependencies installed successfully"

lint:
  stage: quality
  needs: ["install-deps"]
  script:
    - npm run lint
    - echo "Linting passed"

unit-tests:
  stage: test
  needs: ["install-deps"]
  script:
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'
  artifacts:
    reports:
      junit: junit.xml
    paths:
      - coverage/
    expire_in: 1 week

build-app:
  stage: build
  needs: ["unit-tests"]
  script:
    - echo "Build version $CI_COMMIT_SHORT_SHA"
    - mkdir -p dist
    - cp -r src/ dist/
    - cp package*.json dist/
    - echo "$CI_COMMIT_SHORT_SHA" > dist/VERSION
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour

deploy-staging:
  stage: deploy
  needs: ["build-app"]
  script:
    - echo "Deploying $APP_NAME version $CI_COMMIT_SHORT_SHA to staging"
    - cat dist/VERSION
  environment:
    name: staging
    url: https://staging.cloudplatform.io
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-production:
  stage: deploy
  needs: ["build-app"]
  script:
    - echo "Deploying $APP_NAME version $CI_COMMIT_SHORT_SHA to production"
    - cat dist/VERSION
  environment:
    name: production
    url: https://cloudplatform.io
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  when: manual
CIEOF
```

Commit and push:

```bash
git add .gitlab-ci.yml
git commit -m "ci: add complete pipeline with install, lint, test, build, deploy stages"
git push origin main
```

Go to **CI/CD → Pipelines** in GitLab. Watch your first pipeline run live. You should see all stages complete with green checkmarks — except deploy-production which requires a manual click.

---

### Step 4 — Add Docker image building

Add a CI/CD variable for your registry. Go to **Settings → CI/CD → Variables**:

* Key: `CI_REGISTRY_IMAGE` — Value: `registry.gitlab.com/your-username/devops-pipeline-lab`
* The registry, user, and password variables are automatically provided by GitLab

Update `.gitlab-ci.yml` — add this job after `build-app`:

```yaml
build-docker-image:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  needs: ["unit-tests"]
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker build -t $CI_REGISTRY_IMAGE:latest .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
    - echo "Image pushed to registry successfully"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

Commit and push:

```bash
git add .gitlab-ci.yml
git commit -m "ci: add Docker image build and push to GitLab registry"
git push origin main
```

After the pipeline runs, go to **Packages and registries → Container registry** — your image is there tagged with the commit SHA.

---

### Step 5 — Add a feature branch and MR workflow

Create a feature branch:

```bash
git checkout -b feat/add-version-endpoint
```

Add a new endpoint to `src/app.js`:

```bash
## Add this route to app.js before module.exports
## app.get('/version', (req, res) => {
##   res.json({ version: process.env.APP_VERSION || 'dev', commit: process.env.COMMIT_SHA });
## });
```

Add a test for it in `src/app.test.js`:

```bash
## Add this test
## test('GET /version returns version info', async () => {
##   const response = await request(app).get('/version');
##   expect(response.status).toBe(200);
##   expect(response.body).toHaveProperty('version');
## });
```

Commit and push:

```bash
git add .
git commit -m "feat: add /version endpoint returning current version and commit"
git push origin feat/add-version-endpoint
```

Go to GitLab → **Merge Requests → New merge request** → select `feat/add-version-endpoint` as source, `main` as target. Open the MR. You will see the pipeline runs automatically on the MR. Reviewers can see the test results directly in the MR without looking elsewhere.

---

### Step 6 — Add a review app

Add this to your `.gitlab-ci.yml`:

```yaml
review-app-deploy:
  stage: deploy
  needs: ["build-app"]
  script:
    - echo "Deploying review app for branch $CI_COMMIT_REF_SLUG"
    - echo "Review URL would be https://$CI_COMMIT_REF_SLUG.review.cloudplatform.io"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.cloudplatform.io
    on_stop: stop-review-app
  rules:
    - if: $CI_MERGE_REQUEST_ID

stop-review-app:
  stage: deploy
  script:
    - echo "Destroying review app for $CI_COMMIT_REF_SLUG"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  when: manual
  rules:
    - if: $CI_MERGE_REQUEST_ID
```

Commit to your feature branch and push. The MR pipeline now shows a review app environment with a URL for reviewers to test the actual running feature.

---

### Step 7 — Add a scheduled security scan

Go to **CI/CD → Schedules → New schedule**:

* Description: `Weekly Security Scan`
* Cron: `0 3 * * 1` (every Monday at 3am)
* Target branch: `main`

Add this job to `.gitlab-ci.yml`:

```yaml
security-audit:
  stage: quality
  needs: ["install-deps"]
  script:
    - npm audit --audit-level=high
    - echo "Security audit complete"
  allow_failure: true               ## Warn but do not block the pipeline
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"   ## Only on scheduled runs
```

Commit and push. Your pipeline now includes a weekly automated security check that runs separately from your normal feature pipeline.

---

### Final .gitlab-ci.yml — complete working pipeline

```yaml
workflow:
  rules:
    - if: $CI_MERGE_REQUEST_ID
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_TAG

stages:
  - install
  - quality
  - test
  - build
  - deploy

variables:
  APP_NAME: "cloudplatform-api"

default:
  image: node:20-alpine
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/

install-deps:
  stage: install
  script:
    - npm ci

lint:
  stage: quality
  needs: ["install-deps"]
  script:
    - npm run lint

security-audit:
  stage: quality
  needs: ["install-deps"]
  script:
    - npm audit --audit-level=high
  allow_failure: true
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"

unit-tests:
  stage: test
  needs: ["install-deps"]
  script:
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'
  artifacts:
    paths:
      - coverage/
    expire_in: 1 week

build-app:
  stage: build
  needs: ["unit-tests"]
  script:
    - mkdir -p dist
    - cp -r src/ dist/
    - cp package*.json dist/
    - echo "$CI_COMMIT_SHORT_SHA" > dist/VERSION
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour

build-docker-image:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  needs: ["unit-tests"]
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker build -t $CI_REGISTRY_IMAGE:latest .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"

review-app-deploy:
  stage: deploy
  needs: ["build-app"]
  script:
    - echo "Review app deployed at https://$CI_COMMIT_REF_SLUG.review.cloudplatform.io"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.cloudplatform.io
    on_stop: stop-review-app
  rules:
    - if: $CI_MERGE_REQUEST_ID

stop-review-app:
  stage: deploy
  script:
    - echo "Review app for $CI_COMMIT_REF_SLUG destroyed"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  when: manual
  rules:
    - if: $CI_MERGE_REQUEST_ID

deploy-staging:
  stage: deploy
  needs: ["build-app"]
  script:
    - echo "Deployed $APP_NAME $CI_COMMIT_SHORT_SHA to staging"
  environment:
    name: staging
    url: https://staging.cloudplatform.io
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-production:
  stage: deploy
  needs: ["build-app", "build-docker-image"]
  script:
    - echo "Deployed $APP_NAME $CI_COMMIT_SHORT_SHA to production"
  environment:
    name: production
    url: https://cloudplatform.io
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  when: manual
```

---

### What you built — recap

* **Full 5-stage pipeline** — install, quality, test, build, deploy
* **Smart caching** — `node_modules` cached by lock file — no downloading on every run
* **DAG with needs** — build starts as soon as tests pass, does not wait for linting
* **Workflow rules** — no duplicate pipelines when pushing to a branch with an open MR
* **Review apps** — automatic environment per MR, with a stop button
* **Docker image publishing** — images tagged with commit SHA, pushed to GitLab registry
* **Staging auto-deploy** — every push to develop deploys automatically
* **Production manual gate** — human must click Play before production gets touched
* **Scheduled security scan** — weekly audit on Monday mornings
* **Environment history** — full deployment log with rollback capability

This is the pattern used by real production teams. Scale it by adding your actual deploy scripts, real server addresses, and your own test commands.

---

