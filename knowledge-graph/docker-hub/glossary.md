---
term: .dockerignore
slug: dockerignore
cluster: docker
---
A file in the build context directory that lists files and directories Docker should exclude when sending the build context to the daemon. Excluding node_modules, .git, and test fixtures reduces build context from gigabytes to megabytes.

+++
## .dockerignore — Keeping Your Build Context Fast and Safe

### What Is .dockerignore in Simple Terms?

When you run `docker build .`, Docker sends your entire project directory to the Docker daemon before executing a single Dockerfile instruction. Without `.dockerignore`, that includes your 500MB `node_modules` folder, your `.git` history, your `.env` secrets file, and every test fixture and build artifact you have ever created. All of it gets sent over the network before the build even starts.

`.dockerignore` tells Docker which files to exclude. It uses the same syntax as `.gitignore`.

```text
Without .dockerignore:
  Sending build context to Docker daemon  890.5MB
  (890MB sent before build starts)

With .dockerignore:
  Sending build context to Docker daemon  2.3MB
  (386x reduction — build starts immediately)
```

### Production .dockerignore Template

```text
# .dockerignore

# Dependencies — always install inside container, never copy from host
node_modules/
npm-debug.log
.npm/
.yarn/
__pycache__/
*.pyc
venv/
.venv/

# Build output — built inside container via multi-stage
dist/
build/
.next/
out/
target/

# Version control
.git/
.gitignore
.gitattributes

# Environment and secrets — NEVER in images
.env
.env.*
!.env.example
*.pem
*.key
*.crt

# Development tools
.vscode/
.idea/
*.swp
*.swo

# Tests
coverage/
.nyc_output/
__tests__/
*.test.ts
*.spec.ts
*.test.js
*.spec.js

# Docker files themselves
Dockerfile
Dockerfile.*
docker-compose.yml
docker-compose.*.yml

# Documentation
docs/
*.md
!README.md

# macOS
.DS_Store

# Logs
*.log
logs/
```

### Measuring the Impact

```bash
# Check build context size before adding .dockerignore
docker build .
# Sending build context to Docker daemon  890.5MB

# Add .dockerignore, rebuild
docker build .
# Sending build context to Docker daemon  2.3MB

# 386x reduction — instant improvement with zero other changes
```

### Important Distinction

```text
.dockerignore controls what is SENT TO THE DAEMON
Dockerfile COPY controls what goes INTO THE IMAGE

You need both:
  .dockerignore: excludes node_modules from context (build speed)
  COPY src/ /app/src/: copies only src, not everything (image cleanliness)

If a file is in .dockerignore:
  It is NOT sent to daemon
  COPY instructions cannot access it
  It cannot end up in the image
```

> 💡 **Tip:** Create `.dockerignore` as the very first file in every new project — before writing any Dockerfile. It is much easier to add it at the start than to discover 6 months later that your API keys are in every image you have ever pushed to your registry.

> 🔴 **Common Mistake:** Not adding `.env` to `.dockerignore`. Your `.env` file contains real credentials. If it gets sent to the daemon and a `COPY . .` instruction runs, it ends up baked into an image layer permanently — visible to anyone who runs `docker history` on the image.
===
---
term: Base Image
slug: base-image
cluster: docker
---
The starting point of a Dockerfile specified in the FROM instruction. The base image determines the operating system, package manager, and initial filesystem of the final image — and is the single biggest factor in image size and security.

+++
## Base Image — The Foundation of Every Docker Image

### What Is a Base Image in Simple Terms?

Every Docker image starts from something. That something is the base image — specified in the `FROM` instruction at the top of your Dockerfile. The base image provides the operating system environment, the package manager, and the language runtime (if any) that your application runs on top of.

Choosing the right base image is the single most impactful decision in Dockerfile writing. The wrong base image adds 1GB to your image size and 200 CVEs to your security exposure before you write a single line of your own code.

```text
+------------------------------------------+
| FROM node:20-alpine   <- base image      |
|                                          |
| Provides:                                |
|   Alpine Linux 3.18 (7MB OS)            |
|   Node.js 20 runtime (48MB)             |
|   npm package manager                    |
|   Total: ~55MB                           |
+------------------------------------------+
| Your application layers go on top        |
| COPY, RUN, CMD instructions add layers   |
+------------------------------------------+
```

### Base Image Options for Node.js — Size and Security Comparison

```bash
# Pull and compare
docker pull node:20          # 1.1GB  — full Debian + build tools
docker pull node:20-slim     # 220MB  — Debian without build tools
docker pull node:20-alpine   # 55MB   — Alpine Linux (musl libc)
docker pull gcr.io/distroless/nodejs20-debian12  # 120MB — no shell at all

# CVE comparison
trivy image node:20        # ~200 CVEs (CRITICAL + HIGH)
trivy image node:20-alpine # ~0 CVEs

# node:20-alpine wins on size and security for most apps
```

### When to Use Each Base Image

```text
node:20-alpine
  Use when: most Node.js applications
  Pros: smallest size, fewest CVEs
  Cons: uses musl libc — some native modules break
  Test: bcrypt, canvas, sharp sometimes fail on Alpine

node:20-slim
  Use when: app uses native modules that need glibc
  Pros: glibc compatible, smaller than full node:20
  Cons: larger than alpine, more CVEs than alpine
  Test: most native modules work here

node:20 (full Debian)
  Use when: build stage only — needs gcc, python, make
  Never use as final production stage
  Size: 1.1GB — too large for production

distroless/nodejs20
  Use when: maximum security, no debugging needed
  Pros: no shell, no package manager = minimal attack surface
  Cons: cannot exec in for debugging
  Use with: multi-stage builds only

scratch (empty image)
  Use when: statically compiled binaries (Go, Rust)
  Pros: absolute minimum — just your binary
  Cons: no shell, no certs, no timezone data
  Requires: static linking (CGO_ENABLED=0 for Go)
```

### Pinning Base Images for Reproducibility

```dockerfile
# BAD — tag can change, build is not reproducible
FROM node:20-alpine

# BETTER — specific version pinned
FROM node:20.10.0-alpine3.18

# BEST — pinned by digest (immutable, always exact same bytes)
FROM node:20-alpine@sha256:a84f9c2b1d3e...
# Get the digest:
# docker pull node:20-alpine
# docker inspect node:20-alpine --format '{{index .RepoDigests 0}}'
```

### Keeping Base Images Updated

```bash
# Check your current base image for CVEs
trivy image node:20-alpine

# Use Renovate or Dependabot to automate base image updates
# These tools open PRs when new base image versions are available
# Your CI scans the new image before merging
# Combine: automated updates + CI scanning = always current and secure
```

> 💡 **Tip:** Always check if a `-alpine` variant exists for your language runtime before accepting the default. `node:20` vs `node:20-alpine` is a 1GB vs 55MB difference — a 20x size reduction with no application code changes required.

> 🔴 **Common Mistake:** Using the full `node:20` or `python:3.11` base image in production. These are designed for development convenience — they include build tools, compilers, and debugging utilities that serve no purpose in a production container and add hundreds of CVEs.
===
---
term: Bridge Network
slug: bridge-network
cluster: docker
---
The default Docker network driver that creates an isolated virtual network on the host, connecting containers via a Linux bridge device. User-defined bridge networks add automatic DNS resolution by container name.

+++
## Bridge Network — The Default Way Docker Containers Communicate

### What Is a Bridge Network in Simple Terms?

A bridge network is Docker's default way of connecting containers to each other and to the outside world. When you run `docker run nginx` without specifying a network, Docker automatically connects that container to the bridge network. The container gets a private IP address, and Docker sets up routing rules on the host so the container can reach the internet and you can publish ports to access it.

The name comes from the Linux networking concept — Docker creates a virtual network bridge device called `docker0` on the host, and every container on the bridge network connects to it like a switch.

```text
+------------------------------------------+
| Linux Host                               |
|                                          |
|  docker0 bridge (172.17.0.1)            |
|     |           |           |            |
|     v           v           v            |
| +--------+  +--------+  +--------+      |
| |nginx   |  |api     |  |db      |      |
| |.0.2    |  |.0.3    |  |.0.4    |      |
| +--------+  +--------+  +--------+      |
|                                          |
| iptables NAT rules:                      |
| containers -> internet (masquerade)      |
| -p 8080:80 -> DNAT to container IP      |
+------------------------------------------+
```

### Default Bridge vs User-Defined Bridge

There are two types of bridge network and they behave very differently:

```text
+------------------------------------------+
| Default Bridge (docker0)                 |
|                                          |
| Created automatically by Docker          |
| All containers join this by default      |
|                                          |
| NO DNS — containers can only reach       |
| each other by IP address                 |
| IP addresses change on restart           |
| NOT suitable for multi-container apps    |
+------------------------------------------+

+------------------------------------------+
| User-Defined Bridge                      |
|                                          |
| Created with: docker network create      |
| Containers join with --network flag      |
|                                          |
| HAS DNS — containers resolve each       |
| other by container name                  |
| Name-based addressing is stable          |
| CORRECT choice for real applications     |
+------------------------------------------+
```

### How Linux Bridge Networking Works

```bash
# When Docker creates a bridge network, it creates a Linux bridge device
ip link show
# docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
# br-a84f9c2b: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
# ^ user-defined bridge network

# Each container gets a veth pair (virtual ethernet cable)
# One end inside the container (eth0)
# Other end on the host connected to the bridge
ip link show | grep veth
# veth3a2b1c0@if4: <- connected to container eth0

# iptables handles routing
sudo iptables -t nat -L POSTROUTING
# MASQUERADE all -- 172.17.0.0/16 -> internet (outbound NAT)
# MASQUERADE all -- 172.18.0.0/16 -> internet (user-defined network)
```

### Working With Bridge Networks

```bash
# Default bridge — containers join automatically
docker run -d --name web nginx
docker run -d --name api node:20-alpine sleep 3600

# Cannot reach by name on default bridge
docker exec api ping web
# ping: bad address 'web' — NO DNS on default bridge

# Must use IP — but IP changes on restart
docker inspect web --format '{{.NetworkSettings.IPAddress}}'
# 172.17.0.2
docker exec api ping 172.17.0.2
# works, but fragile

# Create a user-defined bridge
docker network create payment-network

# Run containers on user-defined bridge
docker run -d --name payment-api \
  --network payment-network \
  registry.razorpay.in/payment-api:v3.1.0

docker run -d --name postgres \
  --network payment-network \
  postgres:15 -e POSTGRES_PASSWORD=secret

# Now DNS works — containers find each other by name
docker exec payment-api ping postgres
# PING postgres (172.18.0.3) — success

# List all networks
docker network ls
# NETWORK ID   NAME              DRIVER
# a84f9c2b1d   bridge            bridge   <- default
# b72c8a9f4e   payment-network   bridge   <- user-defined

# Inspect a network
docker network inspect payment-network
# Shows subnet, gateway, connected containers and their IPs

# Connect an existing container to another network
docker network connect monitoring-network payment-api
# payment-api is now on both payment-network and monitoring-network

# Remove a network (all containers must be disconnected first)
docker network rm payment-network

# Remove all unused networks
docker network prune
```

### Bridge Networks in Docker Compose

Docker Compose automatically creates a user-defined bridge network for each project:

```yaml
# docker-compose.yml
version: "3.8"
services:
  api:
    image: payment-api:latest
  postgres:
    image: postgres:15
# Compose creates: projectname_default bridge network
# api can reach postgres by name: postgres
# postgres can reach api by name: api
# No extra network config needed for basic use
```

```bash
# See the auto-created network
docker network ls | grep projectname
# projectname_default  bridge  local
```

### Troubleshooting Bridge Network Issues

| Problem | Cause | Fix |
|:---|:---|:---|
| Container name not resolving | On default bridge (no DNS) | Create user-defined network |
| Cannot reach internet from container | iptables FORWARD rules missing | Restart Docker: `systemctl restart docker` |
| Port binding fails | Another process using host port | Check `ss -tulpn | grep PORT` |
| Two containers cannot communicate | On different networks | `docker network connect network-name container` |
| IP address keeps changing | Using default bridge by name | Use user-defined bridge — names are stable |

> 💡 **Tip:** Always create a user-defined bridge network for any multi-container application. The one-line command `docker network create app-network` takes 2 seconds and gives you DNS, better isolation, and stable container name resolution. The default bridge network is only suitable for running a single standalone container.

> 📌 **Remember:** The default bridge network `docker0` has no DNS — containers can only find each other by IP address which changes on every restart. User-defined bridge networks automatically provide DNS resolution by container name. This single difference is the most important thing to understand about Docker networking.

> 🔴 **Common Mistake:** Trying to use container names in application config when containers are on the default bridge network. `DB_HOST=postgres` in your environment variables will fail with `name not resolved` on the default bridge. Either create a user-defined network or use Docker Compose which creates one automatically.

> ⚠️ **Security:** Containers on the same bridge network can communicate with each other on any port without restriction. If you need to restrict which containers can talk to which, use Docker Network Policies or move services that should not communicate onto separate networks.
===
---
term: Build Cache
slug: docker-build-cache
cluster: docker
---
Docker's mechanism for reusing unchanged image layers from previous builds to speed up rebuild time. Each instruction is a cache key — if the instruction and its inputs are unchanged, Docker reuses the cached layer instead of re-executing the instruction.

+++
## Build Cache — Why Some Builds Take 45 Seconds and Some Take 8 Minutes

### What Is Build Cache in Simple Terms?

Every time Docker builds an image it checks: did this instruction change since last time? If not, it reuses the result from the last build instead of running the instruction again. This is the build cache.

The cache is why your second `docker build` is much faster than the first. But it is also why moving one COPY instruction in your Dockerfile can turn a 45-second build into an 8-minute build.

```text
First build:              Second build (nothing changed):
Layer 1: FROM   3s        Layer 1: FROM    -> cache HIT  0.1s
Layer 2: COPY   1s        Layer 2: COPY    -> cache HIT  0.1s
Layer 3: RUN    240s      Layer 3: RUN     -> cache HIT  0.1s
Layer 4: COPY   2s        Layer 4: COPY    -> cache HIT  0.1s
Total:   246s             Total:           0.4s

Second build (source code changed):
Layer 1: FROM   -> cache HIT  0.1s
Layer 2: COPY package.json -> cache HIT  0.1s
Layer 3: RUN npm install   -> cache HIT  0.1s  <- still cached!
Layer 4: COPY src/         -> cache MISS 2s    <- source changed
Total:   2.3s  (not 246s because npm install is still cached)
```

### Cache Invalidation Rules

```text
Rule 1: If the instruction text changes, cache is busted
  "RUN npm install" -> "RUN npm install --verbose" = cache bust

Rule 2: For COPY/ADD, if any copied file changes, cache is busted
  COPY package.json ./ -> package.json changed = cache bust
  COPY . . -> ANY file changed = cache bust

Rule 3: Once a layer misses, ALL layers below it also miss
  Layer 3 busts -> Layers 4, 5, 6 rebuild regardless
```

### Correct Layer Ordering for Maximum Cache Reuse

```dockerfile
# BAD — npm install cache busted on every source change
FROM node:20-alpine
WORKDIR /app
COPY . .                        # copies everything including source
RUN npm install                 # cache busted whenever ANY file changes
RUN npm run build
CMD ["node", "dist/server.js"]

# GOOD — npm install cached unless package.json changes
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json ./   # only dependency manifests
RUN npm install                           # cached until package.json changes
COPY . .                                  # source comes AFTER install
RUN npm run build
CMD ["node", "dist/server.js"]

# Rule: copy things that change LESS OFTEN first
# copy things that change MOST OFTEN last
```

### Inspecting Cache During Builds

```bash
# See exactly which layers hit or miss cache
docker build --progress=plain .

# Output:
# step 3/8 : COPY package.json package-lock.json ./
#  ---> Using cache                                <- HIT
# step 4/8 : RUN npm install
#  ---> Using cache                                <- HIT (5min saved)
# step 5/8 : COPY . .
#  ---> a84f9c2b1d3e                              <- MISS (source changed)
# step 6/8 : RUN npm run build
#  ---> Running in b72c8a9f4e1d                   <- MISS (cascade)

# Force a full rebuild ignoring all cache
docker build --no-cache .

# Useful when:
# - apt packages need updating
# - debugging cache-related issues
# - verifying build works from scratch
```

### BuildKit Cache Mounts

BuildKit cache mounts keep package manager caches between builds without storing them in image layers:

```dockerfile
# syntax=docker/dockerfile:1

# npm cache reused between builds, NOT in final image
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# pip cache reused between builds
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# apt cache reused between builds
RUN --mount=type=cache,target=/var/cache/apt \
    apt-get update && apt-get install -y curl
```

### Registry Cache for CI/CD

```yaml
# GitHub Actions — cache layers in registry between CI runs
* name: Build with registry cache
  uses: docker/build-push-action@v5
  with:
    cache-from: type=gha        # read from GitHub Actions cache
    cache-to: type=gha,mode=max # write new layers to cache
```

> 💡 **Tip:** Run `docker build --progress=plain .` on your next build to see every layer and whether it hit or missed cache. This single command tells you exactly which instruction is causing slow builds and which part of your Dockerfile ordering needs fixing.

> 🔴 **Common Mistake:** Putting `COPY . .` before `RUN npm install`. This means every single source file change — even a comment in a README — invalidates the npm install cache. Move package.json copy before the install, source code copy after.
===
---
term: Compose Health Check
slug: compose-healthcheck
cluster: docker
---
A configuration in a Docker Compose service that defines a command Docker runs periodically to determine if a container is healthy. Other services use depends_on with condition: service_healthy to wait until a dependency passes its health check before starting.

+++
## Compose Health Check — Waiting for Dependencies to Be Ready

### What Is a Compose Health Check in Simple Terms?

Docker starts containers quickly — but services inside containers take time to be ready. PostgreSQL takes 3-5 seconds to accept connections after its container starts. Without health checks, your API container starts immediately, tries to connect to a PostgreSQL that is not ready yet, crashes, and goes into a restart loop.

A health check tells Docker how to verify a service is actually ready — not just started.

```text
WITHOUT health check:
  postgres container starts
  api container starts immediately (depends_on: postgres)
  api tries DB connection -> connection refused
  api crashes -> restart loop

WITH health check:
  postgres container starts
  postgres health check: pg_isready runs every 5s
  postgres becomes healthy (pg_isready returns 0)
  THEN api starts
  api connects successfully
```

### Health Check Configuration

```yaml
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s        # run every 5 seconds
      timeout: 3s         # must complete within 3 seconds
      retries: 5          # mark unhealthy after 5 consecutive failures
      start_period: 10s   # wait 10s before first check (startup grace period)

  api:
    depends_on:
      postgres:
        condition: service_healthy   # wait until postgres is healthy
```

### Health Check Commands for Common Services

```yaml
# PostgreSQL
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U postgres -d mydb"]

# MySQL
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]

# Redis
healthcheck:
  test: ["CMD", "redis-cli", "ping"]

# HTTP endpoint (requires curl in image)
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]

# HTTP endpoint (wget — available in Alpine)
healthcheck:
  test: ["CMD", "wget", "--no-verbose", "--tries=1",
         "--spider", "http://localhost:8080/health"]

# RabbitMQ
healthcheck:
  test: ["CMD", "rabbitmq-diagnostics", "ping"]
  start_period: 30s   # RabbitMQ takes longer to start

# MongoDB
healthcheck:
  test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
```

### Container Health States

```bash
# Check health status
docker compose ps
# NAME      STATUS
# postgres  Up 2m (healthy)    <- passing health check
# api       Up 1m (healthy)
# redis     Up 2m (unhealthy)  <- failing health check!

# See health check output and failure reason
docker inspect redis-container \
  --format '{{json .State.Health}}' | jq
# {
#   "Status": "unhealthy",
#   "FailingStreak": 3,
#   "Log": [{
#     "ExitCode": 1,
#     "Output": "Could not connect to Redis at 127.0.0.1:6379"
#   }]
# }
```

> 💡 **Tip:** Always set `start_period` for services that take time to initialise. Without it, health check failures during the normal startup window count toward the failure threshold and can mark the service as unhealthy before it even finished starting. Use `start_period: 10s` for databases and `start_period: 30s` for services like RabbitMQ or Elasticsearch.

> 🔴 **Common Mistake:** Using `depends_on: postgres` without `condition: service_healthy`. Basic `depends_on` only waits for the container to start — not for PostgreSQL to accept connections. Your API will start and immediately try to connect to a database that needs 3-5 more seconds. Always add the health check condition.
===
---
term: Compose Override
slug: compose-override
cluster: docker
---
A secondary Docker Compose file that extends or modifies the base compose file for specific environments. Docker automatically merges docker-compose.override.yml with docker-compose.yml, allowing environment-specific configuration without duplicating the base file.

+++
## Compose Override — Environment-Specific Configuration Without Duplication

### What Is a Compose Override in Simple Terms?

Your development setup needs bind mounts for hot reloading. Your CI setup needs different port numbers. Your production setup needs resource limits. Instead of maintaining three completely separate compose files, you maintain one base file and small override files that add or change only what is different per environment.

Docker automatically merges `docker-compose.override.yml` with `docker-compose.yml` when both exist in the same directory.

```text
docker-compose.yml          <- base: what all environments share
docker-compose.override.yml <- automatically merged (dev by default)
docker-compose.prod.yml     <- production overrides (specify with -f)
docker-compose.ci.yml       <- CI overrides (specify with -f)
```

### Example: Base + Override Pattern

```yaml
# docker-compose.yml — base (shared across all environments)
version: "3.8"
services:
  api:
    image: payment-api:latest
    environment:
      NODE_ENV: production
      DB_HOST: postgres
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      * postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 10s

volumes:
  postgres-data:
```

```yaml
# docker-compose.override.yml — development overrides (auto-merged)
version: "3.8"
services:
  api:
    build: .                    # build locally in dev
    environment:
      NODE_ENV: development
      DEBUG: "*"
    volumes:
      * ./src:/app/src           # hot reloading
    ports:
      * "3000:3000"
      * "9229:9229"              # debugger port
    command: ["npm", "run", "dev"]

  postgres:
    ports:
      * "5432:5432"              # expose for local DB GUI
    environment:
      POSTGRES_PASSWORD: devpassword
```

