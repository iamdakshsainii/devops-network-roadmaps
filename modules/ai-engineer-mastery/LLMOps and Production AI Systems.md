---
title: "LLMOps and Production AI Systems"
slug: "llmops-production-ai-systems"
tags: "LLMOPS,MODEL-SERVING,OBSERVABILITY,DOCKER,KUBERNETES,COST-OPTIMIZATION"
description: "Learn to deploy, secure, and observe LLM applications in production - FastAPI serving, streaming, Docker, Kubernetes basics, tracing, and cost control."
primaryKeyword: "LLMOps production AI systems"
---

## Understanding Why a Working Prototype Is Not a Production System

A RAG chatbot works perfectly on your laptop. You ask it a question, it retrieves the right chunks, the model responds in two seconds, everyone in the demo is impressed. Three weeks later it is live for 400 Zerodha support agents, and by 11 AM the response times have crawled past 30 seconds, nobody can tell why the bill jumped to 40,000 rupees overnight, and a single slow request is holding a database connection open long enough to start queuing every request behind it.

None of the model's reasoning got worse. What changed is that a prototype only has to work once, in front of you, on a good day. A production system has to work every time, for every user, including the ones who send malformed input, the ones on a bad network connection, and the ones hitting it at the exact same second as five hundred other people.

**LLMOps** is the discipline of taking an LLM application from a working prototype to a system that survives that. It covers how you serve the model over an API, how you contain and deploy that service reliably, how you know what it is doing at any given moment, and how you keep its cost from growing faster than your business does.

> 📌 **Remember:** A prototype proves the idea works. Production engineering is the separate, substantial body of work that makes it keep working under real traffic, real failures, and real cost pressure.

### Where this module fits in the stack you have already built

Earlier modules covered the pieces this system is made of. LLM Fundamentals covered calling a model. Embeddings and RAG covered retrieving the right context. Agents and Reliability covered making a multi-step call sequence survive failure. Evaluation covered proving the system's outputs are actually good.

This module is what wraps all of that in something you can actually hand a URL to and let real users hit. If the RAG chatbot from the RAG module is the brain, this module is the nervous system, the skeleton, and the immune system around it, the parts that keep it alive under load rather than the parts that make it smart.

### The shape of a production AI system

Before going section by section, it helps to see the whole shape at once. Every piece covered in this module fits into this same picture.

    Client (app / user)
            |
            v
    API Layer (FastAPI + auth + rate limiting)
            |
            v
    Cache check (prompt cache / semantic cache)
      hit  -->  return cached response
      miss  |
            v
    Model call (managed API or self-hosted, containerized, on Kubernetes)
            |
            v
    Observability (traces, spans, cost, eval scores attached to the trace)
            |
            v
    Response streamed back to client

This diagram is the map for this entire module. Each section below builds one box in it, in roughly the order a request actually flows through them, ending with the observability layer that watches every other box at once.

---

## Serving LLM Applications with FastAPI and Pydantic

Whatever else your AI application does, at some point a user's request needs to reach your code over HTTP, and your response needs to go back out. **FastAPI** is the standard choice for this in Python, and the reason it fits LLM applications specifically, not just APIs in general, is worth understanding before you write a line of it.

### Why FastAPI specifically for AI services

FastAPI is built around **Pydantic**, a library for defining the exact shape of data you expect, and validating incoming requests against that shape automatically before your code ever runs. For an AI service this matters more than for a typical CRUD API, because LLM requests carry a lot of easy-to-miss detail, a `temperature` that should be between 0 and 2, a `max_tokens` that should be a positive integer, a `messages` array that should never be empty. Catching a malformed request before it reaches the model saves you a wasted, billed API call to the LLM provider for a request that was never going to work.

FastAPI also has first-class async support, which matters because a call to an LLM provider spends most of its time waiting on the network, not doing CPU work. An async endpoint can hold hundreds of in-flight LLM calls at once without needing hundreds of OS threads.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()

class ChatRequest(BaseModel):
    """
    Defines exactly what a valid chat request looks like. FastAPI
    validates every incoming request against this before your endpoint
    function ever runs, so a malformed request never reaches the model.
    """
    message: str = Field(..., min_length=1, max_length=4000)
    session_id: str
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)
    max_tokens: int = Field(default=512, gt=0, le=4096)

class ChatResponse(BaseModel):
    reply: str
    session_id: str
    tokens_used: int

@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest) -> ChatResponse:
    # By the time this line runs, request.temperature is guaranteed
    # to be a float between 0.0 and 2.0, request.message is guaranteed
    # non-empty. FastAPI already rejected anything that didn't match.
    reply, tokens = await call_llm(request.message, request.temperature)
    return ChatResponse(reply=reply, session_id=request.session_id, tokens_used=tokens)
