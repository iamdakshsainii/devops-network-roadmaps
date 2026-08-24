---
title: "Docker for Data Engineers"
slug: "docker-for-data-engineers"
tags: "DOCKER,DOCKER-COMPOSE,DATA-PIPELINE,POSTGRES,CONTAINERIZATION"
description: "Learn Docker for data engineering - run Postgres, Spark, Kafka, and Airflow locally with Compose, volumes, and networks."
primaryKeyword: "docker for data engineering"
---

## Understanding Why Data Engineers Need Docker

It is your second week on the job. You clone the team's repository, and the README says "just run the pipeline." Thirty minutes later you have three version conflicts - your Python is 3.11, the pipeline needs 3.9. Postgres will not start because port 5432 is already used by something else on your laptop. A teammate's pull request works perfectly on his machine and breaks the moment it reaches the staging server.

None of these are code problems. They are environment problems. The code is correct - the environment underneath it is different every time it runs.

**Docker** solves this by packaging an application together with everything it depends on - the exact Python version, the exact libraries, the exact configuration - into one portable unit called a **container**. That unit runs the same way on your laptop, your teammate's laptop, and a CI runner, because it is not relying on whatever happens to already be installed on each machine. A production deployment may still differ in configuration or scale, but the core environment - the OS layer, the language version, the dependencies - stays consistent.

> 💡 **Tip:** Think of a container like a shipping container on a cargo ship. The container itself does not care whether it is sitting on a truck, a train, or a ship - the contents inside stay exactly the same. Docker containers work the same way across your laptop, a CI runner, or a cloud server.

### Why This Matters Specifically for Data Engineering

Data engineering work rarely involves just one tool. A single pipeline might need Postgres as a source, Kafka for streaming events, Spark for processing, and Airflow for orchestration - four separate systems that all need to run together, talk to each other, and not conflict with anything else already installed on your machine.

Installing all four directly on your laptop is painful and fragile. Uninstalling them cleanly afterward is worse. Docker lets you run all four in isolated containers, wire them together with one configuration file, and tear the whole thing down with a single command when you are done - leaving your actual machine untouched.

> 📌 **Engineering Decision:** For local, multi-service data infrastructure - Postgres, Kafka, Spark, Airflow running together - Docker is usually the easiest choice, because it isolates each tool's dependencies and makes the whole setup reproducible for every teammate. Native installs of multiple database and orchestration tools tend to fight over ports and versions, and cleaning them up afterward is painful. For a single simple tool with no dependency conflicts, a native install can still be reasonable - the decision matters most once you are running several services together.

### Concept Check

* Why does "it works on my machine" happen in the first place, and what specifically does Docker do to prevent it?
* Name two data tools you would likely run together in one local pipeline, and explain why running them natively instead of in containers would be harder to manage.

---

## Understanding Images, Containers, and Dockerfiles

Three terms get used constantly in Docker and confused just as often. Getting this right early makes everything else in this module click faster.

### The Blueprint and the Building - Images vs Containers

An **image** is a read-only template - the blueprint. It defines everything the application needs: the base operating system, the installed packages, the configuration, the code itself. An image never runs by itself; it just sits there as a definition.

A **container** is a running instance created from that image. You can start ten containers from the same image, and each one runs independently, with its own memory and its own process - like ten identical buildings built from the same blueprint, each with people living inside doing different things.

    +------------------+        docker run        +------------------+
    |   Docker Image   |  ------------------------> |  Docker Container |
    |  (the blueprint)  |                             |  (the running app) |
    +------------------+                             +------------------+
      Read-only, static                              Running process, isolated
      Built once                                     Can start many from one image

> **Note:** This is the same relationship as a class and an object in Python. A class defines what an object looks like; an object is one specific instance of that class, running in memory. An image defines a container; a container is one running instance of that image.

### The Recipe - Dockerfile

