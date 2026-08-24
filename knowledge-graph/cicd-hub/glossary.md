---
term: Argo Rollouts
slug: argo-rollouts
cluster: cicd
---
Argo Rollouts is a Kubernetes controller that extends Deployments with advanced rollout strategies — blue-green, canary with traffic weighting, and automated analysis. It integrates with Prometheus and Istio to automatically promote or roll back based on real-time metrics.

+++
## Understanding Argo Rollouts

### What Is Argo Rollouts in Simple Terms

Argo Rollouts gives Kubernetes Deployments a brain. A normal Kubernetes Deployment does a rolling update — it gradually replaces old pods with new ones, and if new pods crash, it stops. But it cannot check whether the new version has elevated error rates, increased latency, or degraded business metrics. It just checks if pods are running.

Argo Rollouts adds that intelligence: deploy the new version to 10% of traffic, check Prometheus for error rates over the next 5 minutes, if the error rate is below 1% promote to 25%, then 50%, then 100%. If the error rate spikes, roll back automatically. No human needed for the happy path, automatic safety net for the failure path.

### How It Works

```text
+------------------------------------------+
| New version deployed to canary (10%)     |
| 90% traffic still on stable version      |
+------------------------------------------+
                    |
              analysis step
              check Prometheus:
              error_rate < 1%?
             /              \
           yes               no
            |                 |
            v                 v
+------------------+  +------------------+
| Promote to 25%   |  | ABORT            |
| continue canary  |  | Rollback to      |
| analysis         |  | stable version   |
+------------------+  +------------------+
            |
            v
+------------------------------------------+
| Promote to 50% -> 100%                   |
| All traffic on new version               |
| Stable version scaled down               |
+------------------------------------------+
```

**Rollout manifest with canary strategy:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payment-api
spec:
  replicas: 10
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        app: payment-api
    spec:
      containers:
        - name: payment-api
          image: payment-api:v1.2.3

  strategy:
    canary:
      ## Canary steps with analysis
      steps:
        - setWeight: 10      ## 10% of traffic to canary
        - analysis:
            templates:
              - templateName: payment-api-error-rate
            args:
              - name: service-name
                value: payment-api-canary
        - setWeight: 25
        - pause: {duration: 5m}  ## wait 5 minutes
        - setWeight: 50
        - pause: {duration: 5m}
        - setWeight: 100

---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: payment-api-error-rate
spec:
  args:
    - name: service-name
  metrics:
    - name: error-rate
      interval: 1m
      count: 5       ## measure 5 times
      successCondition: result[0] < 0.01  ## below 1% error rate
      failureLimit: 2  ## fail after 2 bad measurements
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_requests_total{service="{{args.service-name}}",
            status=~"5.."}[2m])) /
            sum(rate(http_requests_total{service="{{args.service-name}}"}[2m]))
```

**Argo Rollouts kubectl plugin:**

```bash
## Install plugin
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts

## Watch rollout progress live
kubectl argo rollouts get rollout payment-api --watch

## Manually promote a paused canary
kubectl argo rollouts promote payment-api

## Abort a rollout (triggers rollback)
kubectl argo rollouts abort payment-api

## Manually retry an aborted rollout
kubectl argo rollouts retry rollout payment-api

## Set image to trigger a new rollout
kubectl argo rollouts set image payment-api \
  payment-api=payment-api:v1.2.4
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Analysis always failing | Check Prometheus query | Query returning wrong metric or no data |
| Rollout stuck at pause | Check analysis results | Manual promotion may be needed |
| Canary not receiving traffic | Check service selector | Canary service label matching |
| Old pods not scaling down | Check HPA configuration | HPA may conflict with rollout replicas |

> 💡 **Tip:** Start with a simple canary without analysis — just `setWeight` steps and manual `pause` periods. Get comfortable with the rollout lifecycle before adding automated Prometheus analysis. A manually controlled canary is far safer than a broken automated analysis that always passes.

> 📌 **Remember:** Argo Rollouts replaces the Kubernetes Deployment resource — you use `kind: Rollout` instead of `kind: Deployment`. Existing Deployments can be converted, but this requires a migration step. For new services, deploy as Rollouts from the start.

> ⚠️ **Security:** Analysis templates that query Prometheus must be scoped carefully. A poorly written PromQL query that returns no data (empty result) will cause the analysis to pass by default — meaning broken Prometheus monitoring silently disables your safety gate. Always test analysis templates with synthetic load before relying on them in production.

> 🔴 **Common Mistake:** Setting canary weight too high for the first step. Starting at 50% canary means half your production traffic is on an untested version. Start at 5-10% for the first canary step. The purpose of the initial step is to expose the new version to a small, representative traffic sample — not to immediately share the load.
===
---
term: ArgoCD
slug: argocd
cluster: cicd
---
ArgoCD is a declarative GitOps continuous delivery tool for Kubernetes that watches a Git repository and automatically synchronises the cluster to match the declared state — providing self-healing, auditable deployments where every change is a Git commit.

+++
## Understanding ArgoCD

### What Is ArgoCD in Simple Terms

ArgoCD is a Kubernetes controller that asks one question continuously: does my cluster look like what Git says it should look like? If yes, do nothing. If no, fix it.

This is the GitOps model: Git is the source of truth, not a human running kubectl commands or a push-based CI pipeline writing directly to the cluster. When an engineer wants to deploy a new version, they update the Kubernetes manifest in Git. ArgoCD sees the change within seconds and applies it to the cluster. No deployment scripts. No direct cluster access needed. Full audit trail in Git history.

Razorpay, PhonePe, and Hotstar use ArgoCD-style GitOps for their Kubernetes deployments — it is the production standard for teams that need auditable, reproducible, self-healing deployments.

### How It Works

```text
+------------------------------------------+
| Git Repository (config repo)             |
| kubernetes/payment-api/deployment.yaml   |
| image: payment-api:v1.2.3  <- updated    |
+------------------------------------------+
                    |
       ArgoCD polls every 3 minutes
       OR webhook triggers immediately
                    |
                    v
+------------------------------------------+
| ArgoCD Application Controller            |
| Compares: Git state vs cluster state     |
| Finds: image tag differs                 |
+------------------------------------------+
                    |
            OutOfSync detected
                    |
                    v
+------------------------------------------+
| Sync operation                           |
| kubectl apply -f deployment.yaml         |
| Kubernetes rolling update begins         |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Application: Synced + Healthy            |
| Cluster matches Git exactly              |
+------------------------------------------+
```

**ArgoCD Application manifest:**

```yaml
## application.yaml -- defines what ArgoCD manages
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-api
  namespace: argocd
spec:
  project: default

  ## Source: where the Kubernetes manifests live
  source:
    repoURL: https://github.com/razorpay/k8s-configs
    targetRevision: main
    path: apps/payment-api/production

  ## Destination: which cluster and namespace to deploy to
  destination:
    server: https://kubernetes.default.svc
    namespace: payment-api-production

  ## Sync policy: how ArgoCD manages the application
  syncPolicy:
    automated:
      prune: true     ## delete resources removed from Git
      selfHeal: true  ## revert manual kubectl changes
    syncOptions:
      - CreateNamespace=true
```

**Key ArgoCD commands:**

```bash
## Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

## CLI login
argocd login argocd.internal --username admin --password $PASSWORD

## Create an application
argocd app create payment-api \
  --repo https://github.com/razorpay/k8s-configs \
  --path apps/payment-api/production \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace payment-api-production \
  --sync-policy automated

## Check application status
argocd app get payment-api
argocd app list

## Manually sync an application
argocd app sync payment-api

## Rollback to a previous version
argocd app history payment-api
argocd app rollback payment-api HISTORY_ID

## View sync diff before applying
argocd app diff payment-api
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| App stuck OutOfSync | `argocd app diff` | Manifest differs from cluster state |
| Sync failing | `argocd app get --show-operation` | Error message in sync operation |
| Self-heal reverting intentional change | Update Git first | Always change Git, not cluster directly |
| App Degraded not Healthy | Check pod logs | Application health check failing |

> 💡 **Tip:** Use the App of Apps pattern to manage ArgoCD Applications themselves with ArgoCD. Create one root Application that watches a directory containing all your other Application manifests. Adding a new service means adding one YAML file to Git — ArgoCD automatically creates and manages the new Application.

> 📌 **Remember:** With ArgoCD's selfHeal enabled, any manual kubectl change to a managed resource will be reverted within minutes. This is the point — it enforces Git as the single source of truth. If you need to make an emergency change, update Git first, then ArgoCD applies it. Never work around ArgoCD with direct kubectl commands.

> ⚠️ **Security:** Restrict who can trigger manual syncs and who can manage ArgoCD Applications using RBAC and Projects. An ArgoCD project can restrict which source repositories, destination clusters, and namespaces an Application can use — preventing a misconfigured application from deploying to the wrong namespace.

> 🔴 **Common Mistake:** Using the same Git repository for application code and Kubernetes manifests. The app repo and config repo should be separate. When your pipeline updates the image tag in the config repo, it triggers ArgoCD. If they are the same repo, every code commit triggers a sync — including commits that have nothing to do with deployment.
===
---
term: Artifact
slug: cicd-artifact
cluster: cicd
---
A CI/CD artifact is a file or set of files produced by one pipeline job and passed to subsequent jobs or stored for later use. Common artifacts include Docker image references, compiled binaries, test reports, and coverage files that travel through the pipeline.

+++
## Understanding CI/CD Artifacts

### What Is an Artifact in Simple Terms

An artifact is the pipeline's handoff package. When the Build job finishes compiling your application and building a Docker image, it does not hand the next job the source code — it hands it the built image reference. That image reference is the artifact.

The most important artifact discipline in CI/CD: build once, deploy everywhere. The Docker image built and tested in CI is the exact same image — same SHA256 digest — that gets deployed to staging and then to production. Any team that rebuilds the image for each environment is deploying untested code.

### How It Works

```text
+------------------------------------------+
| Job: build                               |
| Builds Docker image                      |
| Pushes to ECR with git SHA tag           |
| Outputs: image tag = abc123             |
+------------------------------------------+
                    |
            artifact: image tag
                    |
                    v
+------------------------------------------+
| Job: test                                |
| Pulls image abc123 from ECR              |
| Runs tests against that exact image      |
+------------------------------------------+
                    |
            artifact: test-results.xml
                    |
                    v
+------------------------------------------+
| Job: deploy-staging                      |
| Deploys image abc123 to staging          |
| Same image that passed tests             |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Job: deploy-production                   |
| Promotes SAME image abc123 to production |
| NOT rebuilt -- what was tested ships     |
+------------------------------------------+
```

**Artifact vs cache -- the important difference:**

```text
Artifact:
  Purpose: pass build outputs between jobs
  When: job A produces something job B needs
  Example: compiled binary, Docker image tag,
           test results XML, coverage report
  Lifecycle: lives for the duration of the pipeline run
             (or retention period)

Cache:
  Purpose: speed up repeated operations
  When: same downloads happen on every run
  Example: node_modules, pip packages,
           Maven .m2 directory
  Lifecycle: persists between pipeline runs
             (keyed by lockfile hash)
```

**GitHub Actions artifact usage:**

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Run tests with coverage
        run: npm test -- --coverage

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        if: always()  ## upload even if tests failed
        with:
          name: coverage-report
          path: coverage/
          retention-days: 30

  coverage-gate:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report

      - name: Check coverage threshold
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80% threshold"
            exit 1
          fi
```

### Practical Commands

