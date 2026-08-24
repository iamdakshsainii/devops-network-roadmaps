---
title: "CI/CD and Deployment Strategies for Cloud Engineers"
slug: "cicd-cloud-engineering"
tags: "GITHUB-ACTIONS,CICD,BLUE-GREEN,CANARY-DEPLOYMENT,CODEDEPLOY,DEPLOYMENT-STRATEGY"
description: "Learn GitHub Actions, container and Terraform pipelines, and deployment strategies like blue-green and canary to ship changes safely and fast."
primaryKeyword: "ci cd for cloud engineers"
---

## Understanding Why Manual Deploys Do Not Scale

It is Friday, 6 PM at a company like Swiggy. An engineer SSHes into a production EC2 instance, pulls the latest code by hand, restarts the service, and hopes nothing breaks over the weekend. There is no record of what changed, no automated test ran before this went live, and if it breaks at 2 AM, the on-call engineer has to reconstruct what happened from memory.

This is the exact problem CI/CD exists to solve. Manual deploys have no consistent process, no repeatable verification step, and no fast way back to the last known-good version. **CI/CD** replaces that with an automated pipeline: every change is built, tested, and shipped the same way, every time, with a clear trail of what happened.

    Manual deploy                       CI/CD pipeline
    --------------                       ---------------
    SSH in, pull code by hand           Automated build on every push
    No consistent test step             Tests run the same way every time
    No record of what shipped           Full pipeline history and logs
    Rollback means "remember what to do" Rollback is a defined, repeatable step

> **Note:** This module assumes you already know Terraform's core workflow from the IaC module, and that you are comfortable with Docker images and basic AWS services like ECS, EC2, and Lambda at a conceptual level. This module does not re-teach those.

### What you should be able to do after this module

* Explain the real difference between continuous integration, continuous delivery, and continuous deployment
* Build a GitHub Actions workflow using jobs, steps, and runners
* Protect production deploys with GitHub Environments, required reviewers, and secrets
* Speed up a pipeline using matrix builds and caching
* Build a full container pipeline - build, scan, push, deploy - end to end
* Wire Terraform's plan/apply cycle into a pull request workflow with a manual approval gate
* Compare rolling, blue-green, canary, and immutable deployment strategies and choose correctly between them
* Implement blue-green deployment on EC2 with CodeDeploy, and canary deployment for Lambda

-

## Understanding CI vs CD vs Continuous Deployment

These three terms get used interchangeably, but they describe three different points on the same spectrum, and knowing which one your team actually practices matters for how much you can trust the pipeline.

### Continuous Integration - merging and verifying code constantly

**Continuous Integration (CI)** means every engineer merges code into a shared branch frequently, and an automated pipeline builds and tests it on every merge. The goal is catching integration problems early, while they are small and cheap to fix.

```text
Engineer pushes code -> pipeline builds -> pipeline runs tests -> pass/fail reported
```

### Continuous Delivery - always ready to ship, human decides when

**Continuous Delivery** extends CI one step further: every change that passes the pipeline is automatically packaged into a deployable artifact and is always in a releasable state. A human still decides when to actually release it.

### Continuous Deployment - every passing change ships automatically

**Continuous Deployment** removes the human decision entirely. Every change that passes the pipeline deploys straight to production with no manual approval step at all.

    CI                    Continuous Delivery         Continuous Deployment
    ------------------     ------------------------    ------------------------
    Build + test only      + always deployable          + deploys automatically
    Human deploys by hand  Human decides when to ship   No human gate at all

> 📌 **Remember:** Most real companies, including large ones like Zerodha and Razorpay, stop at continuous delivery, not continuous deployment. A manual approval gate before production is not a sign of an immature pipeline - for anything with real financial or safety consequences, a deliberate human checkpoint before production is usually the correct choice, not a limitation to eliminate.