```

> **Note:** `Field(..., min_length=1, max_length=4000)` means this field is required (the `...`) and must be between 1 and 4000 characters. Pydantic rejects the request with a clear error before `chat()` runs if that is violated, the same way `ge=0.0, le=2.0` on `temperature` rejects a value outside that range.

### Async endpoints and why blocking calls silently ruin them

Writing `async def` on an endpoint does not automatically make everything inside it non-blocking. If you call a synchronous, blocking function inside an `async def` endpoint, you block the entire event loop, every other request being handled by that worker stalls until the blocking call finishes.

```python
import httpx

# WRONG - requests is a synchronous library, this blocks the whole event loop
@app.post("/chat-blocking")
async def chat_blocking(request: ChatRequest):
    import requests
    response = requests.post("https://api.llm-provider.com/v1/chat", json={...})
    # every other in-flight request on this worker is frozen until this returns
    return response.json()

# CORRECT - httpx is async-native, this actually yields control back
@app.post("/chat-async")
async def chat_async(request: ChatRequest):
    async with httpx.AsyncClient() as client:
        response = await client.post("https://api.llm-provider.com/v1/chat", json={...})
        # other requests on this worker are served while this awaits
        return response.json()
```

> 🔴 **Common Mistake:** Marking an endpoint `async def` and assuming that alone makes it non-blocking. If any line inside calls a synchronous library, database driver, or file operation without `await`, that call blocks the entire event loop for every concurrent request on that worker, not just this one. The fix: use async-native libraries (`httpx` instead of `requests`, an async database driver) for anything inside an `async def` endpoint, or explicitly run blocking code in a thread pool with `run_in_threadpool`.

---

## Streaming Responses and Handling Timeouts on Long-Running Calls

A user asking a chatbot a question does not want to stare at a blank screen for eight seconds before the full answer appears. **Streaming** sends the model's output token by token as it is generated, so the user sees the response forming in real time, the same experience you get from ChatGPT's interface.

### Why streaming matters more for LLMs than for typical APIs

Most APIs return in milliseconds, streaming would add complexity for no benefit. LLM responses are different, they can take anywhere from one to thirty seconds depending on length and load, and that gap is long enough that a non-streaming response feels broken even when it is working correctly. Streaming does not make the total generation time faster, it makes the wait feel shorter because the user sees progress immediately.

```python
from fastapi.responses import StreamingResponse
import json

@app.post("/chat-stream")
async def chat_stream(request: ChatRequest):
    async def token_generator():
        async for token in call_llm_streaming(request.message, request.temperature):
            # Server-Sent Events format - each chunk is prefixed with "data: "
            yield f"data: {json.dumps({'token': token})}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(token_generator(), media_type="text/event-stream")
```

> **Note:** `text/event-stream` is the MIME type for Server-Sent Events, a simple standard for a server pushing a sequence of small text updates to a client over one open connection. The client library on the frontend reads each `data: ...` chunk as it arrives and appends it to the visible response, which is what produces the token-by-token typing effect.

### A hung request is as bad as a failed one

A request that never returns and is never cancelled consumes a connection, a worker thread or task slot, and often a paid model call, indefinitely, while telling the user and your monitoring nothing useful. This applies to both streaming and non-streaming calls, and it applies just as much to an agent run, covered in the Agents and Reliability module, as to a single model call.

```python
import asyncio

@app.post("/chat-with-timeout")
async def chat_with_timeout(request: ChatRequest):
    try:
        # Wait at most 30 seconds for the full response. If the model
        # provider hangs or the network stalls, this raises instead of
        # holding the connection open forever.
        reply = await asyncio.wait_for(
            call_llm(request.message, request.temperature),
            timeout=30.0
        )
        return {"reply": reply}
    except asyncio.TimeoutError:
        # The client gets a clear, immediate answer instead of a silent hang
        raise HTTPException(status_code=504, detail="Model response timed out")
```

For a streaming response, the same idea applies per-chunk rather than to the whole call, if no new token arrives within a set window, the connection should be closed rather than left open indefinitely. And exactly as covered in the Agents and Reliability module, a timeout tells you a response did not arrive in time, it does not tell you whether the underlying operation actually completed or failed, that same caution about retries applies here if a request times out and your client considers resubmitting it.

> 📌 **Engineering Decision:** Set an explicit timeout on every external call your service makes, the LLM provider call, any retrieval call, any tool call, never rely on the client's own timeout as your only protection. A hung upstream call should fail loudly and quickly on your side, not tie up your service's resources indefinitely.

---

## Securing the API: Authentication, Authorization, and Rate Limiting

An LLM-backed API is a more attractive and more expensive target than a typical CRUD API. Every request you serve can cost real money in model tokens, and if your API can trigger an agent that takes real actions, covered in the Agents and Reliability module, an unauthenticated or unthrottled endpoint is not just a cost risk, it is an action risk.

### Authentication: proving who is calling

**Authentication** answers "who is making this request." The standard pattern for a service-to-service or app-to-backend API is an API key passed in a header, validated against a store of issued keys before the request is allowed to proceed.

```python
from fastapi import Depends, Header, HTTPException