A **Dockerfile** is a plain text file containing step-by-step instructions for building an image. Docker reads it top to bottom and executes each line in order, producing the final image.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "pipeline.py"]
```

> **Note:** `FROM` picks the starting point (a minimal Python environment here). `WORKDIR` sets the folder inside the container where later commands run. `COPY` brings files from your project into the image. `RUN` executes a command while building the image - here, installing dependencies. `CMD` is the command that runs when a container starts from this image.

### Concept Check

* If you start three containers from the same image and one of them crashes, what happens to the other two? Why?
* What is the difference between something that happens when an image is *built* versus something that happens when a container *starts*?

---

## Installing Docker

Docker Desktop bundles the Docker engine, the command-line client, Docker Compose, and a management GUI into one install. It is available for macOS, Windows, and Linux.

### macOS and Windows

```bash
## Download Docker Desktop from docker.com/products/docker-desktop
## Windows users: enable WSL2 (Windows Subsystem for Linux) first - Docker Desktop
## will prompt you to do this automatically if it is not already enabled

## After installing, verify from a terminal
docker --version
## Docker version 27.x.x, build xxxxxxx
```

### Linux (Ubuntu/Debian)

```bash
## Update package index
sudo apt-get update

## Install Docker Engine directly (no GUI needed on a server)
sudo apt-get install -y docker.io docker-compose-v2

## Start Docker and enable it on boot
sudo systemctl start docker
sudo systemctl enable docker

## Allow your user to run docker without sudo every time
sudo usermod -aG docker $USER
## Log out and back in for this to take effect
```

### Verify the Installation

```bash
docker run hello-world
```

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

> 🔴 **Common Mistake:** Running `docker` commands with `sudo` on every single command because the user was never added to the `docker` group. This works but is tedious and can create files owned by root inside mounted folders, causing permission errors later. Run `sudo usermod -aG docker $USER` once, log out and back in, and `sudo` is no longer needed for normal Docker use.

---

## Building and Running Your First Container

### Writing a Dockerfile for a Data Pipeline Script

Say you have a small Python script that reads a CSV and writes a summary. Here is a complete, minimal Dockerfile for it.

```dockerfile
## Base image - a small Python environment, not the full OS
FROM python:3.11-slim

## All following commands run from this folder inside the container
WORKDIR /app

## Copy just the requirements file first (see caching note below)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

## Now copy the rest of the pipeline code
COPY . .

## Command that runs when the container starts
CMD ["python", "pipeline.py"]
```

> 📌 **Remember:** Copy `requirements.txt` and run `pip install` before copying the rest of your code. Docker caches each instruction as a layer, and a layer is only rebuilt if something in it changed. If you copy all your code first, Docker reinstalls every dependency any time you edit a single line of Python. Copying `requirements.txt` separately means dependencies are only reinstalled when they actually change.

### Building the Image

```bash
## -t names and tags the image; . means "use the current folder as build context"
docker build -t swiggy-order-pipeline:v1 .
```

```text
[+] Building 12.4s (10/10) FINISHED
 => [1/5] FROM docker.io/library/python:3.11-slim
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY . .
 => exporting to image
 => naming to docker.io/library/swiggy-order-pipeline:v1
```

### Running the Container

```bash
docker run swiggy-order-pipeline:v1
```

```text
Processed 4,213 orders from orders_2026_08_14.csv
Summary written to output/daily_summary.csv
```

> **Note:** By default the container's filesystem disappears when the container stops - `output/daily_summary.csv` was written *inside* the container, not on your laptop. The Volumes section further down covers how to persist that file to your real filesystem.

### Concept Check

* Why does moving `COPY requirements.txt .` before `COPY . .` speed up rebuilds during development?
* What happens to a file your pipeline writes inside the container if you have not set up a volume?

---

## Essential Docker Commands for Data Engineers

### Managing Images

```bash
## List every image stored locally
docker images

## Remove one image by name or ID
docker rmi swiggy-order-pipeline:v1

## Remove every image not currently used by a container - frees disk space
docker image prune -a
```

### Managing Containers

```bash
## Run in the foreground - blocks your terminal, shows live output
docker run swiggy-order-pipeline:v1

## Run detached (in the background) - gives your terminal back immediately
docker run -d --name pipeline-run swiggy-order-pipeline:v1

## List running containers
docker ps

## List every container including stopped ones
docker ps -a

## Stop a running container
docker stop pipeline-run