> 🔴 **Common Mistake:** Calling any automated pipeline "CI/CD" without being specific about where on this spectrum it actually sits. A pipeline that only runs tests is CI. Claiming "we do continuous deployment" when a human actually clicks approve every time overstates what the system does and can mislead incident response planning.

-

## Understanding GitHub Actions Fundamentals

**GitHub Actions** is GitHub's built-in automation platform - it runs pipelines defined in YAML files whenever an event happens in your repository, like a push or a pull request.

### Workflows, jobs, and steps

A **workflow** is a YAML file describing an entire automated process, triggered by an event. A workflow contains one or more **jobs**, which run independently and, by default, in parallel. Each job contains **steps**, which run in order, one after another.

```yaml
name: build-and-test

on:
  push:
    branches: [main]   ## runs whenever code is pushed to main

jobs:
  test:
    runs-on: ubuntu-latest   ## the runner - see below
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

> **Note:** `uses` runs a pre-built, reusable action from GitHub's marketplace - `actions/checkout@v4` is the standard action for pulling your repository's code into the runner. `run` executes a raw shell command directly. Most workflows mix both.

### Runners - where the workflow actually executes

A **runner** is the machine that executes your workflow's jobs. GitHub provides free hosted runners (`ubuntu-latest`, `windows-latest`, `macos-latest`), or you can register your own **self-hosted runner** for jobs that need specific hardware, network access to a private VPC, or lower cost at high volume.

```yaml
jobs:
  deploy:
    runs-on: self-hosted   ## runs on your own infrastructure, e.g. inside a VPC
```

> 💡 **Tip:** Start with GitHub-hosted runners. Only move to self-hosted runners once you have a concrete reason - needing private network access to internal resources, specific hardware, or cost savings at a scale where GitHub-hosted minutes get expensive.

### Jobs running in parallel vs in sequence

By default, every job in a workflow runs in parallel. Use `needs` to force a job to wait for another to finish first.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy:
    needs: test   ## waits for the test job to succeed before starting
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

> 🔴 **Common Mistake:** Forgetting `needs` and letting a deploy job run in parallel with the test job. Without it, a deploy can complete before the tests even finish, shipping broken code before the pipeline has told you it is broken.

-

## Understanding Secrets, Environments, and Approvals

### Storing secrets safely

**GitHub Secrets** store sensitive values - AWS credentials, API keys, database passwords - encrypted, and expose them to a workflow only as environment variables at runtime, never printed in logs by default.

```yaml
steps:
  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}   ## pulled from repo secrets
      aws-region: ap-south-1
```

> ⚠️ **Security:** Prefer OIDC federation over long-lived AWS access keys stored as secrets. With OIDC, GitHub Actions requests short-lived, scoped credentials directly from AWS for each run, so there is no static key sitting in your repository settings that could leak and remain valid indefinitely.

### GitHub Environments - naming and protecting a deploy target

A **GitHub Environment** represents a deploy target, like `staging` or `production`, and lets you attach protection rules and environment-specific secrets to it.

```yaml
jobs:
  deploy-prod:
    runs-on: ubuntu-latest
    environment: production   ## triggers any protection rules configured for "production"
    steps:
      - run: ./deploy.sh
