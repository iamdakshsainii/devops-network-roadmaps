```json
{
  "title": "Kubernetes Networking and Traffic Management",
  "slug": "kubernetes-networking",
  "cluster": "kubernetes",
  "icon": "💡",
  "description": "Master Kubernetes networking — Services, Ingress, DNS, CNI plugins, and Network Policies that control how traffic flows inside and into your cluster.",
  "primaryKeyword": "kubernetes networking"
}
```

## Kubernetes Networking and Traffic Management

Networking is the foundation of every Kubernetes cluster — and the most common source of production incidents. A wrong Service selector, a missing NetworkPolicy, or a misconfigured Ingress can silently break traffic for thousands of users. This pillar covers the networking primitives that engineers at Swiggy, Razorpay, and Hotstar use to route, secure, and debug traffic across their Kubernetes clusters.

### What This Pillar Covers
* Kubernetes Service types — ClusterIP, NodePort, LoadBalancer, and ExternalName
* Ingress controllers with NGINX for production HTTP and HTTPS routing
* CoreDNS and service discovery — how pod-to-service DNS resolution works
* Network Policies for pod-level traffic isolation between namespaces and teams
* CNI plugins — Calico, Cilium, and Flannel for pod networking
* Debugging networking failures with kubectl and CNI diagnostics

### Who This Is For
DevOps engineers, platform engineers, and backend developers who need to configure reliable service-to-service communication, expose applications to the internet, and diagnose networking failures in production Kubernetes clusters.