```yaml
# docker-compose.prod.yml — production overrides (use with -f)
version: "3.8"
services:
  api:
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "100m"
        max-file: "3"
```

### Using Override Files

```bash
# Development (docker-compose.override.yml auto-merged)
docker compose up -d
# Merges: docker-compose.yml + docker-compose.override.yml

# Production (explicit file selection)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
# Merges: base + prod overrides only

# CI (explicit file selection)
docker compose -f docker-compose.yml -f docker-compose.ci.yml up -d

# See the fully merged result before running
docker compose config
# Shows the final merged configuration
```

> 💡 **Tip:** Use `docker compose config` to preview the fully merged compose file before running it. This is the fastest way to verify your override files are being merged as expected — especially useful when debugging why a service has unexpected configuration.
===
---
term: Compose Profiles
slug: compose-profiles
cluster: docker
---
A Docker Compose feature that tags services with profile names, allowing them to be selectively started. Services without a profile always start — services with a profile only start when that profile is explicitly activated with --profile.

+++
## Compose Profiles — Selectively Starting Services

### What Is a Compose Profile in Simple Terms?

Not every developer needs every service running every time. A frontend developer working on the UI does not need the data analytics pipeline running. A backend developer does not always need the email service running. Compose profiles let you mark optional services with a label, and they only start when you explicitly request that profile.

```yaml
version: "3.8"

services:
  api:
    image: payment-api:latest    # no profile = ALWAYS starts

  postgres:
    image: postgres:15           # no profile = ALWAYS starts

  analytics:
    image: analytics-service:latest
    profiles:
      * analytics                # only starts with --profile analytics

  mailhog:
    image: mailhog/mailhog
    profiles:
      * email                    # only starts with --profile email

  debug-ui:
    image: adminer
    profiles:
      * debug                    # only starts with --profile debug
      * tools                    # also starts with --profile tools
```

### Using Profiles

```bash
# Start only base services (api + postgres)
docker compose up -d
# analytics, mailhog, debug-ui do NOT start

# Start with analytics pipeline
docker compose --profile analytics up -d
# api, postgres, analytics all start
# mailhog, debug-ui do NOT start

# Start with multiple profiles
docker compose --profile analytics --profile email up -d
# api, postgres, analytics, mailhog all start

# Start everything
docker compose --profile "*" up -d

# List services that would start for a profile
docker compose --profile analytics config --services
```

### Practical Profile Patterns

```yaml
services:
  api:        # always on
  postgres:   # always on
  redis:      # always on

  # Only for developers who need to receive emails locally
  mailhog:
    profiles: [email]

  # Only for debugging database queries
  adminer:
    profiles: [debug]

  # Only in CI for integration tests
  test-runner:
    profiles: [ci]
    command: ["npm", "run", "test:integration"]

  # Only for load testing
  k6:
    image: grafana/k6
    profiles: [loadtest]
    volumes:
      * ./k6:/scripts
    command: ["run", "/scripts/payment-load-test.js"]
```

> 💡 **Tip:** Use profiles for any service that is not always needed in development — database admin UIs, email catchers, monitoring tools, test runners, load testing tools. This keeps `docker compose up` fast for daily development while making all optional tools available when needed.
===
---
term: Compose Service
slug: compose-service
cluster: docker
---
A named container definition in a Docker Compose file that specifies the image, ports, environment, volumes, dependencies, and runtime configuration for one component of a multi-container application.

+++
## Compose Service — One Component of Your Application Stack

### What Is a Compose Service in Simple Terms?

In Docker Compose, a service is one named component of your application. Your application might have three services: api, postgres, and redis. Each service definition tells Docker exactly how to run that component — which image to use, which ports to expose, which environment variables to set, which volumes to mount, and which other services it depends on.

```yaml
version: "3.8"

services:

  payment-api:          # <- service name (also DNS hostname)
    image: payment-api:v3.1.0
    ports:
      * "8080:8080"
    environment:
      DB_HOST: postgres  # reaches postgres service by name
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      * postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      retries: 5

volumes:
  postgres-data:
```

### All Service Configuration Keys

```yaml
services:
  myservice:
    image: myimage:tag          # image to use
    build: .                    # or build from Dockerfile
    container_name: myservice   # fixed container name
    ports:
      * "8080:80"
    environment:
      KEY: value
    env_file:
      * .env
    volumes:
      * data:/app/data
      * ./config:/app/config:ro
    networks:
      * mynetwork
    depends_on:
      other:
        condition: service_healthy
    restart: unless-stopped
    command: ["node", "server.js"]   # override CMD
    entrypoint: ["/entrypoint.sh"]   # override ENTRYPOINT
    working_dir: /app
    user: "1000:1000"
    read_only: true
    tmpfs:
      * /tmp
    logging:
      driver: json-file
      options:
        max-size: "100m"
    deploy:
      resources:
        limits:
          cpus: "1"
          memory: 512M
    profiles:
      * debug              # only starts when debug profile active
```

### Service Scaling

```bash
# Scale a service to 3 instances
docker compose up -d --scale payment-api=3

# IMPORTANT: remove container_name before scaling
# A fixed container_name conflicts when scaling to multiple instances

# Check which instances are running
docker compose ps
# NAME              STATUS
# project-api-1     Up
# project-api-2     Up
# project-api-3     Up
```

> 💡 **Tip:** The service name in Docker Compose is also the DNS hostname other services use to reach it. Name your services after what they do (`api`, `postgres`, `redis`) not after the image they use. This makes your application config readable and easy to understand.

> 🔴 **Common Mistake:** Setting `container_name` on services you want to scale. Docker Compose cannot create two containers with the same name — scaling a service with a fixed `container_name` fails immediately.
===
---
term: Container
slug: container
cluster: docker
---
A lightweight, isolated process running on a shared Linux kernel using namespaces and cgroups — providing filesystem, network, and process isolation without the overhead of a full virtual machine.

+++
## Container — The Fundamental Unit of Modern Infrastructure

### What Is a Container in Simple Terms?

A container is a running process on a Linux host that has been given its own private view of the world. It thinks it has its own filesystem, its own network interface, its own process tree starting at PID 1, and its own hostname. In reality, it is sharing the host's Linux kernel with every other container on that machine.

The analogy that makes this click: a container is like a private office in a shared office building. Every office has its own lock, its own phone number, and its own nameplate. The people inside cannot see or hear the people in the other offices. But everyone is in the same building, using the same shared elevator, same electricity, and same internet connection. Containers share the host kernel the same way offices share the building's infrastructure.

This is fundamentally different from a virtual machine, which has its own complete operating system, its own kernel, and its own hardware emulation layer. That is like renting an entire separate building.

```text
+------------------------------------------+
| Virtual Machine                          |
|  +----------------------------------+   |
|  | Guest OS (Ubuntu, Windows, etc.) |   |
|  | Guest Kernel                     |   |
|  +----------------------------------+   |
|  | Hypervisor (VMware, KVM, etc.)   |   |
+------------------------------------------+
| Host Hardware                            |
+------------------------------------------+

+------------------------------------------+
| Container                                |
|  +----------------------------------+   |
|  | Application Process              |   |
|  | Isolated via namespaces/cgroups  |   |
|  +----------------------------------+   |
|  | Host Linux Kernel (shared)       |   |
+------------------------------------------+
| Host Hardware                            |
+------------------------------------------+
```

### Why Containers Start in Milliseconds

When you start a VM, the hypervisor has to boot a complete operating system — BIOS initialization, kernel boot, init system startup, service initialization. This takes 30-60 seconds minimum.

When you start a container, there is no OS to boot. The Linux kernel is already running. Docker just creates a new set of namespaces (microseconds), sets up cgroup limits (microseconds), copies the container filesystem view using OverlayFS (milliseconds), and starts the application process. Total: under 1 second for most containers.

At Swiggy, when traffic spikes at 7pm during dinner rush, the autoscaler spins up new container instances in under 5 seconds. With VMs, that same scale-out takes 2-3 minutes. This speed difference changes how you design for capacity.

### The Six Linux Namespaces That Make Containers Possible

Namespaces are a Linux kernel feature that creates isolated views of system resources. Docker uses six of them together:

```text
+------------------------------------------+
| Container Process                        |
|                                          |
| PID namespace:                           |
|   Container sees PID 1 (nginx)           |
|   Host sees PID 12345 (same process)     |
|                                          |
| NET namespace:                           |
|   Container has eth0, 172.17.0.2         |
|   Isolated from host's network           |
|                                          |
| MNT namespace:                           |
|   Container sees /etc/nginx/nginx.conf   |
|   That file does not exist on the host   |
|                                          |
| UTS namespace:                           |
|   Container hostname: payment-api-xyz    |
|   Host hostname: prod-server-01          |
|                                          |
| IPC namespace:                           |
|   Container has its own shared memory    |
|   Cannot access host's IPC resources     |
|                                          |
| USER namespace:                          |
|   Container root (UID 0) maps to         |
|   unprivileged host UID 65534            |
+------------------------------------------+
```

### cgroups — Resource Limits That Actually Work

Namespaces provide isolation. cgroups (control groups) provide resource limits. Without cgroups, a container could use all the CPU and memory on the host. With cgroups, Docker enforces hard limits:

```bash
# Set a container to use at most 512MB memory and 1.5 CPU cores
docker run -d \
  --name payment-api \
  --memory=512m \
  --cpus=1.5 \
  registry.razorpay.in/payment-api:v3.1.0

# Verify the cgroup limits are set on the host
# cgroups are visible in the /sys/fs/cgroup filesystem
cat /sys/fs/cgroup/memory/docker/$(docker inspect --format '{{.Id}}' payment-api)/memory.limit_in_bytes
# 536870912 = 512MB in bytes

# If the container tries to use more than 512MB:
# Kernel sends SIGKILL to the container process
# Exit code: 137 (OOMKilled)
# docker inspect shows OOMKilled: true
```

### Container vs Image — The Class and Instance Analogy

A container is a running instance of an image. An image is the template. This is exactly like the class/instance relationship in object-oriented programming:

```text
Docker Image   =   Class definition (blueprint, static, on disk)
Container      =   Instance (running, has state, in memory)

# One image can create many containers:
docker run -d --name api-1 nginx:1.25
docker run -d --name api-2 nginx:1.25
docker run -d --name api-3 nginx:1.25
# Three separate containers, all running from the same nginx:1.25 image
# Each container has its own read-write layer
# Changes in api-1 do not affect api-2 or api-3
# All three share the read-only image layers (no duplication on disk)
```

### What Containers Are NOT

Containers are not:
* A full virtual machine — they share the host kernel
* Completely secure isolation — kernel vulnerabilities affect all containers
* Persistent storage — files written inside die with the container by default
* A replacement for proper application security — a compromised container process is running on the host kernel

### Practical Container Commands

```bash
# Run a container and get a shell inside it
docker run -it ubuntu bash
# -i = interactive (keep stdin open)
# -t = pseudo-TTY (proper terminal)
# You are now inside the container

# See all containers (running and stopped)
docker ps -a

# See the actual processes on the host that containers are
# Containers are just processes — you can see them from the host
ps aux | grep nginx
# The container's nginx process has a real PID on the host

# See that it is isolated by checking from inside the container
docker exec -it my-nginx ps aux
# You see: PID 1 = nginx master
# On the host you see: PID 12345 = same process
# Same process, two different views (two different PID namespaces)
```

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| Container exits immediately | Process inside container exited | `docker logs container-name` to see why |
| Container uses too much memory | No memory limit set | Add `--memory=512m` to docker run |
| Cannot see container from host network | No port published | Add `-p 8080:80` to docker run |
| Container filesystem changes lost | Wrote to container filesystem, not a volume | Mount a volume: `-v mydata:/app/data` |
| Container and host share a file | Using bind mount | Normal behaviour: `-v /host/path:/container/path` |

> 💡 **Tip:** Run `docker run --rm alpine cat /proc/1/cgroup` and then run `cat /proc/1/cgroup` on your host. You will see different cgroup paths — this is the cgroup isolation that limits the container's resources. This is the same Linux feature Kubernetes uses for pod resource limits.

> 📌 **Remember:** Containers share the host kernel. A vulnerability in the Linux kernel affects all containers on that host. This is why privileged containers (`--privileged`) are dangerous — they have access to most of the host's kernel features and can break out of their namespace isolation under certain conditions.

> 🔴 **Common Mistake:** Thinking containers are completely isolated from each other. They are isolated from each other's filesystems, networks, and processes — but they share the host kernel. A kernel exploit that works inside one container can potentially affect the entire host and all other containers. Container security is about reducing the attack surface, not about achieving VM-level isolation.

> ⚠️ **Security:** Never run containers with `--privileged` unless absolutely necessary. A privileged container disables most of the namespace and capability isolation that makes containers safe. It can access host devices, load kernel modules, and modify network interfaces. If you think you need `--privileged`, first investigate whether you can achieve the same result by adding only the specific capabilities you need with `--cap-add`.
===
---
term: Container Image
slug: container-image
cluster: docker
---
A read-only, layered filesystem snapshot containing an application and everything it needs to run — code, runtime, libraries, and configuration. Container images are the templates from which containers are created.

+++
## Container Image — The Template for Every Container

### What Is a Container Image in Simple Terms?

A container image is a packaged, portable snapshot of a complete application environment. It contains your application code, the runtime it needs (Node.js, Python, Go), all the library dependencies, configuration files, and even the operating system files needed to run. When you run an image, Docker creates a container from it.

The relationship between an image and a container is exactly like the relationship between a class and an object in programming — the image is the class definition (static, never changes), the container is the running instance (active, has state).

```text
+------------------------------------------+
| Container Image (read-only template)     |
|                                          |
| OS files (Alpine Linux)                  |
| + Node.js 20 runtime                     |
| + npm packages (node_modules)            |
| + application source code                |
| + environment defaults                   |
+------------------------------------------+
         |
         | docker run (creates)
         |
+--------v---------+  +------------------+
| Container 1      |  | Container 2      |
| Running instance |  | Running instance |
| Has own RW layer |  | Has own RW layer |
| Files it writes  |  | Files it writes  |
| are unique to it |  | are unique to it |
+------------------+  +------------------+
     Both share the same image layers
     No disk duplication
```

### How Images Are Built

Container images are built from a Dockerfile — a text file with instructions that Docker executes one by one, each creating a new layer:

```dockerfile
# Each instruction creates one layer in the image
FROM node:20-alpine          # Layer 1: base OS + Node.js (55MB)
WORKDIR /app                 # Layer 2: set working directory (0B)
COPY package.json ./         # Layer 3: dependency manifest (4KB)
RUN npm ci --omit=dev        # Layer 4: installed packages (150MB)
COPY dist/ ./dist/           # Layer 5: compiled source code (2MB)
CMD ["node", "dist/server"]  # Layer 6: default startup command (0B)

# Final image: ~207MB, 6 layers
```

```bash
# Build an image from a Dockerfile
docker build -t payment-api:v3.1.0 .

# See all layers and their sizes
docker history payment-api:v3.1.0
# IMAGE          CREATED BY                  SIZE
# a84f9c2b1d3e   CMD ["node" "dist/server"]  0B
# b72c8a9f4e1d   COPY dist/ ./dist/          2MB
# c91d8b3f2a5e   RUN npm ci --omit=dev       150MB   <- biggest layer
# ...            FROM node:20-alpine         55MB
```

### Image Layers and Storage Efficiency

```text
Three containers running from the same image:

+----------+  +----------+  +----------+
| api-1 RW |  | api-2 RW |  | api-3 RW |
| ~1MB     |  | ~1MB     |  | ~1MB     |
+----------+  +----------+  +----------+
         |         |         |
         +----+----+----+----+
              |
    +---------v----------+
    | Shared image layers|
    | ~207MB (one copy)  |
    +--------------------+

Total disk used: 210MB (not 207 x 3 = 621MB)
Each container only adds its unique read-write layer
```

### Image Naming and Tagging

```bash
# Image reference format: [registry/][owner/]name[:tag][@digest]

# Docker Hub (default registry)
nginx                          # = docker.io/library/nginx:latest
nginx:1.25                     # specific version

# Private registry
registry.razorpay.in/payment-api:v3.1.0
905418385260.dkr.ecr.ap-south-1.amazonaws.com/payment-api:v3.1.0

# Tag an image with a new name
docker tag payment-api:latest \
  registry.razorpay.in/payment-api:v3.1.0

# Push to registry
docker push registry.razorpay.in/payment-api:v3.1.0

# Pull from registry
docker pull registry.razorpay.in/payment-api:v3.1.0

# List local images
docker images
# REPOSITORY    TAG      IMAGE ID       SIZE
# payment-api   v3.1.0   a84f9c2b1d3e   207MB
# nginx         1.25     b72c8a9f4e1d   187MB

# Remove an image
docker rmi payment-api:v3.1.0

# Remove all unused images
docker image prune -a
```

### Inspecting Images

```bash
# Full image metadata
docker image inspect nginx:1.25
# Returns JSON with: layers, exposed ports, environment, entrypoint, labels

# See image layers and sizes
docker history nginx:1.25 --no-trunc

# Check image size
docker images nginx:1.25
# REPOSITORY   TAG    SIZE
# nginx        1.25   187MB

# Scan for vulnerabilities
trivy image nginx:1.25
# Finds CVEs in OS packages and application dependencies

# Analyse layer efficiency
dive nginx:1.25
# Interactive TUI showing each layer content
```

### Image vs Container — Key Differences

| | Image | Container |
|:---|:---|:---|
| State | Static, read-only | Running, has read-write layer |
| Storage | On disk as layers | In memory + thin RW layer |
| Lifetime | Permanent until deleted | Created and destroyed |
| Count | One image | Many containers from one image |
| Modification | Requires rebuilding | Writes go to container RW layer |

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| `pull access denied` | Not logged in to private registry | `docker login registry-hostname` |
| `image not found` | Wrong tag or registry | Check exact image name and tag |
| Large image size | Dev dependencies, wrong base image | Multi-stage build, use alpine base |
| Image has CRITICAL CVEs | Outdated base image or packages | Update base image, run `trivy image` |
| Disk full on build machine | Old images accumulating | `docker image prune -a -f` |

> 💡 **Tip:** Use `docker history image:tag` to understand what is inside an image before running it. Each line shows one Dockerfile instruction and how much space it added. The largest layers are your optimisation targets — usually `RUN npm install` or `RUN apt-get install` instructions.

> 📌 **Remember:** Image layers are immutable and shared. If you have 10 containers all running from `nginx:1.25`, the 187MB image is stored once on disk — not 10 times. Each container only adds a tiny read-write layer for its own changes. This efficiency is a core reason containers are so much faster and cheaper than VMs.

> 🔴 **Common Mistake:** Using `:latest` as the image tag in production. The `latest` tag is mutable — it points to whatever was last pushed with that tag. If a broken build is tagged `latest`, every deployment gets the broken version. Always use an immutable tag like a git commit SHA or semantic version: `payment-api:a84f9c2b` or `payment-api:v3.1.0`.
===
---
term: Container Isolation
slug: container-isolation
cluster: docker
---
The security boundaries that Linux namespaces and cgroups create around a container process, limiting its view of the filesystem, network, processes, and system resources. Container isolation is weaker than VM isolation — all containers share the host kernel.

+++
## Container Isolation — What Separates Containers From Each Other

### What Is Container Isolation in Simple Terms?

Container isolation is the set of boundaries Docker creates around each container process. These boundaries are implemented by the Linux kernel using two technologies: namespaces (which control what the process can see) and cgroups (which control what resources it can use).

The important thing to understand: containers are NOT virtual machines. They share the host kernel. The isolation is real and effective for most purposes, but it is not as complete as VM isolation.

```text
+------------------------------------------+
| Virtual Machine Isolation                |
| Complete OS boundary                     |
| Different kernel per VM                  |
| Kernel exploit in one VM:                |
|   cannot affect other VMs               |
| Escape difficulty: very high             |
+------------------------------------------+

+------------------------------------------+
| Container Isolation                      |
| Namespace + cgroup boundary             |
| Shared kernel                            |
| Kernel exploit:                          |
|   could affect all containers on host   |
| Escape difficulty: moderate              |
| But: more than enough for most workloads |
+------------------------------------------+
```

### The Six Namespaces Docker Uses

```bash
# PID namespace — container has its own process tree
# Container sees PID 1 (nginx), host sees PID 12345
docker exec my-nginx ps aux
# PID 1 = nginx master

ps aux | grep nginx
# PID 12345 = nginx master (same process, different view)

# NET namespace — container has own network interfaces
docker exec my-nginx ip addr
# eth0: 172.17.0.2  <- container sees its own interface

ip addr  # on host
# docker0: 172.17.0.1  <- host sees bridge interface

# MNT namespace — container has own filesystem view
# /etc/nginx/nginx.conf exists in container
# same path does not exist on host

# UTS namespace — container has own hostname
docker exec my-nginx hostname
# a84f9c2b1d3e  <- container ID as hostname

hostname  # on host
# prod-server-01
```

### cgroups — Resource Isolation

```bash
# Set memory and CPU limits
docker run -d \
  --memory=512m \
  --cpus=1.5 \
  payment-api:latest

# Kernel enforces these limits
# Memory exceeded: process killed (OOMKill)
# CPU exceeded: process throttled

# Verify cgroup limits are set
cat /sys/fs/cgroup/memory/docker/$(docker inspect \
  --format '{{.Id}}' payment-api)/memory.limit_in_bytes
# 536870912 = 512MB
```

### Isolation Limitations

```text
What containers DO isolate:
  Filesystem (each container has its own view)
  Network (each container has its own interfaces)
  Processes (containers cannot see each other's processes)
  Hostname (each container has its own hostname)
  Resources (cgroups limit CPU and memory)

What containers do NOT isolate:
  The Linux kernel (shared by all containers)
  Kernel vulnerabilities (affect all containers on host)
  Time (containers share host clock)
  System calls (containers use host kernel syscalls)
```

