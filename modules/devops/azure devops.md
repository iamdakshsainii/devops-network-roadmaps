---
title: "Azure DevOps"
slug: "azure-devops-ci-cd-pipelines"
tags: "AZURE-DEVOPS, CI-CD, PIPELINES, BOARDS, ARTIFACTS, DEVOPS-TOOLS"
description: "From understanding what CI/CD is to building real pipelines on Azure DevOps - everything a DevOps engineer needs to know, in the right order."
primaryKeyword: "azure devops"
---

## What is Azure DevOps

Azure DevOps is a cloud-based platform from Microsoft that provides a complete set of tools to practice DevOps. It covers every stage of the software delivery lifecycle — planning, coding, building, testing, releasing, and monitoring — all in one place.

Think of it as a single platform that replaces the need to stitch together separate tools. Instead of Jira for planning + GitHub for code + Jenkins for CI/CD + Nexus for packages — Azure DevOps gives you all of that under one roof, all connected.

> 💡 **Tip:** Azure DevOps was previously called **Visual Studio Team Services (VSTS)** before being rebranded in 2018. If you see VSTS mentioned anywhere, it is the same platform.

### Azure DevOps vs Other DevOps Tools

| Feature | Azure DevOps | GitHub Actions | Jenkins |
|---|---|---|---|
| Project management | Azure Boards (built-in) | GitHub Projects | External (Jira etc.) |
| Version control | Azure Repos | GitHub | External (GitHub etc.) |
| CI/CD | Azure Pipelines | GitHub Actions | Jenkins itself |
| Package management | Azure Artifacts | GitHub Packages | External (Nexus etc.) |
| Best for | Enterprise, Microsoft ecosystem | Open source, GitHub-first teams | Custom, self-hosted setups |
| Setup effort | Low (all-in-one) | Low | High (configure everything) |

### Who Uses Azure DevOps

Azure DevOps is used by developers, DevOps engineers, QA engineers, and project managers. It works for a team of 2 and for enterprise teams of thousands. It is platform-agnostic — your code can be in any language, deployed to any cloud (Azure, AWS, GCP), and running on any OS.

---

## The Five Core Services of Azure DevOps

Azure DevOps is made up of five services. You can use all of them together or pick only what you need — they work independently but are more powerful when connected.

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1779357450/uploads/uekbjse66ltywsg9npys.png)


    Real flow — how they connect:
    Plan work in Boards → Write code in Repos → Build and test in Pipelines
    → Store packages in Artifacts → Track test results in Test Plans

### Azure Boards

Azure Boards is the project management layer. Before any code is written, work is planned, sized, and assigned here. It supports Scrum, Kanban, and CMMI agile methodologies.

Key features:
* **Work items** — track tasks, bugs, user stories, and epics
* **Kanban boards** — visualize work flowing through stages
* **Sprint planning** — time-box your work into iterations (usually 2 weeks)
* **Backlogs** — maintain and prioritize everything your team needs to do
* **Dashboards** — see project health at a glance with charts and metrics

### Azure Repos

Azure Repos provides cloud-hosted version control using Git. It stores your source code, tracks every change ever made, and enables team collaboration through branching and pull requests.

Key features:
* Unlimited private and public Git repositories
* Pull requests with inline code review and comments
* Branch policies to protect your main branch from bad merges
* Full Git history — see who changed what and when

### Azure Pipelines

Azure Pipelines is the CI/CD engine — the most important service for a DevOps engineer. It automatically builds your code, runs tests, and deploys your application whenever changes are pushed.

Key features:
* Works with any language — Python, Node.js, Java, .NET, Go, Ruby, and more
* Works with any cloud — Azure, AWS, GCP, or on-premises
* Supports containers, Kubernetes, and serverless
* YAML-based pipeline definition — your pipeline is code, version-controlled like your app
* Free tier includes 1,800 minutes per month (public projects get unlimited free minutes)

### Azure Test Plans

Azure Test Plans provides tools for managing and running tests — both automated and manual. QA engineers define test cases, execute them, and track results all in one place.

Key features:
* **Manual test cases** — define step-by-step test scripts for QA engineers to follow
* **Exploratory testing** — unscripted, session-based testing with a browser extension
* **Test execution tracking** — record pass/fail for every test run
* **Pipeline integration** — automated test results from pipelines appear alongside manual results
* **Defect tracking** — failed tests automatically link to Azure Boards bugs

This is where the whole team gets a single view of quality — not split across spreadsheets, emails, and separate dashboards.

### Azure Artifacts

Azure Artifacts is a private package registry. Teams use it to host and share internal packages — npm libraries, NuGet packages, Python packages, and Maven artifacts.

Key features:
* Supports npm, NuGet, PyPI, Maven, and Cargo package formats
* Private and public package feeds (you control who can install what)
* Integrated with Azure Pipelines — publish packages automatically after a build
* **Upstream sources** — proxy and cache public registries (npm, PyPI) so builds never depend on the internet being up

---

## Setting Up Azure DevOps

### Creating Your Account

