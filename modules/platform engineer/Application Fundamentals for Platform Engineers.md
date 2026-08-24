---
title: "Application Fundamentals for Platform Engineers"
slug: "application-fundamentals-platform-engineers"
tags: "REST-API,HTTP,NGINX,DATABASES,MICROSERVICES,ENVIRONMENT-VARIABLES,HEALTH-CHECKS,THREE-TIER-ARCHITECTURE,DEVOPS"
description: "Understand what developers build and deploy - REST APIs, HTTP, Nginx, databases, environment variables, health checks, and microservices - from an infrastructure perspective, not a developer one."
primaryKeyword: "application fundamentals for DevOps platform engineers"
---

## Why Platform Engineers Need Application Knowledge

Most DevOps roadmaps go straight from Docker to Kubernetes. They skip something critical — what is actually running inside those containers?

When you manage the platform that hundreds of developers deploy onto, you will constantly deal with questions like:

* Why is Kubernetes killing this pod every 30 seconds?
* Why does the service return 502 when traffic spikes?
* Why does this app crash when we move it to a new environment?
* What does this health check endpoint actually check?

You cannot answer any of these without understanding how applications work — not as a developer, but as the infrastructure person responsible for running them reliably.

This module does not make you a software engineer. It makes you an **infrastructure consumer** — someone who understands applications well enough to operate, debug, and build platforms for them.

### What You Will Learn

* How the internet works at the HTTP level — requests, responses, status codes
* What a REST API is and how to interact with one using curl
* How Nginx sits in front of applications and why it exists
* What databases do and how applications connect to them
* Why environment variables exist and how Kubernetes manages them
* What health check endpoints are and why Kubernetes depends on them
* The difference between a monolith and microservices — and why it matters for your platform

---

## How the Internet Actually Works

Before APIs, Nginx, and databases — you need to understand the single concept that ties everything together: **the request-response cycle**.

Every interaction on the internet follows the same pattern. A client wants something. It sends a request. A server processes it. The server sends back a response.

```
You open Swiggy in your browser
            |
            v
Browser sends HTTP request to Swiggy's server
  GET https://swiggy.com/api/restaurants?city=bangalore
            |
            v
Swiggy's server looks up restaurants in their database
            |
            v
Server sends back HTTP response
  Status: 200 OK
  Body: [{"name": "Burger King", "rating": 4.2}, ...]
            |
            v
Browser displays the restaurant list
```

This happens thousands of times per second across millions of users. Your platform is what keeps all of this running.

### The Three Parts of Every Web Interaction

**The Client** — anything that makes requests. A browser, a mobile app, another microservice, a cron job, a CI/CD pipeline calling an API. The client does not care how the server works internally — it just sends a request and expects a response.

**The Server** — receives the request, processes it (reads from database, runs business logic, calls other services), and sends back a response. In modern architectures this is almost always a containerised application running on your Kubernetes cluster.

**The Protocol** — HTTP (HyperText Transfer Protocol) is the language both sides speak. It defines how requests and responses are structured, what status codes mean, and how data is transmitted.

---

## HTTP — The Language of the Web

HTTP is not just for websites. Every API call, every service-to-service communication, every webhook, every health check — all of it is HTTP.

As a Platform Engineer you will read HTTP logs, debug HTTP errors, and configure Nginx to handle HTTP traffic every single day.

### The Anatomy of an HTTP Request

Every HTTP request has four parts:

```
METHOD  /path  HTTP/1.1
Host: api.razorpay.com
Content-Type: application/json
Authorization: Bearer eyJhbGc...

{
  "amount": 50000,
  "currency": "INR"
}
```

* **Method** — what action the client wants to perform (GET, POST, PUT, PATCH, DELETE)
* **Path** — which resource the client wants to interact with (/api/payments, /users/123)
* **Headers** — metadata about the request (content type, authentication, caching)
* **Body** — data sent with the request (only for POST, PUT, PATCH — not GET or DELETE)

### HTTP Methods — What Each One Does

| Method | What It Does | Has Body? | Real Example |
|:---|:---|:---|:---|
| GET | Read/fetch a resource | No | Fetch user profile |
| POST | Create a new resource | Yes | Place a new order |
| PUT | Replace a resource completely | Yes | Update entire user profile |
| PATCH | Update part of a resource | Yes | Change only the email address |
| DELETE | Remove a resource | No | Delete a payment method |

> 💡 **Tip:** GET requests should never change data on the server. They are read-only by definition. If you see a GET request causing data changes, that is a bad API design.

**Idempotent** means you can call it multiple times and get the same result. GET, PUT, and DELETE are idempotent. POST is not — clicking "Place Order" three times creates three orders.

### HTTP Status Codes — The Most Important Thing to Know

Every response has a three-digit status code. This is how the server communicates what happened. As a Platform Engineer you will read these in Nginx logs, Kubernetes events, and monitoring dashboards constantly.

```
2xx — Success
  200 OK              Request succeeded, data returned
  201 Created         New resource was created (response to POST)
  204 No Content      Success but nothing to return (response to DELETE)

3xx — Redirection
  301 Moved Permanently   Resource has a new permanent URL
  302 Found               Temporary redirect
  304 Not Modified        Cached version is still valid

4xx — Client Error (the caller did something wrong)
  400 Bad Request         Malformed request, invalid parameters
  401 Unauthorized        Not authenticated — login required
  403 Forbidden           Authenticated but not allowed to do this
  404 Not Found           Resource does not exist
  429 Too Many Requests   Rate limit exceeded

5xx — Server Error (the server/platform did something wrong)
  500 Internal Server Error   Unhandled exception in application code
  502 Bad Gateway             Nginx could not reach the application
  503 Service Unavailable     Application is down or overloaded
  504 Gateway Timeout         Application took too long to respond
```

> 📌 **Remember:** When you see 502 or 504 in Nginx logs, the problem is almost never Nginx itself. The application behind Nginx is either crashed (502) or too slow (504). Your first debugging step is always to check the application pod logs, not the Nginx configuration.

> 🔴 **Common Mistake:** Confusing 401 and 403. A 401 means "I don't know who you are — please authenticate." A 403 means "I know who you are but you're not allowed here." If an API returns 403 in staging but 200 in production, the issue is RBAC or permission configuration — not authentication.

### HTTP Headers — The Metadata You Ignore Until Something Breaks