> ⚠️ **Security:** Container isolation is sufficient for running trusted workloads on a shared host. For running untrusted code (like user-submitted programs), consider stronger isolation: gVisor (Google's container runtime with its own kernel), Kata Containers (lightweight VMs), or Firecracker (microVMs used by AWS Lambda and Fargate). These provide VM-level isolation with container-level startup speed.
===
---
term: Container Lifecycle
slug: container-lifecycle
cluster: docker
---
The sequence of states a Docker container moves through from creation to removal — created, running, paused, stopped, and dead — each triggered by specific Docker CLI commands or container exit events.

+++
## Container Lifecycle — Every State a Container Can Be In

### What Is the Container Lifecycle in Simple Terms?

Every Docker container exists in exactly one state at any moment. Those states have names, and specific commands move a container from one state to another. Understanding this lifecycle is what lets you know the difference between a container that stopped because it finished its work (exit code 0) versus one that crashed (exit code 1) versus one that was killed (exit code 137).

```text
               docker create
                    |
                    v
+------------------------------------------+
| CREATED                                  |
| Container created but process not started|
| docker ps -a shows it, docker ps does not|
+------------------------------------------+
                    |
             docker start
                    |
                    v
+------------------------------------------+
| RUNNING                                  |
| Container process is executing           |
| docker ps shows it                       |
+------------------------------------------+
       |               |              |
  docker pause   docker stop    docker kill
       |           (SIGTERM)      (SIGKILL)
       v               |              |
+----------+           v              v
| PAUSED   |    +------------------+  |
| Process  |    | STOPPED (EXITED) |<-+
| frozen   |    | Process finished |
| SIGSTOP  |    | docker ps -a shows|
+----------+    +------------------+
 docker unpause         |
       |           docker start
       v                |  docker rm
    RUNNING         RUNNING  |  v
                              DELETED
```

### All Five States Explained

```bash
# CREATED — exists but not started
docker create --name my-nginx nginx
docker ps       # not shown (not running)
docker ps -a    # shown with status Created

# RUNNING — process is executing
docker start my-nginx
docker ps       # shown with status Up

# PAUSED — process is frozen (SIGSTOP)
docker pause my-nginx
docker ps       # shown with status Up (Paused)
# Process is suspended — not using CPU
# Memory is preserved — instant resume

# STOPPED (EXITED) — process has ended
docker unpause my-nginx    # resume from paused
docker stop my-nginx       # send SIGTERM
docker ps       # not shown
docker ps -a    # shown with status Exited (0)

# DELETED — container no longer exists
docker rm my-nginx
docker ps -a    # gone completely
```

### Exit Codes — Why a Container Stopped

```bash
# See exit code of a stopped container
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
# NAMES      STATUS
# api        Exited (0) 2 minutes ago    <- clean exit
# worker     Exited (1) 5 minutes ago    <- application error
# processor  Exited (137) 1 minute ago   <- OOMKilled or docker kill

# Decode exit codes:
# 0   = clean exit (batch job finished, intentional stop)
# 1   = generic application error
# 126 = cannot execute (permission denied)
# 127 = command not found
# 137 = SIGKILL (OOMKilled or docker kill)
# 143 = SIGTERM (docker stop or graceful shutdown)

# Check OOMKilled specifically
docker inspect api --format '{{.State.OOMKilled}}'
# true -> exceeded memory limit
# false -> some other cause
```

### Restart Policies and Lifecycle

```bash
# Restart policies affect what happens after STOPPED state:

# no (default) — stays stopped
docker run --restart=no nginx
# Crashes -> stays in EXITED state

# on-failure — restart only on error exit code
docker run --restart=on-failure:5 payment-api
# Exits with code 0 -> stays EXITED
# Exits with code 1 -> restarts (up to 5 times)

# always — always restart
docker run --restart=always nginx
# Any exit -> restart (including clean exit)
# Survives daemon restart (starts on boot)

# unless-stopped — restart unless manually stopped
docker run --restart=unless-stopped trading-engine
# docker stop -> stays stopped (respects manual stop)
# Crash -> restarts
# Daemon restart -> restarts (starts on boot)
```

### Complete Lifecycle Commands

```bash
# Full lifecycle from creation to deletion
docker create --name api nginx         # CREATED
docker start api                       # RUNNING
docker pause api                       # PAUSED
docker unpause api                     # RUNNING
docker stop api                        # STOPPED
docker start api                       # RUNNING again
docker kill api                        # STOPPED (SIGKILL)
docker rm api                          # DELETED

# Shortcut: run = create + start
docker run -d --name api nginx         # RUNNING directly

# Shortcut: rm -f = kill + rm
docker rm -f api                       # DELETED directly
```

> 💡 **Tip:** Use `docker events` to watch container lifecycle events in real time. It shows every state transition with a timestamp — useful for understanding why a container keeps restarting or when exactly it crashed.

> 📌 **Remember:** `docker stop` sends SIGTERM and waits 10 seconds for a clean exit before sending SIGKILL. `docker kill` sends SIGKILL immediately. Applications that handle SIGTERM (flush buffers, close connections, finish in-flight requests) need `docker stop` — not `docker kill` — to shut down cleanly.
===
---
term: Container Registry
slug: container-registry
cluster: docker
---
A service that stores and distributes Docker images. The registry serves as the central repository from which developers push built images and deployment systems pull them to create containers.

+++
## Container Registry — The Central Store for Docker Images

### What Is a Container Registry in Simple Terms?

A container registry is a storage and distribution system for Docker images — like npm is for JavaScript packages or PyPI is for Python packages. You build an image on your laptop, push it to a registry, and your production servers pull it from the same registry to run containers.

Without a registry, you would have to copy image files between machines manually. With a registry, every developer and every server pulls from the same source of truth.

```text
+------------------------------------------+
| Developer Laptop                         |
| docker build -t payment-api:v3.1.0 .     |
| docker push registry.razorpay.in/...     |
+------------------------------------------+
                    |
                    | push
                    v
+------------------------------------------+
| Container Registry                       |
| registry.razorpay.in                     |
| Stores: payment-api:v3.1.0              |
|         payment-api:v3.0.0 (old version) |
|         nginx:1.25                       |
+------------------------------------------+
                    |
                    | pull
                    v
+------------------------------------------+
| Production Server / Kubernetes Node      |
| docker pull registry.razorpay.in/...     |
| docker run payment-api:v3.1.0            |
+------------------------------------------+
```

### Types of Container Registries

```text
+------------------------------------------+
| Public Registries                        |
|                                          |
| Docker Hub (hub.docker.com)              |
|   Default registry for docker pull       |
|   Free public images, rate limited pulls |
|   docker pull nginx = Docker Hub         |
|                                          |
| GitHub Container Registry (ghcr.io)      |
|   Integrated with GitHub Actions         |
|   Free for public repos                  |
|                                          |
| Google Container Registry (gcr.io)       |
|   Public Google images (distroless)      |
+------------------------------------------+

+------------------------------------------+
| Private Registries (production use)      |
|                                          |
| AWS ECR (Elastic Container Registry)     |
|   Best choice for AWS-based infrastructure|
|   IAM-based authentication               |
|   Lifecycle policies for old images      |
|                                          |
| GCP Artifact Registry                    |
|   Best choice for GCP infrastructure     |
|                                          |
| Azure Container Registry (ACR)           |
|   Best choice for Azure infrastructure   |
|                                          |
| Harbor (self-hosted, open source)        |
|   Run your own registry on-premises      |
|   Vulnerability scanning built in        |
+------------------------------------------+
```

### Image Naming and Registry URLs

```bash
# Full image reference format:
# [registry-hostname/][namespace/]repository[:tag][@digest]

# Docker Hub (default registry — hostname is optional)
nginx                              # = docker.io/library/nginx:latest
nginx:1.25                         # = docker.io/library/nginx:1.25
myusername/myapp:v1.0              # = docker.io/myusername/myapp:v1.0

# AWS ECR
905418385260.dkr.ecr.ap-south-1.amazonaws.com/payment-api:v3.1.0
# Format: ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/REPOSITORY:TAG

# GitHub Container Registry
ghcr.io/myorg/payment-api:v3.1.0

# Self-hosted registry
registry.razorpay.in/payment-api:v3.1.0
```

### Working With Registries

```bash
# Authenticate to Docker Hub
docker login
# Username: myusername
# Password: mypassword
# Credentials stored at ~/.docker/config.json

# Authenticate to AWS ECR
aws ecr get-login-password --region ap-south-1 | \
  docker login \
  --username AWS \
  --password-stdin \
  905418385260.dkr.ecr.ap-south-1.amazonaws.com
# ECR uses temporary tokens — must re-authenticate every 12 hours

# Authenticate to a private registry
docker login registry.razorpay.in

# Push an image to a registry
docker build -t payment-api:v3.1.0 .
docker tag payment-api:v3.1.0 \
  registry.razorpay.in/payment-api:v3.1.0
docker push registry.razorpay.in/payment-api:v3.1.0

# Pull an image from a registry
docker pull registry.razorpay.in/payment-api:v3.1.0

# Pull without running
docker pull nginx:1.25

# List tags for an image in a registry
# (Registry API — not a built-in docker command)
curl https://registry.razorpay.in/v2/payment-api/tags/list
```

### Docker Hub Rate Limits

```bash
# Docker Hub limits anonymous pulls:
# Anonymous: 100 pulls per 6 hours per IP
# Free account: 200 pulls per 6 hours
# Pro account: unlimited

# On shared build servers (GitHub Actions, Jenkins), many builds
# hit the same rate limit — causing pull failures

# Fix 1: Authenticate to Docker Hub in CI
- name: Login to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}

# Fix 2: Use a registry mirror to cache Docker Hub images
# Configure in /etc/docker/daemon.json:
{
  "registry-mirrors": ["https://mirror.gcr.io"]
}
# Google's mirror has no rate limits for Docker Hub images
```

### ECR Lifecycle Policies

Without lifecycle policies, old images accumulate in ECR forever, increasing storage costs:

```json
// ECR lifecycle policy — keep only last 10 images per tag
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 tagged images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["v"],
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Remove untagged images after 1 day",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 1
      },
      "action": { "type": "expire" }
    }
  ]
}
```

```bash
# Apply the lifecycle policy
aws ecr put-lifecycle-policy \
  --repository-name payment-api \
  --lifecycle-policy-text file://lifecycle-policy.json \
  --region ap-south-1
```

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| `pull access denied` | Not authenticated | `docker login registry-hostname` |
| `unauthorized: authentication required` | Token expired (ECR) | Re-run `aws ecr get-login-password` |
| `toomanyrequests: Rate exceeded` | Docker Hub rate limit | Authenticate to Docker Hub or use a mirror |
| `manifest unknown` | Image tag does not exist | Check exact tag name in registry |
| Slow pulls in CI | Images not cached | Use registry-side caching or pull through cache |

> 💡 **Tip:** In GitHub Actions, authenticate to Docker Hub even for public image pulls. Authenticated pulls get 200 pulls per 6 hours per account versus 100 per 6 hours per IP address. On shared GitHub-hosted runners where many organisations share IP addresses, unauthenticated pulls frequently hit rate limits.

> 📌 **Remember:** Every image you push to a public Docker Hub repository is publicly accessible forever (unless you delete it). If you accidentally push an image containing secrets, rotate the secrets immediately — anyone who pulled that image before deletion has a copy with your credentials.

> ⚠️ **Security:** Use private registries for all production images. Public repositories expose your image layers (and any accidentally included secrets) to the entire internet. AWS ECR, GCP Artifact Registry, and self-hosted Harbor all provide private repositories with IAM-based access control.
===
---
term: Container Runtime Interface
slug: container-runtime-interface
cluster: docker
---
A Kubernetes plugin interface that defines how Kubernetes communicates with container runtimes. CRI allows Kubernetes to work with containerd, CRI-O, and other runtimes — and explains why Kubernetes deprecated Docker as a runtime in version 1.24.

+++
## Container Runtime Interface — How Kubernetes Runs Containers

### What Is the Container Runtime Interface in Simple Terms?

Kubernetes does not run containers directly — it delegates that work to a container runtime via a standard API called the Container Runtime Interface (CRI). Any runtime that implements CRI can work with Kubernetes — containerd, CRI-O, and others.

This is why Kubernetes deprecated Docker in version 1.24. Docker was not CRI-compliant. Kubernetes used a special adapter called the Docker shim to bridge Docker and CRI. When Kubernetes removed the shim, it switched to containerd directly — which is faster, simpler, and was always the actual engine doing the work anyway.

```text
Before Kubernetes 1.24:
  kubelet -> Docker shim -> Docker daemon -> containerd -> runc
                 ^
                 | extra layer, maintained by Kubernetes team

After Kubernetes 1.24:
  kubelet -> CRI -> containerd -> runc
             ^
             | clean interface, much simpler
```

### What This Means for You

```text
If you are a developer:
  Almost nothing changes.
  Images built with Docker still work perfectly.
  Docker images ARE OCI images — containerd runs them.
  docker build, docker push still work.
  Only the runtime on Kubernetes nodes changed.

If you are running Kubernetes:
  Kubernetes 1.24+: use containerd, not Docker
  Check runtime on your nodes:
  kubectl get nodes -o wide
  # Container Runtime: containerd://1.7.8
  # <- containerd is the runtime, not docker
```

### CRI Implementations

```text
containerd (most common):
  Created by Docker, donated to CNCF
  Default runtime for most Kubernetes distributions
  Powers: EKS, GKE, AKS, kubeadm clusters
  Docker images work natively

CRI-O:
  Designed specifically for Kubernetes
  Minimal footprint
  Used by: OpenShift, some kubeadm clusters
  Docker images work natively

gVisor (sandboxed runtime):
  Google's container runtime with its own kernel
  VM-level isolation with container speed
  Used for: untrusted workloads, multi-tenant

Kata Containers:
  Lightweight VMs that look like containers
  True VM isolation via hardware virtualization
  Used for: strict compliance requirements
```

### Checking Your Runtime

```bash
# On a Kubernetes node
kubectl get nodes -o wide
# CONTAINER-RUNTIME
# containerd://1.7.8

# Check containerd directly on the node
sudo ctr version
ctr containers list

# crictl — CRI-compatible kubectl for node debugging
crictl ps
crictl images
crictl logs container-id
```

> 📌 **Remember:** The Docker deprecation in Kubernetes does not affect your workflow as a developer. You still build images with Docker, push to registries, and pull them in Kubernetes. The change was only on the Kubernetes node side — containerd runs your Docker images directly without needing Docker installed on the node.
===
---
term: Docker BuildKit
slug: docker-buildkit
cluster: docker
---
The modern Docker build engine that replaces the legacy builder with parallel layer building, better caching, secret mounts, SSH agent forwarding, and multi-platform builds. Enabled by default in Docker 23+.

+++
## Docker BuildKit — The Modern Build Engine

### What Is Docker BuildKit in Simple Terms?

BuildKit is the new build engine that replaced Docker's original build system. It builds faster (parallel execution), produces smaller images (better cache management), handles secrets safely (secret mounts that never appear in layers), and supports building for multiple CPU architectures from a single machine.

If you are on Docker 23+ it is already on by default. On older versions you enable it with one environment variable.

```text
Legacy builder:             BuildKit:
Layer 1 builds              Layer 1 builds
Layer 2 builds              Layer 2 builds   <- parallel
Layer 3 builds              Layer 3 builds   <- parallel
Layer 4 builds              Layer 4 builds
Total: 4 minutes            Total: 2.5 minutes
```

### Enabling BuildKit

```bash
# Enable for a single build
DOCKER_BUILDKIT=1 docker build .

# Enable permanently (add to ~/.bashrc or ~/.zshrc)
export DOCKER_BUILDKIT=1

# Enable in daemon config (for all users on this host)
# /etc/docker/daemon.json
{ "features": { "buildkit": true } }

# Docker 23+ — already enabled by default
docker build .    # uses BuildKit automatically

# Use docker buildx (always uses BuildKit)
docker buildx build .
```

### BuildKit Features

**Secret mounts — build-time secrets that never appear in layers:**
```dockerfile
# syntax=docker/dockerfile:1

RUN --mount=type=secret,id=github_token \
    GITHUB_TOKEN=$(cat /run/secrets/github_token) \
    npm install --registry https://npm.pkg.github.com
# Token never stored in any layer
```

```bash
docker buildx build \
  --secret id=github_token,src=$HOME/.secrets/github-token \
  -t myapp:latest .
```

**Cache mounts — package manager caches between builds:**
```dockerfile
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
# npm cache reused between builds, NOT in the image
```

**SSH mounts — access private repos during build:**
```dockerfile
RUN --mount=type=ssh \
    git clone git@github.com:myorg/private-repo.git
```
```bash
docker buildx build --ssh default=$SSH_AUTH_SOCK .
```

**Multi-platform builds:**
```bash
# Build for both AMD64 and ARM64
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t registry.razorpay.in/payment-api:v3.1.0 .
# One command produces images for both architectures
# Docker pushes a manifest list — clients pull the right arch automatically
```

### BuildKit Syntax Header

```dockerfile
# syntax=docker/dockerfile:1
# This line at the top unlocks all BuildKit features
# Without it, secret mounts and cache mounts are not available

FROM node:20-alpine
# ... rest of Dockerfile
```

### Inline Build Cache

```bash
# Export cache to registry (share cache between CI runs)
docker buildx build \
  --cache-from type=registry,ref=registry.razorpay.in/payment-api:cache \
  --cache-to type=registry,ref=registry.razorpay.in/payment-api:cache,mode=max \
  --push \
  -t registry.razorpay.in/payment-api:v3.1.0 .

# GitHub Actions cache (simpler)
docker buildx build \
  --cache-from type=gha \
  --cache-to type=gha,mode=max \
  .
```

> 💡 **Tip:** Always add `# syntax=docker/dockerfile:1` as the first line of Dockerfiles that use any BuildKit features (secret mounts, cache mounts, SSH mounts). Without this header, Docker may use the legacy parser and ignore BuildKit-specific syntax.

> 📌 **Remember:** Secret mounts (`--mount=type=secret`) are the correct way to use API keys, GitHub tokens, and SSH keys during builds. They are completely invisible in the final image and in `docker history`. There is no excuse for putting build-time credentials in ENV or ARG instructions when BuildKit secret mounts are available.
===
---
term: Docker Buildx
slug: docker-buildx
cluster: docker
---
A Docker CLI plugin that extends docker build with BuildKit features including multi-platform image building, advanced cache management, and parallel builds. Buildx enables building images for linux/amd64, linux/arm64, and other architectures from a single machine.

+++
## Docker Buildx — Advanced Building With Multi-Platform Support

### What Is Docker Buildx in Simple Terms?

Buildx is the advanced Docker build tool that exposes all BuildKit features through the CLI. The most useful feature is multi-platform building — you can build an image for both x86 (Intel/AMD) and ARM64 (Apple M1/M2, AWS Graviton) from a single command on a single machine, and Docker publishes a manifest that automatically serves the right architecture to each platform.

```bash
# Regular docker build — one platform
docker build -t payment-api:v3.1.0 .
# Builds for your current machine's architecture only

# Docker buildx — multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.razorpay.in/payment-api:v3.1.0 \
  --push .
# Builds for both architectures
# Pushes a manifest list that serves the right image per platform
# AWS Graviton instances automatically get the arm64 image
# Standard x86 servers automatically get the amd64 image
```

### Setting Up Buildx

```bash
# buildx is included with Docker Desktop and Docker Engine 20.10+
docker buildx version
# github.com/docker/buildx v0.12.0

# Create a new builder (for multi-platform support)
docker buildx create \
  --name multiarch-builder \
  --driver docker-container \
  --use

# Inspect the builder
docker buildx inspect --bootstrap
# Shows: supported platforms: linux/amd64, linux/arm64, linux/arm/v7...

# List all builders
docker buildx ls

# Use a specific builder
docker buildx use multiarch-builder
```

### Multi-Platform Build in GitHub Actions

```yaml
* name: Set up QEMU (for cross-platform emulation)
  uses: docker/setup-qemu-action@v3

* name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

* name: Build and push multi-platform
  uses: docker/build-push-action@v5
  with:
    platforms: linux/amd64,linux/arm64
    push: true
    tags: registry.razorpay.in/payment-api:v3.1.0
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### BuildKit Features Through Buildx

```bash
# Secret mounts
docker buildx build \
  --secret id=github_token,src=$HOME/.secrets/github-token \
  -t myapp:latest .

# SSH mounts for private repos
docker buildx build \
  --ssh default=$SSH_AUTH_SOCK \
  -t myapp:latest .

# Registry cache export
docker buildx build \
  --cache-from type=registry,ref=registry.razorpay.in/payment-api:cache \
  --cache-to type=registry,ref=registry.razorpay.in/payment-api:cache,mode=max \
  -t registry.razorpay.in/payment-api:v3.1.0 \
  --push .

# Bake — build multiple images in parallel from a config file
docker buildx bake
# Uses docker-bake.hcl or docker-compose.yml to define build targets
```

> 💡 **Tip:** Always use `docker buildx build` in CI/CD pipelines instead of `docker build`. Buildx gives you better cache support (cache-from/cache-to with registry), multi-platform capability when needed, and all BuildKit features like secret mounts. The commands are nearly identical — just add `buildx` after `docker`.
===
---
term: Docker Compose
slug: docker-compose
cluster: docker
---
A tool for defining and running multi-container Docker applications using a YAML file. A single docker compose up command creates and starts all services, networks, and volumes defined in the compose file.

+++
## Docker Compose — One Command to Run Your Entire Application Stack

### What Is Docker Compose in Simple Terms?

Docker Compose solves the problem of running multi-container applications. A real application is never just one container — it needs a web server, a database, a cache, and maybe a message queue. Without Compose, you would start each container separately with individual `docker run` commands, manage their networks manually, and remember all the flags and configuration every time.

With Docker Compose, you write one YAML file that describes your entire application stack — what containers to run, how they connect, where data is stored — and a single `docker compose up` command starts everything at once. One command to start, one command to stop, one file to understand the whole application.

```text
+------------------------------------------+
| docker-compose.yml                       |
|                                          |
| services:                                |
|   api:          <- payment API container |
|   postgres:     <- database container    |
|   redis:        <- cache container       |
|                                          |
| networks:                                |
|   app-network:  <- how they connect      |
|                                          |
| volumes:                                 |
|   postgres-data: <- where data persists  |
+------------------------------------------+
         |
         | docker compose up -d
         v
+------------------------------------------+
| Three containers running                 |
| All on app-network (DNS works)           |
| Data persisted in postgres-data volume   |
| api reaches postgres by name: postgres   |
+------------------------------------------+
```

### A Complete docker-compose.yml Example

```yaml
version: "3.8"

services:

  payment-api:
    image: registry.razorpay.in/payment-api:v3.1.0
    ports:
      * "8080:8080"               # host:container
    environment:
      NODE_ENV: production
      DB_HOST: postgres           # use service name as hostname
      REDIS_HOST: redis
    depends_on:
      postgres:
        condition: service_healthy  # wait for postgres to be ready
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: payments
      POSTGRES_USER: api_user
      POSTGRES_PASSWORD: secret
    volumes:
      * postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U api_user -d payments"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    volumes:
      * redis-data:/data

volumes:
  postgres-data:    # Docker creates and manages this
  redis-data:
```

### Essential Compose Commands

```bash
# Start all services in the background
docker compose up -d

# Start and rebuild images first
docker compose up -d --build

# View status of all services
docker compose ps
# NAME          STATUS          PORTS
# payment-api   Up 5 minutes    0.0.0.0:8080->8080/tcp
# postgres      Up 5 minutes (healthy)
# redis         Up 5 minutes

# View logs from all services
docker compose logs

# Follow logs from a specific service
docker compose logs -f payment-api

# Run a command in a running service
docker compose exec postgres psql -U api_user

# Stop and remove containers (keeps volumes = keeps data)
docker compose down

# Stop and remove containers AND volumes (DELETES ALL DATA)
docker compose down -v
# WARNING: This permanently deletes all volume data

# Restart a specific service
docker compose restart payment-api

# Scale a service to multiple instances
docker compose up -d --scale payment-api=3

# Pull latest images for all services
docker compose pull

# Build images that have a build context
docker compose build

# See resource usage
docker compose top
```

### Service Discovery in Compose

Docker Compose automatically creates a user-defined bridge network for the project. Every service can reach every other service using the service name as the hostname:

```yaml
services:
  api:
    environment:
      DB_HOST: postgres     # reaches the postgres service
      REDIS_HOST: redis     # reaches the redis service
      AMQP_HOST: rabbitmq   # reaches rabbitmq
```

```bash
# Verify from inside the api container
docker compose exec api ping postgres
# PING postgres (172.20.0.3)
# Service names are DNS hostnames automatically
```

### Compose v1 vs Compose v2

```bash
# Compose v1 (old — separate binary)
docker-compose up   # uses docker-compose command

# Compose v2 (current — built into Docker CLI)
docker compose up   # uses docker compose command (space not hyphen)

# Check your version
docker compose version
# Docker Compose version v2.23.0

# Always use v2 (docker compose) on modern systems
# The compose file format is identical between versions
```

### Environment Variables and Secrets

```bash
# .env file — loaded automatically by Compose
# Add to .gitignore — never commit secrets
DB_PASSWORD=supersecret
API_KEY=abc123
NODE_ENV=production

# Reference in docker-compose.yml
services:
  api:
    environment:
      DB_PASSWORD: ${DB_PASSWORD}   # from .env file
      API_KEY: ${API_KEY}

# Verify variables are loaded correctly
docker compose config
# Shows fully resolved compose file with all substitutions applied
```

### Common Mistakes

| Mistake | Consequence | Fix |
|:---|:---|:---|
| `docker compose down -v` carelessly | All database data deleted permanently | Know what `-v` does — only use intentionally |
| No `depends_on` with health checks | API crashes because DB not ready | Add `condition: service_healthy` with healthcheck |
| Hardcoding secrets in compose file | Secrets committed to git | Use `.env` file (in `.gitignore`) with `${VAR}` |
| No resource limits | One service starves others | Always set `deploy.resources.limits` |
| Using `container_name` with scaling | Name conflict when scaling | Remove `container_name` for scalable services |

> 💡 **Tip:** Run `docker compose config` to see the fully resolved compose file with all variable substitutions applied. This is the fastest way to verify your `.env` file is being read correctly and that all service configurations look exactly as expected before starting the stack.

> 📌 **Remember:** `docker compose down` keeps your volumes and data. `docker compose down -v` deletes your volumes and all data inside them permanently. This is the most common cause of accidental data loss with Docker Compose. Know exactly which flag you are using.

> 🔴 **Common Mistake:** Using `depends_on` without the `condition: service_healthy` clause. Basic `depends_on: postgres` only waits for the container to start — not for PostgreSQL to be ready to accept connections. PostgreSQL takes 2-5 seconds to initialise after container start. Without the health check condition, your API will try to connect before the database is ready and crash.

> ⚠️ **Security:** Never put secrets directly in docker-compose.yml — they end up in version control. Use a `.env` file for local development and a proper secret manager (AWS Secrets Manager, HashiCorp Vault) for production. The `.env` file must be in your `.gitignore` from day one.
===
---
term: Docker Compose vs Kubernetes
slug: docker-compose-vs-kubernetes
cluster: docker
---
A comparison of two container orchestration approaches. Compose runs multi-container apps on a single host and suits small teams and local development. Kubernetes orchestrates containers across multiple hosts with self-healing, auto-scaling, and rolling deployments.

+++
## Docker Compose vs Kubernetes — Choosing the Right Tool

### The Simple Answer First

Docker Compose runs your application on one server. Kubernetes runs your application across many servers. If you have one server and 5 services, use Compose. If you have traffic that exceeds what one server can handle, need automatic recovery from server failures, or need to scale services independently — use Kubernetes.

```text
Docker Compose:
  One file, one server, one command
  Perfect for: local dev, small teams, simple deployments
  Not for: multi-server, auto-scaling, high availability

Kubernetes:
  Many files, many servers, complex setup
  Perfect for: production at scale, HA requirements
  Not for: simple single-server apps (massive overkill)
```

### Feature Comparison

| Feature | Docker Compose | Kubernetes |
|:---|:---|:---|
| Multi-host | No — single host only | Yes — core feature |
| Self-healing | No — manual restart | Yes — automatic pod replacement |
| Rolling updates (zero downtime) | Manual workaround | Built-in Deployment strategy |
| Auto-scaling | No | Yes — HPA scales pods automatically |
| Load balancing | No built-in | Yes — Service object |
| Storage orchestration | Named volumes only | PersistentVolumeClaim, StorageClass |
| Configuration management | env files, secrets key | ConfigMap, Secret objects |
| Setup complexity | Very low (one YAML) | High (many concepts to learn) |
| Operational cost | Very low | Significant |
| Good for local dev | Excellent | Possible but complex |

### When to Choose Compose

```text
Choose Docker Compose when:
  Team size: 1-10 engineers
  Infrastructure: single server or a few servers
  Traffic: predictable, fits on one host
  Services: 3-15 services
  Downtime tolerance: brief downtime acceptable during updates
  Examples:
    Internal tools (admin panels, dashboards)
    Staging/preview environments
    Small SaaS with < 1000 users
    Microservices that comfortably run on one EC2 instance
```

### When to Choose Kubernetes

```text
Choose Kubernetes when:
  Traffic: exceeds single server capacity
  Availability: zero-downtime deployments required
  Scale: need to scale services independently
  Reliability: must survive server failures automatically
  Team: dedicated DevOps/platform team available
  Examples:
    Swiggy order processing (spikes at meal times)
    Razorpay payment APIs (must never be down)
    Hotstar streaming (millions of concurrent users)
    Any service where downtime = lost revenue
```

### Migration Path: Compose to Kubernetes

```bash
# Kompose tool converts docker-compose.yml to Kubernetes manifests
brew install kompose

kompose convert
# Creates: deployment.yaml, service.yaml for each service
# Good starting point — always review and refine the output

# Docker Compose concepts map to Kubernetes:
# service         -> Deployment + Service
# volumes         -> PersistentVolumeClaim
# networks        -> automatic (Kubernetes has flat networking)
# depends_on      -> initContainers or readiness probes
# environment     -> env: in pod spec or ConfigMap
# secrets key     -> Secret object
# deploy.resources -> resources.requests and resources.limits
```

> 💡 **Tip:** Start with Docker Compose. It is dramatically simpler and gets you to production faster. Move to Kubernetes when you have a specific requirement that Compose cannot meet — multi-host scaling, zero-downtime rolling updates, or automatic self-healing. Premature Kubernetes adoption is one of the most common causes of over-engineered infrastructure at early-stage companies.

> 📌 **Remember:** Using Kubernetes does not automatically make your application more reliable. Kubernetes provides the primitives — your team still needs to configure health checks, resource limits, pod disruption budgets, and proper deployment strategies to actually get the reliability benefits. A badly configured Kubernetes deployment is less reliable than a well-configured Compose setup.
===
---
term: Docker Content Trust
slug: docker-content-trust
cluster: docker
---
A Docker security feature that enables cryptographic signing and verification of images using Notary. When enabled, Docker refuses to pull or run images that have not been signed by a trusted key — protecting against image tampering in transit.

+++
## Docker Content Trust — Cryptographic Image Verification

### What Is Docker Content Trust in Simple Terms?

When you pull an image from a registry, how do you know it was not modified in transit? Docker Content Trust (DCT) uses cryptographic signatures to guarantee that the image you pull is exactly the image the publisher signed — nobody tampered with it between publishing and pulling.

```text
Without DCT:
  Publisher pushes: nginx:1.25 (legitimate)
  Attacker modifies: nginx:1.25 in registry (malicious)
  You pull: nginx:1.25 (malicious version)
  No warning — looks exactly the same

With DCT:
  Publisher signs: nginx:1.25 with private key
  Attacker modifies: nginx:1.25 in registry
  You pull: nginx:1.25
  DCT verifies signature -> MISMATCH -> pull REJECTED
  Attack prevented
```

### Enabling Docker Content Trust

```bash
# Enable for a single command
DOCKER_CONTENT_TRUST=1 docker pull nginx:1.25

# Enable permanently (add to ~/.bashrc)
export DOCKER_CONTENT_TRUST=1

# Verify it works
docker pull nginx:1.25
# Pull (1/1): nginx:1.25@sha256:...
# docker.io/library/nginx:1.25: The image is signed

# Try to pull an unsigned image
docker pull some-unsigned-image:latest
# Error: remote trust data does not exist for docker.io/...
# Unsigned images are rejected when DCT is enabled
```

### Signing Your Own Images

```bash
# Generate signing keys (first time only)
docker trust key generate myteam

# Sign and push an image
DOCKER_CONTENT_TRUST=1 docker push registry.razorpay.in/payment-api:v3.1.0
# Image automatically signed on push when DCT is enabled

# Verify image signature
docker trust inspect registry.razorpay.in/payment-api:v3.1.0
# Shows: who signed it, when, and the key fingerprint

# Add another signer (for team environments)
docker trust signer add --key teammate-key.pub teammate \
  registry.razorpay.in/payment-api
```

### Modern Alternative — Cosign / Sigstore

```bash
# Cosign is the modern replacement for DCT
# Part of the Sigstore project (backed by Google, Red Hat, GitHub)

# Install cosign
brew install cosign

# Sign an image (uses keyless signing with OIDC)
cosign sign registry.razorpay.in/payment-api:v3.1.0

# Verify signature
cosign verify registry.razorpay.in/payment-api:v3.1.0

# Cosign advantages over DCT:
# Keyless signing via OIDC (no key management)
# Works with any OCI-compatible registry
# Better integration with Kubernetes admission controllers
```

> 📌 **Remember:** Docker Content Trust only works with image tags — not digests. If you pull by digest (`image@sha256:...`), you are already guaranteed the exact content — DCT adds signature verification on top of that for tags which can be overwritten.
===
---
term: Docker Context
slug: docker-context
cluster: docker
---
The set of files and directories sent to the Docker daemon when building an image. Docker reads everything in the build context directory and sends it to the daemon — making a small, well-scoped context essential for fast builds.

+++
## Docker Context — What Gets Sent to the Daemon During Build

### What Is the Docker Build Context in Simple Terms?

When you run `docker build .`, the `.` is the build context — it tells Docker which directory to use as the source of files for the build. Docker reads everything in that directory (except what is in `.dockerignore`) and sends the entire content to the Docker daemon before a single Dockerfile instruction is executed.

This means if your project directory contains a `node_modules` folder with 500MB of packages, Docker sends 500MB to the daemon even if you never use those files in the Dockerfile. A large build context is one of the most common causes of slow Docker builds.

```text
+------------------------------------------+
| Your project directory (build context)   |
|                                          |
| /src/         <- your source code        |
| /node_modules/<- 500MB of packages       |
| /.git/        <- git history             |
| /tests/       <- test files              |
| /.env         <- secrets!               |
+------------------------------------------+
         |
         | docker build .
         | Sends EVERYTHING to daemon
         v
+------------------------------------------+
| Docker Daemon                            |
| Receives entire context (1.2GB)          |
| Then starts executing Dockerfile         |
+------------------------------------------+

With .dockerignore:
+------------------------------------------+
| /src/         <- your source code        |
+------------------------------------------+
         |
         | docker build .
         | Sends only what is not ignored (2MB)
         v
+------------------------------------------+
| Docker Daemon receives 2MB not 1.2GB     |
| Build starts in seconds not minutes      |
+------------------------------------------+
```

### Measuring Build Context Size

```bash
# The first line of docker build output shows context size
docker build .
# Sending build context to Docker daemon  1.2GB
# <- 1.2GB sent before a single instruction runs

# With .dockerignore:
docker build .
# Sending build context to Docker daemon  2.3MB
# <- 2.3MB — 520x reduction

# Why context size matters:
# 1.2GB context on a local network: ~5-10 seconds
# 1.2GB context on remote build server: 30-60 seconds
# 2.3MB context: < 1 second in either case
```

### The .dockerignore File

```text
# .dockerignore — same syntax as .gitignore

# Node.js
node_modules/
npm-debug.log
.npm/
.yarn/

# Build output (built inside container, not copied from host)
dist/
build/
.next/
out/

# Version control
.git/
.gitignore
.gitattributes

# Environment files — NEVER copy secrets into images
.env
.env.*
!.env.example

# Development tools
.vscode/
.idea/
*.swp
*.swo

# Tests
coverage/
.nyc_output/
__tests__/
*.test.ts
*.spec.ts
*.test.js
*.spec.js

# Docker files
Dockerfile
Dockerfile.*
docker-compose.yml
docker-compose.*.yml

# Documentation
docs/
*.md
README.md

# macOS
.DS_Store

# Python
__pycache__/
*.pyc
*.pyo
.pytest_cache/
venv/
.venv/
```

### Using a Different Build Context

```bash
# Use current directory as context (most common)
docker build .

# Use a specific directory as context
docker build /path/to/project

# Use a different Dockerfile with same context
docker build -f Dockerfile.prod .

# Use a different Dockerfile AND different context
docker build -f /path/to/Dockerfile /path/to/context

# Build from a Git URL (context is the repository)
docker build https://github.com/myorg/myrepo.git#main
# Docker clones the repo and uses it as the build context
# Useful for building without needing the code locally

# Build from stdin (no context — no COPY instructions possible)
docker build - < Dockerfile
# or
cat Dockerfile | docker build -
```

### Context vs .dockerignore vs COPY

```text
Three levels of file inclusion:

1. Build context — what directory docker build uses
   (controlled by the path argument in docker build .)

2. .dockerignore — which files WITHIN context are excluded
   (reduces what is sent to the daemon)

3. COPY instruction — which files from context go INTO the image
   (controls which context files end up in a layer)

Example:
Project has: src/, tests/, node_modules/, .env

.dockerignore excludes: node_modules/, .env, tests/
Context sent to daemon: src/ only

Dockerfile:
  COPY src/ /app/src/   <- copies src into image
  COPY . .              <- would copy only src/ (tests/ excluded by .dockerignore)
```

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| Build very slow even with cached layers | Large build context | Add `.dockerignore` to exclude `node_modules`, `.git`, build artifacts |
| `COPY . .` copies unwanted files | No `.dockerignore` | Create `.dockerignore` with exclusions |
| Secrets accidentally in image | `.env` not in `.dockerignore` | Add `.env*` to `.dockerignore` and rebuild |
| `COPY` fails with `not found` | File excluded by `.dockerignore` | Remove exclusion or use specific COPY instead of `COPY . .` |

> 💡 **Tip:** Create a `.dockerignore` file as the very first thing in every new project — before you write a single Dockerfile instruction. It is much easier to add it at the start than to debug why your builds are slow or why secrets ended up in an image layer six months later.

> 🔴 **Common Mistake:** Thinking that `.dockerignore` controls what ends up in the image. It does not — it controls what is sent to the daemon. To control what ends up in an image layer, use specific `COPY src/ /app/src/` instructions instead of `COPY . .`. Both are needed for a correct setup: `.dockerignore` for build speed, specific COPY for image content.
===
---
term: Docker Daemon
slug: docker-daemon
cluster: docker
---
The background service (dockerd) that manages Docker objects — images, containers, networks, and volumes. The Docker CLI communicates with the daemon via a REST API over a Unix socket at /var/run/docker.sock.

+++
## Docker Daemon — The Engine Behind Every Docker Command

### What Is the Docker Daemon in Simple Terms?

The Docker daemon (dockerd) is the background service that does all the actual work in Docker. When you type `docker run nginx`, the Docker CLI sends a request to the daemon. The daemon pulls the image, creates the container, sets up networking, and starts the process. The CLI is just a client that talks to the daemon.

Think of the daemon as a server that manages your container infrastructure. The CLI is the client that sends it commands. They communicate through a socket file on the host filesystem.

```text
+------------------------------------------+
| You type: docker run nginx               |
+------------------------------------------+
                    |
          REST API request
          POST /v1.43/containers/create
                    |
                    v
+------------------------------------------+
| dockerd (Docker Daemon)                  |
|                                          |
| Receives the request                     |
| Checks: is nginx image local?            |
| If not: pulls from Docker Hub            |
| Creates container config                 |
| Calls containerd to start container      |
| Sets up network and volumes              |
| Returns container ID                     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| containerd -> runc -> nginx process      |
+------------------------------------------+
```

### The Docker Socket — /var/run/docker.sock

The Docker CLI communicates with the daemon through a Unix socket at `/var/run/docker.sock`. This socket is the API endpoint for all Docker operations.

```bash
# The socket file
ls -la /var/run/docker.sock
# srw-rw---- 1 root docker 0 Jan 15 09:00 /var/run/docker.sock
# Only root and docker group members can use it

# See the actual REST API calls your commands make
curl --unix-socket /var/run/docker.sock http://localhost/v1.43/containers/json
# Returns JSON list of running containers — same as docker ps

curl --unix-socket /var/run/docker.sock \
  -X POST http://localhost/v1.43/containers/create \
  -H 'Content-Type: application/json' \
  -d '{"Image":"nginx"}'
# Creates a container — same as docker create nginx
```

### Daemon Configuration

```json
// /etc/docker/daemon.json — daemon configuration file
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "5"
  },
  "storage-driver": "overlay2",
  "live-restore": true,
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 64000,
      "Soft": 64000
    }
  },
  "features": {
    "buildkit": true
  }
}
```

```bash
# Manage the daemon with systemctl
sudo systemctl status docker    # Check if running
sudo systemctl start docker     # Start the daemon
sudo systemctl stop docker      # Stop the daemon
sudo systemctl restart docker   # Restart (kills containers without live-restore)
sudo systemctl reload docker    # Reload config without restart

