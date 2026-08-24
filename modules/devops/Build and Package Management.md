---
title: "Build & Package Management"
slug: "build-package-management-devops"
tags: "MAVEN, GRADLE, NPM, BUILD-TOOLS, PACKAGE-MANAGEMENT, CI-CD"
description: "\"This module teaches you how software goes from raw source code to a deployable artifact."
primaryKeyword: ""
---

## Build and Package Management

> 📌 **Remember:** The goal of this module is not to memorise every command. Focus on understanding what build tools and package managers actually do and why they exist. Once that clicks, every language ecosystem will feel familiar even when the tool names differ.

At the end of this module there is a complete reference project — a real Flask app you can clone, run, test, and build into a Docker image using everything covered here.

### What You Will Learn

* Why build tools and package managers exist and what problem each one solves
* How to read and understand build configs across different languages
* How to use Gradle for Java projects and Poetry for Python projects
* How dependencies work, what lock files do, and why they matter
* How to version artifacts properly and why it matters in production
* How to package your app as a Docker image the right way
* How to tie everything together with a Makefile
* How to run a complete build, test, and package workflow yourself

### Why This Matters for DevOps Engineers

You write pipeline steps every day. Those steps install dependencies, run tests, build artifacts, and push images. If you do not understand what those steps are actually doing, you cannot fix them when they break — and they will break.

Build and package management is also where most CI/CD problems live. "Works on my machine" almost always traces back to a dependency version mismatch, a build environment difference, or an artifact that was not properly locked.

-

## Why Build and Package Management Exists

### The Build Problem

You write code in `.py` or `.java` files. The server that runs your application does not care about those files directly. It needs a packaged, runnable artifact — a `.jar`, a `.whl`, a Docker image. Getting from source code to that artifact is what build management solves.

Picture a team of five developers working on a Java application. Developer A builds it on their Mac with Java 17. Developer B builds on Windows with Java 11. The CI server runs Java 8. The production server runs Java 17. Every environment produces a slightly different artifact. Bugs appear in production that never showed up locally. Nobody knows why.

Build tools fix this by making the build process explicit, repeatable, and environment-independent. The same build command produces the same artifact regardless of who runs it or where.

### The Dependency Problem

Your Python application uses 12 third-party libraries. Each library has its own dependencies. Some of those conflict with each other. Another project on the same machine needs a different version of the same library.

Without a package manager this is a nightmare — manually downloading files, copying them in, tracking versions somewhere, hoping nothing breaks when you update one thing.

Package managers fix this by letting you declare what you need in a file, locking exact versions, and installing everything reproducibly with one command.

### How They Work Together

Source Code (.py, .java, .go)
        │
        ▼
    Package Manager
      → Downloads all dependencies from the internet
      → Locks the exact version of every package
      → Isolates packages from other projects on the same machine
        │
        ▼
    Build Tool
      → Compiles code (if the language needs it)
      → Runs the test suite
      → Packages everything into one deployable artifact
        │
        ▼
    Artifact
      → Ready to deploy
      → Identical on every machine
      → Versioned and stored in a registry

Two separate concerns, working in sequence. The package manager gets everything ready. The build tool takes over and produces the final output.

-

## Build Tools - What They Are and What They Do

### The Same Job, Different Tools

Every build tool regardless of language does roughly the same things:

    1. Dependency resolution  → fetch all libraries the project needs
    2. Compilation            → turn source files into runnable code (not all languages need this)
    3. Testing                → run the test suite and report results
    4. Packaging              → bundle everything into a deployable artifact
    5. Publishing             → push the artifact to a registry

The tool names change by language but the concept is identical.

### Common Build Tools at a Glance

| Language | Build Tool | Config File | Main Command |
|---|---|---|---|
| Java / Kotlin | Gradle | `build.gradle` | `./gradlew build` |
| Java | Maven | `pom.xml` | `mvn package` |
| Python | Poetry | `pyproject.toml` | `poetry build` |
| Python | pip + setuptools | `requirements.txt` | `pip install` |
| JavaScript | npm | `package.json` | `npm run build` |
| JavaScript | yarn | `package.json` | `yarn build` |
| Go | go build | `go.mod` | `go build ./...` |
| Rust | Cargo | `Cargo.toml` | `cargo build` |

