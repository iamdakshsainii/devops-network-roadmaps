---
title: "Platform Engineering Foundations"
slug: "platform-engineering-foundations-kubernetes"
tags: "PLATFORM-ENGINEERING,MULTI-TENANCY,KYVERNO,ADMISSION-CONTROLLERS,CRD,OPERATORS,CLUSTER-API,KUBERNETES,POLICY-AS-CODE"
description: "Learn what separates Platform Engineers from DevOps Engineers - multi-tenancy, admission controllers, policy as code with Kyverno, CRDs, the operator pattern, and Cluster API for declarative cluster lifecycle management."
primaryKeyword: "platform engineering Kubernetes multi-tenancy Kyverno operators Cluster API"
---

## What Separates a Platform Engineer from a DevOps Engineer

A DevOps Engineer knows how to deploy applications on Kubernetes. A Platform Engineer builds and operates the Kubernetes platform that other teams deploy onto.

This distinction sounds subtle. In practice it is the difference between:

```
DevOps Engineer:
  "How do I deploy this service to the cluster?"
  → writes Deployment YAML, applies it, done

Platform Engineer:
  "How do I build a platform that 50 teams can deploy to
   without stepping on each other, without misconfiguring
   security, without consuming unbounded resources, and
   without requiring manual intervention for each request?"
  → builds multi-tenancy, policies, self-service, guardrails
```

This step covers the technical foundations of that second role. Every concept here maps directly to what Platform Engineering teams at Razorpay, Hotstar, Zerodha, and PhonePe operate daily.

### What You Will Learn

* How to build a multi-tenant Kubernetes platform where teams are isolated from each other
* How admission controllers intercept and modify requests before they reach the cluster
* How to enforce security baselines automatically with Kyverno policy as code
* How to extend the Kubernetes API with Custom Resource Definitions
* How to build Kubernetes operators that automate complex operational workflows
* How Cluster API enables declarative cluster lifecycle management

---

## Multi-Tenancy — Sharing Kubernetes Across Teams

When 10 teams share one Kubernetes cluster, you need isolation. Without it:

* Team A's memory leak exhausts nodes, crashing Team B's pods
* Team C accidentally deploys to Team D's namespace
* A misconfigured pod in the payments namespace can reach the user-service database
* One team's workload consumes all available CPU, starving everyone else

Multi-tenancy is the practice of safely sharing a cluster across multiple teams or customers.

### The Two Models of Multi-Tenancy

**Namespace per team** — Each team owns one or more namespaces. Policies, RBAC, quotas, and network policies enforce isolation between namespaces. Teams share the same Kubernetes control plane. This is the most common approach and what we build in this module.

**Virtual control plane per team** — Each team gets their own Kubernetes API server, controller manager, and etcd. Complete isolation but much higher cost and complexity. Used when teams need cluster-admin level access or have strict compliance requirements. Tools like vCluster implement this pattern.

For most organisations, namespace-per-team provides the right balance of isolation and operational simplicity.

### Namespace-Per-Team — The Building Blocks

A namespace is the fundamental unit of isolation in Kubernetes. Everything else — RBAC, ResourceQuotas, NetworkPolicies, LimitRanges — is scoped to a namespace.

```bash
## Create team namespaces with meaningful labels
kubectl create namespace payments-production
kubectl create namespace orders-production
kubectl create namespace user-service-production

## Label namespaces for policy targeting
kubectl label namespace payments-production \
  team=payments \
  environment=production \
  tier=critical

kubectl label namespace orders-production \
  team=orders \
  environment=production \
  tier=standard
```

### ResourceQuotas — Preventing Noisy Neighbours

A noisy neighbour is a workload that consumes disproportionate cluster resources, degrading performance for everyone else. ResourceQuotas enforce hard limits per namespace.

```yaml
## payments-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payments-team-quota
  namespace: payments-production
spec:
  hard:
    ## Compute — payments team gets guaranteed resources
    requests.cpu: "20"
    limits.cpu: "40"
    requests.memory: "40Gi"
    limits.memory: "80Gi"

    ## Storage
    requests.storage: "500Gi"
    persistentvolumeclaims: "20"

    ## Object counts — prevent runaway deployments
    pods: "100"
    services: "20"
    configmaps: "50"
    secrets: "50"

    ## Prevent creating LoadBalancer services without approval
    services.loadbalancers: "2"
```

```bash
kubectl apply -f payments-quota.yaml

## Check quota usage for a namespace
kubectl describe resourcequota -n payments-production

## Output:
## Name:                    payments-team-quota
## Namespace:               payments-production
## Resource                 Used    Hard
## --------                 ----    ----
## limits.cpu               8       40
## limits.memory            16Gi    80Gi
## pods                     12      100
## requests.cpu             4       20
```