Go to [dev.azure.com](https://dev.azure.com) and sign in with a Microsoft account. The free tier includes:

* 5 users with full access at no cost
* Unlimited private Git repositories
* 1,800 pipeline minutes per month for private projects
* Public projects get unlimited pipeline minutes free

### Creating an Organization

An **organization** is the top-level container. Everything — your projects, teams, billing, and settings — lives inside it.

* Choose a unique name — this becomes your URL: `dev.azure.com/your-org-name`
* Select the region closest to your team for lowest latency
* One organization can hold up to 1,000 projects

### Creating Your First Project

Inside your organization, click **New Project** and fill in:

| Field | What to Choose |
|---|---|
| Project name | Short, descriptive name (e.g., `my-web-app`) |
| Visibility | Private for most teams; Public for open source |
| Version control | **Git** — always choose this unless told otherwise |
| Work item process | **Agile** or **Scrum** for most teams; Basic if just starting out |

> 💡 **Tip:** TFVC (Team Foundation Version Control) is the legacy Microsoft option — almost nobody uses it today. Always pick Git.

---

## Azure Repos - Version Control

### Setting Up Your Repository

After creating a project, go to **Repos** in the left sidebar. A Git repository is already created for you.

**Clone to your local machine:**

```bash
git clone https://dev.azure.com/your-org/your-project/_git/your-repo
cd your-repo
```

**Push existing local code:**

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://dev.azure.com/your-org/your-project/_git/your-repo
git push -u origin main
```

### Branching Strategy

A good branching strategy keeps `main` always stable and deployable while the team works on features in parallel.

    main  ──────────────────────────────────────────►  (always deployable)
              |                          |
              | feature/login-page       | hotfix/fix-payment-bug
              |──────────────────►       |─────────►
              |   (develop here)         | (emergency fix — goes straight to main)

**Branch naming conventions:**

| Branch Type | Purpose | Naming Pattern |
|---|---|---|
| `main` | Production-ready code, always stable | `main` |
| Feature | New feature development | `feature/user-authentication` |
| Bugfix | Fix a non-critical bug | `bugfix/login-error` |
| Hotfix | Emergency production fix | `hotfix/payment-crash` |
| Release | Prepare and stabilize a release | `release/v2.1.0` |

> 🔴 **Common Mistake:** Committing directly to `main`. Always create a branch, do your work there, and merge through a pull request. Direct commits to `main` bypass all reviews and automated checks.

**Working with branches:**

```bash
## Create and switch to a new feature branch
git checkout -b feature/user-dashboard

## Work, then commit
git add .
git commit -m "Add user dashboard component"

## Push the branch to Azure Repos
git push origin feature/user-dashboard

## After PR is merged, clean up locally
git checkout main
git branch -d feature/user-dashboard
```

### Pull Requests

A **pull request (PR)** is how code gets reviewed and merged into `main`. It is not just a merge button — it is the quality gate between your work and production.

**Creating a pull request:**
* Go to **Repos → Pull Requests → New Pull Request**
* Select source branch (e.g., `feature/user-dashboard`) and target (`main`)
* Add a clear title and description — explain what changed and why
* Assign at least one reviewer from your team
* Link the related work item (type `#42` to link work item 42)

**Branch policies — protect your main branch:**

Branch policies prevent anyone from pushing directly to `main`. Set them up under **Project Settings → Repos → Branches → Branch Policies on main**.

| Policy | What It Enforces |
|---|---|
| Minimum reviewers | At least 1 (or 2) approvals required before merging |
| Build validation | Pipeline must pass before merge is allowed |
| Comment resolution | Every review comment must be resolved |
| Work item linking | PR must be linked to a work item |

> ⚠️ **Security:** Branch policies are one of the most important protections you can set up. Without them, anyone on the team can push broken code directly to main and break production.

### Commit Message Best Practice

Clear commit messages let your team understand what changed and why — without reading the code.

```bash
## Format: type(scope): short description

git commit -m "feat(auth): add JWT token validation"
git commit -m "fix(dashboard): resolve chart rendering on mobile"
git commit -m "docs(readme): update installation instructions"
git commit -m "refactor(api): simplify error handling logic"
git commit -m "test(auth): add unit tests for login flow"
git commit -m "chore(deps): upgrade express to v4.18"

## Common types:
## feat     — new feature
## fix      — bug fix
## docs     — documentation only
## refactor — code improvement without adding features
## test     — adding or updating tests
## chore    — tooling or build process changes
```

---

## Azure Pipelines - CI/CD

### What is a Pipeline

A pipeline is a sequence of automated steps that run automatically every time code changes. It catches problems early — before they reach users — and automates the work of shipping software.

    Code pushed to repo
          |
          v
    BUILD — install dependencies, compile
          |
          v
    TEST  — run unit tests, integration tests, linting
          |
          v
    PACKAGE — create a deployable artifact
          |
          v
    DEPLOY — ship to Dev → Staging → Production

Without a pipeline, every step above is done manually. With a pipeline, every step is automatic, consistent, and auditable.

### Pipeline Building Blocks

Understanding the hierarchy is critical before writing any YAML:

    Pipeline (the whole workflow)
          |
    Stage (a phase — Build, Test, Deploy-Dev, Deploy-Prod)
          |
    Job (runs on one agent/machine)
          |
    Step (a single action — run a script, or run a task)

| Concept | What It Is | Example |
|---|---|---|
| **Trigger** | What starts the pipeline | Push to `main` |
| **Stage** | A major phase | Build, Deploy-Dev, Deploy-Prod |
| **Job** | Work that runs on one machine | build-job, test-job |
| **Step** | One action inside a job | `npm install`, `docker build` |
| **Agent** | The machine running the job | `ubuntu-latest` |
| **Artifact** | Output passed between stages | Compiled app, Docker image |
| **Variable** | Reusable value | `$(Build.BuildId)` |
| **Environment** | Named deployment target | Dev, Staging, Production |

### YAML Pipelines

Pipelines in Azure DevOps are defined in a YAML file — typically `azure-pipelines.yml` at the root of your repository. This means your pipeline is code: version-controlled, reviewable, and auditable just like your application.

**Basic pipeline anatomy:**

```yaml
## azure-pipelines.yml

## Trigger — what starts this pipeline
trigger:
  branches:
    include:
      - main
      - develop

## Pool — what type of machine runs the jobs
pool:
  vmImage: ubuntu-latest

## Variables — reusable values
variables:
  appName: my-web-app
  nodeVersion: '20.x'

## Steps — the actual work
steps:
  - task: NodeTool@0
    inputs:
      versionSpec: $(nodeVersion)
    displayName: Install Node.js

  - script: |
      npm ci
      npm run build
    displayName: Install and build

  - script: npm test
    displayName: Run tests
```

### Microsoft-Hosted vs Self-Hosted Agents

An **agent** is the machine that runs your pipeline jobs. You have two options:

| | Microsoft-Hosted | Self-Hosted |
|---|---|---|
| Setup | None — ready to use | You install and configure it |
| Cost | Free tier + paid minutes | Free (you pay for the machine) |
| Speed | Slower (fresh VM every run) | Faster (no cold start) |
| Custom tools | Install each run | Pre-installed permanently |
| Private network access | No | Yes |
| Use when | Standard builds, most cases | Special software, private network, speed-critical |

**Setting up a self-hosted agent on Linux:**

```bash
## Download the agent package
mkdir myagent && cd myagent
wget https://vstsagentpackage.azureedge.net/agent/latest/vsts-agent-linux-x64-latest.tar.gz
tar zxvf vsts-agent-linux-x64-latest.tar.gz

## Configure — it will ask for your Azure DevOps URL and a PAT token
./config.sh

## Install and start as a background service
sudo ./svc.sh install
sudo ./svc.sh start
```

Reference it in your pipeline:

```yaml
pool:
  name: 'MyAgentPool'    ## the pool your self-hosted agent is registered in
```

> 💡 **Tip:** Use self-hosted agents when your pipeline needs to reach internal databases or services that are not on the public internet, or when you need specific build tools pre-installed to avoid slow install steps on every run.

### Pipeline for a Node.js App

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  nodeVersion: '20.x'

stages:
  - stage: Build
    displayName: Build and Test
    jobs:
      - job: BuildJob
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: $(nodeVersion)
            displayName: Install Node.js

          - script: npm ci
            displayName: Install dependencies

          - script: npm run build
            displayName: Build application

          - script: npm test -- --coverage
            displayName: Run tests with coverage

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: '**/test-results.xml'
            condition: always()
            displayName: Publish test results

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: dist
              artifactName: build-output
            displayName: Publish artifact

  - stage: Deploy
    displayName: Deploy to Staging
    dependsOn: Build
    condition: succeeded()
    jobs:
      - job: DeployJob
        steps:
          - task: DownloadBuildArtifacts@1
            inputs:
              artifactName: build-output
            displayName: Download artifact

          - script: echo "Deploying to staging..."
            displayName: Deploy
```

### Pipeline for a Python App

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: '3.11'
    displayName: Set Python version

  - script: |
      python -m pip install --upgrade pip
      pip install -r requirements.txt
    displayName: Install dependencies

  - script: |
      pip install pytest pytest-cov
      pytest tests/ --cov=src --cov-report=xml
    displayName: Run tests

  - task: PublishCodeCoverageResults@1
    inputs:
      codeCoverageTool: Cobertura
      summaryFileLocation: coverage.xml
    displayName: Publish coverage report
```

### Pipeline for Building a Docker Image

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  imageName: myapp
  imageTag: $(Build.BuildId)

steps:
  - task: Docker@2
    displayName: Build Docker image
    inputs:
      command: build
      repository: $(imageName)
      dockerfile: Dockerfile
      tags: |
        $(imageTag)
        latest

  - task: Docker@2
    displayName: Push to container registry
    inputs:
      command: push
      repository: $(imageName)
      tags: |
        $(imageTag)
        latest
```

### Pipeline Triggers

```yaml
## Run on push to specific branches
trigger:
  branches:
    include:
      - main
      - release/*
    exclude:
      - feature/experimental-*
  paths:
    exclude:
      - README.md          ## don't trigger if only docs changed

## Run on pull requests targeting main
pr:
  branches:
    include:
      - main

## Scheduled — run every night at 2 AM UTC
schedules:
  - cron: "0 2 * * *"
    displayName: Nightly build
    branches:
      include:
        - main
    always: true

## Manual only — no automatic triggers
trigger: none
```

### Pipeline Variables and Secrets

```yaml
## Variables inline in YAML
variables:
  appName: my-web-app
  environment: staging

## Variables from a variable group (UI-defined or Key Vault-linked)
variables:
  - group: my-app-secrets     ## contains DB_PASSWORD, API_KEY, etc.
  - name: appName
    value: my-web-app

steps:
  - script: |
      echo "Deploying $(appName) to $(environment)"
    env:
      DB_PASSWORD: $(DB_PASSWORD)    ## inject secret as env variable — masked in logs
```

> ⚠️ **Security:** Never put passwords, API keys, or connection strings directly in your YAML file. Even in a private repo, it is a security risk. Use variable groups linked to Azure Key Vault, or define secret variables through the pipeline UI where they are encrypted at rest.

### Caching Dependencies

Caching saves downloaded packages between pipeline runs — significantly speeds up builds:

```yaml
steps:
  - task: Cache@2
    displayName: Cache node modules
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      restoreKeys: |
        npm | "$(Agent.OS)"
      path: node_modules

  - script: npm ci
    displayName: Install (uses cache if available)
```

### Pipeline Templates — Reuse Across Pipelines

Templates let you define common steps once and reuse them across multiple pipelines. This avoids copy-pasting the same YAML everywhere.

**Create a shared template file** (`templates/node-setup.yml`):

```yaml
## templates/node-setup.yml
parameters:
  - name: nodeVersion
    default: '20.x'

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: ${{ parameters.nodeVersion }}
    displayName: Install Node.js

  - script: npm ci
    displayName: Install dependencies
```

**Use it in any pipeline:**

```yaml
steps:
  - template: templates/node-setup.yml
    parameters:
      nodeVersion: '20.x'

  - script: npm run build
    displayName: Build
```

> 💡 **Tip:** Templates are one of the most powerful features for teams managing many pipelines. Define your build setup, test publishing, and deployment steps as templates — then update them in one place when something changes.

### Pipeline Environments and Approvals

**Environments** are named deployment targets (Dev, Staging, Production). They let you add approval gates — a human must approve before the pipeline continues.

**Setting up an environment:**
* Go to **Pipelines → Environments → New Environment**
* Name it `staging` or `production`
* Click the three dots → **Approvals and Checks → Add Approval**
* Select which team members must approve before deployment proceeds

```yaml
stages:
  - stage: DeployStaging
    jobs:
      - deployment: DeployToStaging
        environment: staging          ## references the named environment
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to staging"

  - stage: DeployProduction
    dependsOn: DeployStaging
    jobs:
      - deployment: DeployToProd
        environment: production       ## approval gate configured on this environment
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to production"
```

### Key Built-in Pipeline Variables

Azure Pipelines gives you built-in variables you can use anywhere:

| Variable | What It Contains |
|---|---|
| `$(Build.BuildId)` | Unique number for this pipeline run |
| `$(Build.SourceBranch)` | Branch that triggered the pipeline |
| `$(Build.Repository.Name)` | Name of the repository |
| `$(Build.ArtifactStagingDirectory)` | Where to put files before publishing |
| `$(System.ArtifactsDirectory)` | Where downloaded artifacts land |
| `$(Agent.OS)` | Operating system of the agent |

---

## Azure Boards - Project Management

### Work Item Hierarchy

Azure Boards organizes work in a clear hierarchy from big strategic goals down to individual tasks:

    Epic
    (Large goal spanning weeks or months — e.g. "Launch user authentication")
          |
    Feature
    (Group of related work — e.g. "Login with Google")
          |
    User Story
    (One piece of user value — e.g. "As a user I can log in with Google")
          |
    Task / Bug
    (Concrete work item — e.g. "Implement OAuth callback endpoint")

| Work Item | What It Represents | Who Creates It |
|---|---|---|
| Epic | Large body of work — multiple sprints | Product Manager |
| Feature | A deliverable capability within an epic | PM / Tech Lead |
| User Story | One requirement from a user's perspective | Developer, PM |
| Task | Concrete unit of technical work | Developer |
| Bug | A defect that needs fixing | QA, Developer |

### Writing Good Work Items

A well-written user story follows the "As a... I want... So that..." format and always has acceptance criteria:

```
Title: User can reset their password via email

Description:
As a registered user,
I want to receive a password reset email,
So that I can regain access if I forget my password.

Acceptance Criteria:
* User enters email on the forgot password page
* System sends a reset link within 2 minutes
* Reset link expires after 24 hours
* User can set a new password using the link
* Old password no longer works after the reset

Priority: 2 (High)
Story Points: 5
```

> 🔴 **Common Mistake:** Writing user stories without acceptance criteria. Without them, "done" means different things to different people — and features ship incomplete or incorrect.

### Kanban Board

The Kanban board gives a visual overview of all work flowing through your process. Each column is a stage:

    To Do → Active → In Review → Testing → Done

* Drag and drop work items between columns to update state
* Set **Work In Progress (WIP) limits** — maximum items allowed per column — to prevent people from juggling too many things at once
* Add **swimlanes** to visually separate different types of work (e.g., bugs vs features)
* Customize column names to match your team's actual process

### Sprints and Backlogs

Sprints are fixed time periods (typically 2 weeks) where your team commits to completing a defined set of work.

**Sprint planning workflow:**

    Product Backlog (everything that needs doing — prioritized)
          |
          | Sprint planning meeting
          v
    Sprint Backlog (the subset committed for this 2-week sprint)
          |
          | During the sprint
          v
    Sprint Board (Kanban view of sprint work only)
          |
          | End of sprint
          v
    Sprint Review (demo what shipped) + Retrospective (improve the process)
          |
          v
    Next sprint planning

**Managing the backlog:**
* Go to **Boards → Backlogs**
* Top of the list = highest priority — drag to reorder
* During planning, drag items from the backlog into a sprint
* Use story points or hours to estimate effort

### Linking Work Items to Code

When you commit code related to a work item, include the work item ID in your commit message. Azure DevOps automatically creates a two-way link.

```bash
## Link a commit to work item #42
git commit -m "feat(auth): add password reset flow - fixes #42"

## Link to multiple work items
git commit -m "fix(ui): resolve header overlap #78 #79"
```

This gives you full traceability: from a business requirement → code commit → pipeline run → deployment. You can always answer "what changed and why?"

### Dashboards

Dashboards show project health at a glance. Add widgets for:
* Pipeline pass rate and recent build results
* Burndown chart for the current sprint
* Cumulative flow diagram (find bottlenecks)
* Active bug count
* Velocity across past sprints

To create: **Overview → Dashboards → New Dashboard**

---

## Integrating Azure DevOps with Other Tools

### Connecting to GitHub

If your code is on GitHub but you want Azure Pipelines for CI/CD:

* Go to **Pipelines → New Pipeline → GitHub**
* Authorize Azure DevOps to access your GitHub account
* Select your repository — Azure DevOps installs the Azure Pipelines GitHub App automatically

```yaml
## azure-pipelines.yml lives in your GitHub repo
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Pipeline running from GitHub repo"
```

### Connecting to Azure Cloud Services

To deploy to Azure (Web Apps, AKS, Functions), create a **service connection** — a stored, secure credential that your pipeline uses to authenticate.

**Setup:**
* Go to **Project Settings → Service Connections → New Service Connection**
* Select **Azure Resource Manager**
* Choose **Service principal (automatic)** — Azure DevOps creates it for you
* Scope it to a specific subscription or resource group
* Give it a name like `azure-prod-subscription`

**Use it in your pipeline:**

```yaml
steps:
  - task: AzureWebApp@1
    displayName: Deploy to Azure Web App
    inputs:
      azureSubscription: azure-prod-subscription    ## your service connection name
      appName: my-web-app
      package: $(Pipeline.Workspace)/build-output/**/*.zip
```

> ⚠️ **Security:** Always scope service connections to the minimum permissions needed. A service connection that can only deploy to the `dev` resource group cannot accidentally touch production.

### Managing Secrets with Azure Key Vault

Store all secrets — API keys, database passwords, connection strings — in Azure Key Vault. Never in YAML, never in code.

**Setup:**
* Create a Key Vault in the Azure Portal
* Add secrets (e.g., `DB-PASSWORD`, `API-KEY`)
* In Azure DevOps: **Pipelines → Library → Variable Groups → New Variable Group**
* Enable **Link secrets from an Azure Key Vault** and connect your Key Vault
* Add the specific secrets you need

**Reference in pipeline:**

```yaml
variables:
  - group: production-secrets    ## variable group linked to Key Vault

steps:
  - script: echo "Deploying..."
    env:
      DB_PASSWORD: $(DB-PASSWORD)    ## fetched automatically from Key Vault — masked in logs
```

---

## Monitoring and Reporting

### Pipeline Analytics

Go to **Pipelines → Analytics** to see metrics across all pipelines:

| Metric | What It Tells You |
|---|---|
| Pipeline pass rate | What percentage of runs succeed |
| Test pass rate | What percentage of tests are passing |
| Pipeline duration | How long builds are taking — spot slowdowns |
| Failure rate by stage | Which stage breaks most often |

Use the **Pipeline Runs** report to identify which builds take longest, where failures cluster, and whether build times are trending up or down.

### Test Results and Coverage

After each pipeline run, click the **Tests** tab to see:
* Total tests run, passed, failed, skipped
* Which specific tests failed and the exact error message
* Test execution time
* Code coverage percentage (if your pipeline publishes coverage data)

### Reporting with Dashboards

Built-in analytics reports under **Analytics → Reports:**

* **Cumulative Flow Diagram** — shows work flowing through board states, reveals bottlenecks where work piles up
* **Velocity Chart** — story points completed per sprint, helps predict how much work fits in a sprint
* **Burndown Chart** — remaining work in a sprint or release — are you on track?
* **Lead Time** — how long from item creation to completion (measures the whole system)
* **Cycle Time** — how long from when work starts to completion (measures your team's speed)

---

## Best Practices

### Version Control

```bash
## Always work in feature branches — never commit directly to main
git checkout -b feature/my-new-feature

## Write meaningful commit messages with context
git commit -m "fix(checkout): resolve total calculation rounding error"

## Keep pull requests small and focused — one PR per feature or bug
## Easier to review, easier to understand, easier to revert if needed
```

### Pipeline Best Practices

```yaml
## 1. Use stages to clearly separate Build, Test, Deploy
stages:
  - stage: Build
  - stage: Test
    dependsOn: Build
  - stage: Deploy
    dependsOn: Test
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))

