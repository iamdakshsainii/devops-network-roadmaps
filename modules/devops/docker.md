---
title: "Docker"
slug: "docker-containerization"
tags: "DOCKER, CONTAINERS, DOCKERFILE, DOCKER-COMPOSE, CONTAINER-NETWORKING, CONTAINERIZATION"
description: "Learn Docker from the ground up - understand containers, images, Dockerfile, volumes, networking, and Docker Compose. This module takes you from zero to confidently building, running, and shipping containerized applications the way it's done in real DevOps and cloud environments."
primaryKeyword: ""
---

## What is Docker and Why It Matters

Docker is a containerization platform that lets you build, run, and ship applications inside lightweight isolated environments called **containers**. It was created in 2013 and has since become the standard tool for packaging software in DevOps, cloud, and backend engineering.

Before Docker, deploying an application meant manually installing all its dependencies on every server - and hoping nothing broke between environments. Docker solves this completely.

### The Core Idea

A Docker container bundles your application code, runtime, libraries, and system dependencies into one portable unit. That unit runs the same way on your laptop, your teammate's machine, and a production server.

> Think of it like a shipping container - the same box that loads onto a truck loads onto a ship loads onto a train. The contents don't care what carries them.

### Why Docker Dominates DevOps

| Fact | Detail |
|---|---|
| Web servers | 96% of the world's web servers run Linux — Docker targets this natively |
| Docker containers | Every container is a Linux environment |
| Kubernetes | Every node in a Kubernetes cluster runs containers |
| Cloud providers | AWS, GCP, Azure all use containers as the fundamental compute unit |
| CI/CD | GitHub Actions, GitLab CI, Jenkins all run pipelines inside containers |
| Cost | No licensing fees — Docker is free and open source |

### Containers vs Virtual Machines

This is the most important concept to understand before going further.

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778482588/uploads/ric0rlafg00rtphcd4fb.png)


| Feature | Container | Virtual Machine |
|---|---|---|
| Startup time | Milliseconds | Minutes |
| Size | MBs (Ubuntu image = 22 MB) | GBs (Ubuntu VM = 2.3 GB) |
| OS sharing | Shares host kernel | Full guest OS per VM |
| Isolation | Process-level | Full hardware-level |
| Portability | Extremely portable | Depends on hypervisor |
| Performance | Near-native | Overhead from hypervisor |
| Security | Less isolated | More isolated |
| Management | Lightweight, easy | Heavier, complex |

Containers are roughly **100x smaller** than equivalent VMs. That is why they are the default unit of deployment in modern infrastructure.

### Why Containers Are Lightweight

Containers share the host operating system kernel. They do not include a full OS — only the application code and the minimum libraries it needs to run.

What a container image **includes:**
* `/bin` — basic executables like `ls`, `cp`, `ps`
* `/etc` — configuration files
* `/lib` — shared libraries the app needs
* `/usr` — user utilities and application files
* `/var` — logs, temporary data

What a container **uses from the host OS** (not included in the image):
* The kernel itself — system calls go directly to the host kernel
* Networking stack — host network hardware is shared
* Namespaces — Linux feature that provides process, network, and filesystem isolation
* Control groups (cgroups) — Linux feature that limits CPU and memory per container

---

## Docker Architecture

Understanding Docker's internal architecture helps you debug problems, optimize builds, and design systems correctly.

### The Three-Layer Architecture

When Docker was first released it was a single monolithic binary. It has since been split into three separate components that each handle a specific responsibility.
![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778483281/uploads/khqsyojrbzepojviadrv.png)

### Docker Client

The Docker client (`docker`) is the command-line tool you interact with every day. When you type `docker run nginx`, the client does not actually run anything itself — it sends that instruction to the Docker daemon via the Docker API.

The client communicates over a Unix socket at `/var/run/docker.sock` by default, or over TCP if Docker is configured for remote access.

### Docker Daemon

The Docker daemon (`dockerd`) is the brain of Docker. It runs as a background service and is responsible for:
* Receiving API requests from the client
* Building images from Dockerfiles
* Managing the full lifecycle of containers
* Managing networks and volumes
* Communicating with `containerd` to actually run containers

If `dockerd` stops running, Docker is completely non-functional.

### containerd

`containerd` is a daemon that `dockerd` calls to handle the lower-level work:
* Pulling images from registries
* Managing image storage on disk
* Creating and managing the container's lifecycle (start, stop, pause, delete)

`containerd` exposes a gRPC API that `dockerd` uses. It is also the container runtime used directly by Kubernetes.

### runc

`runc` is the lowest-level component. It is responsible for actually creating and running containers by:
* Creating Linux **namespaces** — isolates the container's view of the system (PID, network, filesystem, hostname)
* Creating Linux **cgroups** — limits and enforces resource usage (CPU, memory, I/O)
* Executing the container's process inside that isolated environment

`runc` implements the OCI (Open Container Initiative) specification, which is the industry standard for how containers must behave.

### Docker Registry

A Docker registry is a storage server for Docker images. When you run `docker pull nginx`, Docker contacts a registry to download the image.

| Registry | Type | URL |
|---|---|---|
| Docker Hub | Public, default | hub.docker.com |
| Amazon ECR | Private, AWS | aws.amazon.com/ecr |
| Google Artifact Registry | Private, GCP | cloud.google.com |
| GitHub Container Registry | Private/Public | ghcr.io |
| Self-hosted | Private | Your own server |

