---
title: "Git and GitHub"
slug: "git-and-github"
tags: "GIT,VERSION-CONTROL,GITHUB,BRANCHING,PULL-REQUESTS,GIT-WORKFLOWS"
description: "Learn Git and GitHub from first commit to production workflow - branching, merging, pull requests, secrets, CI, and the advanced tools that save you when things break."
primaryKeyword: "git and github tutorial"
---

## Understanding Why Version Control Exists

### The problem before Git

It is 6 PM on a Friday. Two engineers have been editing the same config file for an hour. One of them just emailed the other a file called `config-FINAL-v2-ACTUALLY-FINAL.py`. Neither of them is sure which version is running in production right now.

Before Git, this was normal. Developers tracked changes by copying files:

    project/
    deploy-tool.sh
    deploy-tool-backup.sh
    deploy-tool-FINAL.sh
    deploy-tool-FINAL-v2.sh
    deploy-tool-FINAL-v2-working.sh

No one knows which file is current. There is no record of what changed between versions, who changed it, or why. If something breaks, the only option is manually comparing files and hoping to spot the difference.

**Version control** replaces this entirely. It records every change to your files over time as a series of snapshots called commits. Each commit stores exactly what changed, who changed it, when, and a message explaining why.

> 📌 **Remember:** This module is not about memorizing every command. Focus on the mental model - how Git thinks, how history works, how teams collaborate. Once that clicks, any command is a quick lookup away.

### 🟢 Core - what version control gives you

* A complete history of every file, going back to the first line ever written
* The ability to compare any two versions down to the exact line that changed
* The ability to travel back to any point in history with one command
* Isolated work - new changes don't touch stable code until they're ready
* Safe collaboration across an entire team without overwriting each other
* Accountability - every change has an author, a timestamp, and a reason

### 🟢 Core - centralized vs distributed

There are two fundamentally different approaches to version control, and understanding this is what makes Git's behavior make sense.

In a **centralized system** like SVN, one central server holds the entire history. Every developer connects to that server to commit, view history, or compare files. If the server goes down, the team stops.

In **Git**, every developer has a complete copy of the entire repository, including every commit ever made. Cloning a repo downloads the full project history, not just the latest files. This means you can commit, browse history, and create branches with zero network connection.

| | Centralized (SVN) | Distributed (Git) |
|:---|:---|:---|
| History lives | Only on central server | Every developer's machine |
| Works offline | No | Yes - most operations are local |
| Risk of data loss | High - one server failure | Low - every clone is a backup |

### 🟢 Core - Git vs GitHub, two different things

**Git** is version control software that runs on your local machine. It has no concept of the internet, accounts, or a web interface. It just tracks changes to files. You can use Git entirely offline.

**GitHub** is a company that built a web platform for hosting Git repositories online. GitHub adds features on top of Git - a web interface, pull requests for code review, issue tracking, and CI/CD through GitHub Actions.

Git is the database engine. GitHub is a web application built on top of it.

| | Git | GitHub |
|:---|:---|:---|
| What it is | Version control software | Cloud hosting platform |
| Internet required | No | Yes |
| Alternatives | None - Git is Git | GitLab, Bitbucket, Gitea |

> 📌 **Remember:** You need Git to use GitHub. You do not need GitHub to use Git. Git was created in 2005 by Linus Torvalds - the same person behind the Linux kernel - because the Linux project needed version control that could handle thousands of contributors.

---

## Installing and Configuring Git

### 🟢 Core - installation

```bash
## Check if Git is already installed
git --version

## Ubuntu or Debian
sudo apt update && sudo apt install git

## macOS with Homebrew
brew install git
```

### 🟢 Core - first-time setup

Every commit is permanently stamped with your name and email. This is not authentication - it is metadata identifying the author of each snapshot.

```bash
## Set your identity - use the same email as your GitHub account
git config --global user.name "Rahul Verma"
git config --global user.email "rahul@company.com"

## Set the default branch name to main
git config --global init.defaultBranch main

## Verify everything saved correctly
git config --list
```

> 💡 **Tip:** The `--global` flag applies to every repository on your machine. Run the same command without `--global` inside one specific repo folder if you need different settings there, like a separate work email.