As a DevOps engineer you will encounter all of these in pipelines. You need to know enough to write a step that runs the build — even if you did not write the application.

-

## Java Builds With Gradle

### Why Gradle

Java is one of the most common languages in enterprise DevOps environments. Gradle is the modern standard for Java builds — it replaced Maven for most new projects because it is faster and more flexible.

Maven uses XML for configuration (`pom.xml`) — verbose and rigid. Gradle uses a Groovy or Kotlin DSL (`build.gradle`) — much cleaner and programmable. Gradle also only rebuilds what actually changed, so large codebases build significantly faster.

### Project Structure

```
my-java-app/
├── build.gradle          ← build configuration
├── settings.gradle       ← project name
├── gradlew               ← gradle wrapper script — always use this
├── gradlew.bat           ← windows version of the wrapper
└── src/
    ├── main/
    │   └── java/
    │       └── com/myapp/
    │           └── App.java
    └── test/
        └── java/
            └── com/myapp/
                └── AppTest.java
```

Always use `./gradlew` (the wrapper script) instead of a globally installed Gradle. The wrapper downloads the exact Gradle version the project was built with — so everyone on the team gets the same version automatically without installing anything.

### A Typical build.gradle

```groovy
plugins {
    id 'java'
    id 'application'
}

group = 'com.mycompany'
version = '1.0.0'

repositories {
    mavenCentral()    ## where to download dependencies from
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web:3.1.0'
    implementation 'com.google.guava:guava:32.0.0-jre'

    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.3'
}

application {
    mainClass = 'com.mycompany.App'
}

test {
    useJUnitPlatform()
}
```

### Common Gradle Commands

```bash
## Build the project — compile, run tests, create the JAR
./gradlew build

## Just compile without running tests
./gradlew compileJava

## Run tests only
./gradlew test

## Create the runnable JAR file
./gradlew jar

## Run the app locally
./gradlew run

## See all available tasks in this project
./gradlew tasks

## Clean the build folder — useful when builds behave strangely
./gradlew clean

## Build without running tests — use sparingly
./gradlew build -x test
```

### What Gets Produced

```bash
## After ./gradlew build the output lives in the build/ folder:

build/
├── classes/         ← compiled .class files
├── libs/
│   └── my-app-1.0.0.jar    ← the artifact you deploy
├── reports/
│   └── tests/       ← HTML test report you can open in a browser
└── test-results/    ← JUnit XML results consumed by CI
```

The `.jar` file is what you deploy. In a pipeline you build it, then either run it directly on a server or copy it into a Docker image.

-

## Python Builds With Poetry

### Why Poetry

Python has many packaging tools — pip, setuptools, conda, pipenv. Poetry has become the modern standard because it handles dependency management, virtual environments, and packaging all in one tool.

The old way had real problems:

    Old workflow (requirements.txt):
      pip install flask
      pip freeze > requirements.txt

      Problems:
      → No way to separate dev tools from production dependencies
      → No lock file by default — "latest" today is different in 6 months
      → Virtual environments managed separately with another tool
      → No standard way to build and publish packages

    Poetry fixes all of this in one tool.

### Installing Poetry

```bash
## Use the official installer — not pip install poetry
curl -sSL https://install.python-poetry.org | python3 -

poetry --version    ## verify it worked
```

### Starting a Project

```bash
## Create a brand new project
poetry new my-app

## Or initialize inside an existing folder
cd existing-project
poetry init
```

This creates:

```
my-app/
├── pyproject.toml    ← all config and dependencies in one file
├── poetry.lock       ← exact locked versions — always commit this to git
├── README.md
└── my_app/
    └── __init__.py
```

### pyproject.toml — One File for Everything

