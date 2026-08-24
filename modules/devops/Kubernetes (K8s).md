---
title: "Kubernetes (K8s)"
slug: "kubernetes-container-orchestration-step-cmsd53"
tags: "KUBERNETES, K8S, KUBECTL, PODS, DEPLOYMENTS, SERVICES, HELM, CONTAINER-ORCHESTRATION"
description: "Learn Kubernetes from scratch - pods, deployments, services, ingress, Helm, and production-grade container orchestration."
primaryKeyword: ""
---

## Why Kubernetes Exists

Before Kubernetes, Docker solved the packaging problem. You could put your app in a container and it would run the same everywhere. But when companies started running hundreds or thousands of containers across multiple servers, new problems appeared that Docker alone could not solve.

Imagine you have 50 containers running your application across 10 servers. One container crashes — who restarts it? Traffic suddenly doubles — who scales up? You need to deploy a new version — how do you do it without downtime? A server dies — who moves those containers somewhere else?

Doing all of this manually is impossible at scale.

```
Problems that appeared at scale:

  Container crashes         -> needs manual restart every time
  Traffic spike             -> manually spin up more containers
  Server dies               -> manually move containers to another server
  New deployment            -> take the app down, update, bring it back
  Uneven resource use       -> some servers idle, some overloaded
```

Kubernetes solves all of this automatically. You tell Kubernetes what you want — "I want 5 copies of this container running, always" — and Kubernetes makes it happen and keeps it that way.

```
Kubernetes features:

  Self-Healing         -> crashed container? K8s restarts it automatically
  Auto Scaling         -> traffic up? K8s adds more containers
  Rolling Updates      -> deploy new version with zero downtime
  Load Balancing       -> distribute traffic across all running containers
  Resource Management  -> decide how much CPU/RAM each container gets
  Storage Orchestration -> attach storage to containers automatically
```


Kubernetes was originally built by Google, inspired by their internal systems called Borg and Omega. It was released in 2014 and donated to the CNCF (Cloud Native Computing Foundation) in 2015. The name comes from Greek — it means "helmsman" or "pilot". That is why the logo is a ship's wheel.

K8s is the abbreviation — K, then 8 letters, then s.

---

## Monolithic vs Microservices

Understanding why companies moved to microservices is important because Kubernetes was built specifically to manage microservices at scale.

### The Monolithic Way

A monolithic application bundles everything into one single codebase. The user interface, business logic, database layer, payment processing, notifications — all in one big application that deploys as one unit.

```
Monolithic App:
  +------------------------------------------+
  |  User Interface                          |
  |  Authentication                          |
  |  Product Catalog                         |
  |  Payment Processing                      |
  |  Order Management                        |
  |  Email Notifications                     |
  |  All sharing the same database           |
  +------------------------------------------+
          One deployment, one codebase

  Problem: change one line in Payments?
  -> Must redeploy the ENTIRE application
  -> A bug in Notifications can crash Payments
  -> Scale the whole thing even if only Search is slow
  -> One language, one tech stack for everything
```

### The Microservices Way

Microservices breaks the application into small, independent services. Each service does one thing, runs independently, and communicates with others over the network.

```
Microservices:
  +----------+  +----------+  +----------+
  |   Auth   |  | Products |  | Payments |
  | Service  |  | Service  |  | Service  |
  +----------+  +----------+  +----------+
       |              |              |
  +----------+  +----------+  +----------+
  |  Orders  |  |  Search  |  | Notifs   |
  | Service  |  | Service  |  | Service  |
  +----------+  +----------+  +----------+

  Each service:
  -> Has its own codebase
  -> Has its own database
  -> Deploys independently
  -> Scales independently
  -> Can use a different language/tech
```

The problem microservices created: instead of one application to manage, you now have 50 or 500 containers to manage. That is where Kubernetes comes in.

| | Monolithic | Microservices |
|---|---|---|
| Deployment | One big deploy | Each service deploys independently |
| Scaling | Scale everything | Scale only what needs it |
| Failure | One bug can crash all | Isolated — one service fails, others keep running |
| Development | One team on one codebase | Multiple teams on separate services |
| Complexity | Simpler to start | Complex to manage at scale — needs K8s |

---

## Kubernetes Architecture

When you deploy Kubernetes, you get a **cluster** — a group of machines working together to run your containers. You do not manage individual servers anymore. You tell Kubernetes what you want and it figures out where and how to run it.

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774750810/uploads/ykl9lamtnukxumfmosie.png)

### The Core Hierarchy

```
Kubernetes
    |
  Cluster       -> full setup, all servers grouped together
    |
  Node          -> one single server inside the cluster
    |
  Pod           -> smallest unit, runs inside a node
    |
  Container     -> your actual app, runs inside a pod
```

Every node in the cluster is either a **Control Plane node** (the brain) or a **Worker node** (where your apps actually run). Together they form the cluster.

```
Cluster
    |
    |-- Control-Plane (Master)
    |       |-- API-Server
    |       |-- etcd
    |       |-- Scheduler
    |       |-- Controller-Manager
    |
    |-- Worker-node-1
    |       |-- Kubelet
    |       |-- Kube-Proxy
    |       |-- Container-Runtime
    |       |-- [Pod] [Pod]
    |
    |-- Worker-node-2
            |-- Kubelet
            |-- Kube-Proxy
            |-- Container-Runtime
            |-- [Pod]
```

---

### Control Plane — The Brain

The Control Plane makes all the decisions. It watches the cluster, decides where to run Pods, and constantly checks that everything matches what you asked for. It does not run your application Pods — that is the Worker nodes' job.

#### API Server

The front door to Kubernetes. Every single request — whether from `kubectl`, from another component, or from an external tool — goes through the API Server first. Nothing bypasses it.

```
You run: kubectl apply -f deployment.yaml

  kubectl -> sends HTTPS request to API Server
  API Server: is this valid YAML?
  API Server: does this user have permission?
  API Server: stores desired state in etcd
  API Server: notifies Scheduler — "new pods need placing"
```

The API Server does not do the work itself. It validates, authenticates, stores state, and delegates to the right component.

#### etcd

A distributed key-value store that holds the entire state of the cluster. Everything Kubernetes knows lives here — which Pods are running, which nodes exist, what their IPs are, every ConfigMap, Secret, Deployment, and Service.

```
etcd stores:
  -> All nodes and their current status
  -> All Pods and which node they are on
  -> All Deployments, Services, ConfigMaps, Secrets
  -> The desired state AND the current observed state

If etcd is lost -> cluster loses all memory of what exists.
That is why etcd is always backed up in production.
```

Think of etcd as the cluster's database. The API Server reads from and writes to etcd — no other component touches etcd directly.

#### Scheduler

When a new Pod needs to run, the Scheduler decides which Worker node it should go on. It checks available CPU and memory on each node, looks at any taints or affinity rules, and picks the best fit. It does not run the Pod — it just makes the placement decision and tells the API Server.

```
New Pod needs to be placed -> Scheduler evaluates all nodes:

  [Worker-node-1]: 80% CPU used           -> skip, not enough
  [Worker-node-2]: 20% CPU used           -> good candidate
  [Worker-node-3]: 60% CPU, has a taint   -> skip, Pod has no toleration

  -> Scheduler assigns Pod to Worker-node-2
  -> API Server writes decision to etcd
  -> Kubelet on Worker-node-2 picks it up and runs it
```

#### Controller Manager

Runs many controllers in the background — each one is a loop that constantly watches the cluster state and fixes anything that does not match what you asked for. This is what makes Kubernetes self-healing.

```
ReplicaSet Controller loop (runs constantly):

  Desired state: 3 replicas of my-app
  Current state: 2 replicas (one crashed)
  Action: tell API Server to create 1 more Pod

  -> API Server stores the request
  -> Scheduler places the new Pod
  -> Kubelet runs it
  -> Back to 3 replicas
```

Some controllers inside Controller Manager:
- ReplicaSet Controller — keeps the right number of Pods running
- Node Controller — monitors node health, marks nodes as unavailable
- Deployment Controller — manages rolling updates
- Job Controller — tracks Jobs to completion

---

### Worker Nodes — Where Apps Run

Worker nodes are the machines that actually run your application Pods. Each worker node has three essential components.

#### Kubelet

An agent running on every worker node. It watches the API Server for any Pods assigned to its node. When a Pod is assigned, Kubelet tells the container runtime to start the containers. It then monitors the running containers and reports their status back to the Control Plane.

```
Kubelet responsibilities:

  -> Constantly watches API Server: "any new Pods for my node?"
  -> Tells container runtime to pull image and start container
  -> Monitors running containers
  -> Reports Pod and node health back to API Server
  -> If container crashes -> reports it -> Control Plane decides to restart
```

#### Kube-Proxy

Runs on every node and manages the network rules that allow Pods to talk to each other and to Services — even across different nodes. When you create a Service, Kube-Proxy updates the routing rules on every node so traffic can reach the right Pod.

```
Without Kube-Proxy:
  Pod on Worker-node-1 tries to reach a Service
  -> does not know which Pod to contact or where it is

With Kube-Proxy:
  Service created -> Kube-Proxy updates iptables rules on every node
  Pod on Worker-node-1 -> hits Service IP
  -> Kube-Proxy routes traffic to the correct Pod (on any node)
```

#### Container Runtime

The actual software that pulls images and runs containers. Kubernetes does not run containers itself — it delegates to the container runtime. Docker was the original but modern Kubernetes uses **containerd** or **CRI-O** directly.

```
Container Runtimes:
  containerd  -> most common today, used by EKS, GKE, AKS
  CRI-O       -> lightweight, built specifically for Kubernetes
  Docker      -> still works but runs via containerd underneath
                 removed as direct runtime in Kubernetes 1.24
```

---

### How Everything Works Together

This is the full flow from the moment you run a command to the moment your container is running:

```
You run: kubectl apply -f deployment.yaml

1. kubectl sends HTTPS request to API Server
2. API Server validates YAML, checks permissions, stores desired state in etcd
3. Controller Manager detects new Deployment -> creates ReplicaSet -> creates Pods
4. Scheduler sees unscheduled Pods -> evaluates nodes -> assigns to Worker-node-2
5. Kubelet on Worker-node-2 sees the assignment -> tells containerd to pull image
6. containerd pulls image and starts the container
7. Kube-Proxy updates network rules so Service can reach the new Pod
8. Kubelet reports "Pod is Running" -> API Server updates etcd

Your app is now running.
```

### Component Summary

| Component | Lives On | Job |
|---|---|---|
| API Server | Control-plane | Entry point — validates and forwards all requests |
| etcd | Control-plane | Stores all cluster state — the cluster's memory |
| Scheduler | Control-plane | Decides which node each Pod runs on |
| Controller Manager | Control-plane | Watches state, fixes differences from desired state |
| Kubelet | Every worker-node | Runs Pods on the node, reports health back |
| Kube-Proxy | Every worker-node | Manages network rules for Pod communication |
| Container Runtime | Every worker-node | Actually runs the containers (containerd, CRI-O) |

## Pods

A Pod is the smallest deployable unit in Kubernetes. You do not deploy containers directly — you deploy Pods, and Pods run containers inside them.

### What is a Pod

```
Without Kubernetes:
  You run: docker run my-app

With Kubernetes:
  You create a Pod, and the Pod runs your container

Pod = wrapper around one or more containers
      + shared network (they share the same IP)
      + shared storage (they share volumes)
      + lifecycle (they start and stop together)
```

Most of the time a Pod runs one container. But sometimes you need two containers that must run together — the main app container and a helper (called a sidecar). Both go in the same Pod.

```
Typical Pod (one container):
  +------------------------+
  |         Pod            |
  |  +------------------+  |
  |  |   my-app         |  |
  |  |   container      |  |
  |  +------------------+  |
  |  IP: 10.244.1.5      |  |
  +------------------------+

Pod with sidecar:
  +----------------------------------+
  |              Pod                 |
  |  +------------+  +------------+  |
  |  |  main app  |  |  log       |  |
  |  |  container |  |  shipper   |  |
  |  +------------+  +------------+  |
  |  IP: 10.244.1.6  (shared)        |
  +----------------------------------+
```

### Pod IP Problem

Every Pod gets its own IP address. But Pods are **ephemeral** — they die and get replaced constantly. When a new Pod is created, it gets a new IP address. You cannot rely on a Pod's IP to communicate with it.

```
Day 1:  Pod runs at 10.244.1.5  <- your app connects here
Pod crashes and restarts
Day 2:  New Pod runs at 10.244.1.9  <- your app still tries 10.244.1.5 -> FAILS
```

This is why Services exist — they give you a stable address that never changes, no matter how many times the Pod behind it is replaced.

### Creating a Pod

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  containers:
  - name: my-app
    image: nginx:1.25
    ports:
    - containerPort: 80
```

```bash
kubectl apply -f pod.yaml         # create the pod
kubectl get pods                  # list all pods
kubectl get pods -o wide          # shows which node each pod is on
kubectl describe pod my-app       # detailed info — events, status, IP
kubectl logs my-app               # view container logs
kubectl exec -it my-app -- bash   # get a shell inside the container
kubectl delete pod my-app         # delete the pod
```

In practice you almost never create Pods directly. You create Deployments, which create and manage Pods for you.

---

## Init Containers

Your main application container sometimes needs things to be ready before it starts — a database must be reachable, a config file must be downloaded, migrations must run. If the main container starts before these are ready, it crashes or behaves incorrectly.

**Init Containers** solve this. They run to completion before your main container starts. If an init container fails, Kubernetes retries it until it succeeds — the main container never starts until all init containers pass.

---

### How It Works

```
Pod starts
    |
Init Container 1 runs -> must complete successfully
    |
Init Container 2 runs -> must complete successfully
    |
Main container starts -> only now
```

Init containers run sequentially, not in parallel. Each one must finish before the next begins. Only after all init containers complete does the main app container start.

This is different from regular containers — init containers are not long-running. They run once, finish their job, and exit.

---

### Common Use Cases

```
Wait for a service to be ready
  -> init container loops until DB is reachable, then exits
  -> main app starts knowing DB is available

Run database migrations
  -> init container runs migrate command and exits
  -> main app starts on a fully migrated schema

Download config or secrets from external source
  -> init container fetches config file into a shared volume
  -> main app reads the file on startup

Set permissions or prepare directories
  -> init container creates folders, sets ownership
  -> main app has the correct file structure ready
```

---

### YAML

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      initContainers:
      - name: wait-for-db
        image: busybox
        command: ['sh', '-c', 'until nc -z db-service 5432; do echo waiting for db; sleep 2; done']
        # loops every 2 seconds until port 5432 on db-service is open
        # exits successfully when DB is reachable

      - name: run-migrations
        image: my-app:latest
        command: ['python', 'manage.py', 'migrate']
        # runs DB migrations and exits

      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 8080
        # starts only after both init containers above have completed
```

---

### Sharing Data Between Init and Main Container

Init containers can write files to a shared volume that the main container reads. This is how you pass downloaded configs or prepared files.

```yaml
spec:
  volumes:
  - name: shared-data
    emptyDir: {}                    # temporary volume shared between containers

  initContainers:
  - name: download-config
    image: busybox
    command: ['sh', '-c', 'wget -O /shared/config.json http://config-server/config']
    volumeMounts:
    - name: shared-data
      mountPath: /shared

  containers:
  - name: my-app
    image: my-app:latest
    volumeMounts:
    - name: shared-data
      mountPath: /app/config        # reads config.json written by init container
```

---

### Init Container vs Regular Container

| | Init Container | Regular Container |
|---|---|---|
| Runs | Once, before main container | Continuously |
| Must complete | Yes — exits with code 0 | No — runs until stopped |
| On failure | Pod retries init container | Pod restarts based on restartPolicy |
| Parallel | No — sequential | Yes — all run together |
| Use for | Setup, wait, migrate | Your actual application |

---

### Commands

```bash
kubectl get pods                          # init containers show in INIT column
kubectl describe pod my-app-pod           # see init container status and logs

# Logs from an init container
kubectl logs my-app-pod -c wait-for-db    # -c flag specifies container name
kubectl logs my-app-pod -c run-migrations
```

When a Pod is waiting for an init container to finish, `kubectl get pods` shows:

```
NAME          READY   STATUS     RESTARTS
my-app-pod   0/1     Init:0/2   0
                      ↑
              0 of 2 init containers done
```

Once all init containers pass, status changes to `Running` and READY becomes `1/1`.