Headers carry context that both client and server need.

```bash
## Common request headers
Content-Type: application/json         ## tells server what format the body is in
Authorization: Bearer eyJhbGc...       ## authentication token
Accept: application/json               ## tells server what format you want back
X-Request-ID: abc-123-def              ## unique ID for tracing this request

## Common response headers
Content-Type: application/json         ## format of the response body
Cache-Control: max-age=3600            ## how long clients can cache this response
X-RateLimit-Remaining: 47             ## API rate limit tracking
Location: /api/orders/12345           ## URL of newly created resource (after 201)
```

As a Platform Engineer you will configure Nginx to add, remove, and forward headers. The most important one to understand is `X-Real-IP` — when Nginx sits in front of your app, the app sees Nginx's IP, not the user's. You must configure Nginx to pass the real client IP in the `X-Real-IP` header so your application can do things like rate limiting and audit logging correctly.

---

## REST APIs — What Developers Actually Build

REST (Representational State Transfer) is an architectural style for designing APIs. It is not a protocol or a tool — it is a set of conventions that, when followed, make APIs predictable and easy to use.

Every major platform in India — Razorpay, Swiggy, Zerodha, PhonePe — exposes REST APIs. Your Kubernetes platform exposes one too. The Kubernetes API server is itself a REST API.

### The Core Idea — Resources and Actions

In REST, everything is a **resource** — a user, an order, a payment, a pod. Each resource has a URL (called an endpoint). You interact with resources using HTTP methods.

```
Resource: Users
  GET    /api/v1/users           → list all users
  POST   /api/v1/users           → create a new user
  GET    /api/v1/users/123       → get user with ID 123
  PUT    /api/v1/users/123       → replace user 123 completely
  PATCH  /api/v1/users/123       → update part of user 123
  DELETE /api/v1/users/123       → delete user 123

Resource: Orders
  GET    /api/v1/orders          → list all orders
  POST   /api/v1/orders          → create a new order
  GET    /api/v1/orders/456      → get order 456

Resource: Kubernetes Pods (yes, Kubernetes is a REST API!)
  GET    /api/v1/namespaces/production/pods          → list pods
  GET    /api/v1/namespaces/production/pods/my-pod   → get specific pod
  DELETE /api/v1/namespaces/production/pods/my-pod   → delete pod
```

Notice the pattern: the URL identifies WHAT you want, the HTTP method identifies WHAT TO DO with it.

### REST is Stateless

The most important REST principle for Platform Engineers to understand is **statelessness**.

Every request must contain all the information the server needs to process it. The server does not remember previous requests. There is no session state stored on the server between calls.

This is why REST APIs scale so well. Any of your 10 application pods can handle any request from any user. You can add or remove pods freely. Load balancers can route requests to any pod. Nothing breaks because no server is storing session state.

```
Stateful (bad for scaling):
  Request 1: "Login" → server stores session in memory: user=rahul
  Request 2: "Get my orders" → must go to SAME server (it knows user=rahul)
  Pod crashes → user loses session → angry user

Stateless (REST):
  Request 1: "Login" → server returns a JWT token to the client
  Request 2: "Get my orders" + JWT token → any pod can verify the token
  Pod crashes → request retried to another pod → no data lost
```

### JSON — How APIs Exchange Data

JSON (JavaScript Object Notation) is the standard format for REST API data. It is human-readable text that represents structured data.

```json
{
  "order_id": "ORD-2024-001",
  "user": {
    "id": 12345,
    "name": "Rahul Sharma",
    "email": "rahul@example.com"
  },
  "items": [
    {
      "name": "Butter Chicken",
      "quantity": 2,
      "price": 350
    }
  ],
  "total": 700,
  "status": "delivered",
  "delivered_at": "2024-01-15T14:30:00Z"
}
```

JSON supports: strings (`"text"`), numbers (`700`), booleans (`true`/`false`), null, arrays (`[...]`), and objects (`{...}`). That is the entire data model.

### Using curl to Call APIs — Your Most Important Debugging Tool

`curl` is a command-line tool for making HTTP requests. Every Platform Engineer uses it constantly — to test endpoints, debug issues, verify deployments, and check health.

```bash
## GET request — fetch data
curl https://api.example.com/v1/users/123

## GET with headers — authenticate
curl -H "Authorization: Bearer your-token-here" \
     https://api.example.com/v1/users/123

## POST request — create data (send JSON body)
curl -X POST \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer your-token-here" \
     -d '{"name": "Priya", "email": "priya@example.com"}' \
     https://api.example.com/v1/users

## See response headers (very useful for debugging)
curl -i https://api.example.com/v1/users/123

## See full request and response details
curl -v https://api.example.com/v1/users/123

## Test a Kubernetes pod's health check directly
kubectl exec -n production deploy/payment-service -- \
  curl -s localhost:8080/health

## Test if a service is reachable from inside the cluster
kubectl run debug --image=curlimages/curl --rm -it -- \
  curl http://payment-service.production.svc.cluster.local/health
```

> 💡 **Tip:** `curl -v` is your best friend when debugging API issues. It shows you the full request including all headers, and the full response including status code and headers. Most "it's not working" problems become obvious when you can see the actual HTTP conversation.

### API Versioning — Why /v1/ Matters

You will see `/v1/`, `/v2/` in every production API URL. This is versioning — it lets the API evolve without breaking existing clients.

```
https://api.razorpay.com/v1/payments   ← original API
https://api.razorpay.com/v2/payments   ← new version with different response format
```

Both exist simultaneously. Old clients use v1. New clients use v2. Nobody breaks. When you are writing Kubernetes ingress rules or configuring reverse proxies, you need to preserve these version paths correctly — routing `/v1/` to the old service and `/v2/` to the new one.

---

## Nginx — The Gatekeeper in Front of Every Application

Nginx is one of the most important tools in a Platform Engineer's stack. It sits between the internet and your applications, handling traffic before it ever reaches your application code.

Understanding Nginx is not about memorising configuration syntax. It is about understanding why it exists and what problem it solves.

### The Problem Nginx Solves

Without a reverse proxy, clients talk directly to your application:

```
Client → Application (port 3000)
```

This is a problem because:

* The application must handle SSL/TLS termination (expensive, complex)
* One application instance must handle all traffic alone
* The application's internal port and internal structure is exposed to the internet
* No central place to add authentication, rate limiting, or logging
* Each application must serve static files itself (inefficient)