async def verify_api_key(x_api_key: str = Header(...)) -> str:
    """
    Validates the API key from the request header against issued keys.
    Returns the tenant_id associated with a valid key, so the endpoint
    can use it for authorization and rate limiting below.
    """
    tenant_id = await api_key_store.lookup(x_api_key)
    if tenant_id is None:
        raise HTTPException(status_code=401, detail="Invalid API key")
    return tenant_id

@app.post("/chat")
async def chat(request: ChatRequest, tenant_id: str = Depends(verify_api_key)):
    # tenant_id is guaranteed valid by the time this line runs
    ...
```

> **Note:** `Depends(verify_api_key)` is FastAPI's dependency injection pattern. FastAPI runs `verify_api_key` before the endpoint body, and if it raises an exception, the endpoint body never executes at all. This is the same validate-before-execute principle covered for tool calls in the Agents and Reliability module, applied here at the API boundary instead of the tool boundary.

### Authorization and tenant isolation

**Authorization** answers a separate question: "is this specific caller allowed to do this specific thing." For a multi-tenant AI application, for example a SaaS product serving many Swiggy-style restaurant partners from one backend, authorization also has to enforce **tenant isolation**, one tenant's request must never be able to read another tenant's data, conversation history, or documents, even by accident.

```python
async def get_conversation(session_id: str, tenant_id: str = Depends(verify_api_key)):
    conversation = await db.get_conversation(session_id)
    if conversation is None:
        raise HTTPException(status_code=404, detail="Conversation not found")
    # Critical check: the conversation must belong to the calling tenant.
    # Without this, tenant A could read tenant B's data just by guessing
    # or enumerating session_id values.
    if conversation.tenant_id != tenant_id:
        raise HTTPException(status_code=403, detail="Not authorized for this conversation")
    return conversation
```

> 🔴 **Common Mistake:** Filtering by `tenant_id` in application code after fetching data, rather than as part of the database query itself. If a query fetches a record by `session_id` alone and only checks `tenant_id` afterward, a bug anywhere else in the code path that skips the check leaks cross-tenant data. The safer pattern is to include `tenant_id` directly in the database query's `WHERE` clause, so a record belonging to another tenant is never even fetched, not just filtered out afterward.

### Rate limiting

**Rate limiting** caps how many requests, or how much cost, a given caller can generate in a time window. Without it, one runaway client, whether malicious or just buggy, a frontend stuck in a retry loop, can consume your entire model provider quota or run up an unbounded bill.

```python
from fastapi import Request
import time

request_counts: dict[str, list[float]] = {}

async def rate_limit(tenant_id: str = Depends(verify_api_key), max_per_minute: int = 60):
    """
    Simple sliding-window rate limiter. Production systems typically use
    Redis for this instead of an in-process dict, so limits are enforced
    correctly across multiple API server instances, not just one.
    """
    now = time.time()
    window_start = now - 60
    recent = [t for t in request_counts.get(tenant_id, []) if t > window_start]
    if len(recent) >= max_per_minute:
        raise HTTPException(status_code=429, detail="Rate limit exceeded")
    recent.append(now)
    request_counts[tenant_id] = recent
```

> **Note:** This in-process dict works for a single server instance but breaks the moment you run more than one, each instance has its own separate count, so the real limit becomes `max_per_minute` multiplied by the number of instances. Production rate limiting is almost always backed by Redis or a similar shared store precisely so every instance enforces the same limit against the same counter.

| Concern | Question It Answers | Failure Without It |
|:---|:---|:---|
| Authentication | Who is calling? | Anyone can call the API for free |
| Authorization | Are they allowed to do this specific thing? | A caller can act outside their own scope |
| Tenant isolation | Can they see another tenant's data? | Cross-customer data leak |
| Rate limiting | How much can they call in a window? | Runaway cost or provider quota exhaustion |

---

## Containerizing AI Services with Docker

Your FastAPI service now needs to run somewhere other than your own laptop, reliably, the same way every time, on a teammate's machine, a staging server, and production. **Docker** is how you package the service, its Python dependencies, and everything it needs to run into one portable unit that behaves identically everywhere.

> This section covers Docker at the depth an AI service actually needs. For the complete general treatment of Docker, containers versus VMs, networking, and Compose, see the dedicated Docker module.

### Why AI services specifically need careful containerization

A typical web service has a handful of small dependencies. An AI service commonly depends on heavy libraries, `torch`, `transformers`, `sentence-transformers`, an embedding model's weights, sometimes gigabytes of them. Get the Dockerfile wrong and every code change forces a multi-gigabyte dependency reinstall, turning a ten-second deploy into a fifteen-minute one.

```dockerfile
# BAD - copies everything before installing dependencies
FROM python:3.11-slim
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt
# Any change to any file, even a one-line code fix, invalidates the
# cache for this RUN line, forcing torch and transformers to reinstall