```toml
[tool.poetry]
name = "my-app"
version = "1.0.0"
description = "A sample Flask application"
authors = ["Your Name <you@company.com>"]

[tool.poetry.dependencies]
python = "^3.11"
flask = "^3.0.0"
requests = "^2.31.0"

[tool.poetry.group.dev.dependencies]
pytest = "^7.4.0"
black = "^23.0.0"
flake8 = "^6.0.0"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

Notice the separation: `[tool.poetry.dependencies]` for what the app needs to run, `[tool.poetry.group.dev.dependencies]` for development-only tools. Your production Docker image will not have pytest or black installed — only the packages the app actually needs.

### Common Poetry Commands

```bash
## Install all dependencies — creates a virtual environment automatically
poetry install

## Install only production dependencies — use this for Docker builds
poetry install --only main

## Add a new dependency
poetry add flask

## Add a dev-only dependency
poetry add --group dev pytest

## Remove a dependency
poetry remove requests

## Run a command inside the virtual environment
poetry run python app.py
poetry run pytest

## Activate the virtual environment in your shell
poetry shell

## Build the package — creates .whl and .tar.gz in dist/
poetry build

## Show all installed packages
poetry show

## Update all dependencies to the latest allowed versions
poetry update

## Check for version conflicts
poetry check
```

### Why the Lock File Matters

The `poetry.lock` file records the exact version of every package and every package that those packages depend on. When someone runs `poetry install` with a lock file, Poetry installs exactly those versions — not "the latest that matches the constraint."

    pyproject.toml says:  flask = "^3.0.0"
    poetry.lock says:     flask = 3.0.2  (this exact version, always)

    Without lock file:
      You install today       → flask 3.0.2
      Colleague installs next month → flask 3.0.3 (new bug introduced)
      CI installs in 6 months → flask 3.1.0 (breaking change sneaks in)

    With lock file:
      Everyone always installs flask 3.0.2
      Consistent builds everywhere, every time

> 📌 **Remember:** Always commit `poetry.lock` to git. It is the guarantee that every environment — your laptop, your colleague's machine, CI, production — installs exactly the same thing.

-

## Dependencies and Package Managers

### What a Package Manager Actually Does

When you write `flask = "^3.0.0"` in your config file, you are just declaring what you need. The package manager handles everything else:

    1. Looks up flask on PyPI (Python's public package registry)
    2. Finds the latest version matching ^3.0.0
    3. Reads flask's own list of dependencies
    4. Resolves the full tree (flask needs Werkzeug, Jinja2, Click...)
    5. Checks for version conflicts across all packages
    6. Downloads and installs everything
    7. Records every exact version in the lock file

You declare what you need. The package manager figures out the rest.

### Dependency Types — Why They Matter

Keeping production dependencies lean matters for security and image size:

| Type | Purpose | Include in Production? |
|---|---|---|
| Production | App needs this to run | Yes |
| Dev | Testing, linting, formatting tools | No |
| Optional | Extra features not always needed | Only if needed |

A Docker image with pytest, black, and flake8 installed is larger and has a bigger attack surface than it needs to be. Separate your deps properly.

### Version Constraint Syntax

You will see these everywhere — in `pyproject.toml`, `package.json`, `build.gradle`:

```
flask==3.0.2        → exact version only — never changes
flask^3.0.0         → >=3.0.0 and <4.0.0  (caret — most common)
flask~3.0.0         → >=3.0.0 and <3.1.0  (tilde — patch updates only)
flask>=3.0.0        → 3.0.0 or higher — risky, could break on major update
flask>=3.0,<4.0     → explicit range
```

Use `^` (caret) for most dependencies. It allows patch and minor updates automatically but prevents breaking major version changes from sneaking in.

### Dependency Security

Every dependency is code you did not write and cannot fully audit. Old dependencies with known security holes are one of the most common attack vectors in production systems.

Basic hygiene:
* Run `npm audit` or `pip-audit` regularly to find known vulnerabilities
* Pin versions in lock files — never use `latest`
* Keep dependencies updated — old versions have known issues
* Review what you add before adding it — do not blindly install unknown packages
* Use private registries (Artifactory, Nexus) in enterprise environments to control which packages your team can use

-

## Versioning Artifacts

### Why Versioning Matters

Once your build tool packages the code, you have an artifact. That artifact needs a clear version number so you can track exactly what is deployed, roll back quickly if something breaks, and communicate changes across your team.

Never deploy an artifact tagged `latest` to production. You cannot tell what version is actually running, you cannot roll back to a specific previous state, and you cannot trace a production bug to the commit that caused it.

### Semantic Versioning — The Industry Standard

The standard is `MAJOR.MINOR.PATCH`:

```
Version: 2.4.1
         │ │ └── PATCH → bug fix, nothing new, nothing broken
         │ └──── MINOR → new feature added, everything still backward compatible
         └────── MAJOR → breaking change — existing code may stop working

