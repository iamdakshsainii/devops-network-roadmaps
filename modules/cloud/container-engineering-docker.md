---
title: "Container Engineering with Docker"
slug: "container-engineering-docker"
tags: "DOCKER,CONTAINERS,DEVOPS,CLOUD,DOCKERFILE"
description: "Master Docker from first principles - images, containers, Dockerfiles, volumes, networking, and Docker Compose to containerize real-world applications."
primaryKeyword: "docker container engineering"
---

## Understanding Why Containers Changed Everything

"It works on my machine" is the phrase that ended countless production deployments. A developer builds a Node.js app on Ubuntu 22.04 with Node 20. The CI server runs Amazon Linux 2 with Node 16. The staging environment has a different npm version. The production environment has conflicting system library versions. Nothing matches. Nothing is reproducible.

Containers solve this by packaging the application and everything it needs - runtime, libraries, dependencies, environment variables, configuration - into a single portable unit. That unit runs identically on a developer's laptop, a CI runner, and a production EC2 instance. The environment is part of the artifact.

### Virtual machines vs containers

The key difference is what gets isolated:

    Virtual Machine:                    Container:
    +-------------------------+          +------------------+
    |    Your App             |          |   Your App       |
    |    Your Runtime         |          |   Your Runtime   |
    |    Guest OS (full)      |          +------------------+
    |    Hypervisor           |          |   Container      |
    |    Host OS              |          |   Runtime        |
    |    Hardware             |          |   Host OS Kernel |
    +-------------------------+          |   Hardware       |
    Boot time: 30-90 seconds             +------------------+
    Size: GBs                           Start time: <1 second
    Memory: 512MB+ overhead             Size: MBs
                                        Memory: near-zero overhead

Containers share the host OS kernel. They use Linux namespaces to isolate processes and cgroups to limit resource usage. The result is near-native performance with startup times measured in milliseconds.

> 📌 **Remember:** Containers are not virtual machines. A Docker container on Linux uses the Linux kernel directly. A Docker container on Mac or Windows runs inside a thin Linux VM first (Docker Desktop handles this). In production on Linux EC2 instances, containers have essentially bare-metal performance.

---

## Installing Docker and Running Your First Container

```bash
## Install Docker on Ubuntu (the official way)
curl -fsSL https://get.docker.com | sh

## Add your user to the docker group (avoids needing sudo)
sudo usermod -aG docker ubuntu
newgrp docker  ## apply group change without logging out

## Verify installation
docker --version
## Docker version 27.x.x, build abc123

## Run your first container
docker run hello-world
```

> **Note:** `docker run hello-world` pulls the `hello-world` image from Docker Hub if it is not cached locally, starts a container, prints a message, and exits. This confirms Docker is installed and can reach Docker Hub.

### The docker run anatomy

```bash
docker run \
    --name razorpay-api \        ## give the container a name
    -d \                         ## detached mode (runs in background)
    -p 3000:3000 \               ## host_port:container_port mapping
    -e NODE_ENV=production \     ## environment variable
    -e DB_HOST=10.0.10.50 \
    -v /opt/myapp/logs:/app/logs \ ## host_path:container_path volume mount
    --memory 512m \              ## limit container to 512MB RAM
    --cpus 1.5 \                 ## limit to 1.5 CPU cores
    node:20-alpine \             ## image name:tag
    node server.js               ## command to run inside container
```

```bash
## See running containers
docker ps

## See all containers (including stopped ones)
docker ps -a

## See container resource usage in real time
docker stats

## Stop a running container
docker stop razorpay-api

## Remove a stopped container
docker rm razorpay-api

## Force stop and remove in one command
docker rm -f razorpay-api
```

---

## Understanding Docker Images and Layers

Before you can run a container, you need an **image** - the immutable blueprint that defines the container's filesystem. Images are built in layers. Each instruction in a Dockerfile creates a new layer. Layers are cached and shared across images, which is why pulling a second Node.js image is much faster than the first - you already have the base layers.

### How Docker image layers work