### 🟢 Core - what the .git folder actually is

Running `git init` creates a hidden `.git` directory inside your project. This directory **is** the repository. Your source files are just working copies Git manages on top of it.

```bash
mkdir rag-service && cd rag-service
git init
```

    .git/
    HEAD         -> pointer to your current branch
    config       -> settings for this repository
    objects/     -> the database - every commit and file snapshot
    refs/heads/  -> one file per branch

> **Note:** When you commit, Git conceptually stores a full snapshot of your project, which is the right mental model for a beginner. Under the hood it is smarter than that - unchanged files are reused across commits rather than duplicated, so the `.git` folder does not balloon in size with every commit. You do not need the internals to use Git well, but it explains why Git stays fast even on huge histories.

> ⚠️ **Security:** If you delete the `.git/` folder, your project history is gone from that machine. If a teammate has cloned the repo, or it's pushed to GitHub, that copy is safe - but a local-only repo with no clone or push has no backup at all.

---

## The Working Directory, Staging Area, and Repository

### 🟢 Core - the mental model

This is the single most important concept in Git. Every project moves through three places as you work: the Working Directory, the Staging Area, and the Repository.

    Working Directory  --git add-->  Staging Area  --git commit-->  Repository
    (where you edit)                 (queued for                    (permanent
                                       next commit)                   snapshots)

Within that model, a file also has a status - untracked, modified, staged, or committed - describing where it currently sits.

```bash
## Create a new file
echo "def embed_query(text):" > retriever.py

## Git sees it but is not tracking it yet
git status
## Untracked files: retriever.py

## Stage it - move from Working Directory to Staging Area
git add retriever.py
git status
## Changes to be committed: new file: retriever.py

## Commit - permanently save the snapshot
git commit -m "feat: add embed_query stub for retriever"
```

| State | What it Means | How to Get There |
|:---|:---|:---|
| Untracked | New file Git has never seen | Create a new file |
| Modified | Tracked file has changed | Edit a tracked file |
| Staged | Change queued for the next commit | Run `git add` |
| Committed | Snapshot permanently saved | Run `git commit` |

> 📌 **Remember:** The staging area is not an unnecessary extra step - it lets you be precise. If you changed 5 files, stage 2 and commit just those as one logical unit. This produces clean, meaningful commits instead of giant "changed everything" commits.

---

## The Daily Git Workflow

### 🟢 Core - the loop every engineer repeats

```bash
## Start by getting the latest changes from the team
git pull

## Check current state
git status

## Make your changes to files...

## See exactly what changed before staging
git diff

## Stage what you want in this commit
git add src/retriever.py
git add configs/               ## entire directory
git add .                      ## everything changed

## Review what is staged before committing
git diff --staged

## Commit with a clear message
git commit -m "feat: add hybrid retrieval for RAG pipeline"

## Push so the team can see it
git push
```

### 🟢 Core - viewing history

```bash
## One line per commit - use this constantly
git log --oneline

## Visual graph of branches and merges
git log --oneline --graph --all

## Only commits that touched a specific file
git log --oneline -- src/retriever.py
```

### 🟢 Core - writing commit messages that actually help

A commit message is a permanent record future engineers - including future you - will read to understand why the code looks the way it does.

Bad: `update`, `fix`, `wip`, `final`

Good, following the **Conventional Commits** format `type: short description`:

```bash
feat: add hybrid retrieval for RAG pipeline
fix: prevent race condition in cache invalidation
chore: pin transformers to 4.44.0 for reproducibility
docs: add runbook for rotating API keys
refactor: extract chunking logic into standalone module
test: add integration tests for retriever reranking
```

| Type | When to Use |
|:---|:---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `chore` | Maintenance, deps, tooling |
| `docs` | Documentation only |
| `refactor` | Restructure with no behavior change |
| `test` | Adding or updating tests |

> 📌 **Remember:** Tools like `semantic-release` read these prefixes to automatically determine version bumps and generate changelogs. On teams using these tools, conventional commits are not optional style - they're functional.

---

## Connecting to GitHub

### 🟢 Core - SSH vs HTTPS

To push to GitHub, it needs to verify who you are. There are two common options.

