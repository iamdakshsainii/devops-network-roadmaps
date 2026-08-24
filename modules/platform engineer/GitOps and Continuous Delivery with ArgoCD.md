---
title: "GitOps and Continuous Delivery with ArgoCD"
slug: "gitops-continuous-delivery-argocd"
tags: "GITOPS,ARGOCD,CONTINUOUS-DELIVERY,ARGO-ROLLOUTS,APP-OF-APPS,APPLICATIONSETS,KUSTOMIZE,HELM,KUBERNETES,PROGRESSIVE-DELIVERY"
description: "Master GitOps principles and ArgoCD - from understanding why GitOps exists to operating multi-environment deployments, App of Apps, ApplicationSets, and progressive delivery with Argo Rollouts."
primaryKeyword: "GitOps ArgoCD Kubernetes continuous delivery"
---

## Why GitOps Exists — The Problem Before It

Before GitOps, deploying to Kubernetes looked like this at most Indian product companies:

```
Developer merges code
        |
        v
CI pipeline builds Docker image
        |
        v
Someone runs: kubectl apply -f deployment.yaml
        |
        v
It works (maybe)
        |
        v
Three months later: nobody remembers what is running
```

This process has several serious problems that show up at scale.

**Configuration drift** — someone runs `kubectl edit deployment` to "temporarily" increase replicas during a traffic spike. They forget to update the YAML file. Now the cluster state and the Git state are different. Nobody knows which one is correct. The next deployment overwrites the fix. Production breaks on Friday night.

**No audit trail** — a security incident happens. Who deployed what, when, and from which commit? Nobody knows. The only record is in someone's terminal history, if they haven't cleared it.

**Manual errors** — a developer runs `kubectl apply -f prod-config.yaml` but they are in the wrong terminal window. The staging config just got applied to production. This actually happens.

**Credential sprawl** — every CI/CD pipeline needs direct credentials to your Kubernetes cluster. Every developer who deploys needs `kubectl` access. The blast radius of a compromised credential is enormous.

GitOps solves all of these problems with one simple idea: **Git is the only source of truth. The cluster must always match what Git says.**

---

## The Four GitOps Principles

The OpenGitOps community defines GitOps through four principles. Every tool, pattern, and practice in this module flows from these four ideas.

### Principle 1 — Declarative

Everything about the system is described in files, not commands.

```
Imperative (old way):
  "First create the namespace, then create the deployment,
   then create the service, then scale to 3 replicas"

Declarative (GitOps way):
  "Here is a YAML file describing the desired end state.
   Make it happen."
```

You do not tell Kubernetes HOW to get there. You describe WHAT you want. Kubernetes figures out the steps. This is how Kubernetes was designed — GitOps simply takes the same philosophy and applies it to the entire delivery pipeline.

### Principle 2 — Versioned and Immutable

Every change to the desired state is a Git commit. Git commits are immutable — once made, they cannot be changed without creating a new commit. The entire history of every change to your infrastructure is preserved forever.

```
Deployment broke at 3am?
  git log → find the commit that changed it
  git revert → the system rolls back automatically
  Total time: 2 minutes

Without GitOps:
  "What changed? Who changed it? When? Which kubectl command?"
  Total time: 30 minutes of panic
```

Rollback is a `git revert`. Not a manual process. Not a runbook. One command.

### Principle 3 — Pulled Automatically

This is the most important architectural difference between GitOps and traditional CI/CD.

**Traditional push model:** The CI pipeline has credentials to your Kubernetes cluster. When code merges, the pipeline runs `kubectl apply` to push changes into the cluster. The pipeline needs cluster admin access.

**GitOps pull model:** A software agent (ArgoCD) runs inside your cluster. It watches the Git repository. When it detects a difference between Git and the running cluster, it pulls the change and applies it itself. Nobody outside the cluster needs credentials to deploy.

```
Push model security problem:
  CI pipeline → needs cluster credentials → stored as secrets
  If CI system is compromised → attacker has cluster access

Pull model security advantage:
  ArgoCD inside cluster → pulls from Git → no external credentials
  Git repository credentials are read-only
  Attacker compromising CI cannot touch the cluster
```

### Principle 4 — Continuously Reconciled

The GitOps agent does not just apply changes once. It runs a continuous reconciliation loop — constantly comparing the actual cluster state to the desired state in Git. If anything diverges (manual change, hardware failure, partial deploy), ArgoCD detects it and corrects it.

```
Reconciliation loop (every ~3 minutes by default):
  ArgoCD reads desired state from Git
        |
        v
  ArgoCD reads actual state from Kubernetes API
        |
        v
  Are they the same?
        |
   YES  |  NO
        |    |
    Done  Fix it → apply diff to cluster
              |
           Done
```

This is what eliminates configuration drift. You cannot have a cluster that diverges from Git because ArgoCD will always bring it back.