# GOOD - dependencies installed before the frequently-changing source code
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# This layer is cached and reused unless requirements.txt itself changes
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> **Note:** Docker caches each instruction in a Dockerfile as a layer. If a layer's inputs have not changed, Docker reuses the cached result instead of re-running it. Putting `COPY requirements.txt .` and the `pip install` before `COPY . .` means editing your application code never invalidates the expensive dependency-install layer, only editing `requirements.txt` does.

### Multi-stage builds for smaller AI service images

An AI service's final image often only needs the installed Python packages and your application code at runtime, not the build tools, compilers, or intermediate files used to get there. A multi-stage build keeps those out of the final image entirely.

```dockerfile
# Stage 1: install dependencies, including anything needing a compiler
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# Stage 2: copy only the installed packages and app code, nothing else
FROM python:3.11-slim AS final
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The compiler toolchain and any build-only files used in Stage 1 never appear in the final image, only the installed packages copied across in `COPY --from=builder`. This is the same pattern used for a compiled Go binary in the general Docker module, applied here to a Python dependency install instead.

### A realistic AI service Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# System dependencies some AI libraries need to build against
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Never run as root in production
RUN useradd -m appuser
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> 🔴 **Common Mistake:** Baking API keys or model provider credentials directly into the Dockerfile or the image with `ENV OPENAI_API_KEY=sk-...`. Anyone who can pull or inspect the image can read them out. The fix: inject secrets at container runtime through environment variables passed by the orchestrator, covered in the Kubernetes section below, or a secrets manager, never bake them into the image itself.

---

## Deploying AI Services on Kubernetes

A single container running on a single machine works until traffic grows past what one machine can serve, or until that one machine has a problem and takes your entire service down with it. **Kubernetes** runs many copies of your container across many machines, restarts them automatically when they fail, and scales the number of copies up or down as demand changes.

> This section covers the Kubernetes concepts an AI engineer actually touches day to day. For the complete treatment of Kubernetes architecture, StatefulSets, Ingress, RBAC, and Helm, see the dedicated Kubernetes module.

### Why an AI service specifically benefits from Kubernetes

LLM traffic is often bursty rather than steady, quiet for hours, then a spike when a marketing email goes out or a feature launches. A fixed number of servers either sits idle most of the time or falls over during the spike. Kubernetes lets you declare "run between 2 and 10 copies of this service, add more when CPU or request volume rises" and it handles the mechanics, instead of you manually starting and stopping servers.

The three Kubernetes building blocks that matter most for a service like this are a **Pod**, the smallest running unit, wrapping your container, a **Deployment**, which keeps a specified number of Pods running and replaces any that crash, and a **Service**, which gives that shifting set of Pods one stable network address other things can reliably call.

    Deployment (I want 3 replicas of my-service, always)
            |
      +-----+-----+-----+
      |     |     |     |
    Pod 1  Pod 2  Pod 3     <- your containerized FastAPI service
      |     |     |
      +-----+-----+
            |
        Service        <- one stable address, load balances across the 3 Pods

### A minimal Deployment for the FastAPI service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rag-chatbot-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: rag-chatbot-api
  template:
    metadata:
      labels:
        app: rag-chatbot-api
    spec:
      containers:
      - name: rag-chatbot-api
        image: myregistry/rag-chatbot-api:v1.2.0
        ports:
        - containerPort: 8000
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: llm-provider-secret
              key: api-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 15
          periodSeconds: 10
```

> **Note:** `secretKeyRef` injects the API key from a Kubernetes Secret as an environment variable at runtime, this is the correct way to get the credential into the container without ever baking it into the image, following directly from the Docker security warning above. `readinessProbe` and `livenessProbe` follow the same pattern as any other service, if the health endpoint fails, the readiness probe pulls this Pod out of the Service's rotation without killing it, while the liveness probe restarts a Pod that has genuinely frozen.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rag-chatbot-api
spec:
  selector:
    app: rag-chatbot-api
  ports:
  - port: 80
    targetPort: 8000
  type: ClusterIP