## Namespaces

By default everything in Kubernetes lives in the `default` namespace. But in real environments, you have multiple teams, multiple applications, and multiple environments (dev, staging, prod) all running in the same cluster. Namespaces let you organise and isolate all of these.

### What Namespaces Do

```
Without Namespaces:
  All pods, services, deployments from all teams
  dumped into one space -> naming conflicts, accidental deletes,
  no isolation, hard to manage

With Namespaces:
  +------------------+  +------------------+  +------------------+
  |   team-frontend  |  |   team-backend   |  |   team-data      |
  |   Namespace      |  |   Namespace      |  |   Namespace      |
  |                  |  |                  |  |                  |
  |  frontend pods   |  |  api pods        |  |  db pods         |
  |  frontend svcs   |  |  api services    |  |  pipelines       |
  +------------------+  +------------------+  +------------------+

  Or by environment:
  +------------------+  +------------------+  +------------------+
  |   development    |  |   staging        |  |   production     |
  +------------------+  +------------------+  +------------------+
```

### Default Namespaces

Kubernetes creates four namespaces by default:

| Namespace | Purpose |
|---|---|
| `default` | Where your resources go if you don't specify a namespace |
| `kube-system` | Kubernetes internal components (DNS, scheduler, API server) |
| `kube-public` | Public resources readable by everyone — rarely used |
| `kube-node-lease` | Node heartbeat data — internal use |

### Working with Namespaces

```bash
kubectl get namespaces                      # list all namespaces
kubectl create namespace staging            # create a namespace
kubectl delete namespace staging            # delete a namespace and everything in it

# Work in a specific namespace
kubectl get pods -n staging                 # list pods in staging namespace
kubectl apply -f app.yaml -n staging        # deploy into staging namespace
kubectl get all -n staging                  # see everything in staging

# Set a default namespace so you don't type -n every time
kubectl config set-context --current --namespace=staging
kubectl get pods                            # now shows staging pods by default
```

```yaml
# Deploy into a namespace via YAML
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: staging       # <-- specify namespace here
spec:
  containers:
  - name: my-app
    image: nginx:1.25
```

Resources in one namespace can communicate with resources in another using the full DNS name:
`service-name.namespace-name.svc.cluster.local`

---

## Deployments

You almost never create Pods directly. You create a **Deployment**, and the Deployment creates and manages Pods for you. A Deployment is the standard way to run applications in Kubernetes.

### What a Deployment Does

```
You tell the Deployment: "I want 3 replicas of my-app running"

Deployment creates:
  Pod 1 (my-app)    running
  Pod 2 (my-app)    running
  Pod 3 (my-app)    running

Pod 2 crashes:
  Deployment notices: "I have 2, I need 3"
  Deployment creates Pod 4 automatically
  You never had to do anything
```

A Deployment manages a **ReplicaSet**, which manages the actual Pods. You work with Deployments — the ReplicaSet is mostly managed automatically.

### Creating a Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3                    # how many pods to run
  selector:
    matchLabels:
      app: my-app                # which pods this deployment manages
  template:                      # pod template — what each pod looks like
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

```bash
kubectl apply -f deployment.yaml          # create or update deployment
kubectl get deployments                   # list deployments
kubectl get pods                          # see the 3 pods it created
kubectl describe deployment my-app       # detailed status

# Scale
kubectl scale deployment my-app --replicas=5   # scale to 5 pods
kubectl scale deployment my-app --replicas=1   # scale down to 1

# Update image (triggers rolling update)
kubectl set image deployment/my-app my-app=nginx:1.26

# Delete
kubectl delete deployment my-app
```

### Rolling Updates

When you update a Deployment (new image, new config), Kubernetes does a **rolling update** by default — it replaces Pods one at a time so your application stays available throughout.

```
Rolling Update (replicas: 3):

Step 1: Create Pod 4 (new version)
  Pod 1 (v1) running
  Pod 2 (v1) running
  Pod 3 (v1) running
  Pod 4 (v2) starting...

Step 2: Pod 4 ready, delete Pod 1
  Pod 2 (v1) running
  Pod 3 (v1) running
  Pod 4 (v2) running
  Pod 5 (v2) starting...

Step 3: Pod 5 ready, delete Pod 2
  ...and so on until all pods are v2

Zero downtime throughout the process.
```

```bash
kubectl rollout status deployment/my-app    # watch the rollout progress
kubectl rollout history deployment/my-app   # see rollout history
kubectl rollout undo deployment/my-app      # rollback to previous version
kubectl rollout undo deployment/my-app --to-revision=2   # rollback to specific version
```

---

## ReplicaSets

A ReplicaSet's job is simple — make sure a specified number of identical Pods are running at all times. If a Pod dies, it creates a new one. If there are too many, it deletes some.

In practice you do not create ReplicaSets directly. When you create a Deployment, the Deployment automatically creates and manages a ReplicaSet. You interact with Deployments, not ReplicaSets.

```
Deployment -> creates and manages -> ReplicaSet -> creates and manages -> Pods

You: "I want 3 pods"
  Deployment creates ReplicaSet
  ReplicaSet creates Pod 1, Pod 2, Pod 3
  Pod 2 crashes
  ReplicaSet notices: current=2, desired=3
  ReplicaSet creates Pod 4
```

The key difference: a Deployment adds rolling updates, rollback history, and update strategies on top of a ReplicaSet. Always use Deployments.

```bash
kubectl get replicasets                      # see the replicasets deployment created
kubectl describe replicaset <name>           # detailed status
```

---

## StatefulSets

Most applications you deploy are stateless — every Pod is identical, interchangeable, and disposable. But databases are different. They have state. They remember things. They need identity. StatefulSets exist specifically for this.

### The Problem With Running Databases as Deployments

Imagine you have a PostgreSQL database and you want to run 3 replicas for high availability. Your first instinct might be to create a Deployment with 3 replicas — but this breaks badly.

#### Why a Deployment fails for databases

In a Deployment, all Pods are treated as identical clones. They share the same storage or each gets random storage. There is no concept of "which one is the primary" — they are all equal.


![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774753121/uploads/s4lkrsyofbzxohfcadnj.png)


Real databases like PostgreSQL, MySQL, and MongoDB need exactly one primary that accepts writes, and one or more replicas that sync from the primary and serve reads. The roles are not interchangeable — and the replicas need to know which one is the primary. A Deployment has no way to express any of this.

### What StatefulSets Provide

StatefulSets give each Pod a stable, permanent identity. Three things change fundamentally.

#### Stable, Predictable Pod Names

Every Pod in a StatefulSet gets a fixed, ordered name that never changes — even after restarts.

```
Deployment pods (random, changes every restart):
  my-app-7d6f8b-xkp2q
  my-app-7d6f8b-mnr4t
  my-app-7d6f8b-q8zpl

StatefulSet pods (fixed, ordered, permanent):
  my-db-0   <- always the primary
  my-db-1   <- always replica 1
  my-db-2   <- always replica 2
```

When `my-db-1` crashes and restarts, it comes back as `my-db-1` — not a random name. Your application can hardcode `my-db-0` as the primary endpoint and trust it will always be there.

#### Ordered Startup and Shutdown

StatefulSets start and stop Pods in a strict order — and each Pod waits for the previous one to be fully ready before the next one starts.

```
Startup order (0 → 1 → 2):

  my-db-0 starts and becomes Ready
      ↓
  my-db-1 starts (waits for my-db-0 to be Ready first)
      ↓
  my-db-2 starts (waits for my-db-1 to be Ready first)

Shutdown order (2 → 1 → 0) — reverse:

  my-db-2 terminates
      ↓
  my-db-1 terminates
      ↓
  my-db-0 terminates (primary goes down last, safely)
```

This matters because replica 1 needs to connect to the primary (`my-db-0`) during startup to begin syncing. If the primary is not ready yet, startup fails. The ordered sequence prevents this.

#### Dedicated Storage Per Pod

Every Pod in a StatefulSet gets its own PersistentVolumeClaim — its own private storage that nobody else touches.

```
Deployment (shared or random storage — wrong for DBs):
  Pod A ──> random PVC  (data can end up anywhere)
  Pod B ──> random PVC
  Pod C ──> random PVC

StatefulSet (each Pod owns its own storage — always):
  my-db-0 ──> PVC: data-my-db-0  (only my-db-0 ever uses this)
  my-db-1 ──> PVC: data-my-db-1  (only my-db-1 ever uses this)
  my-db-2 ──> PVC: data-my-db-2  (only my-db-2 ever uses this)
```

When `my-db-1` crashes and comes back, it reconnects to the same `data-my-db-1` volume and picks up exactly where it left off. No data lost. No confusion.

### A Real Example — PostgreSQL StatefulSet

Here is what a real StatefulSet looks like for a PostgreSQL primary + replicas setup:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-db
spec:
  serviceName: my-db          # headless service name (required)
  replicas: 3
  selector:
    matchLabels:
      app: my-db
  template:
    metadata:
      labels:
        app: my-db
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        volumeMounts:
        - name: data             # mount the dedicated PVC here
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:          # this is what creates a separate PVC per Pod
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

The key part is `volumeClaimTemplates` — Kubernetes automatically creates `data-my-db-0`, `data-my-db-1`, `data-my-db-2` as separate PVCs, one per Pod. You do not create them manually.

### Headless Service — How Pods Find Each Other

StatefulSets need a **Headless Service** to work properly. A normal Service hides individual Pod IPs behind one stable IP. A Headless Service does the opposite — it gives each Pod its own DNS entry so they can address each other directly.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-db
spec:
  clusterIP: None        # this makes it headless
  selector:
    app: my-db
  ports:
  - port: 5432