---

## Push vs Pull — Understanding the Real Difference

Most teams transitioning to GitOps come from a push-based CI/CD world. Understanding the architectural difference prevents a lot of confusion.

```
PUSH-BASED (GitHub Actions / Jenkins style):
  Git commit
      |
      v
  CI pipeline triggers
      |
      v
  Pipeline runs: kubectl apply -f k8s/
      |
      v
  Cluster updated
  
  Problems:
  * CI system needs cluster credentials (security risk)
  * If CI is down, no deployments happen
  * No continuous reconciliation — drift goes undetected
  * Deployment history lives in CI, not Git

PULL-BASED (GitOps / ArgoCD style):
  Git commit
      |
      v
  ArgoCD detects change (polling or webhook)
      |
      v
  ArgoCD applies change from inside cluster
      |
      v
  Cluster updated

  Benefits:
  * No cluster credentials outside the cluster
  * Continuous reconciliation catches drift
  * Full deployment history in Git
  * ArgoCD can recover cluster from scratch using Git
```

In practice many teams use both: CI handles build, test, and image push. ArgoCD handles deployment. CI updates a manifest file in Git. ArgoCD detects the change and deploys it.

```
Best of both worlds:
  Code commit
      |
      v
  CI: build → test → push image → update image tag in Git
      |
      v
  ArgoCD: detects Git change → deploys new image to cluster
```

---

## ArgoCD Architecture — How It Actually Works

ArgoCD is a Kubernetes-native application. It runs as a set of pods inside your cluster. Understanding its three core components helps you debug it when something goes wrong.

```
+------------------------------------------+
|              ArgoCD Namespace            |
|                                          |
|  +-------------+   +------------------+ |
|  |  API Server |   | Repo Server      | |
|  |             |   |                  | |
|  | Web UI      |   | Clones Git repos | |
|  | CLI         |   | Renders manifests| |
|  | REST/gRPC   |   | Caches locally   | |
|  +-------------+   +------------------+ |
|                                          |
|  +----------------------------------+   |
|  |    Application Controller        |   |
|  |                                  |   |
|  | Watches all ArgoCD Applications  |   |
|  | Compares desired vs actual state |   |
|  | Triggers sync when diff detected |   |
|  | Runs reconciliation loop         |   |
|  +----------------------------------+   |
+------------------------------------------+
              |              |
              v              v
       Kubernetes API     Git Repository
         (live state)    (desired state)
```

**API Server** — handles all interactions with the outside world. The Web UI, the `argocd` CLI, and any CI/CD integrations talk to the API server. It handles authentication, RBAC enforcement, and exposes REST/gRPC endpoints.

**Repository Server** — is the Git reader. It maintains a local cache of all connected Git repositories. When the Application Controller needs to know what the desired state should be, it asks the Repo Server to fetch and render the manifests. The Repo Server can render plain YAML, Helm charts, Kustomize overlays, and Jsonnet.

**Application Controller** — is the brain of ArgoCD. It runs the reconciliation loop. For every Application resource, it continuously compares the desired state (from the Repo Server) against the actual state (from the Kubernetes API). When it detects a difference, it marks the application as `OutOfSync` and optionally triggers an automatic sync.

### The Reconciliation Loop in Detail

```
Every ~3 minutes (configurable):
  App Controller asks Repo Server: "What should payment-service look like?"
  Repo Server reads Git repo, renders manifests, returns desired state
  App Controller queries K8s API: "What does payment-service look like now?"
  App Controller compares the two
  
  If same → status: Synced
  If different → status: OutOfSync
  If selfHeal: true → automatically sync to fix it
  If selfHeal: false → alert engineer to review and sync manually
```

> 📌 **Remember:** The reconciliation loop polls Git by default every 3 minutes. For faster response, configure a Git webhook that calls `https://your-argocd-server/api/webhook` after every push. This triggers an immediate reconciliation instead of waiting for the next poll cycle.

---

## Installing ArgoCD

```bash
## Create dedicated namespace
kubectl create namespace argocd

## Install ArgoCD (server-side apply required for large CRDs)
kubectl apply -n argocd \
  --server-side \
  --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

## Wait for all pods to be ready
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s

## Check what got created
kubectl get pods -n argocd
## NAME                                                READY   STATUS
## argocd-server-xxx                                   1/1     Running
## argocd-repo-server-xxx                              1/1     Running
## argocd-application-controller-0                     1/1     Running
## argocd-dex-server-xxx                               1/1     Running
## argocd-redis-xxx                                    1/1     Running
```

### Accessing the ArgoCD UI

```bash
## Option 1: Port forward (for local development)
kubectl port-forward svc/argocd-server -n argocd 8080:443
## Open: https://localhost:8080

## Option 2: Change service type to LoadBalancer (for cloud clusters)
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "LoadBalancer"}}'

## Get the external IP
kubectl get svc argocd-server -n argocd

## Get the initial admin password
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
## Username: admin
## Password: (the decoded value above)
```