```

### Resource requests for AI workloads specifically

The `resources.requests` and `resources.limits` fields matter more for AI services than for a typical lightweight API, because loading an embedding model or holding a large in-memory cache can use meaningfully more memory than a simple CRUD service, and an underestimated memory limit gets your container killed with an `OOMKilled` error the moment it tries to load a model into memory. Size these based on what your service actually uses under real load, checked with `kubectl top pods` after deploying, not guessed.

If your workload needs a GPU, for example a self-hosted model rather than a call to a managed provider, that is requested explicitly:

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

Kubernetes then only schedules this Pod on a node that actually has a GPU available, the same node-matching mechanism covered in the Kubernetes module's section on taints, tolerations, and node affinity, applied here specifically to GPU nodes.

### Autoscaling under bursty AI traffic

A **Horizontal Pod Autoscaler** watches a metric, commonly CPU, and adjusts the replica count within a defined range automatically.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: rag-chatbot-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: rag-chatbot-api
  minReplicas: 2
  maxReplicas: 15
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

For an AI service specifically, keep in mind that CPU usage often does not reflect the real bottleneck, most of a request's time is spent waiting on the model provider's response over the network, not doing CPU work locally. A custom metric based on request queue depth or in-flight request count is often a more accurate scaling signal for LLM-backed services than CPU alone, this is a known limitation worth flagging rather than a solved problem this module prescribes an exact answer for.

> 📌 **Engineering Decision:** Start with CPU-based autoscaling because it is built in and simple, but if scaling reacts too slowly or too late during real traffic spikes, that is the signal to move to a custom metric tied to actual request concurrency or queue depth, not a reason to assume autoscaling itself is broken.

---

## Managed AI Infrastructure vs Self-Hosting

Every AI service needs to decide how it actually calls a model, through a managed provider's API, or by running the model yourself on your own infrastructure. This decision shapes almost everything else in this module, so it is worth making deliberately rather than by default.

### The general architecture pattern

Regardless of which path you choose, production AI systems tend to converge on the same general shape: a request passes through an **AI gateway**, a layer that handles routing, authentication, and rate limiting in one place, before reaching the model provider, with observability and cost tracking wrapped around every hop.

    Your application
            |
            v
      AI Gateway  (routing, auth, rate limiting, sometimes caching)
            |
            v
      Model Provider  (managed API, or your own self-hosted deployment)
            |
            v
      Observability + Evaluation  (traces, cost, quality scores, all correlated)
            |
            v
      Storage  (conversation history, logs, cached responses)

An AI gateway is worth introducing as a concept even if your first version is just your FastAPI service doing this work directly, as traffic and the number of model providers you use grows, a dedicated gateway layer, whether self-built or a tool built for this purpose, becomes the place where auth, rate limiting, and routing logic live once instead of being duplicated across every service that calls a model.

### Managed API vs self-hosting, the real tradeoff

A **managed model API** means calling a provider's hosted endpoint, you send a request, they run the model on their infrastructure, you pay per token. **Self-hosting** means running the model's weights on GPU infrastructure you provision and manage yourself, whether that is your own hardware or a GPU instance rented from a cloud provider.

| Factor | Managed API | Self-Hosting |
|:---|:---|:---|
| Setup effort | Minutes | Days to weeks |
| Cost at low volume | Cheaper | GPU cost is fixed regardless of usage |
| Cost at very high volume | Can exceed self-hosting | Can be cheaper once utilization is high |
| Data residency | Data leaves your infrastructure | Full control, stays in your environment |
| Latency control | Provider-dependent | You control the full stack |
| Ops burden | Near zero | Real, ongoing GPU ops work |
| Model choice | Whatever the provider offers | Any open-weight model you can run |

> 📌 **Engineering Decision:** Default to a managed model API for almost everything, the setup cost and ongoing operational burden of self-hosting is real and easy to underestimate. Move to self-hosting only once you have a concrete, calculated reason, data residency requirements that a managed provider cannot satisfy, or API cost at your actual measured traffic volume that has genuinely exceeded what the equivalent GPU capacity would cost, not a vague sense that self-hosting would be cheaper.

### One path in depth: deploying behind a managed cloud AI service

Rather than teaching a long checklist of every cloud provider's AI product, it is more useful to understand one path in real depth, since the underlying pattern transfers across providers. Take a managed API gateway pattern common across AWS, GCP, and Azure: your containerized FastAPI service, running on Kubernetes as covered above, calls out to a managed model endpoint over HTTPS, authenticated with a cloud-native credential rather than a static API key baked into config.

```python
import boto3

# Illustrative pattern - check current provider documentation for exact
# SDK method names and request shapes, this changes across SDK versions
bedrock_client = boto3.client("bedrock-runtime", region_name="ap-south-1")

async def call_managed_model(prompt: str) -> str:
    response = bedrock_client.invoke_model(
        modelId="anthropic.claude-3-sonnet",
        body=json.dumps({"prompt": prompt, "max_tokens": 512})
    )
    return json.loads(response["body"].read())["completion"]