FROM node:20-alpine         <- Layer 1: Node.js runtime on Alpine Linux
    WORKDIR /app                <- Layer 2: Creates /app directory
    COPY package*.json ./       <- Layer 3: Adds package files
    RUN npm ci                  <- Layer 4: Installs dependencies (large, cached)
    COPY . .                    <- Layer 5: Copies app source code
    CMD ["node", "server.js"]   <- Layer 6: Metadata (no new filesystem layer)

When you change your source code and rebuild, Docker only rebuilds from Layer 5 onward - Layer 4 (the expensive `npm ci`) is cached. This is why the order of Dockerfile instructions matters enormously for build performance.

```bash
## Pull an image from Docker Hub
docker pull node:20-alpine

## List locally available images
docker images

## Inspect image layers
docker history node:20-alpine

## Remove an image
docker rmi node:20-alpine

## Pull a specific image from AWS ECR (private registry)
aws ecr get-login-password --region ap-south-1 | \
    docker login --username AWS --password-stdin \
    123456789012.dkr.ecr.ap-south-1.amazonaws.com

docker pull 123456789012.dkr.ecr.ap-south-1.amazonaws.com/razorpay-api:v1.4.2
```

---

## Writing Production-Grade Dockerfiles

Most engineers write Dockerfiles that work but are large, slow to build, or insecure. A production Dockerfile needs to be: small (less attack surface, faster deploys), reproducible (pinned versions), and built efficiently (layer caching maximized).

### A bad Dockerfile (and why it is bad)

```dockerfile
FROM node:latest                 ## "latest" breaks reproducibility
WORKDIR /app
COPY . .                         ## copies everything including node_modules
RUN npm install                  ## installs devDependencies too
EXPOSE 3000
CMD node server.js               ## root user, no exec form
```

Problems: `latest` tag changes without notice and breaks your build. Copying everything first means any source change invalidates the npm install cache. `npm install` includes devDependencies you do not need in production.

### A production-grade Dockerfile

```dockerfile
## Stage 1: Build dependencies
FROM node:20-alpine AS builder
WORKDIR /app

## Copy package files first (cached layer - only invalidated when deps change)
COPY package.json package-lock.json ./

## Install only production dependencies
RUN npm ci --only=production

## Stage 2: Final runtime image (no build tools)
FROM node:20-alpine AS runtime

## Create non-root user for security
RUN addgroup -g 1001 -S nodejs && \
    adduser -S appuser -u 1001 -G nodejs

WORKDIR /app

## Copy only what we need from the builder stage
COPY --from=builder /app/node_modules ./node_modules
COPY --chown=appuser:nodejs . .

## Switch to non-root user
USER appuser

## Document the port (does not actually publish it)
EXPOSE 3000

## Health check - Docker can monitor container health
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

## exec form (no shell) - signals reach the app directly
CMD ["node", "server.js"]
```

> **Note:** Multi-stage builds are the right pattern for any compiled language (Go, Java, Rust) or any project with build tools. The `builder` stage can include compilers, test runners, and build dependencies. The final stage only contains the runtime and the compiled output. The result image can be 10x smaller.

```bash
## Build the image
docker build -t razorpay-api:v1.4.2 .

## Build with build arguments (for dynamic values)
docker build \
    --build-arg NODE_ENV=production \
    --build-arg APP_VERSION=v1.4.2 \
    -t razorpay-api:v1.4.2 .

## Build and push to ECR in one workflow
docker build -t razorpay-api:v1.4.2 .
docker tag razorpay-api:v1.4.2 123456789012.dkr.ecr.ap-south-1.amazonaws.com/razorpay-api:v1.4.2
docker push 123456789012.dkr.ecr.ap-south-1.amazonaws.com/razorpay-api:v1.4.2
```

> ⚠️ **Security:** Never run containers as root in production. A container compromise where the process runs as root can break out of the container more easily and has full filesystem access. Always create a dedicated user with the minimum permissions needed, as shown in the Dockerfile above.

---

## Managing Data with Docker Volumes

Containers are ephemeral - when a container is removed, everything written to its filesystem is gone. For databases, logs, uploaded files, and any other persistent data, you need **volumes**.