**SSH** authenticates automatically once set up - no password or token prompts after the initial setup. **HTTPS** with a credential manager or personal access token is also a fully legitimate, widely used option, especially on machines where generating and managing SSH keys is inconvenient (some managed CI runners, for example). Neither is objectively required; SSH is simply the more common default for individual developer machines.

```bash
## Generate an SSH key pair
ssh-keygen -t ed25519 -C "rahul@company.com"

## View your public key - copy this whole line
cat ~/.ssh/id_ed25519.pub

## Test the connection
ssh -T git@github.com

## Clone using the SSH URL format
git clone git@github.com:my-team/rag-service.git
```

Add the public key at GitHub -> Settings -> SSH and GPG keys -> New SSH key.

> 📌 **Remember:** `id_ed25519` is your private key - it never leaves your machine. `id_ed25519.pub` is your public key - that's what you share. If the private key ever leaks, regenerate immediately and remove the old public key from GitHub.

### 🟢 Core - remotes, fetch, and pull

A **remote** is a version of your repository living elsewhere, usually GitHub. Cloning automatically creates a remote called `origin`.

```bash
## See configured remotes
git remote -v

## Push commits on main to origin
git push origin main

## First push of a new branch
git push -u origin feat/hybrid-retrieval
```

```bash
## Fetch - downloads changes but applies nothing locally
git fetch

## See what came in that you don't have yet
git log HEAD..origin/main --oneline

## Pull - fetch + merge in one step
git pull
```

> 💡 **Tip:** In a team, `git fetch` first, inspect with `git log origin/main --oneline`, then merge once you know what's coming in. `git pull` is convenient but can drop you straight into a merge conflict you weren't ready for.

---

## Branches and Parallel Work

### 🟢 Core - how branches work

A **branch** is an independent line of development. In many professional teams, `main` is protected and kept stable and deployable. Changes normally enter through short-lived branches and pull requests rather than direct commits.

    main:                A -- B -- C ------------------ G
                                    \                   /
    feat/hybrid-retrieval:           D -- E -- F ------
                                                (merged at G)

```bash
## Create a new branch and switch to it
git switch -c feat/hybrid-retrieval

## See all local branches
git branch

## Switch to an existing branch
git switch main

## Merge your feature branch into main
git switch main
git merge feat/hybrid-retrieval

## Delete the branch after merging
git branch -d feat/hybrid-retrieval
```

| Command | What it Does |
|:---|:---|
| `git switch -c name` | Create and switch to a new branch |
| `git switch name` | Switch to an existing branch |
| `git branch` | List all local branches |
| `git branch -d name` | Delete a merged branch |

Naming that tells the team what's happening:

```bash
feat/rag-hybrid-retrieval
fix/embedding-dimension-mismatch
chore/pin-torch-version
```

> 🔴 **Common Mistake:** Committing directly to `main`. Common professional practice: on teams with protected branches, changes normally go through a short-lived branch and a pull request rather than direct commits to `main`, since that's what makes reviews and CI checks actually happen before code lands.

### 🟢 Core - resolving merge conflicts

Conflicts happen when two people changed the same lines in the same file and Git can't automatically decide which version is correct. This is normal on every team.

```bash
git switch main
git merge feat/reranker
## CONFLICT (content): Merge conflict in src/retriever_config.py
```

Git marks the conflict inside the file:

```python
<<<<<<< HEAD
TOP_K = 5
=======
TOP_K = 10
>>>>>>> feat/reranker
```

Everything between `<<<<<<< HEAD` and `=======` is your version. Everything between `=======` and `>>>>>>>` is the incoming version. Decide the correct final code, delete the markers, and commit:

```python
TOP_K = 10
```

```bash
git add src/retriever_config.py
git commit -m "merge: resolve conflict in retriever top_k config"
```

> 🔴 **Common Mistake:** Forgetting to delete the conflict markers before staging. They are not valid code - if they stay, the file breaks. Always search for `<<<<<<<` before running `git add`.

> 💡 **Tip:** If a conflict gets too messy, `git merge --abort` cancels the entire merge and returns your branch to exactly how it was before you started.

---

## Undoing Things in Git

### 🟢 Core - undo at every stage

