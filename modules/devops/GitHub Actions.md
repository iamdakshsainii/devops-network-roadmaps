---
title: "GitHub Actions"
slug: "github-actions"
tags: "github-actions, ci-cd, workflows, automation, devops-pipelines, yaml"
description: "Learn GitHub Actions - build automated CI/CD pipelines, run tests, deploy to cloud, and trigger workflows on every code push."
primaryKeyword: ""
---

## What is CI/CD and Why It Matters

Before we dive into GitHub Actions itself, you need to understand what problem it is solving. Every software team faces the same painful cycle — a developer writes code, manually runs tests, manually builds the app, manually copies files to a server, and hopes nothing breaks. This works when you have one developer and one server. It falls apart completely when you have a team of ten developers pushing code five times a day.

**CI/CD is the solution to this chaos.** CI stands for Continuous Integration — every time someone pushes code, automated tests run immediately to catch problems before they reach anyone else. CD stands for Continuous Delivery or Deployment — after tests pass, the code is automatically packaged and shipped to a server without anyone doing it manually.

The result is that instead of a stressful Friday afternoon deployment where everyone holds their breath, code goes out dozens of times a day with confidence. Bugs are caught within minutes of being introduced, not days later when they have caused real damage.

![CI/CD Pipeline Overview](https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?auto=format&fit=crop&w=800&q=80)

GitHub Actions is GitHub's built-in CI/CD platform. You do not need to set up a separate Jenkins server, pay for CircleCI, or learn a different tool. Everything is configured in YAML files that live directly in your repository alongside your code. When something happens in your repo — a push, a pull request, a tag — GitHub spins up a fresh virtual machine, runs your instructions, and reports back.

Here is what a typical automated pipeline looks like:

```
Developer pushes code to GitHub
        ↓
GitHub Actions detects the push
        ↓
Spins up a fresh Ubuntu virtual machine
        ↓
Checks out your code
        ↓
Installs dependencies
        ↓
Runs linter (code style check)
        ↓
Runs unit tests
        ↓
Builds the application
        ↓
Deploys to server (if on main branch)
        ↓
Sends success/failure notification
```

All of that happens automatically, every single time, in the same order, with no human intervention. That is the power of CI/CD.

#### How GitHub Actions Compares to Alternatives

| Tool | Where It Runs | Setup Required | Free Tier | Config Format |
|---|---|---|---|---|
| GitHub Actions | GitHub's servers | Zero — built in | 2,000 min/month | YAML in repo |
| Jenkins | Your own server | High — self-hosted | Free but costly to host | Groovy DSL |
| CircleCI | CircleCI's servers | Low | 6,000 min/month | YAML |
| GitLab CI | GitLab's servers | Low | 400 min/month | YAML |
| Bitbucket Pipelines | Atlassian's servers | Low | 50 min/month | YAML |

For most teams using GitHub, GitHub Actions is the obvious first choice — it is already there, it is deeply integrated, and the free tier covers the vast majority of small to medium projects.

---

## Core Concepts — The Five Building Blocks

Understanding GitHub Actions means understanding five concepts. Everything else is just combinations of these five. Skip this section and the rest will not make sense. Learn it properly and everything clicks.

The five concepts build on each other like layers:

```
Workflow        (the whole automation — one YAML file)
    ↓
Event           (what triggers it to run)
    ↓
Job             (a group of steps that run together on one machine)
    ↓
Step            (one single task inside a job)
    ↓
Action          (a reusable pre-built step from the marketplace)
```

Think of a **Workflow** like a recipe book. An **Event** is someone deciding to cook. A **Job** is one chef working in the kitchen. **Steps** are the individual instructions in the recipe. **Actions** are pre-made ingredients you buy instead of making from scratch.

![GitHub Actions Concepts](https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?auto=format&fit=crop&w=800&q=80)

#### Workflow

A workflow is a YAML file stored in `.github/workflows/` inside your repository. One repo can have many workflow files — one for CI testing, one for deployment, one for automated releases. Each file is completely independent.