### Three types of data persistence

**Named volumes** - managed by Docker, stored in `/var/lib/docker/volumes/`. Best for databases:

```bash
## Create a named volume
docker volume create postgres-data

## Run PostgreSQL with a persistent volume
docker run -d \
    --name postgres-prod \
    -e POSTGRES_USER=razorpay \
    -e POSTGRES_PASSWORD=SecurePass@2026 \
    -e POSTGRES_DB=payments \
    -v postgres-data:/var/lib/postgresql/data \
    -p 5432:5432 \
    postgres:16-alpine

## List volumes
docker volume ls

## Inspect volume location
docker volume inspect postgres-data
```

**Bind mounts** - mount a specific host directory into the container. Best for development:

```bash
## Mount current directory into container (for live code reload in dev)
docker run -d \
    --name dev-server \
    -v $(pwd):/app \
    -v /app/node_modules \    ## anonymous volume to preserve container's node_modules
    -p 3000:3000 \
    -e NODE_ENV=development \
    node:20-alpine \
    sh -c "npm install && npm run dev"
```

> 🔴 **Common Mistake:** Using bind mounts in production because "it's simpler." Bind mounts tie your container to a specific host path, breaking portability. Named volumes work correctly when containers move between hosts (ECS task rescheduling, for example). Use bind mounts only in development.

---

## Docker Networking for Multi-Container Applications

By default, containers are isolated from each other. For a web server to reach a database in another container, they need to be on the same Docker network. Docker's built-in DNS resolves container names to IPs automatically within a network.

```bash
## Create a user-defined bridge network
docker network create razorpay-network

## Run Redis on the network
docker run -d \
    --name redis-cache \
    --network razorpay-network \
    redis:7-alpine

## Run the app on the same network - it can reach Redis by name
docker run -d \
    --name api-server \
    --network razorpay-network \
    -e REDIS_URL=redis://redis-cache:6379 \
    -p 3000:3000 \
    razorpay-api:v1.4.2

## Verify the app can reach Redis by DNS name
docker exec api-server ping -c 3 redis-cache
```

> **Note:** `redis://redis-cache:6379` works because Docker's built-in DNS resolver maps container names to their IP addresses on the same user-defined network. This only works on user-defined networks - NOT on the default bridge network. Always create a named network for multi-container apps.

---

## Docker Compose for Local Development

Running five `docker run` commands to start a local development environment is fragile and hard to share. **Docker Compose** defines a multi-container application in a YAML file, making the entire environment reproducible in one command.

```yaml
## docker-compose.yml for a Swiggy-like order service
version: '3.9'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: orders
      DB_USER: swiggy
      DB_PASSWORD: swiggy_dev_pass
      REDIS_URL: redis://redis:6379
    volumes:
      - .:/app                 ## live reload - source changes reflect immediately
      - /app/node_modules      ## preserve container's node_modules
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: swiggy
      POSTGRES_PASSWORD: swiggy_dev_pass
      POSTGRES_DB: orders
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U swiggy -d orders"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru

volumes:
  postgres-data:
```

```bash
## Start all services (builds images if needed)
docker compose up -d

## See all running services and their ports
docker compose ps

## See logs from all services
docker compose logs -f

## See logs from a specific service
docker compose logs -f api

## Restart a single service (useful after config change)
docker compose restart api

## Stop all services (data in volumes is preserved)
docker compose down

## Stop and remove volumes (wipes database)
docker compose down -v

## Rebuild an image after Dockerfile change
docker compose build api
docker compose up -d api
```

---

## Hands-on Lab - Containerize a Node.js API with PostgreSQL

Containerize a real API server with a database backend, from scratch to running with Docker Compose.

1. Create the project structure:
```bash
mkdir order-service && cd order-service
mkdir -p db src
```