```bash
## GitHub Actions -- download artifact from a run
gh run download RUN_ID --name coverage-report

## List all artifacts for a run
gh api repos/OWNER/REPO/actions/runs/RUN_ID/artifacts

## GitLab -- download job artifacts
glab ci artifact JOB_ID
curl --output artifact.zip \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/jobs/JOB_ID/artifacts"
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Artifact not found downstream | upload/download name | Names must match exactly |
| Artifact too large | path glob | Only upload necessary files |
| Old artifacts consuming storage | retention-days | Set retention policy on all artifacts |

> 📌 **Remember:** The artifact promotion principle is non-negotiable in production pipelines. If your deploy-production job builds a fresh Docker image instead of promoting the image that staging tested, you are deploying code that was never tested in that exact form. Tag images with the Git commit SHA to ensure immutability and traceability.

> 🔴 **Common Mistake:** Using artifact storage for Docker images. Docker images belong in a container registry (ECR, GCR, Docker Hub, GitLab Registry). Store the image tag as an artifact — a small text value — and pull the image from the registry in downstream jobs.

> 💡 **Tip:** Use `if: always()` when uploading test result artifacts. By default, an upload step is skipped if a previous step failed. But test results are most useful when tests fail — that is when you need the JUnit XML to understand what broke. `if: always()` ensures the upload runs regardless of test outcome.

> ⚠️ **Security:** Artifacts can contain sensitive data — test database dumps, debug logs with credentials, coverage reports that reveal internal architecture. Set appropriate retention periods (retention-days: 7 for most artifacts) and consider whether artifacts from public repositories are publicly accessible in your CI platform.
===
---
term: Artifact Promotion
slug: artifact-promotion
cluster: cicd
---
Artifact promotion is the practice of building a Docker image or binary exactly once and passing the same immutable artifact through dev, staging, and production — rather than rebuilding for each environment. What was tested is exactly what gets deployed.

+++
## Understanding Artifact Promotion

### What Is Artifact Promotion in Simple Terms

Artifact promotion is the discipline of building once and shipping the same thing everywhere. You build a Docker image in CI, test it thoroughly, and then that exact image — identified by its immutable SHA256 digest — is what gets deployed to staging and then to production. No rebuilding. No repackaging. The exact artifact that passed every test is what your users run.

The alternative — rebuilding the image for each environment — is a common mistake that invalidates the entire purpose of CI testing. If the production image is a fresh build from the same source code, environmental differences in the build process (different base image layers, different dependency versions pulled at build time) mean the production image is technically untested.

### How It Works

```text
+------------------------------------------+
| Build Job                                |
| Git commit: abc123                       |
| Docker image: payment-api:abc123         |
| Image digest: sha256:f8a2b3...           |
+------------------------------------------+
                    |
       push to ECR, run tests on image
                    |
                    v
+------------------------------------------+
| Test Job                                 |
| Pulls image: sha256:f8a2b3...            |
| Runs 847 tests -- all pass               |
| Security scan: 0 HIGH/CRITICAL findings  |
+------------------------------------------+
                    |
         promote SAME image to staging
                    |
                    v
+------------------------------------------+
| Deploy Staging                           |
| Deploys: sha256:f8a2b3... to staging     |
| Smoke tests pass                         |
+------------------------------------------+
                    |
         promote SAME image to production
                    |
                    v
+------------------------------------------+
| Deploy Production                        |
| Deploys: sha256:f8a2b3... to production  |
| Same image tested in CI and staging      |
+------------------------------------------+
```

**Implementation with image digest pinning:**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.push.outputs.digest }}
    steps:
      - name: Build and push image
        id: push
        uses: docker/build-push-action@v5
        with:
          push: true
          ## Tag with git SHA for immutability
          tags: |
            ${{ env.ECR_REGISTRY }}/payment-api:${{ github.sha }}
            ${{ env.ECR_REGISTRY }}/payment-api:latest

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        env:
          ## Use the exact digest from build, not a tag
          IMAGE_DIGEST: ${{ needs.build.outputs.image-digest }}
        run: |
          ## Deploy using digest -- immune to tag mutation
          helm upgrade payment-api ./charts/payment-api \
            --set image.repository=$ECR_REGISTRY/payment-api \
            --set image.digest=$IMAGE_DIGEST \
            -n payment-api-staging

  deploy-production:
    needs: [build, deploy-staging]
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to production
        env:
          ## SAME digest as staging -- not a new build
          IMAGE_DIGEST: ${{ needs.build.outputs.image-digest }}
        run: |
          helm upgrade payment-api ./charts/payment-api \
            --set image.digest=$IMAGE_DIGEST \
            -n payment-api-production
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Different behaviour in staging vs prod | Image tags vs digests | Tags are mutable -- use digests |
| Cannot reproduce a production issue | Image traceability | Tag images with git SHA always |
| Latest tag causing inconsistency | Tag strategy | Never deploy using :latest tag |

> 🔴 **Common Mistake:** Tagging images with :latest and deploying that tag to production. The :latest tag is mutable — it can point to a different image between your test run and your deployment. Always tag with the immutable Git commit SHA (payment-api:abc1234) and optionally add :latest as an alias. Deploy using the SHA tag or the image digest.

> 📌 **Remember:** An image digest (sha256:...) is the only truly immutable image reference. A tag like :v1.2.3 can be moved to point to a different image. A digest is a cryptographic hash of the image content — it cannot be changed or faked. Use digests for production deployments where audit trail and reproducibility matter.

> ⚠️ **Security:** The artifact promotion pattern is also a supply chain security control. When you build once and promote the digest through environments, you have a complete chain of custody: this exact image was built from this commit, scanned at this time, tested by these jobs, and approved by these engineers. Rebuilding per environment breaks this chain and makes supply chain attestation impossible.

> 💡 **Tip:** Add the Git commit SHA and pipeline run ID to your Docker image labels during build. Use `--label git.commit=${{ github.sha }} --label ci.run=${{ github.run_id }}`. This metadata is stored inside the image and is readable with docker inspect — providing a complete audit trail from the running container back to the exact commit and pipeline run that produced it.
===
---
term: Change Failure Rate
slug: change-failure-rate
cluster: cicd
---
One of the four DORA metrics — measures the percentage of deployments that cause a production incident requiring a hotfix or rollback. Elite performers keep this below 5%. High failure rates indicate insufficient test coverage or inadequate staging environment fidelity.

+++
## Change Failure Rate

Change Failure Rate (CFR) is one of the four DORA metrics. It measures the
percentage of deployments to production that result in a degraded service,
a customer-facing incident, a required hotfix, or a rollback. It is a
stability metric — the counterbalance to Deployment Frequency, since
shipping often only counts as elite performance if most of those ships
land safely.

### The Calculation

```text
+----------------------+      +----------------------+
| FAILED CHANGES       |      | TOTAL CHANGES        |
|                      |      |                      |
| 12 deploys caused    |      | 80 total deploys     |
| an incident or rollback |      | in the same window   |
+----------------------+      +----------------------+
```

```text
Change Failure Rate = (deployments causing a failure / total deployments) x 100
```

In the example diagram above, 12 failed deploys out of 80 total deploys
gives a Change Failure Rate of 15% for that window.

### What Counts as a Failure

A deployment counts toward the failure rate if it directly caused any of:

* A production incident requiring a declared response.
* A hotfix deployed specifically to address something the deploy broke.
* A rollback to the previous version.
* A significant degradation noticed by monitoring or customers, even if no
  formal incident was opened.

A deploy that succeeds technically but later needs a follow-up feature
change is not a failure by this definition — only deploys that broke
something count.

### Benchmark Bands

| Tier | Change Failure Rate |
|:---|:---|
| Elite | 0% to 15% |
| High | 16% to 30% |
| Medium / Low | Higher, with growing reliance on manual remediation |

### Measuring Change Failure Rate

The hard part of this metric is not the arithmetic — it is reliably
linking each incident back to the deployment that caused it. The cleanest
approach is to stamp a deployment ID into the running service (an
environment variable, a `/version` endpoint) so that whoever opens an
incident can record exactly which deploy was live when it started.

```sql
SELECT
  COUNT(DISTINCT i.id) * 100.0 / NULLIF(COUNT(DISTINCT d.id), 0) AS change_failure_rate_pct
FROM deployments d
LEFT JOIN incidents i ON i.caused_by_deployment_id = d.id
WHERE d.created_at > NOW() - INTERVAL '30 days';
```

### Common Causes of High Change Failure Rate

* **Insufficient automated test coverage** — bugs that should have been
  caught pre-merge instead surface in production.
* **Staging environment fidelity gaps** — staging running different data
  volumes, different config, or a different version of a downstream
  dependency than production, so tests pass in staging and fail in prod.
* **Skipped or advisory-only scan gates** — a SAST or dependency scan
  stage configured to warn instead of block.
* **Manual deployment steps** — any step a human runs by hand (a manual
  database migration, a manual config toggle) is a step that occasionally
  gets done wrong or forgotten.

### Strategies to Reduce CFR

A team at PhonePe driving CFR down typically invests in three places at
once: closing the gap between staging and production environment parity,
raising automated test coverage on the code paths most often implicated in
past incidents, and making canary or blue-green deployments the default
rather than the exception so a bad change is caught on a small slice of
traffic before it reaches everyone.

> 💡 **Tip:** Track Change Failure Rate per service, not just org-wide.
One chronically unstable service can hide behind a healthy org-wide
average while quietly causing most of the customer-facing pain.

> 📌 **Remember:** A near-zero Change Failure Rate is not automatically
good — if it is achieved by deploying extremely rarely after exhaustive
manual QA, you have traded stability for speed in a way that usually shows
up as a poor Deployment Frequency and Lead Time instead.

> ⚠️ **Security:** Be cautious about who can edit the
`caused_by_deployment_id` linkage on an incident. If this metric is tied to
team evaluations, there is a structural incentive to under-link incidents
to deployments — keep the linkage automated at incident creation time
wherever possible.

> 🔴 **Common Mistake:** Counting only incidents that paged on-call as
failures, while ignoring deploys that silently degraded a non-critical
path with no alert firing. This systematically undercounts the real
failure rate and hides exactly the kind of slow-burning regression that
canary analysis is designed to catch.

### Troubleshooting Reference

| Symptom | Check | What to Look For |
|:---|:---|:---|
| CFR reads as zero | Query the incident-to-deployment join | `caused_by_deployment_id` never populated on real incidents |
| CFR spikes after a specific service's deploys | Break CFR down per service | One unstable service skewing the org-wide average |
| CFR looks good but customers report more issues | Compare CFR to support ticket volume over the same window | Incidents not formally opened for smaller, unpaged degradations |
===
---
term: Deployment Frequency
slug: deployment-frequency
cluster: cicd
---
One of the four DORA metrics — measures how often an organisation successfully deploys to production. Elite performers deploy multiple times per day. High frequency is only safe with automated testing, fast rollback, and small batch sizes.

+++
## Deployment Frequency

Deployment Frequency is one of the four DORA metrics. It measures how
often an organisation successfully deploys code to production. It is a
speed metric — but only a meaningful one when paired with the stability
metrics (Change Failure Rate and MTTR), since deploying often while
breaking production often is not actually elite performance.

### Why Frequency Matters

The core insight behind this metric is that smaller, more frequent
deployments are inherently lower-risk than large, infrequent ones. A
deploy containing three commits is far easier to reason about, test, and
roll back than a deploy containing three hundred. Teams that deploy
multiple times a day are, almost by construction, deploying in small
batches — the high frequency is a symptom of good batch-size discipline,
not a goal pursued for its own sake.

### Benchmark Bands

```text
+------------------------------------------+
| Low: less than once per 6 months         |
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Medium: once per month to 6 months       |
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| High: once per week to once a month      |
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Elite: multiple deploys per day          |
+------------------------------------------+
```

| Tier | Deployment Frequency |
|:---|:---|
| Elite | Multiple deploys per day |
| High | Between once per week and once per month |
| Medium | Between once per month and once every six months |
| Low | Fewer than once every six months |

A team at Swiggy shipping the food-ordering checkout service multiple
times daily, each change small and independently tested, is the canonical
elite-tier example this metric was designed to capture.

### Blockers to High Frequency

* **Long test suites** — if the full test suite takes 45 minutes, the
  pipeline itself caps how many deploys per day are even possible.
* **Manual approval gates everywhere** — a human sign-off required for
  every environment, including low-risk staging deploys, adds latency that
  compounds across a day.
* **Large pull requests** — a PR that takes two days to review is two days
  of code sitting un-deployed, batched up with whatever else lands in the
  meantime.
* **Coupled release trains** — deploying ten services together as one
  release means the slowest or riskiest service caps the frequency for all
  of them.

### Measuring Deployment Frequency

Pull successful production deploy events from your CI/CD platform or the
GitHub Deployments API over a fixed window, then divide by the number of
days in that window.

```bash
curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/swiggy/checkout-service/deployments?environment=production&per_page=100" \
  | jq 'length'