Examples:
  1.0.0 → 1.0.1   Fixed a login bug
  1.0.1 → 1.1.0   Added a new /users endpoint
  1.1.0 → 2.0.0   Restructured the API — old endpoints removed
```

### Tagging Artifacts in Practice

```bash
## Tag with the version from pyproject.toml
VERSION=$(poetry version -s)    ## outputs: 1.2.3
docker build -t my-app:$VERSION .

## Tag with the git commit SHA for full traceability
GIT_SHA=$(git rev-parse --short HEAD)    ## outputs: a3f8c12
docker build -t my-app:$GIT_SHA .

## Best practice — use both in production
docker build -t my-app:$VERSION-$GIT_SHA .
docker tag my-app:$VERSION-$GIT_SHA my-app:latest
```

Using the git SHA means you can trace any running container back to the exact commit that produced it. If something breaks in production at 2am you know exactly where to look.

### Where Artifacts Are Stored

Once built and tagged, artifacts go to a registry:

| Artifact Type | Registry Options |
|---|---|
| Docker images | Amazon ECR, Docker Hub, GitHub Container Registry |
| Python packages | PyPI (public), Artifactory, AWS CodeArtifact (private) |
| Java JARs | Maven Central (public), Nexus, Artifactory (private) |
| npm packages | npmjs.com (public), Verdaccio, Artifactory (private) |

In a pipeline: build → tag with version → push to registry → deploy by pulling that exact tag.

-

## Packaging With Docker

### What Docker Solves at This Stage

You have a Python Flask app. It works on your machine. The staging server has a different Python version, different OS libraries, different system packages. It breaks.

A Docker image bundles the app, the runtime, and everything it needs into one artifact. The server just needs Docker — nothing else. Same image, identical behaviour everywhere.

### A Production-Quality Dockerfile for Flask

```dockerfile
## Stage 1 — install all dependencies
FROM python:3.11-slim AS builder

WORKDIR /app

## Install poetry
RUN pip install poetry==1.7.1

## Copy dependency files first — Docker caches this layer
## Dependencies only reinstall when these files change, not on every code change
COPY pyproject.toml poetry.lock ./

## Install only production deps — no virtual environment needed inside a container
RUN poetry config virtualenvs.create false && \
    poetry install --only main --no-interaction --no-ansi

## Stage 2 — copy only what is needed to actually run the app
FROM python:3.11-slim AS runtime

WORKDIR /app

## Create a non-root user — never run apps as root inside containers
RUN addgroup --system appgroup && \
    adduser --system --ingroup appgroup appuser

## Copy installed packages from the builder stage
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin

## Copy application code
COPY --chown=appuser:appgroup . .

## Switch to non-root user
USER appuser

EXPOSE 5000

CMD ["python", "-m", "flask", "run", "--host=0.0.0.0", "--port=5000"]
```

### Why Two Stages

This is called a **multi-stage build**. Stage 1 does the heavy lifting. Stage 2 produces the lean image that actually runs in production.

    Without multi-stage:
      Image contains: Python + Poetry + all build tools + app code
      Image size: ~800MB
      Security risk: build tools do not belong in production

    With multi-stage:
      Stage 1 installs everything needed to build
      Stage 2 copies only the installed packages and app code
      Image size: ~120MB
      Security: minimal attack surface — only what the app needs to run

### Layer Caching — Why Order Matters in a Dockerfile

```dockerfile
## Slow — no caching benefit
COPY . .
RUN poetry install