```yaml
# .github/workflows/my-workflow.yml
# This file defines one complete automation

name: My First Workflow    # shown in the GitHub UI

on: push                   # runs whenever code is pushed

jobs:
  my-job:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello!"
```

#### Event

An event is what causes a workflow to run. GitHub watches your repository for activity and fires the appropriate workflows when matching events occur.

```yaml
on: push                           # any push to any branch
on: pull_request                   # any pull request opened
on: [push, pull_request]           # either of these events
on:
  push:
    branches: [main]               # only pushes to main branch
on:
  schedule:
    - cron: '0 9 * * 1'            # every Monday at 9am
on:
  workflow_dispatch:               # manual button in GitHub UI
```

#### Job

A job is a set of steps that run together on the same machine. By default, multiple jobs in the same workflow run in parallel — at the same time. You can make jobs depend on each other using `needs`.

Each job gets a fresh, clean virtual machine. Nothing persists between jobs unless you explicitly share it via artifacts.

#### Step

A step is one single task inside a job. Steps run one after another, in order. If a step fails, by default the job stops and the remaining steps are skipped.

A step is either a `run` command (a shell command you write) or a `uses` action (a pre-built action from the marketplace).

#### Action

An action is a reusable, pre-built piece of automation that someone has packaged and shared. Instead of writing 30 lines of shell script to set up Node.js, you use `actions/setup-node@v4` — one line that handles everything correctly across all operating systems.

The GitHub Marketplace has over 20,000 actions. The most commonly used ones are maintained by GitHub itself and are completely free.

---

## Your First Workflow

The best way to learn GitHub Actions is to write one and watch it run. Let us build a real workflow from scratch, understand every line, and then make it do something useful.

Before writing anything, create the workflows directory. GitHub Actions will not find your files unless they are in exactly this location:

```bash
mkdir -p .github/workflows
```

The `-p` flag creates parent directories if they do not exist. Now create your first workflow file:

```yaml
# .github/workflows/hello.yml

name: Hello World                  # name shown in GitHub UI under Actions tab

on:                                # what triggers this workflow
  push:
    branches: [main]               # only run when pushing to main
  pull_request:
    branches: [main]               # also run on pull requests targeting main

jobs:
  say-hello:                       # job ID — you name this, can be anything
    runs-on: ubuntu-latest         # use GitHub's Ubuntu virtual machine

    steps:
      - name: Checkout code        # step 1 — download your repo onto the runner
        uses: actions/checkout@v4  # official GitHub action — always use this first

      - name: Print a message      # step 2 — run a shell command
        run: echo "Hello from GitHub Actions!"

      - name: Show some info       # step 3 — multiple commands with |
        run: |
          echo "Current directory: $(pwd)"
          echo "Files here:"
          ls -la
          echo "Node version: $(node --version)"
```

Now push this file to GitHub:

```bash
git add .github/workflows/hello.yml
git commit -m "Add Hello World workflow"
git push origin main
```

Go to your repository on GitHub, click the **Actions** tab, and you will see your workflow running. Click on it to see each step's output in real time. This is where you will spend a lot of time debugging — the logs show exactly what ran and what failed.

#### Reading the Workflow Run

When you open a workflow run in GitHub, you see:

```
Workflow Run
    ↓
say-hello (job)
    ↓
Set up job          (automatic — GitHub prepares the machine)
Checkout code       (your step 1)
Print a message     (your step 2)
Show some info      (your step 3)
Complete job        (automatic — cleanup)
```

Green checkmarks mean success. Red X means failure. Click any step to expand and see the full output. The step that turned red is where your problem is.

---

## Triggers — Controlling When Workflows Run

A trigger (called an `on` event) is what causes your workflow to start. Choosing the right trigger is important — trigger too broadly and you waste compute minutes on unnecessary runs. Trigger too narrowly and automation does not kick in when you need it.

Understanding triggers properly means you can build smart pipelines: run tests on every push, but only deploy on pushes to main, and run cleanup jobs every night at midnight.

![Workflow Triggers](https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=800&q=80)

#### Push and Pull Request — The Most Common Triggers