```bash
## Before staging - discard working directory changes
git restore src/retriever.py
## Discards unstaged changes to the file. Be careful: those changes
## cannot normally be recovered afterward.

## After staging - unstage without losing changes
git restore --staged src/retriever.py

## Fix the very last commit's message before pushing
git commit --amend -m "feat: add hybrid retrieval with correct top_k"
```

> ⚠️ **Security:** `--amend` rewrites the commit and its hash. Only do this before pushing - never amend a commit others have already pulled.

```bash
## --soft: undo the commit, keep changes staged
git reset --soft HEAD~1

## --hard: undo the commit, discard changes completely
git reset --hard HEAD~1
```

### 🟢 Core - stash, save unfinished work temporarily

```bash
## Save all changes and clean the working directory
git stash push -m "hybrid retrieval - keyword part done, rerank half done"

## Come back later and restore
git stash pop

## See all stashes
git stash list
```

> **Note:** `git stash push -m "message"` is the modern form of `git stash save "message"` - both work, but `push` is the one to reach for going forward since `save` is considered a legacy alias.

> 💡 **Tip:** Always name your stashes with `git stash save "description"`. Five unnamed stashes are five mysteries.

### 🟢 Core - reset vs revert

If a commit is already pushed and needs undoing, never use `git reset` - that rewrites history and breaks anyone who already pulled it. Use `git revert` instead, which creates a new commit that undoes the change:

```bash
git revert a3f9c12
git push
```

| Command | What it Does | Safe After Push? |
|:---|:---|:---|
| `git restore file` | Discard working directory changes | Yes - but unrecoverable |
| `git restore --staged file` | Unstage without losing changes | Yes |
| `git reset --hard HEAD~1` | Undo commit, discard changes | Only before pushing |
| `git stash save "desc"` | Shelve unfinished work | Yes |
| `git revert <hash>` | Undo via new commit | Yes - generally safer |

> 🔴 **Common Mistake:** Using `git reset --hard` on pushed branches. Once others have pulled your commits, resetting rewrites history they already have, and the team ends up diverged. `git revert` is generally the safer choice for undoing commits on shared branches because it preserves existing history instead of rewriting it.

---

## The .gitignore File

### 🟢 Core - what to ignore and why

`.gitignore` tells Git which files to never track. Without it, dependency folders, environment files, and generated artifacts show up in `git status` constantly, and it becomes easy to accidentally commit something like a `.env` file with real API keys inside it.

```bash
## Dependencies
node_modules/
.venv/
__pycache__/
*.pyc

## Secrets - CRITICAL
.env
.env.local
*.pem
*.key
credentials.json

## AI-specific artifacts - do not version large binaries in Git
*.gguf
*.safetensors
*.ckpt
embeddings_cache/
chroma_db/
*.faiss

## Build output and logs
dist/
*.log

## OS and editor junk
.DS_Store
.vscode/
```

> ⚠️ **Security:** If you commit a secret even once, rotate that credential immediately. Deleting the file in a new commit does not remove it from history - anyone can run `git show <old-commit>` and read it. `.gitignore` is your first line of defense, but only if it exists before the accidental commit.

> 💡 **Tip:** `gitignore.io` generates a full template for your exact stack - type "Python, Node, macOS, VSCode" and it builds the file for you.

---

## GitHub - Collaboration Platform

### 🟢 Core - what GitHub adds on top of Git

GitHub hosts your Git repository on the internet and adds collaboration features on top of it.

| Feature | What it Does |
|:---|:---|
| Repositories | Host code with full Git history |
| Pull Requests | Propose changes, request review, discuss before merging |
| Code Review | Comment on specific lines, approve or request changes |
| Branch Protection | Require reviews and checks before any merge |
| GitHub Actions | Built-in CI - runs on every push and PR |
| Secrets | Encrypted credential storage for workflows |

### 🟢 Core - pull requests, the professional review flow

A **pull request (PR)** is how professional teams move code from a feature branch into `main`. It's not just a merge - it's a conversation with a diff attached.

    1. Create a feature branch
    2. Write code, make commits
    3. Push the branch to GitHub
    4. Open a PR describing what changed and why
    5. Teammates review the diff and comment
    6. Push new commits addressing feedback
    7. CI runs on every new commit
    8. Reviewer approves
    9. PR is merged into main, branch deleted