With Nginx as a reverse proxy:

```
Client → Nginx (port 443, handles SSL) → Application (port 3000, plain HTTP)
```

Nginx handles everything at the edge. Your application just handles business logic.

### How Nginx Works as a Reverse Proxy

```
+----------+     HTTPS      +----------+     HTTP       +-------------+
|  Client  | ------------> |  Nginx   | ------------> | Application |
| Browser  |  port 443     |          |  port 3000    |  (Node.js,  |
| Mobile   |               | Terminates|               |  Python,    |
| curl     |               | TLS here  |               |  Go, etc.)  |
+----------+               +----------+               +-------------+
                                 |
                           Forwards request
                           with added headers:
                           X-Real-IP: client's IP
                           X-Forwarded-Proto: https
```

The client never communicates directly with the application. From the client's perspective, Nginx IS the application. This is called a **reverse proxy** — it proxies requests on behalf of the server, not the client.

### Basic Nginx Configuration

Nginx configuration has a clear hierarchy: `http` → `server` → `location`.

```nginx
## /etc/nginx/conf.d/myapp.conf

server {
    listen 80;
    server_name api.swiggy.com;

    ## Forward all requests to the application running on port 3000
    location / {
        proxy_pass http://localhost:3000;

        ## Pass real client IP to the application
        proxy_set_header X-Real-IP $remote_addr;

        ## Tell application the original protocol (https not http)
        proxy_set_header X-Forwarded-Proto $scheme;

        ## Pass original host header
        proxy_set_header Host $host;
    }
}
```

That is the minimum configuration for a working reverse proxy. The `proxy_pass` directive tells Nginx where to forward the request. The `proxy_set_header` directives add context headers the application needs.

### Routing Different Paths to Different Services

In a microservices architecture, one Nginx instance routes different URL paths to different backend services. This is one of Nginx's most common patterns in production.

```nginx
server {
    listen 80;
    server_name api.zomato.com;

    ## User service handles /users/ requests
    location /users/ {
        proxy_pass http://user-service:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    ## Order service handles /orders/ requests
    location /orders/ {
        proxy_pass http://order-service:8002;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    ## Restaurant service handles /restaurants/ requests
    location /restaurants/ {
        proxy_pass http://restaurant-service:8003;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    ## Serve static files (images, CSS, JS) directly from disk
    ## Never let application code serve static files
    location /static/ {
        root /var/www/zomato;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

From the client's perspective, there is one API at api.zomato.com. They have no idea it is backed by three separate services. Nginx handles all the routing transparently.

### Load Balancing — Distributing Traffic Across Multiple Pods

When you have multiple instances of an application (which you always should in production), Nginx distributes requests across them. This is load balancing.

```nginx
## Define a group of backend servers (called an upstream)
upstream payment_service {
    ## Round-robin by default — each request goes to the next server
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
    server 10.0.1.12:8080;
}

server {
    listen 80;

    location / {
        ## Nginx picks one of the three servers for each request
        proxy_pass http://payment_service;
    }
}
```

Nginx load balancing methods:
* **Round Robin** — request 1 goes to server 1, request 2 to server 2, request 3 to server 3, request 4 to server 1 again. Default.
* **Least Connections** — sends each request to the server with fewest active connections. Better for long-running requests.
* **IP Hash** — same client always goes to the same server. Useful when the application is stateful (though you should avoid stateful applications).

> 📌 **Remember:** In Kubernetes you rarely configure Nginx load balancing manually. Kubernetes Services handle load balancing across pods automatically. But understanding how it works under the hood helps you debug issues when traffic is not distributing evenly.

### SSL Termination — Why Applications Run on Plain HTTP

You will notice that in every Nginx configuration, the application runs on plain HTTP (no SSL) even though users access it over HTTPS. This is called **SSL termination** — Nginx handles the expensive SSL handshake and decryption, then forwards plain HTTP to the application.

```
Client ----[HTTPS, encrypted]----> Nginx ----[HTTP, plain]----> Application
              TLS handled here          No TLS needed here
```

Benefits of SSL termination at Nginx:
* Application code does not need SSL libraries or certificates
* SSL is computationally expensive — offloading it to Nginx frees application CPU
* Certificate rotation happens at Nginx without touching application code
* All SSL configuration in one place

In Kubernetes, this is usually handled by the Ingress controller — another Nginx (or similar) that handles SSL at the cluster edge.

### Nginx in Kubernetes — The Ingress Controller

In Kubernetes, the standard Nginx setup is an **Ingress controller** — a cluster-wide Nginx that handles all incoming traffic for all services.

```yaml
## Kubernetes Ingress resource — tells the Nginx Ingress controller what to route
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
spec:
  rules:
  - host: api.hotstar.com
    http:
      paths:
      - path: /v1/content
        pathType: Prefix
        backend:
          service:
            name: content-service
            port:
              number: 8080
      - path: /v1/users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 8080
```

You write Ingress resources. The Nginx Ingress controller reads them and automatically updates its configuration. No manual Nginx config editing required.

---

## Databases — Where Applications Store Their Data

Every application stores data somewhere. Understanding how databases work from an operations perspective helps you debug connection issues, understand resource usage, and make the right infrastructure decisions.

### Two Families of Databases

**Relational Databases (SQL)** — store data in structured tables with rows and columns. Data has a defined schema. Related data is linked through foreign keys. Strong consistency guarantees. Examples: PostgreSQL, MySQL, Amazon RDS.

```
users table:
  id    | name          | email                | created_at
  ------|---------------|----------------------|------------------
  1     | Rahul Sharma  | rahul@example.com    | 2024-01-15
  2     | Priya Patel   | priya@example.com    | 2024-01-16

orders table:
  id    | user_id | amount | status    | created_at
  ------|---------|--------|-----------|------------------
  101   | 1       | 350    | delivered | 2024-01-15
  102   | 2       | 700    | pending   | 2024-01-16