### LimitRanges — Default Resource Requests

ResourceQuotas enforce namespace-level limits. LimitRanges enforce container-level defaults. Without LimitRanges, developers who forget to set resource requests deploy pods with no resource requests — they consume unlimited resources and are invisible to the scheduler for capacity planning.

```yaml
## default-limitrange.yaml
## Apply to every team namespace
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: payments-production
spec:
  limits:
  - type: Container
    ## Default values injected if developer does not specify
    default:
      cpu: "500m"
      memory: "512Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    ## Absolute bounds — even explicit values cannot exceed these
    min:
      cpu: "50m"
      memory: "64Mi"
    max:
      cpu: "8"
      memory: "16Gi"
```

> 📌 **Remember:** LimitRanges only apply to new pods. Existing pods are not affected when you apply a LimitRange. To enforce limits on existing workloads, you need to trigger a rolling restart.

### Network Policies — Traffic Isolation

By default, every pod in a Kubernetes cluster can reach every other pod. In a multi-tenant cluster this means a compromised pod in one team's namespace can make requests to any other team's database.

Network Policies implement microsegmentation — explicit allow rules, with everything else denied.

```yaml
## default-deny-all.yaml
## Apply this to every team namespace first
## Then add explicit allow rules for what needs to communicate
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: payments-production
spec:
  podSelector: {}       ## applies to all pods in this namespace
  policyTypes:
  - Ingress
  - Egress
---
## allow-dns.yaml
## DNS must be allowed for any pod to function
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: payments-production
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
---
## allow-within-namespace.yaml
## Pods in the same namespace can talk to each other
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace
  namespace: payments-production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}   ## any pod in the same namespace
---
## allow-from-orders.yaml
## Explicitly allow orders-service to call payments-service
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-orders
  namespace: payments-production
spec:
  podSelector:
    matchLabels:
      app: payment-api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          team: orders
      podSelector:
        matchLabels:
          app: order-service
    ports:
    - protocol: TCP
      port: 8080
```

> ⚠️ **Security:** Network Policies require a CNI plugin that supports them — Calico, Cilium, or Weave Net. The default Kubernetes networking (Flannel) does not enforce Network Policies. If your CNI does not support them, NetworkPolicy resources are silently ignored.

---

## Admission Controllers — The Security Gatekeeper

Every time a resource is created or modified in Kubernetes, the request travels through admission controllers before being persisted. Admission controllers are the enforcement point for your security baseline.

```
kubectl apply -f deployment.yaml
        |
        v
Kubernetes API Server
        |
        v
Authentication (is this user who they say they are?)
        |
        v
Authorization (does this user have permission?)
        |
        v
Admission Controllers ← THIS IS WHERE POLICIES ARE ENFORCED
  - ValidatingAdmissionWebhook
  - MutatingAdmissionWebhook
  - ResourceQuota
  - LimitRanger
  - PodSecurity
        |
        v
etcd (resource is persisted)
        |
        v
Controllers reconcile actual state
```

### Two Types of Webhooks

**Validating admission webhooks** — read the request and decide to allow or deny it. They cannot modify the resource. If they return a denial, the request is rejected with an error message.

**Mutating admission webhooks** — read the request and can modify it before it is persisted. Used to inject defaults, add labels, add sidecar containers. Mutating webhooks run before validating webhooks.

```
Request flow through webhooks:
  kubectl apply → MutatingWebhook (modify) → ValidatingWebhook (allow/deny) → etcd
```

### Built-in Admission Controllers Worth Knowing

**PodSecurity** — enforces Pod Security Standards. Three levels: Privileged (no restrictions), Baseline (prevents known privilege escalations), Restricted (strongest security).

```bash
## Enable Pod Security enforcement on a namespace
kubectl label namespace payments-production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```

**ResourceQuota** — enforces namespace-level resource quotas (already covered above).

**LimitRanger** — enforces LimitRange defaults (already covered above).

---

## Kyverno — Policy as Code for Kubernetes

Kyverno is a Kubernetes-native policy engine. Policies are written in YAML — no new language to learn, no Rego, no Go. If you can write Kubernetes manifests, you can write Kyverno policies.

Kyverno can:
* **Validate** — reject resources that violate policy
* **Mutate** — automatically fix or enhance resources as they are created
* **Generate** — automatically create related resources (like NetworkPolicies for new namespaces)
* **Cleanup** — automatically delete stale resources

### Why Kyverno Over OPA/Gatekeeper

Both are excellent tools. The practical difference:

| | Kyverno | OPA/Gatekeeper |
|:---|:---|:---|
| Policy language | YAML | Rego (custom language) |
| Learning curve | Low — familiar K8s syntax | High — must learn Rego |
| Mutation | First-class support | Limited, newer feature |
| Generation | Built-in | Not supported |
| K8s-specific | Designed for K8s only | General purpose |

For platform teams whose focus is Kubernetes governance, Kyverno's simpler syntax and K8s-native design make it the practical choice. OPA/Gatekeeper is better when you need policy enforcement across multiple systems beyond Kubernetes.

### Installing Kyverno

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update

helm install kyverno kyverno/kyverno \
  --namespace kyverno \
  --create-namespace \
  --set replicaCount=3    ## 3 replicas for production HA

kubectl get pods -n kyverno
## NAME                                             READY   STATUS
## kyverno-admission-controller-xxx                 1/1     Running
## kyverno-background-controller-xxx                1/1     Running
## kyverno-cleanup-controller-xxx                   1/1     Running
## kyverno-reports-controller-xxx                   1/1     Running
```

### Validation Policy — Enforce Security Standards

```yaml
## require-non-root.yaml
## Reject any pod that tries to run as root
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-non-root-user
  annotations:
    policies.kyverno.io/title: Require Non-Root User
    policies.kyverno.io/description: >
      Pods must not run as root. Set runAsNonRoot: true
      in the pod security context.
spec:
  ## audit = report violations without blocking
  ## enforce = block violating resources
  validationFailureAction: Enforce

  background: true    ## also scan existing resources

  rules:
  - name: check-runAsNonRoot
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: >
        Running as root is not allowed.
        Set spec.securityContext.runAsNonRoot: true
      pattern:
        spec:
          securityContext:
            runAsNonRoot: "true"
```

```yaml
## require-resource-requests.yaml
## Every container must define resource requests
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-requests
spec:
  validationFailureAction: Enforce
  rules:
  - name: check-container-resources
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: >
        All containers must specify CPU and memory requests.
        Add resources.requests.cpu and resources.requests.memory.
      pattern:
        spec:
          containers:
          - resources:
              requests:
                cpu: "?*"
                memory: "?*"
```

```yaml
## disallow-latest-tag.yaml
## Latest tag makes deployments non-reproducible and dangerous
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-latest-tag
spec:
  validationFailureAction: Enforce
  rules:
  - name: require-image-tag
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: >
        Using 'latest' tag is not allowed in production.
        Specify a specific version tag like :v1.2.3
      foreach:
      - list: "request.object.spec.containers"
        deny:
          conditions:
            any:
            - key: "{{element.image}}"
              operator: Equals
              value: "*:latest"
            - key: "{{element.image}}"
              operator: NotContains
              value: ":"
```

### Mutation Policy — Automatically Fix Pods

Mutation policies run before validation — they can inject correct values automatically so developers do not need to remember every security requirement.

```yaml
## add-default-security-context.yaml
## Automatically inject a security context if one is not specified
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-security-context
spec:
  rules:
  - name: add-security-context
    match:
      any:
      - resources:
          kinds:
          - Pod
    mutate:
      patchStrategicMerge:
        spec:
          securityContext:
            ## Only set these if not already defined
            +(runAsNonRoot): true
            +(runAsUser): 1000
            +(fsGroup): 2000
```

### Generation Policy — Auto-Create Resources for New Namespaces

When a new team namespace is created, Kyverno can automatically create the NetworkPolicy, ResourceQuota, and LimitRange — eliminating manual setup and ensuring every namespace has the same security baseline.

```yaml
## generate-namespace-defaults.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-namespace-defaults
spec:
  rules:
  ## Auto-create default-deny NetworkPolicy
  - name: generate-network-policy
    match:
      any:
      - resources:
          kinds:
          - Namespace
    generate:
      apiVersion: networking.k8s.io/v1
      kind: NetworkPolicy
      name: default-deny-all
      namespace: "{{request.object.metadata.name}}"
      synchronize: true    ## keep in sync — if deleted, recreate
      data:
        spec:
          podSelector: {}
          policyTypes:
          - Ingress
          - Egress

  ## Auto-create LimitRange
  - name: generate-limit-range
    match:
      any:
      - resources:
          kinds:
          - Namespace
    generate:
      apiVersion: v1
      kind: LimitRange
      name: default-limits
      namespace: "{{request.object.metadata.name}}"
      synchronize: true
      data:
        spec:
          limits:
          - type: Container
            default:
              cpu: "500m"
              memory: "512Mi"
            defaultRequest:
              cpu: "100m"
              memory: "128Mi"
```

### Checking Policy Compliance

```bash
## Check what policies are installed and their status
kubectl get clusterpolicies
kubectl get clusterpolicies -o wide