## Remove a stopped container
docker rm pipeline-run

## Stop and remove in one line - useful while iterating quickly
docker rm -f pipeline-run
```

> 💡 **Tip:** Add `--rm` to `docker run` while testing (`docker run --rm swiggy-order-pipeline:v1`). This automatically deletes the container the moment it stops, so you do not accumulate dozens of dead test containers while iterating on a Dockerfile.

### Looking Inside a Running Container

When a pipeline behaves unexpectedly, you often need to look around inside the container itself - check if a file actually landed where you expected, confirm an environment variable is set, or just poke around.

```bash
## Open an interactive shell inside a running container
docker exec -it pipeline-run bash

## Now you are inside the container's filesystem
ls /app
cat requirements.txt
exit   ## leave the container's shell, container keeps running
```

```bash
## View logs from a container - essential for debugging a failed pipeline run
docker logs pipeline-run

## Follow logs live, like tail -f
docker logs -f pipeline-run
```

```bash
## Full configuration and runtime details for a container, as JSON
docker inspect pipeline-run

## Pull out just one thing you need instead of reading the whole JSON blob
docker inspect pipeline-run --format '{{.NetworkSettings.IPAddress}}'
docker inspect pipeline-run --format '{{.Mounts}}'
```

> **Note:** `docker inspect` shows everything Docker knows about a container - its environment variables, mounted volumes, networks it is attached to, its IP address, and its exact configuration. Reach for it when `docker logs` shows an application-level error but you need to confirm the container's setup itself is what you expect - for example, checking whether an environment variable actually made it into the container, or which network it is really attached to.

> 🔴 **Common Mistake:** Assuming a container crashed for no reason and rebuilding the image repeatedly without ever checking `docker logs`. The logs almost always contain the exact Python traceback or error message explaining what went wrong. Check logs before rebuilding.

> 💡 **Practice:** Build the pipeline image above (or any small Python script of your own with a Dockerfile), run it with `--rm`, then intentionally break something - misspell a filename it reads - rebuild, run again, and use `docker logs` to find the exact error. Confirm you can read a failure from logs alone without opening the code.

---

## Persisting Data with Volumes

Data written to a container's own writable layer survives a `docker stop` and a `docker restart` - stopping a container does not touch its filesystem. That data is only lost when the container itself is removed and recreated with `docker rm`. For a database or any pipeline output you actually care about, this is a serious problem the moment someone runs `docker rm` - or Compose recreates a container during a routine `docker compose up --build`.

**Volumes** solve this by storing data outside the container's own writable layer, either in a location Docker manages or in a folder on your real machine.

    docker stop  ->  container paused, filesystem untouched, data still there
    docker start ->  same container resumes, same data

    docker rm    ->  container and its writable layer are deleted
                      any data NOT in a volume is gone permanently

    Without a volume:
    container runs -> writes data inside itself -> container removed -> data GONE

    With a volume:
    container runs -> writes data to volume -> container removed -> data SURVIVES
                       (the volume lives independently of any one container)

### Named Volumes vs Bind Mounts

A **named volume** is fully managed by Docker - you do not need to know or care where it physically lives on disk. This is the right choice for database data you want to persist reliably.

A **bind mount** links a specific folder on your own machine directly into the container. This is the right choice when you want to edit pipeline code on your laptop and see the change reflected inside the container immediately, without rebuilding the image.

```bash
## Named volume - Docker manages where this actually lives
docker run -d --name pg-data -v pgdata:/var/lib/postgresql/data postgres:16-alpine