```

With this headless service, each Pod gets a DNS entry:

```
my-db-0.my-db.default.svc.cluster.local   -> my-db-0's IP
my-db-1.my-db.default.svc.cluster.local   -> my-db-1's IP
my-db-2.my-db.default.svc.cluster.local   -> my-db-2's IP
```

Replica 1 can connect to the primary by addressing `my-db-0.my-db` directly. This is how replication works inside a StatefulSet.

### Deployment vs ReplicaSet vs StatefulSet

| | Deployment | ReplicaSet | StatefulSet |
|---|---|---|---|
| Pod names | Random suffix | Random suffix | Ordered: pod-0, pod-1, pod-2 |
| Pod identity | Interchangeable | Interchangeable | Unique and permanent |
| Startup order | All at once | All at once | Ordered (0 first, then 1, then 2) |
| Storage | Shared or random | Shared or random | Dedicated PVC per Pod |
| Rolling update | Yes | No | Yes — ordered (highest index first) |
| Use for | Web servers, APIs, stateless apps | Managed by Deployment | Databases, message queues |

### When to Use StatefulSets

Use a StatefulSet any time your application has state that must survive restarts and where each instance has a different role:

```
PostgreSQL, MySQL      -> primary writes, replicas read
MongoDB                -> primary + replica set
Kafka                  -> each broker has its own partition data
Redis Cluster          -> each node owns specific key slots
Elasticsearch          -> each node holds specific shards
ZooKeeper              -> ordered quorum, each node has fixed ID
```

A simple rule: if deleting a Pod and getting a new one with a different name would break things — use a StatefulSet.

### Commands

```bash
kubectl get statefulsets                        # list all StatefulSets
kubectl describe statefulset my-db              # detailed status + events
kubectl get pods -l app=my-db                   # see all pods with ordering
kubectl scale statefulset my-db --replicas=5    # scale up
kubectl scale statefulset my-db --replicas=2    # scale down (removes 4, then 3 first)
kubectl delete statefulset my-db                # delete StatefulSet (PVCs stay — data safe)
kubectl delete statefulset my-db --cascade=orphan  # delete but keep pods running
```

Note: deleting a StatefulSet does **not** delete the PVCs. Your data is safe. You have to manually delete PVCs if you want to clean up storage.

## DaemonSets

## DaemonSets

When you create a Deployment, you tell Kubernetes "I want 3 replicas" and Kubernetes picks which nodes to put them on. But some things should not run on just 3 nodes — they need to run on **every single node**, always. That is what DaemonSets are for.

### The Problem DaemonSets Solve

Think about log collection. Every node in your cluster is running Pods, and every Pod produces logs. If your log collector only runs on 3 out of 10 nodes, you are missing logs from 7 nodes entirely. You need one log collector sitting on every node, watching everything happening there.

A Deployment cannot guarantee this — it just spreads replicas wherever there is space. A DaemonSet guarantees exactly one Pod per node, no matter what.

```
Normal Deployment ("I want 3 replicas"):

  Node 1  [ Pod ]
  Node 2  [ Pod ]
  Node 3  [ Pod ]
  Node 4  (empty — Deployment doesn't care)
  Node 5  (empty — Deployment doesn't care)

DaemonSet ("one Pod on EVERY node, always"):

  Node 1  [ Pod ]
  Node 2  [ Pod ]
  Node 3  [ Pod ]
  Node 4  [ Pod ]   <- automatically added
  Node 5  [ Pod ]   <- automatically added
```

And it stays in sync automatically:

```
Cluster has 10 nodes  ->  DaemonSet runs 10 Pods
New node joins        ->  DaemonSet adds 1 Pod to it (11 total)
A node is removed     ->  That Pod is cleaned up (10 total)
```

You never have to manually adjust anything. The DaemonSet tracks the cluster and self-manages.

### What DaemonSets Are Used For

DaemonSets are always for infrastructure-level tasks — things that need visibility into a specific node, not just anywhere in the cluster.

| Use Case | Tool | Why Every Node |
|---|---|---|
| Log collection | Fluentd, Filebeat | Logs are written to each node's disk — collector must be local |
| Node monitoring | Prometheus Node Exporter | CPU, memory, disk metrics are node-specific |
| Networking | CNI plugins (Calico, Flannel) | Each node needs its own network agent to route traffic |
| Storage | CSI drivers | Storage plugins must run where the volumes are mounted |
| Security | Falco, intrusion detection agents | Threat detection needs to watch every node's syscalls |

A good rule of thumb: if the task needs to see what is happening **on a specific machine**, it belongs in a DaemonSet.

### How It Works Internally

When you create a DaemonSet, the Kubernetes control plane watches the list of nodes. For every node that exists and does not already have a Pod from this DaemonSet, it creates one. The DaemonSet controller keeps checking — if a node gets added, it acts. If a node gets removed, it cleans up.

```
DaemonSet Controller loop (runs constantly):

  Get list of all nodes
  For each node:
    Is there already a DaemonSet Pod here? -> do nothing
    No Pod here?                           -> create one

  Node joins cluster  -> Pod created automatically
  Node leaves cluster -> Pod cleaned up automatically
```

This is different from a Deployment, which just says "give me N Pods somewhere" and does not think in terms of nodes at all.

### Real Example — Log Collector with Fluentd

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
  namespace: kube-system       # infrastructure tools usually go here
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    metadata:
      labels:
        app: log-collector
    spec:
      containers:
      - name: fluentd
        image: fluentd:v1.16
        volumeMounts:
        - name: varlog
          mountPath: /var/log          # read logs from the node's /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log               # mount the actual node's filesystem
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

The key here is `hostPath` — the DaemonSet Pod mounts a folder directly from the node's filesystem. This is how it reads logs that other Pods wrote to disk. A regular Deployment Pod cannot do this reliably because it might be on a different node than the logs it needs to read.

### DaemonSet vs Deployment — Quick Comparison

| | Deployment | DaemonSet |
|---|---|---|
| How many Pods | You specify a number | One per node, always |
| Node selection | Kubernetes decides | Every node (or filtered nodes) |
| Scales with | Manual or HPA | Cluster size (nodes) |
| Use for | Your application | Infrastructure agents |
| New node joins | Nothing happens | Pod added automatically |

### Running DaemonSets on Specific Nodes Only

Sometimes you do not want the DaemonSet on every node — for example, a GPU monitoring agent should only run on GPU nodes. You can use a `nodeSelector` to limit which nodes get the Pod:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        hardware: gpu            # only nodes with this label
      containers:
      - name: gpu-monitor
        image: gpu-monitor:latest
```

Only nodes labelled `hardware=gpu` will get this Pod. All other nodes are skipped.

### Commands

```bash
kubectl get daemonsets                          # list all DaemonSets
kubectl get daemonsets -n kube-system           # DaemonSets in system namespace
kubectl describe daemonset log-collector        # full detail + events
kubectl get pods -l app=log-collector -o wide   # see which node each Pod is on
kubectl delete daemonset log-collector          # remove DaemonSet and all its Pods
```

The `-o wide` flag is especially useful for DaemonSets — it shows you which node each Pod is running on, so you can confirm every node has one.

## Jobs and CronJobs

Every resource you have seen so far — Deployments, StatefulSets, DaemonSets — is designed to run forever. Kubernetes restarts them if they stop. But not everything should run forever. A database migration should run once, finish, and never run again. A nightly backup should run at 2 AM and stop. For these, Kubernetes has **Jobs** and **CronJobs**.

### Pod Status Quick Reference

Before diving in, it helps to know what statuses you will see when you run `kubectl get pods` — especially when watching Jobs run:

| Status | What it means |
|---|---|
| `ContainerCreating` | Pod is being set up, image is being pulled |
| `Running` | Pod is live and working |
| `Completed` | Pod finished its task and exited — normal and expected for Jobs |
| `Error` | Pod crashed with a non-zero exit code |
| `CrashLoopBackOff` | Pod keeps crashing and restarting repeatedly |
| `Pending` | Pod is waiting to be scheduled on a node |
| `Terminating` | Pod is being deleted |
| `ErrImagePull` | Could not pull the container image |

When a Job Pod finishes successfully, its status becomes `Completed` — not `Error`, not `Terminating`. That is the expected healthy state for a Job.

---

### Jobs

A Job runs a Pod to completion. Once the Pod finishes successfully, the Job is done. Kubernetes does not restart it. If the Pod fails, the Job retries it — up to a limit you set.

#### Why Not Just Use a Deployment

This is the key difference that confuses beginners:

```
Deployment sees a Pod finish and thinks something went wrong:
  Pod completes -> "it shouldn't have stopped" -> restarts it forever

Job understands that finishing is the goal:
  Pod completes successfully -> "task done" -> stops, no restart
  Pod fails                  -> "something went wrong" -> retries
  Retries exceed backoffLimit -> Job marked as Failed
```

If you ran a database migration as a Deployment, Kubernetes would run it over and over again in an infinite loop — applying the same migration hundreds of times and corrupting your database.

#### How a Job Works

```
You create a Job: "run this migration script once"

  Job creates Pod
  Pod runs: python manage.py migrate
  Migration completes successfully
  Pod exits with code 0
  Job sees exit code 0 -> marks itself Complete -> done

If the Pod crashes (exit code 1):
  Job creates a new Pod and tries again
  Retries up to backoffLimit (default: 6)
  If all retries fail -> Job marked as Failed
```

#### Job YAML

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1        # how many Pods must succeed before Job is complete
  parallelism: 1        # how many Pods run at the same time
  backoffLimit: 3       # retry up to 3 times if Pod fails
  template:
    spec:
      restartPolicy: Never   # Never = create a new Pod on failure (not restart same one)
      containers:
      - name: migration
        image: my-app:latest
        command: ["python", "manage.py", "migrate"]
```

### restartPolicy — Never vs OnFailure

This is a required field for Jobs — Deployments do not need it because they always restart. For Jobs you must explicitly choose:

| restartPolicy | What happens on failure |
|---|---|
| `Never` | Creates a brand new Pod on failure. Old failed Pod stays — you can inspect its logs. |
| `OnFailure` | Restarts the container inside the same Pod. Pod is reused. |

Use `Never` when you want to debug failed Pods — they stick around so you can check what went wrong. Use `OnFailure` for simpler jobs where you just want it to keep retrying cleanly.

### Re-running a Job

An important operational detail: if you want to run the same Job again, you must delete it first and then apply again. Simply running `kubectl apply` on an unchanged Job returns "unchanged" and nothing runs.

```bash
kubectl delete job db-migration
kubectl apply -f job.yaml
```

This trips people up the first time — especially after running a migration and wanting to test it again.

### Parallel Jobs — Running Multiple Pods at Once

Jobs are not limited to one Pod at a time. You can run multiple Pods in parallel — useful for batch processing where you have a large dataset and want to split the work.

```yaml
spec:
  completions: 10       # 10 Pods must succeed total
  parallelism: 3        # run 3 at a time

# Kubernetes runs 3 pods simultaneously
# As each one completes, it starts the next
# Continues until 10 have succeeded
```

Real use case: you have 10,000 images to resize. Split into 10 Jobs, each handling 1,000, running 3 at a time.

#### Completed Jobs Stay Around

Completed Jobs and their Pods stick around after they finish. Kubernetes does not clean them up automatically — this is intentional so you can always check the logs.

```bash
kubectl logs job/db-migration     # check output even after it is done
```

If you want automatic cleanup, use `ttlSecondsAfterFinished`:

```yaml
spec:
  ttlSecondsAfterFinished: 3600    # auto-delete Job 1 hour after it completes
```

### Job Commands

```bash
kubectl apply -f job.yaml                   # create the Job
kubectl get jobs                            # list Jobs and their completion status
kubectl get pods                            # see the Pod the Job created
kubectl describe job db-migration           # full detail + events + pod status
kubectl logs job/db-migration               # view output of the Job's Pod
kubectl delete job db-migration             # delete Job and its Pods
```

---

### CronJobs

A CronJob is a Job with a schedule. It creates a new Job automatically at the time you define — just like Linux cron, but inside Kubernetes. You apply it once and Kubernetes handles everything from there.

#### When You Need CronJobs

```
Daily database backup    -> runs every night at 2 AM
Hourly cache cleanup     -> runs every hour
Weekly report generation -> runs every Monday at 9 AM
Expired token cleanup    -> runs every 15 minutes
```

Without CronJobs you would need an external scheduler — a separate cron server, a Lambda trigger, something outside the cluster — just to fire off a Kubernetes Job. CronJobs bring the scheduling inside the cluster.

#### How a CronJob Works

```
You apply the YAML once. You do nothing after that.

  12:00 -> Kubernetes sees it's time -> creates Job -> Pod runs -> Completed
  12:02 -> Kubernetes sees it's time -> creates Job -> Pod runs -> Completed
  12:04 -> Kubernetes sees it's time -> creates Job -> Pod runs -> Completed
  ...runs forever until you delete the CronJob

The CronJob itself never does any work.
It just creates a new Job at the right time.
The Job does the actual work.
```

#### Cron Schedule Syntax

The schedule uses standard Linux cron syntax — five fields:

```
  ┌──────── minute       (0 - 59)
  │ ┌────── hour         (0 - 23)
  │ │ ┌──── day of month (1 - 31)
  │ │ │ ┌── month        (1 - 12)
  │ │ │ │ ┌ day of week  (0 - 6, Sunday = 0)
  │ │ │ │ │
  * * * * *
```

Common examples:

| Schedule | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/2 * * * *` | Every 2 minutes |
| `0 2 * * *` | 2:00 AM every day |
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * 1` | 9 AM every Monday |
| `0 0 1 * *` | Midnight on the 1st of every month |
| `0 * * * *` | Every hour (at minute 0) |

Use [crontab.guru](https://crontab.guru) to build and test cron expressions — paste any expression and it tells you exactly when it runs in plain English.

#### CronJob YAML

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-backup
spec:
  schedule: "0 2 * * *"              # cron expression — 2 AM every day
  concurrencyPolicy: Forbid          # don't start new Job if previous is still running
  successfulJobsHistoryLimit: 3      # keep logs of last 3 successful Jobs
  failedJobsHistoryLimit: 1          # keep logs of last 1 failed Job
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: my-backup-tool:latest
            command: ["sh", "-c", "backup.sh"]
```

#### A Real Backup Example — With Volumes

Here is what a real CronJob looks like for backing up files from a node. The container command and volume setup work together:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: file-backup
spec:
  schedule: "*/2 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup-container
            image: busybox
            command:
            - sh
            - -c
            - >
              echo "Backup Started" ;
              mkdir -p /backups &&
              mkdir -p /demo-data &&
              cp -r /demo-data /backups &&
              echo "Backup Completed"
            volumeMounts:
            - name: data-volume
              mountPath: /demo-data      # where source data appears in the container
            - name: backup-volume
              mountPath: /backups        # where backups go in the container
          volumes:
          - name: data-volume
            hostPath:
              path: /demo-data           # actual folder on the NODE filesystem
              type: DirectoryOrCreate    # create it on node if it does not exist
          - name: backup-volume
            hostPath:
              path: /backups
              type: DirectoryOrCreate
```

**What busybox is:** A tiny Linux image (~1MB) with basic shell commands like `echo`, `sh`, `cp`, `mkdir`. Used for testing and simple tasks — not for production apps.

#### Why the Volume Section Matters — Not Just mkdir

This is easy to misunderstand. Two separate things happen here:

```
Volume section (DirectoryOrCreate):
  Runs BEFORE the container starts
  Creates /demo-data and /backups on the actual NODE filesystem
  Mounts them into the container at the paths you define
  This is what makes data SURVIVE after the container exits

mkdir in the container command:
  Runs AFTER the container starts
  Folders already exist because the volume created and mounted them
  Just a safety habit — does no harm but is redundant
```

Without the volume, `mkdir` would create the folder only inside the container's temporary filesystem. When the container exits, everything is gone. The `hostPath` volume is what keeps the data on the node permanently.

In real production you would replace `cp -r /demo-data /backups` with `pg_dump` for a database backup or `aws s3 cp` to push to S3. The structure stays exactly the same — only the command changes.

#### concurrencyPolicy — What If a Job Runs Too Long

Sometimes a Job takes longer than expected and the next scheduled run fires before the previous one has finished:

| Policy | Behaviour |
|---|---|
| `Allow` (default) | Start the new Job even if the previous one is still running |
| `Forbid` | Skip the new run if the previous Job is not done yet |
| `Replace` | Cancel the running Job and start a fresh one |

For backups, always use `Forbid` — two backup Jobs running at the same time will write to the same destination and corrupt each other.

#### CronJob Commands

```bash
kubectl apply -f cronjob.yaml                    # create the CronJob (do this once)
kubectl get cronjobs                             # list CronJobs and their schedule
kubectl describe cronjob daily-backup            # full detail + last schedule time
kubectl get jobs --watch                         # watch Jobs being created as schedule fires
kubectl get pods                                 # see Pods from each scheduled run
kubectl logs pod/<pod-name>                      # view output of a completed Pod
kubectl create job manual-run \
  --from=cronjob/daily-backup                   # trigger CronJob immediately for testing
kubectl delete cronjob daily-backup              # delete CronJob (running Jobs are not stopped)
```

The `--from` flag lets you trigger a CronJob right now — instead of waiting for 2 AM to test if your backup script actually works.

---

### Job vs CronJob — Summary

| | Job | CronJob |
|---|---|---|
| When it runs | Once, immediately when created | On a schedule (cron expression) |
| What it creates | Pods directly | A new Job at each schedule tick |
| Use for | One-time tasks (migrations, batch processing) | Recurring tasks (backups, cleanup, reports) |
| Retry on failure | Yes, up to `backoffLimit` | Yes — the Job it creates handles retries |
| Stays after completion | Yes — until deleted or TTL expires | History kept per `successfulJobsHistoryLimit` |
| Re-running | Must delete first, then apply again | Happens automatically on schedule |

## Services

Every Pod gets its own IP address when it starts. But Pods are temporary — they crash, get replaced, get rescheduled to different nodes. Every time a new Pod starts, it gets a completely different IP. If your frontend is hardcoded to talk to `10.244.1.5` and that Pod dies, the new Pod at `10.244.2.3` is unreachable. Your app breaks.

A **Service** solves this by giving you one stable, permanent address that never changes — no matter how many times the Pods behind it are replaced.

### How Services Work

```
Without Service:
  Frontend -> 10.244.1.5 (Pod IP) -> Pod dies -> new Pod is 10.244.2.3 -> BROKEN

With Service:
  Frontend -> 10.96.45.12 (Service IP) -> always works
  Service tracks healthy Pods using labels
  Pod dies and is replaced -> Service finds the new Pod automatically
  Frontend never notices anything changed
```

The Service IP never changes. It is registered in the cluster's internal DNS so you can also reach it by name:

```
http://backend-service        (within same namespace)
http://backend-service.default.svc.cluster.local   (full DNS name)
```

### How Services Find Pods — Label Selectors

A Service does not track specific Pods by name or IP. It uses **label selectors** — it finds every Pod in the cluster that has a matching label and routes traffic to them.

```yaml
# The Service says: "route traffic to anything with label app: backend"
spec:
  selector:
    app: backend

# The Pod must have that label to be picked up
metadata:
  labels:
    app: backend    <- Service finds this Pod
```

This is powerful — when a Pod crashes and a new one is created with the same label, the Service automatically starts routing to the new Pod. You never update the Service. Labels do the wiring.

You can verify which Pod IPs the Service is actually routing to at any moment:

```bash
kubectl get endpoints backend-service
# Shows the live Pod IPs currently behind this Service
```

If a Pod is unhealthy or not matching the label, it does not appear in endpoints — the Service only routes to ready, matching Pods.

#### Four Types of Services

### ClusterIP — Internal Only (Default)

ClusterIP is the default Service type. It gives you a stable internal IP that only works inside the cluster. External traffic cannot reach it at all.

```
  Frontend Pod -> ClusterIP Service -> Backend Pods
                 (internal cluster IP)

  Works: Pod A calls backend-service:80 -> reaches backend pods
  Fails: Someone outside the cluster tries to reach it -> no route
```

Use ClusterIP for anything that should not be publicly exposed — databases, internal APIs, cache layers, backend services that only your own Pods need to talk to.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP          # default — you can omit this line entirely
  selector:
    app: backend
  ports:
  - port: 80               # port the Service listens on inside the cluster
    targetPort: 8080       # port the container actually runs on
```

### NodePort — Expose on Every Node

NodePort opens a specific port on **every node** in the cluster. Any external traffic hitting `<NodeIP>:<NodePort>` reaches the Service and gets forwarded to the Pods.

```
  External user -> Node1-IP:30080 -> Service -> Pod
                   (or Node2-IP:30080 — any node works)
  Port range: 30000-32767
```

```yaml
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
  - port: 80           # internal Service port
    targetPort: 8080   # container port
    nodePort: 30080    # external port on every node (30000-32767)
```

NodePort works but has drawbacks — you expose an ugly high port number, you need to know a node's IP, and if that node goes down the IP changes. It is mostly used for local development and testing (Minikube), not for production.

### LoadBalancer — Cloud Public IP

LoadBalancer builds on top of NodePort but adds an external cloud load balancer automatically. When you create a LoadBalancer Service on AWS, GCP, or Azure — Kubernetes provisions an actual cloud load balancer (AWS ELB, GCP Load Balancer) and gives you a clean public IP or domain.

```
  Internet -> AWS ELB (clean public IP, port 80) -> Service -> Pods
```

```yaml
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

This is the standard way to expose a public-facing application in the cloud. The downside is cost — each LoadBalancer Service provisions a separate cloud load balancer. If you have 10 services, you pay for 10 load balancers. That is exactly the problem Ingress solves (one load balancer routing to many services).

On Minikube locally, LoadBalancer services stay `<pending>` for external IP because there is no cloud. Run `minikube tunnel` to simulate it.

### Headless Service — Direct Pod Access

A Headless Service has `clusterIP: None`. It does not give you a single stable IP. Instead, DNS returns the individual IP of each Pod directly. This means you can address specific Pods by name.

```
Normal Service:    DNS resolves to one stable ClusterIP -> load balanced to any Pod
Headless Service:  DNS resolves to individual Pod IPs directly
```

```yaml
spec:
  clusterIP: None    # makes it headless
  selector:
    app: my-db
```

This is used with StatefulSets. Because StatefulSet Pods have stable names (`my-db-0`, `my-db-1`, `my-db-2`), the headless service gives each Pod its own DNS entry:

```
my-db-0.my-db.default.svc.cluster.local  -> IP of my-db-0
my-db-1.my-db.default.svc.cluster.local  -> IP of my-db-1
my-db-2.my-db.default.svc.cluster.local  -> IP of my-db-2
```

Your database replica can connect directly to `my-db-0.my-db` as the primary. A normal Service would hide all three Pods behind one IP and make this impossible.

### Port vs TargetPort vs NodePort — Cleared Up

These three names confuse almost everyone at first:

```
  port        -> the port the SERVICE listens on (inside the cluster)
  targetPort  -> the port your CONTAINER actually runs on
  nodePort    -> the port opened on every NODE (only for NodePort type)

  Request flow:
  External:30080  ->  Service:80  ->  Container:8080
    nodePort           port            targetPort
```

A real example: your app runs on port `8080` inside the container. The Service listens on port `80` (cleaner). If you use NodePort, external users hit port `30080` on the node. Three different numbers, three different roles.

```yaml
ports:
- port: 80           # I call the Service on this port
  targetPort: 8080   # Service forwards to this port on the container
  nodePort: 30080    # External users hit this port on the node
```

### Service Types — When to Use What

| Type | Accessible From | Use For |
|---|---|---|
| `ClusterIP` | Inside cluster only | Databases, internal APIs, backends |
| `NodePort` | Outside via node IP and high port | Local dev, Minikube, quick testing |
| `LoadBalancer` | Outside via clean public IP | Production public-facing apps on cloud |
| `Headless` | Inside cluster, Pod-by-Pod | StatefulSets, databases needing direct Pod access |

### Commands

```bash
kubectl get services                          # list all Services
kubectl get services -o wide                  # shows selector too
kubectl describe service backend-service      # full detail — selector, endpoints, ports
kubectl get endpoints backend-service         # shows live Pod IPs currently behind Service

kubectl apply -f service.yaml                 # create or update a Service
kubectl delete service backend-service        # delete a Service

# Test a ClusterIP Service from inside the cluster
kubectl run test --image=busybox --rm -it -- sh
wget -qO- http://backend-service:80           # call the Service by name from inside
```

The `kubectl get endpoints` command is the most useful for debugging — if a Service is not routing traffic, check endpoints. If it shows `<none>`, your Pod labels do not match the Service selector.

## Ingress

You have learned that a LoadBalancer Service gives your app an external IP. That works fine for one service. But real applications have many services — a frontend, an API, an admin panel, a shop. If you create one LoadBalancer per service, you pay for a separate cloud load balancer for each one, and you expose a different IP for each. It gets expensive and messy fast. **Ingress** is how you solve this — one entry point, smart routing, one load balancer.

### The Problem Ingress Solves

Without Ingress, every service that needs to be publicly accessible needs its own LoadBalancer:

```
**Without Ingress**:

  my-app.com      -> LoadBalancer 1 (separate IP, separate cost) -> frontend service
  api.my-app.com  -> LoadBalancer 2 (separate IP, separate cost) -> api service
  shop.my-app.com -> LoadBalancer 3 (separate IP, separate cost) -> shop service

  10 services = 10 load balancers = 10x the cost
```

With Ingress, all traffic goes through one entry point. The Ingress Controller reads the hostname or path from the request and routes it to the right service internally:

**With Ingress**:


![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774753866/uploads/vn05bnyzhpejvzx7c2xq.png)



All your app services stay as ClusterIP (internal only). Only the Ingress Controller needs the external IP.

### The Three Pieces You Need

Ingress is not one thing — it is three things working together. Missing any one of them and nothing works.

#### Ingress Controller

This is the actual software running as a Pod inside your cluster. It is a reverse proxy (usually nginx) that watches for Ingress resources and configures itself to route traffic based on the rules you define.

**Without the Ingress Controller, Ingress resources do absolutely nothing.** The resource is just YAML sitting in etcd. The Controller is what reads it and actually routes traffic.

Popular choices:

| Controller | Use When |
|---|---|
| nginx-ingress | Default for most clusters, works everywhere |
| Traefik | Good automatic TLS, popular with Docker |
| AWS ALB Ingress Controller | Native AWS Application Load Balancer integration |
| GCE Ingress | Google Cloud native |

#### Ingress Resource

A YAML file you write that defines the routing rules. It says things like "if the hostname is `api.my-app.com`, send traffic to the `api-service` on port 8080." The Ingress Controller reads these rules and configures itself accordingly.

#### Services (ClusterIP)

Your app Pods still need Services — but they only need ClusterIP now. The Ingress Controller routes to those ClusterIP services, which forward to the Pods. No NodePort, no LoadBalancer on your app services.

### How Traffic Actually Flows

```
User types: http://my-app.com in browser

  Browser -> DNS lookup -> resolves my-app.com -> LoadBalancer IP
                                                        |
                                              Ingress Controller Pod
                                              reads Host header: "my-app.com"
                                              checks routing rules
                                              matches rule for my-app.com/
                                                        |
                                              frontend-service (ClusterIP)
                                                        |
                                              frontend Pod -> response back to user
```

The key insight: the Ingress Controller is the only Pod with an external IP. Everything behind it is internal.

### Installing the Ingress Controller

#### On Minikube (local)

```bash
minikube addons enable ingress

# Verify it is running
kubectl get pods -n ingress-nginx
# ingress-nginx-controller-xxx should show Running
```

#### On any other cluster (kubeadm, cloud, bare metal)

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/cloud/deploy.yaml

# Verify
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

Always check the official docs for the latest manifest URL: [kubernetes.github.io/ingress-nginx/deploy](https://kubernetes.github.io/ingress-nginx/deploy)

### Host-Based vs Path-Based Routing

There are two ways to write routing rules. You can use both in the same Ingress resource.

#### Host-Based Routing — Different subdomains go to different services

```
hello-world.local  →  Flask app service
nginx.local        →  Nginx app service
```

```yaml
rules:
  - host: "hello-world.local"
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: hello-world-service
              port:
                number: 80

  - host: "nginx.local"
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: nginx-service
              port:
                number: 80
```

#### Path-Based Routing — Same domain, different paths go to different services

```
myapp.com/        →  frontend service
myapp.com/api     →  api service
myapp.com/shop    →  shop service
```

```yaml
rules:
  - host: "myapp.com"
    http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: frontend-service
              port:
                number: 80
        - path: /api
          pathType: Prefix
          backend:
            service:
              name: api-service
              port:
                number: 8080
        - path: /shop
          pathType: Prefix
          backend:
            service:
              name: shop-service
              port:
                number: 80
```

### Full Ingress YAML — Explained

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /   # strip the path prefix before forwarding
spec:
  ingressClassName: nginx      # tells K8s which Ingress Controller handles this resource
  rules:
  - host: my-app.com           # match requests with this hostname
    http:
      paths:
      - path: /                # match all paths under /
        pathType: Prefix       # Prefix = match anything starting with /
        backend:
          service:
            name: frontend-service
            port:
              number: 80
      - path: /api             # more specific path — matched before /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
  - host: shop.my-app.com      # second hostname — different subdomain
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: shop-service
            port:
              number: 80
```

**What `ingressClassName: nginx` does:** If you have multiple Ingress Controllers running in the same cluster (nginx + traefik for example), this tells Kubernetes which one should handle this particular Ingress resource.

**What the annotation does:** `rewrite-target: /` strips the matched path before forwarding. So a request to `/api/users` gets forwarded to the api-service as `/users` — the service does not need to know about the `/api` prefix.

### Local Testing With Minikube

When testing locally on Minikube, the cluster runs inside a VM isolated from your machine. You need two extra steps to make Ingress work locally.

#### Step 1 — Patch controller to LoadBalancer

By default on Minikube the Ingress Controller is type NodePort. Patch it to LoadBalancer for clean port 80 access:

```bash
# Option A — one liner
kubectl patch svc ingress-nginx-controller -n ingress-nginx \
  -p '{"spec": {"type": "LoadBalancer"}}'

# Option B — opens vim editor (easier to remember for CKA exam)
kubectl edit svc ingress-nginx-controller -n ingress-nginx
# Find:     type: NodePort
# Change to: type: LoadBalancer
# Save: Esc -> :wq
```

#### Step 2 — Run minikube tunnel

Open a **dedicated terminal** and keep it running the entire time:

```bash
minikube tunnel
# requires sudo — port 80 is privileged on Linux
```

This bridges your host machine to the Minikube VM so port 80 requests actually reach the Ingress Controller. After running it, verify the external IP appeared:

```bash
kubectl get svc -n ingress-nginx
# ingress-nginx-controller should show EXTERNAL-IP: 127.0.0.1
```

#### Step 3 — Update /etc/hosts

Because you are using fake local domains (not real DNS), you need to tell your machine where to resolve them:

```bash
sudo nano /etc/hosts
```

Add at the bottom:

```
127.0.0.1   hello-world.local nginx.local
```

Now `curl http://hello-world.local` resolves to `127.0.0.1` which minikube tunnel forwards to your Ingress Controller.

#### Step 4 — Test

```bash
curl http://hello-world.local    # -> your Flask app
curl http://nginx.local          # -> nginx welcome page
```

Both go through port 80, same IP, routed to completely different Pods based only on the hostname in the request.

### Commands

```bash
# Apply and check
kubectl apply -f ingress.yaml
kubectl get ingress                          # shows ADDRESS (external IP) when ready
kubectl describe ingress my-ingress          # shows rules + backend + events

# Controller
kubectl get pods -n ingress-nginx            # verify controller is running
kubectl get svc -n ingress-nginx             # check external IP of controller

# Debug — test routing directly without DNS
curl -H "Host: hello-world.local" http://<EXTERNAL-IP>

# Minikube specific
minikube addons enable ingress
minikube tunnel                              # run in dedicated terminal, keep open
```

### Key Concepts for Interviews

**Q: What is the difference between an Ingress Controller and an Ingress resource?**
The Ingress resource is just routing rules stored in Kubernetes (YAML in etcd). The Ingress Controller is the actual nginx Pod that reads those rules and proxies traffic. One without the other does nothing.

**Q: Why use Ingress instead of a LoadBalancer per service?**
Cost and simplicity. One Ingress Controller with one LoadBalancer routes to dozens of services. One LoadBalancer per service multiplies cost with every new service you add.

**Q: How does the controller know which service to route to?**
It reads the `Host` header from the incoming HTTP request, matches it against the rules in the Ingress resource, then proxies to the matching ClusterIP service.

**Q: Why do your app services only need ClusterIP with Ingress?**
Because external traffic never hits them directly. The Ingress Controller is the only thing with an external IP. It routes internally to ClusterIP services, which is a private network address reachable within the cluster.

## Network Policies

By default, every Pod in a Kubernetes cluster can talk to every other Pod — across any namespace. This is fine for development but dangerous in production. Your frontend Pod should not be able to directly reach your database Pod. A compromised Pod should not be able to talk to everything else in the cluster.

**Network Policies** let you define rules for which Pods can send traffic to which other Pods, and on which ports.

---

### The Default Problem

```
Default Kubernetes networking (no Network Policies):

  [frontend-pod] -> can reach -> [backend-pod]    OK
  [frontend-pod] -> can reach -> [db-pod]         BAD — frontend should never talk to DB directly
  [random-pod]   -> can reach -> [db-pod]         BAD — any compromised pod can hit the DB
```

With Network Policies you lock this down:

```
With Network Policies:

  [frontend-pod] -> [backend-pod]   allowed
  [frontend-pod] -> [db-pod]        blocked
  [backend-pod]  -> [db-pod]        allowed (only backend talks to DB)
  anything else  -> [db-pod]        blocked
```

---

### How Network Policies Work

A Network Policy selects Pods using labels and defines ingress (incoming) and egress (outgoing) rules. If no Network Policy selects a Pod, that Pod allows all traffic. Once any Network Policy selects a Pod, only the traffic explicitly allowed by the policy is permitted — everything else is blocked.

> Network Policies require a CNI plugin that supports them — Calico, Cilium, or Weave. The default CNI in many clusters (like Flannel) does not enforce Network Policies. On managed clusters, EKS uses VPC CNI with Calico, GKE supports them natively.

---

### YAML Structure

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: production
spec:
  podSelector:              # which pods this policy applies to
    matchLabels:
      app: database
  policyTypes:
  - Ingress                 # control incoming traffic
  - Egress                  # control outgoing traffic
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend      # only pods with label app: backend can reach db
    ports:
    - protocol: TCP
      port: 5432            # only on this port
```

---

### Common Patterns

#### Allow only specific Pod to reach the database

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database          # applies to db pods
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend       # only backend pods allowed in
    ports:
    - protocol: TCP
      port: 5432
```

#### Deny all traffic to a Pod (default deny)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: production
spec:
  podSelector: {}            # {} selects ALL pods in the namespace
  policyTypes:
  - Ingress
  - Egress
  # no ingress or egress rules = deny everything
```

Apply this first to a namespace, then add specific allow rules on top. This is the recommended production pattern — deny all, then whitelist.

#### Allow traffic from a specific namespace

```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        name: monitoring     # allow pods from the monitoring namespace
```

#### Allow traffic from specific namespace AND specific pod

```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        name: monitoring
    podSelector:
      matchLabels:
        app: prometheus      # must match both — namespace AND pod label
```

---

### Ingress vs Egress

| | Ingress | Egress |
|---|---|---|
| Controls | Incoming traffic to the Pod | Outgoing traffic from the Pod |
| Use for | Who can reach this Pod | Where this Pod can connect to |
| Example | Only backend can reach DB | DB Pod can only talk to backup service |

---

### Commands

```bash
kubectl get networkpolicies -n production
kubectl get netpol -n production             # short form

kubectl describe networkpolicy db-policy -n production

kubectl apply -f network-policy.yaml
kubectl delete networkpolicy db-policy -n production
```

To test if a policy is working — exec into a Pod and try to reach another:

```bash
kubectl exec -it frontend-pod -- sh

# inside the pod
wget -qO- http://db-service:5432     # should be blocked if policy is correct
wget -qO- http://backend-service:8080  # should work
```

---

### Important Notes

Network Policies are additive — if multiple policies select the same Pod, the union of all their rules is applied. There is no way to write a "deny" rule in a specific policy — you deny by not including an allow rule.

If a Pod has no Network Policy selecting it, it allows all traffic in both directions. This is why the "deny all first, then whitelist" pattern is the safest approach for production namespaces.

## ConfigMaps and Secrets

Your app needs configuration — database names, ports, environment settings, passwords. Hardcoding these directly inside your Deployment or StatefulSet YAML is bad practice. If a value changes, you have to hunt through every file that uses it.

**ConfigMap** and **Secret** solve this by storing configuration separately. Your Pod references them by name. Change the ConfigMap, the value updates everywhere it is used.

```
Without ConfigMap / Secret:
  Deployment A -> hardcoded MYSQL_DATABASE: devops
  Deployment B -> hardcoded MYSQL_DATABASE: devops
  -> need to change DB name? edit every file

With ConfigMap:
  ConfigMap -> MYSQL_DATABASE: devops
  Deployment A -> references ConfigMap
  Deployment B -> references ConfigMap
  -> need to change DB name? update one ConfigMap
```

---

### ConfigMap

A ConfigMap stores non-sensitive configuration as plain text key-value pairs — database names, ports, feature flags, environment names.

#### Creating a ConfigMap

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config-map
data:
  MYSQL_DATABASE: devops       # key: value
  MYSQL_PORT: "3306"
  APP_ENV: production
```

Only two sections matter: `metadata.name` (how you reference it) and `data` (your key-value pairs).

#### Using ConfigMap in a Pod

```yaml
env:
- name: MYSQL_DATABASE
  valueFrom:
    configMapKeyRef:
      name: mysql-config-map     # which ConfigMap
      key: MYSQL_DATABASE        # which key inside it
```

Instead of `value: devops` hardcoded, you fetch it from the ConfigMap. If you update the ConfigMap, the value changes without touching the Deployment.

#### Load all keys at once

Instead of referencing one key at a time, inject all keys from a ConfigMap as environment variables:

```yaml
envFrom:
- configMapRef:
    name: mysql-config-map     # all keys become env vars automatically
```

#### Mount ConfigMap as a file

Instead of injecting values as env vars, you can mount the ConfigMap as files inside the container. Each key becomes a file, the value becomes the file content. Useful for nginx configs, app config files, or anything your app reads from disk.

```yaml
spec:
  volumes:
  - name: config-volume
    configMap:
      name: app-config
  containers:
  - name: my-app
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config    # all keys appear as files here
```

Inside the container at `/etc/config/` you will find a file for each key in the ConfigMap.

---

### Secret

A Secret stores sensitive data — passwords, API keys, tokens. It works exactly like ConfigMap but values must be **base64 encoded**.

> Base64 is encoding, not encryption. Anyone can decode it. Secrets are not encrypted by default — they are just kept separate from your code and have tighter access controls than ConfigMap. For real encryption, use encryption at rest or an external tool like HashiCorp Vault.

#### Encoding a value

```bash
echo -n "MyPassword123" | base64
# output: TXlQYXNzd29yZDEyMw==

# -n flag removes the trailing newline — always use it or you encode a newline too

# Decode it back
echo "TXlQYXNzd29yZDEyMw==" | base64 --decode
# output: MyPassword123
```

#### Creating a Secret

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
data:
  MYSQL_ROOT_PASSWORD: cm9vdAo=    # base64 encoded value of "root"
```

Or use `stringData` — Kubernetes encodes it for you automatically:

```yaml
stringData:
  MYSQL_ROOT_PASSWORD: root        # plain text — K8s encodes it at apply time
```

#### Using Secret in a Pod

```yaml
env:
- name: MYSQL_ROOT_PASSWORD
  valueFrom:
    secretKeyRef:               # same pattern as configMapKeyRef
      name: mysql-secret        # which Secret
      key: MYSQL_ROOT_PASSWORD  # which key inside it
```

The pattern is identical to ConfigMap — only the keyword changes from `configMapKeyRef` to `secretKeyRef`.

---

### Using Both Together

The correct pattern in production — sensitive values from Secret, non-sensitive config from ConfigMap:

```yaml
env:
- name: MYSQL_ROOT_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mysql-secret
      key: MYSQL_ROOT_PASSWORD

- name: MYSQL_DATABASE
  valueFrom:
    configMapKeyRef:
      name: mysql-config-map
      key: MYSQL_DATABASE
```

---

### Apply Order

ConfigMap and Secret must exist before the Pod that references them. Always apply in this order:

```bash
kubectl apply -f configmap.yaml      # first
kubectl apply -f secret.yaml         # second
kubectl apply -f statefulset.yaml    # third — references both above
```

If the Pod starts before its ConfigMap or Secret exists, it will fail with a not found error visible in `kubectl describe pod`.

---

### ConfigMap vs Secret

| | ConfigMap | Secret |
|---|---|---|
| Use for | Non-sensitive config | Passwords, tokens, API keys |
| Data format | Plain text | base64 encoded |
| Reference keyword | `configMapKeyRef` | `secretKeyRef` |
| Visible in describe | Yes, plain text | No, values are hidden |

---

### Commands

```bash
# Apply
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml

# List
kubectl get configmap
kubectl get cm                               # short form
kubectl get secret

# Inspect
kubectl describe configmap mysql-config-map  # shows values in plain text
kubectl describe secret mysql-secret         # values are hidden

# Create imperatively (handles base64 automatically for secrets)
kubectl create configmap my-config --from-literal=MYSQL_DATABASE=devops
kubectl create configmap my-config --from-file=config.properties

kubectl create secret generic mysql-secret \
  --from-literal=MYSQL_ROOT_PASSWORD=root   # K8s encodes it automatically

# Create secret from files (e.g. TLS certificates)
kubectl create secret generic tls-secret \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem

# Decode a secret value
kubectl get secret mysql-secret -o jsonpath='{.data.MYSQL_ROOT_PASSWORD}' | base64 --decode

# Delete
kubectl delete configmap mysql-config-map
kubectl delete secret mysql-secret
```

---

### Secret Types

When you run `kubectl get secret` you see a TYPE column:

| Type | Use for |
|---|---|
| `Opaque` | Default — generic passwords and custom values |
| `kubernetes.io/tls` | TLS certificates |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials |
| `kubernetes.io/service-account-token` | ServiceAccount tokens |

`Opaque` is what you use for almost everything unless you are dealing with TLS or registry auth.

---

### Important Notes

A Pod can only reference a ConfigMap or Secret from **its own namespace**. Cross-namespace references are not allowed.

If a referenced ConfigMap or Secret does not exist when the Pod starts, the Pod fails to start. The error shows in `kubectl describe pod` under Events.

For the CKA exam — `kubectl create secret generic` and `kubectl create configmap` with `--from-literal` is the fastest way to create them. No need to manually base64 encode anything.

## Storage — Volumes, PV, PVC, StorageClasses

Containers are temporary by design. Everything written inside a container's filesystem disappears the moment that container restarts or gets replaced. For stateless apps like a web server this is fine — they do not write anything important to disk. But for databases like MongoDB, PostgreSQL, or MySQL, data must survive outside the container. That is what Kubernetes storage is for.

### Why This Problem Exists

```
Without any volume:

  MongoDB Pod starts -> writes data to /data/db inside container
  Pod crashes -> container deleted -> /data/db is gone
  New Pod starts -> empty database -> all data lost

With persistent storage:

  MongoDB Pod starts -> writes data to /data/db
  /data/db is mapped to a folder on the NODE (outside the container)
  Pod crashes -> container deleted -> folder on node stays intact
  New Pod starts -> mounts same folder -> all data still there
```

The key idea: data must live **outside** the container, on something that survives the container's lifecycle.

### Three Levels of Storage

```
Level 1 — Inside the Pod (emptyDir)
  Tied to the Pod's lifecycle
  Pod deleted = volume deleted = data gone
  Only useful for sharing data between two containers in the same Pod

Level 2 — Outside the Pod, inside the Cluster (PersistentVolume)
  Exists independently of any Pod
  Pod dies, restarts, gets replaced — storage stays
  Data survives as long as the cluster exists

Level 3 — Outside the Cluster (Cloud Storage)
  AWS EBS, GCP Persistent Disk, Azure Disk, EFS
  Survives even if the entire cluster is destroyed
  What real production systems use
```

### emptyDir — The Simplest Volume

`emptyDir` is a temporary volume that lives as long as the Pod lives. It is created empty when the Pod starts and deleted when the Pod is deleted — but it survives container restarts inside the same Pod.

```yaml
spec:
  volumes:
  - name: shared-data
    emptyDir: {}              # created empty, lives with the Pod

  containers:
  - name: my-app
    volumeMounts:
    - name: shared-data
      mountPath: /data        # container writes here
```

```
When is emptyDir useful?
  Two containers in the same Pod need to share files
  Example: a web server container + a log shipper container
           both mount the same emptyDir at /logs
           web server writes logs, shipper reads and sends them

When emptyDir is NOT enough:
  Pod is deleted -> emptyDir gone -> data lost
  You need storage that outlives the Pod entirely
```

---

### PersistentVolume (PV) — The Actual Storage

A PersistentVolume is a piece of storage provisioned in the cluster that exists completely independently of any Pod. When a Pod is deleted, the PV stays. When a new Pod starts, it can mount the same PV and get all the data back.

Think of a PV as a storage unit that you have reserved — it sits there waiting to be used, and it keeps everything inside it safe regardless of what happens to the Pods.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi                         # how much storage this PV offers
  accessModes:
  - ReadWriteOnce                         # how it can be mounted (see table below)
  persistentVolumeReclaimPolicy: Retain   # what to do with data after PVC is deleted
  storageClassName: standard              # must match the PVC that claims this PV
  hostPath:
    path: /data/my-pv                     # folder on the node (local/testing only)
    type: DirectoryOrCreate               # create folder if it doesn't exist
```

### Access Modes — How the Volume Can Be Mounted

| Mode | Short Name | Meaning | Use For |
|---|---|---|---|
| ReadWriteOnce | RWO | One node can read and write | Databases (single instance) |
| ReadOnlyMany | ROX | Many nodes can read, none can write | Shared config files |
| ReadWriteMany | RWX | Many nodes can read and write | Shared file storage (needs EFS or NFS) |

Most databases use `ReadWriteOnce` — only one node should be writing to the database at a time.

#### PV Status

After creating a PV you will see a STATUS column in `kubectl get pv`:

| Status | Meaning |
|---|---|
| `Available` | PV exists but nothing has claimed it yet |
| `Bound` | A PVC has claimed this PV — reserved for that claim |
| `Released` | The PVC was deleted but the PV still exists (data is still there) |
| `Failed` | Automatic reclaim failed |

#### hostPath vs Production Storage

```
hostPath (what we use for local/testing):
  Mounts a folder from whichever node the Pod lands on
  Fine for single-node (Minikube, Docker Desktop)
  Dangerous on multi-node — if Pod moves to a different node,
  it gets a completely different (empty) folder

Cloud storage (what you use in production):
  AWS EBS, GCP Persistent Disk, Azure Disk
  Lives outside the cluster entirely
  Pod can be rescheduled to any node and still access the same data
```

Never use `hostPath` in a real multi-node production cluster. Use it only for learning locally.

---

### PersistentVolumeClaim (PVC) — The Request for Storage

A PVC is how a Pod asks for storage. The Pod does not talk to the PV directly — it creates a PVC saying "I need 10Gi with ReadWriteOnce" and Kubernetes finds a matching PV and binds them together.

This separation matters: you can swap the underlying storage (change the PV) without changing anything in your application code or Deployment.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  storageClassName: standard    # must match the PV's storageClassName
  accessModes:
  - ReadWriteOnce               # must match the PV's accessModes
  resources:
    requests:
      storage: 10Gi             # must be <= PV capacity
```

For a PVC to bind to a PV, three things must match:
- `storageClassName` — same value on both
- `accessModes` — same value on both
- `storage` request — PVC cannot ask for more than the PV offers

#### Using the PVC in a Pod

```yaml
spec:
  volumes:
  - name: db-storage                  # internal name — just a reference
    persistentVolumeClaim:
      claimName: my-pvc               # the PVC you created

  containers:
  - name: database
    image: postgres:15
    volumeMounts:
    - name: db-storage                # must match the volume name above
      mountPath: /var/lib/postgresql/data   # path inside the container
```

The `name` in `volumes` and `volumeMounts` must match — it is just an internal label connecting the two sections. It is not the PV or PVC name.

### How Everything Connects

```
Container writes to /var/lib/postgresql/data
          |
          | volumeMount maps this path to volume name "db-storage"
          |
     [ db-storage ]          <- internal name in Deployment
          |
          | backed by PVC
          |
     [ my-pvc ]              <- claims storage from cluster
          |
          | Kubernetes binds to matching PV
          |
     [ my-pv ]               <- defines actual storage (10Gi)
          |
          | hostPath (local) or cloud disk (production)
          |
     /data/my-pv on Node     <- real folder on the machine
```

Pod is deleted? The folder on the node still has all the data. New Pod mounts the same PVC, which points to the same PV, which points to the same folder. Everything picks up exactly where it left off.

---

### StorageClasses — Dynamic Provisioning

Manually creating a PV for every application is tedious. In a real cluster you might have dozens of apps each needing storage. StorageClasses automate this — when a PVC is created, Kubernetes automatically creates and provisions a PV for it. No manual PV creation needed.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs    # tells K8s what to use to create the PV
parameters:
  type: gp3                           # SSD type on AWS
  fsType: ext4
reclaimPolicy: Delete                 # delete the PV automatically when PVC is deleted
```

Now instead of creating a PV first, you just create a PVC that references the StorageClass:

```yaml
spec:
  storageClassName: fast-ssd    # K8s sees this and auto-creates the PV
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
```

```
Without StorageClass (manual):
  Admin creates PV -> developer creates PVC -> Kubernetes binds them

With StorageClass (dynamic):
  Developer creates PVC with storageClassName -> Kubernetes creates PV automatically
  No admin needed for every new storage request
```

Cloud providers (AWS EKS, GCP GKE, Azure AKS) all come with default StorageClasses pre-installed. When you create a PVC on EKS without specifying a storageClassName, it uses the default class and automatically provisions an EBS volume for you.

### reclaimPolicy — What Happens to Data When PVC is Deleted

| Policy | What Happens |
|---|---|
| `Retain` | PV and data stay — must manually delete when no longer needed. Safe. |
| `Delete` | PV and the underlying storage are deleted automatically. Used with cloud disks. |
| `Recycle` | Deprecated — wipes and makes PV available again. Do not use. |

Use `Retain` when you want to make sure data is never accidentally deleted. Use `Delete` with cloud StorageClasses where you want the EBS volume cleaned up automatically.

### Verifying Storage on the Node (Local Clusters)

After applying your PV and PVC, you can shell into the node to confirm the folder was created and data is being written there — this proves storage lives outside the container:

```bash
# Minikube — one command
minikube ssh
ls /data/my-pv       # see the folder and files

# Kind — nodes are Docker containers
docker ps                              # find the node container ID
docker exec -it <container-id> bash    # shell into the node
ls /data/my-pv                         # confirm data is there
```

### Commands

```bash
# Create
kubectl apply -f pv.yaml               # create the PersistentVolume
kubectl apply -f pvc.yaml              # create the PersistentVolumeClaim

# Check status
kubectl get pv                         # see all PVs and their status (Available -> Bound)
kubectl get pvc                        # see all PVCs and which PV they bound to
kubectl get storageclass               # list available StorageClasses
kubectl describe pv my-pv              # detailed info + events
kubectl describe pvc my-pvc            # see which PV it bound to + events

# Delete
kubectl delete pvc my-pvc             # release the claim (PV stays if reclaimPolicy: Retain)
kubectl delete pv my-pv               # delete the volume
```

Always run `kubectl get pv` and `kubectl get pvc` after applying to confirm both show `Bound`. If a PVC stays `Pending`, it means no PV matched — check that `storageClassName`, `accessModes`, and `storage` size all match.

## Labels, Selectors and Annotations

Kubernetes manages hundreds of Pods, Services, Deployments and other resources all at once. It needs a way to know which resources belong together, which Pods a Service should route to, which Pods a Deployment is managing. Labels are how all of this wiring works.

### Labels

A label is a key-value pair you attach to any Kubernetes resource. They are simple strings — but they are the glue that connects everything in the cluster.

```yaml
metadata:
  labels:
    app: my-app        # what application this belongs to
    env: production    # which environment
    version: v2        # which version
    tier: frontend     # which layer of the stack
```

You can put any labels you want. Kubernetes does not care about the names — you define what makes sense for your setup. But the labels you put on Pods must match what your Services and Deployments look for, otherwise nothing connects.

#### Why Labels Matter So Much

Without labels, a Service has no idea which Pods to send traffic to. A Deployment has no idea which Pods it created and is responsible for. Everything would be disconnected.

```
Service with selector "app: backend":
  Scans all Pods in the cluster
  Finds every Pod with the label app: backend
  Routes traffic to those Pods — and only those Pods

Deployment with matchLabels "app: backend":
  Tracks every Pod with the label app: backend
  If one crashes, it creates a new one with that same label
  The replacement is automatically picked up by the Service too
```

This is also why you must be careful with labels. If two different apps accidentally use the same label, a Service meant for one will start routing to the other.

#### Real Example — How Labels Wire Everything Together

```yaml
# Deployment creates Pods with this label
spec:
  selector:
    matchLabels:
      app: backend        # Deployment manages Pods with this label
  template:
    metadata:
      labels:
        app: backend      # every Pod gets this label

# Service routes to Pods with this label
spec:
  selector:
    app: backend          # matches the label on the Pods above
```

The Deployment and the Service never reference each other directly. They both just look for Pods with `app: backend`. The label is the shared contract between them.

---

### Selectors

A selector is how you query resources by their labels — either from kubectl on the command line, or from inside a resource definition like a Service or Deployment.

#### In Resource Definitions

```yaml
# Service selector — routes to Pods matching ALL of these labels
spec:
  selector:
    app: backend
    env: production      # Pod must have BOTH labels to be selected
```

Multiple labels in a selector work as AND — the Pod must have every label listed to match. A Pod with `app: backend` but `env: staging` would NOT be selected here.

#### From the Command Line

```bash
kubectl get pods -l app=my-app                    # Pods with this label
kubectl get pods -l env=production,app=backend    # Pods with BOTH labels (AND)
kubectl get pods -l env!=staging                  # Pods where env is NOT staging
kubectl get pods -l 'env in (production,staging)' # Pods where env is either value
kubectl get all -l app=my-app                     # all resource types with this label
```

This is useful when debugging — you can instantly see every resource that belongs to a specific app:

```bash
kubectl get all -l app=my-app
# Shows: pods, services, deployments, replicasets — all filtered to my-app
```

---

### Annotations

Annotations look exactly like labels — they are also key-value pairs on a resource. But they serve a completely different purpose. Annotations are for storing metadata and information. They are never used to select or filter resources.

```yaml
metadata:
  annotations:
    deployment.kubernetes.io/revision: "3"
    description: "Payment service v2 — added retry logic"
    contact: "team-payments@company.com"
    last-deployed-by: "daksh"
    nginx.ingress.kubernetes.io/rewrite-target: /    # read by the Ingress Controller
```

Annotations are read by:
- **Tools** — the nginx Ingress Controller reads its own annotations to know how to configure routing
- **Operators** — custom controllers read annotations to change their behaviour
- **Humans** — notes for your team about what a resource does or who owns it
- **CI/CD systems** — pipelines write metadata like commit SHA, deploy time, who triggered the deploy

#### A Practical Example

When you apply a Deployment, Kubernetes writes `deployment.kubernetes.io/revision: "3"` automatically as an annotation. This is how `kubectl rollout history` knows what version you are on. It stores deployment history as annotations — not labels, because you never need to filter Pods by their deployment revision number.

---

### Labels vs Annotations

| | Labels | Annotations |
|---|---|---|
| Purpose | Identify and group resources | Store metadata and extra information |
| Used for | Service selectors, Deployment management, filtering | Tool config, human notes, CI/CD metadata |
| Queryable with `-l` | Yes | No |
| Size limit | Short — meant to be queried | Can be large — not queried |
| Who reads them | Kubernetes itself + your selectors | Tools, operators, humans |

The simple rule: if you need to **select or filter** by it — use a label. If you just need to **store information** about the resource — use an annotation.

```
Label:      app: backend      <- Service uses this to find Pods
Annotation: contact: "team-payments@company.com"  <- humans read this, K8s ignores it
```

### Commands

```bash
# View labels
kubectl get pods --show-labels                     # show all labels on each pod
kubectl get pods -l app=my-app                     # filter by label
kubectl get pods -l env=production,app=backend     # filter by multiple labels (AND)
kubectl get pods -l env!=staging                   # exclude a label value
kubectl get all -l app=my-app                      # all resource types for one app

# Add or change labels
kubectl label pod my-pod env=production            # add a label
kubectl label pod my-pod env=staging --overwrite   # change an existing label
kubectl label pod my-pod env-                      # remove a label (note the dash at the end)

# Annotations
kubectl annotate pod my-pod contact="team@company.com"   # add annotation
kubectl describe pod my-pod                              # annotations show in describe output
```

## Resource Quotas and Limits

Every node in your cluster has a fixed amount of CPU and memory. If one Pod is allowed to use all of it, every other Pod on that node starves — they slow down, crash, or never get scheduled at all. Resource requests and limits are how you prevent this.

### The Problem Without Limits

```
Node has: 4 CPU cores, 8Gi memory

Pod A (no limits set) -> starts fine, then a memory leak kicks in
  -> uses 1Gi memory
  -> uses 2Gi memory
  -> uses 6Gi memory
  -> uses all 8Gi memory

Pod B, C, D on the same node -> out of memory -> crash
Node itself becomes unstable

All because Pod A had no ceiling.
```

Without limits, a single buggy or misbehaving Pod can take down every other Pod on the same node.

### Requests and Limits

There are two separate settings — `requests` and `limits` — and they do different things:

```yaml
resources:
  requests:           # minimum guaranteed — used for SCHEDULING decisions
    memory: "64Mi"
    cpu: "250m"       # 250m = 0.25 of one CPU core (1000m = 1 full core)
  limits:             # maximum allowed — the ceiling the container cannot exceed
    memory: "128Mi"
    cpu: "500m"
```

#### Requests — How Scheduling Works

`requests` is what Kubernetes uses to decide which node to place a Pod on. When you schedule a Pod, Kubernetes looks at every node and finds one that has at least that much **available** (unreserved) CPU and memory.

```
Pod requests: 250m CPU, 64Mi memory

Node 1: 100m CPU available  -> not enough -> skip
Node 2: 300m CPU available  -> enough     -> schedule here
```

Requests are a guarantee — Kubernetes will not place this Pod somewhere that cannot give it at least this much.

#### Limits — What Happens When Exceeded

`limits` is the hard ceiling. The container cannot use more than this. What happens when it tries depends on the resource:

```
CPU limit exceeded:
  Container is THROTTLED — it slows down
  It does not crash — it just runs slower
  The kernel restricts how much CPU time it gets

Memory limit exceeded:
  Container is KILLED — immediately
  Error: OOMKilled (Out Of Memory Killed)
  Kubernetes creates a new container to replace it
  If this keeps happening: CrashLoopBackOff
```

CPU is compressible — you can throttle it without crashing the process. Memory is not — if a process needs more memory and cannot get it, the OS kills it.

#### CPU Units — Millicores

```
1000m  = 1 full CPU core
500m   = 0.5 of a core (half)
250m   = 0.25 of a core (quarter)
100m   = 0.1 of a core (tenth)

A node with 4 CPU cores has 4000m total.
```

You can also write `0.5` instead of `500m` — both mean the same thing. Millicores (`m`) is just more precise for small values.

#### A Complete Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
  - name: my-app
    image: my-app:latest
    resources:
      requests:
        memory: "64Mi"    # schedule me on a node with at least 64Mi free
        cpu: "250m"       # schedule me on a node with at least 0.25 CPU free
      limits:
        memory: "128Mi"   # kill me if I try to use more than 128Mi
        cpu: "500m"       # throttle me if I try to use more than 0.5 CPU
```

```
What this means at runtime:

  Scheduler:    find a node with 64Mi + 250m available -> place Pod there
  At runtime:   Pod uses up to 128Mi memory (killed if exceeded)
                Pod uses up to 500m CPU (throttled if exceeded)

  The node reserved 64Mi/250m for this Pod (requests)
  The Pod can burst up to 128Mi/500m (limits)
```

### LimitRange — Setting Defaults for a Namespace

Manually setting requests and limits on every Pod is tedious. A `LimitRange` sets default values for every Pod in a namespace that does not specify its own:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: team-frontend
spec:
  limits:
  - type: Container
    default:              # applied as limits if none set
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:       # applied as requests if none set
      cpu: "100m"
      memory: "64Mi"
    max:                  # no container in this namespace can exceed this
      cpu: "2"
      memory: "1Gi"
```

With this in place, any Pod created in `team-frontend` without resource settings automatically gets `100m CPU / 64Mi memory` as requests and `500m CPU / 256Mi memory` as limits. No Pod can request more than `2 CPU / 1Gi`.

### ResourceQuota — Namespace-Level Total Limits

`LimitRange` sets per-container defaults. `ResourceQuota` sets the total limit for an entire namespace — the sum of all Pods combined.

This is used in multi-team clusters where you want to guarantee each team gets a fair share of the cluster and one team cannot hog everything.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-frontend
spec:
  hard:
    requests.cpu: "4"         # total CPU requests across ALL Pods in namespace
    requests.memory: "8Gi"    # total memory requests across ALL Pods
    limits.cpu: "8"           # total CPU limits across ALL Pods
    limits.memory: "16Gi"     # total memory limits across ALL Pods
    pods: "20"                # maximum number of Pods in this namespace
    services: "10"            # maximum number of Services
```

```
Team A namespace has quota: 4 CPU, 8Gi memory, 20 pods

Team A already has:
  10 pods using 3.5 CPU total, 7Gi memory total

Team A tries to add one more pod requesting 1 CPU, 2Gi:
  3.5 + 1 = 4.5 CPU -> exceeds quota of 4 -> REJECTED
  Pod does not get created
  kubectl returns an error: "exceeded quota"
```

Even if the cluster has spare capacity, Kubernetes enforces the namespace quota. Team A cannot use more than their allocation regardless of what other teams are doing.

### Requests vs Limits vs ResourceQuota — All Together

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774811731/uploads/tu6qbblqbuqq8voijrl0.png)

### Commands

```bash
# ResourceQuota
kubectl apply -f resourcequota.yaml
kubectl get resourcequota -n team-frontend
kubectl describe resourcequota team-quota -n team-frontend
# describe shows: how much quota exists, how much is used, how much is left

# LimitRange
kubectl apply -f limitrange.yaml
kubectl get limitrange -n team-frontend
kubectl describe limitrange default-limits -n team-frontend

# Check actual resource usage on nodes
kubectl top nodes                          # CPU and memory usage per node
kubectl top pods                           # CPU and memory usage per pod
kubectl top pods -n team-frontend          # usage in a specific namespace
```

`kubectl describe resourcequota` is the most useful — it shows used vs total for every quota item so you can see at a glance how close a namespace is to its limits.

## Probes

A Pod showing `Running` does not mean your application is actually working. It just means the container started. The app inside could be frozen, stuck waiting for a database, or not yet ready to serve traffic — and Kubernetes would have no idea. Probes are how you tell Kubernetes how to actively check if your app is healthy and what to do when it is not.

### The Problem Without Probes

```
Without probes:

  App crashes internally (deadlock, memory leak, frozen)
  Container is still technically "running"
  Kubernetes sees Running -> "all good" -> keeps sending traffic
  Users get errors or timeouts
  Nobody knows until someone checks manually

App starts but takes 45 seconds to connect to the database
  Kubernetes sees Running -> immediately sends traffic
  App is not ready yet -> every request fails for 45 seconds
  Users hit errors during startup
```

Probes give Kubernetes eyes inside the container — not just "is the process running" but "is the app actually healthy and ready."

### How Probes Check — Three Methods

The Kubelet (the agent running on each node) performs probe checks using one of three methods:

| Method | How it works | Use for |
|---|---|---|
| `httpGet` | Makes an HTTP request — success if response is 2xx or 3xx | Web apps, REST APIs |
| `tcpSocket` | Tries to open a TCP connection — success if it connects | Databases, Redis, any TCP service |
| `exec` | Runs a command inside the container — success if exit code is 0 | Custom health checks |

```yaml
# httpGet — most common for web apps
httpGet:
  path: /health
  port: 8080

# tcpSocket — for databases and services without HTTP
tcpSocket:
  port: 5432

# exec — for custom checks
exec:
  command: ["pg_isready", "-U", "postgres"]
```

---

#### The Three Probe Types

### Startup Probe — Is the App Done Starting?

The startup probe runs first, before anything else. While it is running, liveness and readiness probes are completely paused. Once it passes once, it stops running permanently and hands control to the other two.

```
Problem:
  Your app takes 2 minutes to start (loading large models, warming up caches)
  Liveness probe fires after 10 seconds -> app not ready yet -> fails
  Kubernetes restarts container -> app starts again -> liveness fires again -> restart loop
  App never fully starts

Solution — Startup Probe:
  Startup probe runs first
  Liveness and readiness are frozen until startup probe passes
  App gets full time to start
  Once startup probe passes -> never runs again -> liveness + readiness take over
```

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 3000
  failureThreshold: 30    # allow 30 failures before giving up
  periodSeconds: 10       # check every 10 seconds
  # 30 x 10s = 300s = 5 minutes maximum allowed startup time
```

If the startup probe never passes within `failureThreshold x periodSeconds`, the container is restarted.

### Readiness Probe — Is the App Ready for Traffic?

The readiness probe runs continuously after startup. If it fails, the Pod is removed from the Service endpoints — no traffic is sent to it. The container is **not restarted**. When the probe passes again, the Pod is automatically added back and traffic resumes.

```
Problem:
  App starts but takes time to connect to the database
  Kubernetes sees Running -> sends traffic immediately
  App responds: "DB not connected yet" -> user gets error

Solution — Readiness Probe:
  Probe checks /ready endpoint
  /ready returns 200 only when DB connection is established
  Until then -> Pod is excluded from Service -> no traffic reaches it
  DB connects -> /ready returns 200 -> Pod added back to Service
  Users never see an error
```

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 3000
  initialDelaySeconds: 5    # wait 5s after container starts before first check
  periodSeconds: 5          # check every 5 seconds
  failureThreshold: 3       # remove from Service after 3 consecutive failures
```

Readiness probe also handles temporary outages:

```
DB goes down at 3 PM:
  /ready returns 500
  readinessProbe fails 3 times
  Pod removed from Service endpoints
  No traffic hits this Pod
  DB comes back at 3:05 PM
  /ready returns 200
  Pod added back to Service automatically
```

### Liveness Probe — Is the App Still Alive?

The liveness probe also runs continuously. If it fails, Kubernetes restarts the container. Use it for situations where the app is running but internally stuck — deadlocked, frozen in an infinite loop, or no longer responding.

```
Problem:
  App has a memory leak and gets stuck after running for 6 hours
  Process is still running so Kubernetes sees Running
  But the app is frozen and returns no responses
  Without liveness probe: stays broken until someone notices

Solution — Liveness Probe:
  Probe checks /healthz every 10 seconds
  Frozen app cannot respond
  Probe fails 3 times in a row
  Kubernetes restarts the container
  App comes back fresh and responsive
```

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 3000
  initialDelaySeconds: 30   # IMPORTANT: must be > your app's startup time
  periodSeconds: 10
  timeoutSeconds: 5         # request must respond within 5s or counts as failure
  failureThreshold: 3       # restart after 3 consecutive failures
```

`initialDelaySeconds` on liveness is critical. Without it:

```
Container starts
Liveness probe fires immediately (app still starting up)
/healthz not ready yet -> fails
Kubernetes restarts container
Container starts again -> liveness fires immediately -> fails -> restart
-> CrashLoopBackOff
```

Set `initialDelaySeconds` to slightly more than your app's normal startup time.

---

### All Three Probes Together

```yaml
containers:
- name: node-api
  image: my-app:v1
  ports:
  - containerPort: 3000

  startupProbe:
    httpGet:
      path: /healthz
      port: 3000
    failureThreshold: 30      # 30 x 10s = 5 min to start
    periodSeconds: 10

  readinessProbe:
    httpGet:
      path: /ready            # separate endpoint — checks DB connection
      port: 3000
    initialDelaySeconds: 5
    periodSeconds: 5
    failureThreshold: 3

  livenessProbe:
    httpGet:
      path: /healthz          # checks if server is responding at all
      port: 3000
    initialDelaySeconds: 30   # wait for startup before first check
    periodSeconds: 10
    timeoutSeconds: 5
    failureThreshold: 3
```

Use `/healthz` and `/ready` as **separate endpoints**. They check different things:
- `/healthz` — is the server process alive and responding?
- `/ready` — is the app fully connected and ready (DB, cache, etc.)?

Never use the same endpoint for both liveness and readiness.

### Order of Execution

```
Container starts
      |
      v
startupProbe runs every 10s
      |
      | passes once -> stops permanently
      v
readinessProbe runs every 5s  ->  fail = removed from Service (no restart)
livenessProbe  runs every 10s ->  fail = container restarted
      |
      | (both run forever from this point)
```

### Quick Comparison

| | Startup | Readiness | Liveness |
|---|---|---|---|
| Runs when | At start only, once | Continuously | Continuously |
| On failure | Restart container | Remove from Service | Restart container |
| Pod restarted? | Yes | No | Yes |
| Purpose | Give slow apps time to start | Control traffic routing | Detect frozen/stuck apps |

---

### Real Situations and What to Use

These are the patterns you will actually see in a real company:

**App takes 2-3 minutes to start (ML model loading, large config)**
Use a startup probe with high `failureThreshold`. Without it, liveness kills the app before it finishes starting.

**App depends on a database that sometimes goes down briefly**
Use readiness probe on a `/ready` endpoint that checks the DB connection. When DB is down, Pod is pulled from Service automatically. Users hit other healthy Pods. When DB recovers, this Pod rejoins automatically.

**App has a known memory leak that causes it to freeze after hours**
Use liveness probe. The frozen process is still running but stops responding. Liveness detects the silence and restarts the container — giving it a clean state.

**App works fine but pod is Getting CrashLoopBackOff repeatedly**
Usually liveness probe firing too early. Check `initialDelaySeconds` — it is probably too low or missing. The app is being killed before it even finishes starting.

**Deployment has zero downtime rolling updates**
Readiness probe ensures new Pods only receive traffic once they are actually ready. Without it, the new Pod gets traffic the moment it starts and users hit errors.

---

### Debugging Probes

When probes fail, the Events section in `kubectl describe` tells you exactly what happened:

```bash
kubectl describe pod <pod-name>         # check Events section at the bottom
kubectl get pods -w                     # watch RESTARTS column go up
kubectl logs <pod-name> --previous      # logs from before the last restart
kubectl get events --sort-by='.lastTimestamp'   # cluster-wide events sorted by time
```

Events will show messages like:

```
Warning  Unhealthy  Liveness probe failed: connection refused
Normal   Killing    Container failed liveness probe, will be restarted
Warning  Unhealthy  Readiness probe failed: HTTP probe failed with statuscode: 500
```

The RESTARTS column in `kubectl get pods` going up repeatedly means liveness is killing the container. A Pod stuck in `Running` but not receiving traffic means readiness is failing.

## Taints, Tolerations and Node Affinity

By default Kubernetes can schedule any Pod on any node — the scheduler just picks whatever node has enough resources. But in real clusters, not all nodes are the same. Some have GPUs, some have more memory, some are reserved for critical workloads. You need a way to control where Pods land. Taints, Tolerations, and Node Affinity are the three tools for this.

### The Problem

```
Without Scheduling Control:

  [GPU-node]       <-- Web Server lands here  (GPU wasted)
  [HighMem-node]   <-- ML Job lands here      (no GPU, job fails)
  [General-node]   <-- Database lands here    (not enough memory)

  Result: wrong workloads on wrong nodes

  -----------------------------------------------

With Taints and Node Affinity:

  [GPU-node]       <-- ML Job only
  [HighMem-node]   <-- Database only
  [General-node]   <-- Web Server only

  Result: every workload on the right node
```

You need a way to say "these nodes are reserved for specific workloads" and "these Pods should only run on specific nodes."

---

### Taints and Tolerations

**Taints** go on nodes. A taint says "I repel Pods — unless they explicitly tolerate me."
**Tolerations** go on Pods. A toleration says "I can handle that taint — schedule me there."

Think of it like this: a tainted node puts up a sign saying "no entry." A Pod with a matching toleration has a pass that lets it through.

#### Adding a Taint to a Node

```bash
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
#                    node-name  key=value:effect
```

The taint has three parts — key, value, and effect:

| Effect | What it does |
|---|---|
| `NoSchedule` | New Pods without a matching toleration will not be scheduled here |
| `PreferNoSchedule` | Kubernetes tries to avoid scheduling here, but will if there is no other option |
| `NoExecute` | New Pods without toleration are not scheduled AND existing Pods without toleration are evicted immediately |

`NoSchedule` is the most common — use it to reserve nodes.
`NoExecute` is the strictest — use it when you want to clear a node of existing workloads too (e.g. during node maintenance).

#### Adding a Toleration to a Pod

```yaml
spec:
  tolerations:
  - key: "gpu"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
```

This Pod says "I tolerate the `gpu=true:NoSchedule` taint" — so it can be scheduled on `gpu-node-1`. Regular Pods without this toleration cannot.

#### Real Scenario — GPU Node Reservation

```
Goal: GPU nodes only run ML jobs. Nothing else lands there.

Step 1 — Taint the GPU nodes:
  kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
  kubectl taint nodes gpu-node-2 gpu=true:NoSchedule

Step 2 — Add toleration to ML job Pods:
  spec:
    tolerations:
    - key: "gpu"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"

Result:
  Regular Pods -> no toleration -> cannot schedule on GPU nodes -> go to general nodes
  ML Pods      -> have toleration -> can schedule on GPU nodes
```

#### Important — Taints Repel, They Do Not Attract

A toleration does not force a Pod onto the tainted node. It just allows it. The Pod can still land on any other node.

```
GPU node tainted with gpu=true:NoSchedule
ML Pod has matching toleration

ML Pod is allowed on GPU node
ML Pod could still land on a general node
Toleration = permission, not requirement

To force ML Pods onto GPU nodes you also need Node Affinity.
```

#### Removing a Taint

```bash
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule-
# add a dash at the end to remove the taint
```

---

### Node Affinity

Node Affinity works from the Pod side — a Pod says "I want to run on nodes with these labels." It attracts Pods to specific nodes based on node labels.

#### Label Your Nodes First

```bash
kubectl label nodes gpu-node-1 hardware=gpu
kubectl label nodes gpu-node-2 hardware=gpu
kubectl label nodes large-node-1 size=large
```

#### Required vs Preferred

There are two types of node affinity rules:

**Required** — the Pod will not be scheduled at all if no matching node exists. Hard rule.

**Preferred** — the scheduler tries to place the Pod on a matching node, but if none exists, it schedules elsewhere. Soft preference.

```yaml
spec:
  affinity:
    nodeAffinity:

      # REQUIRED — will not schedule if no node matches
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: hardware
            operator: In
            values: ["gpu"]       # node must have label hardware=gpu

      # PREFERRED — tries to match, but not required
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1                 # higher weight = stronger preference (1-100)
        preference:
          matchExpressions:
          - key: size
            operator: In
            values: ["large"]     # prefer nodes with label size=large
```

#### Operators Available

| Operator | Meaning |
|---|---|
| `In` | Label value is in the list |
| `NotIn` | Label value is not in the list |
| `Exists` | Label key exists (any value) |
| `DoesNotExist` | Label key does not exist |
| `Gt` | Label value is greater than |
| `Lt` | Label value is less than |

#### Real Scenario — Ensuring ML Pods Land on GPU Nodes

```
Problem:
  ML training pods have GPU toleration so they are allowed on GPU nodes
  But they could still land on a general node (no GPU) -> job fails

Solution — add required Node Affinity:
  spec:
    tolerations:
    - key: "gpu"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: hardware
              operator: In
              values: ["gpu"]

Result:
  Taint + Toleration: GPU nodes only accept ML Pods
  Node Affinity:      ML Pods only go to GPU nodes
  Together: complete two-way control
```

---

### Taints vs Node Affinity — Two Sides of the Same Problem

| | Taints and Tolerations | Node Affinity |
|---|---|---|
| Direction | Node pushes Pods away | Pod pulls itself toward nodes |
| Set on | The node | The Pod spec |
| Controls | Which Pods are allowed on a node | Which nodes a Pod prefers or requires |
| Use for | Reserving nodes, blocking unwanted workloads | Attracting Pods to specific hardware or zones |

They are complementary — use both together for full control:

```
Taints/Tolerations: "GPU nodes reject everyone except ML Pods"
Node Affinity:      "ML Pods must go to GPU nodes"

Together: ML Pods go to GPU nodes. Nothing else goes there.
```

### Commands

```bash
# Taints
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule       # add taint
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule-      # remove taint (dash at end)
kubectl describe node gpu-node-1 | grep Taints            # see taints on a node

# Node Labels (needed for Node Affinity)
kubectl label nodes gpu-node-1 hardware=gpu               # add label
kubectl label nodes gpu-node-1 hardware-                  # remove label
kubectl get nodes --show-labels                           # see all node labels
kubectl describe node gpu-node-1                          # full node detail including labels

# Check scheduling
kubectl describe pod <pod-name>    # Events section shows if scheduling failed and why
# Look for: "0/3 nodes are available: 3 node(s) had taint..."
# or:       "0/3 nodes are available: node(s) didn't match node affinity"
```

When a Pod is stuck in `Pending`, the Events section in `kubectl describe pod` tells you exactly why scheduling failed — whether it was a taint blocking it or a node affinity rule with no matching node.

## Horizontal and Vertical Pod Autoscaling

By default, Kubernetes runs a fixed number of Pods with fixed resources. If traffic spikes, your app struggles. If traffic drops, you waste resources. **Autoscaling** solves this — Kubernetes adjusts Pods and resources automatically based on real-time usage.

Two main tools for this:

- **HPA** — scales the number of Pods up or down
- **VPA** — scales the CPU and memory of existing Pods

Both require **Metrics Server** to work.

---

### Metrics Server

#### The Problem

Kubernetes does not know how much CPU or memory your Pods are actually using by default. It only knows what you *requested*. Without real usage data, it cannot make smart scaling decisions.

#### What Metrics Server Does

Metrics Server is a lightweight cluster add-on that collects real-time CPU and memory usage from the `kubelet` on every node and makes that data available to other components.

```
kubelet (on each node)
  -> reports CPU and memory usage
  -> Metrics Server collects it
  -> HPA and VPA read from Metrics Server
  -> kubectl top reads from Metrics Server
```

It does **not** store history. It only shows current usage at the moment you query.

### Install Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

On local clusters (Minikube, kubeadm), TLS verification may fail. Add the insecure flag to the deployment args:

```yaml
args:
  - --kubelet-insecure-tls
```

On Minikube specifically, use the addon:

```bash
minikube addons enable metrics-server
```

#### Verify it Works

```bash
kubectl get deployment metrics-server -n kube-system
kubectl top nodes       # CPU and memory per node
kubectl top pods        # CPU and memory per pod
```

If `kubectl top pods` works, Metrics Server is running and HPA/VPA will work.

---

### HPA — Horizontal Pod Autoscaler

#### The Problem

Your web app runs 2 Pods fine during normal hours. At 9 AM traffic spikes — both Pods hit 90% CPU, requests start failing. You manually scale up, but by the time you react, users are already hitting errors. At night traffic drops, but you forget to scale down — paying for 10 idle Pods all night.

#### What HPA Does

HPA watches a metric (CPU, memory, or custom) and automatically adjusts the number of Pod replicas to keep that metric near a target value.

```
Traffic spike -> CPU usage goes up above 70%
-> HPA adds more Pods -> load distributes across them -> CPU drops back down

Traffic drops -> CPU usage drops below 70%
-> HPA removes excess Pods -> saves resources
```

#### How HPA Works

HPA runs a control loop every 15 seconds (default). It queries Metrics Server for the current metric value, compares it to the target, and calculates how many replicas are needed:

```
desired replicas = ceil(current replicas * (current value / target value))

Example:
  current replicas: 2
  current CPU: 90%
  target CPU: 50%
  desired = ceil(2 * (90 / 50)) = ceil(3.6) = 4 replicas
```

#### Prerequisites

Two things must be in place before HPA works:

**1. Metrics Server must be installed** (covered above)

**2. Pods must have resource requests defined** — HPA calculates percentage usage relative to the requested value. Without a request, there is nothing to calculate against.

```yaml
resources:
  requests:
    cpu: 100m       # required for CPU-based HPA
    memory: 128Mi   # required for memory-based HPA
```

#### HPA YAML

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app          # deployment to scale
  minReplicas: 2          # never go below this
  maxReplicas: 10         # never go above this
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70   # scale when avg CPU across all pods > 70%
```

#### Commands

```bash
kubectl apply -f hpa.yaml

kubectl get hpa                        # current replicas, target, current metric
kubectl describe hpa my-app-hpa        # full detail including scale events
kubectl top pods                       # verify metric data is flowing
```

The `kubectl get hpa` output shows three key columns:

```
NAME          REFERENCE        TARGETS         MINPODS   MAXPODS   REPLICAS
my-app-hpa   Deployment/app   45%/70%         2         10        3
                               ^current ^target
```

If TARGETS shows `<unknown>/70%`, Metrics Server is not running or Pods are missing resource requests.

---

### VPA — Vertical Pod Autoscaler

#### The Problem

You have a PostgreSQL database running as a single Pod. It cannot scale horizontally — you cannot just add more database Pods. But over time, as data grows, the Pod needs more memory. You need to increase its resource limits without adding more replicas.

#### What VPA Does

VPA watches the actual CPU and memory usage of your Pods and automatically adjusts their `requests` and `limits` to match real usage. Instead of more Pods, it makes the existing Pod bigger (or smaller if it is over-provisioned).

```
Pod using 80% of its 256Mi memory limit constantly
-> VPA Recommender detects this
-> VPA Updater evicts the Pod
-> VPA Admission Controller injects new limits (e.g. 512Mi) at Pod creation
-> Pod restarts with correct resources
```

#### VPA Components

| Component | Role |
|---|---|
| Recommender | Reads metrics from Metrics Server, calculates ideal CPU and memory values |
| Updater | Evicts Pods that need resource changes so they restart with new values |
| Admission Controller | Intercepts new Pods at creation and injects the recommended resource values |

#### Install VPA

VPA is not built into Kubernetes. Install it from the autoscaler repo:

```bash
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh
```

This creates the VPA CRDs, RBAC roles, and deploys all three components:

```bash
kubectl get pods -n kube-system | grep vpa
# vpa-recommender
# vpa-updater
# vpa-admission-controller
```

#### VPA YAML

```yaml
# vpa.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
  namespace: default
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Off"    # start with Off to see recommendations safely
```

#### Update Modes

| Mode | What it does |
|---|---|
| `Off` | Only shows recommendations, never applies anything — safe for observing |
| `Initial` | Only applies resources to new Pods, never evicts running ones |
| `Recreate` | Evicts and restarts Pods with updated resources when needed |
| `Auto` | Same as Recreate — fully automated, applies changes at any time |

Start with `Off` mode first. Check what VPA recommends before letting it evict and restart your Pods automatically.

#### Reading VPA Recommendations

```bash
kubectl describe vpa my-app-vpa
```

Output:

```
Recommendation:
  Container Recommendations:
    Container Name: my-app
      Lower Bound:   cpu: 50m,  memory: 100Mi
      Target:        cpu: 150m, memory: 200Mi   <- VPA will apply this in Auto mode
      Upper Bound:   cpu: 300m, memory: 400Mi
```

- **Target** — the value VPA will actually set on the Pod
- **Lower Bound** — minimum safe value based on observed usage
- **Upper Bound** — maximum it might need under high load

### Commands

```bash
kubectl apply -f vpa.yaml

kubectl describe vpa my-app-vpa     # see recommendations
kubectl top pods                    # see current actual usage
kubectl get pods -n kube-system | grep vpa   # verify VPA components are running
```

---

### HPA vs VPA

| | HPA | VPA |
|---|---|---|
| What it scales | Number of Pods | CPU and memory per Pod |
| Direction | Horizontal — more replicas | Vertical — bigger/smaller Pod |
| Best for | Stateless apps, web servers, APIs | Single-instance apps, databases |
| Requires pod restart | No | Yes — Pod is evicted and recreated |
| Use together | Not recommended in Auto mode | Use Off/Initial mode alongside HPA |

Do not use HPA and VPA `Auto` mode on the same Deployment — they conflict. HPA adds replicas, VPA evicts them to resize. If you need both, set VPA to `Initial` mode so it only sets resources at Pod creation and leaves running Pods alone.

---

### Full Flow

```
[Metrics Server]
  kubelet on each node -> reports CPU and memory usage
  Metrics Server collects it -> HPA and VPA read from it

[HPA flow]
  CPU crosses threshold -> HPA adds/removes Pod replicas

[VPA flow]
  Pod resource usage observed -> Recommender calculates target values
  Updater evicts Pod -> Admission Controller injects new values -> Pod restarts
```

## Pod Disruption Budgets (PDB)

Kubernetes sometimes needs to remove Pods from nodes — during a cluster upgrade, node maintenance, or when a node is being drained. Without any constraints, Kubernetes could take down all replicas of your app at once, causing a complete outage.

**Pod Disruption Budgets** tell Kubernetes the minimum number of Pods that must stay running during these voluntary disruptions. Kubernetes will not proceed with removing a Pod if doing so would violate the budget.

---

### The Problem

```
Your app has 3 replicas for high availability.
Cluster upgrade starts — Kubernetes drains nodes one by one.

Without PDB:
  Node 1 drains -> Pod 1 removed
  Node 2 drains -> Pod 2 removed  <- both happen at same time
  Node 3 drains -> Pod 3 removed
  -> All 3 pods gone simultaneously -> complete outage

With PDB (minAvailable: 2):
  Node 1 drains -> Pod 1 removed -> 2 pods still running (budget satisfied)
  Node 2 drain -> would leave only 1 pod -> budget violated -> WAIT
  -> Kubernetes waits for Pod 1 to reschedule first
  -> Pod 1 running on new node -> now 3 pods again
  -> Node 2 drains -> 2 pods still running -> OK
  -> Zero downtime
```

---

### Voluntary vs Involuntary Disruptions

PDB only protects against **voluntary disruptions** — actions that a human or system intentionally triggers:

```
Voluntary (PDB protects):        Involuntary (PDB does not help):
  kubectl drain node               Node hardware failure
  Cluster upgrade                  Out of memory kill
  Node maintenance                 Kernel panic
  Scaling down node pool           Power outage
```

For involuntary disruptions, you rely on replicas and health probes to recover.

---

### YAML

#### minAvailable — minimum Pods that must stay running

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2              # at least 2 pods must be running at all times
  selector:
    matchLabels:
      app: my-app              # applies to pods with this label
```

#### maxUnavailable — maximum Pods that can be down at once

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  maxUnavailable: 1            # at most 1 pod can be unavailable at a time
  selector:
    matchLabels:
      app: my-app
```

Both do similar things from opposite directions. Use whichever reads more naturally for your use case.

You can also use percentages:

```yaml
minAvailable: "50%"      # at least 50% of pods must stay running
maxUnavailable: "25%"    # at most 25% of pods can be down
```

---

### minAvailable vs maxUnavailable

| | minAvailable | maxUnavailable |
|---|---|---|
| Defines | Minimum pods that must be running | Maximum pods allowed to be down |
| Example | `minAvailable: 2` with 3 replicas = 1 can be removed | `maxUnavailable: 1` with 3 replicas = 1 can be removed |
| Use when | You know the minimum safe count | You know the max disruption you can tolerate |

For most apps, `maxUnavailable: 1` is the simplest and most common choice.

---

### Practical Rules

If you have 3 replicas and set `minAvailable: 3` — Kubernetes can never drain any node running your app. Node maintenance becomes impossible. Always leave room for at least 1 disruption.

If you have only 1 replica and set `minAvailable: 1` — same problem. PDB with a single replica effectively blocks all voluntary disruptions.

```
3 replicas, minAvailable: 2  -> good, 1 pod can be removed at a time
3 replicas, minAvailable: 3  -> bad, nothing can ever be drained
1 replica,  minAvailable: 1  -> bad, blocks all maintenance
```

---

### Commands

```bash
kubectl apply -f pdb.yaml

kubectl get pdb                          # list all PDBs
kubectl get pdb -n production

kubectl describe pdb my-app-pdb          # see current status, allowed disruptions
```

`kubectl describe pdb` output:

```
Name:           my-app-pdb
Min available:  2
Selector:       app=my-app
Status:
  Allowed disruptions:  1       <- how many pods can be removed right now
  Current:              3       <- pods currently running
  Desired:              3       <- pods expected
  Total:                3
```

The `Allowed disruptions` field is the key number — if it shows `0`, Kubernetes will not drain any node running these Pods until a Pod is rescheduled elsewhere.

---

### When to Use PDB

Use PDB for any app where downtime matters:

- Web servers and APIs with multiple replicas
- Message queue consumers
- Any stateless app running 2 or more replicas

You do not need PDB for single-replica apps or batch jobs — it does not help there. Focus on adding replicas first, then protect them with a PDB.

## RBAC — Role Based Access Control

By default in a real cluster, anyone with `kubectl` access can do everything — delete Pods, read Secrets, modify Deployments. RBAC fixes this by letting you define exactly who can do what on which resources.

---

### How RBAC Works

RBAC has four building blocks that work together:

```
Role / ClusterRole          -> defines WHAT actions are allowed on WHAT resources
RoleBinding / ClusterRoleBinding -> assigns that Role to a user, group, or ServiceAccount
```

The flow is always the same:


![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1774814909/uploads/h6kxuh9vbxipsjkojquh.png)


- **Role** — permissions scoped to one namespace
- **ClusterRole** — permissions across all namespaces (cluster-wide)
- **RoleBinding** — attaches a Role to a user/ServiceAccount in a namespace
- **ClusterRoleBinding** — attaches a ClusterRole cluster-wide
- **ServiceAccount** — an identity for Pods and apps (not humans)

---

### Role

A Role defines what actions are allowed on which resources, inside a specific namespace.

```yaml
# role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: staging
rules:
- apiGroups: [""]                        # "" = core API group (pods, services, configmaps)
  resources: ["pods", "pods/logs"]
  verbs: ["get", "list", "watch"]        # read-only access
```

#### Common verbs

| Verb | Action |
|---|---|
| `get` | Read a single resource |
| `list` | List all resources |
| `watch` | Watch for changes |
| `create` | Create a new resource |
| `update` | Update an existing resource |
| `patch` | Partially update |
| `delete` | Delete a resource |
| `*` | All of the above |

#### Common apiGroups

| apiGroup | Covers |
|---|---|
| `""` | Core resources — Pods, Services, ConfigMaps |
| `apps` | Deployments, ReplicaSets, StatefulSets |
| `batch` | Jobs, CronJobs |
| `rbac.authorization.k8s.io` | Roles, RoleBindings |
| `*` | Everything |

---

### RoleBinding

A RoleBinding attaches a Role to a user or ServiceAccount inside a namespace.

```yaml
# rolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: staging
subjects:
- kind: User                            # who gets the permissions
  name: john@company.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role                            # which role to attach
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

---

### ClusterRole and ClusterRoleBinding

Same as Role and RoleBinding, but apply across every namespace in the cluster. Use this for monitoring agents, admin access, or anything that needs to read resources cluster-wide.

```yaml
# clusterrole.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-reader
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["get", "list", "watch"]    # read access to everything, cluster-wide
```

```yaml
# clusterrolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-reader-binding
subjects:
- kind: ServiceAccount
  name: monitoring-agent
  namespace: monitoring
roleRef:
  kind: ClusterRole
  name: cluster-reader
  apiGroup: rbac.authorization.k8s.io
```

---

### ServiceAccount

A ServiceAccount is an identity for Pods and apps — not for humans. When a Pod needs to call the Kubernetes API (e.g. a monitoring agent reading Pod stats), it uses a ServiceAccount.

```yaml
# serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: apache-user
  namespace: apache
```

In a RoleBinding, use `kind: ServiceAccount` (not `kind: User`) when binding to a Pod identity:

```yaml
subjects:
- kind: ServiceAccount
  name: apache-user
  namespace: apache
```

> `kind: User` works for `kubectl auth can-i --as=` testing, but for a Pod to actually use the identity at runtime, it must be a ServiceAccount.

---

### Role vs ClusterRole

| | Role | ClusterRole |
|---|---|---|
| Scope | One namespace | All namespaces |
| Bound with | RoleBinding | ClusterRoleBinding |
| Use for | App-specific access | Admin or monitoring access |

---

### Commands

```bash
# Apply RBAC files
kubectl apply -f serviceaccount.yaml
kubectl apply -f role.yaml
kubectl apply -f rolebinding.yaml

# List roles and bindings
kubectl get roles -n staging
kubectl get rolebindings -n staging
kubectl get clusterroles
kubectl get clusterrolebindings

# Check if a user/serviceaccount can do something
kubectl auth can-i get pods -n staging
kubectl auth can-i get pods -n staging --as=john@company.com
kubectl auth can-i delete deployments --as=john@company.com

# Check your own identity
kubectl auth whoami
```

---

### Full Access Role (Admin / Testing Only)

```yaml
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
```

This gives full access to everything. Never use in production — only for admin roles or local testing.

## Helm — Package Manager

Installing a real application in Kubernetes means writing and managing many YAML files — Deployment, Service, ConfigMap, Ingress, Secrets, RBAC, PVC. For every environment (dev, staging, prod) you repeat this manually. **Helm** packages all of it into a single reusable unit.

---

### What Helm Does

```
Without Helm:
  kubectl apply -f deployment.yaml
  kubectl apply -f service.yaml
  kubectl apply -f configmap.yaml
  kubectl apply -f ingress.yaml
  kubectl apply -f secret.yaml
  kubectl apply -f pvc.yaml
  ...manage all separately, version them yourself, repeat per environment

With Helm:
  helm install my-app ./my-app-chart          -> deploys everything at once
  helm upgrade my-app ./my-app-chart          -> update with one command
  helm rollback my-app 1                      -> roll back instantly
```

One chart. One command. Works across dev, staging, and prod without duplicating YAML.

---

### Key Concepts

| Term | Meaning |
|---|---|
| **Chart** | A package — contains all K8s YAML templates for an application |
| **Release** | A running instance of a chart in your cluster |
| **Values** | Config file to customize a chart without editing templates |
| **Repository** | A place to store and share charts (like DockerHub for images) |

The same chart can be installed multiple times with different names and values:

```bash
helm install dev-app  ./my-chart    # dev release
helm install prod-app ./my-chart    # prod release — same chart, different config
```

---

### Chart Structure

```
my-chart/
├── Chart.yaml          # chart name, version, description
├── values.yaml         # default config values — customize here
├── charts/             # dependency charts
└── templates/          # all K8s YAML files with template placeholders
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── configmap.yaml
    ├── hpa.yaml
    ├── serviceaccount.yaml
    ├── NOTES.txt        # shown to user after helm install
    └── _helpers.tpl     # reusable template functions
```

Generate this structure automatically:

```bash
helm create my-chart
```

Templates use `{{ .Values.xxx }}` placeholders that get replaced by values from `values.yaml` at install time.

---

### Installation

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

helm version    # verify
```

---

### Commands

#### Repos

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update                        # refresh chart lists

helm search repo nginx                  # search added repos
helm search hub prometheus              # search ArtifactHub.io
```

#### Install

```bash
helm install my-nginx ingress-nginx/ingress-nginx          # from repo
helm install my-release ./my-chart                         # from local folder

# With custom values
helm install my-release ./my-chart \
  --set replicaCount=3 \
  --set image.tag=v2 \
  -f custom-values.yaml                 # override from a file
  --create-namespace -n my-namespace    # create namespace if it doesn't exist
```

Command syntax:

```
helm install  dev-apache  ./apache-helm  -n dev-apache
              ↑           ↑              ↑
          release name  chart folder   namespace
```

##### Inspect

```bash
helm list                               # all releases in current namespace
helm list -A                            # all releases across all namespaces
helm status my-release                  # status of a release
helm get values my-release              # see values currently applied
helm history my-release                 # revision history
```

#### Upgrade and Rollback

```bash
helm upgrade my-release ./my-chart --set image.tag=v3

helm rollback my-release 1              # roll back to revision 1
```

Every install, upgrade, and rollback creates a new revision:

```
REVISION    STATUS        DESCRIPTION
1           superseded    Install complete
2           superseded    Upgrade complete
3           deployed      Rollback to 1
```

#### Uninstall

```bash
helm uninstall my-release
```

---

### Real World Flow

```
1. helm create apache-helm
         |
2. Edit values.yaml and templates/
         |
3. helm install dev-apache ./apache-helm -n dev-apache
   helm install prd-apache ./apache-helm -n prd-apache
         |
4. Need a change? (e.g. scale prod to 3 replicas)
   -> Edit values.yaml: replicaCount: 3
   -> Bump version in Chart.yaml: 0.1.0 -> 0.1.1
   -> helm upgrade prd-apache ./apache-helm -n prd-apache
         |
5. Something broke?
   -> helm rollback prd-apache 1 -n prd-apache
```

Both dev and prod run from the same chart. Upgrading prod does not touch dev until you explicitly upgrade it too.

> Always bump the version in `Chart.yaml` before packaging and upgrading. If the version does not change, Helm may not recognize it as a new release.

---

### Why Helm

```
Without Helm -> apply 6+ files manually per environment, version yourself
With Helm    -> one chart, one command, deploy to any environment
               rollbacks built in, versioned, values override per environment
```

## kubectl — Commands Reference

`kubectl` is the command-line tool for interacting with Kubernetes. Every operation — creating, viewing, updating, deleting resources — goes through kubectl.

---

### Cluster and Context

```bash
kubectl config get-contexts              # list all clusters you have access to
kubectl config use-context my-cluster    # switch to a cluster
kubectl config current-context          # which cluster you are on now
```

---

### Get Resources

```bash
kubectl get pods                         # pods in default namespace
kubectl get pods -n staging              # pods in a specific namespace
kubectl get pods -A                      # pods across ALL namespaces
kubectl get pods -o wide                 # extra detail — node name, IP
kubectl get pods -o yaml                 # full YAML output of the resource

kubectl get all                          # pods, services, deployments, replicasets
kubectl get nodes                        # list cluster nodes
kubectl get namespaces                   # list all namespaces
```

---

### Describe

Shows detailed info plus Events — useful for debugging why something is not working.

```bash
kubectl describe pod my-pod
kubectl describe deployment my-app
kubectl describe node worker-1
kubectl describe service my-service
```

---

### Apply and Delete

```bash
kubectl apply -f manifest.yaml           # create or update from a file
kubectl apply -f ./directory/            # apply all YAML files in a folder

kubectl delete -f manifest.yaml         # delete what is defined in the file
kubectl delete pod my-pod
kubectl delete deployment my-app
kubectl delete all -l app=my-app        # delete all resources matching a label
```

---

### Logs

```bash
kubectl logs my-pod                      # current logs
kubectl logs my-pod -f                   # follow logs live (stream)
kubectl logs my-pod --previous           # logs from the last crashed container
kubectl logs my-pod -c my-container      # specific container inside a pod
```

---

### Exec — Shell into a Container

```bash
kubectl exec -it my-pod -- bash          # interactive shell
kubectl exec -it my-pod -- sh            # use sh if bash is not available
kubectl exec my-pod -- cat /etc/config   # run a single command without interactive shell
```

---

### Port Forward

Access a Pod or Service on your local machine without exposing it publicly.

```bash
kubectl port-forward pod/my-pod 8080:80      # local:8080 -> pod:80
kubectl port-forward svc/my-service 8080:80  # local:8080 -> service:80
```

---

### Scale and Edit

```bash
kubectl scale deployment my-app --replicas=5

kubectl edit deployment my-app           # opens the live resource in your editor
```

---

### Rollout

```bash
kubectl rollout status deployment/my-app     # watch rollout progress
kubectl rollout history deployment/my-app    # list revision history
kubectl rollout undo deployment/my-app       # roll back to previous revision
kubectl rollout undo deployment/my-app --to-revision=2   # roll back to specific revision
```

---

### Namespaces

```bash
kubectl get namespaces
kubectl create namespace my-ns
```

---

### Labels and Annotations

```bash
kubectl get pods -l app=my-app                          # filter by label
kubectl label pod my-pod env=production                 # add a label
kubectl label pod my-pod env-                           # remove a label (trailing dash)
kubectl annotate pod my-pod description="main api pod"  # add annotation
```

---

### Useful Flags

| Flag | What it does |
|---|---|
| `-n <namespace>` | Target a specific namespace |
| `-A` | All namespaces |
| `-o wide` | Extra columns (node, IP) |
| `-o yaml` | Full YAML output |
| `-o json` | Full JSON output |
| `-l <label>` | Filter by label selector |
| `-f` | Follow logs live |
| `--previous` | Logs from last crashed container |
| `--dry-run=client` | Preview what would happen without applying |
| `--force` | Force delete (skips graceful termination) |

---

### Dry Run — Preview Before Applying

```bash
kubectl apply -f manifest.yaml --dry-run=client     # see what would change
kubectl delete pod my-pod --dry-run=client          # confirm what would be deleted
```

## Quick Reference

```
Core Resources:
  Pod          -> smallest unit, runs containers
  Deployment   -> manages pods, rolling updates, replicas
  ReplicaSet   -> ensures N pods running (managed by Deployment)
  StatefulSet  -> ordered, stable pods for databases
  DaemonSet    -> one pod per node (monitoring, logging)
  Job          -> run once and complete
  CronJob      -> run on a schedule

Networking:
  Service      -> stable endpoint for pods
    ClusterIP    -> internal only (default)
    NodePort     -> external via node IP:port
    LoadBalancer -> cloud load balancer
    Headless     -> per-pod DNS (StatefulSets)
  Ingress      -> one entry point routes to many services

Config and Storage:
  ConfigMap    -> non-sensitive config as key-value
  Secret       -> sensitive data (base64-encoded)
  PV           -> a piece of storage provisioned in the cluster
  PVC          -> a request for storage by a Pod
  StorageClass -> dynamic PV provisioning

Scaling and Scheduling:
  HPA          -> scales number of pods (horizontal)
  VPA          -> scales pod resources (vertical)
  Taint        -> repels pods from a node
  Toleration   -> allows pod to go on a tainted node
  Node Affinity -> attracts pods to specific nodes

Security:
  Role         -> permissions in a namespace
  ClusterRole  -> cluster-wide permissions
  RoleBinding  -> assigns role to user/group/service account
  Namespace    -> isolation boundary for resources

Helm:
  helm install    -> deploy a chart
  helm upgrade    -> update a release
  helm rollback   -> go back to a previous version
  helm list       -> see all deployed releases

kubectl shortcuts:
  kubectl get pods -A              -> all namespaces
  kubectl logs -f pod              -> live logs
  kubectl exec -it pod -- bash     -> shell into pod
  kubectl port-forward svc/x 8080:80  -> access locally
  kubectl apply -f .               -> apply all files in directory
  kubectl rollout undo deployment  -> rollback
  kubectl auth can-i get pods      -> check your permissions
```