```bash
## Authenticate the CLI
gh auth login

## Create a PR from your current branch
gh pr create \
  --title "feat: add hybrid retrieval for RAG pipeline" \
  --body "Adds BM25 + semantic search. Closes #42"

## Merge - squash commits and delete the branch
gh pr merge --squash --delete-branch
```

| Strategy | Result | Best When |
|:---|:---|:---|
| Merge commit | Full history preserved | You want the complete development trail |
| Squash and merge | One clean commit on main | PR has messy WIP commits |
| Rebase and merge | Linear history, no merge commit | You want a clean straight-line log |

> 📌 **Remember:** Pick one strategy and stick to it across the team. The right choice varies by organization - squash merge is popular for keeping `main` to one clean commit per feature, but plenty of teams prefer merge commits or rebase merges instead.

### 🔵 DevOps Focus - branch protection rules

Branch protection enforces requirements before anyone can merge - even the repo owner can't bypass them once set.

Set up at **Repository -> Settings -> Branches -> Add rule -> `main`**:

* Require pull request reviews before merging
* Require status checks (CI) to pass
* Restrict who can push directly
* Do not allow force pushes

> 📌 **Remember:** Once these rules are in place, `main` becomes a branch the whole team can trust - every commit on it was reviewed and passed CI. This is what lets teams deploy continuously with confidence.

### 🟢 Core - secrets in GitHub Actions

Credentials must never be hardcoded in workflow files or anywhere in the repository. GitHub Actions secrets are stored encrypted and injected at runtime, masked as `***` in any log output.

**Add secrets:** Repository -> Settings -> Secrets and variables -> Actions -> New repository secret

```yaml
steps:
  - name: Call the model provider
    env:
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
    run: python run_eval.py
```

> ⚠️ **Security:** After saving a secret, you cannot view the value again, even as admin. Never log it, never echo it, never pass it as a command-line argument where it could appear in process lists.

### 🔵 DevOps Focus - removing an accidentally committed secret

Deleting a secret in a new commit does not remove it from history. The correct response, in order: rotate the secret immediately, remove it from history, force push the cleaned history, and have every teammate re-clone.

```bash
pip install git-filter-repo

## Remove a specific file from the entire history
git filter-repo --path .env --invert-paths

git push origin --force --all
```

> 🔴 **Common Mistake:** Using `git rm --cached .env && git commit` to fix a committed secret. That only removes it going forward - every historical commit still contains it in full. `git filter-repo` is the tool that actually rewrites history.

---

## GitHub Actions - Continuous Integration

### 🟢 Core - what CI actually does for you

Once a workflow file exists, every push and every PR automatically spins up a fresh virtual machine, installs dependencies, runs your tests, and posts a green check or red X directly on the PR. Reviewers know whether the code works before reading a single line.

```yaml
## .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - run: pip install -r requirements.txt

      - run: pytest tests/
```

> **Note:** `on` defines what triggers the workflow. `runs-on` is the VM type. `uses` pulls a pre-built action from the marketplace. `run` executes a shell command directly.

For an AI project specifically, the same pattern extends naturally to checking the things that actually break in production - not just unit tests, but whether a prompt change silently degrades output quality:

```yaml
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      ## Runs a small golden-dataset check against the current prompt/config
      - run: python scripts/run_prompt_eval.py --dataset tests/golden_qa.json
```

> 💡 **Tip:** This module teaches only what you need to read and trust a CI result on a PR. A dedicated CI/CD module covers writing production-grade pipelines in depth - deployment gates, multi-stage builds, registries, and rollout strategies.

### 🔵 DevOps Focus - Dependabot

**Dependabot** monitors your dependency files and opens PRs automatically when a package has a new version or a known vulnerability.

```yaml
## .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
```

> 💡 **Tip:** Review Dependabot PRs weekly instead of letting them pile up. Teams that ignore them end up hundreds behind with dependencies years out of date.

---

## Advanced Git

### 🟣 Advanced - merge vs rebase

**Merging** creates a merge commit tying two histories together - the record shows exactly what happened. **Rebasing** replays your commits on top of the latest main, producing a completely linear history with no merge commit.