```yaml
on:
  push:
    branches: [main, develop]      # only these branches trigger the workflow
    paths:                         # only trigger if these paths changed
      - 'src/**'                   # any file inside src/
      - 'package.json'             # or package.json specifically
    tags:
      - 'v*'                       # trigger on version tags like v1.0.0, v2.3.1

  pull_request:
    branches: [main]               # PRs targeting main
    types: [opened, synchronize]   # when PR is opened or new commits pushed to it
```

The `paths` filter is extremely useful — if you have a monorepo with frontend and backend, you can trigger the frontend pipeline only when frontend files change.

#### Schedule — Time-Based Triggers

```yaml
on:
  schedule:
    - cron: '0 9 * * 1'            # Monday at 9am UTC
    - cron: '0 0 * * *'            # every day at midnight
    - cron: '*/15 * * * *'         # every 15 minutes
```

Cron format is five fields: `minute hour day-of-month month day-of-week`. Use [crontab.guru](https://crontab.guru) to build and verify cron expressions without memorising the syntax.

Common uses for scheduled triggers: nightly database backups, weekly dependency update checks, daily health check reports.

#### Manual Trigger — Run From the GitHub UI

```yaml
on:
  workflow_dispatch:               # adds a "Run workflow" button in GitHub UI
    inputs:
      environment:
        description: 'Which environment to deploy to'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]
      run_tests:
        description: 'Run tests before deploying'
        type: boolean
        default: true
```

With `workflow_dispatch`, you get a button in the Actions tab that lets you manually trigger the workflow and fill in parameters. This is perfect for one-off deployment runs or maintenance tasks.

---

## Jobs, Runners and Parallelism

A job is where the actual work happens. Each job runs on its own fresh virtual machine called a runner. Understanding how jobs work — how they run in parallel, how to make them depend on each other, and how to share data between them — is what lets you build efficient pipelines.

The key mental model: every job is completely isolated. When job A finishes, everything it created (files, installed packages, environment variables) is gone. Job B starts from a completely clean machine. This is intentional — it makes pipelines predictable and reproducible.

#### Runner Types

GitHub provides free hosted runners. You pick which one to use with `runs-on`:

```yaml
jobs:
  my-job:
    runs-on: ubuntu-latest         # Ubuntu (most common, fastest, cheapest)

  windows-test:
    runs-on: windows-latest        # Windows Server (10x more expensive per minute)

  mac-test:
    runs-on: macos-latest          # macOS (10x more expensive per minute)
```

Use `ubuntu-latest` for everything unless you specifically need to test on Windows or macOS. It is faster, has more pre-installed tools, and costs the same as the free tier gives you more minutes for.

#### Parallel Jobs — Run Multiple Things at Once

By default, jobs in the same workflow run in parallel. This is one of the biggest time-savers in GitHub Actions:

```yaml
jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test              # runs at the same time as the jobs below

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run lint          # runs in parallel with unit-tests

  type-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run type-check    # also runs in parallel
```

All three jobs start simultaneously. If your tests take 3 minutes, your lint takes 1 minute, and your type-check takes 2 minutes — the whole pipeline finishes in 3 minutes, not 6.

### Job Dependencies — Controlling Order

Sometimes jobs must run in sequence. You would not want to deploy if tests have failed. Use `needs` to create dependencies:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: test                    # build waits for test to pass
    steps:
      - uses: actions/checkout@v4
      - run: npm run build

  deploy:
    runs-on: ubuntu-latest
    needs: [test, build]           # deploy waits for BOTH test AND build
    steps:
      - run: echo "Deploying..."
```

The execution flow looks like:

```
test -----> build -----> deploy
```

If `test` fails, `build` and `deploy` are automatically skipped. You never deploy broken code.

### Matrix Builds — Test Across Multiple Versions

Matrix builds let you run the same job multiple times with different inputs simultaneously. Instead of writing three separate jobs for Node.js 18, 20, and 22, you write one job with a matrix:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]  # creates 3 parallel jobs

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - run: npm ci && npm test
```

This creates three parallel jobs — one for each Node version — and all three run simultaneously. If your tests pass on 18 and 20 but fail on 22, you know exactly which version has the problem.

You can combine multiple dimensions:

```yaml
strategy:
  matrix:
    node-version: [18, 20]
    os: [ubuntu-latest, windows-latest]
    # Creates 4 jobs: ubuntu+18, ubuntu+20, windows+18, windows+20
```

---

## Environment Variables and Secrets

Every real pipeline needs configuration values — API keys, database URLs, deployment targets, feature flags. GitHub Actions has a clear system for handling these, and understanding the difference between variables and secrets is essential for both security and functionality.

The core rule is simple: **anything sensitive goes in Secrets, anything non-sensitive goes in Variables**. Secrets are encrypted and never shown in logs. Variables are plain text and visible in logs.

#### Setting Variables in Workflows

Variables can be set at three levels — workflow level (available to all jobs), job level (available to all steps in that job), or step level (available only to that specific step):

```yaml
env:
  APP_NAME: myapp                  # workflow level — all jobs can use this
  NODE_ENV: production

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      DEPLOY_DIR: /opt/myapp       # job level — only this job

    steps:
      - name: Build
        env:
          BUILD_MODE: production   # step level — only this step
        run: |
          echo "App: $APP_NAME"
          echo "Deploy to: $DEPLOY_DIR"
          echo "Build mode: $BUILD_MODE"
```

GitHub also provides automatic variables you can always use:

```yaml
run: |
  echo "Repository: $GITHUB_REPOSITORY"     # org/repo-name
  echo "Branch: $GITHUB_REF_NAME"           # main, develop, etc.
  echo "Commit SHA: $GITHUB_SHA"            # full commit hash
  echo "Run number: $GITHUB_RUN_NUMBER"     # increments each run
  echo "Actor: $GITHUB_ACTOR"               # who triggered the run
```

#### Secrets — Storing Sensitive Values

Secrets are stored encrypted in GitHub and injected into workflows at runtime. You can never read a secret's value after storing it — only overwrite it. GitHub automatically redacts secret values from workflow logs even if you accidentally print them.

Add secrets via the GitHub UI: **Repository → Settings → Secrets and variables → Actions → New repository secret**

Or via GitHub CLI:

```bash
gh secret set API_KEY --body "your-secret-value-here"
gh secret set DATABASE_URL --body "postgres://user:pass@host:5432/db"
gh secret list                     # shows names only, never values
```

Use secrets in workflows with the `${{ secrets.SECRET_NAME }}` syntax:

```yaml
steps:
  - name: Login to Docker Hub
    uses: docker/login-action@v3
    with:
      username: ${{ secrets.DOCKERHUB_USERNAME }}
      password: ${{ secrets.DOCKERHUB_TOKEN }}

  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
      aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      aws-region: us-east-1
```

### Environments — Approval Gates for Deployment

An environment is a named deployment target (staging, production) that can have its own secrets and require manual approval before a job runs against it. This is how you prevent someone accidentally deploying to production without a review.

Set up environments in **Repository → Settings → Environments**. Add required reviewers — those people will receive an email and must click Approve before the deployment job starts.

```yaml
jobs:
  deploy-production:
    runs-on: ubuntu-latest
    environment: production        # requires approval from configured reviewers
    steps:
      - run: ./deploy-prod.sh
```

When this job runs, it pauses and sends approval requests. The job will not proceed until someone with permission clicks Approve in the GitHub UI.

---

## Building Real Pipelines

Now that you understand the building blocks, let us put them together into pipelines you would actually use in a real project. These are the patterns that cover 90% of real-world use cases.

![Real CI/CD Pipeline](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

### Complete CI Pipeline — Test, Lint, Build

This is the pipeline you set up for every project. It runs on every push and every pull request, giving you immediate feedback on whether the code is healthy:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality:
    name: Code Quality
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4   # always first — gets your code onto the runner

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'              # cache node_modules between runs (speeds things up)

      - name: Install dependencies
        run: npm ci                 # npm ci is faster and stricter than npm install
                                    # it uses package-lock.json exactly, no surprises

      - name: Lint
        run: npm run lint           # fail here if code style is wrong

      - name: Type check
        run: npm run type-check     # fail here if TypeScript types are wrong

      - name: Tests
        run: npm test -- --coverage # run tests and generate coverage report

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: quality                  # only build if quality checks passed

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npm run build

      - name: Save build output
        uses: actions/upload-artifact@v4   # save the built files for later jobs
        with:
          name: build-output
          path: dist/
          retention-days: 7               # keep for 7 days then auto-delete
```

### Docker Build and Push Pipeline

When your app is containerised, you need to build the Docker image and push it to a registry every time you release. This pipeline does that automatically on every version tag:

```yaml
# .github/workflows/docker.yml
name: Docker Build and Push

on:
  push:
    tags: ['v*.*.*']               # only triggers on tags like v1.0.0, v2.3.1

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3   # enables advanced build features

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Extract version from tag
        id: meta
        uses: docker/metadata-action@v5        # reads the git tag and creates image tags
        with:
          images: myorg/myapp
          tags: |
            type=semver,pattern={{version}}    # v1.2.3 → myorg/myapp:1.2.3
            type=semver,pattern={{major}}.{{minor}}  # also tags as 1.2

      - name: Build and push image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha                 # use GitHub's cache for Docker layers
          cache-to: type=gha,mode=max          # save layers to cache after build
```

### Deploy to a Server Pipeline

This is the most common deployment pattern — SSH into your server and run deployment commands:

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]               # deploy automatically on every merge to main

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production        # requires manual approval

    steps:
      - uses: actions/checkout@v4

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}     # your server's IP address
          username: ubuntu
          key: ${{ secrets.SSH_PRIVATE_KEY }}  # your SSH private key
          script: |
            cd /opt/myapp
            git pull origin main
            npm ci --production
            pm2 restart myapp                  # restart the app process
            echo "Deployment complete"
```

---

## Caching and Artifacts

Two features make your pipelines dramatically faster and more useful — caching and artifacts. They are related but solve different problems. Caching makes repeated runs faster by saving files between runs. Artifacts save the output of a job so other jobs or humans can use it.

#### Caching Dependencies

Every time a job runs on a fresh machine, it has to download all your dependencies from scratch. For a Node.js project with hundreds of packages, this can take 2-3 minutes. Caching saves those downloads and restores them in seconds on the next run:

```yaml
steps:
  - uses: actions/cache@v4
    with:
      path: ~/.npm                 # where npm stores its download cache
      key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
      # the key includes a hash of your lock file
      # if package-lock.json changes, the cache is invalidated automatically
      restore-keys: |
        ${{ runner.os }}-npm-      # fallback — use any npm cache if exact match not found
```

Most languages have their own cache location. Common ones:

```yaml
# Python
path: ~/.cache/pip
key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}

# Ruby
path: vendor/bundle
key: ${{ runner.os }}-gems-${{ hashFiles('Gemfile.lock') }}

# Go
path: ~/go/pkg/mod
key: ${{ runner.os }}-go-${{ hashFiles('go.sum') }}
```

`actions/setup-node`, `actions/setup-python` and similar setup actions have a built-in `cache` option that handles this automatically — use that instead of manual caching when possible:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'                   # handles all caching automatically
```

#### Passing Files Between Jobs — Artifacts

Because jobs run on separate machines, you cannot directly pass files between them. Artifacts solve this — one job uploads a file to GitHub's storage, another job downloads it:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.get-version.outputs.value }}   # pass a string value

    steps:
      - uses: actions/checkout@v4
      - run: npm run build

      - name: Get version number
        id: get-version
        run: echo "value=$(cat package.json | jq -r .version)" >> $GITHUB_OUTPUT

      - name: Upload built files
        uses: actions/upload-artifact@v4
        with:
          name: built-app
          path: dist/              # upload everything in dist/
          retention-days: 7

  deploy:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Download built files
        uses: actions/download-artifact@v4
        with:
          name: built-app
          path: dist/              # download back to dist/ on this machine

      - name: Get version
        run: echo "Deploying version ${{ needs.build.outputs.version }}"

      - run: ./deploy.sh dist/
```

---

## Reusable Workflows and Actions

As your organisation grows, you will find yourself copying the same workflow code across dozens of repositories. Reusable workflows solve this — define a workflow once, call it from any other workflow. This is how you enforce consistency across your entire organisation.

Think of reusable workflows like functions in programming. Instead of copying and pasting the same 50 lines of deployment code into every repo's workflow, you write it once and call it with a single line.

### Creating a Reusable Workflow

A workflow becomes reusable by adding `workflow_call` as a trigger:

```yaml
# .github/workflows/reusable-deploy.yml
name: Reusable Deploy Workflow

on:
  workflow_call:                   # this makes the workflow callable from other workflows
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: string
      app-version:
        required: false
        type: string
        default: 'latest'
    secrets:
      deploy-key:
        required: true             # caller must provide this secret

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - run: echo "Deploying ${{ inputs.app-version }} to ${{ inputs.environment }}"
      - run: ./deploy.sh
        env:
          DEPLOY_KEY: ${{ secrets.deploy-key }}
```

### Calling a Reusable Workflow

```yaml
# .github/workflows/production-deploy.yml
name: Production Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml   # reference the reusable workflow
    with:
      environment: production
      app-version: ${{ github.sha }}
    secrets:
      deploy-key: ${{ secrets.PROD_DEPLOY_KEY }}
```

### Creating a Custom Action

When a reusable workflow is too heavy, a custom action is lighter — it is a single reusable step rather than an entire workflow. This example creates a Slack notification action:

```yaml
# .github/actions/notify-slack/action.yml
name: Notify Slack
description: Send a message to a Slack channel

inputs:
  webhook-url:
    description: 'Slack webhook URL'
    required: true
  message:
    description: 'Message to send'
    required: true
    default: 'Deployment complete'
  status:
    description: 'success or failure'
    required: false
    default: 'success'

runs:
  using: composite
  steps:
    - name: Send Slack message
      shell: bash
      run: |
        curl -X POST "${{ inputs.webhook-url }}" \
          -H "Content-type: application/json" \
          -d "{\"text\": \"${{ inputs.status }}: ${{ inputs.message }}\"}"
```

Use it in any workflow:

```yaml
- name: Notify team
  uses: ./.github/actions/notify-slack
  with:
    webhook-url: ${{ secrets.SLACK_WEBHOOK }}
    message: "Version ${{ github.sha }} deployed to production"
    status: success
```

---

## Practical Tips and Best Practices

These are the things that make the difference between a workflow that kind of works and one that is reliable, fast, and safe. These come from real experience — the mistakes people make and the patterns that work.

![DevOps Best Practices](https://images.unsplash.com/photo-1555949963-ff9fe0c870eb?auto=format&fit=crop&w=800&q=80)

#### Use Minimal Permissions

By default, the `GITHUB_TOKEN` (an automatic token GitHub gives every workflow) has broad read/write permissions. Restrict it to only what your workflow actually needs:

```yaml
permissions:
  contents: read                   # can read repo files
  packages: write                  # can push to GitHub Container Registry
  # everything else is implicitly denied
```

This limits the damage if someone injects malicious code into your workflow.

#### Cancel Old Runs When New Ones Start

When you push twice in quick succession, you do not need both CI runs. Cancel the old one automatically:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true         # cancel the previous run for this branch
```

This saves compute minutes and keeps your pipeline queue clean.

#### Conditional Steps

Not every step should run every time. Use `if` to control when steps execute:

```yaml
steps:
  - name: Deploy to production
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    run: ./deploy-prod.sh
    # only runs on pushes to main, not on PRs or other branches

  - name: Send failure alert
    if: failure()                  # only runs if a previous step failed
    run: ./send-alert.sh
    # use this for cleanup or notifications on failure

  - name: Always cleanup
    if: always()                   # runs even if the workflow failed
    run: ./cleanup-temp-files.sh
```

#### Keep Secrets Out of Logs

GitHub automatically redacts known secrets from logs, but be careful:

```yaml
# Never do this — even if GitHub redacts it, it is bad practice
- run: echo "My API key is ${{ secrets.API_KEY }}"

# Do this instead — pass secrets as environment variables to scripts
- name: Deploy
  env:
    API_KEY: ${{ secrets.API_KEY }}  # available as $API_KEY in the script
  run: ./deploy.sh                   # deploy.sh reads $API_KEY from environment
```

#### Debugging Failed Workflows

When something fails and you cannot figure out why:

```yaml
- name: Debug — show environment
  run: |
    echo "=== Environment variables ==="
    env | sort
    echo "=== Directory contents ==="
    ls -la
    echo "=== Current user ==="
    whoami

- name: Debug — show GitHub context
  env:
    CONTEXT: ${{ toJson(github) }}   # convert the github context to JSON
  run: echo "$CONTEXT"               # print all GitHub context variables
```

---

## Quick Reference

### 

#### Most Used Actions

| Action | What It Does | Example |
|---|---|---|
| `actions/checkout@v4` | Clone your repo onto the runner | Always use as first step |
| `actions/setup-node@v4` | Install Node.js | `node-version: '20'` |
| `actions/setup-python@v5` | Install Python | `python-version: '3.11'` |
| `actions/upload-artifact@v4` | Save files for later jobs | `path: dist/` |
| `actions/download-artifact@v4` | Retrieve saved files | `name: build-output` |
| `actions/cache@v4` | Cache dependencies | `path: ~/.npm` |
| `docker/login-action@v3` | Log into Docker Hub | Use with secrets |
| `docker/build-push-action@v5` | Build and push Docker image | Full Docker CI |
| `appleboy/ssh-action@v1` | SSH into a server and run commands | Server deployment |

#### Common Patterns

| Goal | Pattern |
|---|---|
| Run on push to main only | `on: push: branches: [main]` |
| Run on any pull request | `on: pull_request` |
| Run every night at 2am | `on: schedule: - cron: '0 2 * * *'` |
| Only deploy if tests pass | Use `needs: test` on deploy job |
| Test on multiple Node versions | Use `strategy: matrix:` |
| Require manual approval | Use `environment: production` |
| Cancel duplicate runs | Use `concurrency:` with `cancel-in-progress: true` |
| Pass files between jobs | Use `upload-artifact` and `download-artifact` |
| Share a string between jobs | Use `outputs:` and `$GITHUB_OUTPUT` |

#### Workflow Syntax Cheat Sheet

```yaml
name: Workflow Name

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: '0 9 * * 1'

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  GLOBAL_VAR: value

jobs:
  job-name:
    runs-on: ubuntu-latest
    environment: production
    needs: [other-job]
    permissions:
      contents: read
    env:
      JOB_VAR: value
    outputs:
      my-output: ${{ steps.my-step.outputs.value }}

    strategy:
      matrix:
        version: [18, 20, 22]

    steps:
      - uses: actions/checkout@v4

      - name: Step name
        id: my-step
        if: github.ref == 'refs/heads/main'
        env:
          STEP_VAR: ${{ secrets.MY_SECRET }}
        run: |
          echo "Running..."
          echo "value=result" >> $GITHUB_OUTPUT

      - name: Use an action
        uses: some/action@v1
        with:
          input-name: value
```

---

## What Comes Next

GitHub Actions is not the end of your CI/CD journey — it is the entry point. Once you are comfortable with workflows, here is where things go next:

```
GitHub Actions (you are here)
        ↓
Docker in CI/CD
   Build images, push to registry, deploy containers automatically

        ↓
Kubernetes Deployments
   Roll out new versions to K8s clusters from your pipeline
   kubectl set image, helm upgrade, ArgoCD GitOps

        ↓
Infrastructure as Code in Pipelines
   Run Terraform plan on PRs, apply on merge to main
   Never touch infrastructure manually again

        ↓
Advanced Security
   SAST scanning, secret detection, dependency auditing
   OIDC authentication — no long-lived credentials anywhere
```

Every tool in DevOps integrates with CI/CD. GitHub Actions is your glue layer — the thing that connects code changes to everything else. Master this and you have unlocked the automation mindset that makes modern DevOps work.