### Installing the ArgoCD CLI

```bash
## Linux
curl -sSL -o argocd \
  https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd && sudo mv argocd /usr/local/bin/

## Login via CLI
argocd login localhost:8080 --username admin --password <your-password>

## Change the default admin password
argocd account update-password

## List all applications
argocd app list

## Get details of a specific app
argocd app get payment-service
```

---

## Your First ArgoCD Application

An ArgoCD `Application` is a Kubernetes custom resource that tells ArgoCD: "Watch this Git repository path and keep this Kubernetes namespace in sync with it."

```yaml
## payment-service-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-service
  namespace: argocd          ## Always in the argocd namespace
  finalizers:
    ## When this Application is deleted, also delete the K8s resources it manages
    - resources-finalizer.argocd.argoproj.io
spec:
  ## Which AppProject this belongs to (security boundary — covered later)
  project: default

  ## WHERE to get the desired state from
  source:
    repoURL: https://github.com/razorpay/platform-gitops.git
    targetRevision: HEAD     ## Latest commit on default branch
    path: services/payment-service/overlays/production

  ## WHERE to deploy
  destination:
    server: https://kubernetes.default.svc   ## In-cluster
    namespace: production

  ## HOW to sync
  syncPolicy:
    automated:
      prune: true      ## Delete K8s resources removed from Git
      selfHeal: true   ## Revert manual changes back to Git state
    syncOptions:
      - CreateNamespace=true   ## Create namespace if it doesn't exist
    retry:
      limit: 3
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 1m
```

```bash
## Apply the Application to the cluster
kubectl apply -f payment-service-app.yaml

## OR create it using the CLI
argocd app create payment-service \
  --repo https://github.com/razorpay/platform-gitops.git \
  --path services/payment-service/overlays/production \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace production \
  --sync-policy automated \
  --auto-prune \
  --self-heal
```

### Understanding Sync Policies

The sync policy is the most critical configuration decision for each application.

```
syncPolicy:
  automated:
    prune: true       → delete resources removed from Git (dangerous without testing!)
    selfHeal: true    → revert any manual changes to match Git
```

**prune: true** — if you remove a Deployment from Git, ArgoCD deletes it from the cluster. Without prune, removed resources stay running forever until someone deletes them manually.

**selfHeal: true** — if someone runs `kubectl edit` and changes something, ArgoCD reverts it on the next reconciliation. This is the core of drift prevention.

> 🔴 **Common Mistake:** Enabling `prune: true` without testing first. If your Git path is wrong and ArgoCD thinks there are no resources, it will delete everything in the namespace. Always test in staging with prune disabled, verify the sync is correct, then enable prune.

### Application Health States

ArgoCD tracks two dimensions for every application:

```
Sync Status:
  Synced     → cluster matches Git exactly
  OutOfSync  → cluster differs from Git
  Unknown    → ArgoCD cannot determine the state

Health Status:
  Healthy    → all resources are running correctly
  Progressing → resources are being updated
  Degraded   → resources have failed (pod crash, etc.)
  Suspended  → a Rollout is paused waiting for promotion
  Missing    → resources defined in Git do not exist in cluster
```

> 💡 **Tip:** An application can be `Synced` but `Degraded`. This means the cluster matches Git exactly — but the thing Git describes is broken (for example, a crashing pod). Fix the application code and push to Git, not the ArgoCD sync status.

---

## Kustomize and Helm with ArgoCD

ArgoCD natively understands Kustomize and Helm. You do not need to render manifests manually — ArgoCD does it.

### Kustomize — Multiple Environments from One Base

Kustomize lets you define a base configuration and apply environment-specific overlays. This is the most common pattern for multi-environment GitOps at Indian product companies.

```
gitops-repo/
  services/
    payment-service/
      base/                    ← shared config (used by all environments)
        deployment.yaml
        service.yaml
        kustomization.yaml
      overlays/
        staging/               ← staging overrides
          kustomization.yaml   ← patches base with staging values
          replicas-patch.yaml
        production/            ← production overrides
          kustomization.yaml   ← patches base with production values
          replicas-patch.yaml
          resource-limits-patch.yaml
```

```yaml
## overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

## Point to the base
resources:
  - ../../base

## Override the image tag for this environment
images:
  - name: razorpay/payment-service
    newTag: v2.4.1

## Override replica count
patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 5
    target:
      kind: Deployment
      name: payment-service

## Add environment-specific labels
commonLabels:
  environment: production
  team: payments
```

ArgoCD sees the `kustomization.yaml` in the path and automatically runs `kustomize build` to render the final manifests before applying.

### Helm — Chart-Based Deployments

For Helm charts, ArgoCD can deploy from a chart repository or from a chart in the same Git repo.