## Check policy reports — which resources are passing/failing
kubectl get policyreport --all-namespaces
kubectl get clusterpolicyreport

## Detailed compliance report for a namespace
kubectl describe policyreport -n payments-production

## Test a policy without applying it (dry run)
kyverno apply require-non-root.yaml \
  --resource deployment.yaml

## Output shows:
## PASS: 0
## FAIL: 1  ← deployment violates the policy
## WARN: 0
## ERROR: 0
## SKIP: 0
```

---

## Custom Resource Definitions — Extending the Kubernetes API

Kubernetes ships with built-in resource types: Deployments, Services, ConfigMaps, Pods. Custom Resource Definitions (CRDs) let you add your own resource types to the Kubernetes API.

When you install ArgoCD, it adds `Application` and `ApplicationSet` as new resource types. When you install Kyverno, it adds `ClusterPolicy`. When you install Cert-Manager, it adds `Certificate` and `Issuer`. All of these are CRDs.

### Why CRDs Matter for Platform Engineering

CRDs let you model your platform concepts as Kubernetes objects. Instead of writing documentation saying "to create a new microservice, fill out this form and open a ticket", you create a `Microservice` CRD that developers can apply with kubectl. The operator watching that CRD provisions everything automatically.

```yaml
## microservice-crd.yaml
## Define a new resource type that developers can use
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: microservices.platform.company.io
spec:
  group: platform.company.io
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            required: ["image", "team"]
            properties:
              image:
                type: string
                description: "Container image including tag"
              team:
                type: string
                description: "Owning team name"
              replicas:
                type: integer
                minimum: 1
                maximum: 10
                default: 2
              port:
                type: integer
                default: 8080
              resources:
                type: object
                properties:
                  cpu:
                    type: string
                    default: "100m"
                  memory:
                    type: string
                    default: "128Mi"
          status:
            type: object
            properties:
              ready:
                type: boolean
              message:
                type: string
  scope: Namespaced
  names:
    plural: microservices
    singular: microservice
    kind: Microservice
    shortNames:
    - ms
```

```bash
kubectl apply -f microservice-crd.yaml

## Now developers can create Microservice resources
kubectl apply -f - <<EOF
apiVersion: platform.company.io/v1
kind: Microservice
metadata:
  name: payment-processor
  namespace: payments-production
spec:
  image: razorpay/payment-processor:v2.4.1
  team: payments
  replicas: 3
  port: 8080
  resources:
    cpu: "500m"
    memory: "512Mi"
EOF

## Query like any K8s resource
kubectl get microservices -n payments-production
kubectl get ms -n payments-production   ## short name works
kubectl describe ms payment-processor -n payments-production
```

The CRD defines the schema. An operator (next section) watches for Microservice resources and creates the underlying Deployment, Service, HPA, and PodDisruptionBudget automatically.

---

## The Operator Pattern — Automating Operational Knowledge

An operator is a Kubernetes controller that watches custom resources and reconciles the cluster state to match what those resources describe.

The reconciliation loop is the same pattern Kubernetes uses internally for built-in resources. The Deployment controller watches Deployment objects and ensures the right number of ReplicaSets and Pods exist. Your operator watches your custom resources and ensures the right infrastructure exists.

```
Operator reconciliation loop:
  Watch for Microservice resources
          |
          v
  Microservice created/updated/deleted?
          |
     YES  |
          v
  Read the desired state from the Microservice spec
          |
          v
  Query current state from Kubernetes API
          |
          v
  Calculate diff (what needs to change?)
          |
          v
  Apply changes (create/update/delete Deployment, Service, etc.)
          |
          v
  Update Microservice status (ready: true/false)
          |
          v
  Wait for next change event → back to top
```

### A Simple Operator with Kubebuilder

Kubebuilder is the standard framework for building Kubernetes operators. It generates scaffolding and handles the controller runtime.

```bash
## Install Kubebuilder
curl -L -o kubebuilder \
  https://go.kubebuilder.io/dl/latest/$(go env GOOS)/$(go env GOARCH)
chmod +x kubebuilder && sudo mv kubebuilder /usr/local/bin/

## Create a new operator project
mkdir microservice-operator && cd microservice-operator
kubebuilder init --domain company.io --repo github.com/yourorg/microservice-operator

## Create the API and controller scaffolding
kubebuilder create api \
  --group platform \
  --version v1 \
  --kind Microservice
```

```go
// controllers/microservice_controller.go
// The reconcile function is called every time a Microservice resource changes