```

### Required reviewers as a production gate

Configuring **required reviewers** on an environment means the job pauses and waits for a named person or team to click approve in GitHub's UI before it continues - the same human checkpoint continuous delivery relies on.

    Push to main
      |
      v
    test job runs
      |
      v
    deploy-staging (environment: staging, no reviewers)  --> runs immediately
      |
      v
    deploy-prod (environment: production, required reviewers)  --> PAUSED
      |
      v
    Reviewer clicks approve in GitHub UI
      |
      v
    deploy-prod continues

> 📌 **Remember:** Configure required reviewers on the `production` environment, not on the whole workflow. This lets staging deploy automatically and fast, while production still gets a deliberate human checkpoint - matching the continuous delivery model most teams actually want.

-

## Understanding Matrix Builds and Caching

### Matrix builds - running the same job across many configurations

A **matrix build** runs the same job multiple times with different input values - different Node versions, different operating systems, different regions - without duplicating the job definition.

```yaml
jobs:
  test:
    strategy:
      matrix:
        node-version: [18, 20, 22]   ## runs this job three times, once per version
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm test
```

> **Note:** Each combination in a matrix runs as a fully separate, parallel job. Testing against 3 Node versions does not take 3x as long in wall-clock time, since GitHub runs them simultaneously - it just uses 3x the total runner minutes.

### Caching - skipping work that has not changed

**Caching** stores files between workflow runs, like installed dependencies, so a later run can reuse them instead of redownloading everything from scratch every time.

```yaml
steps:
  - name: Cache node modules
    uses: actions/cache@v4
    with:
      path: ~/.npm
      key: npm-${{ hashFiles('package-lock.json') }}   ## cache invalidates if lockfile changes
```

> 💡 **Tip:** Key your cache off a lockfile hash, not a fixed string. If the lockfile changes, the cache key changes too, so you automatically get a fresh cache instead of silently reusing outdated dependencies.

> 🔴 **Common Mistake:** Caching so aggressively that a stale cache hides a real dependency problem - a build that only passes because of cached artifacts that would fail on a truly clean install. Periodically running a workflow with caching disabled catches this drift before it reaches production.

-

## Understanding a Container Pipeline End to End

This is the pattern most teams running containers on AWS converge on: build the image, scan it for vulnerabilities, push it to a registry, then deploy it.

    Push to main
      |
      v
    Build Docker image
      |
      v
    Scan image with Trivy
      |
      v
    Push image to ECR
      |
      v
    Deploy to ECS Fargate

### Building and tagging the image

```yaml
- name: Build image
  run: |
    docker build -t prod-mumbai-api:${{ github.sha }} .
    ## tagging with the commit SHA makes every image traceable to exact code
```

> **Note:** Tagging images with `github.sha` (the commit hash) instead of a generic tag like `latest` means you can always trace a running container back to the exact commit that produced it - essential during an incident when you need to know exactly what is deployed.

### Scanning the image with Trivy

**Trivy** is an open-source vulnerability scanner that checks a container image's OS packages and application dependencies against known vulnerability databases, before that image ever reaches production.

```yaml
- name: Scan image with Trivy
  uses: aquasecurity/trivy-action@0.24.0
  with:
    image-ref: prod-mumbai-api:${{ github.sha }}
    severity: CRITICAL,HIGH   ## fail the pipeline only on serious findings
    exit-code: 1              ## non-zero exit fails the workflow step
```

> 🔴 **Common Mistake:** Scanning for every severity level including LOW and MEDIUM and failing the build on all of them. This produces so much noise that engineers start ignoring scan results entirely. Fail the pipeline on CRITICAL and HIGH, and track lower-severity findings separately without blocking every deploy.

### Pushing to ECR

**Amazon ECR (Elastic Container Registry)** is AWS's managed Docker registry - the storage location your ECS or Lambda deployment pulls images from.

```yaml
- name: Push to ECR
  run: |
    aws ecr get-login-password --region ap-south-1 | \
      docker login --username AWS --password-stdin ${{ secrets.ECR_REGISTRY }}
    docker push ${{ secrets.ECR_REGISTRY }}/prod-mumbai-api:${{ github.sha }}
```

### Deploying to ECS Fargate

The final step updates the ECS service to run the new image, triggering ECS's own rolling deployment underneath.

```yaml
- name: Deploy to ECS
  run: |
    aws ecs update-service \
      --cluster prod-mumbai-cluster \
      --service api-service \
      --force-new-deployment   ## tells ECS to pull the newly pushed image tag