```

> **Note:** This example uses AWS's `boto3` SDK as one illustrative path, the point is the pattern, not this specific SDK. GCP's Vertex AI and Azure's AI services follow the same overall shape, cloud-native authentication instead of a raw API key, requests routed through the cloud provider's own networking, and usage billed and attributed through the cloud provider's cost tools rather than a separate invoice. Check current documentation for exact method names at build time, this is exactly the kind of provider-specific detail that changes fastest.

---

## Observability: Traces, Spans, and Cost Attribution

Once your service is live, the question stops being "does it work" and becomes "what is it actually doing, for whom, and at what cost, right now." **Observability** is how you answer that without having to guess or reproduce a problem after the fact.

### Why LLM observability needs more than application logs

A typical web service's logs mostly need to capture requests and errors. An LLM-backed service's requests pass through several distinct stages, gateway, retrieval, tool calls, the model call itself, each with its own latency, cost, and possible failure point, and a single slow or expensive request could have gone wrong at any one of them. A trace for an LLM request follows the request through every one of these stages: input received, prompt constructed, retrieval triggered, chunks fetched, model called, response parsed, and returned, so you can see exactly where time and money were spent, not just that the overall request was slow.

### Traces and spans

A **trace** represents one complete request's journey through your system. A **span** represents one step within that journey, one specific unit of work, retrieval, a tool call, the model call itself, with its own start time, duration, and outcome. A trace is made up of many spans, nested or sequential, showing the full path a request took.

    Trace: user asks "what's my refund status"
            |
      Span: retrieval (120ms) - fetched 5 chunks from vector DB
            |
      Span: rerank (40ms) - reordered chunks by relevance
            |
      Span: model call (1400ms) - generated final answer
            |
      Span: response returned (total: 1560ms)

Every request, from prompt to response, needs data captured for the gateway, model, retrieval, and any tools involved, using a shared schema for attributes like latency, model name, tool name, tokens, and cost, so traces stay comparable across providers and across different parts of your system.

```python
import time
import uuid

def log_span(trace_id: str, span_name: str, start_time: float,
             metadata: dict) -> None:
    """
    Emits one structured span. trace_id ties every span from the same
    request together, so a slow request can be reconstructed end to end
    from the gateway hop down through retrieval and the model call.
    """
    logger.info({
        "trace_id": trace_id,
        "span_id": str(uuid.uuid4()),
        "span_name": span_name,
        "duration_ms": round((time.time() - start_time) * 1000, 2),
        **metadata
    })

async def handle_chat_request(request: ChatRequest):
    trace_id = str(uuid.uuid4())

    retrieval_start = time.time()
    chunks = await retrieve_chunks(request.message)
    log_span(trace_id, "retrieval", retrieval_start, {"chunks_returned": len(chunks)})

    model_start = time.time()
    reply = await call_llm(request.message, chunks)
    log_span(trace_id, "model_call", model_start, {
        "model": "claude-sonnet",
        "tokens_used": reply.tokens,
        "cost_estimate": reply.tokens * TOKEN_COST
    })

    return reply
```

> **Note:** This is a simplified illustration of the pattern. Production systems typically use OpenTelemetry, an open standard for exactly this kind of tracing, along with its GenAI-specific semantic conventions for naming LLM-related span attributes consistently, rather than hand-rolling the logging shown here. The concept, one `trace_id` propagated across every hop a request makes, is what matters, the exact library is an implementation detail that is likely to keep evolving.

### Correlating cost and evaluation scores with traces

The real payoff of tracing is correlation. Once every span carries a `trace_id`, you can answer questions a plain log file cannot: which specific requests are driving this week's cost spike, does a particular prompt version correlate with lower evaluation scores, is one specific retrieval pattern consistently slow. As covered in the Evaluation and Testing module, attaching evaluation scores to the same trace that recorded the request's cost and latency is what lets you see quality and cost as one connected picture instead of two separate dashboards that never talk to each other.

| Signal | What It Tells You |
|:---|:---|
| Trace | The full path one request took, hop by hop |
| Span | Timing and outcome of one specific step |
| Cost attribution | Which user, tenant, or feature is driving spend |
| Eval score on a trace | Whether this specific request's output was actually good |

> 🔴 **Common Mistake:** Logging cost and latency in one system and evaluation scores in a completely separate one, with no shared identifier connecting them. This makes it impossible to answer "are our most expensive requests also our best ones, or are we paying a premium for mediocre output." The fix: attach the same `trace_id` to both the cost/latency log and the evaluation score for that request, so they can always be joined back together.

---

## Cost Optimization: Caching and Attribution

An LLM-backed service's per-request cost is not fixed the way a typical API's is, every token generated has a real, metered cost, and that cost compounds quickly at real traffic volume. Caching is the highest-leverage, lowest-risk lever available for controlling it.

### Prompt caching vs semantic caching, and why they are not the same thing

**Prompt caching** reuses the computed internal representation of a repeated prompt prefix, most commonly a stable system prompt or a large block of RAG context that does not change between requests, so the model does not have to reprocess that same prefix from scratch every time. It only works when the leading portion of the prompt is byte-for-byte identical across requests.

**Semantic caching** is different, it matches an incoming request against previously cached responses using vector similarity rather than exact text matching, so two differently worded questions that mean the same thing can both hit the same cached answer. This is the same embedding and similarity-search idea covered in the Embeddings and Vector Databases module, applied here to caching entire responses rather than retrieving document chunks.

```
Prompt caching (exact prefix match):
  Request 1: [4000-token system prompt] + "What's the refund policy?"
  Request 2: [same 4000-token system prompt] + "How do I cancel an order?"
  -> the shared 4000-token prefix is cached, only the new part is processed