## 2. Cache dependencies — avoid re-downloading on every run
- task: Cache@2
  inputs:
    key: 'npm | package-lock.json'
    path: node_modules

## 3. Run independent jobs in parallel — saves time
jobs:
  - job: UnitTests
  - job: LintCheck       ## runs at the same time as UnitTests
  - job: Build
    dependsOn:
      - UnitTests
      - LintCheck

## 4. Use templates — define once, reuse everywhere
steps:
  - template: templates/node-setup.yml
```

### Security Best Practices

* Never store secrets in YAML files or source code — use Key Vault
* Use service connections instead of personal credentials — they are scoped and auditable
* Set branch policies on `main` — require reviews and passing pipelines before any merge
* Principle of least privilege — give service connections only the permissions they actually need
* Regularly review who has access to your Azure DevOps organization
* Enable **audit logging** in organization settings — track who changed what and when

### Project Management Best Practices

* Groom your backlog weekly — review and reprioritize before it becomes stale
* Write acceptance criteria before development starts — not after
* Link every commit and PR to a work item — gives full traceability from requirement to deployment
* Review your velocity chart after each sprint — use data to improve estimates
* Set WIP limits on your Kanban board — finishing work beats starting new work every time
* Use tags on work items to group related items across epics and sprints

---

## Key Concepts at a Glance

### The Full CI/CD Flow in Azure DevOps

    Developer picks up User Story from Azure Boards
                  |
                  v
    Creates a feature branch in Azure Repos
    Writes code, commits with work item ID (e.g. #42)
                  |
                  v
    Opens Pull Request targeting main
    PR validation pipeline triggers automatically:
      ┌── Lint check
      ├── Unit tests
      └── Build verification
                  |
                  v
    Teammate reviews code — approves
    All branch policies satisfied
                  |
                  v
    PR merged to main
    Work item #42 auto-linked to the commit
                  |
                  v
    Main CI pipeline triggers:
      ┌── Build
      ├── Tests + Coverage
      └── Publish artifact to Azure Artifacts
                  |
                  v
    CD: Auto-deploy to Dev environment
    Smoke tests run
                  |
                  v
    Approval gate — Tech Lead approves for Staging
                  |
                  v
    Auto-deploy to Staging — regression tests run
                  |
                  v
    Approval gate — Release Manager approves for Production
                  |
                  v
    Deploy to Production
    Post-deployment health checks pass
    Work item marked Done in Azure Boards

### YAML Structure Quick Reference

```yaml
trigger: [branches]         ## what starts it
pool: [agent]               ## where it runs

variables:                  ## reusable values
  key: value

stages:
  - stage: StageName
    dependsOn: OtherStage
    condition: succeeded()
    jobs:
      - job: JobName
        steps:
          - script: echo "run a shell command"
            displayName: Human readable label

          - task: NodeTool@0
            inputs:
              versionSpec: '20.x'
            displayName: Install Node.js

          - bash: |
              npm ci
              npm test
            displayName: Install and test