```

**Non-Relational Databases (NoSQL)** — store data in flexible formats (documents, key-value pairs, graphs). No fixed schema. Horizontally scalable. Eventual consistency. Examples: MongoDB (documents), Redis (key-value), Cassandra (wide-column).

```
MongoDB document (looks like JSON):
{
  "_id": "ORD-101",
  "user": { "id": 1, "name": "Rahul Sharma" },
  "items": [{"name": "Butter Chicken", "qty": 2, "price": 350}],
  "total": 700,
  "status": "delivered"
}
```

### When to Use Which

| Situation | Use SQL | Use NoSQL |
|:---|:---|:---|
| Financial transactions, payments | ✅ | ❌ |
| User profiles, structured data | ✅ | ✅ |
| High-speed caching | ❌ | ✅ Redis |
| Product catalogues, flexible schemas | ✅ | ✅ |
| Real-time analytics, logs | ❌ | ✅ |
| Complex queries across related data | ✅ | ❌ |

### Connection Pooling — The Most Important Database Concept for DevOps

Opening a database connection is expensive. It involves network negotiation, authentication, and resource allocation on the database server. If your application opens a new connection for every request and closes it when done, at 1000 requests per second you are opening and closing 1000 connections per second. The database collapses.

**Connection pooling** solves this by maintaining a pool of open connections that requests share.

```
Without connection pooling:
  Request 1 arrives → open connection → query → close connection (100ms overhead)
  Request 2 arrives → open connection → query → close connection (100ms overhead)
  1000 requests/sec → 1000 connection open/close per second → database dies

With connection pooling:
  Application starts → opens 20 connections, keeps them open in a pool
  Request 1 arrives → borrows connection from pool → query → returns to pool (1ms overhead)
  Request 2 arrives → borrows connection from pool → query → returns to pool
  1000 requests/sec → 20 connections handle everything → database happy
```

When you see errors like `connection pool exhausted` or `too many connections` in your application logs — this is the problem. Either the pool is too small, connections are being leaked (not returned after use), or a slow query is holding connections longer than expected.

### How Applications Connect to Databases

Applications never hardcode database credentials. They read them from environment variables at runtime (more on this in the next section). A typical database connection looks like:

```python
## Python application connecting to PostgreSQL
import psycopg2
import os

## Read all connection details from environment variables
conn = psycopg2.connect(
    host=os.environ["DB_HOST"],         ## database server hostname
    port=os.environ["DB_PORT"],         ## port (PostgreSQL default: 5432)
    database=os.environ["DB_NAME"],     ## which database to use
    user=os.environ["DB_USER"],         ## database username
    password=os.environ["DB_PASSWORD"]  ## database password
)
```

The application does not know or care whether it is running in development, staging, or production. The environment variables tell it where to connect. This is how the same container image runs in all environments.

### Redis — The Cache That Every Production App Uses

Redis is an in-memory key-value store. It is not a replacement for your main database — it is a cache that sits in front of it.

```
Without Redis:
  User requests restaurant list
  → Application queries PostgreSQL (100ms)
  → Returns results
  1000 users make same request → 1000 database queries per second → database under pressure

With Redis:
  User 1 requests restaurant list
  → Check Redis cache: not found (cache miss)
  → Query PostgreSQL (100ms)
  → Store result in Redis with 5-minute expiry
  → Return results

  Users 2-1000 request same list within 5 minutes
  → Check Redis cache: found (cache hit)
  → Return cached results (1ms — 100x faster)
  → Database gets 1 query instead of 1000
```

Common Redis use cases in production:

* **Session storage** — store authenticated user sessions (stateless apps need this)
* **Query caching** — cache expensive database query results
* **Rate limiting** — track API request counts per user per minute
* **Job queues** — queue background jobs (send emails, process images)
* **Real-time leaderboards** — sorted sets for rankings and scores

> ⚠️ **Security:** Redis by default has no authentication and no encryption. In production, always configure Redis with a password (`requirepass`), bind it to private network interfaces only (never expose Redis to the public internet), and use TLS for connections. A misconfigured Redis accessible from the internet is one of the most common sources of data breaches.

---

## Environment Variables and Configuration

This is one of the most important concepts for Platform Engineers. You will configure this in every deployment, every Kubernetes manifest, every CI/CD pipeline.

### The Problem With Hardcoded Configuration

Imagine a developer hardcodes the database password directly in the application code:

```python
## BAD — never do this
conn = psycopg2.connect(
    host="prod-db.internal",
    password="supersecret123"
)
```

Now the code is committed to Git. The password is in version history forever. Anyone who clones the repo has production credentials. Every environment (dev, staging, prod) needs different code. A credential rotation means a code change and a new deployment. This is how breaches happen.

### The Twelve-Factor App Solution — Store Config in Environment

Environment variables solve all of these problems. They are key-value pairs available to any process in its environment, set by whatever is running the process (operating system, Docker, Kubernetes).

```bash
## The application reads from environment variables
DB_HOST=prod-db.internal
DB_PORT=5432
DB_NAME=razorpay_prod
DB_USER=app_user
DB_PASSWORD=supersecret123
API_KEY=rzp_live_abc123
LOG_LEVEL=INFO
FEATURE_FLAG_NEW_UI=true
```

The same code, the same Docker image, runs in every environment. Only the environment variables change:

```
Development:  DB_HOST=localhost,          DB_NAME=myapp_dev
Staging:      DB_HOST=staging-db.internal, DB_NAME=myapp_staging
Production:   DB_HOST=prod-db.internal,    DB_NAME=myapp_prod
```

### How Kubernetes Manages Environment Variables

Kubernetes has three ways to inject configuration into pods:

**1. Direct environment variables in the pod spec (for non-sensitive config):**

```yaml
spec:
  containers:
  - name: payment-service
    env:
    - name: LOG_LEVEL
      value: "INFO"
    - name: PORT
      value: "8080"
    - name: FEATURE_FLAG_NEW_CHECKOUT
      value: "true"
```

**2. ConfigMaps (for non-sensitive configuration that changes between environments):**

```yaml
## Create a ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment-config
  namespace: production
data:
  LOG_LEVEL: "INFO"
  REDIS_HOST: "redis.production.svc.cluster.local"
  MAX_RETRY_ATTEMPTS: "3"

## Use it in a pod
spec:
  containers:
  - name: payment-service
    envFrom:
    - configMapRef:
        name: payment-config
```

**3. Secrets (for sensitive values — passwords, API keys, tokens):**

```yaml
## Create a Secret (values are base64 encoded, NOT encrypted by default)
apiVersion: v1
kind: Secret
metadata:
  name: payment-secrets
  namespace: production