Semantic caching (meaning match, not exact text):
  Cached: "What's your refund policy?" -> [cached answer]
  New request: "How do refunds work?"
  -> different wording, same underlying question
  -> embed new request, compare against cached question embeddings
  -> similarity above threshold -> return the cached answer, no model call at all
```

These are not competing choices, they solve different parts of the problem and stack together. Prompt caching reduces the cost of every model call by cutting the cost of the repeated prefix, semantic caching eliminates some model calls entirely by serving a cached answer for a semantically similar question. Most production systems in 2026 layer both on top of a simple exact-match cache as a first, cheapest check.

### Setting the similarity threshold correctly

Semantic caching lives or dies on the similarity threshold, the minimum score at which two requests are considered "close enough" to share a cached answer. Set it too loose and the cache starts returning wrong answers for edge cases that only look similar on the surface. Set it too strict and the cache rarely hits at all, giving you none of the cost benefit.

```python
async def get_cached_response(query: str, similarity_threshold: float = 0.93):
    """
    similarity_threshold of 0.93 on cosine similarity is a reasonable
    starting point for well-tuned embeddings, tuned down slightly if hit
    rate is too low, tuned up if wrong-answer complaints start appearing.
    This number is not universal, it depends on the embedding model in use.
    """
    query_embedding = embedder.encode(query)
    best_match = await vector_cache.search(query_embedding, top_k=1)

    if best_match and best_match.similarity >= similarity_threshold:
        return best_match.cached_response, True   # cache hit, no model call
    return None, False   # cache miss, proceed to a real model call
```

> 📌 **Remember:** A cosine similarity threshold in the 0.92 to 0.95 range on well-tuned embeddings is a reasonable starting point for most enterprise workloads, but this is a tuning parameter to monitor, not a constant to set once and forget. Track hit rate and, separately, spot-check a sample of cache hits for correctness, a hit rate that looks great but is quietly returning wrong answers on edge cases is worse than no cache at all.

### Cost attribution

Caching reduces total spend, but you also need to know where spend is going in the first place. **Cost attribution** means tagging every model call with enough metadata, tenant, feature, user tier, to break the total bill down by who or what is actually driving it, rather than seeing one opaque monthly total.

```python
def log_cost(trace_id: str, tenant_id: str, feature: str,
             tokens_used: int, model: str) -> None:
    cost_estimate = tokens_used * MODEL_TOKEN_COSTS[model]
    logger.info({
        "trace_id": trace_id,
        "tenant_id": tenant_id,
        "feature": feature,          # e.g. "refund_chatbot", "order_summary"
        "model": model,
        "tokens_used": tokens_used,
        "cost_estimate": cost_estimate,
    })
```

Without this, a finance team asking "why did the AI bill double this month" gets answered with a shrug instead of "tenant X's usage of the order-summary feature tripled after their onboarding push." The metadata costs nothing to add at request time and is nearly impossible to reconstruct after the fact if you did not capture it.

| Technique | What It Reduces | Typical Impact |
|:---|:---|:---|
| Prompt caching | Cost of repeated prompt prefixes | Meaningful reduction on stable-prefix workloads |
| Semantic caching | Number of model calls made at all | Material reduction on high-overlap traffic like FAQs and support |
| Cost attribution | Visibility, not cost directly | Turns "the bill is high" into an actionable, specific answer |

> 🔴 **Common Mistake:** Implementing semantic caching and declaring victory without ever monitoring the hit rate over time. A hit rate that quietly drops, often because prompt structure changed and broke the stable prefix a cache was relying on, signals a structural problem worth investigating immediately, not normal fluctuation to ignore.

---

## Hands-On Lab: Deploying a Production AI Service

> **Note:** These commands assume Docker and a local Kubernetes cluster (Minikube or Kind) are already installed, covered in the dedicated Docker and Kubernetes modules if you need to set those up first. You will also need an LLM provider API key.

```bash
mkdir llmops-lab && cd llmops-lab

## Core dependencies for the FastAPI service
pip install fastapi uvicorn pydantic httpx