# View daemon logs
sudo journalctl -u docker.service -f

# Validate daemon configuration before applying
dockerd --validate
# If valid: configuration OK
# If not: shows the error in daemon.json

# Daemon info
docker info
# Shows: runtime, storage driver, logging driver, cgroup driver,
# number of containers, images, CPU/memory available
```

### The Daemon's Relationship with containerd and runc

```text
dockerd  -> manages Docker API, images, networks, volumes
  |         delegates container lifecycle to:
  v
containerd -> manages container lifecycle (start, stop, pause)
  |           creates OCI bundles, delegates execution to:
  v
runc     -> creates Linux namespaces + cgroups, starts process
             exits immediately after container process starts
```

This three-layer architecture is why Kubernetes could deprecate Docker as a runtime while still running Docker images — Kubernetes speaks directly to containerd, bypassing dockerd entirely.

### The Docker Socket Security Implications

```bash
# Anyone who can access the Docker socket has root on the host
# Mounting the socket into a container gives that container root:
docker run -v /var/run/docker.sock:/var/run/docker.sock alpine \
  docker run --privileged --pid=host alpine nsenter -t 1 -m -u -n -i sh
# This command gives you a root shell on the host from inside a container
# NEVER mount the Docker socket in untrusted environments

# Limit who can use Docker
# Only add users to the docker group who genuinely need it:
sudo usermod -aG docker trusted-engineer
# The docker group = root equivalent — treat it that way
```

### Troubleshooting Reference

| Problem | Symptom | Fix |
|:---|:---|:---|
| Daemon not running | `Cannot connect to the Docker daemon` | `sudo systemctl start docker` |
| Permission denied | `Got permission denied while trying to connect` | Add user to docker group: `sudo usermod -aG docker $USER` then log out/in |
| Config file invalid | Daemon fails to start after editing daemon.json | `dockerd --validate` to check syntax |
| Containers die on daemon restart | No live-restore configured | Add `"live-restore": true` to daemon.json |
| Disk full | `No space left on device` | `docker system prune -f` to clean unused objects |

> 💡 **Tip:** Add `"live-restore": true` to your daemon.json before you put any production workload on a Docker host. Without it, every daemon upgrade, restart, or crash kills all running containers. With it, containers keep running while the daemon restarts — zero downtime for daemon maintenance.

> ⚠️ **Security:** The Docker socket (`/var/run/docker.sock`) is equivalent to unrestricted root access on the host. Guard it accordingly. Never expose it over TCP without mutual TLS. Never mount it in containers you do not fully trust. Audit which users are in the `docker` group regularly — anyone in that group can escalate to root trivially.
===
---
term: Docker DNS
slug: docker-dns
cluster: docker
---
Docker's embedded DNS server (127.0.0.11) that runs inside every container on a user-defined network, resolving container names and network aliases to IP addresses without any manual configuration.

+++
## Docker DNS — How Containers Find Each Other by Name

### What Is Docker DNS in Simple Terms?

When a container wants to reach another container, it needs to know its IP address. But container IPs change every time a container restarts. Docker's embedded DNS server solves this — it automatically assigns each container a DNS hostname matching its container name, and updates the DNS record every time the container restarts with a new IP.

Containers use Docker DNS automatically on user-defined networks. On the default bridge network, there is no DNS — containers are on their own.

```text
+------------------------------------------+
| Container: payment-api                   |
| Needs to reach: postgres                 |
|                                          |
| /etc/resolv.conf:                        |
|   nameserver 127.0.0.11  <- Docker DNS   |
|                                          |
| Query: postgres -> 127.0.0.11 -> 172.18.0.3|
| postgres restarts -> new IP 172.18.0.4   |
| Query: postgres -> 127.0.0.11 -> 172.18.0.4|
| Same name, automatically updated IP      |
+------------------------------------------+
```

### How Docker DNS Works

```bash
# Create user-defined network
docker network create payment-network