```yaml
## Application using a Helm chart from Git with environment values
spec:
  source:
    repoURL: https://github.com/swiggy/platform-gitops.git
    targetRevision: HEAD
    path: charts/order-service
    helm:
      ## Use a specific values file for this environment
      valueFiles:
        - values.yaml
        - values-production.yaml
      ## Override individual values
      parameters:
        - name: replicaCount
          value: "3"
        - name: image.tag
          value: "v1.8.2"
```

```yaml
## Application deploying from Helm chart repository (like Bitnami)
spec:
  source:
    repoURL: https://charts.bitnami.com/bitnami
    chart: redis
    targetRevision: "25.5.3"
    helm:
      values: |
        replica:
          replicaCount: 3
        auth:
          enabled: true
```

---

## App of Apps — Managing Many Applications at Scale

At Hotstar, Zerodha, or Swiggy scale, you might have 50+ services, each needing its own ArgoCD Application. Creating them one by one is impractical and error-prone. The **App of Apps** pattern solves this.

The idea: create one parent Application that points to a directory of Application manifests. ArgoCD deploys the parent, which then deploys all the child Applications, which then deploy the actual services.

```
gitops-repo/
  apps/
    production/          ← parent Application points here
      payment-app.yaml   ← Application manifest for payment-service
      order-app.yaml     ← Application manifest for order-service
      user-app.yaml      ← Application manifest for user-service
      redis-app.yaml     ← Application manifest for Redis
  services/
    payment-service/     ← actual service manifests
    order-service/
    user-service/
```

```yaml
## Root Application — points to the apps/ directory
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: production-root
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/hotstar/platform-gitops.git
    targetRevision: HEAD
    path: apps/production       ## ← points to child Application manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd           ## ← child Application resources live in argocd namespace
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```yaml
## apps/production/payment-app.yaml — a child Application manifest
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-service
  namespace: argocd
spec:
  project: payments-team
  source:
    repoURL: https://github.com/hotstar/platform-gitops.git
    targetRevision: HEAD
    path: services/payment-service/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**What this gives you:**

* Add a new service? Create one YAML file in `apps/production/`. ArgoCD deploys it automatically.
* Remove a service? Delete its YAML file. ArgoCD cleans up everything.
* Bootstrap a brand new cluster? Apply one root Application. Everything else deploys automatically from Git.

> 📌 **Remember:** When you delete the root Application with the `resources-finalizer`, ArgoCD cascades the deletion to all child Applications and then all their managed Kubernetes resources. One delete cleans up everything. This is powerful — and dangerous if done accidentally. Use `--cascade=false` if you want to delete just the Application object without touching the running resources.

---

## ApplicationSets — GitOps at Scale

App of Apps requires you to write a separate YAML file for each application. With 50 services across 3 environments, that is 150 nearly-identical YAML files. **ApplicationSets** eliminate this duplication by generating Application objects from a template.

An ApplicationSet has two parts: a **generator** (what to loop over) and a **template** (what to create for each iteration).

### List Generator — Explicit Environments