func (r *MicroserviceReconciler) Reconcile(
    ctx context.Context,
    req ctrl.Request,
) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // Step 1: Fetch the Microservice resource
    microservice := &platformv1.Microservice{}
    if err := r.Get(ctx, req.NamespacedName, microservice); err != nil {
        // Resource was deleted — nothing to do
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }

    // Step 2: Define the desired Deployment
    deployment := &appsv1.Deployment{
        ObjectMeta: metav1.ObjectMeta{
            Name:      microservice.Name,
            Namespace: microservice.Namespace,
        },
        Spec: appsv1.DeploymentSpec{
            Replicas: &microservice.Spec.Replicas,
            Selector: &metav1.LabelSelector{
                MatchLabels: map[string]string{
                    "app":  microservice.Name,
                    "team": microservice.Spec.Team,
                },
            },
            Template: corev1.PodTemplateSpec{
                ObjectMeta: metav1.ObjectMeta{
                    Labels: map[string]string{
                        "app":  microservice.Name,
                        "team": microservice.Spec.Team,
                    },
                },
                Spec: corev1.PodSpec{
                    Containers: []corev1.Container{
                        {
                            Name:  microservice.Name,
                            Image: microservice.Spec.Image,
                            Ports: []corev1.ContainerPort{
                                {ContainerPort: int32(microservice.Spec.Port)},
                            },
                            Resources: corev1.ResourceRequirements{
                                Requests: corev1.ResourceList{
                                    corev1.ResourceCPU:    resource.MustParse(microservice.Spec.Resources.CPU),
                                    corev1.ResourceMemory: resource.MustParse(microservice.Spec.Resources.Memory),
                                },
                            },
                        },
                    },
                },
            },
        },
    }

    // Step 3: Set ownership so Deployment is deleted with Microservice
    ctrl.SetControllerReference(microservice, deployment, r.Scheme)

    // Step 4: Create or update the Deployment
    found := &appsv1.Deployment{}
    err := r.Get(ctx, types.NamespacedName{
        Name:      deployment.Name,
        Namespace: deployment.Namespace,
    }, found)

    if errors.IsNotFound(err) {
        log.Info("Creating Deployment", "name", deployment.Name)
        return ctrl.Result{}, r.Create(ctx, deployment)
    }

    // Step 5: Update status
    microservice.Status.Ready = true
    microservice.Status.Message = "Deployment running"
    r.Status().Update(ctx, microservice)

    return ctrl.Result{}, nil
}
```

### When to Write a Custom Operator vs Use Existing Ones

Do not write a custom operator for every problem. The CNCF ecosystem has operators for most common platform needs:

* **Databases** — CloudNativePG (PostgreSQL), MongoDB Community Operator, Redis Operator
* **Certificate management** — cert-manager
* **Secrets management** — External Secrets Operator
* **Monitoring** — Prometheus Operator
* **GitOps** — ArgoCD (itself uses the operator pattern)
* **Kafka** — Strimzi

Write a custom operator when you need to automate platform-specific workflows that no existing operator handles — like the Microservice abstraction above, or a custom self-service environment provisioner.

---

## Cluster API — Declarative Cluster Lifecycle Management

Until now, everything in this module has been about operating Kubernetes. Cluster API (CAPI) is about operating the clusters themselves — creating, upgrading, and deleting Kubernetes clusters declaratively, using Kubernetes.

The core idea: a management cluster runs Cluster API controllers. You describe the clusters you want using YAML (Cluster, MachineDeployment, KubeadmControlPlane resources). The controllers create and manage those clusters automatically.

```
Management Cluster (runs CAPI controllers)
        |
        | watches
        v
Cluster resources in Git
  → creates production-cluster-1
  → creates staging-cluster
  → creates dev-cluster

Each cluster is reconciled continuously:
  Git says 3 control plane nodes → CAPI ensures 3 exist
  Git says upgrade to v1.30 → CAPI performs rolling upgrade
  Git removes staging-cluster → CAPI deletes all infrastructure
```

### Why Cluster API Over Terraform for Cluster Management

```
Terraform for clusters:
  terraform apply → EC2 instances, EKS cluster created
  terraform plan → shows infrastructure diff
  Upgrade: update variables, plan, apply, hope it works
  State: stored in S3 tfstate file

Cluster API:
  kubectl apply cluster.yaml → CAPI creates EKS cluster
  kubectl get clusters → shows cluster status
  Upgrade: change version in YAML, CAPI does rolling upgrade
  State: stored in Kubernetes etcd (same as everything else)
  GitOps: ArgoCD watches cluster manifests, applies changes
```

CAPI keeps everything in the same operational model — the same tooling, the same GitOps workflow, the same RBAC — for both your applications and your infrastructure.

### Installing Cluster API

```bash
## Install clusterctl CLI
curl -L https://github.com/kubernetes-sigs/cluster-api/releases/download/v1.7.0/clusterctl-linux-amd64 \
  -o clusterctl