```

```python
deploys_in_window = 47
window_days = 30
print(f"Per day average: {deploys_in_window / window_days:.2f}")
```

> 💡 **Tip:** Measure deployment frequency per service, not as one number
across an entire org. A platform with 40 microservices deploying once a
week each can look like "weekly deploys" in aggregate while individual
teams are actually shipping multiple times a day.

> 📌 **Remember:** A high number here only means something good if Change
Failure Rate is also low. Always read this metric alongside the other
three DORA metrics, never alone.

> ⚠️ **Security:** Higher deployment frequency means more frequent
exposure of the deploy pipeline's credentials and permissions to automated
execution. Make sure least-privilege scoping on runners and OIDC roles
scales with frequency — a pipeline running ten times a day with
over-broad permissions multiplies risk tenfold versus once a week.

> 🔴 **Common Mistake:** Artificially inflating deployment frequency by
counting no-op or config-only deploys, or by deploying to a staging
environment and counting it toward the production number. This produces a
metric that looks elite on a dashboard while shipping nothing meaningfully
faster.

### Troubleshooting Reference

| Symptom | Check | What to Look For |
|:---|:---|:---|
| Frequency number looks too high | Filter deploys by `environment=production` only | Staging or preview deploys mixed into the count |
| Frequency stuck low despite small PRs | Time from PR merge to deploy job start | A manual approval gate or batching window delaying otherwise-ready changes |
| Frequency varies wildly week to week | Plot daily counts, not just the weekly average | Deploys batched right before a release freeze, then a long gap after |
===
---
term: Environment
slug: cicd-environment
cluster: cicd
---
A CI/CD environment is a named deployment target — such as dev, staging, or production — that tracks deployment history, enforces approval requirements, and holds environment-specific secrets. Environments make promotion workflows explicit and auditable.

+++
## Understanding CI/CD Environments

### What Is an Environment in Simple Terms

An environment is a named destination for your application. Dev is where every commit lands automatically. Staging is where the team tests before releasing. Production is where real users are. Environments give your pipeline structure: this build goes here first, then there, then there — with appropriate gates between them.

In GitHub Actions, environments are more than names — they carry protection rules (who must approve before deployment), environment-specific secrets (different database credentials per environment), and deployment history (who deployed what version when).

### How It Works

```text
+------------------------------------------+
| Environment: dev                         |
| Protection: none                         |
| Deploys: automatically on every commit   |
| Secrets: dev database credentials        |
+------------------------------------------+
                    |
              auto-deploy
                    |
                    v
+------------------------------------------+
| Environment: staging                     |
| Protection: none                         |
| Deploys: automatically on merge to main  |
| Secrets: staging database credentials    |
+------------------------------------------+
                    |
           manual approval gate
           Required reviewers:
           tech-lead, senior-engineer
                    |
                    v
+------------------------------------------+
| Environment: production                  |
| Protection: 2 required reviewers         |
| Wait timer: 5 minutes                    |
| Deploys: after approval                  |
| Secrets: production database credentials |
+------------------------------------------+
```

**Environment configuration in GitHub Actions:**

```yaml
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.razorpay.internal
    steps:
      - name: Deploy to staging
        env:
          ## This secret only exists in the staging environment
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
        run: ./deploy.sh staging

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://api.razorpay.com
    ## This job pauses here until required reviewers approve
    ## in the GitHub Actions UI
    steps:
      - name: Deploy to production
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
        run: ./deploy.sh production
```

**Kubernetes namespace per environment pattern:**

```bash
## Each environment maps to a Kubernetes namespace
kubectl create namespace payment-api-dev
kubectl create namespace payment-api-staging
kubectl create namespace payment-api-production

## Deploy to specific namespace
kubectl apply -f manifests/ -n payment-api-staging

## View deployments per environment
kubectl get deployments -n payment-api-staging
kubectl get deployments -n payment-api-production
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Deployment waiting forever | Approval settings | Required reviewer has not approved |
| Wrong secrets in environment | Secret scope | Secret defined at repo vs environment level |
| Environment URL not showing | url field in environment | Set the url parameter in environment block |

> 💡 **Tip:** Set a wait timer (5-10 minutes) on the production environment in addition to required approvals. This gives anyone who spots a problem in staging time to block the production deployment before it starts — even if approvers move quickly.

> 📌 **Remember:** Environment-level secrets override repository-level secrets of the same name. Use this to your advantage: set DB_PASSWORD at the environment level for staging and production with different values. The pipeline code stays identical — only the environment context changes.

> 🔴 **Common Mistake:** Using repository-level secrets for database passwords and API keys that differ between environments. A repository secret is shared across all environments — there is no way to have a different DB_PASSWORD for staging vs production using the same secret name. Always define environment-level secrets for any value that differs between deployment targets.

> ⚠️ **Security:** Environment protection rules are only as strong as your branch protection rules. If engineers can push directly to main without a PR, they can bypass environment approval gates entirely. Always enforce branch protection on your deployment branches: require PR reviews, require status checks to pass, and prohibit force pushes.
===
---
term: GitHub Actions
slug: github-actions
cluster: cicd
---
GitHub Actions is GitHub's built-in CI/CD platform that runs automated workflows in YAML files under .github/workflows/. Workflows trigger on repository events — push, pull request, schedule — and run jobs on GitHub-hosted or self-hosted runners.

+++
## Understanding GitHub Actions

### What Is GitHub Actions in Simple Terms

GitHub Actions is the CI/CD system built directly into GitHub. Instead of connecting a separate Jenkins server or CircleCI account, you create a YAML file in your repository and GitHub runs it automatically when you push code. No infrastructure to manage, no plugins to install, no separate dashboard to learn — it lives where your code lives.

Every Indian product company building on GitHub — CRED, Razorpay, Meesho — uses GitHub Actions as the default starting point for automation. From running tests on every pull request to deploying to Kubernetes on every merge to main.

### How It Works

```text
+------------------------------------------+
| .github/workflows/ci.yaml                |
|                                          |
| on: push to main                         |
|   or pull_request                        |
+------------------------------------------+
                    |
              event fires
                    |
                    v
+------------------------------------------+
| GitHub schedules the workflow            |
| Picks an available runner                |
| ubuntu-latest VM spins up                |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Jobs run (parallel where possible)       |
|                                          |
| build -> [test, lint] -> deploy          |
|           (parallel)                     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Results posted back to GitHub            |
| PR status check: pass or fail            |
| Deployment environment updated           |
+------------------------------------------+
```

**Workflow anatomy:**

```yaml
## .github/workflows/deploy.yaml
name: Build and Deploy

## What triggers this workflow
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

## Environment variables available to all jobs
env:
  ECR_REGISTRY: 123456789.dkr.ecr.ap-south-1.amazonaws.com
  IMAGE_NAME: payment-api

jobs:
  build:
    name: Build Docker Image
    runs-on: ubuntu-latest  ## GitHub-hosted runner

    ## Expose values to downstream jobs
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}

    steps:
      ## Check out the repository code
      - uses: actions/checkout@v4

      ## Set up Docker Buildx for layer caching
      - uses: docker/setup-buildx-action@v3

      ## Generate image metadata (tags, labels)
      - name: Generate image metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.ECR_REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=,suffix=,format=short

      ## Build and push the Docker image
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: ${{ github.ref == 'refs/heads/main' }}
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  test:
    name: Run Tests
    needs: build  ## wait for build to complete
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  deploy:
    name: Deploy to Production
    needs: [build, test]
    runs-on: ubuntu-latest
    environment: production  ## requires manual approval
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        run: |
          IMAGE_TAG=${{ needs.build.outputs.image-tag }}
          kubectl set image deployment/payment-api \
            payment-api=$IMAGE_TAG -n production
```

**OIDC with AWS (no long-lived keys):**

```yaml
permissions:
  id-token: write  ## required for OIDC
  contents: read

steps:
  - name: Configure AWS credentials via OIDC
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789:role/github-actions-deploy
      aws-region: ap-south-1
      ## No access key or secret key needed

  - name: Push to ECR
    run: |
      aws ecr get-login-password | docker login --username AWS \
        --password-stdin $ECR_REGISTRY
      docker push $ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }}
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Workflow not triggering | Check Actions tab in GitHub | Branch name matches trigger filter |
| OIDC auth failing | Check IAM trust policy | GitHub repo and branch in condition |
| Cache not hitting | Check cache key | Lockfile changed, key mismatch |
| Job stuck in queue | Check runner availability | All runners busy or labels mismatch |

> 💡 **Tip:** Use `actions/cache` with a lockfile-based key for dependency caching. `key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}` gives a cache hit when dependencies have not changed and a fresh install when they have. This alone can cut 3-4 minutes off every pipeline run.

> 📌 **Remember:** Pin action versions to a full commit SHA in production workflows, not a tag. `uses: actions/checkout@v4` can be silently updated by the action owner. `uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683` is immutable. This is supply chain security for your pipeline.

> ⚠️ **Security:** Never use `pull_request_target` with checkout of the head commit from a fork. This pattern lets a fork PR execute code with access to your repository secrets. Use `pull_request` for untrusted contributions — it runs in an isolated context without secret access.

> 🔴 **Common Mistake:** Storing AWS access keys and secret keys as GitHub secrets. OIDC eliminates the need for long-lived credentials entirely. With OIDC, GitHub generates a short-lived token per job that AWS exchanges for temporary credentials scoped to exactly the IAM role you specify. Set up OIDC once and remove all static cloud credentials from your secrets.
===
---
term: GitLab CI
slug: gitlab-ci
cluster: cicd
---
GitLab CI is GitLab's integrated CI/CD system defined in a .gitlab-ci.yml file at the repository root. It runs jobs on registered runners, tracks deployments to named environments, and integrates tightly with GitLab's merge request workflow for inline pipeline status.

+++
## Understanding GitLab CI

### What Is GitLab CI in Simple Terms

GitLab CI is the CI/CD system built into GitLab. Like GitHub Actions for GitHub, it requires no external tools — define your pipeline in a YAML file, push it, and GitLab runs it. It is particularly strong at environment tracking (showing which version is deployed where across all your environments) and merge request integration (pipeline status shown inline on every MR).

Organisations running self-hosted GitLab for compliance — common in Indian financial services and regulated industries — use GitLab CI because it stays entirely within their infrastructure.

### How It Works

```text
+------------------------------------------+
| .gitlab-ci.yml in repository root        |
+------------------------------------------+
                    |
              push or MR event
                    |
                    v
+------------------------------------------+
| GitLab pipeline created                  |
| Jobs assigned to stages                  |
| Dependency graph (DAG) resolved          |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Runner picks up job from queue           |
|                                          |
| Shared runner (GitLab SaaS)              |
|   OR                                     |
| Specific runner (your infrastructure)    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Job executes in Docker container         |
| Results: artifacts, reports, logs        |
| Environment deployment tracked           |
+------------------------------------------+
```

**Complete .gitlab-ci.yml:**

```yaml
## .gitlab-ci.yml

## Define the order of stages
stages:
  - build
  - test
  - scan
  - deploy

## Variables available to all jobs
variables:
  IMAGE_NAME: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  DOCKER_DRIVER: overlay2

## Reusable configuration with YAML anchors
.node-base: &node-base
  image: node:20-alpine
  cache:
    key: $CI_COMMIT_REF_SLUG
    paths:
      - node_modules/

build-image:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $IMAGE_NAME .
    - docker push $IMAGE_NAME

unit-tests:
  stage: test
  <<: *node-base  ## merge node-base config
  script:
    - npm ci
    - npm test -- --coverage --reporter=junit
  ## Publish JUnit test results to GitLab
  artifacts:
    reports:
      junit: junit.xml
    paths:
      - coverage/
    expire_in: 1 week

security-scan:
  stage: scan
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE_NAME

deploy-staging:
  stage: deploy
  script:
    - kubectl set image deployment/payment-api payment-api=$IMAGE_NAME -n staging
  environment:
    name: staging
    url: https://staging.payment.internal
  ## Rules control when this job runs
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy-production:
  stage: deploy
  script:
    - kubectl set image deployment/payment-api payment-api=$IMAGE_NAME -n production
  environment:
    name: production
    url: https://api.payment.razorpay.com
  ## Manual trigger only on main branch
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  needs:
    - deploy-staging  ## must deploy to staging first
```

### Practical Commands

```bash
## GitLab CLI -- view pipeline status
glab ci view
glab ci status

## View specific job logs
glab ci trace JOB_ID