```

### Common Pipeline Tasks Reference

| Task | Purpose | Use For |
|---|---|---|
| `NodeTool@0` | Install Node.js version | JS/TS apps |
| `UsePythonVersion@0` | Set Python version | Python apps |
| `Docker@2` | Build/push Docker images | Containerized apps |
| `Maven@3` | Build Java with Maven | Java apps |
| `PublishTestResults@2` | Upload test results | Any test framework |
| `PublishBuildArtifacts@1` | Save build output for later stages | Pass files between stages |
| `DownloadBuildArtifacts@1` | Retrieve saved build output | Use in deploy stage |
| `AzureWebApp@1` | Deploy to Azure Web App | Web apps |
| `AzureFunctionApp@1` | Deploy to Azure Functions | Serverless |
| `KubernetesManifest@0` | Deploy to Kubernetes | Container orchestration |
| `Cache@2` | Cache files between runs | Speed up builds |
| `AzureKeyVault@2` | Fetch secrets from Key Vault | Secure secrets |

---

## Hands-On Project  -  Azure DevOps CI/CD with kubectl

*Build a real pipeline from scratch. No Helm, no Helmfile, no chart registries. Just Azure DevOps, Docker, and raw Kubernetes.*

> 📌 **Note:** This is Practice Project 1, It focuses purely on understanding Azure DevOps pipelines and deploying to Kubernetes with `kubectl` directly. Once you are comfortable with everything here, move to Practice Project 2 which covers the same application deployed using Helm and Helmfile — and you will immediately feel why that tooling exists.

## What You Will Build

A Node.js web application with a complete CI/CD pipeline that:

* Runs build and tests automatically on every push and pull request
* Publishes test results and coverage reports inside the Azure DevOps UI
* Builds a Docker image and pushes it to Docker Hub on every merge to `main`
* Deploys to a Kubernetes cluster using `kubectl apply` for staging
* Gates production deployment behind a manual approval
* Uses a variable group for secrets — no credentials anywhere in YAML files

---

## Repo and Folder Structure

You need one repo for this project. Create it in Azure DevOps named `node-kubectl-demo`.

    node-kubectl-demo/
        src/
            app.js
        tests/
            app.test.js
        k8s/
            namespace.yaml
            deployment.yaml
            service.yaml
        package.json
        Dockerfile
        azure-pipelines.yml

---

## Step 1 — Create the Azure DevOps Project

* Go to [dev.azure.com](https://dev.azure.com) and sign in
* Create a new **Organisation** if you do not have one (e.g. `myorg`)
* Click **New project** → name it `node-kubectl-demo`
* Set visibility to **Private**, version control to **Git**, process to **Agile**
* Click **Create**

You now have a blank project with one empty repo.

---

## Step 2 — Install Required Extensions

Go to **Organisation Settings → Extensions → Browse Marketplace** and install:

* **AWS Toolkit for Azure DevOps** — only needed if you use ECR. Skip if using Docker Hub.

That is all for this project. GitTools is not needed here since we use the Azure DevOps build ID as the image tag.

---

## Step 3 — Create the Variable Group

Go to **Project Settings → Pipelines → Library → + Variable group**. Name it `kubectl-demo-vars`.

Add these variables:

| Variable | Example Value | Secret? |
| :--- | :--- | :--- |
| `DOCKER_USERNAME` | `rahul` | No |
| `DOCKER_PASSWORD` | `your-dockerhub-password` | **Yes** |
| `IMAGE_NAME` | `rahul/node-kubectl-demo` | No |
| `KUBECONFIG_CONTENT` | base64-encoded kubeconfig | **Yes** |

To get your base64 kubeconfig:

```bash
cat ~/.kube/config | base64 -w 0
## Copy the entire output and paste as the value of KUBECONFIG_CONTENT
```

For the lock icon on secret variables: enter the value, then click the padlock. Azure DevOps will mask it as `***` in all pipeline logs.

---

## Step 4 — Create a Work Item

Go to **Boards → Work Items → New Work Item → User Story**

* Title: `Set up CI/CD pipeline for node-kubectl-demo`
* Add acceptance criteria: build passes, tests publish, image pushes to Docker Hub, app deploys to Kubernetes
* Note the ID — it will be something like `#1`

Linking commits and PRs to work items gives you full traceability from ticket to running deployment. This is a habit worth building from the start.

---

## Step 5 — Set Up the Repository

Clone the empty repo Azure DevOps created:

```bash
git clone https://dev.azure.com/myorg/node-kubectl-demo/_git/node-kubectl-demo
cd node-kubectl-demo

## Create folders
mkdir src tests k8s
```

---

## Step 6 — Write the Application

**`src/app.js`**

```javascript
const express = require('express');
const app = express();

app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    version: process.env.APP_VERSION || 'unknown',
    env: process.env.NODE_ENV || 'development'
  });
});

app.get('/', (req, res) => {
  res.json({ message: 'Node kubectl demo running' });
});

const PORT = process.env.PORT || 3000;
if (require.main === module) {
  app.listen(PORT, () => console.log(`Listening on port ${PORT}`));
}

module.exports = app;
```

**`tests/app.test.js`**

```javascript
const request = require('supertest');
const app = require('../src/app');

test('GET /health returns status ok', async () => {
  const res = await request(app).get('/health');
  expect(res.statusCode).toBe(200);
  expect(res.body.status).toBe('ok');
});

test('GET / returns message', async () => {
  const res = await request(app).get('/');
  expect(res.statusCode).toBe(200);
  expect(res.body.message).toBeDefined();
});
```

**`package.json`**

```json
{
  "name": "node-kubectl-demo",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/app.js",
    "test": "jest --coverage --coverageReporters=cobertura --reporters=default --reporters=jest-junit"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "jest-junit": "^16.0.0",
    "supertest": "^6.3.3"
  },
  "jest": {
    "testEnvironment": "node"
  }
}
```

---

## Step 7 — Write the Dockerfile

**`Dockerfile`**

```dockerfile
FROM node:20-alpine

WORKDIR /app

## Copy package files first — Docker caches this layer separately from source
COPY package*.json ./
RUN npm ci --only=production

## Copy application source
COPY src/ ./src/

## Run as non-root for security
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

EXPOSE 3000
ENV NODE_ENV=production

CMD ["node", "src/app.js"]
```

> 📌 **Remember:** `npm ci --only=production` skips Jest and other dev dependencies. Tests run on the pipeline agent using the full install. The Docker image only contains what is needed to run the app.

---

## Step 8 — Write the Kubernetes Manifests

These three files describe exactly what Kubernetes should create. There is no templating — every value is explicit.

**`k8s/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: node-kubectl-demo
```

**`k8s/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-kubectl-demo
  namespace: node-kubectl-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: node-kubectl-demo
  template:
    metadata:
      labels:
        app: node-kubectl-demo
    spec:
      containers:
        - name: app
          image: rahul/node-kubectl-demo:latest
          ports:
            - containerPort: 3000
          env:
            - name: NODE_ENV
              value: production
            - name: APP_VERSION
              value: "1.0.0"
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 250m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
```

**`k8s/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: node-kubectl-demo
  namespace: node-kubectl-demo
spec:
  selector:
    app: node-kubectl-demo
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

---

## Step 9 — Apply Manually to Understand Each Command

Before automating, apply the manifests yourself. Automation you do not understand is automation you cannot debug.

```bash
## Apply the namespace first — everything else goes into it
kubectl apply -f k8s/namespace.yaml

## Apply the workload
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

## Watch the pod start up
kubectl get pods -n node-kubectl-demo -w
## You should see: Pending -> ContainerCreating -> Running

## Forward a local port to verify the app responds
kubectl port-forward service/node-kubectl-demo 8080:80 -n node-kubectl-demo
## Open http://localhost:8080/health
## Expected: {"status":"ok","version":"unknown","env":"production"}

## See what Kubernetes knows about your deployment
kubectl describe deployment node-kubectl-demo -n node-kubectl-demo

## Check logs if something goes wrong
kubectl logs -l app=node-kubectl-demo -n node-kubectl-demo
```

Once you have verified it works, clean up:

```bash
kubectl delete namespace node-kubectl-demo
```

Now you understand what each manifest creates and what each command does. The pipeline will run these same commands.

---

## Step 10 — Create a Feature Branch

```bash
git checkout -b feature/add-cicd-pipeline
```

Never commit pipeline or application changes directly to `main`. Branch, push, PR, merge — this is the workflow.

---

## Step 11 — Write the Pipeline

**`azure-pipelines.yml`**

```yaml
trigger:
  branches:
    include:
      - main

pr:
  branches:
    include:
      - main        ## pipeline also runs as a PR validation check

variables:
  - group: kubectl-demo-vars
  - name: imageTag
    value: $(Build.BuildId)   ## Azure DevOps build number becomes the image tag

pool:
  vmImage: ubuntu-latest