## Bind mount - maps your local ./dags folder directly into the container
docker run -d -v ./dags:/opt/airflow/dags apache/airflow:2.9.0
```

> 📌 **Engineering Decision:** Use named volumes for persistent database storage in local development - Postgres data is the clearest example. Use bind mounts for source code you are actively editing, like Airflow DAGs or a pipeline script you are iterating on. Kafka's persistent storage is a more advanced case - the right approach depends on the broker deployment architecture and Kafka version, and it is designed as part of that deployment rather than treated as a simple Docker volume decision. Mixing volumes and bind mounts up the other way means either your database data lives in a folder you might accidentally delete, or your code edits require a full rebuild to take effect.

### Concept Check

* You ran `docker stop pg-data` on a Postgres container without a volume attached, then `docker start pg-data` again. Is the data still there? Now suppose you had run `docker rm -f pg-data` instead - what happened to everything in that database?
* Your Airflow DAG file is bind-mounted from your laptop. You edit the DAG file locally - do you need to rebuild the image to see the change take effect?

---

## Configuration with Environment Variables

The pipeline script earlier connected to Postgres with `host="postgres", dbname="pipeline", user="pipeline", password="pipeline"` written directly into the Python code. That is fine for a five-minute test, but it is a habit worth breaking immediately - hardcoded credentials get committed to Git by accident, and a hardcoded hostname means the same code cannot run against a different database without editing the script itself.

**Environment variables** solve this. Instead of writing values into the code, you read them from the environment at runtime, and set the actual values separately - in your Compose file for local work, and through your platform's secret manager in production.

```python
import os
import psycopg2

conn = psycopg2.connect(
    host=os.getenv("DB_HOST"),
    dbname=os.getenv("DB_NAME"),
    user=os.getenv("DB_USER"),
    password=os.getenv("DB_PASSWORD"),
)
```

> **Note:** `os.getenv("DB_HOST")` reads the value of the `DB_HOST` environment variable at the moment the script runs. If nothing has set that variable, it returns `None` instead of crashing immediately - you can pass a second argument like `os.getenv("DB_HOST", "localhost")` to supply a default.

Set the actual values in your Compose file, not in the code:

```yaml
services:
  pipeline:
    build: .
    environment:
      DB_HOST: postgres
      DB_NAME: pipeline
      DB_USER: pipeline
      DB_PASSWORD: pipeline
```

> ⚠️ **Security:** Even this is only acceptable because `pipeline`/`pipeline` are throwaway local development credentials. For anything closer to real credentials, use an `.env` file (loaded via `env_file:` in Compose) that is listed in both `.gitignore` and `.dockerignore`, so the actual secret values never enter version control or get baked into an image layer. Compose reads `.env` automatically if it sits next to `docker-compose.yml`, and your code stays identical either way - it always just calls `os.getenv()`. Treat `.env` as a convenience for local configuration only, not as production secret management - it is still a plain text file. Production credentials should come from your platform's actual secret manager (AWS Secrets Manager, a Kubernetes Secret, and so on), which this roadmap covers later.

### Concept Check

* If `DB_PASSWORD` is hardcoded directly in `pipeline.py`, what happens to that password the moment the file is pushed to a public GitHub repository?
* What changes in the Python code above if you move from a local Postgres container to a managed cloud database - the code itself, or just the environment variable values?

---

## Networking Between Containers

A single container is rarely enough. A real pipeline needs Postgres to talk to Airflow, or Spark workers to talk to a Spark master. By default, containers cannot see each other unless they share a **network**.

### The Problem Without a Shared Network

```bash
docker run -d --name postgres-db postgres:16-alpine
docker run -d --name airflow-web apache/airflow:2.9.0
## airflow-web cannot reach postgres-db - they are isolated from each other
```

### Creating a User-Defined Network

```bash
## Create a network both containers will join
docker network create pipeline-net

## Attach both containers to it
docker run -d --name postgres-db --network pipeline-net postgres:16-alpine
docker run -d --name airflow-web --network pipeline-net apache/airflow:2.9.0
```

Once both containers are on `pipeline-net`, Airflow can reach Postgres using the container's **name** as if it were a hostname - no IP addresses needed.

```text
DB connection string inside airflow-web:
postgresql://airflow:airflow@postgres-db:5432/airflow
                              ^^^^^^^^^^^
                              this is the container NAME, resolved automatically