## Retry a failed job
glab ci retry JOB_ID

## Cancel a pipeline
glab ci cancel PIPELINE_ID

## Trigger a pipeline via API
curl -X POST \
  -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/PROJECT_ID/pipeline" \
  -d "ref=main"
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Job stuck pending | Runner availability | No runners with matching tags |
| YAML syntax error | CI Lint tool in GitLab UI | Indentation and key names |
| Rules not matching | rules:if conditions | Variable names and values |
| Cache not working | Cache key and paths | Key must be consistent across runs |

> 💡 **Tip:** Use GitLab's built-in CI Lint tool (Settings > CI/CD > CI Lint) to validate your .gitlab-ci.yml before pushing. It catches YAML syntax errors, invalid keywords, and rule logic errors — much faster than push-and-see.

> 📌 **Remember:** GitLab CI predefined variables are your friends. `$CI_COMMIT_SHA` is the full commit hash. `$CI_COMMIT_SHORT_SHA` is the short version. `$CI_REGISTRY_IMAGE` is the full path to your project's container registry. `$CI_ENVIRONMENT_NAME` is the name of the environment being deployed to. Use these instead of hardcoding values.

> ⚠️ **Security:** Protect your production environment in GitLab (Settings > CI/CD > Environments > Edit > Protected). Protected environments restrict which branches can deploy and which users can manually trigger deployments — preventing a developer branch from accidentally deploying to production.