```

> **Note:** This assumes the ECS task definition already references the image tag your pipeline just pushed, usually updated as an earlier step in the same job. `--force-new-deployment` tells ECS to start replacing running tasks with new ones based on the current task definition.

-

## Understanding the Terraform Pipeline Pattern

This builds directly on the Terraform core workflow from the IaC module - `fmt`, `validate`, `plan`, `apply` - wired into a pull request.

    Pull request opened
      |
      v
    fmt + validate
      |
      v
    terraform plan
      |
      v
    plan output posted as a PR comment
      |
      v
    Reviewer reads the plan, approves the PR
      |
      v
    PR merged to main
      |
      v
    terraform apply runs (behind a required-reviewer gate for prod)

### Posting the plan as a PR comment

```yaml
- name: Terraform plan
  id: plan
  run: terraform plan -no-color -out=tfplan

- name: Comment plan on PR
  uses: actions/github-script@v7
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: "Terraform plan output posted here for review."
      });
```

> **Note:** Posting the plan directly in the PR means a reviewer can approve infrastructure changes in the same place they review code changes, without switching tools or trusting that whoever ran `apply` locally saw the same plan you did.

### Manual approval gate before apply

```yaml
jobs:
  apply:
    needs: plan
    environment: production   ## required reviewers configured here, same as the container pipeline
    runs-on: ubuntu-latest
    steps:
      - run: terraform apply tfplan   ## applies the exact plan that was reviewed, not a fresh one
```

> 📌 **Remember:** Apply the exact plan artifact that was reviewed and approved, not a freshly generated one. If you re-run `terraform plan` right before `apply`, there is a small window where real infrastructure could have drifted between review and apply, and you would be applying something nobody actually reviewed.

-

## Understanding Deployment Strategies Compared

Once a pipeline can build and push a new version, the next question is how traffic actually moves from the old version to the new one. This is a separate decision from the pipeline itself.

### Rolling deployment

Replaces old instances with new ones gradually, a few at a time, until all instances run the new version. This is ECS's default deployment behavior.

    Old  Old  Old  Old            New  Old  Old  Old   ...   New  New  New  New
    (start)                       (in progress)                (complete)

### Blue-green deployment

Runs two complete environments - **blue** (current) and **green** (new) - side by side, then shifts all traffic from blue to green at once, keeping blue ready as an instant rollback target.

### Canary deployment

Sends a small percentage of real traffic to the new version first, watches for errors, then gradually increases that percentage until the new version receives all traffic - or rolls back immediately if something looks wrong.

### Immutable deployment

Never modifies a running instance. Every deployment creates entirely new infrastructure from a fresh image, and the old infrastructure is torn down only after the new one is confirmed healthy.

### Choosing between them

| Strategy | Rollback speed | Best fit |
|:---|:---|:---|
| Rolling | Slow - reverse the gradual replacement | Low-risk, frequent, low-stakes changes |
| Blue-green | Instant - flip traffic back | High-stakes releases needing a fast, clean rollback |
| Canary | Fast - stop shifting traffic further | Changes where you want real-user signal before full exposure |
| Immutable | Instant - keep old infra until confirmed healthy | Any strategy above, layered underneath for extra safety |

> **Note:** Immutable is not really a competing option to the other three - it is usually a property layered underneath rolling, blue-green, or canary. The real choice most teams face is between rolling, blue-green, and canary.

-

## Understanding Blue-Green on EC2 with CodeDeploy

**AWS CodeDeploy** automates blue-green deployments on EC2, including the traffic shift and rollback, without you scripting the orchestration by hand.

    Load Balancer
         |
    +----+----+
    |         |
   Blue      Green
  (live,     (new version,
   current)   deployed but
              not yet live)

    CodeDeploy shifts the Load Balancer's target group from Blue to Green

### The CodeDeploy deployment flow

```yaml
- name: Trigger CodeDeploy blue-green deployment
  run: |
    aws deploy create-deployment \
      --application-name prod-mumbai-api \
      --deployment-group-name blue-green-prod \
      --revision revisionType=S3,s3Location="{bucket=deploy-artifacts,key=app.zip,bundleType=zip}"