type: Opaque
data:
  DB_PASSWORD: c3VwZXJzZWNyZXQxMjM=   ## base64 encoded value
  API_KEY: cnpwX2xpdmVfYWJjMTIz         ## base64 encoded value

## Use it in a pod
spec:
  containers:
  - name: payment-service
    envFrom:
    - secretRef:
        name: payment-secrets
```

> ⚠️ **Security:** Kubernetes Secrets are only base64 encoded, not encrypted. Anyone with `kubectl get secret` access can read them. In production, always encrypt Secrets at rest using AWS KMS or use External Secrets Operator to pull secrets from Vault or AWS Secrets Manager. The Secret object is a reference to a secret, not the secure storage itself.

### What Applications Do With Configuration

A well-written application reads configuration at startup and uses environment variable values throughout its runtime. The 12-Factor App methodology (the industry standard for cloud-native applications) states: **store config in environment, separate from code**.

```python
## Good application startup — reads all config, fails fast if required config missing
import os

class Config:
    DB_HOST = os.environ.get("DB_HOST")
    DB_PORT = int(os.environ.get("DB_PORT", "5432"))
    DB_PASSWORD = os.environ.get("DB_PASSWORD")
    LOG_LEVEL = os.environ.get("LOG_LEVEL", "INFO")

    ## Validate required config at startup
    @classmethod
    def validate(cls):
        if not cls.DB_HOST:
            raise ValueError("DB_HOST environment variable is required")
        if not cls.DB_PASSWORD:
            raise ValueError("DB_PASSWORD environment variable is required")

config = Config()
config.validate()   ## if this fails, the app crashes immediately with a clear message
```

Applications that **fail fast** on missing configuration are much easier to operate. Instead of crashing mysteriously 5 minutes into operation, they crash immediately on startup with a clear error message telling you exactly what is missing. You will see this as a CrashLoopBackOff in Kubernetes — check `kubectl logs` to see what configuration the pod says is missing.

---

## Health Checks — Why Kubernetes Needs Them

Health checks are one of the most important concepts for Platform Engineers to understand deeply. They are how Kubernetes decides whether a pod is ready to serve traffic and whether it is still alive.

Without health checks, Kubernetes sends traffic to pods that are not ready, and keeps running pods that are silently broken.

### The Three Types of Kubernetes Probes

**Liveness Probe** — "Is this pod still alive?" If it fails, Kubernetes kills and restarts the pod.

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  initialDelaySeconds: 30   ## wait 30s before first check (let app start)
  periodSeconds: 10          ## check every 10 seconds
  failureThreshold: 3        ## restart after 3 consecutive failures
```

**Readiness Probe** — "Is this pod ready to receive traffic?" If it fails, Kubernetes removes the pod from the Service's load balancer. Traffic stops going to it, but the pod is not killed.

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 2
```

**Startup Probe** — "Has the application started?" Used for slow-starting applications. Kubernetes waits for this to succeed before starting liveness checks.

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 8080
  failureThreshold: 30
  periodSeconds: 10    ## gives the app up to 300 seconds to start
```

### What a Good Health Check Endpoint Looks Like

A health check endpoint is a simple HTTP endpoint the application exposes. Kubernetes calls it periodically.

```python
## Python Flask health check endpoints
from flask import Flask, jsonify
import psycopg2
import redis

app = Flask(__name__)

@app.route('/health/live')
def liveness():
    ## Liveness: just check the process is running and not deadlocked
    ## Do NOT check dependencies here — if the database is down,
    ## restarting the pod won't fix it, it will just restart forever
    return jsonify({"status": "alive"}), 200

@app.route('/health/ready')
def readiness():
    ## Readiness: check all dependencies the pod needs to serve traffic
    checks = {}

    ## Check database connection
    try:
        conn = get_db_connection()
        conn.execute("SELECT 1")
        checks["database"] = "ok"
    except Exception as e:
        checks["database"] = f"error: {str(e)}"

    ## Check Redis connection
    try:
        redis_client.ping()
        checks["cache"] = "ok"
    except Exception as e:
        checks["cache"] = f"error: {str(e)}"

    ## Return 200 only if ALL checks pass
    all_healthy = all(v == "ok" for v in checks.values())
    status_code = 200 if all_healthy else 503

    return jsonify({
        "status": "ready" if all_healthy else "not_ready",
        "checks": checks
    }), status_code
```

### The Difference Between Liveness and Readiness — Why It Matters

This distinction trips up many engineers.

```
Scenario: The database goes down

Without health checks:
  Kubernetes keeps sending traffic to pods
  Every request fails with a database error
  Users see 500 errors
  Kubernetes never notices anything is wrong

With only Liveness:
  Kubernetes checks /health/live — the pod is alive (process is running)
  Kubernetes keeps sending traffic to pods
  Every request fails
  Pod never gets killed because it's "alive"
  Same result as no health checks

With Readiness:
  Pod calls /health/ready — database check fails — returns 503
  Kubernetes sees readiness probe failing
  Kubernetes removes this pod from the Service load balancer
  No traffic sent to this pod
  When database recovers, /health/ready returns 200
  Kubernetes adds pod back to load balancer
  Traffic resumes automatically
```

> 🔴 **Common Mistake:** Putting dependency checks in the Liveness probe instead of the Readiness probe. If your database goes down and you have a Liveness probe that checks the database, Kubernetes will restart every pod repeatedly — a restart does not fix a database outage. Now you have a broken database AND pods restarting in a loop. Use Readiness for dependency checks, Liveness only for checking if the process itself is functional.

---

## Monolith vs Microservices — What It Means for Your Platform

You will hear these terms constantly. Understanding the architectural difference helps you make the right platform decisions.

### The Monolith

A monolith is a single application that contains all the business logic — user management, product catalogue, payment processing, notifications, everything — compiled and deployed as one unit.

```
Swiggy Monolith (hypothetical):
+------------------------------------------+
|              swiggy-app                  |
|  +-----------+  +----------+  +-------+  |
|  | User Code |  | Order    |  | Menu  |  |
|  |           |  | Code     |  | Code  |  |
|  +-----------+  +----------+  +-------+  |
|  +------------------------------------+  |
|  |         Payment Code               |  |
|  +------------------------------------+  |
|  +------------------------------------+  |
|  |     Notification Code              |  |
|  +------------------------------------+  |
+------------------------------------------+
              One process
              One deployment
              One database
```