```bash
git switch feat/hybrid-retrieval
git rebase main

## If conflicts appear, resolve then:
git add src/retriever.py
git rebase --continue
```

> ⚠️ **Security:** Never rebase commits that other people have already pulled. Rebasing changes commit hashes - if someone has your original commits and you rebase them, their local copies become orphaned. Only rebase your own local, unpushed commits.

### 🟣 Advanced - interactive rebase, cleaning up before a PR

```bash
git rebase -i HEAD~3
```

Change `pick` to `squash` on the commits you want combined into the one above, save, and write one clean final message. This turns "wip / fix / actually fix" into a single readable commit before a reviewer ever sees it.

| Action | What it Does |
|:---|:---|
| `pick` | Keep the commit as is |
| `squash` | Combine with the commit above |
| `reword` | Keep the commit, edit the message |
| `drop` | Delete this commit entirely |

### 🟣 Advanced - reflog, recovering what you think is lost

`git reflog` logs every position your HEAD has ever been at, including ones no longer visible in normal history. Even after `git reset --hard`, the commits are still in Git's object database.

```bash
git reflog
## d4e5f67 HEAD@{3}: commit: feat: add hybrid retrieval

## Recreate a branch from a hash found in reflog
git switch -c recovery/lost-work d4e5f67
```

> 📌 **Remember:** The reflog is local only - it's never pushed to GitHub and entries expire after 90 days. Use it immediately when you think work is lost. Panicking after `git reset --hard` is usually unnecessary - check reflog before concluding anything is gone.

### 🟣 Advanced - bisect, finding the breaking commit

`git bisect` uses binary search to find exactly which commit introduced a bug. Instead of manually checking dozens of commits, you answer "good" or "bad" a handful of times and Git finds the culprit.

```bash
git bisect start
git bisect bad
git bisect good v2.1.0

## Git checks out a midpoint - test, then mark it
git bisect good
git bisect bad
## After a few rounds, Git announces the first bad commit

git bisect reset
```

> 💡 **Tip:** `git bisect run pytest tests/test_retriever.py` automates the whole process against a script that exits 0 for good and non-zero for bad - turning a long debugging session into a couple of minutes.

### 🔵 DevOps Focus - git worktree

`git worktree` gives you a second working directory linked to the same `.git` database - useful when you're mid-feature and an urgent fix needs a completely separate, isolated checkout without stashing everything.

```bash
git worktree add ../hotfix-login hotfix/critical-bug
cd ../hotfix-login
## fix, commit, push - fully isolated from your other in-progress branch

git worktree remove ../hotfix-login
```

### 🔵 DevOps Focus - GPG commit signing

Commit authorship is self-reported by default - anyone can set `git config user.email` to someone else's address. **GPG signing** closes this gap with a cryptographic signature GitHub verifies and marks "Verified."

```bash
gpg --full-generate-key
gpg --list-secret-keys --keyid-format=long

git config --global user.signingkey <KEY_ID>
git config --global commit.gpgsign true
```

> 📌 **Remember:** Branch protection rules can require signed commits before merging. On high-security repositories - infrastructure configs, secrets management, deployment scripts - this is often mandatory.

### 🔵 DevOps Focus - branching strategies at scale

**Trunk-based development** is the modern default: short-lived branches (hours to two days), merged directly to `main`, usually with automatic deployment. **GitFlow** uses multiple long-running branches (`main`, `develop`, `release/`, `hotfix/`) for teams shipping scheduled, versioned releases.

| | GitFlow | Trunk-Based |
|:---|:---|:---|
| Branch lifespan | Days to weeks | Hours to two days |
| Best for | Versioned APIs, enterprise | SaaS, web apps, microservices |

---

## Versioning What Git Was Never Built For

### 🟢 Core - the boundary every engineer needs to know

Git versions code, configuration, and small text files extremely well. It is a poor fit for large binary files - model weights, embedding indexes, big datasets - because every version of a large binary bloats the repository permanently, and diffing binaries provides no useful information.

> 📌 **Engineering Decision:** Version code, prompts, and configuration in Git. Version model artifacts, datasets, and experiment metadata in a purpose-built system alongside Git, not inside it - tools built for that job (model registries, dataset versioning tools, experiment trackers) handle large-file storage and lineage in ways Git's object model isn't designed for. Naming a specific tool here dates quickly since this space changes fast; the durable point is the boundary itself, not which product currently owns it.

