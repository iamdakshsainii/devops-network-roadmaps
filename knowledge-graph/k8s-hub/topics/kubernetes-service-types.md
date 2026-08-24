```json
{
  "title": "Understanding Kubernetes Service Types — ClusterIP, NodePort, and LoadBalancer",
  "slug": "kubernetes-service-types",
  "cluster": "kubernetes",
  "description": "Master all Kubernetes Service types — ClusterIP for internal traffic, NodePort for node-level access, and LoadBalancer for production external exposure with real examples.",
  "icon": "🏷️",
  "primaryKeyword": "kubernetes service types"
}
```

## Understanding Kubernetes Service Types — ClusterIP, NodePort, and LoadBalancer

### Overview and What You Will Learn

In this guide you will learn all four Kubernetes Service types, when to use each one, and how to create them with real YAML examples. You will understand how traffic flows from the internet into your cluster, how internal pod-to-pod communication works, and how to debug Service connectivity problems using practical commands.

### Why This Matters in Production

Pods get new IP addresses every time they restart. A Service gives your application a stable, permanent address that never changes. Without understanding Service types, you will either expose internal services to the internet accidentally, or fail to expose the right services properly — both of which cause security issues or downtime at scale.

### Core Principles

```text
+------------------------------------------+
| Internet / External Traffic              |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| LoadBalancer Service                     | <- Cloud load balancer created
| External IP exposed to internet          |    Use for: public-facing apps
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| NodePort Service                         | <- Port opened on every node
| Accessible via node IP + port            |    Use for: testing, on-prem clusters
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| ClusterIP Service                        | <- Internal virtual IP only
| Only reachable inside the cluster        |    Use for: everything internal
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| ExternalName Service                     | <- DNS alias to external service
| Maps to an external DNS name            |    Use for: migrating external DBs
+------------------------------------------+
```

### Detailed Step-by-Step Practical Lab

#### Step 1: ClusterIP — Internal Communication Between Services

ClusterIP is the default Service type. It creates a stable virtual IP that only works inside the cluster. This is what every internal microservice should use to communicate with other services.

```yaml
# clusterip-service.yaml — internal payments API service
apiVersion: v1
kind: Service
metadata:
  name: payments-api
  namespace: production
spec:
  type: ClusterIP          # Default — can omit this line entirely
  selector:
    app: payments-api      # Routes to any pod with this label
  ports:
    - name: http
      port: 80             # Port that other services call
      targetPort: 8080     # Port the container actually listens on
```

```bash
# Apply and inspect
kubectl apply -f clusterip-service.yaml
kubectl get service payments-api -n production

# Output:
# NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
# payments-api   ClusterIP   10.96.45.200    <none>        80/TCP    5m

# Test internal connectivity from another pod
kubectl run test-pod --image=curlimages/curl -it --rm -n production -- \
  curl http://payments-api.production.svc.cluster.local/health
# Expected: {"status": "healthy"}

# See which pods the Service is routing to
kubectl get endpoints payments-api -n production
# Output shows the actual pod IPs behind the service
```

#### Step 2: NodePort — Testing and On-Premise Exposure

NodePort opens a specific port on every node in the cluster. Anyone who can reach a node IP can access the service. Use this for testing or on-premise clusters — avoid in cloud production environments where LoadBalancer is available.

```yaml
# nodeport-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: order-api-nodeport
  namespace: staging
spec:
  type: NodePort
  selector:
    app: order-api
  ports:
    - port: 80             # ClusterIP port (internal)
      targetPort: 8080     # Container port
      nodePort: 30080      # Port opened on every node (30000-32767 range)
                           # If omitted, Kubernetes picks a random port
```

```bash
# Get a node IP to test with
kubectl get nodes -o wide
# NAME              INTERNAL-IP
# mumbai-worker-1   10.0.1.20
# mumbai-worker-2   10.0.1.21

# Access via any node IP + nodePort
curl http://10.0.1.20:30080/health
curl http://10.0.1.21:30080/health
# Both work — kube-proxy routes to any healthy pod
```

> ⚠️ **Security:** Never use NodePort for sensitive production services. NodePort opens a port on every node in the cluster including control plane nodes. In a cloud environment, always use LoadBalancer or Ingress for external traffic so you have one controlled entry point.

#### Step 3: LoadBalancer — Production External Exposure

LoadBalancer creates an actual cloud load balancer (AWS ALB/NLB, GCP Load Balancer) and assigns a public IP automatically. This is the correct way to expose a service externally in cloud environments.

```yaml
# loadbalancer-service.yaml — external API gateway
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: production
  annotations:
    # AWS-specific annotations for NLB instead of classic load balancer
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: api-gateway
  ports:
    - name: http
      port: 80
      targetPort: 8080
    - name: https
      port: 443
      targetPort: 8443
```

```bash
# Apply and wait for the external IP to be assigned
kubectl apply -f loadbalancer-service.yaml
kubectl get service api-gateway -n production --watch

# Output after cloud LB is provisioned (takes 1-2 minutes):
# NAME          TYPE           CLUSTER-IP     EXTERNAL-IP         PORT(S)
# api-gateway   LoadBalancer   10.96.22.100   52.66.123.45        80:31204/TCP

# Test the external endpoint
curl http://52.66.123.45/health
```

> 💡 **Tip:** In production clusters with many services, each LoadBalancer Service creates a separate cloud load balancer — which gets expensive fast. At Swiggy or Razorpay scale with 50+ services, use one Ingress Controller with a single LoadBalancer instead of creating a LoadBalancer per service. This saves significant cloud costs.

#### Step 4: ExternalName — Connecting to External Services

ExternalName maps a Kubernetes Service name to an external DNS name. Pods inside the cluster use the Service name and DNS resolution handles the redirect transparently.

```yaml
# externalname-service.yaml — map internal name to external RDS database
apiVersion: v1
kind: Service
metadata:
  name: postgres-db
  namespace: production
spec:
  type: ExternalName
  externalName: mumbai-prod-db.c7xyz.ap-south-1.rds.amazonaws.com
  # Pods call postgres-db.production.svc.cluster.local
  # which resolves to the RDS endpoint automatically
```

### Production Best Practices & Common Pitfalls

* Always name your Service ports (e.g., `name: http`, `name: grpc`). Named ports allow Ingress controllers and monitoring tools to correctly identify the protocol and configure routing rules.
* Use `sessionAffinity: ClientIP` on a ClusterIP Service if your application stores session state in memory. Without it, consecutive requests from the same user may hit different pods — each with a different session state.

> 🔴 **Common Mistake:** Creating a Service with a `selector` that does not match any pod labels. The Service is created successfully but has zero endpoints — all traffic silently drops. Always verify with `kubectl get endpoints <service-name>` immediately after creating a Service. Empty endpoints means the label selector is wrong.

### Quick Reference & Troubleshooting Commands

| Command | Purpose |
|:---|:---|
| `kubectl get services -n <ns>` | List all Services and their types |
| `kubectl get endpoints <svc> -n <ns>` | See which pod IPs back a Service |
| `kubectl describe service <svc> -n <ns>` | Full Service details and events |
| `kubectl run test --image=curlimages/curl -it --rm -- curl http://<svc>` | Test Service connectivity |
| `kubectl get service <svc> -o jsonpath='{.spec.clusterIP}'` | Get ClusterIP of a Service |