stages:

  ## ─────────────────────────────────────────────
  ## STAGE 1: Build and Test
  ## Runs on every push and every PR to main
  ## ─────────────────────────────────────────────
  - stage: CI
    displayName: Build and Test
    jobs:
      - job: BuildTest
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '20.x'
            displayName: Install Node.js

          - script: npm ci
            displayName: Install all dependencies
            ## npm ci is stricter than npm install
            ## it fails if package-lock.json does not match package.json

          - script: npm test
            displayName: Run tests and generate coverage
            env:
              JEST_JUNIT_OUTPUT_DIR: $(System.DefaultWorkingDirectory)/test-results
              JEST_JUNIT_OUTPUT_NAME: junit.xml

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: 'test-results/junit.xml'
            condition: always()
            ## condition: always() means results publish even if tests fail
            ## without this, a failing test hides the results from you
            displayName: Publish test results

          - task: PublishCodeCoverageResults@1
            inputs:
              codeCoverageTool: Cobertura
              summaryFileLocation: 'coverage/cobertura-coverage.xml'
            displayName: Publish coverage report

  ## ─────────────────────────────────────────────
  ## STAGE 2: Build and Push Docker Image
  ## Runs only after CI passes, only on main branch
  ## ─────────────────────────────────────────────
  - stage: Docker
    displayName: Build and Push Image
    dependsOn: CI
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - job: DockerJob
        steps:
          - script: |
              echo "$(DOCKER_PASSWORD)" \
                | docker login --username "$(DOCKER_USERNAME)" --password-stdin

              docker build \
                -t $(IMAGE_NAME):$(imageTag) \
                -t $(IMAGE_NAME):latest \
                .

              docker push $(IMAGE_NAME):$(imageTag)
              docker push $(IMAGE_NAME):latest
            displayName: Build and push to Docker Hub

  ## ─────────────────────────────────────────────
  ## STAGE 3: Deploy to Staging
  ## Runs automatically after Docker stage passes
  ## ─────────────────────────────────────────────
  - stage: Deploy_Staging
    displayName: Deploy to Staging
    dependsOn: Docker
    condition: succeeded()
    jobs:
      - deployment: DeployStaging
        environment: staging
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - script: |
                    ## Decode and write the kubeconfig stored as a secret variable
                    echo "$(KUBECONFIG_CONTENT)" | base64 -d > kubeconfig.yaml
                    export KUBECONFIG=$(pwd)/kubeconfig.yaml

                    ## Install kubectl on the agent (not pre-installed)
                    curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
                    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

                    ## Apply the namespace and workload manifests
                    kubectl apply -f k8s/namespace.yaml
                    kubectl apply -f k8s/service.yaml
                    kubectl apply -f k8s/deployment.yaml

                    ## Update the image to the exact tag built in this pipeline run
                    ## kubectl set image is how you update without editing the YAML file
                    kubectl set image deployment/node-kubectl-demo \
                      app=$(IMAGE_NAME):$(imageTag) \
                      -n node-kubectl-demo

                    ## Update the APP_VERSION env var to match the image tag
                    kubectl set env deployment/node-kubectl-demo \
                      APP_VERSION=$(imageTag) \
                      -n node-kubectl-demo

                    ## Wait for the rollout to complete
                    ## This command fails the pipeline if the pod does not become ready
                    kubectl rollout status deployment/node-kubectl-demo \
                      -n node-kubectl-demo \
                      --timeout=120s
                  displayName: kubectl apply and rollout
                  env:
                    KUBECONFIG_CONTENT: $(KUBECONFIG_CONTENT)

  ## ─────────────────────────────────────────────
  ## STAGE 4: Deploy to Production
  ## Pauses here — waits for manual approval
  ## ─────────────────────────────────────────────
  - stage: Deploy_Production
    displayName: Deploy to Production
    dependsOn: Deploy_Staging
    condition: succeeded()
    jobs:
      - deployment: DeployProduction
        environment: production
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - script: |
                    echo "$(KUBECONFIG_CONTENT)" | base64 -d > kubeconfig.yaml
                    export KUBECONFIG=$(pwd)/kubeconfig.yaml

                    curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
                    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

                    kubectl apply -f k8s/namespace.yaml
                    kubectl apply -f k8s/service.yaml
                    kubectl apply -f k8s/deployment.yaml

                    kubectl set image deployment/node-kubectl-demo \
                      app=$(IMAGE_NAME):$(imageTag) \
                      -n node-kubectl-demo

                    kubectl set env deployment/node-kubectl-demo \
                      APP_VERSION=$(imageTag) \
                      -n node-kubectl-demo

                    kubectl rollout status deployment/node-kubectl-demo \
                      -n node-kubectl-demo \
                      --timeout=120s
                  displayName: kubectl apply to production
                  env:
                    KUBECONFIG_CONTENT: $(KUBECONFIG_CONTENT)
```

---

## Step 12 — Register the Pipeline

* Go to **Pipelines → New pipeline**
* Select **Azure Repos Git**
* Select `node-kubectl-demo`
* Select **Existing Azure Pipelines YAML file**
* Path: `/azure-pipelines.yml`
* Click **Save** (not Run — the trigger will handle the first run)

---

## Step 13 — Set Up Environments and Approvals

Go to **Pipelines → Environments → New environment**. Create two:

* `staging` — no approval required
* `production` — approval required

On the `production` environment: click the three dots → **Approvals and Checks → Approvals → Add** → add yourself as the required approver.

Every production deployment will now pause, notify you, and wait for you to approve or reject before continuing.

---

## Step 14 — Push and Watch the Pipeline

```bash
git add .
git commit -m "feat(pipeline): add CI/CD pipeline with kubectl deploy #1"
## #1 links this commit to work item #1 in Azure Boards
git push origin feature/add-cicd-pipeline
```

Go to **Repos → Pull Requests → New Pull Request**:

* Source: `feature/add-cicd-pipeline` → Target: `main`
* Title: `Add CI/CD pipeline`
* Link work item `#1`
* The pipeline triggers automatically as a validation check on the PR
* Once it passes, approve and merge

The merge to `main` triggers the full pipeline: CI → Docker → Deploy Staging → (pause for approval) → Deploy Production.

Watch it run. Click each stage to see the logs. Go to **Tests** tab to see your test results and coverage rendered in the UI.

---

## Step 15 — Verify Traceability

This is what makes Azure DevOps more than just a pipeline runner.

* **Work item #1** — should show the linked commit and merged PR in the Development section
* **Pull request** — shows the linked work item and the pipeline check result
* **Pipeline run** — click the commit SHA to see which work items are in that build
* **Pipelines → Analytics** — after a few runs you get pass rate and duration trends automatically

---

## Useful Commands for This Project

```bash
## Check pod status at any time
kubectl get pods -n node-kubectl-demo

## Stream logs from the running pod
kubectl logs -l app=node-kubectl-demo -n node-kubectl-demo -f

## Check what image is currently running
kubectl get deployment node-kubectl-demo -n node-kubectl-demo \
  -o jsonpath='{.spec.template.spec.containers[0].image}'

## See the rollout history
kubectl rollout history deployment/node-kubectl-demo -n node-kubectl-demo

## Roll back to the previous version
kubectl rollout undo deployment/node-kubectl-demo -n node-kubectl-demo

## Roll back to a specific revision
kubectl rollout undo deployment/node-kubectl-demo \
  -n node-kubectl-demo \
  --to-revision=2
```

---

## What You Have Learned

By completing this project you have hands-on experience with:

* **Azure DevOps Repos** — branching strategy, PRs, commit linking to work items
* **Azure Boards** — work items, traceability from ticket to deployment
* **Pipelines** — triggers, PR validation, multi-stage, `dependsOn`, `condition`
* **Deployment jobs** — why `deployment:` is different from `job:` (environments, approvals)
* **Environments** — staging vs production, manual approval gates, deployment history
* **Library** — variable groups, secret masking
* **Test publishing** — results and coverage visible natively in the Azure DevOps UI
* **kubectl** — applying manifests, patching image tags, rollout status, rollback

You also now know the limitations of this approach firsthand: hardcoded image tags in the YAML file that need `kubectl set image` to override, no easy way to manage staging vs production config differences, and no version history of what values were applied in each release. Practice Project 2 shows how Helm and Helmfile solve exactly these problems.

## Hands on Practice - CI/CD with Docker, Helm, and Helmfile on Kubernetes

*A practical, production-grade walkthrough for teams starting from zero — from blank org to automated deployments using Helm charts and Helmfile.*

By the end of this guide, you will have a fully working CI/CD pipeline that:

* Automatically calculates semantic versions from git history (no manual version bumping)
* Builds and pushes a Docker image to a container registry on every push to `main`
* Packages and publishes a Helm chart to an OCI registry
* Deploys your application to a Kubernetes cluster using Helmfile
* Verifies the rollout and reports success or failure

The tech stack: **Azure DevOps** → **Docker** → **Amazon ECR** → **Amazon EKS** → **Helm + Helmfile**

This is exactly how mid-size engineering teams structure their pipelines in production. Everything here is generalised — swap in your own project name, domain, and credentials wherever you see placeholder values.

---

## How Azure DevOps Is Organised - Before You Write a Single File

If you have never used Azure DevOps before, here is the mental model you need before touching any YAML.

Azure DevOps is made up of five services. For a CI/CD pipeline you will use three of them.

**Repos** is where your code lives. Think of it like GitHub but inside Azure. You can have multiple repos inside one Project.

**Pipelines** is the automation engine. You write a YAML file inside your repo, and Pipelines reads it and runs jobs whenever you push code.

**Artifacts** is for storing built packages. You will not use this directly here — you will store Docker images and Helm charts in Amazon ECR instead — but it is good to know it exists.

The hierarchy looks like this:

    Azure DevOps Organisation (e.g. your-company)
        |
        v
    Project (e.g. MyApp)
        |
        +-- Repos
        |     +-- app-repo          (application source + main pipeline)
        |     +-- helm-charts       (Helm chart definition + chart pipeline)
        |     +-- helm-release      (Helmfile deploy configs per environment)
        |
        +-- Pipelines
        |     +-- app-pipeline      (reads azure-pipelines.yml from app-repo)
        |     +-- chart-pipeline    (reads azure-pipelines-chart.yml from helm-charts)
        |
        +-- Variable Groups (under Library)
              +-- myapp-vars        (all shared secrets and config)

You are creating three repos, two pipelines, and one variable group. That is the entire structure.

---

## Part 1 — Setting Up the Azure DevOps Organisation and Project

### Step 1: Create an Organisation