## Fast — dependencies cached separately from code
COPY pyproject.toml poetry.lock ./    ## only changes when deps change
RUN poetry install                     ## this layer is cached until deps change
COPY . .                               ## code changes every commit, but install above is cached
```

Copy dependency files first, install, then copy source code. Dependencies change rarely. Source code changes constantly. Docker reuses the cached install layer on every code-only change — dramatically faster builds in CI.

-

## Automating With Makefile

### Why a Makefile

A `Makefile` at the root of your project gives everyone a consistent set of commands regardless of the underlying tool. Instead of remembering the full pytest command with every flag, your teammate just runs `make test`.

    Without Makefile:
      "How do I run tests?" → "Run poetry run pytest -v --cov=app --cov-report=term-missing tests/"
      "How do I build the image?" → dig through the README hoping it is not 3 months out of date

    With Makefile:
      make test    → runs tests
      make build   → builds the Docker image
      make lint    → runs the linter
      make help    → shows every available command

Your CI pipeline calls `make test` and `make build`. Your developer does the same locally. Identical commands, identical results.

### A Practical Makefile for a Flask Project

```makefile
## Variables
APP_NAME  = my-flask-app
VERSION   = $(shell poetry version -s)
GIT_SHA   = $(shell git rev-parse --short HEAD)
IMAGE_TAG = $(APP_NAME):$(VERSION)-$(GIT_SHA)
REGISTRY  = 123456789012.dkr.ecr.ap-south-1.amazonaws.com

.PHONY: help install test lint format build push run run-docker clean ci

## Show all available commands
help:
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | \
	awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

## Install all dependencies
install:
	poetry install

## Run tests with coverage
test:
	poetry run pytest -v --cov=app --cov-report=term-missing tests/

## Run linting checks
lint:
	poetry run flake8 app/ tests/
	poetry run black --check app/ tests/

## Auto-format code
format:
	poetry run black app/ tests/

## Build the Docker image
build:
	docker build -t $(IMAGE_TAG) .
	docker tag $(IMAGE_TAG) $(APP_NAME):latest
	@echo "Built: $(IMAGE_TAG)"

## Push image to the registry
push: build
	aws ecr get-login-password --region ap-south-1 | \
	  docker login --username AWS --password-stdin $(REGISTRY)
	docker tag $(IMAGE_TAG) $(REGISTRY)/$(IMAGE_TAG)
	docker push $(REGISTRY)/$(IMAGE_TAG)

## Run the app locally without Docker
run:
	poetry run flask run --host=0.0.0.0 --port=5000

## Run the app inside Docker
run-docker: build
	docker run -p 5000:5000 --rm $(APP_NAME):latest

## Clean all build artifacts
clean:
	find . -type d -name __pycache__ -exec rm -rf {} +
	find . -type f -name "*.pyc" -delete
	rm -rf dist/ .coverage htmlcov/ .pytest_cache/

## Run the full CI pipeline locally
ci: install lint test build
	@echo "CI pipeline passed locally"
```

Your CI pipeline becomes as simple as:

```yaml
- run: make install
- run: make lint
- run: make test
- run: make build
- run: make push
```

And any developer can run `make ci` to simulate the whole pipeline locally before pushing.

-

## Reference Project - Python Flask App

> 📌 **Remember:** Work through this yourself. Clone it, run every command, and make sure you understand what each step produces. This is the complete build and package management lifecycle end to end.

### Project Structure

```
flask-demo/
├── app/
│   ├── __init__.py
│   └── routes.py
├── tests/
│   ├── __init__.py
│   └── test_app.py
├── Dockerfile
├── Makefile
├── pyproject.toml
├── poetry.lock           ← committed to git
└── README.md
```

### The Application

```python
## app/__init__.py
from flask import Flask

def create_app():
    app = Flask(__name__)
    from app.routes import main
    app.register_blueprint(main)
    return app
```

```python
## app/routes.py
from flask import Blueprint, jsonify

main = Blueprint('main', __name__)

@main.route('/health')
def health():
    return jsonify({"status": "ok", "message": "Build and Package Demo"})

@main.route('/')
def index():
    return jsonify({"message": "Build and Package Demo", "status": "ok"})
```

### The Tests

```python
## tests/test_app.py
import pytest
from app import create_app

@pytest.fixture
def client():
    app = create_app()
    app.config['TESTING'] = True
    with app.test_client() as client:
        yield client