```

> 💡 **Tip:** This is exactly why Docker Compose (next section) is so much more practical than raw `docker run` commands for multi-container pipelines - Compose automatically puts every service defined in one file onto a shared network and lets them address each other by service name, with zero manual `docker network create` steps.

---

## Docker Compose - Orchestrating a Real Data Stack

Running several separate `docker run` commands with matching network flags, volume flags, and port flags every time you want to start your local data stack is unmanageable. **Docker Compose** lets you define every container, its ports, its volumes, and its dependencies in one YAML file, then start the entire stack with a single command.

### Starting Small - Compose with One Service

Before wiring together a multi-service stack, here is the smallest possible Compose file - just the pipeline container from earlier, with no other services yet.

```yaml
services:
  pipeline:
    build: .
```

```bash
docker compose up --build
```

This does exactly what `docker build` plus `docker run` did earlier, just through a config file instead of two separate commands. The value of Compose only becomes obvious once a second service joins.

### Adding a Second Service - Pipeline Plus Postgres

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: pipeline
      POSTGRES_PASSWORD: pipeline
      POSTGRES_DB: pipeline
    ports:
      - "5432:5432"

  pipeline:
    build: .
    depends_on:
      - postgres
```

Two services, wired together automatically - no manual `docker network create` step, because Compose puts every service in the same file onto one shared network by default, addressable by service name. This is the same behavior covered under Networking above, just without the manual setup.

### Understanding Host Port vs Container Port