* Git LFS (Large File Storage) is the built-in way to keep large files versioned alongside Git without bloating the core repository - worth knowing exists, not required to master here
* A model checkpoint, a fine-tuned adapter, or a FAISS index does not belong committed directly into Git history
* Config files, prompt templates, and small evaluation datasets (a few hundred KB of JSON) are exactly what Git is good at, and should be versioned normally

> 📌 **Remember:** Prompts are code. If a prompt affects application behavior, keep it in version control just like source code. That gives you a history of what changed and when, and makes it possible to reproduce or roll back a specific behavior later.

---

## Hands-on Lab

> 📌 **Remember:** Work through every step in order. This covers the complete daily workflow used on real teams every working day.

1. Create a new repository on GitHub named `git-lab-project`, with a README, and clone it locally.

```bash
git clone git@github.com:your-username/git-lab-project.git
cd git-lab-project
```

2. Create a feature branch and a small Python module.

```bash
git switch -c feat/config-loader

echo "def load_config(path):" > config_loader.py
echo "    ## Reads a JSON config file and returns it as a dict" >> config_loader.py
echo "    import json" >> config_loader.py
echo "    with open(path) as f:" >> config_loader.py
echo "        return json.load(f)" >> config_loader.py
```

3. Stage and commit with a proper conventional-commit message.

```bash
git status
git add config_loader.py
git commit -m "feat: add JSON config loader"
```

4. Add a `.gitignore` covering secrets and Python artifacts, and commit it separately.

```bash
echo ".env" > .gitignore
echo "__pycache__/" >> .gitignore
git add .gitignore
git commit -m "chore: add gitignore for env and cache files"
```

5. Push the branch and open a pull request.

```bash
git push -u origin feat/config-loader
gh pr create --title "feat: add JSON config loader" --body "Adds a small helper to load JSON configs."
```

6. Merge the PR, then pull `main` locally to confirm the merge landed.

```bash
gh pr merge --squash --delete-branch
git switch main
git pull
git log --oneline
```

7. Simulate an interruption: make an unfinished edit, stash it, confirm the working directory is clean, then restore it.

```bash
echo "## TODO: add validation" >> config_loader.py
git stash save "config loader - validation not done yet"
git status
git stash pop
```

Expected result: a clean `git log --oneline` on `main` showing your squashed feature commit, a working `.gitignore`, and a stash workflow you can repeat any time you're interrupted mid-task.

---

## Quick Reference

| Command | What it Does |
|:---|:---|
| `git status` | Show current state of tracked/untracked files |
| `git add <file>` | Stage changes for the next commit |
| `git commit -m "msg"` | Save a snapshot with a message |
| `git switch -c <name>` | Create and switch to a new branch |
| `git push -u origin <branch>` | Push a new branch and track it |
| `git pull` | Fetch and merge remote changes |
| `git revert <hash>` | Safely undo a pushed commit |
| `git stash save "desc"` | Shelve unfinished work |
| `gh pr create` | Open a pull request from the CLI |

## Common Mistakes

Committing directly to `main` on a team that expects protected branches bypasses the review and CI checks that exist to catch problems before they ship - on teams with branch protection, the common professional pattern is a short-lived branch and a pull request, even for a one-line change. Using `git reset --hard` on a branch that's already been pushed rewrites history other people have already pulled from, leaving the team diverged - `git revert` is the safe equivalent that works on anything already shared. Leaving conflict markers like `<<<<<<<` in a file after resolving a merge produces code that doesn't run - always search the file for those markers before staging. Assuming `git rm --cached .env` removes a secret from history is a mistake that costs real credentials - the file is still readable in every earlier commit, and only rotating the secret plus rewriting history with `git filter-repo` actually fixes it. Writing vague commit messages like `fix` or `update` saves a few seconds now and costs much more later, when nobody - including the author - can tell what actually changed without opening the diff. Committing large binaries like model weights or vector indexes directly into Git bloats the repository permanently, since Git keeps every version forever and can't meaningfully diff a binary file.