sudo install -o root -g root -m 0755 clusterctl /usr/local/bin/clusterctl

## Bootstrap IAM for AWS (one time per AWS account)
clusterawsadm bootstrap iam create-cloudformation-stack --region ap-south-1

## Initialize the management cluster with AWS provider
export AWS_B64ENCODED_CREDENTIALS=$(clusterawsadm bootstrap credentials encode-as-profile)
export AWS_REGION=ap-south-1

clusterctl init --infrastructure aws

## Verify CAPI controllers are running
kubectl get pods -n capi-system
kubectl get pods -n capa-system   ## AWS provider
```

### Creating a Workload Cluster

```yaml
## production-cluster.yaml
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: production-ap-south-1
  namespace: default
  labels:
    environment: production
    region: ap-south-1
spec:
  clusterNetwork:
    pods:
      cidrBlocks: ["192.168.0.0/16"]
    services:
      cidrBlocks: ["10.96.0.0/12"]
  controlPlaneRef:
    apiVersion: controlplane.cluster.x-k8s.io/v1beta1
    kind: KubeadmControlPlane
    name: production-control-plane
  infrastructureRef:
    apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
    kind: AWSCluster
    name: production-ap-south-1
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AWSCluster
metadata:
  name: production-ap-south-1
  namespace: default
spec:
  region: ap-south-1
  sshKeyName: platform-team-key
---
apiVersion: controlplane.cluster.x-k8s.io/v1beta1
kind: KubeadmControlPlane
metadata:
  name: production-control-plane
  namespace: default
spec:
  replicas: 3
  version: v1.30.0
  machineTemplate:
    infrastructureRef:
      apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
      kind: AWSMachineTemplate
      name: production-control-plane
---
apiVersion: cluster.x-k8s.io/v1beta1
kind: MachineDeployment
metadata:
  name: production-workers
  namespace: default
spec:
  clusterName: production-ap-south-1
  replicas: 5
  template:
    spec:
      clusterName: production-ap-south-1
      version: v1.30.0
      bootstrap:
        configRef:
          apiVersion: bootstrap.cluster.x-k8s.io/v1beta1
          kind: KubeadmConfigTemplate
          name: production-workers
      infrastructureRef:
        apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
        kind: AWSMachineTemplate
        name: production-workers
```

```bash
## Apply — CAPI creates the cluster automatically
kubectl apply -f production-cluster.yaml

## Watch progress
kubectl get clusters -w
kubectl get kubeadmcontrolplane
kubectl get machinedeployment

## Get kubeconfig for the new cluster
clusterctl get kubeconfig production-ap-south-1 > production-kubeconfig.yaml

## Upgrade Kubernetes version — one command
kubectl patch kubeadmcontrolplane production-control-plane \
  --type merge \
  --patch '{"spec":{"version":"v1.31.0"}}'
## CAPI performs rolling upgrade automatically

## Scale workers — one command
kubectl patch machinedeployment production-workers \
  --type merge \
  --patch '{"spec":{"replicas":10}}'
```

### ClusterClass — Standardised Cluster Templates

ClusterClass defines a reusable template for creating clusters. Instead of writing the full YAML every time, teams reference the class and provide only the variables that differ.

```yaml
## This is what creating a new cluster looks like with ClusterClass
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: staging-cluster
spec:
  topology:
    class: production-standard    ## reference the template
    version: v1.30.0
    controlPlane:
      replicas: 1                 ## staging needs only 1 control plane
    workers:
      machineDeployments:
      - class: default-worker
        name: workers
        replicas: 3
    variables:
    - name: region
      value: ap-south-1
    - name: instanceType
      value: t3.large
```

---

## Node Management — Taints, Tolerations, and Affinity

Platform Engineers control workload placement using taints, tolerations, and node affinity. This is how you ensure GPU workloads go to GPU nodes, how you dedicate nodes to specific teams, and how you prevent system pods from being evicted under resource pressure.

### Taints and Tolerations

A **taint** marks a node as unsuitable for pods unless the pod explicitly tolerates it. Three taint effects:

```bash
## NoSchedule — new pods cannot be scheduled here
kubectl taint nodes gpu-node-1 nvidia.com/gpu=true:NoSchedule

## PreferNoSchedule — scheduler avoids this node but will use it if needed
kubectl taint nodes high-memory-node-1 memory=high:PreferNoSchedule