### Docker Lifecycle

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778561567/uploads/v35z5dx18a6v7aeuc6ak.png)


---

## Installing Docker

### On Ubuntu / Debian (Recommended for Servers)

```bash
# Update package index
sudo apt update

# Install Docker
sudo apt install docker.io -y

# Start Docker daemon
sudo systemctl start docker

# Enable Docker to start on boot
sudo systemctl enable docker

# Verify installation
sudo systemctl status docker
```

### Grant Your User Access to Docker

By default, only `root` can run Docker commands. To allow your normal user to run Docker without `sudo`:

```bash
# Add your user to the docker group
sudo usermod -aG docker $USER

# Apply the group change (or log out and log back in)
newgrp docker
```

> You must log out and log back in for this change to take full effect in all terminal sessions.

### Verify Docker is Working

```bash
docker run hello-world
```

Expected output includes:

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### On macOS / Windows

Download and install **Docker Desktop** from [docs.docker.com/get-docker](https://docs.docker.com/get-docker/). Docker Desktop includes the daemon, client, Docker Compose, and a GUI dashboard.

---

## Docker Images

An image is a **read-only template** used to create containers. Think of it as a blueprint — the image is the plan, the container is the running building.

### How Images Work — Layers

Every image is made up of multiple **read-only layers** stacked on top of each other. Each instruction in a Dockerfile creates one layer.

    +----------------------------+
    |  CMD ["python", "app.py"]  |  <- Layer 4 (tiny, metadata)
    +----------------------------+
    |  COPY . /app               |  <- Layer 3 (your source code)
    +----------------------------+
    |  RUN pip install -r req... |  <- Layer 2 (installed packages)
    +----------------------------+
    |  FROM python:3.11-slim     |  <- Layer 1 (base OS + Python)
    +----------------------------+

When you change your source code and rebuild, only Layer 3 and above are rebuilt. Layers below are **cached** and reused. This makes builds very fast.

When a container starts, Docker adds one additional **writable layer** on top. All changes inside the running container go into this writable layer. When the container stops, that writable layer is discarded — the image layers below remain unchanged.

### Essential Image Commands

```bash
# Pull an image from Docker Hub
docker pull nginx

# Pull a specific version (tag)
docker pull nginx:1.25-alpine

# List all images on your machine
docker images

# Detailed info about an image
docker image inspect nginx

# Show the history of an image (all its layers)
docker history nginx

# Tag an image with a new name
docker tag nginx:latest myrepo/my-nginx:v1

# Remove an image
docker rmi nginx

# Remove all images not used by any container
docker image prune -a

# Remove all dangling images (untagged intermediate layers)
docker image prune
```

### Image Naming Convention

```
registry/repository:tag

docker.io/library/nginx:latest
^         ^       ^     ^
|         |       |     |
registry  repo    name  version

# Short form (Docker Hub is the default registry)
nginx:latest
nginx:1.25-alpine
ubuntu:22.04
```

If no tag is provided, Docker uses `:latest` by default.

---

## Dockerfile

A Dockerfile is a plain text file that contains instructions for building a Docker image. Docker reads the file top to bottom and executes each instruction in order.

### Minimal Example

```dockerfile
FROM ubuntu:22.04
WORKDIR /app
COPY . /app
RUN apt-get update && apt-get install -y python3 python3-pip
RUN pip3 install -r requirements.txt
EXPOSE 5000
CMD ["python3", "app.py"]
```

### Complete Dockerfile Instructions Reference

```dockerfile
# ─── FROM ─────────────────────────────────────────────────────────────────────
# Every Dockerfile must start with FROM. Sets the base image.
FROM ubuntu:22.04

# Use an alias for multi-stage builds
FROM golang:1.21 AS builder

# ─── LABEL ────────────────────────────────────────────────────────────────────
# Metadata for your image. Visible with docker image inspect.
LABEL maintainer="yourname@example.com"
LABEL version="1.0"
LABEL description="My application"

# ─── ARG ──────────────────────────────────────────────────────────────────────
# Build-time variables. Available ONLY during docker build, not at runtime.
ARG APP_VERSION=1.0
ARG PORT=8080

# Pass at build time: docker build --build-arg PORT=9000 .

# ─── ENV ──────────────────────────────────────────────────────────────────────
# Environment variables. Available at both build time AND runtime.
ENV NODE_ENV=production
ENV PORT=3000
ENV DB_HOST=localhost

# ─── WORKDIR ──────────────────────────────────────────────────────────────────
# Sets the working directory for all following instructions.
# Creates the directory if it doesn't exist.
WORKDIR /app

# ─── COPY ─────────────────────────────────────────────────────────────────────
# Copies files from build context (your project directory) into the image.
COPY package.json /app/
COPY . /app/

# Copy with ownership (important for security)
COPY --chown=appuser:appuser . /app/

# Copy from a previous build stage
COPY --from=builder /app/binary /usr/local/bin/

# ─── ADD ──────────────────────────────────────────────────────────────────────
# Like COPY but also supports URLs and auto-extracts .tar files.
ADD https://example.com/file.tar.gz /tmp/
ADD archive.tar.gz /app/

# Rule: Use COPY for local files. Use ADD only when you need URL or tar extraction.

# ─── RUN ──────────────────────────────────────────────────────────────────────
# Executes commands during BUILD time. Each RUN creates a new layer.
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Shell form (runs via /bin/sh -c)
RUN echo "hello"

# Exec form (runs directly, no shell interpretation)
RUN ["apt-get", "update"]

# ─── EXPOSE ───────────────────────────────────────────────────────────────────
# Documents which port the container listens on. Does NOT actually open ports.
# You still need -p when running the container.
EXPOSE 80
EXPOSE 443
EXPOSE 3000/tcp
EXPOSE 5353/udp

# ─── USER ─────────────────────────────────────────────────────────────────────
# Sets the user for all following RUN, CMD, ENTRYPOINT instructions.
# Always run as non-root in production.
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser

# ─── VOLUME ───────────────────────────────────────────────────────────────────
# Declares that a directory should be treated as a volume mount point.
VOLUME ["/data", "/logs"]

# ─── CMD ──────────────────────────────────────────────────────────────────────
# Default command to run when the container starts.
# Only ONE CMD takes effect (the last one).
# Can be overridden by the user at docker run time.
CMD ["node", "server.js"]
CMD ["python3", "app.py"]
CMD ["/bin/bash"]

# ─── ENTRYPOINT ───────────────────────────────────────────────────────────────
# Like CMD but cannot be easily overridden. The container always starts this.
# Arguments passed to docker run are APPENDED to ENTRYPOINT.
ENTRYPOINT ["/usr/sbin/nginx", "-g", "daemon off;"]

# Combined pattern: ENTRYPOINT = fixed executable, CMD = default arguments
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]

# ─── SHELL ────────────────────────────────────────────────────────────────────
# Changes the default shell for RUN instructions (default is /bin/sh -c)
SHELL ["/bin/bash", "-c"]

# ─── HEALTHCHECK ──────────────────────────────────────────────────────────────
# Docker runs this command to check if the container is healthy.
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost/ || exit 1

# Disable inherited healthcheck
HEALTHCHECK NONE

# ─── ONBUILD ──────────────────────────────────────────────────────────────────
# Instructions that run when this image is used as a base by another Dockerfile.
ONBUILD COPY . /app
ONBUILD RUN npm install
```

### CMD vs ENTRYPOINT — The Critical Difference

| Scenario | CMD | ENTRYPOINT |
|---|---|---|
| Purpose | Default command | Fixed executable |
| Override with `docker run` | Yes, fully replaced | No (args are appended) |
| Best for | Flexible containers | Fixed-purpose containers |
| Override flag | Supply new command at end | `--entrypoint` flag |

```dockerfile
# CMD — user can run: docker run myimage bash (replaces CMD)
CMD ["python3", "app.py"]

# ENTRYPOINT — user runs: docker run myimage --port 9000
# Docker sees: nginx --port 9000
ENTRYPOINT ["nginx"]
CMD ["--port", "8080"]
```

### RUN vs CMD vs ENTRYPOINT — When Each Executes

| Instruction | When It Runs | Purpose |
|---|---|---|
| `RUN` | During `docker build` | Install packages, configure OS |
| `CMD` | When container starts | Default runtime command |
| `ENTRYPOINT` | When container starts | Fixed runtime executable |

---

## Multi-Stage Builds

Multi-stage builds let you use multiple `FROM` statements in one Dockerfile. This lets you build your application in one environment (with all build tools) and then copy only the final binary or output into a clean minimal image.

### Why This Matters

Without multi-stage builds, a Go app image might be 800 MB because it contains the entire Go compiler and toolchain. With multi-stage builds, the final image is just the binary — around 10–15 MB.

### Example — Go Application

```dockerfile
# ── Stage 1: Build ─────────────────────────────────────────────
FROM golang:1.21 AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -o /app/server .

# ── Stage 2: Final image ────────────────────────────────────────
FROM alpine:latest AS final

RUN apk --no-cache add ca-certificates
WORKDIR /root/

# Copy ONLY the compiled binary from the builder stage
COPY --from=builder /app/server .

EXPOSE 8080
CMD ["./server"]
```

The Go compiler, all source files, and build cache are discarded. The final image contains only `alpine` + the binary.

### Example — Node.js Application

```dockerfile
# Stage 1: Install dependencies and build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2: Production image
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Targeting a Specific Stage

```bash
# Build only up to the "builder" stage (useful for debugging)
docker build --target builder -t myapp:debug .

# Build the full final image
docker build -t myapp:latest .
```

---

## .dockerignore

Just like `.gitignore`, a `.dockerignore` file tells Docker which files to exclude from the **build context** — the set of files sent to the Docker daemon when building.

Without `.dockerignore`, Docker sends your entire project directory to the daemon, including `node_modules`, `.git`, test files, and secrets.

```bash
# .dockerignore
node_modules/
npm-debug.log
.git
.gitignore
.env
.env.*
*.md
README.md
Dockerfile
docker-compose*
.DS_Store
coverage/
__tests__/
*.test.js
*.spec.js
vendor/
```

### Why .dockerignore Matters

| Problem | Without .dockerignore | With .dockerignore |
|---|---|---|
| Build speed | Slow (sends GB of node_modules) | Fast (sends only source files) |
| Cache invalidation | Cache breaks on every file change | Cache breaks only on relevant changes |
| Security | .env, .aws secrets could be included | Sensitive files explicitly excluded |
| Image size | COPY . copies everything including junk | Only needed files are copied |

---

## Docker Containers

A container is a running instance of an image. While an image is static (like a class in programming), a container is dynamic — it is the actual running process (like an object instance).

### Running Containers

```bash
# Basic run
docker run nginx

# Run in detached mode (background)
docker run -d nginx

# Run with a name
docker run -d --name my-nginx nginx

# Run interactively (get a shell)
docker run -it ubuntu bash

# Run and auto-remove when stopped
docker run --rm ubuntu echo "hello"

# Port mapping: host_port:container_port
docker run -d -p 8080:80 nginx
docker run -d -p 127.0.0.1:8080:80 nginx     # only accessible locally on host

# Multiple port mappings
docker run -d -p 80:80 -p 443:443 nginx

# Environment variables
docker run -d -e DB_HOST=localhost -e DB_PORT=5432 myapp

# Environment variables from file
docker run -d --env-file .env myapp

# Run with resource limits
docker run -d --memory="512m" --cpus="1.0" myapp
```

### Managing Containers

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List only container IDs
docker ps -q

# Stop a container (sends SIGTERM, waits 10s, then SIGKILL)
docker stop my-nginx

# Start a stopped container
docker start my-nginx

# Restart a container
docker restart my-nginx

# Kill a container immediately (SIGKILL)
docker kill my-nginx

# Remove a stopped container
docker rm my-nginx

# Remove a running container forcefully
docker rm -f my-nginx

# Remove all stopped containers
docker container prune

# Stop and remove all containers
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# Rename a container
docker rename old-name new-name

# Detailed info about a container (JSON output)
docker container inspect my-nginx
```

### Executing Commands Inside Containers

```bash
# Run a command inside a running container
docker exec my-nginx ls /etc/nginx

# Get an interactive shell
docker exec -it my-nginx bash
docker exec -it my-nginx sh      # use sh if bash is not available

# Run as a specific user
docker exec -it -u root my-nginx bash

# Run in a specific directory
docker exec -it -w /var/log/nginx my-nginx bash

# Set environment variable for the exec session
docker exec -it -e DEBUG=true my-nginx bash
```

### Copying Files

```bash
# Copy from container to host
docker cp my-nginx:/etc/nginx/nginx.conf ./nginx.conf

# Copy from host to container
docker cp ./custom-config.conf my-nginx:/etc/nginx/nginx.conf
```

---

## Docker Logs

Docker captures all stdout and stderr output from your containers and stores them. Understanding logs is essential for debugging.

### Viewing Logs

```bash
# Show all logs for a container
docker logs my-nginx

# Follow logs in real time (like tail -f)
docker logs -f my-nginx

# Show last 50 lines
docker logs --tail 50 my-nginx

# Show logs with timestamps
docker logs -t my-nginx

# Show logs since a time (relative)
docker logs --since 30m my-nginx

# Show logs since a specific timestamp
docker logs --since 2024-01-15T10:00:00 my-nginx

# Show logs before a timestamp
docker logs --until 2024-01-15T12:00:00 my-nginx

# Follow + timestamps + last 100 lines
docker logs -f -t --tail 100 my-nginx

# Save logs to a file
docker logs my-nginx > app.log 2>&1

# Follow logs and save to file in background
docker logs -f my-nginx &> app.log &
```

### Log Storage Location

Docker stores logs as JSON files on the host:

```bash
/var/lib/docker/containers/<container_id>/<container_id>-json.log
```

### Configuring Log Rotation

Without log rotation, log files can fill up your disk. Configure it per container or globally.

**Per container:**

```bash
docker run -d \
  --log-opt max-size=10m \
  --log-opt max-file=5 \
  nginx
```

**Global setting — edit `/etc/docker/daemon.json`:**

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

```bash
# Apply global config
sudo systemctl restart docker
```

| Option | Meaning |
|---|---|
| `max-size` | Max size of one log file before rotation (e.g. `10m`, `1g`) |
| `max-file` | Max number of log files to keep |
| `json-file` | Default logging driver — stores logs as JSON on the host |

---

## Docker Volumes

By default, all data written inside a container is lost when the container stops or is deleted. Volumes solve this by storing data outside the container.

### Why Data Persistence Matters

Without volumes:
    Container runs -> writes data to writable layer -> container deleted -> data GONE

    With volumes:
    Container runs -> writes data to volume -> container deleted -> data SURVIVES

### Three Types of Storage

+--------------------+--------------------+--------------------+
    |      Volumes       |   Bind Mounts      |   Tmpfs Mounts     |
    +--------------------+--------------------+--------------------+
    | Managed by Docker  | Host path mounted  | Memory only        |
    | /var/lib/docker/   | /any/path/on/host  | Never on disk      |
    | volumes/           |                    |                    |
    | RECOMMENDED        | Good for dev       | For secrets/cache  |
    +--------------------+--------------------+--------------------+

### Docker Volumes (Named Volumes)

Named volumes are fully managed by Docker. Docker handles where they are stored (`/var/lib/docker/volumes/`), how they are backed up, and their lifecycle.

```bash
# Create a named volume
docker volume create mydata

# List all volumes
docker volume ls

# Inspect a volume (see its mount point and metadata)
docker volume inspect mydata

# Remove a volume
docker volume rm mydata

# Remove all unused volumes
docker volume prune

# Remove dangling volumes (not attached to any container)
docker volume rm $(docker volume ls -f dangling=true -q)
```

### Using Volumes with Containers

```bash
# Mount named volume to /data inside container
docker run -d -v mydata:/data myapp

# Read-only volume
docker run -d -v mydata:/data:ro myapp

# Anonymous volume (Docker auto-generates a name)
docker run -d -v /data myapp
```

**Using `--mount` (recommended — more explicit):**

```bash
docker run -d \
  --mount type=volume,source=mydata,destination=/data \
  myapp

# Read-only
docker run -d \
  --mount type=volume,source=mydata,destination=/data,readonly \
  myapp
```

### Bind Mounts

Bind mounts map a directory on your host machine directly into the container. Useful in development where you want code changes to reflect immediately.

```bash
# Mount host directory ./src into /app inside container
docker run -d -v ./src:/app myapp

# Using --mount syntax
docker run -d \
  --mount type=bind,source=/home/user/myapp,destination=/app \
  myapp
```

> With `-v`, Docker creates the host directory if it does not exist. With `--mount`, Docker throws an error if the directory is missing.

### Tmpfs Mounts

Data is stored in RAM only. Never written to disk. Used for sensitive or temporary data.

```bash
docker run -d \
  --mount type=tmpfs,destination=/tmp \
  myapp
```

### Volumes vs Bind Mounts — When to Use Which

| Use Case | Recommended |
|---|---|
| Production database data | Named Volume |
| Sharing data between containers | Named Volume |
| Development — live code reload | Bind Mount |
| Configuration files from host | Bind Mount |
| Secrets or temporary session data | Tmpfs |
| Backup and migration | Named Volume |
| Cloud/remote storage | Named Volume with volume driver |

### Sharing Volumes Between Containers

```bash
# Start first container with a volume
docker run -d -v mydata:/app/data --name container1 myapp

# Start second container mounting the same volume
docker run -d -v mydata:/app/data --name container2 myapp

# Or use --volumes-from to copy all volumes from an existing container
docker run -d --volumes-from container1 --name container2 myapp
```

---

## Docker Networking

Docker networking controls how containers communicate with each other, with the host, and with the outside world.

### How Docker Networking Works Internally

Docker uses Linux `iptables` rules to route traffic to containers. When you install Docker, it automatically creates a virtual network bridge called `docker0` on your host.

```bash
# See the docker0 bridge on your host
ip addr show docker0

# Output shows:
# docker0: inet addr 172.17.0.1 — this is Docker's gateway IP
```

Every container connected to the default bridge gets an IP in the `172.17.0.x` range. Docker sets up `iptables` rules so that containers can reach the outside world (internet), and so that port mappings (`-p 8080:80`) route host traffic into the right container.

### Network Drivers

| Driver | Description | Use Case |
|---|---|---|
| `bridge` | Default. Private network between host and containers | Most use cases — single host |
| `host` | Container shares host network stack directly | High-performance, no isolation needed |
| `none` | No network interface. Completely isolated | Maximum isolation, custom networking |
| `overlay` | Multi-host networking for Docker Swarm | Distributed systems, Swarm clusters |
| `macvlan` | Container gets its own MAC address on host network | Legacy apps expecting physical network presence |
| `ipvlan` | Similar to macvlan, full IPv4/IPv6 control | Advanced networking configurations |

### Bridge Networking (Default)

When containers are on the **default bridge network**, they can only communicate via IP address.

When containers are on a **user-defined bridge network**, they can communicate via **container name** (DNS resolution is built in).

    Default bridge (docker0):
    Container A (172.17.0.2) ──> needs IP to reach ──> Container B (172.17.0.3)

    User-defined bridge (my-network):
    Container A ──> can reach by name ──> Container B
    docker exec containerA curl http://containerB:3000

### Managing Networks

```bash
# List all networks
docker network ls

# Create a user-defined bridge network
docker network create my-network

# Create with custom subnet and gateway
docker network create \
  --driver bridge \
  --subnet 10.20.0.0/16 \
  --gateway 10.20.0.1 \
  my-network

# Inspect a network (shows connected containers, IPs, config)
docker network inspect my-network

# Remove a network
docker network rm my-network

# Remove all unused networks
docker network prune
```

### Connecting Containers to Networks

```bash
# Run container on a specific network
docker run -d --network=my-network --name web nginx

# Run with static IP (network must have a matching subnet)
docker run -d --network=my-network --ip=10.20.0.10 --name web nginx

# Connect a running container to a network
docker network connect my-network my-container

# Connect with a static IP
docker network connect --ip 10.20.0.20 my-network my-container

# Disconnect a container from a network
docker network disconnect my-network my-container
```

### Container-to-Container Communication Rules

| Scenario | Can Communicate? | How |
|---|---|---|
| Same default bridge | Yes | IP address only |
| Same user-defined bridge | Yes | IP address or container name |
| Different networks | No | Must connect both to same network or use --link (deprecated) |
| Container to host | Yes | Via host IP or `host.docker.internal` |
| Container to internet | Yes | Via host NAT by default |

### Host Networking

```bash
# Container uses host network directly — no isolation
docker run -d --network=host nginx
# Port 80 on the container IS port 80 on the host — no -p mapping needed
```

> Use host networking only when you need maximum performance and do not need container network isolation.


![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778562712/uploads/yvdeec2swsemc1ikbikp.png)


---

## Docker Compose

Docker Compose is a tool for defining and running **multi-container applications**. Instead of running multiple `docker run` commands manually, you define all containers, networks, and volumes in a single `docker-compose.yml` file.

### Why Docker Compose

![Image](https://res.cloudinary.com/dyc1j1h62/image/upload/v1778564159/uploads/vbdw1fipiiypws3poops.png)

Running a web application typically needs multiple containers — a web server, a database, a cache, maybe a message queue. Managing these with individual `docker run` commands becomes painful. Compose solves this with a single declarative file.

### Basic Structure

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db
    networks:
      - app-network
    volumes:
      - ./src:/app/src

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    networks:
      - app-network

volumes:
  pgdata:

networks:
  app-network:
    driver: bridge
```

### Complete docker-compose.yml Reference

```yaml
version: '3.8'

services:
  myapp:

    # ── Build from Dockerfile ──────────────────────────────
    build:
      context: .
      dockerfile: Dockerfile.prod
      args:
        APP_VERSION: "2.0"

    # ── Or use a pre-built image ───────────────────────────
    image: nginx:1.25-alpine

    # ── Container name ────────────────────────────────────
    container_name: my-web-server

    # ── Port mapping ──────────────────────────────────────
    ports:
      - "80:80"
      - "443:443"
    expose:
      - "9000"       # only for other containers, not host

    # ── Environment variables ─────────────────────────────
    environment:
      NODE_ENV: production
      PORT: 3000
    env_file:
      - .env
      - .env.production

    # ── Volumes ───────────────────────────────────────────
    volumes:
      - mydata:/app/data               # named volume
      - ./src:/app/src                 # bind mount
      - /tmp:/tmp                      # anonymous

      # Explicit syntax
      - type: bind
        source: ./config
        target: /app/config
        read_only: true

    # ── Networks ──────────────────────────────────────────
    networks:
      - frontend
      - backend

    # ── Dependencies ──────────────────────────────────────
    depends_on:
      db:
        condition: service_healthy   # wait for healthcheck to pass

    # ── Command override ──────────────────────────────────
    command: npm run start
    entrypoint: /app/docker-entrypoint.sh

    # ── Restart policy ────────────────────────────────────
    restart: unless-stopped
    # Options: no | always | on-failure | on-failure:3 | unless-stopped

    # ── Resource limits ───────────────────────────────────
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.5"
          memory: 256M

    # ── Healthcheck ───────────────────────────────────────
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

    # ── Labels ────────────────────────────────────────────
    labels:
      app.name: "myapp"
      app.version: "2.0"

volumes:
  mydata:
    driver: local

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # no external internet access
```

### Docker Compose Commands

```bash
# Start all services (builds images if needed, creates and starts containers)
docker-compose up

# Start in detached mode
docker-compose up -d

# Force rebuild images
docker-compose up -d --build

# Start only specific services
docker-compose up -d web db

# Stop all services (containers remain, volumes preserved)
docker-compose stop

# Stop and remove containers, networks (volumes preserved by default)
docker-compose down

# Stop and remove everything including named volumes
docker-compose down -v

# Remove images as well
docker-compose down --rmi all

# View logs for all services
docker-compose logs

# Follow logs
docker-compose logs -f

# Follow logs for a specific service
docker-compose logs -f web

# List running services
docker-compose ps

# Execute command in a running service container
docker-compose exec web bash
docker-compose exec db psql -U admin myapp

# Run a one-off command (creates a new container, runs, then exits)
docker-compose run --rm web npm test

# Pull latest images for all services
docker-compose pull

# Restart a specific service
docker-compose restart web

# Scale a service (run 3 instances of web)
docker-compose up -d --scale web=3

# Build images without starting
docker-compose build

# Build a specific service
docker-compose build web

# View current configuration (with variable substitution applied)
docker-compose config
```

### Restart Policies Explained

| Policy | Behavior |
|---|---|
| `no` | Never restart automatically (default) |
| `always` | Always restart, even after manual stop |
| `on-failure` | Restart only if container exits with non-zero code |
| `on-failure:3` | Restart on failure, max 3 attempts |
| `unless-stopped` | Always restart UNLESS you manually ran `docker stop` |

> Docker has a safety net: restart policies only kick in if the container ran successfully for at least 10 seconds. This prevents infinite restart loops from broken containers.

---

## Monitoring and Managing Containers

### Real-Time Monitoring Commands

```bash
# Live resource usage — CPU, memory, network, disk I/O for all containers
docker stats

# Stats for a specific container
docker stats my-nginx

# Single snapshot (not live)
docker stats --no-stream

# Show running processes inside a container
docker top my-nginx

# Show real-time events from the Docker daemon
docker events

# Filter events by container
docker events --filter container=my-nginx

# Filter events by type
docker events --filter type=container

# Show port mappings
docker port my-nginx

# Show filesystem changes since container started
docker diff my-nginx

# Show disk usage by Docker objects
docker system df

# Verbose disk usage
docker system df -v
```

### Key Metrics to Monitor

| Category | Metrics | What to Watch For |
|---|---|---|
| CPU | `docker stats` CPU % | Sustained 90%+ means bottleneck |
| Memory | `docker stats` MEM USAGE | Near or at limit means potential OOM kill |
| Network | `docker stats` NET I/O | Unexpected spikes |
| Disk | `docker stats` BLOCK I/O | Excessive writes to container layer |
| Container health | `docker ps` STATUS | Containers stuck in restarting loop |
| Restarts | `docker ps` RESTARTS count | High number means container is crashing |

### Resource Limits

Without limits, a single container can consume all CPU and memory on the host, causing other containers (and the host itself) to become unresponsive.

**Memory limits:**

```bash
# Hard limit: container is killed if it exceeds 512 MB
docker run -d --memory="512m" myapp

# Swap limit (swap includes RAM, so this means 512 MB RAM + 256 MB swap)
docker run -d --memory="512m" --memory-swap="768m" myapp

# Soft limit (warning, not enforced unless host is under pressure)
docker run -d --memory="512m" --memory-reservation="256m" myapp
```

**CPU limits:**

```bash
# Limit to 1.5 CPU cores
docker run -d --cpus="1.5" myapp

# CPU shares (relative weight, not a hard limit)
# Default is 1024. Set to 512 to give this container half the priority.
docker run -d --cpu-shares=512 myapp

# Pin container to specific CPU cores
docker run -d --cpuset-cpus="0,1" myapp
```

**Check if your kernel supports resource limits:**

```bash
docker info | grep -i warning
# If you see "No swap limit support" — you need to enable it in kernel boot params
```

---

## Docker Security Best Practices

Security in Docker operates at multiple levels: daemon, image, and container. Neglecting any level puts your system at risk.

### Daemon Security

**Never expose the Docker socket to containers:**

```bash
# DANGEROUS — gives container full control of Docker host
docker run -v /var/run/docker.sock:/var/run/docker.sock myapp

# If you must, use it carefully and never in production for untrusted containers
```

**Enable rootless mode** — runs the Docker daemon without root privileges. Reduces impact of daemon exploits.

```bash
# Install rootless Docker
dockerd-rootless-setuptool.sh install
```

**Disable inter-container communication (ICC) if not needed:**

Edit `/etc/docker/daemon.json`:

```json
{
  "icc": false
}
```

Then create explicit networks for containers that need to communicate.

### Image Security

```bash
# Scan an image for known vulnerabilities
docker scout cves nginx:latest

# Use minimal base images — less attack surface
# Instead of: FROM ubuntu:22.04 (77 MB, hundreds of packages)
# Use:         FROM alpine:3.18 (5 MB, minimal packages)
# Or:          FROM debian:slim  (medium, more compatible than alpine)

# Check image was not tampered with (Docker Content Trust)
export DOCKER_CONTENT_TRUST=1
docker pull nginx   # will fail if image is not signed
```

**Always lint your Dockerfiles:**

```bash
# Install hadolint
docker run --rm -i hadolint/hadolint < Dockerfile
```

### Container Security

```dockerfile
# ── Always run as non-root ──────────────────────────────────────
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser

# ── Use read-only filesystem ────────────────────────────────────
# In docker run:
# docker run --read-only myapp

# ── Drop all capabilities, add only what's needed ───────────────
# docker run --cap-drop=ALL --cap-add=CHOWN myapp
```

```bash
# Never run in privileged mode unless absolutely required
# DANGEROUS:
docker run --privileged myapp

# Prevent privilege escalation
docker run --security-opt=no-new-privileges:true myapp

# Only expose ports that are actually needed
docker run -p 80:80 nginx   # don't add -p 22:22 unless SSH is needed

# Set resource limits to prevent DoS
docker run --memory="256m" --cpus="0.5" myapp
```

### File Permissions with Volumes

A common and confusing issue: files created on the host with your user (e.g., UID 1000) appear in the container with the same UID, but there may be no user with that UID inside the container — or the container's app user has a different UID.

**Solution 1 — Match UIDs in Dockerfile:**

```dockerfile
ARG UID=1000
ARG GID=1000

RUN groupadd -g $GID appgroup && useradd -u $UID -g $GID appuser
USER appuser
```

Build with matching UID:

```bash
docker build --build-arg UID=$(id -u) --build-arg GID=$(id -g) -t myapp .
```

**Solution 2 — Set correct ownership during build:**

```dockerfile
COPY --chown=appuser:appgroup . /app
RUN chown -R appuser:appgroup /var/log/app
```

---

## Dockerfile Best Practices

### Layer Order — Put Stable Things First

Docker caches each layer. If a layer changes, every layer after it must be rebuilt. Put instructions that change frequently near the bottom.

```dockerfile
# BAD — COPY before installing deps
FROM node:20-alpine
COPY . /app           # This changes every time you edit any file
RUN npm install       # So this always re-runs even if package.json didn't change

# GOOD — install deps first, copy source last
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json ./   # Only copies what npm needs
RUN npm ci                               # Cached unless package files change
COPY . .                                 # Changes frequently, but comes after npm
```

### Combine RUN Commands

Each `RUN` instruction creates a new layer. Chaining commands reduces layers and image size.

```dockerfile
# BAD — 4 layers, and removed wget still exists in previous layers!
FROM ubuntu
RUN apt-get install -y wget
RUN wget https://example.com/file.tar.gz
RUN tar xvzf file.tar.gz
RUN rm file.tar.gz

# GOOD — 1 layer, file is never stored in any layer
FROM ubuntu
RUN apt-get install -y wget \
    && wget https://example.com/file.tar.gz \
    && tar xvzf file.tar.gz \
    && rm file.tar.gz \
    && apt-get remove -y wget \
    && rm -rf /var/lib/apt/lists/*
```

> Important: `rm` in a separate `RUN` instruction does NOT reduce image size. The file still exists in the layer where it was created. You must delete files in the **same** `RUN` instruction.

### Use Specific Tags

```dockerfile
# BAD — unpredictable, builds can differ between runs
FROM node:latest
FROM ubuntu:latest

# GOOD — reproducible builds
FROM node:20.11.0-alpine3.18
FROM ubuntu:22.04
```

### Always Add HEALTHCHECK

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1
```

### Clean Up in Same Layer

```dockerfile
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*
    # Always clean apt cache in same RUN to keep layer small
```

### Summary Table

| Practice | Why |
|---|---|
| Order: stable → frequently changing | Maximize cache hits, faster builds |
| Combine RUN commands | Fewer layers, smaller image |
| Use specific image tags | Reproducible builds |
| Copy package files before source | npm install is cached |
| Always run as non-root USER | Security |
| Add HEALTHCHECK | Container orchestration knows if app is healthy |
| Use .dockerignore | Faster builds, smaller context, security |
| Clean apt/yum cache in same RUN | Smaller image size |
| Use multi-stage builds | Tiny production images |
| Prefer COPY over ADD | More explicit and predictable |

---

## Building and Pushing Your First Image

### Step by Step

```bash
# 1. Create a project directory
mkdir myapp && cd myapp

# 2. Create a simple app
cat > app.py << 'EOF'
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF

# 3. Create requirements.txt
echo "flask" > requirements.txt

# 4. Create Dockerfile
cat > Dockerfile << 'EOF'
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000
CMD ["python", "app.py"]
EOF

# 5. Create .dockerignore
cat > .dockerignore << 'EOF'
__pycache__/
*.pyc
.env
.git
EOF

# 6. Build the image
docker build -t myusername/myapp:latest .

# 7. Test it locally
docker run -d -p 5000:5000 --name test-myapp myusername/myapp:latest

# 8. Verify it works
curl http://localhost:5000

# 9. Log in to Docker Hub
docker login

# 10. Push to Docker Hub
docker push myusername/myapp:latest

# 11. Clean up test container
docker stop test-myapp && docker rm test-myapp
```

---

## Quick Command Reference

### Images

| Command | Description |
|---|---|
| `docker pull IMAGE` | Download image from registry |
| `docker images` | List local images |
| `docker build -t NAME .` | Build image from Dockerfile |
| `docker rmi IMAGE` | Remove image |
| `docker image prune -a` | Remove all unused images |
| `docker image inspect IMAGE` | Detailed image info |
| `docker history IMAGE` | Show image layers |
| `docker tag SRC DEST` | Create new tag for image |
| `docker push IMAGE` | Upload image to registry |
| `docker save IMAGE > file.tar` | Export image to tar |
| `docker load < file.tar` | Import image from tar |

### Containers

| Command | Description |
|---|---|
| `docker run IMAGE` | Create and start container |
| `docker run -d IMAGE` | Run in background |
| `docker run -it IMAGE bash` | Interactive shell |
| `docker run -p HOST:CONT IMAGE` | Map ports |
| `docker run --rm IMAGE` | Auto-remove when stopped |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop CONTAINER` | Stop container gracefully |
| `docker start CONTAINER` | Start stopped container |
| `docker restart CONTAINER` | Restart container |
| `docker rm CONTAINER` | Remove stopped container |
| `docker rm -f CONTAINER` | Force remove running container |
| `docker exec -it CONTAINER bash` | Shell into running container |
| `docker logs CONTAINER` | View container logs |
| `docker logs -f CONTAINER` | Follow logs |
| `docker stats` | Live resource usage |
| `docker top CONTAINER` | Processes in container |
| `docker cp SRC DEST` | Copy files to/from container |
| `docker inspect CONTAINER` | Full container details |

### Volumes

| Command | Description |
|---|---|
| `docker volume create NAME` | Create named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect NAME` | Volume details |
| `docker volume rm NAME` | Remove volume |
| `docker volume prune` | Remove unused volumes |

### Networks

| Command | Description |
|---|---|
| `docker network ls` | List networks |
| `docker network create NAME` | Create network |
| `docker network inspect NAME` | Network details |
| `docker network connect NET CONT` | Connect container to network |
| `docker network disconnect NET CONT` | Disconnect from network |
| `docker network rm NAME` | Remove network |
| `docker network prune` | Remove unused networks |

### System

| Command | Description |
|---|---|
| `docker info` | Docker system info |
| `docker version` | Docker version |
| `docker system df` | Disk usage |
| `docker system prune` | Remove all unused objects |
| `docker system prune -a` | Remove all unused including images |
| `docker events` | Real-time daemon events |

### Docker Compose

| Command | Description |
|---|---|
| `docker-compose up -d` | Start all services |
| `docker-compose down` | Stop and remove containers |
| `docker-compose down -v` | Also remove volumes |
| `docker-compose ps` | List services |
| `docker-compose logs -f` | Follow all logs |
| `docker-compose exec SVC bash` | Shell into service |
| `docker-compose build` | Build images |
| `docker-compose pull` | Pull latest images |
| `docker-compose restart SVC` | Restart a service |
| `docker-compose config` | Validate compose file |