# Run containers on it
docker run -d --name api --network payment-network node:20-alpine sleep 3600
docker run -d --name db  --network payment-network postgres:15 \
  -e POSTGRES_PASSWORD=secret

# Check DNS config inside the container
docker exec api cat /etc/resolv.conf
# nameserver 127.0.0.11    <- Docker's embedded DNS
# options ndots:0

# Resolve db by name
docker exec api nslookup db
# Server:   127.0.0.11
# Name:     db
# Address:  172.18.0.3

# Restart db — it gets a new IP
docker restart db
docker exec api nslookup db
# Name:     db
# Address:  172.18.0.4    <- updated automatically
```

### DNS in Docker Compose

```yaml
version: "3.8"
services:
  payment-api:
    environment:
      DB_HOST: postgres    # service name = DNS hostname
      REDIS_HOST: redis    # works automatically in Compose
  postgres:
    image: postgres:15
  redis:
    image: redis:7-alpine
# Compose auto-creates a user-defined network
# All services resolve each other by service name
```

### Network Aliases

```bash
# Give a container additional DNS names
docker run -d \
  --name postgres-primary \
  --network app-network \
  --network-alias db \
  --network-alias database \
  postgres:15 -e POSTGRES_PASSWORD=secret

# Now reachable by three names:
# postgres-primary, db, database
docker exec api ping db        # works
docker exec api ping database  # works
```

### Default Bridge Has No DNS

```bash
# Default bridge — no DNS
docker run -d --name web nginx
docker run -d --name api node:20-alpine sleep 3600

docker exec api nslookup web
# ping: bad address 'web' <- FAILS — no DNS on default bridge

# Fix: create user-defined network
docker network create app-network
docker network connect app-network web
docker network connect app-network api
docker exec api nslookup web  # now works
```

> 🔴 **Common Mistake:** Hardcoding container IP addresses in application config. Container IPs change on every restart. Always use container names (on user-defined networks) or service names (in Compose) — Docker DNS resolves them to the current IP automatically.
===
---
term: Docker Health Check
slug: docker-healthcheck
cluster: docker
---
A Dockerfile instruction or docker run flag that defines a command Docker runs periodically inside a container to determine if it is healthy. Containers can be starting, healthy, or unhealthy — used by orchestrators for traffic routing decisions.

+++
## Docker Health Check — Is Your Container Actually Working?

### What Is a Docker Health Check in Simple Terms?

A container can be running without actually working. PostgreSQL might be up but still initialising. Your API might be running but stuck in a deadlock. A health check is a command Docker runs periodically inside the container — if it succeeds (exit code 0), the container is healthy. If it fails repeatedly, Docker marks it as unhealthy.

Orchestrators use health status for routing — Kubernetes does not send traffic to pods that are not healthy.

```text
+------------------------------------------+
| Container starts                         |
| Status: starting                         |
+------------------------------------------+
         | (after start_period)
         |
         | health check runs (every interval)
         |
         v
+------------------------------------------+
| Exits 0 repeatedly -> healthy            |
| Exits non-0 repeatedly -> unhealthy      |
+------------------------------------------+
```

### HEALTHCHECK in Dockerfile

```dockerfile
# HTTP endpoint check
HEALTHCHECK --interval=30s --timeout=5s \
             --start-period=15s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# wget (available in Alpine, no curl needed)
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider \
      http://localhost:8080/health || exit 1

# Parameters:
# --interval    How often to run (default: 30s)
# --timeout     Max time for check to complete (default: 30s)
# --start-period Grace period before first check (default: 0s)
# --retries     Failures before unhealthy (default: 3)
```

### Health Check Commands by Service

```dockerfile
# PostgreSQL
HEALTHCHECK CMD pg_isready -U postgres -d mydb || exit 1

# Redis
HEALTHCHECK CMD redis-cli ping | grep -q PONG || exit 1

# MySQL
HEALTHCHECK CMD mysqladmin ping -h localhost || exit 1

# RabbitMQ
HEALTHCHECK --start-period=30s \
  CMD rabbitmq-diagnostics ping || exit 1

# Custom application check
HEALTHCHECK CMD node /app/scripts/healthcheck.js || exit 1
```

### Monitoring Health Status

```bash
# See health status in docker ps
docker ps
# NAME          STATUS
# payment-api   Up 5m (healthy)
# postgres      Up 5m (healthy)
# redis         Up 2m (unhealthy)   <- problem!

# See health check logs for unhealthy container
docker inspect redis \
  --format '{{json .State.Health}}' | jq
# {
#   "Status": "unhealthy",
#   "FailingStreak": 3,
#   "Log": [{
#     "ExitCode": 1,
#     "Output": "Could not connect to Redis"
#   }]
# }
# The Output field tells you exactly why the check is failing

# In Docker Compose — use with depends_on
services:
  api:
    depends_on:
      postgres:
        condition: service_healthy  # waits for healthy status
```

> 💡 **Tip:** The `start_period` parameter is critical for services that take time to initialise. Set it to the maximum time your service needs to start — typically 10s for web services and 30s for databases. Without `start_period`, health check failures during normal startup count toward the failure threshold and can mark healthy services as unhealthy.
===
---
term: Docker Image
slug: docker-image
cluster: docker
---
A read-only, layered filesystem snapshot that serves as the template for creating containers. Each layer represents a Dockerfile instruction and is cached and reused across builds to speed up image creation.

+++
## Docker Image — The Blueprint for Every Container

### What Is a Docker Image in Simple Terms?

A Docker image is a read-only package that contains everything needed to run an application — the code, the runtime, the libraries, the configuration files, and the operating system files. When you run an image, Docker creates a container from it. The image never changes — it is the template. The container is the running instance.

Think of an image like a cooking recipe. The recipe itself never changes — it tells you exactly what ingredients and steps to use. Every time you follow the recipe, you create a new meal (the container). Multiple chefs can follow the same recipe simultaneously to create multiple identical meals.

```text
+------------------------------------------+
| Docker Image (read-only template)        |
| ubuntu:22.04 base                        |
| + Node.js 20 runtime                     |
| + npm packages from package.json         |
| + application source code                |
| + nginx config                           |
+------------------------------------------+
         |
         | docker run (creates)
         |
         v
+------------------+  +------------------+  +------------------+
| Container 1      |  | Container 2      |  | Container 3      |
| Running instance |  | Running instance |  | Running instance |
| Has own RW layer |  | Has own RW layer |  | Has own RW layer |
+------------------+  +------------------+  +------------------+
         All three share the same read-only image layers
         No duplication on disk
```

### How Images Are Layered — The Union Filesystem

A Docker image is not a single monolithic file. It is a stack of layers. Each layer represents the filesystem changes made by one Dockerfile instruction. Understanding this is the key to understanding build speed, image size, and storage efficiency.

```text
+------------------------------------------+
| Layer 4: COPY . .                        | <- your source code
| Size: 2MB                                |
+------------------------------------------+
| Layer 3: RUN npm install                 | <- installed node_modules
| Size: 150MB                              |
+------------------------------------------+
| Layer 2: COPY package.json ./            | <- just the manifest
| Size: 4KB                                |
+------------------------------------------+
| Layer 1: FROM node:20-alpine             | <- Node.js + Alpine Linux
| Size: 55MB                               |
+------------------------------------------+

Total image size: ~207MB
Each layer is identified by a SHA256 hash of its contents
```

Layers are immutable — once created, they never change. When Docker builds a new image, it only creates new layers for instructions that changed. Everything else is reused from the cache.

```bash
# See all layers of an image
docker history node:20-alpine
# IMAGE          CREATED        CREATED BY                  SIZE
# a84f9c2b1d3e   3 weeks ago    CMD ["node"]                0B
# b72c8a9f4e1d   3 weeks ago    ENTRYPOINT ["docker-entry   0B
# c91d8b3f2a5e   3 weeks ago    COPY docker-entrypoint.sh   550B
# ...                           RUN apk add ...             40.2MB
# ...                           ENV NODE_VERSION=20.10.0    0B
# ...                           FROM alpine:3.18            7.34MB

# See your own image layers
docker history my-payment-api:latest
# This shows exactly how much each of your Dockerfile instructions added
# The layer with the largest size is your optimization target
```

### OverlayFS — How Layers Stack Into a Filesystem

Docker uses OverlayFS (Overlay Filesystem) to merge multiple read-only layers into a single unified view. When you run a container, Docker adds one writable layer on top:

```text
+------------------------------------------+
| Container Read-Write Layer               | <- writes go here
| (deleted when container is removed)      |    unique per container
+==========================================+
| Image Layer 4: App source code           | <- read-only
+==========================================+
| Image Layer 3: npm node_modules          | <- read-only
+==========================================+
| Image Layer 2: package.json              | <- read-only
+==========================================+
| Image Layer 1: node:20-alpine base       | <- read-only
+==========================================+
                    |
                    | OverlayFS merges these
                    v
+------------------------------------------+
| Container sees one unified filesystem    |
| /usr/bin/node exists (from Layer 1)      |
| /app/package.json exists (from Layer 2)  |
| /app/node_modules/ exists (from Layer 3) |
| /app/src/server.js exists (from Layer 4) |
+------------------------------------------+
```

When a container modifies a file that exists in a read-only layer, OverlayFS copies the file up to the writable layer and modifies it there — leaving the original layer untouched. This is called copy-on-write.

### Image Naming and Tagging

```bash
# Full image reference format:
# [registry/][owner/]name[:tag][@digest]

# Docker Hub (default registry):
nginx              # Short form: nginx:latest on Docker Hub
nginx:1.25         # Specific version
library/nginx:1.25 # Full form on Docker Hub

# Custom registry:
registry.razorpay.in/payment-api:v3.1.0
registry.razorpay.in/payment-api:v3.1.0-rc1
registry.razorpay.in/payment-api:latest  # Never use in production!

# Digest reference (immutable — always the exact same image):
nginx@sha256:a84f9c2b1d3e...

# Tag an image
docker tag my-image:latest registry.razorpay.in/payment-api:v3.1.0

# Push to registry
docker push registry.razorpay.in/payment-api:v3.1.0

# Pull from registry
docker pull registry.razorpay.in/payment-api:v3.1.0
```

### Working With Images

```bash
# List images on your local machine
docker images
# REPOSITORY                           TAG        SIZE
# registry.razorpay.in/payment-api     v3.1.0     207MB
# nginx                                1.25       187MB
# node                                 20-alpine  55MB

# List images with digest
docker images --digests
# Shows SHA256 digest alongside each image

# Inspect image metadata
docker image inspect nginx:1.25
# Returns full JSON with: layers, exposed ports, environment, labels

# See what layers make up the image and their sizes
docker history nginx:1.25

# Pull an image without running it
docker pull node:20-alpine

# Remove an image from local storage
docker rmi nginx:1.24
# Cannot remove if a container (even stopped) is using the image

# Remove all dangling images (untagged, from old builds)
docker image prune

# Remove all unused images (not referenced by any container)
docker image prune -a

# Find dangling images (untagged = old build artifacts)
docker images -f dangling=true
# These accumulate on build machines and waste disk space
```

### Image ID vs Image Digest

```bash
# Image ID: a short hash of the image configuration
# Can be different on different machines for the same image (rare but possible)
docker images --format '{{.ID}} {{.Repository}}:{{.Tag}}'
# a84f9c2b1d3e registry.razorpay.in/payment-api:v3.1.0

# Image Digest: SHA256 hash of the image manifest
# Globally unique and immutable — the exact same image bytes anywhere
docker images --digests | grep payment-api
# registry.razorpay.in/payment-api v3.1.0 sha256:b72c8a9f4e1d... 207MB

# Pull by digest for reproducible builds:
docker pull nginx@sha256:a84f9c2b1d3e...
# This ALWAYS gets exactly the same image
# Even if someone pushed a new nginx:1.25 after your last pull
```

### Dangling Images — Cleaning Up Build Artifacts

Every time you rebuild an image with the same tag, the old image loses its tag and becomes dangling — it still exists on disk but has no name.

```bash
# Dangling images look like this:
docker images
# REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
# <none>       <none>    a84f9c2b1d3e   2 hours ago    207MB  <- dangling
# <none>       <none>    b72c8a9f4e1d   1 day ago      198MB  <- dangling
# payment-api  v3.1.0    c91d8b3f2a5e   3 minutes ago  207MB  <- current

# Remove all dangling images
docker image prune -f