## NoExecute — evicts existing pods AND prevents new scheduling
kubectl taint nodes compromised-node-1 security=compromised:NoExecute
```

```yaml
## Pod that tolerates the GPU taint — will be scheduled on GPU nodes
spec:
  tolerations:
  - key: "nvidia.com/gpu"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
  containers:
  - name: ml-training
    resources:
      limits:
        nvidia.com/gpu: 1
```

### Node Affinity — Prefer or Require Specific Nodes

```yaml
spec:
  affinity:
    nodeAffinity:
      ## REQUIRED — pod will not schedule if no matching node exists
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values:
            - ap-south-1a
            - ap-south-1b

      ## PREFERRED — scheduler tries these nodes first
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: karpenter.sh/capacity-type
            operator: In
            values:
            - spot
```

### Topology Spread Constraints — High Availability

Topology spread constraints ensure pods are distributed across failure domains (availability zones, nodes) preventing all replicas from landing on the same hardware.

```yaml
spec:
  ## Spread pods evenly across availability zones
  topologySpreadConstraints:
  - maxSkew: 1                        ## allow at most 1 pod difference between zones
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule  ## do not schedule if constraint cannot be met
    labelSelector:
      matchLabels:
        app: payment-service
  ## Also spread across nodes within each zone
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway ## prefer spread but do not block
    labelSelector:
      matchLabels:
        app: payment-service
```

---

## Common Production Mistakes

❌ **No default-deny NetworkPolicy — assuming internal traffic is safe**
💥 A developer accidentally misconfigures a service to listen on all interfaces. A pod in a different team's namespace makes a request to it and gets access to an internal API that was never intended to be accessible. No audit log, no alert. The breach is discovered months later during a security review.
✅ Apply default-deny-all NetworkPolicy to every namespace on creation. Use Kyverno generation to automate this for all new namespaces.

---

❌ **Kyverno in Audit mode forever — never enforcing**
💥 A team installs Kyverno and sets all policies to `Audit` to "not break anything." Policy violations show up in reports. Nobody reads the reports. Six months later, production has 200 pods running as root, 150 pods with no resource requests, and 40 pods using the `latest` tag. The entire point of policy-as-code has been lost.
✅ Start in Audit for one sprint. Fix violations. Switch to Enforce. Audit mode is for discovery, not operation.

---

❌ **CRD without an operator — dead resources**
💥 A platform team creates a `Database` CRD to give developers a self-service database provisioning interface. They do not write an operator. Developers create Database resources. Nothing happens. Support tickets flood in. The CRD is deleted in frustration.
✅ A CRD without an operator is a schema with no behaviour. Build the operator before announcing the CRD to users.

---

❌ **Management cluster in the same cluster being managed**
💥 The Cluster API management cluster runs on the same EKS cluster it manages. A Kubernetes upgrade goes wrong. The management cluster becomes unavailable. CAPI cannot reconcile the broken cluster because the management cluster is down too. You have no way to recover automatically.
✅ The management cluster must be a separate, stable cluster. Never run the management cluster on a cluster it manages.

---

❌ **No topology spread constraints — all pods on one node**
💥 A payment-service Deployment has 5 replicas. The Kubernetes scheduler places all 5 on the same node because it is the first node with available resources. The node fails. All 5 replicas go down simultaneously. A service with 5 replicas provides zero redundancy.
✅ Add topologySpreadConstraints to every production Deployment. Spread across both availability zones and individual nodes.

---

## Debugging Playbook — Platform Engineering Issues

**When a pod is rejected by Kyverno:**

```bash
## Read the exact rejection message
kubectl describe pod <pod-name> -n <namespace>
## Look for: "admission webhook 'validate.kyverno.svc-fail' denied the request"
## The message field shows which policy failed and why

## Check which policies apply to this namespace
kubectl get clusterpolicies
kubectl get policies -n <namespace>

## Audit mode — see what would fail without enforcing
kubectl annotate clusterpolicies require-non-root \
  policies.kyverno.io/fail-action=audit

## Test a specific resource against all policies
kyverno apply /path/to/policies/ --resource /path/to/pod.yaml
```

**When a namespace is missing policies (NetworkPolicy, LimitRange):**

```bash
## Check if generation policies exist
kubectl get clusterpolicies | grep generate

## Check if the namespace has the expected generated resources
kubectl get networkpolicies -n <namespace>
kubectl get limitrange -n <namespace>

## Check Kyverno generation status
kubectl get clusterpolicyreport -n <namespace>
kubectl describe clusterpolicyreport -n <namespace>

## Manually trigger regeneration by updating the namespace
kubectl annotate namespace <namespace> \
  kyverno.io/trigger-generation="$(date +%s)"
```

**When a CAPI cluster is stuck:**

```bash
## Check overall cluster status
kubectl get cluster <cluster-name> -o yaml | grep -A 10 "conditions:"