```yaml
## Deploy the same app to dev, staging, and production
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: payment-service-environments
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - env: dev
            namespace: dev
            replicas: "1"
          - env: staging
            namespace: staging
            replicas: "2"
          - env: production
            namespace: production
            replicas: "5"

  template:
    metadata:
      name: "payment-service-{{env}}"
    spec:
      project: default
      source:
        repoURL: https://github.com/razorpay/platform-gitops.git
        targetRevision: HEAD
        path: "services/payment-service/overlays/{{env}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{namespace}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

This single ApplicationSet creates three Applications: `payment-service-dev`, `payment-service-staging`, `payment-service-production` — each pointing to its own overlay.

### Git Generator — Auto-discover from Repository Structure

The Git generator is the most powerful. It automatically creates an Application for every directory matching a pattern. Add a new directory → new Application created automatically.

```yaml
## Auto-create an Application for every service directory
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: all-production-services
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/swiggy/platform-gitops.git
        revision: HEAD
        directories:
          - path: services/*/overlays/production  ## match any service's production overlay

  template:
    metadata:
      name: "{{path.basename}}-production"
    spec:
      project: production
      source:
        repoURL: https://github.com/swiggy/platform-gitops.git
        targetRevision: HEAD
        path: "{{path}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: production
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

Now when your team adds a new service `restaurant-service` and creates the directory `services/restaurant-service/overlays/production/`, ArgoCD automatically creates a new Application and deploys it. No manual intervention needed.

---

## AppProjects — Multi-Tenant GitOps Security

In a real company, multiple teams share one ArgoCD installation. The payments team should not be able to accidentally deploy to the user-service namespace. The frontend team should not have access to production secrets. **AppProjects** are ArgoCD's multi-tenancy mechanism.

```yaml
## AppProject for the payments team
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: payments-team
  namespace: argocd
spec:
  description: "Payments team — owns payment-service and billing-service"

  ## Only allow deployments from these Git repositories
  sourceRepos:
    - "https://github.com/razorpay/payment-service.git"
    - "https://github.com/razorpay/platform-gitops.git"

  ## Only allow deployments to these namespaces
  destinations:
    - namespace: "payments-*"      ## payments-prod, payments-staging, etc.
      server: https://kubernetes.default.svc

  ## Allow creating namespace-scoped resources but not cluster-level
  clusterResourceBlacklist:
    - group: ""
      kind: "Namespace"            ## payments team cannot create namespaces

  ## RBAC within this project
  roles:
    - name: payments-developer
      description: "Payments team developers — sync and view only"
      policies:
        - p, proj:payments-team:payments-developer, applications, get, payments-team/*, allow
        - p, proj:payments-team:payments-developer, applications, sync, payments-team/*, allow
      groups:
        - payments-developers   ## SSO group mapped to this role
```

Any Application in the `payments-team` project can only deploy from those specific repos, to those specific namespaces. If a developer accidentally tries to deploy to the `production-core` namespace, ArgoCD rejects it.

---

## Configuration Drift — Detection and Healing

Configuration drift is when the live cluster state diverges from the desired Git state. GitOps makes drift detection automatic.

### How ArgoCD Detects Drift

ArgoCD performs a semantic diff — not a simple text comparison. It normalises both sides (removes server-generated fields like `resourceVersion`, `uid`, `creationTimestamp`) and then compares field by field.

```bash
## See exactly what has drifted for an application
argocd app diff payment-service

## Example output:
## ===== apps/Deployment production/payment-service =====
## --- desired (from Git)
## +++ live (from cluster)
## @@ -20,7 +20,7 @@
##        containers:
##        - name: payment-service
## -        image: payment-service:v2.0.9
## +        image: payment-service:v2.1.0   ← someone deployed manually
##          resources:
## -          limits:
## -            memory: "512Mi"
## +          limits:
## +            memory: "1Gi"              ← someone edited this manually
```

### Common Sources of Drift

**Manual kubectl changes** — the most common. An engineer runs `kubectl scale deployment payment-service --replicas=5` during an incident. Git says 3. Drift detected.

**HPA (HorizontalPodAutoscaler)** — the HPA continuously adjusts replicas based on CPU/memory. Git says 3 replicas. HPA scales to 7. ArgoCD sees drift on replicas every reconciliation cycle. Fix: tell ArgoCD to ignore the replicas field.

**Mutating webhooks** — Istio, Vault Agent, and other tools inject sidecars into pods. The live state has an extra container that Git does not know about. Fix: tell ArgoCD to ignore injected containers.

```yaml
## Configuring ArgoCD to ignore expected drift
spec:
  ignoreDifferences:
    ## HPA manages replicas — ignore this field
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas

    ## Istio injects sidecar — ignore injected containers
    - group: apps
      kind: Deployment
      jqPathExpressions:
        - '.spec.template.spec.containers[] | select(.name == "istio-proxy")'
        - '.spec.template.spec.initContainers[] | select(.name == "istio-init")'

    ## Kubernetes assigns clusterIP — ignore auto-assigned field
    - group: ""
      kind: Service
      jsonPointers:
        - /spec/clusterIP
```

---

## Argo Rollouts — Progressive Delivery

Kubernetes' built-in `Deployment` has one deployment strategy: rolling update. It replaces old pods with new pods gradually — but it sends 100% of traffic to the new version immediately once pods are ready. There is no way to say "send 5% of traffic to the new version, monitor error rate for 10 minutes, then proceed."

**Argo Rollouts** adds this capability. It replaces the `Deployment` resource with a `Rollout` resource that supports canary and blue/green deployments with automatic Prometheus-based analysis and rollback.

> 💡 **Tip:** Argo Rollouts is a separate tool from ArgoCD — it is a Kubernetes controller that replaces `Deployment`. ArgoCD can manage Rollout resources just like it manages Deployments. They work perfectly together but are independent components.

### Installing Argo Rollouts

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts \
  -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

## Install the kubectl plugin for managing rollouts
curl -LO \
  https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
```

### Canary Deployment — Gradual Traffic Shifting

A canary deployment sends a small percentage of traffic to the new version first. If metrics look good, it gradually shifts more. If metrics degrade, it automatically rolls back.

```yaml
## payment-service-rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payment-service
  namespace: production
spec:
  replicas: 10
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
      - name: payment-service
        image: razorpay/payment-service:v2.4.1
        ports:
        - containerPort: 8080

  strategy:
    canary:
      ## Canary steps — executed in order
      steps:
        ## Step 1: Send 10% of traffic to new version
        - setWeight: 10
        ## Step 2: Wait 5 minutes and analyse metrics
        - pause: {duration: 5m}
        ## Step 3: Check Prometheus metrics before proceeding
        - analysis:
            templates:
              - templateName: payment-success-rate
        ## Step 4: If analysis passed, increase to 50%
        - setWeight: 50
        ## Step 5: Wait and analyse again
        - pause: {duration: 5m}
        - analysis:
            templates:
              - templateName: payment-success-rate
        ## Step 6: 100% — promotion complete
        - setWeight: 100

      ## Traffic management via Nginx Ingress
      trafficRouting:
        nginx:
          stableIngress: payment-service-ingress
---
## AnalysisTemplate — defines the success/failure criteria
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: payment-success-rate
  namespace: production
spec:
  metrics:
    - name: success-rate
      ## Query Prometheus for the success rate
      provider:
        prometheus:
          address: http://prometheus.monitoring.svc.cluster.local:9090
          query: |
            sum(rate(http_requests_total{
              app="payment-service",
              status!~"5.."
            }[5m])) /
            sum(rate(http_requests_total{
              app="payment-service"
            }[5m]))
      ## What counts as success
      successCondition: result[0] >= 0.99   ## 99% success rate required
      failureCondition: result[0] < 0.95    ## auto-rollback if below 95%
      ## How long to measure
      interval: 1m
      count: 5
```

### Blue/Green Deployment — Instant Traffic Switch

Blue/green keeps two identical environments. The "blue" environment serves production traffic. The "green" environment runs the new version. Once you verify green is working, you switch all traffic instantly. Rollback is also instant — switch back to blue.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: order-service
  namespace: production
spec:
  replicas: 5
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
      - name: order-service
        image: swiggy/order-service:v3.1.0

  strategy:
    blueGreen:
      ## Service that receives production traffic (blue)
      activeService: order-service-active
      ## Service that receives preview traffic (green — for testing)
      previewService: order-service-preview
      ## Require manual approval before switching traffic
      autoPromotionEnabled: false
      ## How long to keep old version after promotion
      scaleDownDelaySeconds: 30
```

```bash
## Monitor a rollout in real time
kubectl argo rollouts get rollout payment-service -n production --watch

## Output:
## Name:            payment-service
## Namespace:       production
## Status:          ॥ Paused
## Strategy:        Canary
##   Step:          2/6
##   SetWeight:     10
##   ActualWeight:  10
## Images:
##   razorpay/payment-service:v2.3.0 (stable)  10 pods
##   razorpay/payment-service:v2.4.1 (canary)   1 pod

## Manually promote to next step (if pause has no duration)
kubectl argo rollouts promote payment-service -n production

## Abort and roll back immediately
kubectl argo rollouts abort payment-service -n production
```

---

## GitOps Repository Structure — How to Organise Your Git Repo

Repository structure is where most teams make mistakes. The right structure makes everything — promotions, audits, rollbacks — easy. The wrong structure creates confusion that compounds as the team grows.

```
platform-gitops/                     ← dedicated GitOps repo (separate from app code)
  apps/
    dev/                             ← App of Apps for dev environment
      root.yaml                      ← root Application for dev
      payment-app.yaml
      order-app.yaml
    staging/
      root.yaml
      payment-app.yaml
      order-app.yaml
    production/
      root.yaml
      payment-app.yaml
      order-app.yaml

  services/
    payment-service/
      base/                          ← shared config (all environments)
        deployment.yaml
        service.yaml
        kustomization.yaml
      overlays/
        dev/
          kustomization.yaml         ← dev-specific patches
        staging/
          kustomization.yaml         ← staging-specific patches
        production/
          kustomization.yaml         ← production-specific patches

  infrastructure/
    monitoring/                      ← Prometheus, Grafana
    ingress/                         ← Nginx Ingress Controller
    cert-manager/                    ← TLS certificate automation
```

**Key principle — separate repos for app code and GitOps manifests:**

```
app-code-repo/          ← developers push here
  src/
  Dockerfile
  tests/

platform-gitops-repo/   ← CI pipeline pushes image tags here, ArgoCD watches this
  services/payment-service/overlays/production/kustomization.yaml
```

This separation means developers can push code without needing to understand Kubernetes. The CI pipeline builds the image, updates the image tag in the GitOps repo, and ArgoCD handles the rest. Platform Engineers own the GitOps repo and review all changes via pull requests.

---

## Common Production Mistakes

❌ **selfHeal: true with no ignoreDifferences — fighting HPA**
💥 An HPA scales the payment-service to 8 replicas during peak load. ArgoCD sees Git says 3 replicas, cluster has 8 — drift detected. selfHeal fires, scales back to 3. HPA detects underprovisioning, scales back to 8. Loop continues. Engineers receive hundreds of sync notifications. Cluster is unstable.
✅ Add `/spec/replicas` to `ignoreDifferences` for any Deployment managed by an HPA.

---

❌ **Storing secrets in Git (even encrypted) the wrong way**
💥 A developer commits a Kubernetes Secret YAML to the GitOps repo. Base64 is not encryption — anyone with repo access can decode it. Secret is in Git history forever.
✅ Use External Secrets Operator to sync secrets from Vault or AWS Secrets Manager. Never put plain or base64-encoded secrets in Git. If you must store secrets in Git, use SOPS encryption with a KMS key — the secret is meaningless without the KMS key.

---

❌ **Pointing multiple Applications at the same namespace with prune: true**
💥 Two ArgoCD Applications both have `prune: true` and both manage resources in the `production` namespace. Application A prunes resources it does not know about — which includes the resources owned by Application B. Half of production gets deleted.
✅ Each Application should own a distinct set of resources. Use labels and `FailOnSharedResource=true` in syncOptions to detect ownership conflicts before they cause damage.

---

❌ **Using HEAD branch in production**
💥 `targetRevision: HEAD` always deploys the latest commit on the main branch. A developer merges a broken PR. ArgoCD immediately deploys it to production. No human reviewed the impact before it went live.
✅ Use Git tags or specific commit SHAs for production. Use branches (`main` for staging, tagged releases for production). Require pull request approval before merging to the branch ArgoCD watches.

---

❌ **No sync wave ordering — infrastructure deploys after applications**
💥 ArgoCD syncs all resources simultaneously. The application pods start before the database migration Job has finished. The application crashes on startup. ArgoCD retries. Crash loop.
✅ Use sync waves to control deployment order. Infrastructure first, then platform services, then applications.

```yaml
## Sync wave annotation — lower numbers sync first
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"    ## database migrations (before apps)

metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "0"     ## applications (default)

metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "1"     ## post-deploy jobs (after apps)
```

---

❌ **Canary with too few pods — meaningless traffic percentages**
💥 You set `setWeight: 5` (5% to canary) but you only have 4 total pods. 5% of 4 = 0.2 pods — Kubernetes rounds to 0 or 1. With 1 canary pod out of 4, you are actually at 25% canary traffic, not 5%. The whole point of a gradual rollout is lost.
✅ Use a service mesh (Istio) or weighted Ingress (AWS ALB) for fine-grained traffic splitting independent of pod count. Or scale to enough replicas that the percentages are meaningful.

---

## Debugging Playbook — ArgoCD OutOfSync and Sync Failed

**When an Application shows OutOfSync:**

```bash
## Step 1 — See exactly what is different
argocd app diff <app-name>
## This shows the exact YAML diff between Git (desired) and cluster (actual)
## Read this carefully before doing anything else
```

```bash
## Step 2 — Check if it is expected drift (HPA, webhooks)
## If the diff shows replicas or sidecar containers → add ignoreDifferences
## If the diff shows a manual change → sync to revert it

## Step 3 — Check Application status
argocd app get <app-name>
## Look for: Sync Status, Health Status, last sync operation result
```

```bash
## Step 4 — Manually trigger sync if automated sync is disabled
argocd app sync <app-name>
## Watch the sync progress
argocd app wait <app-name> --sync
```

**When an Application shows Sync Failed:**

```bash
## Step 1 — Read the sync operation message
argocd app get <app-name> --show-operation
## The operation message shows the exact Kubernetes error

## Common errors:
## "namespace not found" → add CreateNamespace=true to syncOptions
## "resource already exists and is not managed by ArgoCD"
##   → another app owns this resource, or it was created manually
## "unable to validate" → invalid YAML or missing CRD
## "connection refused to repo" → Git credentials invalid or repo URL wrong
```

```bash
## Step 2 — Check ArgoCD controller logs for detailed errors
kubectl logs -n argocd deployment/argocd-application-controller --tail=100 | \
  grep <app-name>

## Step 3 — Check repo server can reach Git
kubectl logs -n argocd deployment/argocd-repo-server --tail=100

## Step 4 — Test Git connectivity manually
kubectl exec -n argocd deployment/argocd-repo-server -- \
  git ls-remote https://github.com/yourorg/your-repo.git
```

**When Argo Rollouts gets stuck:**

```bash
## Step 1 — Check rollout status
kubectl argo rollouts get rollout <rollout-name> -n production

## Step 2 — If paused waiting for promotion
kubectl argo rollouts promote <rollout-name> -n production

## Step 3 — If analysis is failing
kubectl get analysisrun -n production
kubectl describe analysisrun <run-name> -n production
## Look at the metric query results — is Prometheus reachable?

## Step 4 — Abort if something is seriously wrong
kubectl argo rollouts abort <rollout-name> -n production
## This immediately sends 100% traffic back to stable version
```

**Decision tree for sync problems:**

```
Application OutOfSync
        |
        +--> Is it expected? (HPA, webhooks, clusterIP)
        |         YES → add ignoreDifferences, not a real problem
        |
        +--> Is it a manual change someone made?
        |         YES → argocd app sync to revert, then talk to the engineer
        |
        +--> Sync is failing with an error?
        |         YES → argocd app get --show-operation for the exact error
        |         Common fixes:
        |           * "not managed by ArgoCD" → terraform import or kubectl label
        |           * "namespace not found" → add CreateNamespace=true
        |           * "invalid YAML" → fix the manifest in Git
        |
        +--> Health is Degraded after sync?
                  This is NOT an ArgoCD problem → it is an application problem
                  Check pod logs, not ArgoCD logs
```

---

## 💻 Hands-On Project — GitOps Pipeline with ArgoCD and Canary Deployment

This project builds a complete GitOps pipeline. You will deploy a Flask API using ArgoCD, set up multi-environment promotion, and implement a canary deployment with automatic rollback.

### What You Are Building

```
Git commit → CI updates image tag in GitOps repo
                        |
                        v
            ArgoCD detects change in staging
                        |
                        v
             Deploys to staging namespace
                        |
              (manual promotion to prod)
                        |
                        v
            ArgoCD syncs to production
                        |
                        v
            Argo Rollouts: canary 10% → 50% → 100%
            (Prometheus monitors error rate)
            (auto-rollback if error rate > 5%)
```

### Step 1 — Set Up the GitOps Repository Structure

```bash
mkdir platform-gitops && cd platform-gitops
git init

mkdir -p services/flask-app/base
mkdir -p services/flask-app/overlays/{staging,production}
mkdir -p apps/{staging,production}
```

```yaml
## services/flask-app/base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
      - name: flask-app
        image: my-registry/flask-app:latest
        ports:
        - containerPort: 5000
        livenessProbe:
          httpGet:
            path: /health/live
            port: 5000
          initialDelaySeconds: 15
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 5
```

```yaml
## services/flask-app/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

```yaml
## services/flask-app/overlays/staging/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
images:
  - name: my-registry/flask-app
    newTag: v1.0.0   ## CI pipeline updates this
patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 1     ## 1 replica in staging
    target:
      kind: Deployment
      name: flask-app
```

```yaml
## services/flask-app/overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
images:
  - name: my-registry/flask-app
    newTag: v1.0.0   ## manually updated after staging validation
patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 5     ## 5 replicas in production
    target:
      kind: Deployment
      name: flask-app
```

### Step 2 — Create ArgoCD Applications

```yaml
## apps/staging/flask-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: flask-app-staging
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/yourorg/platform-gitops.git
    targetRevision: HEAD
    path: services/flask-app/overlays/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```yaml
## apps/production/flask-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: flask-app-production
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/yourorg/platform-gitops.git
    targetRevision: HEAD
    path: services/flask-app/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      ## No automated sync for production — requires manual approval
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Step 3 — Apply to Cluster

```bash
## Apply staging application
kubectl apply -f apps/staging/flask-app.yaml

## Watch sync progress
argocd app wait flask-app-staging --sync --health

## Check status
argocd app get flask-app-staging
## Status:          Synced
## Health:          Healthy
## Revision:        abc1234

## Verify pods are running
kubectl get pods -n staging
```

### Step 4 — Simulate CI Pipeline (update image tag)

```bash
## Simulate what CI would do after building a new image
cd services/flask-app/overlays/staging

## Update image tag in kustomization.yaml
sed -i 's/newTag: v1.0.0/newTag: v1.1.0/' kustomization.yaml

## Commit and push
git add kustomization.yaml
git commit -m "deploy: update flask-app to v1.1.0 in staging"
git push origin main

## Watch ArgoCD detect and deploy the change (within ~3 minutes or immediately with webhook)
argocd app wait flask-app-staging --sync --health
kubectl get pods -n staging   ## new pods with v1.1.0 image
```

### Step 5 — Promote to Production

```bash
## After validating staging, promote to production
cd services/flask-app/overlays/production
sed -i 's/newTag: v1.0.0/newTag: v1.1.0/' kustomization.yaml
git add kustomization.yaml
git commit -m "deploy: promote flask-app v1.1.0 to production"
git push origin main

## Manually trigger sync for production (automated sync disabled)
argocd app sync flask-app-production

## Watch the deployment
argocd app wait flask-app-production --sync --health
kubectl get pods -n production
```

### What You Have Built

* A GitOps repository with Kustomize overlays for staging and production
* ArgoCD Applications watching both environments
* Automated sync for staging, manual approval for production
* A promotion workflow where you explicitly update the image tag in each environment
* Drift detection and self-healing enabled — any manual change to the cluster will be reverted

This is the exact GitOps workflow used at Razorpay, Hotstar, Swiggy, and PhonePe. Every deployment is a Git commit. Every change is reviewed as a pull request. Every rollback is a `git revert`. The cluster is always consistent with what Git says it should be.