**Advantages of a monolith:**
* Simple to develop initially
* Simple to deploy (one thing to deploy)
* Simple to test (everything is in one place)
* No network calls between components

**Problems as it grows:**
* Deploy the notification code, risk breaking payments
* One memory leak in user code crashes the entire application
* Cannot scale individual components (to handle more payments, must scale everything)
* One team's change requires coordination with all other teams

### Microservices

Microservices split the monolith into independent services, each handling one business domain, deployed separately, communicating over HTTP.

```
Swiggy Microservices:
  +-------------+    +-------------+    +-------------+
  | user-service|    |order-service|    | menu-service|
  |  port 8001  |    |  port 8002  |    |  port 8003  |
  | own DB      |    | own DB      |    | own DB      |
  +-------------+    +-------------+    +-------------+
         |                  |                  |
         +------------------+------------------+
                            |
                      API Gateway / Nginx
                            |
                          Client
```

**Advantages for Platform Engineers:**

* Deploy payment-service without touching user-service
* Scale restaurant-service to 50 pods during peak dinner hours without scaling everything
* One service crashing does not take down the whole platform
* Different services can use different languages and databases

**Challenges for Platform Engineers:**

* Many more services to manage, monitor, and deploy
* Network calls between services can fail, time out, or be slow
* Distributed tracing needed to debug issues across services
* Service discovery — how does service A find service B's address?

### Service Discovery — How Microservices Find Each Other

In Kubernetes, service discovery is built in through DNS. Every Service gets a DNS name automatically:

```
service-name.namespace.svc.cluster.local

Examples:
  payment-service.production.svc.cluster.local
  redis.production.svc.cluster.local
  postgres.production.svc.cluster.local
```

An application just sets its environment variable to the service DNS name:

```
PAYMENT_SERVICE_URL=http://payment-service.production.svc.cluster.local:8080
```

It does not need to know which pod or which IP is handling requests. Kubernetes handles routing to healthy pods automatically.

### Three-Tier Architecture — The Standard Pattern

Most web applications follow a three-tier architecture. Understanding this pattern helps you design the right Kubernetes, networking, and database setup.

```
Tier 1: Frontend (Presentation)
  React, Vue, Angular apps
  Served as static files from Nginx or CDN
  Runs in user's browser
  Communicates with backend via REST API

Tier 2: Backend (Application)  ← this is what runs on your Kubernetes cluster
  Node.js, Python, Java, Go services
  Handles business logic
  Validates requests
  Coordinates between services
  Reads/writes to database

Tier 3: Database (Data)
  PostgreSQL, MySQL, MongoDB
  Stores persistent data
  Lives in managed service (RDS, Cloud SQL) or StatefulSet in Kubernetes

Real Swiggy request flow:
  React app in browser
    → POST /api/orders (Nginx Ingress)
    → order-service pod
    → validates order
    → calls payment-service
    → saves to PostgreSQL
    → publishes event to Kafka
    → notification-service consumes event
    → sends push notification
    → returns 201 Created
```

---

## How It All Fits Together — A Complete Request Journey

Let us trace a single request from a Swiggy user placing an order through every concept you have learned in this module.

```
User taps "Place Order" in Swiggy app
            |
            | HTTPS POST /api/v1/orders
            | Headers: Authorization: Bearer jwt-token
            | Body: {"restaurant_id": 123, "items": [...], "address_id": 456}
            v
AWS Load Balancer (public entry point)
            |
            v
Nginx Ingress Controller (Kubernetes)
  - Terminates TLS
  - Routes /api/v1/orders to order-service
  - Adds X-Real-IP header
            |
            v
order-service pod (Python Flask, port 8080)
  - Kubernetes checked /health/ready → passed → pod is in load balancer rotation
  - Reads JWT from Authorization header
  - Makes HTTP call to auth-service to verify JWT
  - Reads DB_HOST, DB_PASSWORD from environment variables (injected by Kubernetes)
  - Checks Redis cache: has this user exceeded order rate limit?
  - Connects to PostgreSQL via connection pool (max 20 connections)
  - Inserts order record into orders table
  - Makes HTTP call to payment-service to process payment
  - Returns 201 Created with order details
            |
            | HTTP 201 Created
            | Body: {"order_id": "ORD-789", "status": "confirmed", "eta": "35 mins"}
            v
Nginx Ingress (adds security headers, logs request)
            |
            v
AWS Load Balancer
            |
            v
Swiggy app displays "Order Confirmed!"
```

Every single component in that journey — Nginx, environment variables, health checks, connection pooling, REST API calls, status codes — you now understand why it exists and what it does.

---

## Quick Reference

### HTTP Methods

| Method | Use Case | Body | Idempotent |
|:---|:---|:---|:---|
| GET | Fetch data | No | Yes |
| POST | Create new resource | Yes | No |
| PUT | Replace resource | Yes | Yes |
| PATCH | Update part of resource | Yes | No |
| DELETE | Remove resource | No | Yes |

### HTTP Status Codes

```bash
200 OK                 → success
201 Created            → resource created (POST)
204 No Content         → success, no body (DELETE)
400 Bad Request        → client sent invalid data
401 Unauthorized       → not authenticated
403 Forbidden          → authenticated but not allowed
404 Not Found          → resource does not exist
429 Too Many Requests  → rate limit exceeded
500 Internal Server Error → bug in application code
502 Bad Gateway        → Nginx cannot reach application
503 Service Unavailable → application down or overloaded
504 Gateway Timeout    → application too slow to respond
```

### Essential curl Commands

```bash
## GET request
curl https://api.example.com/v1/users/123

## POST with JSON body
curl -X POST \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer TOKEN" \
     -d '{"name": "Rahul"}' \
     https://api.example.com/v1/users

## See response headers
curl -i https://api.example.com/health

## See full request and response details
curl -v https://api.example.com/v1/orders

## Test health check from inside a pod
kubectl exec -n production deploy/my-app -- curl -s localhost:8080/health
```

### Minimal Nginx Reverse Proxy

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Kubernetes Health Check Template

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 2
```

### ConfigMap and Secret Pattern

```yaml
## Non-sensitive config → ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "INFO"
  REDIS_HOST: "redis.production.svc.cluster.local"

## Sensitive config → Secret (+ External Secrets Operator in production)
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
data:
  DB_PASSWORD: <base64-encoded-value>