```

> **Note:** CodeDeploy handles the mechanics: it launches the green environment, registers it with the load balancer's target group, runs any configured health checks, and only then shifts live traffic from blue to green. If health checks fail, CodeDeploy can automatically roll back to blue without any manual intervention.

### Automated rollback on failure

CodeDeploy can watch CloudWatch alarms during and after a deployment and automatically roll back if error rates or latency cross a defined threshold.

> ⚠️ **Security:** Always configure automated rollback triggers before a blue-green deployment to production, not after your first bad deploy teaches you the hard way. A deployment that silently completes into an unhealthy state, with nobody watching, defeats the entire purpose of blue-green's fast-rollback advantage.

-

## Understanding Canary for Lambda

Lambda's version of canary deployment uses **weighted aliases** - an alias that splits invocations between two Lambda versions by percentage, shifting gradually as confidence builds.

    Lambda Alias: "prod"
      |
      +-- 90% -> Version 12 (current)
      |
      +-- 10% -> Version 13 (canary, new code)

### Configuring a weighted alias shift

```bash
## Shift 10% of invocations to the new version, keep 90% on the current one
aws lambda update-alias \
  --function-name prod-mumbai-order-processor \
  --name prod \
  --routing-config AdditionalVersionWeights={"13"=0.1}
```

> **Note:** As confidence in version 13 grows, you increase its weight - 10%, then 50%, then 100% - either manually or through AWS CodeDeploy's built-in Lambda canary presets, which automate this progression on a schedule.

### CloudWatch-triggered rollback

A **CloudWatch alarm** watching the new version's error rate or duration can trigger CodeDeploy to automatically shift weight back to 0% on the canary version the moment it detects a problem.

    Canary at 10% weight
      |
      v
    CloudWatch alarm watches error rate on Version 13
      |
      v
    Error rate crosses threshold
      |
      v
    CodeDeploy shifts weight back to 100% on Version 12 automatically

> 📌 **Remember:** The value of canary for Lambda is catching a bad deploy while it only affects 10% of real invocations, instead of 100%. This only works if a CloudWatch alarm is actually wired to the rollback - a canary deployment with no automated rollback trigger is just a slower, riskier rolling deployment.

-

## Choosing a Deployment Strategy by Risk and Rollback Speed

### The decision framework

Two questions drive most of this decision: how much damage can a bad deploy cause, and how fast do you need to undo it once you notice?

    High risk, need instant rollback    -->  Blue-green
    Want real-user signal before        -->  Canary
    full exposure
    Low risk, frequent, routine changes -->  Rolling
    Any of the above, want extra safety -->  Layer immutable underneath

> **Note:** A payments processing service at a company like Razorpay likely wants blue-green or canary, given how costly a bad deploy would be. An internal admin dashboard used by a handful of employees can usually tolerate a plain rolling deployment - matching the strategy's operational overhead to the actual blast radius of a mistake is more important than always reaching for the most sophisticated option.

-

## Building the Hands-On Lab

1. **Create a basic GitHub Actions workflow.** Write a workflow triggered on push to `main` with one job that checks out code and runs a test command.
   Success looks like: the workflow appears under the Actions tab and shows a green checkmark on a successful run.

2. **Add a second job with `needs` and a matrix build.** Add a `deploy` job that depends on the `test` job, and turn the `test` job into a matrix that runs against at least two versions of your runtime.
   Success looks like: the Actions tab shows the test job running as multiple parallel jobs, and `deploy` waits until all of them succeed before starting.

3. **Add caching and measure the speed difference.** Add a cache step keyed on your lockfile hash, then run the workflow twice and compare the dependency-install step's duration between the first (cold) and second (cached) run.
   Success looks like: a documented before/after time showing the cached run completing the install step noticeably faster.

4. **Set up a GitHub Environment with a required reviewer.** Create a `production` environment in your repository settings, add yourself as a required reviewer, and update your deploy job to target that environment.
   Success looks like: the workflow run pauses at the deploy job with a visible "Review deployments" prompt until you approve it.

5. **Build the container pipeline end to end.** Extend your workflow to build a Docker image tagged with `github.sha`, scan it with Trivy failing only on CRITICAL/HIGH findings, push it to an ECR repository, and trigger an ECS service update.
   Success looks like: a new image appears in ECR tagged with the correct commit SHA, and the ECS service shows a new deployment triggered by your pipeline run.

6. **Wire up the Terraform PR pattern.** Add a workflow that runs `terraform plan` on every pull request touching a `terraform/` directory and posts a comment on the PR, then add a separate `apply` job gated behind the `production` environment's required reviewer.
   Success looks like: opening a PR with a Terraform change produces a plan comment automatically, and merging pauses for your approval before `apply` runs.

7. **Reason through a deployment strategy decision.** Without deploying anything, write down which deployment strategy you would choose for a payments API and which you would choose for an internal admin tool, justifying each using the risk-and-rollback-speed framework above.
   Success looks like: two named strategies, each with a one-line justification referencing blast radius and required rollback speed.

-

## Quick Reference

| Term | What it means |
|:---|:---|
| Continuous Integration | Automated build and test on every merge |
| Continuous Delivery | Always deployable, human decides when to ship |
| Continuous Deployment | Every passing change deploys automatically |
| Workflow | A YAML file describing an automated process |
| Job | An independent unit of work within a workflow, parallel by default |
| Runner | The machine executing a job - GitHub-hosted or self-hosted |
| GitHub Environment | A named deploy target with optional protection rules |
| Required reviewers | Pauses a job until an approved human clicks approve |
| Matrix build | Runs the same job across multiple input combinations |
| Trivy | Open-source container image vulnerability scanner |
| Rolling deployment | Gradual instance-by-instance replacement |
| Blue-green deployment | Two full environments, instant traffic cutover |
| Canary deployment | Small percentage of traffic shifted first, then increased |

### Common mistakes engineers make with CI/CD and deployment strategies

Calling any automated pipeline "CI/CD" without specifying where it actually sits on the CI-to-continuous-deployment spectrum overstates what the system does. Be specific about whether a human still clicks approve before production, since that detail changes how incident response and change management should treat the pipeline.

Letting a deploy job run without `needs` pointing at the test job means a broken build can ship before the tests even finish reporting failure. Always make deploy jobs explicitly depend on the jobs that verify the code is safe to ship.

Storing long-lived AWS access keys as GitHub secrets instead of using OIDC federation leaves a static credential sitting in repository settings indefinitely, which is a real credential to leak if the repository or an action is ever compromised. Prefer short-lived, federated credentials wherever the workflow supports it.

Scanning container images at every severity level and failing the build on all of them trains engineers to ignore scan results entirely, since most builds will always have some low-severity finding. Fail only on CRITICAL and HIGH, and handle lower-severity findings through a separate, non-blocking process.

Re-running `terraform plan` immediately before `apply` instead of applying the exact plan artifact that was reviewed introduces a window where real infrastructure could drift between review and apply. Save the plan as an artifact during the PR stage and apply that same artifact after approval.

Triggering a blue-green or canary deployment without a CloudWatch alarm wired to automated rollback turns a safety mechanism into just a more complicated deployment method. The entire value of these strategies comes from limiting exposure and rolling back fast automatically - configure the rollback trigger before the first production deployment, not after the first incident.

Reaching for canary or blue-green on every single service regardless of actual risk adds operational overhead that does not pay for itself on low-stakes, easily-reversible changes. Match the deployment strategy's complexity to the real blast radius of a bad deploy - a rolling deployment is often the correct, simpler choice for low-risk services.