def test_health_check(client):
    response = client.get('/health')
    assert response.status_code == 200
    assert response.get_json()['status'] == 'ok'

def test_index(client):
    response = client.get('/')
    assert response.status_code == 200
    assert 'message' in response.get_json()
```

### The Dependencies

```toml
## pyproject.toml
[tool.poetry]
name = "flask-demo"
version = "1.0.0"
description = "Reference Flask app for Build and Package Management"

[tool.poetry.dependencies]
python = "^3.11"
flask = "^3.0.0"

[tool.poetry.group.dev.dependencies]
pytest = "^7.4.0"
pytest-cov = "^4.1.0"
black = "^23.0.0"
flake8 = "^6.0.0"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

### Running the Full Workflow

```bash
## Set up
git clone https://github.com/yourorg/flask-demo
cd flask-demo
make install

## Run tests
make test
## tests/test_app.py::test_health_check PASSED
## tests/test_app.py::test_index PASSED
## Coverage: 94%

## Run locally without Docker
make run
## curl http://localhost:5000/health
## {"message": "Build and Package Demo", "status": "ok"}

## Build the Docker image
make build
## Built: flask-demo:1.0.0-a3f8c12

## Run inside Docker
make run-docker
## curl http://localhost:5000/health
## {"message": "Build and Package Demo", "status": "ok"}

## Verify the container is running as non-root
docker inspect flask-demo:latest | grep -i user
## Should show appuser — never root

## Run the full pipeline at once
make ci
## install → lint → test → build
## CI pipeline passed locally
```

### What Each Step Produces

Step 1  write code              app/ folder
    Step 2  declare dependencies    pyproject.toml — pinned versions
    Step 3  install                 poetry install — virtual environment created
    Step 4  test                    pytest — must pass before packaging
    Step 5  package                 docker build — versioned Docker image
    Step 6  store                   docker push — image in registry
    Step 7  deploy                  docker run — identical in every environment

This is the complete build and package management cycle. Raw source code becomes a versioned, tested, deployable Docker image that runs identically in development, staging, and production.

-

## Quick Reference

### Build Tools by Language

| Language | Tool | Config File | Command |
|---|---|---|---|
| Java / Kotlin | Gradle | `build.gradle` | `./gradlew build` |
| Java | Maven | `pom.xml` | `mvn package` |
| Python | Poetry | `pyproject.toml` | `poetry build` |
| JavaScript | npm | `package.json` | `npm run build` |
| Go | go build | `go.mod` | `go build ./...` |

### Gradle Commands

```bash
./gradlew build          ## compile + test + package (produces .jar)
./gradlew test           ## run tests only
./gradlew clean build    ## fresh build from scratch
./gradlew build -x test  ## skip tests — use sparingly
```

### Poetry Commands

```bash
poetry install               ## install all deps + create virtualenv
poetry install --only main   ## production only — use for Docker builds
poetry add flask             ## add a dependency
poetry add --group dev pytest ## add a dev-only dependency
poetry run pytest            ## run inside the virtualenv
poetry build                 ## build .whl package
poetry update                ## update deps to latest allowed versions
```

### Version Constraints

```bash
flask==3.0.2    ## exact version — never changes
flask^3.0.0     ## >=3.0.0 and <4.0.0 — most common
flask~3.0.0     ## >=3.0.0 and <3.1.0 — patch updates only
```

### Semantic Versioning

```bash
MAJOR.MINOR.PATCH

MAJOR → breaking change
MINOR → new feature, backward compatible
PATCH → bug fix, nothing new or broken

Never deploy the "latest" tag to production
Always tag with version + git SHA for full traceability
```

### Dockerfile Best Practices

* Use multi-stage builds — lean production images
* Copy dependency files before source code — faster layer caching
* Run as a non-root user — security requirement
* Use `python:3.11-slim` not `python:3.11` — smaller base image

### Makefile Commands

```bash
make install     ## install dependencies
make test        ## run tests
make lint        ## run linter
make build       ## build Docker image
make push        ## push to registry
make run         ## run locally without Docker
make run-docker  ## run in Docker
make ci          ## run full pipeline locally
```