```

---

## Common Production Mistakes

These are the mistakes that appear in real postmortems at companies like Razorpay, Swiggy, and Zerodha. Learning them now saves you from discovering them at 2am.

❌ **Liveness and readiness probe doing the same thing**
💥 Database goes down. Liveness probe checks the database. Fails. Kubernetes restarts every pod. Pods restart, database still down, pods restart again. Infinite restart loop. Now you have a database outage AND a pod crash loop simultaneously.
✅ Liveness checks only if the process is alive. Readiness checks dependencies. Never put database checks in liveness.

---

❌ **Hardcoded credentials committed to Git**
💥 A developer puts `DB_PASSWORD=prod123` directly in application code or a config file. It gets committed. Even after deletion, it exists forever in Git history. Bots scan public repos and find it within seconds. Credentials rotated? The attacker already has them.
✅ All secrets in environment variables. In Kubernetes use Secrets with External Secrets Operator pulling from Vault or AWS Secrets Manager. Run Gitleaks as a pre-commit hook to block accidental commits.

---

❌ **Redis exposed on a public IP with no authentication**
💥 A developer binds Redis to `0.0.0.0` instead of `127.0.0.1` or the private network interface. No password set because it "only lives inside the cluster." A misconfigured security group or NodePort accidentally exposes it. Attackers find open Redis instances within hours using automated scanners. Full database access, no authentication required.
✅ Redis must bind to private interfaces only. Always set `requirepass` in production. Never use NodePort for internal services. Use Kubernetes Services with ClusterIP.

---

❌ **Application serving static files directly**
💥 Your Node.js or Python application is serving CSS, JavaScript, and image files itself. Each static file request consumes an application thread. Under moderate traffic, all threads are busy serving images instead of handling API requests. API response times spike. Pod memory grows. Service degrades.
✅ Nginx serves static files. Application only handles API requests. Use a CDN for assets in production. Nginx is ten times more efficient at serving static files than any application server.

---

❌ **No connection pool — new database connection per request**
💥 Each API request opens a new database connection and closes it when done. At 500 requests per second, the application opens and closes 500 connections per second. PostgreSQL has a default max of 100 connections. New requests start failing with `too many connections`. Application crashes. Database is unaffected — the problem is the application's connection handling.
✅ Use a connection pool with a sensible size (10-20 connections handles most workloads). In Python use SQLAlchemy's pool, in Node.js use `pg-pool`, in Go use `database/sql` with `SetMaxOpenConns`.

---

❌ **Not failing fast on missing environment variables**
💥 Application starts successfully even though `DB_HOST` is not set. It reads `None` or `undefined` silently. First database query fails. Application logs a cryptic error. Kubernetes thinks the pod is healthy because it started. Readiness probe passes because `/health/ready` does not check the database connection at startup. The pod serves traffic, every request fails with a 500.
✅ Validate all required environment variables at startup before the application starts accepting traffic. If required config is missing, crash immediately with a clear error message. A pod that fails to start is easier to debug than a pod that starts and silently fails every request.

---

❌ **Using the wrong HTTP status code**
💥 An API returns `200 OK` with a JSON body like `{"error": "user not found"}`. Client code checks the status code, sees 200, assumes success, and tries to use the response data. Breaks silently. Monitoring does not alert because there are no 4xx or 5xx errors. The bug hides for days.
✅ Use status codes correctly. User not found → 404. Invalid input → 400. Not authenticated → 401. Server error → 500. Monitoring watches status codes. Correct codes make problems visible automatically.

---

❌ **Calling other services without timeouts**
💥 Service A calls Service B. Service B becomes slow due to a database issue — not down, just slow, taking 30 seconds per request. Service A's threads are all blocked waiting for Service B. Service A's connection pool fills up. Service A starts returning 503. Now Service A appears down even though it is working fine — it is just waiting for Service B. The slow dependency has cascaded into a full outage.
✅ Every HTTP call to an external service must have a timeout. `requests.get(url, timeout=2)` in Python. If it does not respond in 2 seconds, fail fast and return an error or cached value.

---

## Debugging Playbook — 502 Bad Gateway

A 502 from Nginx means Nginx received the request but could not get a valid response from the application behind it. The application is either crashed, not running, or returning garbage. Here is the exact sequence to diagnose and fix it.

**Step 1 — Check if the pods are running**

```bash
kubectl get pods -n production
## Look for: STATUS = Running, READY = 1/1
## If CrashLoopBackOff → pod is crashing, go to Step 3
## If 0/1 Running → pod is running but readiness failing, go to Step 4
```

**Step 2 — Check Ingress controller logs**

```bash
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller --tail=50
## Look for: upstream connection refused, upstream timeout, no live upstreams
## "upstream connection refused" → nothing is running on the expected port
## "upstream timeout" → app is running but too slow (504, not 502)
```

**Step 3 — Check application pod logs**

```bash
kubectl logs -n production deployment/my-app --tail=100
kubectl logs -n production deployment/my-app --previous   ## logs from crashed pod
## Look for: panic, exception, missing environment variable, port binding error
## "address already in use" → port conflict
## "connection refused to DB" → database not reachable
## "DB_HOST not set" → missing environment variable
```

**Step 4 — Check readiness probe**

```bash
kubectl describe pod -n production <pod-name>
## Look for: Readiness probe failed
## Shows the exact response from /health/ready
## If "connection refused" → app not listening on the expected port
## If "503" from /health/ready → dependency (DB/Redis) is down
```

**Step 5 — Test the application directly**

```bash
## Bypass Nginx and test the application pod directly
kubectl exec -n production deployment/my-app -- curl -s localhost:8080/health
## If this works → problem is Nginx configuration (wrong port, wrong service name)
## If this fails → problem is the application itself
```

**Step 6 — Check the Kubernetes Service**

```bash
## Verify the Service has healthy endpoints (pods attached to it)
kubectl get endpoints -n production my-app-service
## "NotReadyAddresses" → pods exist but readiness failing
## "<none>" → no pods matching the service selector — label mismatch
kubectl get pods -n production --show-labels
## Compare labels on pods with the Service's selector
```

**Step 7 — Test with curl end-to-end**

```bash
## Test the full path from outside the cluster
curl -v https://api.myapp.com/health
## -v shows full response including status code and headers
## Compare to direct pod test from Step 5
## Difference tells you exactly where the problem is
```

**Decision tree:**

```
502 Bad Gateway
      |
      +--> Pods in CrashLoopBackOff?
      |         YES → Check kubectl logs --previous for crash reason
      |
      +--> Pods Running but 0/1 Ready?
      |         YES → Check readiness probe failure in kubectl describe pod
      |         Check if dependency (DB/Redis) is down
      |
      +--> Pods Running and 1/1 Ready?
      |         YES → Check Service endpoints
      |         Check Nginx upstream configuration (correct port?)
      |         Test application directly with kubectl exec + curl
      |
      +--> No pods at all?
                YES → Check deployment events
                kubectl describe deployment my-app -n production