# On build machines, schedule this as a cron job
# otherwise disk fills up with hundreds of old image layers
# crontab entry: 0 3 * * * docker image prune -f
```

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| `docker: Error response from daemon: pull access denied` | Not logged in to private registry | `docker login registry.razorpay.in` |
| `Error: No such image` | Image not pulled locally | `docker pull image:tag` |
| Cannot remove image: `image is being used by stopped container` | Stopped container references image | `docker rm container-id` then `docker rmi image` |
| Disk filling up on build machine | Dangling images accumulating | `docker image prune -a -f` |
| Different machines get different images for same tag | Tag was overwritten | Pin by digest: `image@sha256:...` |

> 💡 **Tip:** Run `docker history your-image:tag --no-trunc` to see the full Dockerfile instruction that created each layer. This is the fastest way to understand what is taking up space in a large image — each layer shows its size and the exact command that created it.

> 📌 **Remember:** Image layers are shared between images on the same host. If you have 10 containers all running from `node:20-alpine`, the Alpine base layers are stored once on disk — not 10 times. This storage efficiency is a major reason container images are so much more practical than VMs for running many services on the same host.

> 🔴 **Common Mistake:** Using the `:latest` tag in production. The `latest` tag is just a convention — it means whatever was last pushed with that tag. If someone pushes a broken build and tags it `latest`, every deployment that pulls `latest` will get the broken build. Always tag images with an immutable identifier like a git SHA or a semantic version.

> ⚠️ **Security:** Base images inherit CVEs (known vulnerabilities) from the operating system packages they include. An `ubuntu:22.04` base typically has 200+ known CVEs. An `alpine:3.18` base has 0-5. Always scan your images with Trivy (`trivy image your-image:tag`) before pushing to production and fail CI if CRITICAL severity CVEs are found.
===
---
term: Docker Logging Driver
slug: docker-logging-driver
cluster: docker
---
The mechanism Docker uses to capture and route container stdout and stderr output. The default json-file driver writes to the host filesystem — production systems typically use awslogs, fluentd, or splunk drivers to ship logs to centralised aggregation systems.

+++
## Docker Logging Driver — Where Container Logs Go

### What Is a Docker Logging Driver in Simple Terms?

Every container writes output to stdout and stderr. The logging driver decides what happens to that output — writes it to a local JSON file, sends it to AWS CloudWatch, forwards it to a Fluentd aggregator, or discards it entirely.

The default driver (`json-file`) writes to `/var/lib/docker/containers/*/` on the host. Without configuring log rotation, this directory fills up the disk over time. Configuring the logging driver correctly is one of the first things to do before running production workloads.

### Available Logging Drivers

| Driver | Description | Use Case |
|:---|:---|:---|
| json-file | Default. JSON files on host | Always configure with rotation |
| local | Compressed binary format | Better performance than json-file |
| awslogs | AWS CloudWatch Logs | AWS-based infrastructure |
| fluentd | Forward to Fluentd | ELK/EFK stack |
| journald | systemd journal | Linux hosts with systemd |
| splunk | Splunk HTTP Event Collector | Enterprise Splunk deployments |
| gelf | Graylog Extended Log Format | Graylog deployments |
| none | Discard all logs | Batch jobs, no logging needed |

### Configuring Log Rotation (Do Immediately)

```json
// /etc/docker/daemon.json — configure for ALL containers
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
// Rotates at 100MB, keeps 3 files = max 300MB per container
```

```bash
# Apply without restarting containers
sudo systemctl reload docker

# Per-container override
docker run -d \
  --log-driver json-file \
  --log-opt max-size=200m \
  --log-opt max-file=5 \
  payment-api:latest

# In Docker Compose
services:
  api:
    logging:
      driver: json-file
      options:
        max-size: "100m"
        max-file: "3"
```

### AWS CloudWatch Logging

```bash
# Send logs directly to CloudWatch
docker run -d \
  --log-driver awslogs \
  --log-opt awslogs-region=ap-south-1 \
  --log-opt awslogs-group=/production/payment-api \
  --log-opt awslogs-stream=payment-api-$(hostname) \
  registry.razorpay.in/payment-api:v3.1.0

# In Docker Compose
services:
  api:
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-south-1
        awslogs-group: /production/payment-api
```

### Important: `docker logs` Availability

```bash
# docker logs works with json-file and local drivers
docker logs payment-api

# docker logs does NOT work with awslogs, fluentd, splunk
# Logs go directly to the remote system — no local copy
# If you need docker logs for debugging, keep json-file as local fallback
# Use Fluentd sidecar to ship logs AND keep local json-file
```

> 📌 **Remember:** Configure log rotation in `/etc/docker/daemon.json` before running any production workloads. Without rotation, a single busy API container generating logs at 10MB/day fills the disk in 100 days. With `max-size: 100m, max-file: 3`, maximum log storage per container is capped at 300MB forever.
===
---
term: Docker Network
slug: docker-network
cluster: docker
---
A virtual network that Docker creates to enable communication between containers and between containers and the host. Docker provides several network drivers (bridge, host, overlay, none) for different connectivity requirements.

+++
## Docker Network — How Containers Connect

### What Is a Docker Network in Simple Terms?

A Docker network is a virtual network that exists only in software — Docker creates it on top of the host's real network. Containers connected to the same Docker network can talk to each other. Containers on different networks cannot, unless explicitly connected to both.

Every time you start Docker, three default networks are created automatically: bridge (the default), host (uses host network directly), and none (no networking).

```text
+------------------------------------------+
| Docker Host                              |
|                                          |
|  Network: payment-network               |
|  +----------+    +----------+           |
|  | api      |----|  postgres |           |
|  | .0.2     |    | .0.3     |           |
|  +----------+    +----------+           |
|                                          |
|  Network: monitoring-network            |
|  +----------+    +----------+           |
|  | api      |----|prometheus |           |
|  | .1.2     |    | .1.3     |           |
|  +----------+    +----------+           |
|                                          |
|  api is on BOTH networks                 |
|  postgres cannot reach prometheus        |
|  (different networks = no communication) |
+------------------------------------------+
```

### Managing Docker Networks

```bash
# List all networks
docker network ls
# NETWORK ID     NAME              DRIVER    SCOPE
# a84f9c2b1d3e   bridge            bridge    local  <- default
# b72c8a9f4e1d   host              host      local
# c91d8b3f2a5e   none              null      local

# Create a user-defined network
docker network create payment-network
docker network create --driver bridge --subnet 172.20.0.0/16 payment-network

# Connect a container to a network at run time
docker run -d --name api --network payment-network myapp:latest

# Connect a running container to another network
docker network connect monitoring-network api
# api is now on both networks

# Disconnect a container from a network
docker network disconnect payment-network old-container

# Inspect a network — see subnet, gateway, connected containers
docker network inspect payment-network

# Remove a network (containers must be disconnected first)
docker network rm payment-network

# Remove all unused networks
docker network prune
```

### Network Drivers

| Driver | Use Case | Key Characteristic |
|:---|:---|:---|
| bridge | Single-host apps (default) | Private network, NAT to outside |
| host | Performance-critical tools | No isolation, uses host IPs directly |
| overlay | Multi-host Docker Swarm | Spans multiple Docker hosts |
| none | Complete isolation | No network access at all |

### Networks in Docker Compose

```yaml
version: "3.8"
services:
  api:
    networks:
      * payment-network
      * monitoring-network
  postgres:
    networks:
      * payment-network
  prometheus:
    networks:
      * monitoring-network

networks:
  payment-network:
  monitoring-network:
# api can reach both postgres and prometheus
# postgres and prometheus cannot reach each other
```

> 💡 **Tip:** Always create named user-defined networks for your applications instead of relying on the default bridge. User-defined networks provide automatic DNS (containers find each other by name), better isolation, and clear documentation of which services should communicate.

> 🔴 **Common Mistake:** Assuming containers on the same host can always communicate. They can only communicate if they are on the same Docker network. Two containers on the default bridge network cannot find each other by name — only by IP address.
===
---
term: Docker Non-Root
slug: docker-non-root
cluster: docker
---
The practice of configuring Docker containers to run as a non-root user (UID > 0) to limit the damage a compromised container process can do to the host system and other containers.

+++
## Docker Non-Root — Running Containers Without Root Privileges

### What Is Docker Non-Root in Simple Terms?

By default, every Docker container runs as root (UID 0). This means if an attacker exploits a vulnerability in your application and gets code execution inside the container, they have root privileges inside the container. While container isolation limits what they can do, running as root dramatically increases the potential damage.

Running as a non-root user is one of the most impactful security improvements you can make to any Docker container.

```text
Root container exploited:
  Attacker has UID 0 inside container
  Can read all files in the container
  Can modify /etc/passwd, install tools
  Higher chance of privilege escalation to host
  All setuid binaries executable

Non-root container exploited:
  Attacker has UID 1001 inside container
  Cannot read root-owned files
  Cannot install system packages
  Cannot execute setuid binaries
  Much harder to escalate privileges
```

### Adding Non-Root User in Dockerfile

```dockerfile
# Method 1 — Create a new user (most explicit)
FROM node:20-alpine
WORKDIR /app

# Create group and user
RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY dist/ ./dist/

# Give ownership to non-root user
RUN chown -R appuser:appgroup /app

# Switch to non-root before CMD
USER appuser

EXPOSE 8080
CMD ["node", "dist/server.js"]
```

```dockerfile
# Method 2 — Use the pre-existing node user (node:20 images include it)
FROM node:20-alpine
WORKDIR /app

# Copy with correct ownership from the start
COPY --chown=node:node package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --chown=node:node dist/ ./dist/

# Switch to node user (UID 1000, already exists in node images)
USER node

CMD ["node", "dist/server.js"]
```

### Verifying Non-Root

```bash
# Build and verify
docker build -t myapp:latest .
docker run --rm myapp:latest whoami
# appuser  <- not root

docker run --rm myapp:latest id
# uid=1001(appuser) gid=1001(appgroup)

# What user is a running container using?
docker inspect payment-api \
  --format '{{.Config.User}}'
# appuser

# Check existing containers for root
docker ps -q | xargs docker inspect \
  --format '{{.Name}}: {{.Config.User}}' \
  | grep -v "appuser\|node\|1000\|1001"
# Any empty result = running as root
```

### File Permission Issues

```dockerfile
# Common issue: non-root user cannot write to a directory
# Solution: set correct ownership before switching user

FROM node:20-alpine
WORKDIR /app

COPY --chown=node:node . .
RUN npm ci --omit=dev

# Create directories the app needs to write to
RUN mkdir -p /app/logs /app/uploads && \
    chown -R node:node /app/logs /app/uploads

USER node
CMD ["node", "server.js"]
```

> 📌 **Remember:** Set the USER instruction in your Dockerfile before CMD or ENTRYPOINT. The process that starts the container runs as this user. If you set USER after CMD, the CMD runs as the user that was active before USER — which is root.

> ⚠️ **Security:** Even with a non-root USER, if you mount the Docker socket (`-v /var/run/docker.sock:/var/run/docker.sock`) into the container, any user inside that container can control Docker on the host and effectively has root access. Non-root inside the container provides real protection only when combined with not mounting sensitive host resources.
===
---
term: Docker Prune
slug: docker-prune
cluster: docker
---
A family of Docker commands that remove unused objects — stopped containers, dangling images, unused volumes, unused networks — to recover disk space on the host. Essential maintenance on build machines where layers accumulate over time.

+++
## Docker Prune — Cleaning Up Unused Docker Objects

### What Is Docker Prune in Simple Terms?

Docker accumulates disk usage over time: stopped containers that were never removed, old image layers from previous builds (dangling images), volumes no longer attached to any container, and networks no longer used. The prune commands clean all of this up.

On a busy build machine that builds Docker images dozens of times per day, disk usage can grow by gigabytes daily without regular pruning.

```bash
# See current disk usage
docker system df
# TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
# Images          15      4        4.2GB     2.8GB (66%)
# Containers      8       3        45MB      40MB
# Local Volumes   5       3        1.5GB     800MB
# Build Cache     -       -        2.1GB     2.1GB
```

### Individual Prune Commands

```bash
# Remove all stopped containers
docker container prune
# Removes: containers with status Exited or Created
# Keeps: running containers

# Remove dangling images (untagged — from old builds)
docker image prune
# Removes: images with no tag (<none>:<none>)
# Keeps: tagged images

# Remove ALL unused images (not just dangling)
docker image prune -a
# Removes: any image not referenced by a running container
# Use carefully on production servers

# Remove unused volumes
docker volume prune
# Removes: volumes not attached to any container (running or stopped)
# WARNING: this permanently deletes data in those volumes

# Remove unused networks
docker network prune
# Removes: networks not used by any container

# Remove everything at once (containers, images, networks)
# Does NOT remove volumes unless -v flag added
docker system prune

# Remove everything including volumes (DANGEROUS)
docker system prune -a -v
# WARNING: deletes ALL unused volumes = data loss risk
```

### Safe Pruning Patterns

```bash
# Safe daily prune — only removes stopped containers and dangling images
docker container prune -f && docker image prune -f

# Skip confirmation prompts for automation
docker container prune -f
docker image prune -f
docker network prune -f

# Prune images older than 48 hours
docker image prune -a --filter "until=48h"

# Add to crontab on build machines (run at 3am daily)
# 0 3 * * * docker container prune -f && docker image prune -f
```

### What Is Safe to Prune

```text
SAFE to prune:
  Stopped containers (docker container prune)
  Dangling images (docker image prune without -a)
  Unused networks (docker network prune)
  Build cache (docker builder prune)

CAREFUL:
  All unused images (docker image prune -a)
  -> removes images not currently running
  -> next pull will re-download them

DANGEROUS:
  Unused volumes (docker volume prune)
  -> permanent data deletion
  -> always verify before running
```

> 💡 **Tip:** Run `docker system df` before any prune command to see exactly how much space each category is using. This helps you decide which prune commands will have the most impact and avoid accidentally deleting volumes that contain important data.

> 🔴 **Common Mistake:** Running `docker system prune -a -v` without checking which volumes exist. The `-v` flag removes ALL unused volumes — if a database volume is not attached to a running container at that moment (e.g., the database container is stopped for maintenance), the volume and all its data are permanently deleted.
===
---
term: Docker Restart Policy
slug: docker-restart-policy
cluster: docker
---
A configuration that tells Docker what to do when a container exits. The four policies — no, always, on-failure, and unless-stopped — determine whether Docker automatically restarts a container and under what conditions.

+++
## Docker Restart Policy — Automatic Container Recovery

### What Is a Docker Restart Policy in Simple Terms?

When a container stops — either because it crashed, its process exited, or you stopped it manually — what should Docker do? Restart it immediately? Wait and retry? Leave it stopped? The restart policy answers this question.

### The Four Restart Policies

```text
no (default):
  Container stops -> stays stopped forever
  Requires manual docker start to bring it back
  Good for: one-off jobs, development testing

on-failure:
  Container exits with non-zero code -> restart
  Container exits with code 0 -> stays stopped
  Good for: application services (crash = restart,
            intentional exit = respect it)

always:
  Any exit -> restart (even exit code 0)
  Survives Docker daemon restart (starts on boot)
  docker stop -> restarts anyway!
  Good for: critical services that should never be down

unless-stopped:
  Like always, but respects manual docker stop
  Crash -> restart
  Daemon restart -> restart (starts on boot)
  docker stop -> stays stopped until manually started
  Good for: most production services
```

### Using Restart Policies

```bash
# Production service — restarts on crash, respects manual stop
docker run -d \
  --name payment-api \
  --restart unless-stopped \
  registry.razorpay.in/payment-api:v3.1.0

# Critical service — must always be running
docker run -d \
  --name nginx \
  --restart always \
  nginx:1.25

# Application service — restart only on crashes
docker run -d \
  --name worker \
  --restart on-failure:5 \
  worker-image:latest
# :5 = give up after 5 consecutive failures
# Prevents infinite restart loop on a broken container

# One-off job — no restart
docker run \
  --restart no \
  --rm \
  migrate-image:latest

# In Docker Compose
services:
  api:
    restart: unless-stopped
  postgres:
    restart: unless-stopped
  migration:
    restart: no    # run once and done
```

### Checking Restart Count

```bash
# See how many times a container has restarted
docker inspect payment-api \
  --format '{{.RestartCount}}'
# 0 = healthy, never restarted
# 5 = restarted 5 times — investigate why
# 47 = restart loop — application is broken, fix it

# See restart policy in effect
docker inspect payment-api \
  --format '{{.HostConfig.RestartPolicy.Name}}'
# unless-stopped
```

### Restart Policy vs Kubernetes

```text
Docker restart policy = Kubernetes restartPolicy
  Docker no         = Kubernetes Never
  Docker on-failure = Kubernetes OnFailure
  Docker always     = Kubernetes Always

But in Kubernetes, the Deployment controller also handles
node failures — if a node goes down, pods are rescheduled
to other nodes. Docker restart policy only handles
process-level crashes on the same host.
```

> 🔴 **Common Mistake:** Using `--restart always` for a container with a bug that makes it crash immediately on start. Docker will restart it thousands of times per hour, generating enormous amounts of log output and consuming CPU. Always investigate the restart count — if it is above 5, fix the bug instead of letting Docker keep restarting it.
===
---
term: Docker Secrets
slug: docker-secrets
cluster: docker
---
Sensitive data (passwords, tokens, certificates) that must be available to containers at runtime without being stored in image layers, environment variables, or compose files in plaintext. Docker provides BuildKit secret mounts for build-time and file-based secrets for runtime.

+++
## Docker Secrets — Handling Credentials Without Leaking Them

### What Are Docker Secrets in Simple Terms?

The most common Docker security mistake is putting a database password in a Dockerfile `ENV` instruction or in a docker-compose.yml file. Both store the secret in plaintext — one bakes it permanently into the image, the other commits it to version control. Docker Secrets provides the correct alternative.

```text
WRONG — secret baked into image layer:
  ENV DB_PASSWORD=supersecret
  docker history my-image
  # ENV DB_PASSWORD=supersecret  <- visible to anyone

WRONG — secret in compose file:
  environment:
    DB_PASSWORD: supersecret    <- committed to git

CORRECT — build-time secret:
  RUN --mount=type=secret,id=db_pass ...
  # not in any layer

CORRECT — runtime secret:
  Pass via environment at docker run time from secret manager
  # not in image, not in git
```

### BuildKit Secret Mounts (Build-Time)

```dockerfile
# syntax=docker/dockerfile:1

FROM node:20-alpine
WORKDIR /app
COPY package.json ./

# Secret available only during this RUN, never in any layer
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) \
    npm install --registry https://registry.npmjs.org

COPY . .
CMD ["node", "server.js"]
```

```bash
# Pass secret at build time
docker buildx build \
  --secret id=npm_token,src=$HOME/.secrets/npm-token \
  -t myapp:latest .

# Verify secret not in image
docker history myapp:latest
# No NPM_TOKEN visible anywhere
```

### Runtime Secrets — Correct Patterns

```bash
# PATTERN 1: Environment variable from a file
# Store secret in a file, not hardcoded
echo "supersecret" > /run/secrets/db_password

docker run -d \
  --env-file /run/secrets/env-file \
  payment-api:latest

# PATTERN 2: Docker Compose secrets
# docker-compose.yml
services:
  api:
    secrets:
      * db_password
    # secret available at /run/secrets/db_password inside container

secrets:
  db_password:
    file: ./secrets/db_password.txt  # dev only — file on host

# App reads: fs.readFileSync('/run/secrets/db_password').toString().trim()

# PATTERN 3: AWS Secrets Manager at runtime
# Application fetches secret on startup:
# const sm = new SecretsManagerClient()
# const secret = await sm.send(new GetSecretValueCommand({SecretId: 'prod/db'}))
# process.env.DB_PASSWORD = JSON.parse(secret.SecretString).password
```

### What Never to Do

```dockerfile
# NEVER: secrets in ENV
ENV DB_PASSWORD=supersecret123

# NEVER: secrets in ARG
ARG GITHUB_TOKEN=ghp_secret
RUN git clone https://${GITHUB_TOKEN}@github.com/...

# NEVER: copying .env file into image
COPY .env .    # <- ALL secrets now in image layer forever
```

> ⚠️ **Security:** If you have accidentally baked a secret into a pushed image, rotate the secret immediately — before removing the image. Removing the image from the registry does not help users who already pulled it. The secret is still in their local Docker cache. Rotation first, cleanup second.
===
---
term: Docker Stats
slug: docker-stats
cluster: docker
---
Docker's built-in runtime resource monitoring command that shows real-time CPU, memory, network I/O, and block I/O usage for running containers. Used for capacity planning and detecting runaway containers before formal monitoring is in place.

+++
## Docker Stats — Real-Time Container Resource Monitoring

### What Is Docker Stats in Simple Terms?

`docker stats` is the quickest way to see what resources your containers are consuming right now — CPU usage, memory usage, network traffic, and disk I/O, updated every second in your terminal.

```bash
# Live stats for all running containers
docker stats

# Output:
# CONTAINER    CPU %   MEM USAGE/LIMIT    MEM %   NET I/O      BLOCK I/O
# payment-api  2.5%    128MiB/512MiB      25.0%   2MB/1MB      0B/0B
# postgres     0.8%    256MiB/1GiB        25.0%   100B/50B     50MB/5MB
# redis        0.1%    12MiB/512MiB       2.3%    500B/200B    1MB/0B
```

### Reading the Output

```text
CONTAINER    <- container name or ID
CPU %        <- CPU usage as % of total host CPU
               (200% = 2 full cores on a 4-core host)
MEM USAGE    <- current memory used
MEM LIMIT    <- memory limit set for container
MEM %        <- (MEM USAGE / MEM LIMIT) * 100
               Warning: > 85% = approaching OOMKill
NET I/O      <- bytes received / transmitted over network
BLOCK I/O    <- bytes read / written to disk
PIDs         <- number of processes inside container
```

### Useful docker stats Patterns

```bash
# One-shot snapshot (no live update) — for scripts and CI
docker stats --no-stream

# Stats for specific containers only
docker stats payment-api postgres

# Formatted output for scripting
docker stats --no-stream \
  --format "{{.Name}}: CPU={{.CPUPerc}} MEM={{.MemUsage}} ({{.MemPerc}})"
# payment-api: CPU=2.5% MEM=128MiB / 512MiB (25.0%)
# postgres: CPU=0.8% MEM=256MiB / 1GiB (25.0%)

# Watch for memory pressure — alert if any container above 85%
docker stats --no-stream --format \
  '{{.Name}} {{.MemPerc}}' | \
  awk '{gsub("%","",$2); if($2>85) print "WARNING: " $1 " at " $2 "%"}'

# Continuous monitoring with timestamps
watch -n 5 'docker stats --no-stream'
```

### Updating Limits on Running Containers

```bash
# If stats shows a container approaching its memory limit:
docker update --memory 1g payment-api
docker update --cpus 2 payment-api
# Changes cgroup limits live — no restart needed
# Useful for emergency capacity increase during incidents
```

### Docker Stats vs Prometheus

```text
docker stats:
  Good for: quick checks, development, debugging
  Bad for: alerting, historical data, multi-host
  No persistence, terminal-only

Prometheus + cAdvisor:
  Good for: production monitoring, alerting, dashboards
  Collects same metrics as docker stats but persistently
  Works across multiple hosts
  Use for production
```

> 💡 **Tip:** Memory percentage (`MEM %`) is the most important column to watch. When a container reaches 100% of its memory limit, the kernel kills it immediately (OOMKill, exit code 137). Set alerts when any container exceeds 85% — that gives you time to investigate and increase the limit before the OOMKill happens.
===
---
term: Docker Swarm
slug: docker-swarm
cluster: docker
---
Docker's built-in container orchestration mode that turns a group of Docker hosts into a cluster. Swarm provides service scaling, rolling updates, secrets management, and overlay networking — a simpler alternative to Kubernetes for teams not ready for its complexity.

+++
## Docker Swarm — Built-In Multi-Host Container Orchestration

### What Is Docker Swarm in Simple Terms?

Docker Swarm is a clustering mode built into Docker that lets you treat multiple Docker hosts as a single entity. Where Compose runs services on one machine, Swarm distributes services across many machines — with built-in load balancing, rolling updates, and secrets management.

Swarm sits between Compose (single host, simple) and Kubernetes (multi-host, complex). For teams that need multi-host deployment but are not ready for Kubernetes's operational complexity, Swarm is a practical middle ground.

```text
+------------------------------------------+
| Docker Swarm Cluster                     |
|                                          |
| Manager Node 1 (leader)                  |
| Manager Node 2 (backup)                  |
| Manager Node 3 (backup)                  |
|                                          |
| Worker Node 1   Worker Node 2            |
| Worker Node 3   Worker Node 4            |
|                                          |
| payment-api service: 6 replicas          |
| Swarm distributes across worker nodes    |
| Built-in load balancing across replicas  |
+------------------------------------------+
```

### Setting Up Docker Swarm

```bash
# Initialize Swarm on the first manager node
docker swarm init --advertise-addr 10.0.1.50
# Output: docker swarm join --token SWMTKN-... 10.0.1.50:2377

# Join worker nodes (run on each worker)
docker swarm join \
  --token SWMTKN-1-abc123... \
  10.0.1.50:2377

# Verify cluster
docker node ls
# ID        HOSTNAME    STATUS  AVAILABILITY  MANAGER STATUS
# abc123 *  manager-1   Ready   Active        Leader
# def456    worker-1    Ready   Active
# ghi789    worker-2    Ready   Active
```

### Deploying Services in Swarm

```bash
# Create a service (like a Deployment in Kubernetes)
docker service create \
  --name payment-api \
  --replicas 6 \
  --publish 8080:8080 \
  --network payment-overlay \
  registry.razorpay.in/payment-api:v3.1.0

# Scale a service
docker service scale payment-api=10

# Rolling update (zero downtime)
docker service update \
  --image registry.razorpay.in/payment-api:v3.2.0 \
  --update-parallelism 2 \
  --update-delay 10s \
  payment-api

# List services
docker service ls
docker service ps payment-api  # see which nodes each replica is on
```

### Deploy with Stack (docker-compose.yml for Swarm)

```yaml
# docker-compose.yml with Swarm deploy config
version: "3.8"
services:
  api:
    image: payment-api:v3.1.0
    deploy:
      replicas: 6
      update_config:
        parallelism: 2
        delay: 10s
        failure_action: rollback
      restart_policy:
        condition: on-failure
    networks:
      * payment-overlay

networks:
  payment-overlay:
    driver: overlay
```

```bash
# Deploy as a stack
docker stack deploy -c docker-compose.yml payment-stack
```

### Swarm vs Kubernetes

| Feature | Swarm | Kubernetes |
|:---|:---|:---|
| Setup complexity | Low (5 minutes) | High (hours/days) |
| Learning curve | Low | Steep |
| Multi-host | Yes | Yes |
| Auto-scaling | No built-in | Yes (HPA) |
| Ecosystem | Small | Enormous |
| Production adoption | Declining | Dominant |

> 📌 **Remember:** Docker Swarm adoption has been declining since Kubernetes became the industry standard. For new projects, Kubernetes is the better long-term investment even though Swarm is simpler to start. Swarm is still a good choice for teams with existing Swarm deployments or very simple multi-host needs.
===
---
term: Docker Volume
slug: docker-volume
cluster: docker
---
A Docker-managed persistent storage location on the host filesystem that exists outside the container's union filesystem. Volumes persist beyond container lifetime, can be shared between containers, and are the recommended way to store data that must survive container restarts.

+++
## Docker Volume — Persistent Storage That Outlives Containers

### What Is a Docker Volume in Simple Terms?

Everything written inside a container is lost when the container is removed. A Docker volume is storage that lives outside the container — managed by Docker, stored on the host filesystem, and attached to the container at a specific path. The container can read and write to it normally, but the data persists even after the container is deleted.

```text
Without volume:
  Container runs, writes data to /app/data
  docker rm container
  Data is GONE permanently

With volume:
  Container runs, writes data to /app/data
  /app/data is mounted from volume postgres-data
  docker rm container
  Volume postgres-data still exists with all data
  New container mounts same volume
  Data is still there
```

### Volume vs Bind Mount vs tmpfs

```text
Docker Volume (recommended for production data):
  -v postgres-data:/var/lib/postgresql/data
  Stored at: /var/lib/docker/volumes/postgres-data/_data
  Managed by Docker
  Survives container removal
  Portable between containers

Bind Mount (for development):
  -v /host/path:/container/path
  Uses actual host filesystem path
  Changes on host appear in container immediately
  Good for: code hot-reload, config injection

tmpfs (for temporary sensitive data):
  --tmpfs /tmp
  In-memory only — fastest I/O
  Lost when container stops
  Good for: secrets, caches that should not persist
```

### Working With Volumes

```bash
# Create a named volume
docker volume create postgres-data

# Use in docker run
docker run -d \
  --name postgres \
  -v postgres-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

# List volumes
docker volume ls
# DRIVER    VOLUME NAME
# local     postgres-data

# Inspect — find where data is stored on host
docker volume inspect postgres-data
# "Mountpoint": "/var/lib/docker/volumes/postgres-data/_data"

# Remove a volume (permanent data deletion)
docker volume rm postgres-data
# Error if a container is using it

# Remove all unused volumes
docker volume prune
# WARNING: deletes volumes not used by any container

# In Docker Compose
services:
  postgres:
    volumes:
      * postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:    # top-level declaration — Docker manages it
```

### Backing Up and Restoring Volumes

```bash
# Backup to tar file
docker run --rm \
  -v postgres-data:/source:ro \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/postgres-backup.tar.gz -C /source .

# Restore from tar file
docker volume create postgres-data-restored
docker run --rm \
  -v postgres-data-restored:/target \
  -v $(pwd):/backup:ro \
  alpine \
  tar xzf /backup/postgres-backup.tar.gz -C /target
```

> 💡 **Tip:** Named volumes are the right choice for any data that must persist. Anonymous volumes (created without a name: `-v /var/lib/postgresql/data`) also persist but are hard to manage — they get random IDs and are difficult to back up or migrate. Always name your volumes.

> 🔴 **Common Mistake:** Storing database data in the container's own filesystem instead of a volume. The container filesystem uses OverlayFS which is slower for database I/O and is deleted with the container. Always use `-v named-volume:/db/data/path` for any database container.
===
---
term: Dockerfile
slug: dockerfile
cluster: docker
---
A text file containing ordered instructions that Docker executes to build an image layer by layer. Each instruction creates a new filesystem layer — FROM sets the base, RUN executes commands, COPY adds files, and CMD defines the startup command.

+++
## Dockerfile — The Recipe for Building Docker Images

### What Is a Dockerfile in Simple Terms?

A Dockerfile is a plain text file that tells Docker how to build an image. Think of it as a recipe — it lists the ingredients (base image, files, packages) and the steps (install, configure, copy) needed to produce a working application image. Docker follows these instructions top to bottom, creating one filesystem layer per instruction, until the final image is ready.

Every Docker image starts with a Dockerfile. When you run `docker build .`, Docker reads the Dockerfile in the current directory and produces an image.

```text
+------------------------------------------+
| Dockerfile instructions (top to bottom)  |
|                                          |
| FROM node:20-alpine     <- Layer 1       |
| WORKDIR /app            <- Layer 2       |
| COPY package.json ./    <- Layer 3       |
| RUN npm install         <- Layer 4       |
| COPY . .                <- Layer 5       |
| CMD ["node", "server"]  <- Layer 6       |
+------------------------------------------+
                    |
              docker build
                    |
                    v
+------------------------------------------+
| Docker Image                             |
| Layer 1: node:20-alpine base             |
| Layer 2: /app directory                  |
| Layer 3: package.json file               |
| Layer 4: node_modules/                   |
| Layer 5: application source code         |
| Layer 6: default command configuration   |
+------------------------------------------+
```

### Every Major Dockerfile Instruction Explained

```dockerfile
# FROM — the base image (required, must be first)
FROM node:20-alpine
# Always pin to a specific version — never FROM node:latest

# WORKDIR — sets the working directory for all subsequent instructions
WORKDIR /app
# Creates the directory if it does not exist
# Equivalent to: mkdir -p /app && cd /app

# COPY — copies files from the build context into the image
COPY package.json package-lock.json ./
# src (on host) -> dest (in image)
# Always prefer COPY over ADD for local files

# ADD — like COPY but also auto-extracts tarballs and accepts URLs
ADD https://example.com/config.tar.gz /etc/
# Use only when you specifically need extraction or URL fetching

# RUN — executes a command during the build
RUN npm ci --omit=dev
# Creates a new layer with the result of the command
# Chain commands to reduce layers:
RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*

# ENV — sets environment variables in the image (visible at runtime)
ENV NODE_ENV=production
ENV PORT=8080
# Never put secrets here — visible in docker inspect and docker history

# ARG — build-time variable, NOT available at runtime
ARG BUILD_VERSION=unknown
# Use: docker build --build-arg BUILD_VERSION=v1.0.0 .
# ARG values appear in docker history — NOT safe for secrets

# EXPOSE — documents which port the container listens on
EXPOSE 8080
# Documentation only — does NOT publish the port
# Still need -p 8080:8080 in docker run

# USER — switch to a non-root user
USER node
# Always set this before CMD/ENTRYPOINT
# All subsequent RUN, CMD, ENTRYPOINT run as this user

# HEALTHCHECK — how Docker checks if the container is healthy
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# ENTRYPOINT — the fixed command that always runs
ENTRYPOINT ["node"]
# Cannot be overridden with docker run args (only with --entrypoint flag)

# CMD — default arguments or command
CMD ["dist/server.js"]
# With ENTRYPOINT above: runs node dist/server.js
# Without ENTRYPOINT: runs node dist/server.js directly
# Can be overridden: docker run myimage dist/other.js

# LABEL — metadata key-value pairs
LABEL maintainer="platform@swiggy.com"
LABEL version="v3.1.0"
```

### Layer Caching — The Most Critical Concept

Each instruction creates a cached layer. Docker reuses cached layers if the instruction and its inputs have not changed. If any layer changes, all layers below it are invalidated.

```text
Cache invalidation cascade:

INSTRUCTION         CACHE STATUS     REASON
-----------         ------------     ------
FROM node:20-alpine CACHE HIT        Base image unchanged
WORKDIR /app        CACHE HIT        Unchanged
COPY package.json . CACHE HIT        package.json unchanged
RUN npm install     CACHE HIT        Same package.json = same output
COPY . .            CACHE MISS       Source code changed!
RUN npm run build   REBUILDING       Cache miss propagates downward

Result: npm install (the slow step) is CACHED
Total build time: 20 seconds instead of 3 minutes

If COPY . . came BEFORE npm install:
  Source change -> npm install cache bust -> 3 minute build every time
```

### Shell Form vs Exec Form

CMD, RUN, and ENTRYPOINT each support two forms:

```dockerfile
# Shell form — runs through /bin/sh -c
CMD node server.js
# Actual execution: /bin/sh -c "node server.js"
# Problem: node is NOT PID 1 — sh is PID 1
# SIGTERM goes to sh, not to node — graceful shutdown breaks

# Exec form — runs the binary directly (ALWAYS use this for CMD/ENTRYPOINT)
CMD ["node", "server.js"]
# Actual execution: node server.js (directly)
# node IS PID 1 — SIGTERM goes directly to node
# Graceful shutdown works correctly
```

### The .dockerignore File — Always Required

```text
# .dockerignore — in the same directory as Dockerfile
node_modules/     <- 1GB+ — never copy from host, install inside container
.git/             <- hundreds of MB — version history not needed
*.log             <- log files should not be in images
.env              <- NEVER copy secrets into images
dist/             <- built output — rebuild inside Docker instead
coverage/         <- test coverage reports
.DS_Store         <- macOS metadata
docker-compose.yml <- Compose config not needed in image
```

### A Production-Ready Complete Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:20-alpine AS production
WORKDIR /app
ENV NODE_ENV=production PORT=8080
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=builder /app/dist ./dist
RUN addgroup -S appgroup && adduser -S appuser -G appgroup && \
    chown -R appuser:appgroup /app
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1
CMD ["node", "dist/server.js"]
```

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| Build slow every time | COPY . . before RUN npm install | Move dependency install before COPY source |
| Container exits immediately | CMD command not found | Check binary path with `docker run --rm myimage which node` |
| SIGTERM not handled | Shell form CMD (`CMD node server.js`) | Use exec form: `CMD ["node", "server.js"]` |
| Image too large | No .dockerignore, includes node_modules | Add .dockerignore, use multi-stage builds |
| Secrets visible in history | Used ENV or ARG for secrets | Use BuildKit secret mounts instead |

> 💡 **Tip:** Use `docker build --progress=plain .` to see the verbose output with cache hit/miss status for each layer. This is the fastest way to understand why a particular build is slower than expected.

> 📌 **Remember:** The order of instructions in a Dockerfile directly controls build speed. Instructions that change rarely (installing system packages, installing production dependencies) go first. Instructions that change often (copying source code) go last. This maximises cache reuse.

> 🔴 **Common Mistake:** Cleaning up package manager caches in a separate RUN instruction. `RUN apt-get install curl` followed by `RUN rm -rf /var/lib/apt/lists/*` does not reduce image size — the cache is baked into the first layer. Always clean in the same RUN: `RUN apt-get install curl && rm -rf /var/lib/apt/lists/*`.

> ⚠️ **Security:** Never put secrets (API keys, passwords, certificates) into a Dockerfile using ENV or ARG. Both are visible in `docker history` even if you later delete them with another instruction. Use BuildKit `--mount=type=secret` for build-time secrets and environment variables or a secret manager for runtime secrets.
===
---
term: Host Network
slug: docker-host-network
cluster: docker
---
A Docker network mode where the container shares the host's network namespace directly, using the host's IP address and ports without any NAT. Provides the best network performance but eliminates all network isolation between the container and host.

+++
## Host Network — Maximum Performance, Minimum Isolation

### What Is Host Network in Simple Terms?

Normally Docker gives each container its own private network — its own IP address, its own network interfaces, its own routing table. Host network mode skips all of that. The container shares the host's network directly — it uses the same IP addresses, the same ports, the same network interfaces as if it were a process running directly on the host.

```text
Bridge network mode:
  Container: eth0 = 172.17.0.2 (private)
  Host: eth0 = 10.0.1.50 (real IP)
  NAT: container traffic -> host eth0 -> internet
  Port mapping needed: -p 8080:80

Host network mode:
  Container: eth0 = 10.0.1.50 (same as host)
  Host: eth0 = 10.0.1.50
  No NAT, no isolation
  No port mapping needed — container binds to host ports directly
```

### Using Host Network

```bash
# Run with host networking
docker run -d --network host nginx
# nginx listens on port 80 of the HOST directly
# No -p needed and -p flags are IGNORED in host mode

# Verify nginx is on the host network
ss -tulpn | grep :80
# tcp  LISTEN  nginx  *:80  <- listening on host interface

# Same effect as running nginx directly on the host
```

### When to Use Host Network

```text
GOOD use cases:
  Monitoring agents that need to see host network traffic
    (Prometheus node_exporter, network scanners)
  Performance-critical services where NAT overhead matters
    (high-frequency trading, low-latency networking)
  Network tools that manage host interfaces
    (CNI plugins, network debugging tools)

BAD use cases:
  Most application services (port conflicts)
  Services that should be isolated from the host
  Production web servers (use bridge + port publishing instead)
  Multi-tenant environments where isolation is required
```

### Platform Limitation

```bash
# Host network is Linux-only
# Docker Desktop on macOS/Windows runs inside a VM
# --network host means host of the VM, NOT your Mac

# On macOS:
docker run --network host nginx
# nginx is on the VM's host network (10.0.2.x)
# NOT on your Mac's network interface
# Port mapping still required to access from Mac browser

# On Linux:
docker run --network host nginx
# nginx is on the actual host network
# Access directly at host-ip:80
```

> ⚠️ **Security:** Host network mode eliminates all network isolation. A container running in host mode can bind to any port on the host, can reach any service on the host's network, and can potentially interfere with other services. Only use it when the performance benefit or the network access requirement genuinely cannot be achieved any other way.
===
---
term: Image Digest
slug: image-digest
cluster: docker
---
A content-addressable SHA256 hash that uniquely and immutably identifies a specific version of a Docker image. Unlike tags which can be overwritten, a digest always refers to exactly the same image bytes.

+++
## Image Digest — The Immutable Identity of a Docker Image

### What Is an Image Digest in Simple Terms?

A Docker image tag like `nginx:1.25` is just a label that can be moved — someone can push a new image with the same tag tomorrow and `nginx:1.25` will point to completely different bytes. A digest is a SHA256 hash of the exact image content — it is mathematically impossible for two different images to have the same digest.

Using a digest instead of a tag means you always get exactly the same image, no matter when or where you pull it.

```text
Tag (mutable):
  nginx:1.25  -> points to image A today
  nginx:1.25  -> could point to image B tomorrow (if re-tagged)

Digest (immutable):
  nginx@sha256:a84f9c2b1d3e... -> ALWAYS points to image A
  Forever. Cannot change. Guaranteed.
```

### Working With Digests

```bash
# See digest for a local image
docker images --digests nginx:1.25
# REPOSITORY  TAG    DIGEST                   SIZE
# nginx       1.25   sha256:a84f9c2b1d3e...   187MB

# Get digest after pulling
docker pull nginx:1.25
docker inspect nginx:1.25 --format '{{index .RepoDigests 0}}'
# nginx@sha256:a84f9c2b1d3e...

# Pull by digest (guaranteed reproducible)
docker pull nginx@sha256:a84f9c2b1d3e...

# Pin by digest in Dockerfile (most reproducible builds)
FROM nginx@sha256:a84f9c2b1d3e...
# This Dockerfile ALWAYS uses exactly the same base image

# Pin with tag AND digest (readable + safe)
FROM nginx:1.25@sha256:a84f9c2b1d3e...
```

### Why Digests Matter in Production

```text
Scenario at Zerodha:
  Trading system Dockerfile: FROM node:20-alpine
  Monday: node:20-alpine = node 20.10.0, 0 CVEs
  Friday: security patch pushed, node:20-alpine updated
  CI rebuilds: gets new image automatically (good)
  But: unexpected change in behavior possible

  With digest pinning:
  FROM node:20-alpine@sha256:abc123...
  Every build uses exact same image
  Updates are explicit PRs that can be reviewed and tested
  No surprise changes in production
```

### Automated Digest Updates

```yaml
# Renovate config to automate base image updates
# renovate.json
{
  "extends": ["config:base"],
  "docker": {
    "enabled": true,
    "pinDigests": true
  }
}
# Renovate opens PRs automatically when base image digests change
# Your CI tests the new digest before merging
# You get: immutability + automatic updates + CI validation
```

> 📌 **Remember:** Tags are aliases — they can be updated to point to different images. Digests are content hashes — they never change. For fully reproducible builds that cannot be silently broken by a registry push, always pin by digest. Use Renovate or Dependabot to automate digest updates so you get security patches without manual work.
===
---
term: Linux Capabilities
slug: linux-capabilities
cluster: docker
---
Granular Linux kernel privileges that can be individually granted or revoked from container processes. Docker drops 14 dangerous capabilities by default — using --cap-drop ALL with selective --cap-add provides the most restrictive security posture.

+++
## Linux Capabilities — Fine-Grained Container Privilege Control

### What Are Linux Capabilities in Simple Terms?

In traditional Unix, a process is either unprivileged (UID > 0) or root (UID 0). Root can do everything. Linux capabilities split root's power into approximately 40 individual privileges that can be granted or revoked independently.

Docker does not give containers full root capabilities even when the container process runs as root inside the container. Docker drops 14 dangerous capabilities by default, and you can go further with `--cap-drop ALL`.

```text
Without capabilities:
  Root = can do EVERYTHING (mount filesystems, load kernel modules,
         change network interfaces, bypass file permissions...)

With capabilities:
  Each privilege is separate and controllable:
  CAP_NET_BIND_SERVICE = bind to ports < 1024
  CAP_SYS_PTRACE      = trace/debug processes
  CAP_SYS_ADMIN       = many admin operations
  CAP_CHOWN           = change file ownership
  etc.
```

### Docker's Default Capability Set

```bash
# Docker drops these 14 by default (always blocked):
# CAP_SETPCAP, CAP_MKNOD, CAP_AUDIT_WRITE, CAP_CHOWN,
# CAP_NET_RAW, CAP_DAC_OVERRIDE, CAP_FOWNER, CAP_FSETID,
# CAP_KILL, CAP_SETGID, CAP_SETUID, CAP_NET_BIND_SERVICE,
# CAP_SYS_CHROOT, CAP_SETFCAP

# This is better than full root but still grants many capabilities
# Production containers should drop everything and add back only what is needed
```

### Dropping All Capabilities

```bash
# Maximum security — drop everything
docker run -d \
  --cap-drop ALL \
  --name payment-api \
  registry.razorpay.in/payment-api:v3.1.0

# If nginx needs to bind to port 80 (< 1024):
docker run -d \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  --name nginx \
  nginx:1.25

# Common legitimate --cap-add needs:
# NET_BIND_SERVICE  = bind to ports below 1024 (80, 443)
# CHOWN             = change file ownership (some init scripts need this)
# SYS_PTRACE        = process debugging (NEVER in production)
# NET_ADMIN         = network configuration (monitoring agents)
```

### In Docker Compose

```yaml
services:
  payment-api:
    cap_drop:
      * ALL
    cap_add:
      * NET_BIND_SERVICE

  nginx:
    cap_drop:
      * ALL
    cap_add:
      * NET_BIND_SERVICE
      * CHOWN            # nginx changes file ownership on startup
```

### Checking Container Capabilities

```bash
# Check current effective capabilities of a running container
docker exec payment-api cat /proc/1/status | grep Cap
# CapEff: 0000000000000000  <- zero capabilities (all dropped)

# Decode capability bitmask
capsh --decode=00000000a80425fb
# Useful for understanding what capabilities a container currently has
```

> ⚠️ **Security:** `CAP_SYS_ADMIN` is the most dangerous capability — it allows mounting filesystems, loading kernel modules, and dozens of other privileged operations. Never add `CAP_SYS_ADMIN` to production containers. If you think you need it, investigate whether a more specific capability satisfies the requirement.
===
---
term: Multi-Stage Build
slug: multi-stage-build
cluster: docker
---
A Dockerfile pattern that uses multiple FROM instructions to separate build-time dependencies from runtime artifacts. The final image contains only what is needed to run the application — not the compilers, test frameworks, or build tools used during the build.

+++
## Multi-Stage Build — Building Small, Secure Production Images

### What Is a Multi-Stage Build in Simple Terms?

A multi-stage build solves one of the most common Docker problems: build tools are heavy, but you only need them during the build. Your Go compiler is 500MB. Your final binary is 10MB. A single-stage Dockerfile keeps both in the image forever. A multi-stage build uses the compiler in one stage, copies only the binary to the final stage, and throws everything else away.

The result is a production image that is 5-10x smaller and has dramatically fewer CVEs because it contains no build tools, no compilers, no test frameworks — just what the running application needs.

```text
+------------------------------------------+
| Stage 1: builder                         |
| FROM node:20 AS builder                  |
| Install ALL deps (dev + prod)            |
| Copy source code                         |
| Run build (TypeScript -> JavaScript)     |
| Result: compiled output in /app/dist     |
+------------------------------------------+
         | COPY --from=builder /app/dist
         | (only the compiled output)
         v
+------------------------------------------+
| Stage 2: production (final image)        |
| FROM node:20-alpine                      |
| Install ONLY production deps             |
| Copy compiled output from builder        |
| No source code, no dev tools, no tsc     |
| Result: 180MB instead of 1.8GB           |
+------------------------------------------+
```

### Complete Multi-Stage Dockerfile Examples

**Node.js / TypeScript:**
```dockerfile
# syntax=docker/dockerfile:1

# Stage 1 — Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci                          # all deps including devDependencies
COPY . .
RUN npm run build                   # TypeScript -> dist/

# Stage 2 — Production
FROM node:20-alpine AS production
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev               # production deps only
COPY --from=builder /app/dist ./dist

RUN addgroup -S app && adduser -S app -G app
USER app

EXPOSE 8080
CMD ["node", "dist/server.js"]

# Before multi-stage: ~1.8GB
# After multi-stage:  ~178MB
```

**Go — the most dramatic size reduction:**
```dockerfile
# Stage 1 — Build
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o payment-api ./cmd/server

# Stage 2 — Final (scratch = empty image)
FROM scratch
COPY --from=builder /app/payment-api /payment-api
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
EXPOSE 8080
CMD ["/payment-api"]

# Before multi-stage: ~400MB (Go toolchain)
# After multi-stage:  ~8MB (just the binary)
```

**Python:**
```dockerfile
# Stage 1 — Build dependencies
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2 — Production
FROM python:3.11-slim AS production
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

### Naming Stages and Copying Between Them

```dockerfile
# Name a stage with AS
FROM node:20-alpine AS deps
FROM node:20-alpine AS builder
FROM node:20-alpine AS production

# Copy from a named stage
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

# Copy from a specific stage by index (0-based)
COPY --from=0 /app/output ./output

# Copy from an external image
COPY --from=nginx:1.25 /etc/nginx/nginx.conf /etc/nginx/nginx.conf
```

### Building Specific Stages

```bash
# Build only the builder stage (useful for debugging)
docker build --target builder -t payment-api:builder .

# Then get a shell inside it
docker run --rm -it payment-api:builder sh
# Inspect what was built, check for errors

# Build the final production stage (default)
docker build -t payment-api:latest .

# Compare sizes
docker images | grep payment-api
# payment-api   builder   1.82GB
# payment-api   latest    178MB
```

### Troubleshooting Reference

| Problem | Cause | Fix |
|:---|:---|:---|
| Files not found in final stage | Wrong path in COPY --from | Check exact output path in builder stage with `docker build --target builder` |
| Native module errors in Alpine final stage | musl vs glibc mismatch | Use `node:20-slim` instead of `node:20-alpine` as final base |
| Final image still large | Copying too much from builder | Only copy what is needed: `COPY --from=builder /app/dist ./dist` not `COPY --from=builder /app .` |
| Build fails on multi-platform | Architecture mismatch between stages | Use `--platform=$BUILDPLATFORM` on builder stage |

> 💡 **Tip:** Use `docker build --target builder -t debug-build .` to build and inspect the builder stage when your build is failing. You get a full shell inside the build environment with all dev tools available, making it easy to diagnose compilation or dependency errors.

> 📌 **Remember:** In a multi-stage build, only the last `FROM` stage becomes the final image. All previous stages are discarded — they exist only as intermediate build environments. The intermediate stages are cached but not pushed to the registry.

> 🔴 **Common Mistake:** Copying the entire `/app` directory from the builder stage instead of only the build output. `COPY --from=builder /app .` copies source code, node_modules, temp files, and everything else. Always copy only the specific output directory: `COPY --from=builder /app/dist ./dist`.
===
---
term: OCI Standard
slug: oci-standard
cluster: docker
---
Open Container Initiative — an open industry standard for container image format and runtime specification maintained by the Linux Foundation. OCI ensures that images built with Docker can run on containerd, podman, CRI-O, and any other OCI-compliant runtime.

+++
## OCI Standard — The Open Standard Behind Every Container

### What Is the OCI Standard in Simple Terms?

The Open Container Initiative (OCI) is an open standard that defines exactly what a container image is and how it should run. Before OCI, Docker had its own proprietary format. OCI standardised the format so that images built with any tool — Docker, Podman, Buildah, Kaniko — can run on any OCI-compliant runtime — containerd, CRI-O, runc.

```text
Before OCI:
  Docker image format = Docker-proprietary
  Only Docker could build and run Docker images
  Vendor lock-in

After OCI:
  OCI image format = open standard
  Build with: Docker, Podman, Buildah, Kaniko
  Run with: containerd, CRI-O, runc, Podman
  No vendor lock-in
```

### Two OCI Specifications

```text
OCI Image Spec:
  Defines: what a container image is
  Format: layers (tarballs), manifest (JSON), config (JSON)
  Every Docker image IS an OCI image
  docker build creates OCI-compliant images automatically

OCI Runtime Spec:
  Defines: how to run a container from an OCI image
  runc: the reference implementation
  containerd uses runc internally
  Any runtime implementing this spec can run OCI images
```

### Why OCI Matters

```bash
# Build with Docker, run with Podman (no Docker needed)
docker build -t payment-api:latest .
docker save payment-api:latest | podman load
podman run payment-api:latest
# Works because both speak OCI

# Build without Docker (in CI without Docker daemon)
# Kaniko runs inside Kubernetes, builds OCI images
kubectl run kaniko \
  --image gcr.io/kaniko-project/executor \
  -- --context=git://github.com/org/repo \
     --destination registry.razorpay.in/payment-api:latest
# Produces an OCI image that any runtime can execute

# Build with Buildah (rootless, daemonless)
buildah bud -t payment-api:latest .
buildah push registry.razorpay.in/payment-api:latest
# OCI image — works everywhere
```

### OCI and Docker — They Are the Same Format

```bash
# Inspect an image — it is an OCI manifest
docker manifest inspect nginx:1.25
# {
#   "schemaVersion": 2,
#   "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
#   "layers": [
#     {"mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip", ...}
#   ]
# }
# This is an OCI manifest — Docker and OCI specs converged

# Modern Docker images use the OCI format natively
# docker.distribution.manifest.v2 = OCI-compatible
```

### Podman — Docker-Compatible OCI Tool

```bash
# Podman is a Docker-compatible CLI that uses OCI under the hood
# No daemon required (rootless operation)
# Same commands as Docker

podman build -t myapp:latest .
podman run -d myapp:latest
podman push registry.razorpay.in/myapp:latest

# Drop-in replacement in most scripts:
alias docker=podman
# Most Docker commands work identically with Podman
```

> 📌 **Remember:** When you build a Docker image, you are actually creating an OCI image. Docker and the OCI standard are now essentially the same format. This means your images work with any modern container runtime — containerd on Kubernetes, Podman on developer laptops, or any other OCI-compliant tool — with no conversion or modification needed.
===
---
term: Overlay Network
slug: docker-overlay-network
cluster: docker
---
A multi-host Docker network driver that spans multiple Docker hosts, enabling containers on different machines to communicate as if on the same network. Used in Docker Swarm and as the conceptual foundation for understanding Kubernetes CNI networking.

+++
## Overlay Network — Connecting Containers Across Multiple Hosts

### What Is an Overlay Network in Simple Terms?

A bridge network connects containers on the same host. An overlay network connects containers across multiple hosts — containers running on different physical or virtual machines communicate as if they are on the same local network, with Docker handling all the routing transparently.

Overlay networks use VXLAN (Virtual Extensible LAN) to encapsulate container traffic inside UDP packets that travel across the real network between hosts.

```text
+------------------+      +------------------+
| Host 1           |      | Host 2           |
|                  |      |                  |
| +----------+     |      | +----------+     |
| | api      |     |      | | worker   |     |
| | 10.0.0.2 |     |      | | 10.0.0.3 |     |
| +-----+----+     |      | +-----+----+     |
|       |          |      |       |          |
|  overlay network |=====>|  overlay network  |
|  VXLAN tunnel    |      |  VXLAN tunnel     |
+------------------+      +------------------+

api pings 10.0.0.3 -> VXLAN encapsulates -> travels across real network
-> Host 2 decapsulates -> delivers to worker
Containers see a flat network — VXLAN is invisible to them
```

### Creating and Using Overlay Networks

```bash
# Overlay networks require Docker Swarm mode
docker swarm init

# Create an overlay network
docker network create \
  --driver overlay \
  --attachable \
  payment-overlay
# --attachable: allows standalone containers (not just Swarm services) to join

# Deploy a Swarm service on the overlay network
docker service create \
  --name payment-api \
  --network payment-overlay \
  registry.razorpay.in/payment-api:v3.1.0

# Services on the same overlay network find each other by service name
# Docker's built-in load balancing distributes traffic across replicas
```

### Encrypted Overlay Networks

```bash
# Create encrypted overlay (traffic encrypted with AES-GCM)
docker network create \
  --driver overlay \
  --opt encrypted \
  --attachable \
  secure-payment-overlay
# All traffic between containers encrypted
# Small performance overhead (~10%)
```

### Overlay vs Bridge — When to Use Each

| Need | Bridge | Overlay |
|:---|:---|:---|
| Single host containers | Yes | No need |
| Multiple hosts | Cannot | Yes |
| Docker Swarm services | No | Yes |
| Kubernetes (CNI) | No | Similar concept |

### Connection to Kubernetes

Kubernetes CNI plugins (Calico, Cilium, Flannel) implement the same concept as Docker overlay networks — containers on different nodes communicate as if on the same flat network. Understanding Docker overlay networks makes Kubernetes pod networking immediately intuitive.

> 📌 **Remember:** Overlay networks require Docker Swarm mode. If you are not using Swarm, you cannot create overlay networks — use bridge networks for single-host and look at Kubernetes for multi-host orchestration.
===
---
term: Port Publishing
slug: docker-port-publishing
cluster: docker
---
The mechanism by which Docker exposes a container's internal port to the host network, making the container service accessible from outside using -p host_port:container_port. Docker creates iptables DNAT rules to route traffic from the host port to the container.

+++
## Port Publishing — Making Containers Accessible From Outside

### What Is Port Publishing in Simple Terms?

A container has its own private network. By default, nobody outside the container can reach services running inside it — not even your browser on the same laptop. Port publishing creates a connection between a port on the host machine and a port inside the container, so external traffic can reach the container service.

```text
Without port publishing:
  Browser -> localhost:8080 -> HOST -> BLOCKED
  Container port 80 is private, unreachable from outside

With -p 8080:80:
  Browser -> localhost:8080 -> HOST:8080 -> DNAT -> Container:80
  Traffic redirected by iptables into the container
```

### Port Publishing Syntax

```bash
# Basic: map host port 8080 to container port 80
docker run -d -p 8080:80 nginx
# Access: curl http://localhost:8080

# Bind to a specific host interface (not all interfaces)
docker run -d -p 127.0.0.1:8080:80 nginx
# Only accessible from localhost — not from other machines on the network
# Use for admin interfaces that should not be public

# Let Docker choose a random host port
docker run -d -P nginx
# Docker picks a random port above 32768
docker port container-name
# 80/tcp -> 0.0.0.0:32769

# Map multiple ports
docker run -d -p 80:80 -p 443:443 nginx

# Map UDP port
docker run -d -p 53:53/udp dns-server

# In Docker Compose
services:
  api:
    ports:
      * "8080:8080"            # all interfaces
      * "127.0.0.1:9090:9090"  # localhost only (admin/metrics)
```

### How It Works — iptables DNAT

```bash
# Docker creates iptables rules for port publishing
sudo iptables -t nat -L DOCKER --line-numbers
# target  prot  source    destination
# DNAT    tcp   anywhere  anywhere   tcp dpt:8080 to:172.17.0.2:80
# When traffic hits host port 8080, kernel redirects to container IP:80

# EXPOSE in Dockerfile is NOT the same as port publishing
# EXPOSE is documentation only — it does NOT publish the port
EXPOSE 80   # tells readers "this container listens on 80"
            # but nobody can reach it without -p
```

### Checking Published Ports

```bash
# See all published ports for a container
docker port my-nginx
# 80/tcp -> 0.0.0.0:8080

# In docker ps output
docker ps
# PORTS
# 0.0.0.0:8080->80/tcp

# Detailed port config
docker inspect my-nginx \
  --format '{{json .NetworkSettings.Ports}}'
```

> 💡 **Tip:** Bind admin and metrics ports to `127.0.0.1` explicitly: `-p 127.0.0.1:9090:9090`. This makes Prometheus metrics and debug endpoints accessible from the server itself (for scraping) but not from the internet. A common security oversight is publishing all ports to `0.0.0.0` including ports that should never be publicly accessible.

> 🔴 **Common Mistake:** Thinking `EXPOSE` in a Dockerfile makes the container publicly accessible. `EXPOSE` is purely documentation — it has no effect on network access. You must use `-p host:container` in `docker run` to actually publish a port.
===
---
term: seccomp Profile
slug: docker-seccomp
cluster: docker
---
A Linux kernel security feature that filters which system calls a container process is allowed to make. Docker applies a default seccomp profile blocking 44 dangerous syscalls — custom profiles can restrict further for high-security workloads.

+++
## seccomp Profile — Filtering System Calls in Docker Containers

### What Is a seccomp Profile in Simple Terms?

Every action a program takes — reading a file, opening a network connection, creating a process — requires a system call (syscall) to the Linux kernel. seccomp (Secure Computing Mode) is a kernel feature that acts as a filter, blocking certain syscalls from being made.

Docker applies a default seccomp profile to every container that blocks 44 syscalls that are dangerous or unnecessary for most applications. Engineers rarely interact with seccomp directly, but understanding it helps explain why certain operations are blocked in containers.

```text
Application code
     |
     | function call (e.g., socket())
     v
C library (glibc/musl)
     |
     | syscall instruction
     v
+------------------------------------------+
| seccomp filter                           |
| Is this syscall allowed?                 |
|   YES -> pass to kernel                  |
|   NO  -> SIGKILL or EPERM               |
+------------------------------------------+
     |
     v
Linux kernel
```

### Docker's Default seccomp Profile

```bash
# Docker blocks these dangerous syscalls by default:
# keyctl (cryptographic key management)
# ptrace (process debugging/injection)
# mount (mounting filesystems)
# reboot (reboot the system)
# kexec_load (load new kernel)
# create_module (load kernel modules)
# ... and 38 more

# View the full default profile
curl https://raw.githubusercontent.com/moby/moby/master/profiles/seccomp/default.json

# Most applications never need these syscalls
# Blocking them prevents a compromised container from:
# - Debugging other processes (ptrace)
# - Loading kernel modules
# - Mounting filesystems
# - Rebooting the host
```

### Using seccomp in Docker

```bash
# Use default seccomp profile (automatic — already active)
docker run -d payment-api:latest

# Disable seccomp (NOT recommended — only for debugging)
docker run -d --security-opt seccomp=unconfined payment-api:latest

# Use a custom seccomp profile
docker run -d \
  --security-opt seccomp=/etc/docker/custom-seccomp.json \
  payment-api:latest

# In Docker Compose
services:
  api:
    security_opt:
      * seccomp:/etc/docker/custom-seccomp.json
```

### When You Need Custom Profiles

```text
Default profile blocks syscalls most apps never use
Some legitimate apps need blocked syscalls:

Strace/debugging tools:
  Need: ptrace syscall
  Solution: add ptrace to allowed list in custom profile

Java applications:
  Some JVMs need: clone3 syscall
  Solution: add clone3 to allowed list

High-security workloads:
  Want: block even more syscalls
  Solution: start with default profile, remove additional syscalls
```

> 📌 **Remember:** seccomp profiles work alongside other security controls — they do not replace USER, cap_drop, or read-only filesystems. A fully hardened container uses all four: non-root user, dropped capabilities, read-only filesystem, and seccomp filtering. Each layer adds independent protection.
===
---
term: Union Filesystem (OverlayFS)
slug: overlayfs
cluster: docker
---
The copy-on-write filesystem that Docker uses to layer image layers on top of each other. Each layer is immutable and shared across containers using the same image — only the top read-write layer is unique per container.

+++
## Union Filesystem (OverlayFS) — How Docker Layers Work

### What Is OverlayFS in Simple Terms?

OverlayFS is the Linux filesystem that makes Docker images and containers efficient. Instead of copying gigabytes of data for every container, Docker stacks read-only image layers and adds a thin read-write layer on top for each container. All containers running from the same image share the image layers — only their individual changes are stored separately.

The name "union filesystem" comes from the fact that it presents a unified view of multiple underlying directories merged together.

```text
+------------------------------------------+
| Container Read-Write Layer (unique)      |
| /app/logs/app.log (created at runtime)   |
| /etc/nginx/conf.d/site.conf (modified)   |
+==========================================+
| Image Layer 4: App source code           |
| /app/dist/server.js                      |
| /app/dist/routes.js                      |
+==========================================+
| Image Layer 3: npm node_modules          |
| /app/node_modules/express/               |
+==========================================+
| Image Layer 2: package.json              |
| /app/package.json                        |
+==========================================+
| Image Layer 1: node:20-alpine base       |
| /usr/bin/node                            |
| /usr/lib/                                |
| /bin/sh                                  |
+==========================================+

Container sees ONE unified filesystem:
  /usr/bin/node    (from Layer 1)
  /app/package.json (from Layer 2)
  /app/node_modules/ (from Layer 3)
  /app/dist/       (from Layer 4)
  /app/logs/       (from RW layer)
```

### How OverlayFS Works on Disk

```bash
# OverlayFS uses three directories:
# lowerdir = read-only image layers (stacked)
# upperdir = container's read-write layer
# workdir  = temporary working directory (OverlayFS internal)
# merged   = the unified view the container sees

# On the host, Docker stores layers at:
ls /var/lib/docker/overlay2/
# a84f9c2b1d3e...  (layer 1 — base image)
# b72c8a9f4e1d...  (layer 2 — package.json)
# c91d8b3f2a5e...  (layer 3 — node_modules)
# d03e5f4a6b7c...  (layer 4 — app source)
# e15f8g5b7c8d...  (container RW layer — unique per container)

# Each directory contains the files added by that layer
ls /var/lib/docker/overlay2/a84f9c2b1d3e/diff/
# bin/ usr/ lib/ etc/  <- Alpine Linux base files
```

### Copy-on-Write — How Modifications Work

```bash
# When a container modifies a file from a read-only layer:
# 1. Docker copies the file UP to the read-write layer (copy-on-write)
# 2. Container modifies the copy in the read-write layer
# 3. Original read-only layer is untouched

# Example: container modifies /etc/nginx/nginx.conf (from base image)
docker exec my-nginx sh -c 'echo "# modified" >> /etc/nginx/nginx.conf'

# What happened on disk:
# Original /etc/nginx/nginx.conf in read-only Layer 1 = UNCHANGED
# A copy of nginx.conf now exists in the RW layer with the modification
# Other containers using the same image still see the original

# Consequence: modifying large files in containers is expensive
# A 100MB database file modified in a container:
# - Full 100MB copied to RW layer on first modification
# - All subsequent modifications are in-place on the RW layer copy
# This is why databases should use volumes, not the container filesystem
```

### Layer Sharing — Storage Efficiency

```bash
# Multiple containers running from the same image
docker run -d --name api-1 payment-api:v3.1.0
docker run -d --name api-2 payment-api:v3.1.0
docker run -d --name api-3 payment-api:v3.1.0

# On disk:
# Image layers (shared): ~200MB (one copy for all three containers)
# api-1 RW layer: ~1MB (only api-1's changes)
# api-2 RW layer: ~1MB (only api-2's changes)
# api-3 RW layer: ~1MB (only api-3's changes)
# Total: ~203MB (not 600MB)

# Without OverlayFS (VMs or full copies):
# vm-1: 200MB
# vm-2: 200MB
# vm-3: 200MB
# Total: 600MB

# docker system df shows actual storage usage
docker system df
# TYPE      TOTAL   ACTIVE   SIZE    RECLAIMABLE
# Images    5       3        892MB   240MB
# Containers 3      3        3.2MB   0B
# Volumes   2       2        1.5GB   0B
```

### Performance Implications

```bash
# OverlayFS is fast for reads (native filesystem speed)
# OverlayFS is slower for first write to a new file (copy-up cost)
# OverlayFS is NOT suitable for database workloads:

# BAD: Database storing data in container filesystem
docker run -d postgres:15
# Every database write goes through OverlayFS
# First write to any file = copy-up from read-only layer
# Performance: 40-60% slower than native filesystem

# GOOD: Database storing data in a volume
docker run -d -v postgres-data:/var/lib/postgresql/data postgres:15
# Database writes go directly to the volume (native filesystem)
# OverlayFS is bypassed for volume paths
# Performance: native filesystem speed
```

> 💡 **Tip:** Run `docker system df -v` to see the size of each image layer and each container's read-write layer. This tells you exactly how much storage each container is consuming above the shared image layers — useful for identifying containers that are writing large amounts of data to their container filesystem instead of a volume.

> 📌 **Remember:** When you delete a file inside a container, OverlayFS does not delete the original from the read-only layer — it adds a "whiteout" file in the read-write layer that marks the file as deleted. The original bytes are still in the image layer on disk. This is why `RUN rm -rf /tmp/large-file` in a Dockerfile does not reduce image size if the large file was in a previous layer.

> 🔴 **Common Mistake:** Storing database data or large files in the container filesystem instead of a Docker volume. The container filesystem uses OverlayFS, which has overhead on writes and is deleted when the container is removed. Always use named volumes for any data that must persist or that is written frequently.
===
---
term: Volume Mount
slug: volume-mount
cluster: docker
---
A configuration that connects a directory or file from outside a container into the container's filesystem, making data accessible to the container process. Docker supports three mount types: named volumes, bind mounts, and tmpfs.

+++
## Volume Mount — Connecting Storage to Docker Containers

### What Is a Volume Mount in Simple Terms?

By default, everything a Docker container writes to disk disappears when the container is removed. A volume mount solves this — it connects a storage location from outside the container into the container's filesystem, so data persists beyond the container's lifetime.

Think of it like plugging an external hard drive into a laptop. The files on the drive are accessible while the drive is plugged in. When you unplug it (stop the container), the files are still on the drive. Plug it into a different laptop (new container), the same files are there.

```text
+------------------------------------------+
| Docker Container                         |
|                                          |
| /app/          <- container filesystem   |
| /tmp/          <- container filesystem   |
| /var/lib/postgresql/data  <- MOUNTED     |
|                |                         |
+----------------|-------------------------+
                 |
                 | volume mount
                 |
+----------------|-------------------------+
| Host           |                         |
| /var/lib/docker/volumes/pgdata/_data     |
| (named volume managed by Docker)         |
+------------------------------------------+
```

### Three Mount Types

```text
+------------------------------------------+
| Named Volume                             |
| -v postgres-data:/var/lib/postgresql/data|
|                                          |
| Managed by Docker                        |
| Stored at /var/lib/docker/volumes/       |
| Survives container removal               |
| Best for: production data (databases)    |
+------------------------------------------+

+------------------------------------------+
| Bind Mount                               |
| -v /host/path:/container/path            |
|                                          |
| Host path mapped directly                |
| Changes on host appear in container      |
| Changes in container appear on host      |
| Best for: dev hot-reload, config files   |
+------------------------------------------+

+------------------------------------------+
| tmpfs Mount                              |
| --tmpfs /tmp                             |
|                                          |
| In-memory only (RAM)                     |
| Never written to disk                    |
| Lost when container stops                |
| Best for: sensitive temp files, caches   |
+------------------------------------------+
```

### Named Volumes — Production Persistent Storage

```bash
# Create a named volume
docker volume create postgres-data

# Mount it when running a container
docker run -d \
  --name postgres \
  -v postgres-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

# Data persists — remove and recreate container, data is still there
docker rm -f postgres
docker run -d \
  --name postgres-new \
  -v postgres-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15
# All your tables and data are still there

# List volumes
docker volume ls
# DRIVER    VOLUME NAME
# local     postgres-data

# Inspect a volume
docker volume inspect postgres-data
# Shows mountpoint: /var/lib/docker/volumes/postgres-data/_data

# Remove a volume (permanent data deletion)
docker volume rm postgres-data
```

### Bind Mounts — Development Hot Reloading

```bash
# Mount current directory into container
docker run -d \
  --name dev-api \
  -p 3000:3000 \
  -v $(pwd)/src:/app/src \
  node:20-alpine \
  node /app/src/server.js
# Edit src/server.js on your host
# Container sees changes immediately — no rebuild needed

# Mount a config file (read-only)
docker run -d \
  --name nginx \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro \
  nginx:1.25
# :ro = read-only, container cannot modify the host file

# Inspect mounts on a running container
docker inspect postgres \
  --format '{{range .Mounts}}{{.Type}} {{.Source}} -> {{.Destination}}{{println}}{{end}}'
# volume /var/lib/docker/volumes/pgdata/_data -> /var/lib/postgresql/data
```

### Volume Mounts in Docker Compose

```yaml
version: "3.8"

services:
  api:
    image: payment-api:latest
    volumes:
      # Named volume
      * payment-data:/app/data
      # Bind mount for dev hot-reload
      * ./src:/app/src
      # Config file injection (read-only)
      * ./config/prod.json:/app/config/prod.json:ro
      # tmpfs for temp files
      * type: tmpfs
        target: /tmp

  postgres:
    image: postgres:15
    volumes:
      * postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:    # declared at top level — Docker manages it
  payment-data:
```

### Backup and Restore

```bash
# Backup a named volume to a tar file
docker run --rm \
  -v postgres-data:/source:ro \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/postgres-backup.tar.gz -C /source .

# Restore from backup
docker volume create postgres-data-restored
docker run --rm \
  -v postgres-data-restored:/target \
  -v $(pwd):/backup:ro \
  alpine \
  tar xzf /backup/postgres-backup.tar.gz -C /target
```

### When to Use Each Mount Type

| Use Case | Mount Type | Why |
|:---|:---|:---|
| PostgreSQL data | Named volume | Persists, Docker-managed, easy backup |
| Redis persistence | Named volume | Survives restarts |
| Dev code hot-reload | Bind mount | Host edits appear instantly in container |
| Config file injection | Bind mount (`:ro`) | Use host file without rebuilding image |
| Sensitive temp files | tmpfs | Never written to disk |
| High-speed scratch space | tmpfs | Fastest I/O, no persistence needed |

> 💡 **Tip:** Use the `--mount` flag syntax instead of `-v` for clarity in scripts — `--mount type=volume,source=pgdata,target=/var/lib/postgresql/data`. It is more verbose but each option is named, making it impossible to mix up source and target.

> 📌 **Remember:** `docker compose down` keeps volumes safe. `docker compose down -v` deletes all volumes and all data permanently. Never run `down -v` on a production system unless you intend to destroy all data.

> 🔴 **Common Mistake:** Using bind mounts in production with a host path that might not exist on every server. Bind mounts require the exact host path to exist and have correct permissions. Named volumes are created automatically by Docker if they do not exist. Use named volumes in production, bind mounts in development only.

> ⚠️ **Security:** Be careful when bind-mounting host directories into containers. A container with a bind mount to a sensitive directory (like `/etc` or `/root`) can read host system files. Always use `:ro` (read-only) for config files and never bind-mount directories that contain credentials or SSH keys into production containers.
===