2. Create a simple Express API:
```bash
cat > src/app.js << 'EOF'
const express = require('express');
const { Pool } = require('pg');

const pool = new Pool({
    host: process.env.DB_HOST || 'localhost',
    port: process.env.DB_PORT || 5432,
    database: process.env.DB_NAME || 'orders',
    user: process.env.DB_USER || 'admin',
    password: process.env.DB_PASSWORD || 'password'
});

const app = express();
app.use(express.json());

app.get('/health', (req, res) => res.json({ status: 'ok' }));

app.get('/orders', async (req, res) => {
    const result = await pool.query('SELECT * FROM orders ORDER BY created_at DESC LIMIT 10');
    res.json(result.rows);
});

app.post('/orders', async (req, res) => {
    const { customer, amount } = req.body;
    const result = await pool.query(
        'INSERT INTO orders (customer, amount) VALUES ($1, $2) RETURNING *',
        [customer, amount]
    );
    res.status(201).json(result.rows[0]);
});

app.listen(3000, () => console.log('Order service running on port 3000'));
EOF
```

3. Create the database init script:
```bash
cat > db/init.sql << 'EOF'
CREATE TABLE IF NOT EXISTS orders (
    id SERIAL PRIMARY KEY,
    customer VARCHAR(100) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO orders (customer, amount) VALUES ('rahul@swiggy.com', 450.00);
INSERT INTO orders (customer, amount) VALUES ('priya@flipkart.com', 1200.50);
EOF
```

4. Create package.json and install deps:
```bash
cat > package.json << 'EOF'
{"name": "order-service", "version": "1.0.0", "main": "src/app.js",
 "dependencies": {"express": "^4.18.0", "pg": "^8.11.0"}}
EOF
```

5. Create the Dockerfile and docker-compose.yml as shown in the previous sections, then start everything:
```bash
docker compose up -d
docker compose ps
## Verify all services are running and healthy
```

6. Test the API:
```bash
## Get all orders
curl http://localhost:3000/orders

## Create a new order
curl -X POST http://localhost:3000/orders \
    -H "Content-Type: application/json" \
    -d '{"customer": "daksh@razorpay.com", "amount": 2500.00}'

## Get orders again to confirm it was saved
curl http://localhost:3000/orders
```

7. Verify data survives container restart:
```bash
docker compose restart api
sleep 5
curl http://localhost:3000/orders
## Data should still be there (it is in the postgres-data volume)
```

**Expected result:** API is serving requests, PostgreSQL data persists across restarts, and the entire environment starts with `docker compose up -d`.

---

## Quick Reference and Common Mistakes

| Command | :--- | Purpose |
|:---|:---|:---|
| `docker ps` | List running containers | |
| `docker ps -a` | List all containers | |
| `docker logs -f <name>` | Follow container logs | |
| `docker exec -it <name> sh` | Open shell in container | |
| `docker stats` | Live resource usage | |
| `docker compose up -d` | Start all services | |
| `docker compose down -v` | Stop and wipe volumes | |
| `docker system prune -a` | Remove all unused images/containers | |

**Not pinning image tags.** `FROM node:latest` pulls whatever is current today. Six months later, `latest` is a different version, your build breaks. Always pin to a specific version: `FROM node:20.15-alpine3.20`. Treat image tags the same way you treat dependency versions.

**Large images from copying node_modules.** If you `COPY . .` before `npm ci`, and your local `node_modules` exists, Docker copies it into the image. Add `node_modules` to `.dockerignore`. Better - use multi-stage builds so only the server-built modules end up in the final image.

**No `.dockerignore` file.** Without `.dockerignore`, `docker build` sends your entire directory as build context to the daemon - including `.git/`, `node_modules/`, logs, and credentials. Create a `.dockerignore` with at minimum: `node_modules`, `.git`, `*.log`, `.env`.

**Storing secrets in environment variables passed via `docker run -e`.** These are visible in `docker inspect` output and process tables. Use Docker secrets (for Swarm), Kubernetes secrets, or AWS Secrets Manager. Never put plaintext credentials in environment variables for production containers.

**Debugging containers by committing changes.** Engineers sometimes `docker exec` into a container, make changes, and expect them to persist. Changes to a running container's filesystem are lost when the container restarts. Fix the Dockerfile or volume mounts and rebuild.