```

---

## 💻 Hands-On Project — Deploy a Three-Tier Application to Kubernetes

This project uses everything from this module. By the end you will have a containerised Flask API connected to PostgreSQL and Redis, deployed to Kubernetes with proper health checks, ConfigMaps, and Secrets. This is the kind of project you can show in an interview or use as the foundation for every subsequent module.

### What You Are Building

```
Browser / curl
      |
      v
Nginx Ingress (port 80)
      |
      v
Flask API (port 5000) — reads config from ConfigMap and Secrets
      |           |
      v           v
PostgreSQL     Redis Cache
(stores users) (caches responses)
```

### Step 1 — Write the Flask Application

```python
## app.py
import os
import psycopg2
import redis
from flask import Flask, jsonify

app = Flask(__name__)

## Read all config from environment variables
DB_HOST = os.environ["DB_HOST"]
DB_NAME = os.environ["DB_NAME"]
DB_USER = os.environ["DB_USER"]
DB_PASSWORD = os.environ["DB_PASSWORD"]
REDIS_HOST = os.environ.get("REDIS_HOST", "localhost")

redis_client = redis.Redis(host=REDIS_HOST, port=6379, decode_responses=True)

def get_db():
    return psycopg2.connect(
        host=DB_HOST, dbname=DB_NAME,
        user=DB_USER, password=DB_PASSWORD
    )

@app.route("/users")
def get_users():
    ## Check cache first
    cached = redis_client.get("users_list")
    if cached:
        return jsonify({"source": "cache", "data": cached})

    ## Query database
    conn = get_db()
    cur = conn.cursor()
    cur.execute("SELECT id, name, email FROM users LIMIT 10")
    users = [{"id": r[0], "name": r[1], "email": r[2]} for r in cur.fetchall()]
    conn.close()

    ## Store in cache for 60 seconds
    redis_client.setex("users_list", 60, str(users))
    return jsonify({"source": "database", "data": users})

@app.route("/health/live")
def liveness():
    return jsonify({"status": "alive"}), 200

@app.route("/health/ready")
def readiness():
    checks = {}
    try:
        conn = get_db()
        conn.cursor().execute("SELECT 1")
        conn.close()
        checks["database"] = "ok"
    except Exception as e:
        checks["database"] = str(e)

    try:
        redis_client.ping()
        checks["cache"] = "ok"
    except Exception as e:
        checks["cache"] = str(e)

    healthy = all(v == "ok" for v in checks.values())
    return jsonify({"status": "ready" if healthy else "not_ready", "checks": checks}), \
           200 if healthy else 503

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### Step 2 — Containerise It

```dockerfile
## Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd -m appuser && chown -R appuser /app
USER appuser

EXPOSE 5000
CMD ["python", "app.py"]
```

```
## requirements.txt
flask==3.0.0
psycopg2-binary==2.9.9
redis==5.0.1
```

```bash
## Build and test locally
docker build -t my-flask-app:v1 .
docker run -p 5000:5000 \
  -e DB_HOST=localhost \
  -e DB_NAME=myapp \
  -e DB_USER=appuser \
  -e DB_PASSWORD=secret \
  my-flask-app:v1
```

### Step 3 — Create Kubernetes ConfigMap and Secret

```yaml
## configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: flask-app-config
  namespace: default
data:
  DB_HOST: "postgres-service"
  DB_NAME: "myapp"
  DB_USER: "appuser"
  REDIS_HOST: "redis-service"
```

```bash
## Create secret from command line (never commit secrets to Git)
kubectl create secret generic flask-app-secrets \
  --from-literal=DB_PASSWORD=supersecret123 \
  --namespace=default
```

### Step 4 — Deploy the Application

```yaml
## deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
  namespace: default
spec:
  replicas: 2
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
        image: my-flask-app:v1
        ports:
        - containerPort: 5000

        ## Inject config from ConfigMap
        envFrom:
        - configMapRef:
            name: flask-app-config
        ## Inject secrets
        - secretRef:
            name: flask-app-secrets

        ## Liveness — is the process alive?
        livenessProbe:
          httpGet:
            path: /health/live
            port: 5000
          initialDelaySeconds: 15
          periodSeconds: 10
          failureThreshold: 3

        ## Readiness — are all dependencies ready?
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 2

        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
---
apiVersion: v1
kind: Service
metadata:
  name: flask-app-service
  namespace: default
spec:
  selector:
    app: flask-app
  ports:
  - port: 80
    targetPort: 5000
```

### Step 5 — Deploy and Verify

```bash
## Apply all manifests
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml

## Watch pods come up
kubectl get pods -w

## Check health probes are working
kubectl describe pod -l app=flask-app | grep -A 10 "Liveness\|Readiness"

## Test the application
kubectl port-forward service/flask-app-service 8080:80
curl http://localhost:8080/health/ready
curl http://localhost:8080/users

## Verify readiness probe — kill Redis and watch pod go NotReady
kubectl scale deployment redis --replicas=0
kubectl get pods -w
## flask-app pods should go 0/1 (ReadinessProbe failing)
## Traffic stops going to them automatically
kubectl scale deployment redis --replicas=1
## Pods return to 1/1 Ready when Redis recovers
```

### What You Have Built

* A real three-tier application with API, database, and cache
* Proper health check endpoints separating liveness from readiness
* Configuration injected via ConfigMap — no hardcoded values
* Secrets injected via Kubernetes Secrets — never in code
* Two replicas — the application can handle a pod restart without downtime
* The readiness probe correctly removes pods from traffic when Redis is down

This is the exact architecture pattern used at Swiggy, Razorpay, and every company running containerised applications on Kubernetes. Every module from here forward builds on top of this foundation.