## For the caching lab step
pip install sentence-transformers redis
```

### Guided practice

1. Build the FastAPI service from the serving section of this module, with the `ChatRequest` and `ChatResponse` Pydantic models, an async endpoint that calls a mock or real LLM provider, and an explicit timeout on that call following the pattern shown earlier.

2. Add API key authentication, tenant-scoped authorization, and a rate limiter to the service, following the security section of this module. Test that a request with a missing or invalid key is rejected before it reaches the model call, and that a tenant cannot fetch another tenant's conversation history.

3. Containerize the service with a Dockerfile that installs dependencies before copying source code, following the layer-ordering pattern shown earlier, and confirm with `docker build` that editing only your application code does not re-trigger a full dependency reinstall on a second build.

### Troubleshooting scenario

4. You are given a Deployment YAML where every Pod is being killed with `OOMKilled` shortly after startup. Using the resource requests and limits section of this module, diagnose whether the `limits.memory` value is too low for what the service actually needs, check real usage with `kubectl top pods`, and correct the YAML.

### Capstone lab

5. Deploy your containerized service to a local Kubernetes cluster using the Deployment and Service YAML patterns shown in this module, with resource requests and limits set based on observed usage, and readiness and liveness probes pointing at a `/health` endpoint you add to the service.

6. Add a Horizontal Pod Autoscaler targeting CPU utilization, then generate synthetic load against the service and confirm in `kubectl get hpa` that replica count increases as load rises and settles back down afterward.

7. Add trace-and-span logging following the `log_span` pattern from the observability section, with a single `trace_id` propagated across a retrieval step and a model-call step, and confirm a single log query can reconstruct the full path and total cost of one specific request.

8. Implement a simple semantic cache using `sentence-transformers` for embeddings and Redis for storage, following the pattern in the cost optimization section. Test it with several differently worded but semantically identical questions and confirm the second and later ones hit the cache instead of calling the model, then deliberately set the similarity threshold too low and observe a wrong cache hit, to see firsthand why threshold tuning matters.

Success looks like: your service rejects unauthenticated and cross-tenant requests, survives a Pod crash without dropping traffic thanks to the Deployment's replica count, scales under load and back down afterward, and your trace logs let you answer "what did this specific request cost and where did the time go" without re-running it.

---

## Quick Reference

### Request flow decision table

| Stage | What Runs Here | Covered In |
|:---|:---|:---|
| API layer | Auth, authorization, rate limiting | Securing the API section |
| Cache check | Prompt cache, then semantic cache | Cost Optimization section |
| Model call | Managed API or self-hosted, with timeout | Serving and Streaming sections |
| Container | Docker image, layered for fast rebuilds | Containerizing section |
| Orchestration | Kubernetes Deployment, Service, HPA | Kubernetes section |
| Observability | Trace and span logging, cost attribution | Observability section |

### Managed vs self-hosted quick decision

| Signal | Choose |
|:---|:---|
| Getting started, uncertain volume | Managed API |
| Data residency requirement a provider cannot meet | Self-hosting |
| Measured API cost at real traffic exceeds equivalent GPU cost | Self-hosting |
| Team has no dedicated GPU ops capacity | Managed API |

### Common mistakes and how to avoid them

Calling a synchronous, blocking library inside an `async def` FastAPI endpoint freezes the entire event loop for every other concurrent request on that worker, not just the one making the call, the fix is to use async-native libraries like `httpx` for anything inside an async endpoint, or explicitly offload blocking calls to a thread pool.

Filtering by tenant ID in application code after fetching a record, rather than as part of the database query itself, risks a cross-tenant data leak the moment any code path skips the check, the fix is to include the tenant identifier directly in the query's `WHERE` clause so another tenant's record is never fetched in the first place.

Copying source code into a Docker image before installing dependencies invalidates the dependency-install cache layer on every single code change, turning fast rebuilds into slow multi-gigabyte reinstalls, the fix is to copy only the dependency manifest first, install, then copy source code last.

Setting a Kubernetes memory limit without checking real usage under load leads to Pods being killed with `OOMKilled` the moment they try to load a model or handle real traffic, the fix is to size limits based on observed usage from `kubectl top pods`, not a guess.

Implementing semantic caching without ever monitoring its hit rate or spot-checking correctness on edge cases lets a silently broken cache, one returning wrong answers or one whose hit rate has collapsed due to a prompt structure change, go unnoticed indefinitely, the fix is to track hit rate explicitly and periodically sample cache hits for correctness.

Logging cost, latency, and evaluation scores in separate systems with no shared trace identifier makes it impossible to see quality and cost as one connected picture, the fix is to attach the same `trace_id` to every signal captured for a given request.

---

## Image Prompts

[image-1] The production AI system request flow: [Style: Clean flat diagram on white background] -> [Title: "Request Flow Through a Production AI Service"] -> [Content: a vertical flow with five stacked boxes connected by downward arrows - "Client Request" in K8s Blue #326CE5 at top, then "API Layer: Auth + Rate Limit" in Orange #F97316, then a diamond-shaped "Cache Check" box in Green #10B981 with two branches labeled "Hit" (short-circuit arrow back to a "Return Response" box on the right) and "Miss" (continues down), then "Model Call: Managed or Self-Hosted" in K8s Blue #326CE5, then "Observability: Traces + Cost" in Red #EF4444 wrapping around the whole flow as a dashed outer boundary] -> [Exact Labels: "Client Request", "API Layer", "Cache Check", "Hit", "Miss", "Model Call", "Return Response", "Observability"] -> [Spec: White background, flat design, no gradients, no shadows, 1600x900px]