## Check control plane status
kubectl get kubeadmcontrolplane -o wide

## Check individual machine status
kubectl get machines | grep <cluster-name>

## Tail CAPI controller logs for the error
kubectl logs -n capi-system deployment/capi-controller-manager \
  --tail=100 | grep -i "error\|fail"

## Tail AWS provider logs
kubectl logs -n capa-system deployment/capa-controller-manager \
  --tail=100 | grep -i "error\|fail"
```

---

## 💻 Hands-On Project — Build a Multi-Tenant Platform

This project builds a complete multi-tenant Kubernetes platform using everything from this module. By the end you will have a platform that 3 teams can share safely — with automatic resource isolation, security policy enforcement, and namespace self-service.

### What You Are Building

```
Platform cluster
  │
  ├── Kyverno (policy enforcement)
  │     ├── Block root containers
  │     ├── Require resource requests
  │     ├── Disallow latest tag
  │     └── Auto-generate NetworkPolicy for new namespaces
  │
  ├── Team: payments
  │     ├── Namespace: payments-production
  │     ├── ResourceQuota (CPU/memory caps)
  │     ├── LimitRange (default requests)
  │     ├── NetworkPolicy (default deny + allow rules)
  │     └── RBAC (team members can deploy, cannot touch other namespaces)
  │
  ├── Team: orders (same structure)
  └── Team: users (same structure)
```

### Step 1 — Install Kyverno

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update

helm install kyverno kyverno/kyverno \
  --namespace kyverno \
  --create-namespace \
  --set replicaCount=1   ## single replica for local testing

kubectl get pods -n kyverno -w
```

### Step 2 — Apply Platform Policies

```bash
## Apply all validation policies
kubectl apply -f require-non-root.yaml
kubectl apply -f require-resource-requests.yaml
kubectl apply -f disallow-latest-tag.yaml

## Apply generation policy (auto-creates NetworkPolicy for new namespaces)
kubectl apply -f generate-namespace-defaults.yaml

## Check all policies are active
kubectl get clusterpolicies
```

### Step 3 — Create Team Namespaces with Quotas

```bash
## Create team namespaces
kubectl create namespace payments-production
kubectl create namespace orders-production
kubectl create namespace users-production

## Label namespaces for policy targeting
kubectl label namespace payments-production team=payments environment=production
kubectl label namespace orders-production team=orders environment=production
kubectl label namespace users-production team=users environment=production

## Verify Kyverno auto-created NetworkPolicy and LimitRange
kubectl get networkpolicy -n payments-production
kubectl get limitrange -n payments-production

## Apply ResourceQuotas
kubectl apply -f payments-quota.yaml
kubectl apply -f orders-quota.yaml
kubectl apply -f users-quota.yaml
```

### Step 4 — Test Policy Enforcement

```bash
## Try to deploy a pod running as root — should be REJECTED
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: root-pod-test
  namespace: payments-production
spec:
  containers:
  - name: nginx
    image: nginx:1.25    ## valid tag
    ## No securityContext — should fail require-non-root policy
EOF
## Expected: Error from server: admission webhook denied the request
## "Running as root is not allowed"

## Deploy a compliant pod — should be ACCEPTED
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: compliant-pod-test
  namespace: payments-production
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
  containers:
  - name: nginx
    image: nginx:1.25
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
EOF
## Expected: pod/compliant-pod-test created

## Test network isolation — orders pod should not reach payments database
kubectl run test-pod \
  --image=curlimages/curl \
  --namespace=orders-production \
  --rm -it \
  -- curl http://payment-db.payments-production.svc.cluster.local:5432
## Expected: Connection refused (NetworkPolicy blocks this)
```

### Step 5 — Check Policy Compliance Report

```bash
## View policy compliance across all namespaces
kubectl get policyreport --all-namespaces

## Detailed report for payments namespace
kubectl describe policyreport -n payments-production

## Check which resources are failing policies
kubectl get policyreport -n payments-production -o jsonpath=\
'{.results[?(@.result=="fail")].resources[*].name}'
```

### What You Have Built

* A Kyverno policy engine enforcing security standards automatically
* Three isolated team namespaces with ResourceQuotas preventing noisy neighbours
* Automatic NetworkPolicy generation ensuring every namespace starts with default-deny
* LimitRanges ensuring every pod has resource requests (no invisible waste)
* Verified that non-compliant pods are rejected at admission
* Verified that network isolation prevents cross-team traffic

This is the foundation of the platform that teams at Razorpay, Hotstar, and PhonePe build on. The self-service layer on top of this — where developers create resources and the platform provisions everything automatically — is built using CRDs and operators, which you can now implement using the patterns from this module.