Go to [dev.azure.com](https://dev.azure.com) and sign in with a Microsoft account. Click **New organisation**. Give it a name — this becomes part of your URL: `dev.azure.com/your-org-name`.

### Step 2: Create a Project

Inside your organisation, click **New project**. Set:

* **Project name:** `MyApp` (or whatever your project is called)
* **Visibility:** Private
* **Version control:** Git
* **Work item process:** Agile (does not matter for pipelines)

Click **Create**. You now have a blank project.

### Step 3: Create the Three Repos

In the left sidebar, click **Repos**. Azure DevOps creates a default repo with the project name. Rename it or initialise your first one here.

To create additional repos: go to **Repos → Files**, click the repo dropdown at the top, then **New repository**.

Create these three:

| Repo name | Purpose |
| :--- | :--- |
| `app-repo` | Application source code + main pipeline YAML |
| `helm-charts` | Helm chart templates + chart publish pipeline |
| `helm-release` | Helmfile environment configs (values files per env) |

For each repo, initialise with a README so they are not empty. You can clone them locally with the URL from **Repos → Clone**.

---

## Part 2 — AWS Infrastructure Setup

Before writing any pipeline code, the cloud resources need to exist. The pipeline has nothing to push to or deploy into otherwise.

### Required AWS Resources

**Container Registry (ECR)**

You need two ECR repositories — one for Docker images, one for Helm charts stored as OCI artifacts.

```bash
# Docker image repo
aws ecr create-repository \
  --repository-name myapp \           ## name must match your app
  --region ap-south-1                 ## use your preferred region

# Helm chart repo (nested path is required for OCI)
aws ecr create-repository \
  --repository-name myapp-helm/myapp-testing \
  --region ap-south-1
```

> 📌 **Remember:** The Helm chart ECR repo must use a nested path like `myapp-helm/myapp-testing`. ECR OCI does not support pushing to a flat name like `myapp-helm` alone.

**Kubernetes Cluster (EKS)**

Create an EKS cluster in Auto Mode — this removes the need to manage node groups manually.

```bash
aws eks create-cluster \
  --name myapp-cluster \
  --region ap-south-1 \
  --kubernetes-version 1.29 \
  --role-arn arn:aws:iam::123456789012:role/AmazonEKSAutoClusterRole \
  --resources-vpc-config subnetIds=subnet-abc123,subnet-def456,securityGroupIds=sg-xyz789
```

Alternatively, create it in the AWS Console under **EKS → Create cluster → Auto Mode**. Auto Mode handles node provisioning automatically when pods are scheduled.

**IAM Service Account for Azure DevOps**

Azure DevOps needs AWS credentials to push to ECR and deploy to EKS. Create an IAM user (or use an IAM role with OIDC if you prefer). Attach these policies:

* `AmazonEC2ContainerRegistryFullAccess` — to push Docker images and Helm charts
* `AmazonEKSClusterPolicy` — to run `kubectl` and `helmfile` against EKS

Save the Access Key ID and Secret Access Key. You will add these to the Azure DevOps AWS Toolkit service connection next.

**Install the AWS Toolkit Extension**

Azure DevOps does not know about AWS by default. Go to:

**Organisation Settings → Extensions → Browse Marketplace → search "AWS Toolkit for Azure DevOps" → Install**

This gives you the `AWSShellScript@1` task used throughout this guide. Without it, every pipeline step that talks to AWS will fail with `task not found`.

**Create the AWS Service Connection**

In your Azure DevOps Project: **Project Settings → Service connections → New service connection → AWS**.

* **Connection name:** `aws-cicd-connection` (you will reference this in every pipeline)
* **Access Key ID / Secret Access Key:** the IAM credentials from above
* **Default region:** `ap-south-1`

---

## Part 3 — Variable Group Setup

Pipeline variables and secrets live in a **Variable Group** under the Library. This keeps secrets out of YAML files and lets multiple pipelines share the same config.

**Project Settings → Pipelines → Library → + Variable group**

Name it `myapp-vars`. Add these variables:

| Variable | Example Value | Secret? |
| :--- | :--- | :--- |
| `AWS_REGION` | `ap-south-1` | No |
| `EKS_CLUSTER_NAME` | `myapp-cluster` | No |
| `ECR_REPO_URI` | `123456789012.dkr.ecr.ap-south-1.amazonaws.com` | No |
| `NEXTAUTH_URL` | `https://myapp.in` | No |
| `DATABASE_URL` | `postgresql://user:pass@host/db` | **Yes** |
| `NEXTAUTH_SECRET` | `base64-random-string` | **Yes** |
| `GOOGLE_CLIENT_ID` | `your-client-id.apps.googleusercontent.com` | **Yes** |
| `GOOGLE_CLIENT_SECRET` | `your-oauth-secret` | **Yes** |

For secret variables: enter the value, then click the lock icon. The value becomes masked in all pipeline logs.

> ⚠️ **Security:** Never put secrets directly in YAML files committed to your repo. Anyone with repo read access can see them. The Variable Group + lock icon is the minimum baseline. For production, consider Azure Key Vault integration or AWS Secrets Manager.

Install the **GitTools** extension as well — needed for the versioning stage:

**Org Settings → Extensions → search "GitTools" → Install**

---

## Part 4 — The Dockerfile

The application is a Next.js app, but this pattern works for any Node.js application. The Dockerfile uses a multi-stage build to keep the final image small. Only one environment variable (`NEXTAUTH_URL`) is baked in at build time because Next.js needs it during `next build`. Every other secret is injected at runtime via Kubernetes — they never touch the Docker image.

```dockerfile
## Stage 1: Install dependencies
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app
COPY package.json package-lock.json ./
COPY prisma ./prisma/
RUN npm ci
RUN npx prisma generate

## Stage 2: Build the application
FROM node:20-alpine AS builder
RUN apk add --no-cache openssl
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ARG NEXTAUTH_URL
ENV NEXTAUTH_URL=$NEXTAUTH_URL
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production
RUN npx prisma generate
RUN npm run build

## Stage 3: Minimal production image
FROM node:20-alpine AS runner
RUN apk add --no-cache openssl
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
RUN mkdir .next
RUN chown nextjs:nodejs .next
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

**Why three stages?**

The `deps` stage installs all packages including dev dependencies needed to generate Prisma types. The `builder` stage compiles the app. The `runner` stage copies only the compiled output — no `node_modules` bloat, no source code, no build tools. The final image is typically 80-90% smaller than a naive single-stage build.

> 🔴 **Common Mistake:** Forgetting `output: standalone` in `next.config.js`. Without it, `next build` does not produce `server.js` and the `CMD ["node", "server.js"]` in the runner stage will fail at startup.

---

## Part 5 — The Helm Chart Repo

The `helm-charts` repo defines the Kubernetes resources for your application. It is separate from the app repo so chart changes are versioned and deployed independently from code changes.

### Repo Structure

    helm-charts/
        myapp-testing/
            Chart.yaml
            values.yaml
            templates/
                deployment.yaml
                service.yaml
                ingress.yaml
                serviceaccount.yaml
                _helpers.tpl
                NOTES.txt
            azure-pipelines-chart.yaml     <- chart publish pipeline

### `Chart.yaml`

This declares the chart's identity. The `version` field becomes the tag in ECR when the chart is pushed. Bump this manually whenever you change chart templates.

```yaml
apiVersion: v2
name: myapp-testing
description: Helm chart for MyApp Next.js application
type: application
version: 0.1.0
appVersion: "1.0.0"
```

### `values.yaml`

Default values used when no environment overrides are provided. Think of this as factory defaults — the `helm-release` repo overrides these at deploy time.

```yaml
replicaCount: 1

image:
  repository: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp
  pullPolicy: IfNotPresent
  tag: "latest"

service:
  type: ClusterIP
  port: 3000

ingress:
  enabled: false
  className: ""
  annotations: {}
  hosts:
    - host: myapp.local
      paths:
        - path: /
          pathType: ImplementationSpecific
  tls: []

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 256Mi

extraEnvs: []
```

### `azure-pipelines-chart.yaml` — The Chart Publish Pipeline

This pipeline runs only in the `helm-charts` repo. Any change to files under `myapp-testing/**` on `main` triggers it. It packages the chart and pushes it to ECR as an OCI artifact.

```yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - myapp-testing/**

variables:
  AWS_REGION: ap-south-1
  ECR_REPO_URI: 123456789012.dkr.ecr.ap-south-1.amazonaws.com
  CHART_NAME: myapp-testing

stages:
  - stage: PushChart
    jobs:
      - job: PushChartJob
        pool:
          vmImage: ubuntu-latest
        steps:
          - checkout: self

          - task: AWSShellScript@1
            displayName: "Package and Push Helm Chart to ECR"
            inputs:
              awsCredentials: 'aws-cicd-connection'
              regionName: $(AWS_REGION)
              scriptType: inline
              inlineScript: |
                set -euo pipefail

                ## Install Helm
                curl -sSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

                ## Log in to ECR for OCI push
                aws ecr get-login-password --region $(AWS_REGION) \
                  | helm registry login $(ECR_REPO_URI) --username AWS --password-stdin

                ## Package the chart
                cd myapp-testing
                helm package .

                ## Push to ECR OCI registry
                helm push myapp-testing-0.1.0.tgz oci://$(ECR_REPO_URI)/myapp-helm
```

**To register this pipeline in Azure DevOps:**

1. Go to **Pipelines → New pipeline**
2. Select **Azure Repos Git**
3. Select the `helm-charts` repo
4. Choose **Existing Azure Pipelines YAML file**
5. Set the path to `/myapp-testing/azure-pipelines-chart.yaml`
6. Save (do not run yet)

After the first push to `main` in `helm-charts`, verify the chart appears in the AWS Console under **ECR → myapp-helm/myapp-testing → Images**. The tag `0.1.0` must be present before the deploy pipeline will work.

---

## Part 6 — The Helm Release Repo

The `helm-release` repo is the deploy configuration layer. It does not contain application code or chart templates. It contains Helmfile configs that specify which chart version to use, which values files to layer, and what image tag to deploy. This is what the deploy pipeline checks out and runs against EKS.

    helm-release/
        myapp-testing/
            namespace.yaml
            helmfile.yaml
            values.yaml
            dev.values.yaml

### `namespace.yaml`

Applied with `kubectl apply` before Helmfile runs. Ensures the namespace exists.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: myapp-testing
```

### `helmfile.yaml`

The core config. Pulls the chart from ECR, merges the base values file with the environment-specific one, and sets the image tag from the pipeline.

```yaml
releases:
  - name: myapp-testing
    installed: true
    namespace: myapp-testing
    chart: oci://123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp-helm/myapp-testing
    version: {{ .StateValues.CHART_VERSION | quote }}
    values:
      - values.yaml
      - "{{ .Environment.Name }}.values.yaml"
    set:
      - name: image.tag
        value: {{ .StateValues.BUILD_ID | quote }}
```

`CHART_VERSION` and `BUILD_ID` are injected at deploy time by the pipeline. `{{ .Environment.Name }}` resolves to `dev` when you run `helmfile -e dev`, so it loads `dev.values.yaml`.

### `values.yaml` (base, all environments)

```yaml
replicaCount: 1

image:
  repository: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 3000

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 256Mi

ingress:
  enabled: false
```

### `dev.values.yaml` (environment-specific)

This is where ingress and all runtime secrets live. These become Kubernetes environment variables in the pod.

```yaml
ingress:
  enabled: true
  className: nginx
  annotations:
    kubernetes.io/tls-acme: "true"
  hosts:
    - host: myapp.in
      paths:
        - path: /
          pathType: ImplementationSpecific
  tls:
    - hosts:
        - myapp.in
      secretName: myapp-testing-tls

extraEnvs:
  - name: NODE_ENV
    value: "production"
  - name: PORT
    value: "3000"
  - name: NEXTAUTH_URL
    value: "https://myapp.in"
  - name: DATABASE_URL
    value: "postgresql://appuser:changeme@db.internal:5432/myappdb?sslmode=require"
  - name: NEXTAUTH_SECRET
    value: "replace-with-your-base64-secret"
  - name: GOOGLE_CLIENT_ID
    value: "replace-with-your-client-id"
  - name: GOOGLE_CLIENT_SECRET
    value: "replace-with-your-secret"
```

> ⚠️ **Security:** Secrets in plain-text values files are fine for getting started, but before you go to production move them to Kubernetes Secrets or AWS Secrets Manager and reference them from there. Plain text in a git repo is a liability even in a private repo.

---

## Part 7 — The Main App Pipeline

This is the root pipeline in your `app-repo`. It orchestrates three sequential stages: Version → Docker → Deploy. The Deploy stage only runs on `main` — feature branches build and version but do not deploy.

### File Structure in `app-repo`

    app-repo/
        Dockerfile
        GitVersion.yaml
        azure-pipelines.yml
        azure-pipelines-templates/
            version.yaml
            docker.yaml
            deploy.yaml

### `GitVersion.yaml`

GitVersion reads your git history and calculates a semantic version automatically. No tags, no manual bumping.

```yaml
mode: ContinuousDelivery
assembly-versioning-scheme: MajorMinorPatch
update-build-number: false

branches:
  main:
    regex: ^main$
    label: ""
    increment: Patch
    is-mainline: true
  feature:
    regex: ^feature[/_]
    label: feature
    increment: Minor
    source-branches: ["main"]
  pull-request:
    regex: ^(pull|pull\-requests|pr)[/-]
    label: pr
    increment: Inherit
```

**How versions are calculated:**

* Push to `main`: `1.0.4` → `1.0.5` (patch increments automatically)
* Push to `feature/login-page`: `1.1.0-feature.87` (minor increment + pre-release label + build ID)

This means your Docker image tags are always meaningful and traceable — `1.0.5` tells you exactly which commit is running in production.

### `azure-pipelines.yml` — Root Pipeline

```yaml
trigger:
  branches:
    include:
      - main
      - feature/*

variables:
  - group: myapp-vars
  - name: imageRepository
    value: myapp
  - name: chartRepoName
    value: myapp-helm

resources:
  repositories:
    - repository: helm-release
      type: git
      name: MyApp/helm-release      ## format: ProjectName/RepoName
      ref: main

stages:

  - stage: Version
    displayName: "Generate Version"
    jobs:
      - template: azure-pipelines-templates/version.yaml

  - stage: Docker
    displayName: "Build and Push Docker Image"
    dependsOn: Version
    variables:
      FINAL_VERSION: $[ stageDependencies.Version.VersionJob.outputs['SetVersion.FINAL_VERSION'] ]
    jobs:
      - job: DockerJob
        pool:
          vmImage: ubuntu-latest
        steps:
          - checkout: self
          - template: azure-pipelines-templates/docker.yaml
            parameters:
              serviceName: $(imageRepository)
              dockerfile: Dockerfile
              dockerContext: $(Build.SourcesDirectory)
              imageTag: $(FINAL_VERSION)

  - stage: Deploy
    displayName: "Deploy to Dev"
    dependsOn:
      - Docker
      - Version
    condition: and(succeeded('Docker'), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    variables:
      FINAL_VERSION: $[ stageDependencies.Version.VersionJob.outputs['SetVersion.FINAL_VERSION'] ]
    jobs:
      - template: azure-pipelines-templates/deploy.yaml
        parameters:
          environment: dev
          helmPath: myapp-testing
          namespace: myapp-testing
          chartRepoName: $(chartRepoName)
          imageTag: $(FINAL_VERSION)
```

> 📌 **Remember:** The `resources.repositories` block uses `ProjectName/RepoName` format — not just the repo name. If your Azure DevOps project is called `MyApp` and the repo is `helm-release`, write `MyApp/helm-release`. Getting this wrong causes a `repository not found` error that is confusing to debug.

### `azure-pipelines-templates/version.yaml`

This template installs GitVersion, runs it against your repo, then computes `FINAL_VERSION` and outputs it as a pipeline variable for downstream stages.

```yaml
jobs:
- job: VersionJob
  displayName: "Generate Semantic Version"
  pool:
    vmImage: ubuntu-latest
  steps:
  - checkout: self
    clean: true
    fetchDepth: 0    ## GitVersion needs full history — shallow clone breaks it

  - task: gitversion-setup@4
    displayName: "Install GitVersion"
    inputs:
      versionSpec: '6.x'

  - task: gitversion-execute@4
    displayName: "Run GitVersion"
    inputs:
      useConfigFile: true
      configFilePath: GitVersion.yaml

  - script: |
      set -e
      BRANCH="$(Build.SourceBranch)"
      MMP="$(GITVERSION_MAJORMINORPATCH)"
      PRE="$(GITVERSION_PRERELEASELABELWITHDASH)"
      if [[ "$BRANCH" == "refs/heads/main" ]]; then
        FINAL_VERSION="${MMP}"
      else
        FINAL_VERSION="${MMP}${PRE}.$(Build.BuildId)"
      fi
      echo "Computed version: $FINAL_VERSION"
      echo "##vso[task.setvariable variable=FINAL_VERSION;isOutput=true]$FINAL_VERSION"
    displayName: "Compute and Export FINAL_VERSION"
    name: SetVersion
```

The `##vso[task.setvariable ...]` line is Azure DevOps syntax for setting an output variable that other stages can consume. The `name: SetVersion` on the script step is how downstream stages reference it: `stageDependencies.Version.VersionJob.outputs['SetVersion.FINAL_VERSION']`.

### `azure-pipelines-templates/docker.yaml`

A reusable template called by the Docker stage. Logs in to ECR, builds the image with `NEXTAUTH_URL` injected as a build arg, tags it with the semantic version, and pushes.

```yaml
parameters:
  serviceName: ""
  dockerfile: ""
  dockerContext: ""
  imageTag: ""

steps:
- task: AWSShellScript@1
  displayName: "Build and Push Docker Image"
  inputs:
    awsCredentials: 'aws-cicd-connection'
    regionName: $(AWS_REGION)
    scriptType: inline
    inlineScript: |
      set -euo pipefail

      ## Authenticate to ECR
      aws ecr get-login-password --region $(AWS_REGION) \
        | docker login --username AWS --password-stdin $(ECR_REPO_URI)

      ## Build with only the build-time arg injected
      docker build \
        --build-arg NEXTAUTH_URL=$(NEXTAUTH_URL) \
        -t $(ECR_REPO_URI)/${{ parameters.serviceName }}:${{ parameters.imageTag }} \
        -f ${{ parameters.dockerfile }} \
        ${{ parameters.dockerContext }}

      ## Push to ECR
      docker push $(ECR_REPO_URI)/${{ parameters.serviceName }}:${{ parameters.imageTag }}
```

### `azure-pipelines-templates/deploy.yaml`

The most involved template. It installs `kubectl`, `helm`, and `helmfile` on the pipeline agent (they are not pre-installed on Microsoft-hosted agents). It then queries ECR for the latest chart version, applies the namespace, and runs `helmfile apply` to deploy or upgrade the release. Finally, it watches the rollout and fails the pipeline if the pod does not become ready within 5 minutes.

```yaml
parameters:
  environment: ""
  helmPath: ""
  namespace: ""
  chartRepoName: ""
  imageTag: ""

jobs:
- job: DeployJob
  displayName: "Deploy to ${{ parameters.environment }}"
  pool:
    vmImage: ubuntu-latest
  steps:
  - checkout: self
  - checkout: helm-release     ## checks out both repos side by side

  - task: AWSShellScript@1
    displayName: "Helmfile Deploy to EKS"
    inputs:
      awsCredentials: 'aws-cicd-connection'
      regionName: $(AWS_REGION)
      scriptType: inline
      inlineScript: |
        set -euo pipefail

        ## Configure kubectl to talk to your EKS cluster
        aws eks update-kubeconfig \
          --name "$(EKS_CLUSTER_NAME)" \
          --region "$(AWS_REGION)"

        ## Install kubectl (not pre-installed on ubuntu-latest)
        curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
        sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

        ## Install Helm
        curl -sSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
        helm plugin install https://github.com/databus23/helm-diff || true  ## needed by helmfile

        ## Install Helmfile
        HELMFILE_VERSION="0.158.1"
        curl -sSL -o helmfile.tar.gz \
          "https://github.com/helmfile/helmfile/releases/download/v${HELMFILE_VERSION}/helmfile_${HELMFILE_VERSION}_linux_amd64.tar.gz"
        tar -xzf helmfile.tar.gz
        chmod +x helmfile
        sudo mv helmfile /usr/local/bin/helmfile

        ## ECR login for Helm OCI chart pull
        aws ecr get-login-password --region "$(AWS_REGION)" \
          | helm registry login "$(ECR_REPO_URI)" --username AWS --password-stdin

        ## Get the latest chart version from ECR automatically
        LATEST_CHART_VERSION=$(
          aws ecr list-images \
            --repository-name myapp-helm/myapp-testing \
            --region "$(AWS_REGION)" \
            --query "imageIds[].imageTag" \
            --output text \
          | tr "\t" "\n" \
          | grep -E "^[0-9]+\.[0-9]+\.[0-9]+$" \   ## filter semantic version tags only
          | sort -V \                                  ## sort by version (not lexicographic)
          | tail -1                                    ## take the highest
        )
        echo "Deploying chart version: $LATEST_CHART_VERSION"

        ## Ensure the namespace exists before Helm tries to deploy into it
        kubectl apply -f "$(Build.SourcesDirectory)/helm-release/${{ parameters.helmPath }}/namespace.yaml"

        ## Run helmfile apply — this creates or upgrades the Helm release
        cd "$(Build.SourcesDirectory)/helm-release/${{ parameters.helmPath }}"
        helmfile -e ${{ parameters.environment }} \
          --state-values-set CHART_VERSION="$LATEST_CHART_VERSION" \
          --state-values-set BUILD_ID="${{ parameters.imageTag }}" \
          apply

        ## Verify the pod comes up healthy within 5 minutes
        kubectl rollout status deployment/myapp-testing \
          -n ${{ parameters.namespace }} \
          --timeout=300s
```

**Why `helmfile apply` instead of `helm upgrade --install`?**

Helmfile is a wrapper that lets you manage multiple Helm releases, layer multiple values files per environment, and track state across environments. It is the standard for teams that deploy to more than one environment (dev, staging, prod). `helmfile apply` is idempotent — it diffs the current state against desired state and only changes what is needed.

---

## Part 8 — Registering the Main Pipeline

1. Go to **Pipelines → New pipeline**
2. Select **Azure Repos Git**
3. Select `app-repo`
4. Select **Existing Azure Pipelines YAML file**
5. Path: `/azure-pipelines.yml`
6. Click **Save** (not Run)
7. Grant the pipeline access to the `myapp-vars` variable group when prompted

The pipeline triggers automatically on the next push to `main` or any `feature/*` branch.

---

## Part 9 — Overall Flow Diagram

Here is the complete flow from a `git push` to a running pod:

    Developer pushes to main
        |
        v
    azure-pipelines.yml triggers automatically
        |
        +-- Stage 1: Version
        |       GitVersion.yaml is read
        |       Semantic version calculated: e.g. 1.0.5
        |       FINAL_VERSION output for next stages
        |
        +-- Stage 2: Docker (depends on Version)
        |       Logs in to ECR
        |       Builds image with NEXTAUTH_URL as build arg
        |       Tags: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp:1.0.5
        |       Pushes to ECR
        |
        +-- Stage 3: Deploy (main branch only, depends on Docker + Version)
                Checks out app-repo AND helm-release repo
                Installs kubectl, helm, helmfile on the agent
                Logs in to ECR for Helm OCI pull
                Queries ECR for latest chart version
                Applies namespace.yaml to EKS
                Runs: helmfile -e dev apply
                    -> pulls chart from ECR
                    -> merges values.yaml + dev.values.yaml
                    -> sets image.tag = 1.0.5
                    -> helm upgrade --install in EKS
                Pod starts with all secrets as env vars
                kubectl rollout status verifies pod is healthy

---

## Part 10 — Daily Workflow

### Deploy a code change

```bash
git add .
git commit -m "feat: add user profile page"
git push origin main
## Pipeline triggers automatically: Version -> Docker -> Deploy
## New version (e.g. 1.0.6) is live in ~8-12 minutes
```

### Work on a feature without deploying

```bash
git checkout -b feature/payment-integration
## Make changes
git push origin feature/payment-integration
## Pipeline runs Version + Docker stages (builds image 1.1.0-feature.123)
## Deploy stage is skipped on feature branches
```

### Update an environment variable without rebuilding

Go to `helm-release` repo in Azure DevOps → edit `dev.values.yaml` → commit to `main`. Then manually run the main pipeline from **Pipelines → Run pipeline**. The new env var is live without a Docker rebuild because Helmfile just upgrades the release with the same image tag.

### Roll back to a previous version

```bash
## See all previous Helm releases
helm history myapp-testing -n myapp-testing

## Roll back to revision 3
helm rollback myapp-testing 3 -n myapp-testing
```

### Update the Helm chart

Edit templates in `helm-charts` repo → bump `version` in `Chart.yaml` (e.g. `0.1.0` → `0.2.0`) → commit to `main`. The chart pipeline pushes the new version to ECR. The next deploy pipeline run picks it up automatically via the ECR query — no changes needed in `helm-release`.

---

## Part 11 — Go-Live Checklist

### Verify EKS Deployment

```bash
## Update local kubeconfig
aws eks update-kubeconfig --region ap-south-1 --name myapp-cluster

## Pod should be Running, 0 restarts
kubectl get pods -n myapp-testing

## Helm release status should show: deployed
helm list -n myapp-testing

## Wait for the load balancer EXTERNAL-IP (can take 3-5 min)
kubectl get service -n ingress-nginx ingress-nginx-controller
```

### Point DNS

When `EXTERNAL-IP` shows an AWS ELB hostname:

```text
Type:   CNAME
Name:   @  (or myapp)
Value:  abc123def456.ap-south-1.elb.amazonaws.com
TTL:    3600
```

### Update Google OAuth Redirect URI

**Google Cloud Console → APIs & Services → Credentials → Your OAuth 2.0 Client → Authorised redirect URIs → Add:**

```
https://myapp.in/api/auth/callback/google
```

---

## Part 12 — Troubleshooting Reference

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| `endpoint does not exist` | `endpoint:` field in pipeline referencing a different-project repo | Remove `endpoint:` — not needed for same-project repos |
| `AWSShellScript task not found` | AWS Toolkit extension not installed | Org Settings → Extensions → install AWS Toolkit for Azure DevOps |
| `gitversion-setup@4 task not found` | GitTools extension not installed | Org Settings → Extensions → install GitTools |
| `Get Latest Chart Version` fails | Wrong ECR repo name | Must be full nested path: `myapp-helm/myapp-testing` |
| `ImagePullBackOff` on pod | Node IAM role missing ECR policy | Attach `AmazonEC2ContainerRegistryReadOnly` to the EKS node role |
| `CrashLoopBackOff` on pod | Wrong env var in `dev.values.yaml` | `kubectl logs <pod-name> -n myapp-testing` |
| Ingress `ADDRESS` empty | Nginx controller not installed or load balancer still provisioning | Wait 3-5 min; if still empty, install nginx ingress controller |
| Load balancer stuck `<pending>` | Subnets not tagged for ELB | Tag subnets with `kubernetes.io/role/elb=1` |
| Google login fails after deploy | Redirect URI not registered | Add `https://myapp.in/api/auth/callback/google` to OAuth client |
| Version stage reads `0.0.0` | `fetchDepth: 0` missing | Add `fetchDepth: 0` to the checkout step in `version.yaml` |
| Feature branch deploys to prod | `condition:` missing on Deploy stage | Add `eq(variables['Build.SourceBranch'], 'refs/heads/main')` |

---

## Summary — What You Built and Why It Works This Way

Three repos instead of one is the key architectural decision here. **App repo** owns the application and drives the deploy. **Helm charts** owns the Kubernetes resource definitions and versions them independently. **Helm release** owns the environment configs and can be edited without triggering a Docker rebuild.

This separation means a typo fix in a values file does not require building a new Docker image. A Kubernetes resource change does not require pushing new application code. And environment config changes (like rotating a secret) can be done by someone with repo access who has never touched the application code.

The automatic chart version discovery (querying ECR for the latest tag) means the deploy pipeline never needs a hardcoded chart version — it always picks up the newest chart pushed by the chart pipeline, without any manual coordination between the two pipelines.

GitVersion makes release management invisible. You commit and push. The pipeline figures out whether this is a patch, a pre-release, or something else based on which branch you pushed to. Your image tags in ECR are always human-readable version numbers, not opaque build IDs.

---

*Built and documented for engineering teams starting their DevOps journey from a blank Azure DevOps organisation. All values, account IDs, and domain names in this guide are placeholders — replace with your own before running any commands.*