The `ports:` line above reads `"5432:5432"`, and it is easy to assume that number only matters once. It actually names two different things.

    "5432:5432"
       ^     ^
     host  container

    localhost:5432  ---->  Docker host port 5432  ---->  Postgres container's port 5432
    (from your laptop's browser or a GUI tool like DBeaver)

But containers talking to *each other* never go through the host-mapped port at all - they use the container's own port directly, over the network Compose created:

    pipeline container  ---->  postgres:5432  (container port, not the host mapping)

> 🔴 **Common Mistake:** Trying to connect one container to another using `localhost:5432` or the host-mapped port, the same way you would from your own laptop. Inside the Docker network, `postgres:5432` is correct - `5432` there is the container's own port, and `postgres` is the service name acting as the hostname. The `"5432:5432"` mapping in `ports:` only matters for reaching Postgres *from your host machine*, e.g. from a local GUI database tool. If two containers are talking to each other, drop the host side entirely and just use `service-name:container-port`.

> 💡 **Tip:** If nothing on your host machine needs to reach a service directly - no local GUI tool, no browser - you can leave `ports:` off that service entirely. Other containers on the same Compose network can still reach it by service name and container port; `ports:` is only required for host-to-container access.

### A Larger Real-World Example - Postgres, Kafka, and Airflow

The pattern above scales to as many services as a real pipeline needs. Here is a more complete example wiring together Postgres, Kafka (with its Zookeeper dependency), and Airflow - the kind of stack you would actually run for a data engineering project.

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  zookeeper:
    image: confluentinc/cp-zookeeper:7.6.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    depends_on:
      - zookeeper
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    ports:
      - "9092:9092"

  airflow:
    image: apache/airflow:2.9.0
    depends_on:
      - postgres
    environment:
      AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres:5432/airflow
    volumes:
      - ./dags:/opt/airflow/dags
    ports:
      - "8080:8080"
    command: standalone

volumes:
  pgdata:
```

> **Note:** Plain `depends_on` controls *startup order* only - it tells Compose to start `postgres` before `kafka` and `airflow`, but it does not wait for Postgres to be fully ready to accept connections, only for the container process to have launched. The next section shows the `healthcheck` pattern that fixes this properly.

### Waiting for a Service to Actually Be Ready

A container can report "started" long before the application inside it is ready to accept connections - Postgres's process can be running while it is still initializing its data directory. A `healthcheck` lets Compose test *readiness*, not just startup, and `depends_on` can then wait for that healthy state specifically.

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U airflow"]
      interval: 5s
      timeout: 5s
      retries: 5

  airflow:
    image: apache/airflow:2.9.0
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres:5432/airflow
    ports:
      - "8080:8080"
    command: standalone

volumes:
  pgdata:
```

> 📌 **Engineering Decision:** Use `depends_on` with `condition: service_healthy` whenever one service in Compose genuinely cannot function until another is ready to accept connections - a database is the most common case. For services where a brief early failure is harmless because the client retries on its own (like the pipeline script later in this module), a plain `depends_on` plus a retry loop in the application code is a simpler, equally valid choice. Reach for the healthcheck version once you are tired of writing retry logic in every single service.

### Running the Stack

```bash
## Build and start every service defined above, in the background
docker compose up -d

## See the status of every service
docker compose ps
```

```text
NAME                  IMAGE                        STATUS
myproject-postgres-1   postgres:16-alpine           Up 12 seconds
myproject-zookeeper-1  confluentinc/cp-zookeeper    Up 12 seconds
myproject-kafka-1      confluentinc/cp-kafka        Up 8 seconds
myproject-airflow-1    apache/airflow:2.9.0         Up 12 seconds
```

```bash
## Follow logs from every service at once
docker compose logs -f

## Follow logs from just one service
docker compose logs -f airflow

## Run a one-off command inside a service, e.g. create an Airflow admin user
docker compose exec airflow airflow users create \
    --username admin --password admin \
    --firstname Admin --lastname User \
    --role Admin --email admin@example.com

## Stop everything but keep volumes (your data survives)
docker compose down

## Stop everything AND delete volumes - use only when you want a clean slate
docker compose down -v
```

> 🔴 **Common Mistake:** Running `docker compose down -v` out of habit to "clean up" and permanently deleting the named Postgres volume along with it - including every row of data the pipeline had written during testing. Use plain `docker compose down` for a normal stop; only add `-v` when you deliberately want to wipe persisted data and start completely fresh.

### Concept Check

* In the Compose file above, why can the Airflow service connect to Postgres using the hostname `postgres` instead of an IP address?
* What is the practical difference between `docker compose down` and `docker compose down -v`?

> 💡 **Practice:** Save the Compose file above as `docker-compose.yml`, run `docker compose up -d`, then confirm Postgres is reachable with `docker compose exec postgres psql -U airflow -d airflow -c "SELECT 1;"`. Bring the stack down with a plain `docker compose down`, start it again, and confirm your data is still there.

---

## Troubleshooting a Broken Data Stack

Here is a Compose file with three real, common mistakes baked in. Find and fix all three before continuing.

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow

  airflow:
    image: apache/airflow:2.9.0
    environment:
      AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@localhost:5432/airflow
    ports:
      - "8080:8080"
    command: standalone
```

> 📌 **Remember:** Try to spot all three issues yourself before reading on. This is exactly the kind of broken configuration you will be handed to debug in a real job or an interview.

**Issue 1 - `localhost` instead of the service name.** Inside the `airflow` container, `localhost` refers to the Airflow container itself, not the Postgres container. It must point to the Postgres **service name**, `postgres`, which Compose resolves automatically on the shared network.

**Issue 2 - No volume on Postgres.** Without a `volumes` entry, every row written to this database disappears the instant `docker compose down` runs. Add a named volume mapped to `/var/lib/postgresql/data`.

**Issue 3 - No `depends_on`.** Without it, Compose may start both containers at the same moment, and Airflow can attempt to connect before Postgres is listening at all, causing an early connection failure on first boot.

The corrected version:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - pgdata:/var/lib/postgresql/data

  airflow:
    image: apache/airflow:2.9.0
    depends_on:
      - postgres
    environment:
      AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres:5432/airflow
    ports:
      - "8080:8080"
    command: standalone

volumes:
  pgdata:
```

---

## Docker Best Practices for Data Pipelines

### Pin Your Base Image Version

```dockerfile
## Bad - "latest" changes over time, your build is not reproducible
FROM python:latest

## Good - the exact same image every time you or a teammate builds this
FROM python:3.11.9-slim
```

A pipeline that works today on `python:latest` can silently break next month when that tag points to a new Python version. Pinning a specific version means the image you build today is the image you build in six months.

### Use .dockerignore

Just like `.gitignore`, a `.dockerignore` file stops Docker from copying unnecessary or sensitive files into the image's build context.

```text
__pycache__/
*.pyc
.venv/
.env
.git
data/
*.csv
```

> ⚠️ **Security:** Without a `.dockerignore`, a stray `.env` file containing database credentials in your project folder can get copied straight into an image layer - and if that image is ever pushed to a registry, the secret goes with it. Always exclude `.env` files and credentials explicitly.

### Never Run as Root in Production Images

```dockerfile
FROM python:3.11-slim
RUN useradd -ms /bin/bash pipelineuser
WORKDIR /app
COPY --chown=pipelineuser:pipelineuser . .
USER pipelineuser
CMD ["python", "pipeline.py"]
```

By default a container runs as root, meaning anything that goes wrong inside it has root-level access to that container's filesystem. Running as a dedicated non-root user limits the blast radius if the container is ever compromised.

### Keep Images Small

```dockerfile
## Bad - full Ubuntu base, hundreds of MB before you add anything
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 python3-pip

## Good - purpose-built Python image, a fraction of the size
FROM python:3.11-slim
```

A smaller image builds faster, pushes to a registry faster, and pulls faster on every server that needs to run it - which matters a great deal once a pipeline is deployed and images are pulled automatically on every deploy.

> 📌 **Engineering Decision:** Reach for `python:3.11-slim` as your default base for pipeline containers rather than the full `python:3.11` image or a raw `ubuntu` image. It has everything a typical pandas or SQL-based pipeline needs, and it is a fraction of the size of the full image - only step up to the full image if you hit a missing system library that `slim` does not include.

### Concept Check

* Why does pinning `FROM python:3.11.9-slim` instead of `FROM python:latest` matter for a pipeline that a teammate builds from the same Dockerfile six months from now?
* What is the actual security risk of a container running as root, given that the container is already isolated from the host?

---

## Hands-on Lab - Containerizing a Local Data Stack

1. Create a project folder and a Python pipeline script that reads its database connection details from environment variables and inserts one row into a table.

```bash
mkdir docker-de-lab && cd docker-de-lab
cat > pipeline.py << 'EOF'
import os
import time
import psycopg2

## Configuration comes from the environment, never hardcoded
DB_HOST = os.getenv("DB_HOST")
DB_NAME = os.getenv("DB_NAME")
DB_USER = os.getenv("DB_USER")
DB_PASSWORD = os.getenv("DB_PASSWORD")

## Retry briefly in case Postgres is still starting up
## (kept even with a healthcheck in Compose - defense in depth for local runs)
conn = None
for attempt in range(10):
    try:
        conn = psycopg2.connect(
            host=DB_HOST, dbname=DB_NAME, user=DB_USER, password=DB_PASSWORD
        )
        break
    except psycopg2.OperationalError as e:
        print(f"Postgres not ready yet (attempt {attempt + 1}/10): {e}")
        time.sleep(2)

if conn is None:
    raise SystemExit("Could not connect to Postgres after 10 attempts")

cur = conn.cursor()
cur.execute("CREATE TABLE IF NOT EXISTS orders (id SERIAL PRIMARY KEY, restaurant TEXT, amount NUMERIC)")
cur.execute("INSERT INTO orders (restaurant, amount) VALUES (%s, %s)", ("Swiggy - Koramangala", 487.50))
conn.commit()
print("Row inserted successfully")
EOF

echo "psycopg2-binary" > requirements.txt
```

2. Write the Dockerfile for the pipeline.

```bash
cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "pipeline.py"]
EOF
```

3. Write the Compose file - Postgres with a healthcheck and a named volume, and the pipeline configured entirely through environment variables, waiting on Postgres to be genuinely healthy before it starts.

```bash
cat > docker-compose.yml << 'EOF'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: pipeline
      POSTGRES_PASSWORD: pipeline
      POSTGRES_DB: pipeline
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pipeline"]
      interval: 5s
      timeout: 5s
      retries: 5

  pipeline:
    build: .
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DB_HOST: postgres
      DB_NAME: pipeline
      DB_USER: pipeline
      DB_PASSWORD: pipeline

volumes:
  pgdata:
EOF
```

4. Build and run the whole stack.

```bash
docker compose up --build
```

Expected output includes:

```text
myproject-postgres-1   | database system is ready to accept connections
myproject-pipeline-1   | Row inserted successfully
myproject-pipeline-1 exited with code 0
```

5. Verify the row actually persisted in Postgres.

```bash
docker compose run --rm postgres psql -h postgres -U pipeline -d pipeline -c "SELECT * FROM orders;"
```

```text
 id |      restaurant       | amount
----+------------------------+--------
  1 | Swiggy - Koramangala   | 487.50
```

6. Confirm persistence survives a restart - bring the stack down without deleting volumes, then check the row is still there.

```bash
docker compose down
docker compose up -d postgres
docker compose run --rm postgres psql -h postgres -U pipeline -d pipeline -c "SELECT * FROM orders;"
## The row from step 5 is still present - the named volume kept it
```

7. Intentionally break the connection, then debug it using only `docker compose logs` - the way you would diagnose a real failed pipeline run. Change `DB_HOST` in `docker-compose.yml` to a wrong value:

```yaml
  pipeline:
    build: .
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DB_HOST: postgres-typo   ## intentionally wrong
      DB_NAME: pipeline
      DB_USER: pipeline
      DB_PASSWORD: pipeline
```

```bash
docker compose up --build pipeline
docker compose logs pipeline
```

```text
Postgres not ready yet (attempt 1/10): could not translate host name "postgres-typo" to address
...
Could not connect to Postgres after 10 attempts
```

The error names the exact problem - the hostname does not resolve, because no service in this Compose file is named `postgres-typo`. Fix `DB_HOST` back to `postgres` and confirm the pipeline succeeds again.

You are done when step 6 shows the same row without re-running the pipeline, and step 7 shows you can read a connection failure from logs alone and trace it back to its exact cause.

---

## Quick Reference

| Command | What it Does |
|---|---|
| `docker build -t name:tag .` | Build an image from a Dockerfile |
| `docker run -d --name x image` | Start a container in the background |
| `docker ps` / `docker ps -a` | List running / all containers |
| `docker logs -f name` | Follow a container's logs live |
| `docker exec -it name bash` | Open a shell inside a running container |
| `docker inspect name` | Show a container's full config - env vars, mounts, networks, IP |
| `docker stop name` / `docker rm name` | Stop / remove a container |
| `docker volume create name` | Create a named, Docker-managed volume |
| `docker network create name` | Create a shared network for containers |
| `docker compose up -d` | Start every service in a Compose file |
| `docker compose down` | Stop services, keep volumes |
| `docker compose down -v` | Stop services and delete volumes |
| `docker compose logs -f service` | Follow logs for one Compose service |
| `docker compose exec service cmd` | Run a command inside a running Compose service |
| `os.getenv("VAR_NAME")` | Read a config value from the environment in Python, instead of hardcoding it |
| `depends_on: service: condition: service_healthy` | Wait for a dependency to be genuinely ready, not just started |

### Common Mistakes

Forgetting a `.dockerignore` file lets Docker copy `.env` files, `.git` history, and large local data folders straight into the build context, slowing every build and risking a leaked credential baked permanently into an image layer - always add one before your first `docker build`.

Using `FROM python:latest` instead of a pinned version like `FROM python:3.11.9-slim` means the exact same Dockerfile can produce a different image next month when the `latest` tag moves - pin every base image to a specific version for reproducible builds.

Running `docker compose down -v` as a routine cleanup habit permanently deletes named volumes and everything in them, including database data you meant to keep - only add `-v` when you deliberately want a clean slate, and use plain `docker compose down` otherwise.

Connecting to another container using `localhost` instead of its service name inside a Compose network causes connection failures, because `localhost` inside a container always refers to that container itself, never a neighboring one - use the service name defined in `docker-compose.yml` as the hostname instead.

Copying all source code before installing dependencies in a Dockerfile (`COPY . .` before `RUN pip install`) forces Docker to reinstall every dependency on every single code change, since that layer's cache is invalidated - always copy `requirements.txt` and install dependencies first, then copy the rest of the code.

Hardcoding database credentials or hostnames directly in pipeline code means the same script cannot move between local, staging, and production without editing the source - and a credential typed into a `.py` file has a real chance of being committed to Git. Read configuration through `os.getenv()` and set the actual values in Compose's `environment:` block or an `.env` file instead.