> 🔴 **Common Mistake:** Using `when: always` on deployment jobs. This deploys on every pipeline run regardless of branch, test results, or manual conditions. Use `rules:` blocks to explicitly define when deployment jobs should run — they should only run on specific branches (main, release/*) and after required stages pass.
===
---
term: GitOps
slug: gitops
cluster: cicd
---
A set of practices where the entire desired state of infrastructure and applications is stored in Git as the single source of truth. Changes are made via Git commits and pull requests — a reconciliation agent (ArgoCD, Flux) automatically applies them to the target environment.

+++
## GitOps

GitOps is a way of operating infrastructure and applications where Git is
the single source of truth for the desired state of a system, and a
software agent running inside the target environment continuously pulls
that state and reconciles the live system to match it.

### The Four GitOps Principles

* **Declarative** — the system's desired state is expressed as data
  (Kubernetes manifests, Helm values, Kustomize overlays), never as a
  sequence of imperative commands like `kubectl scale` run by a human.
* **Versioned and immutable** — the desired state is stored in Git, giving
  full history, diffs between any two points in time, and the ability to
  revert with a single `git revert` rather than reconstructing what changed.
* **Pulled automatically** — an agent inside the cluster (ArgoCD, Flux)
  pulls the desired state on its own schedule. Nothing external pushes
  into the cluster.
* **Continuously reconciled** — the agent does not just apply state once
  at deploy time; it keeps comparing live state to desired state forever
  and corrects drift whenever it appears.

### GitOps vs Push-Based CD

```text
+------------------------+    +------------------------+
| PUSH MODEL (traditional) |    | PULL MODEL (GitOps)    |
|                        |    |                        |
| CI has cluster creds   |    | Agent pulls from Git   |
| CI runs kubectl apply  |    | Agent applies + heals  |
| No record outside CI logs |    | Git history is the record |
+------------------------+    +------------------------+
```

In a push model, your CI system needs network access and credentials into
every cluster it deploys to — a meaningful blast radius if CI is ever
compromised. In a pull model, the cluster only needs read access to a Git
repository; nothing external needs write access to the cluster at all.

### App Repo vs Config Repo Separation

Most GitOps setups split the application source code from the rendered
deployment manifests into two repositories:

* **App repo** — application source code. CI builds and tests it, then
  builds and pushes a container image.
* **Config repo** — Kubernetes manifests, Helm values, or Kustomize
  overlays. CI opens a pull request here to bump the image tag after a
  successful build; ArgoCD or Flux only ever watches this repo.

```text
app-repo/                    config-repo/
  src/                         base/
  Dockerfile                     deployment.yaml
  .github/workflows/             service.yaml
    build.yml                  overlays/
                                  staging/
                                  production/
```

CRED's platform team, for example, structures deploys this way: a merge to
`app-repo/main` triggers a build, and the resulting image digest is what
gets written into a PR against `config-repo` — a human reviews that PR
before the digest reaches the production overlay.

### Drift Detection

Because the GitOps agent continuously reconciles, any manual change to the
cluster — a `kubectl edit` during an incident, a change made directly in
a cloud console — is detected on the next reconciliation pass. Depending on
configuration, the agent either reports the drift (manual sync mode) or
automatically reverts it (automated self-heal mode).

```yaml
syncPolicy:
  automated:
    selfHeal: true   # auto-revert drift back to Git state
    prune: true       # delete resources removed from Git
```

> 💡 **Tip:** During a declared incident, pause self-heal before making any
manual emergency change, or the GitOps agent will quietly undo your fix a
few minutes later. Record the emergency change in Git afterward so the
two states converge again.

### Audit Trail and Compliance

Every change to production state has a Git commit: an author, a timestamp,
and — if branch protection requires it — a reviewer's approval. For teams
operating in regulated environments (payments, fintech, anything Razorpay
or PhonePe-adjacent), this Git history doubles as the compliance audit log
for "who changed what in production, and who approved it" without any
separate change-management tooling.

> 📌 **Remember:** GitOps gives you an audit trail of *intended* state
changes (what was committed), not necessarily of every action the
reconciliation agent itself took. Pair Git history with the agent's own
operational logs (ArgoCD's application events, for example) if you need a
full picture of exactly when a change was applied to the live cluster.

> ⚠️ **Security:** The GitOps agent's service account inside the cluster
typically has broad apply permissions across the namespaces it manages.
Anyone who can merge to the config repo's protected branch effectively has
that level of access to the cluster — treat config repo write access with
the same care as direct cluster admin access.

> 🔴 **Common Mistake:** Running GitOps for most changes but keeping one
manual `kubectl apply` escape hatch "just for emergencies." That escape
hatch is the side door that breaks the entire audit and self-healing
guarantee GitOps is supposed to provide — emergency changes should still go
through Git, just on a faster review path.

### Troubleshooting Reference

| Symptom | Check | What to Look For |
|:---|:---|:---|
| Cluster state not matching Git | Agent's sync status (`argocd app get`) | Reconciliation paused, or sync policy set to manual |
| Manual fix keeps disappearing | Sync policy on the Application/Kustomization | `selfHeal`/auto-apply enabled, working as designed |
| New manifest never appears in cluster | Agent's source path configuration | Path or branch in the agent config doesn't match where the file was committed |
===
---
term: Helm
slug: helm-cicd
cluster: cicd
---
Helm is the package manager for Kubernetes that bundles manifests into reusable parameterised charts. In CI/CD pipelines, Helm deploys applications with environment-specific values — enabling the same chart to deploy to dev, staging, and production with different configurations.

+++
## Understanding Helm in CI/CD

### What Is Helm in Simple Terms

Helm is to Kubernetes what apt is to Ubuntu. Instead of managing dozens of separate YAML files for a Deployment, Service, Ingress, ConfigMap, and HPA, Helm packages them all into a single chart. You deploy the chart with `helm install` and configure it with a values file.

In CI/CD, Helm solves the configuration-per-environment problem: the same chart deploys to dev (2 replicas, small instance), staging (3 replicas, medium), and production (10 replicas, large) — just with different values files. One chart, one source of truth, multiple environments.

### How It Works

```text
+------------------------------------------+
| Helm Chart: payment-api/                 |
|   Chart.yaml    -- metadata, version     |
|   values.yaml   -- default values        |
|   templates/    -- Kubernetes manifests  |
|     deployment.yaml                      |
|     service.yaml                         |
|     ingress.yaml                         |
+------------------------------------------+
          |
          +-- values-staging.yaml (override)
          |   replicas: 3
          |   image.tag: abc123
          |
          +-- values-production.yaml (override)
          |   replicas: 10
          |   image.tag: abc123
          |
          v
+------------------------------------------+
| helm upgrade --install payment-api ./    |
| --values values-production.yaml          |
| --set image.tag=$IMAGE_TAG               |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kubernetes manifests rendered and applied|
+------------------------------------------+
```

**Helm in GitHub Actions pipeline:**

```yaml
steps:
  - uses: actions/checkout@v4

  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789:role/github-deploy
      aws-region: ap-south-1

  - name: Update kubeconfig
    run: aws eks update-kubeconfig --name mumbai-prod-cluster --region ap-south-1

  - name: Deploy with Helm
    run: |
      helm upgrade --install payment-api ./charts/payment-api \
        --namespace payment-api-production \
        --values ./charts/payment-api/values-production.yaml \
        --set image.repository=${{ env.ECR_REGISTRY }}/payment-api \
        --set image.tag=${{ github.sha }} \
        --set replicaCount=10 \
        --atomic \
        --timeout 5m \
        --wait
      ## --atomic: rollback automatically if deployment fails
      ## --wait: wait for all pods to be ready
      ## --timeout: fail if not ready within 5 minutes
```

**Chart values structure:**

```yaml
## values.yaml -- defaults
replicaCount: 2

image:
  repository: payment-api
  tag: latest  ## overridden in CI with git SHA
  pullPolicy: IfNotPresent

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
```

### Practical Commands

```bash
## Install or upgrade a release
helm upgrade --install release-name ./chart-dir \
  --namespace my-namespace --create-namespace

## Check what would change (dry run)
helm upgrade --dry-run --debug release-name ./chart-dir

## List all releases
helm list -A  ## across all namespaces

## Check release history
helm history payment-api -n production

## Rollback to previous version
helm rollback payment-api 2 -n production
## (2 = revision number from helm history)

## Uninstall a release
helm uninstall payment-api -n production

## Add community chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/postgresql
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Release stuck in pending-upgrade | `helm history release` | Previous upgrade failed and left lock |
| Template rendering error | `helm template ./chart` | Syntax error in template file |
| Values not applying | `helm get values release` | Check currently applied values |
| Pods not starting after helm apply | `kubectl describe pod` | Image pull error or resource limits |

> 💡 **Tip:** Use `helm upgrade --atomic` in CI pipelines. The `--atomic` flag makes the upgrade roll back automatically if any deployed resources fail to become ready within the timeout. Without it, a failed deployment leaves the release in a broken state that requires manual intervention.

> 📌 **Remember:** `helm upgrade --install` is the idempotent deployment command. It installs the chart if the release does not exist and upgrades it if it does. This means your CI pipeline runs the exact same command regardless of whether it is a first-time deploy or an update.

> ⚠️ **Security:** Never put secrets directly in values.yaml files committed to Git. Use Helm with an external secrets operator (External Secrets Operator, Sealed Secrets, or Vault) to inject secrets at deploy time. The values.yaml in your Git repository should contain only non-sensitive configuration.

> 🔴 **Common Mistake:** Using `helm install` instead of `helm upgrade --install` in CI. `helm install` fails if the release already exists — which it does on the second pipeline run. Always use `helm upgrade --install` in automated pipelines.
===
---
term: Jenkins
slug: jenkins
cluster: cicd
---
Jenkins is an open-source automation server widely used in enterprise environments for CI/CD pipelines. It uses a Groovy-based Jenkinsfile to define declarative pipelines with stages, agents, and post-build actions — running on self-hosted infrastructure with full customisation.

+++
## Understanding Jenkins

### What Is Jenkins in Simple Terms

Jenkins is the granddaddy of CI/CD servers. It has been running pipelines since 2011 and is still the dominant CI platform in large enterprise environments — banks, telcos, insurance companies, and any organisation that cannot use cloud-hosted CI for compliance reasons. Many Indian enterprises running on-premise infrastructure use Jenkins as their primary automation server.

The modern way to use Jenkins is through declarative Jenkinsfiles — pipeline configuration stored in the repository alongside the code, not configured through a UI.

### How It Works

```text
+------------------------------------------+
| Jenkins Controller                       |
| Web UI, job scheduling, plugin mgmt      |
| Stores build history, credentials        |
+------------------------------------------+
                    |
         distributes jobs to agents
                    |
          +---------+---------+
          |         |         |
          v         v         v
+----------+ +----------+ +----------+
| Agent 1  | | Agent 2  | | Agent 3  |
| Java     | | Node.js  | | Docker   |
| builds   | | builds   | | builds   |
+----------+ +----------+ +----------+

Or: dynamic Kubernetes agents
  Each build gets a fresh pod
  Pod terminates after build
```

**Declarative Jenkinsfile:**

```groovy
// Jenkinsfile
pipeline {
    agent none  // no global agent -- defined per stage

    environment {
        ECR_REGISTRY = '123456789.dkr.ecr.ap-south-1.amazonaws.com'
        IMAGE_NAME = 'payment-api'
        // Bind Jenkins credential to env var
        AWS_CREDENTIALS = credentials('aws-ecr-credentials')
    }

    stages {
        stage('Build') {
            agent { docker { image 'docker:24-dind' } }
            steps {
                script {
                    docker.build("${ECR_REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT}")
                    docker.withRegistry("https://${ECR_REGISTRY}") {
                        docker.image("${IMAGE_NAME}:${GIT_COMMIT}").push()
                    }
                }
            }
        }

        stage('Test') {
            // Run test and lint in parallel
            parallel {
                stage('Unit Tests') {
                    agent { docker { image 'node:20-alpine' } }
                    steps {
                        sh 'npm ci'
                        sh 'npm test'
                        junit 'test-results/*.xml'
                    }
                }
                stage('Lint') {
                    agent { docker { image 'node:20-alpine' } }
                    steps {
                        sh 'npm ci'
                        sh 'npm run lint'
                    }
                }
            }
        }

        stage('Deploy Staging') {
            agent { label 'k8s-deployer' }
            when {
                branch 'main'  // only on main branch
            }
            steps {
                sh "./deploy.sh staging ${GIT_COMMIT}"
            }
        }

        stage('Deploy Production') {
            agent { label 'k8s-deployer' }
            when { branch 'main' }
            // Pause and wait for human input
            input {
                message 'Deploy to production?'
                ok 'Deploy'
                submitter 'tech-leads'
            }
            steps {
                sh "./deploy.sh production ${GIT_COMMIT}"
            }
        }
    }

    post {
        success {
            slackSend channel: '#deployments',
                      message: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            slackSend channel: '#deployments',
                      color: 'danger',
                      message: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        always {
            cleanWs()  // clean workspace after every build
        }
    }
}
```

### Practical Commands

```bash
## Jenkins CLI
java -jar jenkins-cli.jar -s http://jenkins.internal \
  -auth admin:API_TOKEN build payment-api-pipeline

## Trigger build with parameters
java -jar jenkins-cli.jar -s http://jenkins.internal \
  build payment-api-pipeline \
  -p ENVIRONMENT=staging \
  -p VERSION=v1.2.3

## Get build log
java -jar jenkins-cli.jar -s http://jenkins.internal \
  console payment-api-pipeline 42  ## build number 42

## Restart Jenkins safely
java -jar jenkins-cli.jar -s http://jenkins.internal safe-restart
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Build stuck in queue | Agent availability | Agents offline or label mismatch |
| Credentials not found | Manage Jenkins > Credentials | Credential ID matches Jenkinsfile |
| Pipeline syntax error | Replay > edit and retry | Groovy syntax in Jenkinsfile |
| Workspace conflicts | Parallel build settings | Enable concurrent build isolation |

> 💡 **Tip:** Use the Jenkins Pipeline Syntax generator (available at http://jenkins.internal/pipeline-syntax/) to generate correct Groovy syntax for any plugin step. It is an interactive UI that produces snippet code — far faster than reading plugin documentation.

> 📌 **Remember:** Always use `agent none` at the pipeline level and declare agents per stage. Using a global agent means all stages run on the same machine sequentially. Per-stage agents allow parallel execution on different machines and Docker containers — which is how modern Jenkins pipelines run efficiently.

> ⚠️ **Security:** Store all credentials in the Jenkins Credentials Store — never hardcode passwords, API keys, or tokens in the Jenkinsfile. Use `credentials()` binding to inject them as environment variables. The Jenkinsfile is committed to Git and visible to anyone with repository access.

> 🔴 **Common Mistake:** Using scripted pipelines instead of declarative. Scripted pipelines are raw Groovy — powerful but fragile, hard to read, and difficult to validate. Declarative pipeline syntax is structured, validated before execution, and supports the full range of Jenkins features. Always start with declarative unless you have a specific reason that requires scripted.
===
---
term: Job
slug: cicd-job
cluster: cicd
---
A CI/CD job is a discrete unit of work within a pipeline stage that runs on a runner or agent. Each job runs in isolation, has its own set of steps, and produces a pass or fail result that determines whether dependent jobs can proceed.

+++
## Understanding CI/CD Jobs

### What Is a Job in Simple Terms

If a stage is a chapter, a job is a paragraph. Jobs are the actual executable units — the things that run commands, produce output, and succeed or fail. A Test stage might have three jobs: unit-tests, integration-tests, and coverage-check. All three can run in parallel because they do not depend on each other.

Job isolation is the key property: each job starts with a fresh environment. Environment variables set in one job do not leak to another. Files created in one job do not appear in another unless explicitly passed as artifacts. This isolation is what makes pipelines reproducible.

### How It Works

```text
+------------------------------------------+
| Stage: Test                              |
|                                          |
| +----------------+  +----------------+  |
| | Job: unit-test |  | Job: lint      |  |
| | Runner: ubuntu |  | Runner: ubuntu |  |
| | Steps:         |  | Steps:         |  |
| |   npm install  |  |   npm install  |  |
| |   npm test     |  |   npm run lint |  |
| | Result: PASS   |  | Result: PASS   |  |
| +----------------+  +----------------+  |
|         |                   |           |
|         +------- both pass--+           |
|                     |                   |
+------------------------------------------+
                      |
                      v
         Next stage unlocked
```

**Job with artifact output (GitHub Actions):**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      ## Expose image tag for downstream jobs
      image-tag: ${{ steps.tag.outputs.tag }}
    steps:
      - uses: actions/checkout@v4

      - name: Generate image tag
        id: tag
        run: echo "tag=${{ github.sha }}" >> $GITHUB_OUTPUT

      - name: Build and push
        run: |
          docker build -t payment-api:${{ steps.tag.outputs.tag }} .
          docker push payment-api:${{ steps.tag.outputs.tag }}

      - name: Save build report
        uses: actions/upload-artifact@v4
        with:
          name: build-report
          path: build-report.json

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download build report
        uses: actions/download-artifact@v4
        with:
          name: build-report

      - name: Run tests against image
        run: |
          IMAGE_TAG=${{ needs.build.outputs.image-tag }}
          docker run payment-api:$IMAGE_TAG npm test
```

### Practical Commands

```bash
## GitHub Actions -- cancel a running job
gh run cancel RUN_ID

## GitHub Actions -- list jobs in a run
gh run view RUN_ID --json jobs

## View specific job logs
gh run view RUN_ID --job JOB_ID --log

## GitLab -- cancel a specific job
glab ci cancel JOB_ID
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Job fails immediately | First step output | Missing dependency or wrong runner |
| Job timeout | Duration vs timeout setting | Increase timeout or fix hang |
| Jobs not running in parallel | needs dependency chain | Jobs not correctly declaring independence |
| Artifact not found in downstream job | upload/download action | Name mismatch between upload and download |

> 💡 **Tip:** Use job outputs (GitHub Actions) or artifact passing to share data between jobs without polluting the environment. A downstream job should declare exactly what it needs from upstream jobs — not assume global state.

> ⚠️ **Security:** Never run untrusted code from forks in a job that has access to secrets. In GitHub Actions, pull_request_target runs in the context of the base repository and has secret access — an attacker can craft a fork PR that exfiltrates secrets if your workflow uses pull_request_target incorrectly.

> 🔴 **Common Mistake:** Putting all pipeline logic into a single job with 30 sequential steps. A single job cannot run steps in parallel, cannot be partially retried, and produces a single long log that is hard to read. Split independent work into separate jobs with explicit dependencies using the needs keyword.

> 📌 **Remember:** Job isolation means environment variables set in one job are not available in another job in the same workflow. Use job outputs (outputs block + GITHUB_OUTPUT) to pass values between jobs, or store values in artifacts. This isolation is intentional — it prevents jobs from accidentally depending on each other's side effects.
===
---
term: Lead Time for Changes
slug: lead-time-changes
cluster: cicd
---
One of the four DORA metrics — measures the time from a code commit to that code running in production. Elite performers achieve lead times under one hour. Long lead times indicate slow pipelines, large batch sizes, or excessive manual gates.

+++
## Lead Time for Changes

Lead Time for Changes is one of the four DORA metrics. It measures the
elapsed time from a code commit to that same code running successfully in
production. It is a speed metric that captures the entire path a change
takes — code review, pipeline execution, and any approval gates — not just
how fast the pipeline itself runs.

### What Contributes to Lead Time

```text
+------------------------------------------+
| Commit pushed to feature branch          | <- t0
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| PR opened, waiting on review             | <- review wait
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| PR merged to main                        | <- t1
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Pipeline runs build/test/scan            | <- pipeline run
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Deploy job completes in production       | <- t2 = lead time
+------------------------------------------+
```

* **Code review wait time** — how long a pull request sits waiting for a
  reviewer before it is merged.
* **Pipeline run time** — build, test, and scan stage duration.
* **Approval gate wait time** — time spent waiting for a manual production
  approval after the pipeline has already passed.
* **Deployment execution time** — the actual rollout duration once
  approved (rolling update, canary steps, etc).

In most organisations measuring this for the first time, code review wait
time and approval gate wait time dominate the total — the pipeline itself
is often a small fraction of the overall lead time.

### Benchmark Bands

| Tier | Lead Time for Changes |
|:---|:---|
| Elite | Less than one hour |
| High | Between one day and one week |
| Medium | Between one month and six months |
| Low | More than six months |

A team at Zerodha shipping a trading-platform bug fix from commit to
production within the hour — automated tests, automated scan, automated
deploy to staging, and a fast on-call approval for production — sits in the
Elite band. A team where the same fix takes two weeks because of a weekly
release train sits in the Medium band, regardless of how fast its actual
pipeline runs.

### Measuring Lead Time

Compute the difference between the commit timestamp and the production
deploy completion timestamp for each change, then take the median (not the
mean, which is skewed badly by rare large changes) across a rolling window.

```python
from statistics import median
from datetime import datetime

def lead_time_hours(commit_ts, deploy_ts):
    fmt = "%Y-%m-%dT%H:%M:%SZ"
    return (datetime.strptime(deploy_ts, fmt) - datetime.strptime(commit_ts, fmt)).total_seconds() / 3600

lead_times = [lead_time_hours(c, d) for c, d in pairs]  # pairs pre-fetched from API
print(f"Median lead time: {median(lead_times):.2f} hours")
```

### Common Bottlenecks and How to Reduce Them

* **Large pull requests** — break work into smaller PRs that can be
  reviewed and merged within hours, not days.
* **Slow test suites** — separate a fast unit suite that gates every
  merge from a slower integration/E2E suite that runs less frequently.
* **Stacked manual approvals** — a single production approval gate is
  reasonable; three separate sign-offs from three different teams for the
  same change usually is not.
* **Batched release trains** — deploying once a week regardless of how
  fast individual changes are ready caps lead time at "time until the next
  scheduled train," not the actual time the change took to build.

> 💡 **Tip:** If you only fix one bottleneck first, fix code review wait
time — it is usually the largest single contributor and the cheapest to
improve (smaller PRs, clearer review ownership, a review SLA).

> 📌 **Remember:** Lead Time for Changes and Deployment Frequency are
closely related but not the same measurement — a team can have a fast
pipeline (short lead time per change) while still batching changes into
infrequent releases (low deployment frequency), if changes sit ready but
unshipped.

> ⚠️ **Security:** A very short lead time with weak gating can mean
security scans are being skipped or treated as advisory rather than
blocking. Make sure SAST and dependency scan stages remain blocking gates
even as you optimise the rest of the pipeline for speed.

> 🔴 **Common Mistake:** Measuring lead time only from "PR merged" to
"deployed," ignoring the time the PR spent waiting for review. This
produces a flattering number that hides the actual largest bottleneck in
most organisations.

### Troubleshooting Reference

| Symptom | Check | What to Look For |
|:---|:---|:---|
| Lead time looks unrealistically short | Confirm the start timestamp used | Measurement starting at PR merge instead of first commit |
| Lead time has huge variance | Compare median vs mean across the window | A few very large, long-reviewed PRs skewing the mean upward |
| Lead time not improving despite faster pipeline | Break down by phase (review wait, pipeline, approval) | Approval gate or review wait time dominating, not pipeline run time |
===
---
term: MTTR
slug: mttr
cluster: cicd
---
One of the four DORA metrics — measures the average time to restore service after a production incident. Elite performers restore in under one hour. MTTR is driven by detection speed, rollback speed, and on-call runbook quality.

+++
## MTTR (Mean Time to Restore)

MTTR is one of the four DORA metrics. It measures the average time it
takes to restore service after a production incident — most commonly an
incident caused by a deployment. It is a stability metric: a low MTTR
means that when something does break, the organisation recovers quickly,
which matters because some failure rate above zero is unavoidable at
scale — the real differentiator between elite and low-performing teams is
how fast they bounce back, not whether failures happen at all.

### The Four Components of MTTR

```text
+------------------------------------------+
| Incident starts: deploy breaks service   | <- t0
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Detection: alert fires or report comes   | <- t1
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Diagnosis: on-call identifies the cause  | <- t2
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Rollback or fix applied                  | <- t3
+------------------------------------------+
                      |
                      v
+------------------------------------------+
| Verification: service confirmed healthy  | <- t4 = restored
+------------------------------------------+
```

* **Detection** — the time between the incident actually starting and
  someone (or some alert) noticing it.
* **Diagnosis** — the time between noticing something is wrong and
  identifying which deployment or change actually caused it.
* **Rollback or fix** — the time it takes to execute the recovery, whether
  that is `kubectl rollout undo`, an ArgoCD sync to a previous revision, or
  a feature flag flip.
* **Verification** — the time it takes to confirm the service is actually
  healthy again, not just that the rollback command exited successfully.

### Benchmark Bands

| Tier | MTTR |
|:---|:---|
| Elite | Less than one hour |
| High | Less than one day |
| Medium | Between one day and one week |
| Low | More than six months |

### What Makes MTTR Long

* **Missing or noisy alerts** — if detection depends on a customer
  noticing and filing a support ticket, the detection phase alone can
  consume most of the incident's duration.
* **Slow or manual rollback** — if recovering means SSHing into a server
  and manually reverting a config file, rollback time dominates. Automated
  rollback (`kubectl rollout undo`, ArgoCD revision sync) collapses this
  phase to minutes.
* **Unclear runbooks** — an on-call engineer who has to figure out from
  scratch which dashboard to check and which command to run loses time
  during diagnosis that a clear, tested runbook would have saved.
* **No clear rollback owner during the incident** — diffused
  responsibility ("is someone handling this?") delays the rollback
  decision itself, independent of how fast the rollback mechanism is.

### How to Measure MTTR

```sql
SELECT AVG(EXTRACT(EPOCH FROM (resolved_at - opened_at)) / 60) AS mttr_minutes
FROM incidents
WHERE opened_at > NOW() - INTERVAL '30 days'
  AND caused_by_deployment_id IS NOT NULL;
```

Use the median alongside the average — a single very long incident (a
multi-hour database migration gone wrong) can pull the average MTTR far
above what a typical incident actually looks like.

### The Relationship Between Rollback Speed and MTTR

The single highest-leverage investment most teams can make to reduce MTTR
is removing the human from the rollback decision path entirely for the
common case. A CRED-style platform team running Argo Rollouts with
automated analysis can detect an error-rate spike and roll back within
minutes, fully automatically — versus an on-call engineer who has to be
paged, wake up, open a laptop, and manually run the rollback command, which
routinely adds 15 to 30 minutes before the rollback even starts.

> 💡 **Tip:** Rehearse rollbacks in staging on a schedule (a lightweight
form of chaos engineering), not just write a runbook and hope it works
when it matters. A rollback procedure no one has actually run before
real pressure is a leading cause of long diagnosis-and-fix phases.

> 📌 **Remember:** MTTR is measured from when the incident actually
*started* (when the bad deploy went live), not from when someone opened a
ticket in the incident tracker — those two timestamps can be very
different if detection is slow.

> ⚠️ **Security:** During an active incident, the pressure to restore
service fast can lead to bypassing normal access controls (an engineer
using a personal admin credential instead of the proper deploy pipeline).
Keep a documented, pre-approved "break glass" procedure for emergency
access so speed during an incident does not come at the cost of an
unaudited access path.

> 🔴 **Common Mistake:** Optimising only the rollback mechanism's speed
while leaving detection slow. A rollback that takes ninety seconds does
not help if it takes forty minutes for anyone to notice the deploy broke
something in the first place — detection and rollback speed both need
investment.

### Troubleshooting Reference

| Symptom | Check | What to Look For |
|:---|:---|:---|
| MTTR much higher than expected | Break the incident down into its four phases | Detection or diagnosis phase dominating, not the actual rollback |
| MTTR skewed very high by one incident | `SELECT MAX(resolved_at - opened_at) FROM incidents` | A single long-running incident (often a data issue, not a simple rollback) pulling the average up |
| MTTR not improving despite faster rollback tooling | Time from alert firing to rollback command execution | On-call engineer paged but slow to start the rollback, indicating a runbook or ownership gap |
===
---
term: OIDC for CI/CD
slug: cicd-oidc
cluster: cicd
---
OIDC (OpenID Connect) for CI/CD allows pipelines to assume cloud provider roles using short-lived tokens instead of long-lived static credentials. GitHub Actions, GitLab CI, and other platforms issue OIDC tokens that AWS, GCP, and Azure accept in exchange for temporary access credentials.

+++
## Understanding OIDC for CI/CD

### What Is OIDC for CI/CD in Simple Terms

OIDC for CI/CD eliminates the most dangerous secret in your pipeline: long-lived cloud credentials. Instead of storing an AWS access key and secret key as CI secrets (where they never expire, must be manually rotated, and can be exfiltrated), OIDC lets GitHub Actions prove its identity to AWS using a cryptographically signed short-lived token. AWS exchanges this token for temporary 15-minute credentials scoped to exactly the permissions you specify.

No secrets to store. No rotation schedules. No leaked credentials to revoke. If the token is somehow intercepted, it expires in minutes.

### How It Works

```text
+------------------------------------------+
| GitHub Actions job starts                |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| GitHub generates OIDC token              |
| Token contains:                          |
|   iss: token.actions.githubusercontent.com|
|   sub: repo:razorpay/payment-api:ref:main|
|   aud: sts.amazonaws.com                |
|   exp: now + 15 minutes                 |
+------------------------------------------+
                    |
        sent to AWS STS
                    |
                    v
+------------------------------------------+
| AWS STS validates token                  |
| Checks: issuer, subject, audience        |
| Matches IAM role trust policy            |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| AWS returns temporary credentials        |
| Access key, secret key, session token    |
| Valid for 15 minutes                     |
| Scoped to the assumed IAM role           |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Job uses credentials for AWS operations  |
| Push to ECR, deploy to EKS, etc.         |
+------------------------------------------+
```

**GitHub Actions OIDC with AWS setup:**

```yaml
## Step 1: Workflow permissions (required for OIDC)
permissions:
  id-token: write   ## allows requesting OIDC token
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      ## Step 2: Use the OIDC action -- no secrets needed
      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/github-deploy-role
          aws-region: ap-south-1
          ## role-session-name appears in CloudTrail logs
          role-session-name: github-actions-${{ github.run_id }}

      ## Now AWS CLI and SDKs work without explicit credentials
      - name: Push to ECR
        run: |
          aws ecr get-login-password --region ap-south-1 | \\
            docker login --username AWS --password-stdin \\
            123456789.dkr.ecr.ap-south-1.amazonaws.com
          docker push 123456789.dkr.ecr.ap-south-1.amazonaws.com/payment-api:${{ github.sha }}
```

**AWS IAM trust policy for GitHub OIDC:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub":
            "repo:razorpay/payment-api:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

**GitLab CI OIDC with AWS:**

```yaml
deploy:
  image: amazon/aws-cli:latest
  id_tokens:
    AWS_OIDC_TOKEN:
      aud: sts.amazonaws.com
  script:
    - |
      CREDS=$(aws sts assume-role-with-web-identity \\
        --role-arn arn:aws:iam::123456789:role/gitlab-deploy-role \\
        --role-session-name gitlab-ci-$CI_JOB_ID \\
        --web-identity-token $AWS_OIDC_TOKEN \\
        --query 'Credentials' \\
        --output json)
      export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r .AccessKeyId)
      export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r .SecretAccessKey)
      export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r .SessionToken)
      aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_URL
```

### Practical Commands

```bash
## Create OIDC provider in AWS (one-time setup)
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1

## Create IAM role with trust policy
aws iam create-role \
  --role-name github-deploy-role \
  --assume-role-policy-document file://trust-policy.json

## Attach permissions to the role
aws iam attach-role-policy \
  --role-name github-deploy-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy

## Test OIDC locally (debug)
aws sts get-caller-identity  ## shows which role is assumed
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| OIDC auth fails | Trust policy sub condition | Repo name, branch, ref format must match exactly |
| Credentials expire during job | Role session duration | Increase max_session_duration on IAM role |
| Wrong role assumed | role-to-assume ARN | Check ARN for typos, account ID |
| Works on main, fails on branch | Trust policy condition | `StringLike` with `*` for all branches |

> 💡 **Tip:** Use `StringLike` with a wildcard in the trust policy subject condition to allow all branches: `"repo:razorpay/payment-api:*"`. For production deployments, restrict to main only: `"repo:razorpay/payment-api:ref:refs/heads/main"`. This lets feature branches use OIDC for staging but prevents them from accessing production credentials.

> 📌 **Remember:** The `id-token: write` permission must be declared in the GitHub Actions workflow for OIDC to work. Without it, the workflow cannot request an OIDC token from GitHub and the `configure-aws-credentials` action will fail silently or with a cryptic error. Always declare this permission explicitly.

> ⚠️ **Security:** Scope IAM roles created for GitHub Actions to the minimum permissions needed. A role used for ECR push should have `ecr:GetAuthorizationToken` and `ecr:BatchCheckLayerAvailability`, `ecr:PutImage` -- not `AdministratorAccess`. The trust policy restricts WHICH pipelines can assume the role; the IAM policy restricts WHAT they can do after assuming it. Both must be correctly scoped.

> 🔴 **Common Mistake:** Forgetting to add the GitHub OIDC provider to your AWS account before creating the IAM role. The trust policy references the OIDC provider ARN -- if the provider does not exist in your account, the `AssumeRoleWithWebIdentity` call will fail with an error about an invalid principal. Create the OIDC provider first, then create the IAM role.
===
---
term: Pipeline
slug: cicd-pipeline
cluster: cicd
---
A CI/CD pipeline is an automated sequence of stages that takes source code from a Git commit through building, testing, scanning, and deploying to production — eliminating manual steps and ensuring every change follows the same verified path to release.

+++
## Understanding CI/CD Pipelines

### What Is a Pipeline in Simple Terms

A pipeline is an assembly line for software. Raw material enters at one end (a Git commit), passes through a series of automated checks and transformations (build, test, scan, deploy), and comes out the other end as running software in production. Every car that comes off an assembly line went through the same process. Every deployment that reaches production went through the same pipeline.

Before CI/CD pipelines, deploying software at Swiggy meant someone running scripts manually, hoping the steps were in the right order, discovering broken dependencies in production. Pipelines made this process repeatable, auditable, and automatic.

### How It Works

```text
+------------------------------------------+
| Trigger: git push to main branch         |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Stage 1: Build                           |
| Compile code, build Docker image,        |
| push to container registry               |
+------------------------------------------+
                    |
              pass or fail
                    |
                    v
+------------------------------------------+
| Stage 2: Test                            |
| Unit tests, integration tests,           |
| coverage gate enforcement                |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Stage 3: Scan                            |
| Image vulnerability scan (Trivy),        |
| SAST (Semgrep), dependency audit         |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Stage 4: Deploy                          |
| Dev: automatic                           |
| Staging: automatic                       |
| Production: manual approval gate         |
+------------------------------------------+
```

**Pipeline as code:**

```yaml
## .github/workflows/deploy.yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t payment-api:${{ github.sha }} .

  test:
    needs: build    ## runs after build completes
    runs-on: ubuntu-latest
    steps:
      - name: Run tests
        run: npm test

  deploy:
    needs: test     ## runs after test completes
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: ./scripts/deploy.sh staging
```

### Practical Commands

```bash
## GitHub CLI -- trigger a pipeline manually
gh workflow run deploy.yaml

## GitHub CLI -- view pipeline run status
gh run list --workflow=deploy.yaml
gh run view RUN_ID

## GitLab -- trigger pipeline via API
curl -X POST \
  -F token=PIPELINE_TRIGGER_TOKEN \
  -F ref=main \
  https://gitlab.com/api/v4/projects/PROJECT_ID/trigger/pipeline

## Jenkins -- trigger build via CLI
java -jar jenkins-cli.jar -s http://jenkins.internal build payment-api-pipeline

## View pipeline logs
gh run view RUN_ID --log
```

### Troubleshooting

| Symptom | First Check | What to Look For |
|:--- |:--- |:--- |
| Pipeline not triggering | Check branch protection and trigger config | Branch name matches trigger filter |
| Stage fails silently | Check job logs | Exit code and last command output |
| Pipeline too slow | Profile each stage duration | Parallelise independent jobs |
| Flaky tests causing failures | Track failure patterns | Tests depending on external state |

> 💡 **Tip:** Store your pipeline configuration as code in the same repository as the application. When a pipeline change breaks the build, you can trace it through the same Git history as the application code — and revert both together.

> 📌 **Remember:** Artifact promotion is the most important pipeline discipline: the Docker image built and tested in Stage 1 must be the exact same image deployed in Stage 4. Never rebuild the image for each environment — rebuilding can introduce differences that invalidate everything the tests verified.

> ⚠️ **Security:** A CI/CD pipeline has access to production deployment credentials, container registries, and cloud accounts. Treat pipeline configuration with the same security discipline as application code. Never print secrets to logs, always use secret masking, and audit who can approve production deployments.

> 🔴 **Common Mistake:** Adding more stages and checks to a pipeline that is already slow instead of making existing stages faster. A pipeline that takes 45 minutes trains engineers to stop watching it and context-switch away. Aim for under 10 minutes to staging and under 20 minutes to production.
===
---
term: Runner
slug: cicd-runner
cluster: cicd
---
A CI/CD runner is the machine or container that executes jobs in a pipeline. GitHub-hosted runners are managed ephemeral VMs. Self-hosted runners run on your own infrastructure — giving control over hardware, networking, installed tools, and access to private resources.

+++
## Understanding CI/CD Runners

### What Is a Runner in Simple Terms

A runner is the worker that actually runs your pipeline jobs. When GitHub Actions starts a job, it needs somewhere to execute the commands — that somewhere is a runner. Think of runners as the factory workers on your assembly line: the pipeline is the process, the runner is the person (or machine) doing the work.

GitHub-hosted runners are virtual machines that GitHub spins up for each job and terminates when the job completes. Self-hosted runners are machines you manage — physical servers, VMs, or Kubernetes pods — that stay registered with your CI platform and pick up jobs from a queue.

### How It Works

```text
+------------------------------------------+
| GitHub Actions Workflow                  |
| job: build                               |
| runs-on: ubuntu-latest                   |
+------------------------------------------+
                    |
            job queued
                    |
                    v
+------------------------------------------+
| GitHub picks an available runner         |
|                                          |
| GitHub-hosted:                           |
|   Fresh Ubuntu VM, 2 vCPU, 7GB RAM      |
|   Pre-installed: Node, Python, Docker   |
|   Cost: billed per minute               |
|   Terminated after job completes        |
+------------------------------------------+
          OR
+------------------------------------------+
| Self-hosted:                             |
|   Your server/VM/Kubernetes pod          |
|   Custom tools, faster network,          |
|   access to private resources            |
|   Cost: your infrastructure              |
+------------------------------------------+
```

**Runner selection by label:**

```yaml
jobs:
  build:
    ## GitHub-hosted runner
    runs-on: ubuntu-latest

  deploy-prod:
    ## Self-hosted runner with specific label
    ## Only runs on your runner in the production VPC
    runs-on: [self-hosted, production, linux]

  build-arm:
    ## GitHub-hosted ARM runner
    runs-on: ubuntu-latest
    strategy:
      matrix:
        platform: [linux/amd64, linux/arm64]
```

**Self-hosted runner setup:**

```bash
## Download runner package
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64-2.311.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.311.0/actions-runner-linux-x64-2.311.0.tar.gz
tar xzf ./actions-runner-linux-x64-2.311.0.tar.gz

## Configure runner (get token from GitHub repo settings)
./config.sh \
  --url https://github.com/razorpay/payment-api \
  --token RUNNER_TOKEN \
  --labels production,linux,payment-vpc

## Install as a service
sudo ./svc.sh install
sudo ./svc.sh start

## GitLab runner registration
gitlab-runner register \
  --url https://gitlab.com \
  --token REGISTRATION_TOKEN \
  --executor docker \
  --docker-image alpine:latest \
  --description payment-api-runner
```

### Practical Commands

```bash
## GitHub CLI -- list runners for a repository
gh api repos/OWNER/REPO/actions/runners

## List runner groups
gh api orgs/ORG/actions/runner-groups

## GitLab -- check runner status
gitlab-runner status
gitlab-runner list

## Jenkins -- check node status
java -jar jenkins-cli.jar -s http://jenkins.internal list-nodes
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Job queued but not starting | Runner availability | All runners busy or offline |
| Self-hosted runner offline | Runner service status | `./svc.sh status` on runner machine |
| Tool not found on runner | Runner image/labels | Use correct runner label for required tools |
| Runner picking wrong jobs | Label configuration | Labels must match exactly |

> ⚠️ **Security:** Never use self-hosted runners on public repositories unless you have implemented strict security controls. A malicious PR can execute arbitrary code on your self-hosted runner — which may have access to production credentials and infrastructure. Use GitHub-hosted runners for public repos and self-hosted only for private repos with restricted access.

> 📌 **Remember:** GitHub-hosted runners start fresh every time — nothing persists between jobs. If Job A installs a tool, Job B does not have it. Use setup actions (actions/setup-node, actions/setup-python) at the start of each job, or build a custom runner image with your tools pre-installed.

> 🔴 **Common Mistake:** Installing tools directly on a self-hosted runner instead of using Docker containers or setup actions. A runner that has been manually configured over time becomes a snowflake — impossible to reproduce, impossible to scale horizontally, and a nightmare when the machine needs to be replaced. Keep runners stateless and install tools per-job using setup actions or Docker.

> 💡 **Tip:** Use runner labels to target specific hardware for specific jobs. A Docker build job that benefits from a high-core-count machine can use `runs-on: [self-hosted, high-cpu]`. An ARM image build runs on `runs-on: [self-hosted, arm64]`. Label your runners by capability, not by machine name, so you can scale horizontally.
===
---
term: SAST
slug: sast
cluster: cicd
---
SAST (Static Application Security Testing) scans source code or compiled binaries for security vulnerabilities without executing the program. Integrated into CI pipelines, tools like Semgrep, SonarQube, and CodeQL catch injection flaws, secrets, and insecure patterns before code reaches production.

+++
## Understanding SAST

### What Is SAST in Simple Terms

SAST is a security reviewer that reads your code automatically. Instead of waiting for a penetration test or a security audit, SAST runs on every pull request and flags potential vulnerabilities before the code is merged. SQL injection risks, hardcoded passwords, insecure cryptography, path traversal bugs -- SAST catches these at the earliest and cheapest point in the development lifecycle.

At Razorpay, every pull request is scanned by Semgrep before it can be merged. Engineers see security feedback alongside test results -- in the same PR, at the same time.

### How It Works

```text
+------------------------------------------+
| Source code (PR or commit)               |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| SAST Tool parses code                    |
| Builds AST (Abstract Syntax Tree)        |
| No code execution needed                 |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Matches patterns against rule sets       |
| Rule: user input reaches SQL query?      |
| Rule: private key in string literal?     |
| Rule: MD5 used for password hashing?     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Findings with severity: INFO/WARN/ERROR  |
| File, line number, explanation           |
| Pass/fail based on severity threshold    |
+------------------------------------------+
```

**SAST in GitHub Actions with Semgrep:**

```yaml
  sast-scan:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4

      - name: Run Semgrep SAST
        uses: semgrep/semgrep-action@v1
        with:
          ## Pre-built rulesets for common vulnerability classes
          config: >
            p/nodejs
            p/secrets
            p/sql-injection
            p/xss
            p/owasp-top-ten
          ## Generate SARIF for GitHub Security tab
          generateSarif: true

      - name: Upload SARIF to GitHub Security tab
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: semgrep.sarif

  ## CodeQL for deeper analysis (GitHub native)
  codeql:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript
      - uses: github/codeql-action/autobuild@v3
      - uses: github/codeql-action/analyze@v3
```

**Semgrep custom rules:**

```yaml
## .semgrep/custom-rules.yaml
## Block patterns specific to your codebase
rules:
  ## Catch direct database queries without parameterisation
  - id: unsafe-query-construction
    pattern: |
      db.query("..." + $INPUT)
    message: |
      Direct string concatenation in SQL query.
      Use parameterised queries: db.query(sql, [params])
    severity: ERROR
    languages: [javascript]

  ## Catch console.log of potentially sensitive objects
  - id: log-sensitive-data
    pattern: console.log($REQ.body)
    message: Logging request body may expose passwords or tokens.
    severity: WARNING
    languages: [javascript]
```

### Practical Commands

```bash
## Install Semgrep
pip install semgrep

## Run locally before committing
semgrep --config=p/nodejs src/
semgrep --config=p/secrets .

## Run with specific rule file
semgrep --config=.semgrep/custom-rules.yaml src/

## Output JSON for processing
semgrep --config=p/owasp-top-ten --json src/ | \
  jq '.results[] | {file: .path, line: .start.line, message: .extra.message}'

## SonarQube scan (if using SonarQube)
sonar-scanner \
  -Dsonar.projectKey=payment-api \
  -Dsonar.sources=src/ \
  -Dsonar.host.url=https://sonar.internal \
  -Dsonar.token=$SONAR_TOKEN
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Too many false positives | Review rules used | Disable overly broad rules |
| SAST blocking on old code | Baseline file | Semgrep supports baseline to ignore existing findings |
| Scan too slow | Rule count | Use targeted rulesets, not p/all |

> 💡 **Tip:** Start SAST with `p/secrets` ruleset only. Secret detection has very low false positive rates and catches real critical issues -- API keys, passwords, private keys accidentally committed. Once the team is comfortable with SAST blocking pipelines, gradually add broader rulesets like `p/owasp-top-ten`.

> 📌 **Remember:** SAST finds potential vulnerabilities in code -- it does not prove they are exploitable. A SQL injection finding still needs to be reviewed to confirm the input actually reaches the database without sanitisation. SAST is a signal, not a verdict. Triage findings by severity and context.

> ⚠️ **Security:** Configure SAST to block only on HIGH and CRITICAL findings. Blocking on MEDIUM and LOW creates noise that causes teams to ignore the scanner entirely. A blocked pipeline with genuine HIGH findings gets fixed. A pipeline blocked every day on INFO findings gets `continue-on-error: true` added and never gets fixed.

> 🔴 **Common Mistake:** Running SAST as a reporting-only step that never blocks the pipeline. If SAST findings do not block merges, engineers stop reading them within a week. SAST must be a gate -- HIGH and CRITICAL findings block the PR. This is the only way to ensure findings get fixed rather than accumulated.
===
---
term: Stage
slug: cicd-stage
cluster: cicd
---
A CI/CD stage is a logical grouping of related jobs within a pipeline representing one phase of delivery — such as Build, Test, Scan, or Deploy. Stages run sequentially and a failed stage blocks all subsequent stages from running.

+++
## Understanding CI/CD Stages

### What Is a Stage in Simple Terms

A stage is one chapter in the pipeline story. Build is chapter one. Test is chapter two. If chapter two fails, you do not proceed to chapter three. This gate behaviour is the entire point of stages: a failed test should prevent a deployment, not just be noted and ignored.

Think of stages as quality checkpoints on an assembly line. A car does not move to the paint shop until the body shop confirms the frame is correct. Code does not move to deployment until the test stage confirms it works.

### How It Works

```text
+------------------------------------------+
| Stage 1: Build                           |
| Jobs: compile, docker-build, push-image  |
+------------------------------------------+
                    |
            all jobs pass?
           /              \
         yes               no
          |                 |
          v                 v
+------------------+  +------------------+
| Stage 2: Test    |  | PIPELINE BLOCKED |
| Jobs: unit-test  |  | Deploy blocked   |
| integration-test |  | Notify engineer  |
| coverage-check   |  +------------------+
+------------------+
          |
    all jobs pass?
          |
          v
+------------------------------------------+
| Stage 3: Deploy                          |
| Jobs: deploy-staging, smoke-test         |
+------------------------------------------+
```

**Stage definition in GitHub Actions (jobs with needs):**

```yaml
jobs:
  build:              ## Stage 1
    runs-on: ubuntu-latest
    steps:
      - run: docker build .

  unit-test:          ## Stage 2 (parallel with lint)
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  lint:               ## Stage 2 (parallel with unit-test)
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: npm run lint

  security-scan:      ## Stage 3 (after both Stage 2 jobs)
    needs: [unit-test, lint]
    runs-on: ubuntu-latest
    steps:
      - run: trivy image payment-api:${{ github.sha }}

  deploy:             ## Stage 4
    needs: security-scan
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

**Stage definition in GitLab CI:**

```yaml
stages:
  - build
  - test
  - scan
  - deploy

build-image:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .

unit-tests:
  stage: test
  script:
    - npm test

trivy-scan:
  stage: scan
  script:
    - trivy image $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

deploy-staging:
  stage: deploy
  script:
    - ./deploy.sh staging
```

### Practical Commands

```bash
## GitHub Actions -- rerun a failed stage only
gh run rerun RUN_ID --failed

## GitLab -- retry a specific failed job
glab ci retry JOB_ID

## Jenkins -- replay a failed build
## In Jenkinsfile: use retry(3) step for transient failures
## stage('Test') {
##   retry(3) { sh 'npm test' }
## }
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Stage skipped unexpectedly | Review job conditions | if/when conditions blocking execution |
| Stage hangs with no output | Check timeout settings | Job timeout too short or process waiting |
| Parallel jobs causing conflicts | Check shared state | Jobs writing to same files or ports |

> 💡 **Tip:** Name stages after their purpose, not their tools. Call it Test not jest. Call it Scan not trivy. Tools change; stages do not. A pipeline named after tools requires renaming when you switch from Jest to Vitest.

> 📌 **Remember:** Every stage is a gate. A gate only has value if it actually blocks. If your Test stage is allowed to fail without blocking deployment, it is not a gate — it is decoration. Every stage must be configured to block the pipeline on failure.

> ⚠️ **Security:** Stages that deploy to production must require explicit human approval via environment protection rules. An automated pipeline that deploys to production without a gate is a single point of failure — a bug in CI configuration can push broken code to production without anyone reviewing it.

> 🔴 **Common Mistake:** Creating a single monolithic stage that runs build, test, scan, and deploy all at once. When that stage fails, you cannot tell which part failed without reading all the logs. Split concerns into distinct named stages so failures are immediately visible and targeted retries are possible.
===
---
term: Test Coverage Gate
slug: test-coverage-gate
cluster: cicd
---
A test coverage gate is a CI pipeline rule that fails the build if code test coverage drops below a defined threshold. Coverage gates enforce a minimum quality standard and prevent developers from shipping new code without corresponding tests.

+++
## Understanding Test Coverage Gates

### What Is a Test Coverage Gate in Simple Terms

A coverage gate is a contract: every PR must maintain at least X% test coverage, or it cannot merge. Without a gate, test coverage silently erodes. Engineers under time pressure skip tests, coverage drops from 85% to 70% to 50%, and eventually the test suite is so incomplete it provides no meaningful safety net.

With a gate, the decline is automatic: the pipeline fails, the PR cannot merge, and the engineer must either write the tests or refactor the code to be covered by existing tests.

### How It Works

```text
+------------------------------------------+
| Test runner executes test suite          |
| Instruments code to track execution      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Coverage report generated                |
| Lines covered: 847 / 1052 = 80.5%       |
| Branches covered: 234 / 310 = 75.5%     |
| Functions covered: 198 / 220 = 90.0%    |
+------------------------------------------+
                    |
             compare to threshold
            /              \
       meets               below
      threshold           threshold
          |                   |
          v                   v
    +----------+       +------------+
    | Pipeline |       | Pipeline   |
    | PASSES   |       | FAILS      |
    +----------+       | PR blocked |
                       +------------+
```

**Coverage types:**

```text
Line coverage:    % of code lines executed by at least one test
Branch coverage:  % of if/else branches tested (both true and false)
Function coverage: % of functions called by at least one test
Statement coverage: % of individual statements executed

Line coverage is the most common gate.
Branch coverage is stricter -- catches untested else branches.

Recommended minimums:
  Line coverage:    80%
  Branch coverage:  70%
  Function coverage: 85%
```

**Coverage gate in GitHub Actions (Node.js):**

```yaml
  coverage-gate:
    runs-on: ubuntu-latest
    needs: unit-test
    steps:
      - uses: actions/checkout@v4

      - uses: actions/download-artifact@v4
        with:
          name: coverage-report

      - name: Check coverage thresholds
        run: |
          LINES=$(jq '.total.lines.pct' coverage/coverage-summary.json)
          BRANCHES=$(jq '.total.branches.pct' coverage/coverage-summary.json)
          FUNCTIONS=$(jq '.total.functions.pct' coverage/coverage-summary.json)

          echo "Lines:     $LINES%"
          echo "Branches:  $BRANCHES%"
          echo "Functions: $FUNCTIONS%"

          fail=false
          (( $(echo "$LINES < 80" | bc -l) )) && {
            echo "::error::Line coverage $LINES% below 80%"
            fail=true
          }
          (( $(echo "$BRANCHES < 70" | bc -l) )) && {
            echo "::error::Branch coverage $BRANCHES% below 70%"
            fail=true
          }
          [ "$fail" = true ] && exit 1 || echo 'Coverage gate passed'
```

**Jest configuration for coverage thresholds:**

```json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "lines": 80,
        "branches": 70,
        "functions": 85,
        "statements": 80
      },
      "./src/payments/": {
        "lines": 95
      }
    }
  }
}
```

### Practical Commands

```bash
## Run tests with coverage
npx jest --coverage
python -m pytest --cov=src --cov-report=term-missing
go test ./... -coverprofile=coverage.out && go tool cover -html=coverage.out

## Check coverage without running tests (from saved report)
npx nyc report --reporter=text-summary

## Fail if below threshold (for CI use)
npx jest --coverage --coverageThreshold='{"global":{"lines":80}}'

## Coverage diff: only check new code in PR
npx jest --coverage --changedSince=origin/main
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Coverage drops suddenly | `git diff` + coverage report | Uncovered code in recent commits |
| Coverage gate passes but quality low | Branch vs line coverage | Switch to stricter branch coverage |
| Coverage gaming | Review what is being tested | Tests that execute code without assertions |

> 💡 **Tip:** Use per-directory coverage thresholds for critical code paths. Set `./src/payments/` to require 95% coverage and `./src/utils/` to require 75%. This ensures your most critical business logic is heavily tested without applying the strictest threshold everywhere.

> 📌 **Remember:** Coverage percentage measures code execution, not assertion quality. A test that calls every function but asserts nothing will show 100% coverage. Coverage gates prevent coverage from dropping -- they do not guarantee the tests are meaningful. Code review must verify that tests have real assertions.

> ⚠️ **Security:** Pay special attention to coverage of authentication, authorisation, and input validation code paths. A payment processing function with 60% branch coverage means 40% of its conditional logic is untested -- which in a payment context could mean untested paths through security-critical code.

> 🔴 **Common Mistake:** Setting the coverage threshold too high too quickly. If coverage is currently at 65% and you immediately set the gate to 80%, every PR fails until someone writes 15% worth of tests. Start with the current coverage as the floor, then raise it by 2-3% per quarter until you reach your target.
===
---
term: Trigger
slug: cicd-trigger
cluster: cicd
---
A CI/CD trigger is the event that starts a pipeline run. Common triggers include a Git push to a branch, a pull request opening, a scheduled cron expression, a manual dispatch, or a webhook from an external system like a monitoring alert.

+++
## Understanding CI/CD Triggers

### What Is a Trigger in Simple Terms

A trigger is the alarm clock for your pipeline. Without a trigger, a pipeline sits idle forever — knowing what to run but waiting for a reason to run it. The trigger says: now is the time, this is the context, start the pipeline.

Different events should start different pipelines. A commit to a feature branch should run tests only. A merge to main should run tests, scan, and deploy to staging. A Git tag like `v1.2.3` should deploy to production. Getting triggers right means the right automation runs at the right time.

### How It Works

```text
+------------------------------------------+
| Trigger Types                            |
|                                          |
| push:     git push to branch             |
|           -> run CI on the new commit    |
|                                          |
| pull_request: PR opened or updated       |
|           -> run tests, post status      |
|                                          |
| tag:      git tag v1.2.3 pushed          |
|           -> deploy to production        |
|                                          |
| schedule: cron expression                |
|           -> nightly security scans      |
|                                          |
| workflow_dispatch: manual button click   |
|           -> run with custom inputs      |
+------------------------------------------+
```

**Complete trigger configuration (GitHub Actions):**

```yaml
on:
  ## Trigger on push to main and release branches
  push:
    branches:
      - main
      - 'release/**'
    ## Only trigger if these paths changed
    paths:
      - 'src/**'
      - 'Dockerfile'
      - '.github/workflows/**'

  ## Trigger on pull requests to main
  pull_request:
    branches:
      - main
    types: [opened, synchronize, reopened]

  ## Trigger on version tags
  push:
    tags:
      - 'v*.*.*'

  ## Nightly security scan at 2 AM IST (8:30 PM UTC)
  schedule:
    - cron: '30 20 * * *'

  ## Manual trigger with inputs
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]
      skip_tests:
        description: 'Skip tests (emergency only)'
        type: boolean
        default: false
```

**GitLab CI trigger rules:**

```yaml
deploy-production:
  stage: deploy
  script:
    - ./deploy.sh production
  ## Only run on main branch tags, never on MRs
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
      when: manual
    - when: never
```

### Practical Commands

```bash
## GitHub Actions -- trigger workflow manually
gh workflow run deploy.yaml \
  --field environment=staging \
  --field skip_tests=false

## GitHub Actions -- trigger via API
curl -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/OWNER/REPO/actions/workflows/deploy.yaml/dispatches \
  -d '{"ref":"main","inputs":{"environment":"staging"}}'

## Create a Git tag to trigger production deploy
git tag -a v1.2.3 -m "Release v1.2.3"
git push origin v1.2.3
```

### Troubleshooting

| Symptom | Check | What to Look For |
|:--- |:--- |:--- |
| Pipeline not triggering on push | Branch name filter | Exact branch name match |
| Trigger loop (pipeline triggers itself) | Workflow permissions | Use github.actor != 'github-actions' guard |
| Schedule not running | Cron syntax | Validate at crontab.guru |

> 💡 **Tip:** Use path filters on push triggers to avoid running the full pipeline when only documentation changes. `paths: ['src/**', 'Dockerfile']` skips the pipeline when someone only edits a README — saving runner minutes and engineer attention.

> ⚠️ **Security:** Be careful with pull_request_target trigger in GitHub Actions. It runs in the context of the base repository (has access to secrets) even for forks. An attacker can craft a malicious fork PR that exfiltrates secrets. Use pull_request (no secret access) for untrusted contributions and pull_request_target only when secret access is explicitly needed and the code is audited first.

> 🔴 **Common Mistake:** Triggering the full production deployment pipeline on every push to main instead of every merge. If your main branch allows direct pushes, each push triggers a deployment. This leads to many small deploys that are hard to track. Use branch protection rules to require PRs to main, so deployments only happen on deliberate merges.

> 📌 **Remember:** Scheduled triggers only fire if the repository has had activity in the last 60 days on GitHub Actions. Inactive repositories have their scheduled workflows disabled automatically. If your nightly security scan stops running, check whether the repository was dormant and re-enable the schedule.
===
