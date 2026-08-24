---
title: "RAG + Vector Databases for Ops Knowledge"
slug: "rag-vector-databases-ops-knowledge"
tags: "RAG,VECTOR-DATABASE,EMBEDDINGS,CHROMADB,PGVECTOR,LANGCHAIN,AIOPS,RETRIEVAL,LLM"
description: "Give your agent a memory built from your own runbooks and ops docs - so it stops guessing and starts answering from what your team actually knows."
primaryKeyword: "RAG, vector database"
---

## The Problem: Your AI Agent Is Flying Blind

### What the agent actually knows

When you use a large language model like GPT or Claude, it knows a lot of things — general programming, Linux commands, networking concepts, and much more. But here is the catch: everything it knows comes from its training data, which has a cutoff date. After that date, it knows nothing new.

More importantly, it has absolutely no idea about anything specific to your company or your infrastructure.

Your agent does not know:

* What your Kubernetes cluster looks like
* How your team handles a database failover
* What the runbook says for a high CPU alert on your payment service
* What went wrong in last month's production incident
* Which services talk to which other services in your architecture

If you ask your agent "what should I do when the payment service throws a 502?" it will give you a generic answer based on general knowledge. It might even make something up that sounds correct but is completely wrong for your setup. This is called a **hallucination** — the model confidently generates a wrong answer because it has no actual information to work from.

### What this costs you during an incident

Imagine it is 2 AM. An alert fires. Your on-call engineer asks the AI assistant for help. The assistant gives advice based on general best practices — but your system works differently. The engineer follows the wrong steps. Ten minutes wasted. The incident gets worse.

This is not a hypothetical. It happens because the AI had no access to your actual runbooks or your system's context.

### The fix in plain English

What if the agent could search your documents first, find the relevant section, and then answer using that real information instead of guessing?

That is exactly what RAG does.

---

## What RAG Means and Why It Exists

### Breaking down the name

RAG stands for **Retrieval-Augmented Generation**.

Three words, three jobs:

* **Retrieval** — find the right documents from your knowledge base
* **Augmented** — add those documents to the question before asking the AI
* **Generation** — the AI generates an answer using both your question and the retrieved documents

So instead of the AI answering purely from memory, it first searches your knowledge base, picks up the most relevant pieces, and uses those as context to write the answer. The answer is now grounded in your actual documentation.

### A simple example

Without RAG:

```
You ask: "What do I do when the auth service returns 503?"

AI answers: "A 503 means the service is unavailable. You should
check if the service is running, look at recent deployments,
and check resource limits..." (generic advice, might be wrong)
```

With RAG:

```
You ask: "What do I do when the auth service returns 503?"

System first searches your runbooks → finds your auth-service-503.md

AI answers: "According to your runbook, a 503 on the auth service
usually means the Redis connection pool is exhausted. First run
`kubectl get pods -n auth` to check pod health, then check Redis
memory with the dashboard at monitor.internal/redis..." (your actual runbook)
```

Same question. Completely different answer quality.

### RAG vs fine-tuning — why not just train the model on your docs?

This is a common question. Why not just teach the model your runbooks directly by fine-tuning it?

Fine-tuning means retraining the model with new data so it learns that information permanently. The problem with using fine-tuning for ops documentation is:

* Your runbooks change constantly — every time they do, you have to retrain
* Retraining is expensive, slow, and requires ML expertise
* Fine-tuned knowledge can get mixed up with general knowledge and cause strange outputs
* You cannot easily remove something the model has learned

RAG treats your knowledge base as a separate, searchable database. Update a runbook? The change is immediately available at next query — no retraining. Add a new service? Index its documentation. Remove an old one? Delete it from the index. Clean, simple, fast.

### RAG vs putting everything into the prompt

Another approach people try: just copy all your documentation into the prompt every time.

This breaks for a few reasons:

* LLMs have a context window limit — there is only so much text they can process at once
* More text in the prompt means more tokens, which means more cost per query
* When you stuff too much into the prompt, the model's attention gets diluted and quality drops
* Not all your documentation is relevant to every question — you only need the right pieces

RAG solves this by only retrieving what is relevant to the current question. Instead of giving the model your entire 500-page ops wiki, you give it the three most relevant paragraphs.

### The flow at a glance

```
Your Question
     ↓
[ Find relevant documents from your knowledge base ]
     ↓
[ Add those documents to your question as context ]
     ↓
[ LLM generates answer using question + context ]
     ↓
Grounded Answer (based on your actual docs)
```

---

## What is a Vector and Why Do We Need One

### The fundamental problem

Computers work with numbers. Text is not numbers. So before a computer can search for meaning in text — not just keywords, but actual meaning — it needs a way to convert text into numbers.

Not just any numbers though. The numbers need to carry the meaning of the text, so that two pieces of text with similar meaning produce similar numbers.

This is what an **embedding** is: a list of numbers that represents the meaning of a piece of text.

### What an embedding looks like

When you send a sentence to an embedding model, you get back a long list of decimal numbers. For example:

```
Text: "the server is not responding"

Embedding: [0.023, -0.841, 0.192, 0.007, -0.334, 0.651, ...]
                               ... 1536 numbers total ...
```

That list of 1536 numbers is the mathematical representation of your sentence's meaning.

### Why similar text produces similar numbers

Here is the key insight: the embedding model was trained on massive amounts of text. During training, it learned that certain words and concepts appear together in similar contexts. That learning gets encoded into how it maps text to numbers.

So when you embed "server is not responding" and "host is unreachable", the resulting number lists will be very close to each other because those two phrases mean similar things in similar contexts.

And when you embed "the recipe calls for two cups of flour", that number list will be very far from both of those, because it has nothing to do with servers.

### Measuring closeness with a number

The closeness between two embeddings is measured using **cosine similarity** — a single number between -1 and 1 that tells you how similar two vectors are.

You do not need to know the formula. Just understand the scale:

| Score | Meaning |
|-------|---------|
| 1.0 | Identical meaning |
| 0.9+ | Very similar |
| 0.7–0.9 | Related |
| 0.5–0.7 | Loosely related |
| Below 0.5 | Probably unrelated |

So when someone asks "why is my service slow?", the system can compute the embedding of that question, then find all document chunks whose embeddings score above 0.8 cosine similarity. Those are your most relevant results.

### Why keyword search is not enough for ops

Traditional keyword search looks for exact word matches. It is fast but brittle.

Consider these two sentences:

* "restart the application container"
* "bounce the app pod"

A keyword search would say these have nothing in common — no shared words. But any DevOps engineer knows they mean the same thing.

Vector search understands they mean the same thing because their embeddings are close together. This is why embeddings are essential for ops knowledge retrieval — your runbooks and your queries will often use different words to describe the same thing.

---

## What is an Embedding Model

### The machine that creates embeddings

An embedding model is a neural network trained specifically to convert text into vectors. You send it text, it sends back a vector. That is its entire job.

```python
# Example: using OpenAI's embedding model
from openai import OpenAI

client = OpenAI()

response = client.embeddings.create(
    model="text-embedding-3-small",
    input="restart the Nginx service after config change"
)

vector = response.data[0].embedding
print(len(vector))   # 1536
print(vector[:5])    # [0.023, -0.841, 0.192, 0.007, -0.334]
```

### The important rule: same model for everything

When you index your documents, you embed them with a specific model. When a user asks a question, you embed the question with that same model.

If you use different models, the numbers live in different spaces and cannot be compared. It is like measuring one thing in metres and another in feet and trying to say which is bigger — the comparison breaks.

Always use the same embedding model for both indexing and querying.

### OpenAI embeddings vs free local models

You have two main choices:

**OpenAI `text-embedding-3-small`**

* Hosted API, no setup required
* Costs money per token (very cheap — roughly ₹0.001 per 1000 tokens)
* 1536 dimensions, very good quality
* Best choice for production

**Sentence Transformers (local, free)**

* Runs on your own machine, no API calls, no cost
* Model: `all-MiniLM-L6-v2` — fast, 384 dimensions, good quality
* Best choice for: learning, prototyping, air-gapped environments, cost-sensitive setups

```python
# Free local embedding model
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

vector = model.encode("high CPU alert on payment service")
print(len(vector))   # 384
```

For this module's project, we will use the free local model so you can run everything without an API key.

---

## What is a Vector Database

### Why a regular database cannot do this

In a normal SQL database, you search by exact match or range:

```sql
SELECT * FROM alerts WHERE service = 'payment';
SELECT * FROM logs WHERE timestamp > '2024-01-01';
```

These work great for structured data. But you cannot write a SQL query that says "find me the rows whose meaning is closest to this question." SQL does not understand meaning.

A **vector database** is a database built specifically to store vectors and answer the question: "which stored vectors are most similar to this query vector?"

It does this efficiently — returning results in milliseconds even when you have millions of vectors stored.

### How it finds similar vectors fast

The naive approach would be: compare the query vector against every stored vector, calculate the similarity score, return the top results. This works fine for a thousand vectors. For a million vectors, it is too slow.

Vector databases use an algorithm called **HNSW (Hierarchical Navigable Small World)** to make this fast. You do not need to understand how it works in detail — just know that it builds a smart graph structure over your vectors so searches skip most of the comparisons.

Think of it like this: instead of checking every house on every street to find your friend's house, you use a map that says "start in this neighbourhood, then this block, then this house." Much faster.

This is called **Approximate Nearest Neighbor (ANN)** search — it finds vectors that are very close to the best match, trading a tiny amount of accuracy for a huge gain in speed.

### What metadata filtering adds

Every chunk you store in a vector database can have **metadata** attached — extra fields that describe the chunk.

```python
# Storing a chunk with metadata
collection.add(
    documents=["Restart the auth service pods in the auth namespace"],
    metadatas=[{
        "source": "auth-service-runbook.md",
        "service": "auth",
        "type": "runbook",
        "severity": "high",
        "last_updated": "2024-11-01"
    }],
    ids=["chunk-001"]
)
```

You can then filter searches by metadata:

```python
# Only search runbooks for the auth service
results = collection.query(
    query_texts=["service keeps crashing"],
    where={"service": "auth", "type": "runbook"},
    n_results=5
)
```

This is extremely useful in ops. When an auth service alert fires, you only want to retrieve auth service documentation — not payment service runbooks.

### Vector database vs vector index

You might come across the term **FAISS** (from Facebook) — this is a **vector index**, not a database.

| | Vector Index (FAISS) | Vector Database (ChromaDB, Qdrant) |
|---|---|---|
| Stores vectors | Yes | Yes |
| Stores original text | No — you manage this | Yes — built in |
| Metadata filtering | No | Yes |
| Persistent storage | You manage this | Built in |
| Production ready | Needs a lot of extra work | Yes |

For ops use cases, use a vector database. It handles everything in one place.

---

## The Full RAG Pipeline Connected

Now that you understand each piece, here is how they all connect into one complete system.

### The two phases

RAG has two phases that happen at different times:

**Phase 1: Indexing (done once, or whenever docs change)**

This is where you process your documents and store them.

**Phase 2: Querying (done every time a user asks a question)**

This is where you answer questions using the indexed documents.

### Phase 1: Indexing your ops knowledge

This happens once — or whenever your documents change.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
         INDEXING PHASE
   (runs offline, once or on update)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Runbooks / Postmortems / Playbooks / Arch Docs
               ↓
        [ 1. Chunking ]
  Split each doc into small pieces
  (300-500 words, with overlap)
               ↓
       [ 2. Embedding ]
  Convert each chunk to a vector
  using the embedding model
               ↓
    [ 3. Store in Vector DB ]
  Save vector + original text + metadata
  (source file, service name, doc type)
               ↓
   Knowledge Base is ready to search
```

After this phase runs, your entire ops knowledge base is stored and searchable in milliseconds.

### Phase 2: Answering a question

This happens every time a user asks something.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
          QUERYING PHASE
   (runs live, every user question)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

User: "payment service 502, what do I check?"
               ↓
  [ 4. Query Rewriting ] (optional)
  Rewrite vague question into clearer
  search-friendly version
               ↓
   [ 5. Embed the Question ]
  Same embedding model as indexing
               ↓
     [ 6. Vector Search ]
  Find top-K chunks closest in meaning
               ↓
    [ 7. Reranking ] (optional)
  Reorder results by a more precise model
               ↓
     [ 8. Build the Prompt ]
  Question + retrieved chunks as context
               ↓
          [ 9. LLM ]
  Generates answer using your real docs
               ↓
   Answer + Citations (source filenames)
```

### What this looks like for an ops team

Suppose you have these documents indexed:

* `payment-service-runbook.md`
* `database-failover-procedure.md`
* `incident-2024-11-black-friday.md`
* `kubernetes-troubleshooting.md`
* `alert-definitions.md`

When someone asks "why is payment checkout slow during high traffic?", the system retrieves the most relevant sections from those documents and gives an answer that references your actual procedures — not generic internet advice.

---

## Chunking: The Step That Determines Everything

### What chunking is

Your runbooks and docs are too long to store as single entries. If you stored an entire 10-page runbook as one vector, the embedding would represent the average meaning of all 10 pages — too vague to match specific questions.

**Chunking** means splitting each document into smaller, meaningful pieces before embedding. Each chunk becomes its own searchable entry in the database.

### Why chunk size matters

**Too large (1000+ words per chunk):**

* The embedding captures the average meaning of a big section
* When retrieved, the chunk gives the LLM too much irrelevant text
* Harder to rank accurately — a 1000-word chunk might be 90% irrelevant

**Too small (50 words per chunk):**

* Each chunk loses context — a sentence without surrounding sentences is often meaningless
* You need many more chunks to cover the same document
* Individual sentences often do not have enough meaning to match well

**Good range: 200–500 words with 50-word overlap**

This is where most ops use cases land. A few paragraphs is usually enough to cover one procedure or one concept.

### What overlap means and why you need it

When you split a document, important information sometimes sits at the boundary between two chunks. Overlap means each chunk shares some text with the chunk before it.

```
Document text (simplified):
"...Step 3: Check Redis memory usage.
 If memory is above 80%, flush the cache.
 Step 4: Restart the auth service pods..."

Without overlap:
Chunk A: "...Step 3: Check Redis memory usage."
Chunk B: "If memory is above 80%, flush the cache. Step 4: Restart..."

With overlap:
Chunk A: "...Step 3: Check Redis memory usage. If memory is above 80%..."
Chunk B: "...If memory is above 80%, flush the cache. Step 4: Restart..."
```

With overlap, a question about Redis memory will retrieve a chunk that also mentions the flush step — the full context is preserved.

A 10–15% overlap is standard. For a 400-word chunk, that means repeating about 50 words.

### What to chunk for ops

Different document types need different thinking:

**Runbooks** — Chunk by procedure step or section. Each chunk should cover one complete action or decision point. Never split a "if this then do that" across two chunks.

**Postmortems** — Chunk by section: timeline, root cause, contributing factors, action items. Each section stands alone.

**Alert playbooks** — Each alert and its response procedure should be its own chunk, or a small group of related chunks.

**Architecture docs** — Chunk by service or component. One chunk per service description.

**Log patterns** — Short entries, can be grouped by service and severity.

### The simple rule

Ask yourself: "If someone found only this chunk, does it contain a complete, useful piece of information?" If yes, it is a good chunk.

---

## Choosing a Vector Database for Ops

### Four options worth knowing

**pgvector — vector search inside PostgreSQL**

If your team already runs PostgreSQL, this is the lowest friction option. pgvector is an extension that adds a `vector` data type and similarity search to your existing database.

No new infrastructure. No new database to operate. Your ops team already knows how to manage Postgres.

```sql
-- After installing the extension
CREATE EXTENSION vector;

-- Add a vector column to any table
CREATE TABLE runbook_chunks (
    id SERIAL PRIMARY KEY,
    content TEXT,
    service TEXT,
    embedding vector(1536)
);

-- Find similar chunks
SELECT content, service
FROM runbook_chunks
ORDER BY embedding <=> '[0.023, -0.841, ...]'  -- cosine distance
LIMIT 5;
```

Best for: teams already on Postgres, wanting minimal new infrastructure, compliance environments where data must stay in existing systems.

---

**ChromaDB — simple, local, zero setup**

ChromaDB runs in memory or on disk, requires zero configuration, and works with three lines of Python. It handles embedding, storage, and querying in one package.

```python
import chromadb

client = chromadb.PersistentClient(path="./ops-knowledge")
collection = client.get_or_create_collection("runbooks")

# Add documents
collection.add(
    documents=["Restart auth pods with: kubectl rollout restart..."],
    metadatas=[{"service": "auth", "type": "runbook"}],
    ids=["chunk-001"]
)

# Search
results = collection.query(
    query_texts=["auth service keeps crashing"],
    n_results=3
)
```

Best for: learning, prototyping, small teams, internal tools where simplicity matters more than scale.

---

**Qdrant — open source, production-grade**

Qdrant is a dedicated vector database written in Rust — fast, reliable, and excellent at metadata filtering. You can run it locally with Docker or use their cloud service.

Best for: production systems with high query volume, complex metadata filtering needs, teams that want a dedicated vector store without paying for managed services.

---

**Pinecone — fully managed, no infra**

Pinecone is a cloud service — you send it vectors, it handles all the infrastructure. No servers to manage, no indexes to tune.

Best for: teams that want to move fast and not think about database operations, production systems where managed reliability matters.

---

### Decision table

| Situation | Best Choice |
|-----------|------------|
| Already running Postgres | pgvector |
| Learning or prototyping | ChromaDB |
| Production, self-hosted, open source | Qdrant |
| Production, managed service, fast start | Pinecone |
| Air-gapped / no internet access | ChromaDB or Qdrant |
| Need to join with other SQL data | pgvector |

---

## Beyond Simple Search: Hybrid Search and Reranking

### Where pure vector search breaks down

Vector search is great at finding meaning. But it is not great at finding exact matches.

Consider this: an alert fires with the name `PaymentGatewayTimeoutError`. You search your knowledge base for this.

A vector search might return chunks about "payment service latency issues" and "gateway connection problems" — semantically similar, but not the specific runbook for that exact alert name. The keyword `PaymentGatewayTimeoutError` should be an exact match, and vector search is not built for that.

This is where **hybrid search** helps.

### What BM25 does that vector search cannot

**BM25** is the algorithm behind traditional keyword search — the same one used by search engines for decades. It is excellent at:

* Exact matches on specific terms — alert names, service IDs, error codes
* Rare or technical terms that are unique to your environment
* Short queries where meaning is less important than precision

Its weakness: it cannot understand synonyms or related concepts.

### Combining both with Reciprocal Rank Fusion

**Hybrid search** runs both the vector search and the BM25 keyword search on the same query, then combines the two ranked lists using a formula called **Reciprocal Rank Fusion (RRF)**.

RRF simply says: a document that ranks well in both lists is more likely to be the right answer than one that only ranks well in one.

```python
# Using LangChain's EnsembleRetriever for hybrid search
from langchain.retrievers import BM25Retriever, EnsembleRetriever
from langchain_community.vectorstores import Chroma

# Create both retrievers
bm25_retriever = BM25Retriever.from_documents(docs)
vector_retriever = vector_store.as_retriever(search_kwargs={"k": 5})

# Combine them
hybrid_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_retriever],
    weights=[0.4, 0.6]   # 40% keyword, 60% semantic
)

# Query
results = hybrid_retriever.invoke("PaymentGatewayTimeoutError runbook")
```

For ops use cases, hybrid search is almost always better than pure vector search because your queries often mix natural language with exact technical terms.

### What reranking is

Even after retrieval, the order of results might not be perfect. A **reranker** is a second model that takes your top results and reorders them more accurately.

The process:

```
Query + Top 20 retrieved chunks
            ↓
     [ Reranker model ]
     Reads each chunk against the query more carefully
            ↓
     Top 5 most relevant chunks in better order
```

The first retrieval (vector or hybrid) is fast but rough. The reranker is slower but more precise. You run it only on the top 20 or so candidates from the first pass — not on your entire knowledge base.

**When reranking is worth it:** when answer quality matters more than response speed. For incident response tooling, this trade-off is almost always worth it.

**When to skip it:** for simple lookups or when latency is critical (under 500ms response time requirements).

---

## Query Rewriting: When Users Ask Vague Questions

### The mismatch problem

Users ask questions the way they think. Runbooks are written the way engineers write documentation. These two things often use completely different words.

A user types:

```
prod checkout broken after deploy
```

Your runbook says:

```
Payment Gateway Timeout Procedure
```

A direct vector search might miss this. The words "checkout broken after deploy" do not appear anywhere near "Payment Gateway Timeout." The meaning is similar — but not close enough to rank highly.

**Query rewriting** solves this by having the LLM rewrite the user's question into a cleaner, more search-friendly version before running retrieval.

### How it works

```
User types: "prod checkout broken after deploy"
                    ↓
        [ LLM rewrites the query ]
                    ↓
  "payment service deployment failure"
  "checkout errors after release"
  "502 errors after deployment"
                    ↓
        [ Search with better query ]
                    ↓
    Finds the right runbook section
```

The user never sees this rewriting happen. Their experience is the same — they ask, they get an answer. But behind the scenes, the query was cleaned up before hitting the vector database.

### A simple rewriting example

```python
from openai import OpenAI

client = OpenAI()

def rewrite_query(user_question: str) -> str:
    """
    Use the LLM to rewrite a vague user question into a
    cleaner version that matches how ops docs are written.
    """
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {
                "role": "system",
                "content": (
                    "You are an ops assistant. Rewrite the user's question "
                    "into a clear, specific search query that would match "
                    "technical runbooks and ops documentation. "
                    "Output only the rewritten query, nothing else."
                )
            },
            {
                "role": "user",
                # The original vague question from the user
                "content": user_question
            }
        ]
    )
    return response.choices[0].message.content.strip()

# Test it
original = "prod checkout broken after deploy"
rewritten = rewrite_query(original)

print(f"Original: {original}")
print(f"Rewritten: {rewritten}")
# Output: "payment service failure after deployment"
```

Then use the rewritten version for retrieval:

```python
# Use rewritten query for better retrieval — not the original vague one
search_query = rewrite_query(user_question)
results = search_runbooks(search_query)
```

### When query rewriting helps most

* Vague incident descriptions — "things are slow", "checkout broken"
* Casual language — "the db is being weird", "redis is acting up"
* Short queries — "502s", "OOM", "pod down"
* Questions written in frustration at 3 AM by someone mid-incident

### One trade-off to know

Query rewriting adds one extra LLM call before retrieval. For most ops tools this is fine — a few hundred milliseconds. But if you are building something where every millisecond counts, you can skip rewriting and rely on hybrid search to catch the gap instead.

---

## RAG Failure Modes in Production

### Knowing this saves you before it bites you

Building a RAG pipeline that works in demos is straightforward. Building one that works reliably during a real incident at 3 AM is harder. Here are the common ways RAG systems fail and how to avoid them.

### The right answer is there but does not come back

This is a **retrieval failure** — the relevant chunk exists in your database but does not rank in the top results.

Causes:

* The question uses different words than the runbook ("slow" vs "high latency")
* The chunk is too large, so the relevant part is buried in noise
* The embedding model was not well-suited for technical ops language

Fixes:

* Use hybrid search (BM25 + vector) to catch exact technical terms
* Experiment with smaller chunk sizes
* Try a better embedding model

### The agent still gives wrong answers

RAG reduces hallucination — it does not eliminate it. The LLM still generates text, and if the retrieved chunks are only partially relevant, it may fill in gaps with invented information.

The fix is a prompt that explicitly tells the model to stay within the retrieved context:

```python
prompt = """
You are an ops assistant. Answer ONLY using the context provided below.
If the context does not contain the answer, say "I don't have a runbook
for this — please escalate to the on-call engineer."

Context:
{retrieved_chunks}

Question: {user_question}
"""
```

Telling the model when to say "I don't know" is as important as giving it context.

### The knowledge base goes stale

Your runbooks get updated. New services get added. Old procedures change. If you index once and never update, your RAG system will give answers based on outdated documentation.

You need a process to keep the index fresh:

* When a runbook is updated in Git, trigger a re-embed of that file
* Run a weekly job that re-indexes everything
* Store `last_updated` in metadata so you can filter out old chunks if needed

In CI/CD terms: treat re-indexing like a deployment step. When docs change, the index changes.

### Too many chunks in the prompt

When you retrieve 20 chunks and stuff them all into the prompt, the LLM gets overwhelmed. The most relevant information gets lost in the noise.

Keep it to 3-5 chunks maximum. Use reranking to ensure those 3-5 are actually the best ones.

### How many chunks to retrieve — understanding Top-K

**K** is just the number of chunks you retrieve. Top-3 means get the 3 most relevant chunks. Top-10 means get 10.

| K value | What happens |
|---------|-------------|
| 1 | Too risky — if that one chunk is slightly off, the answer fails |
| 3-5 | Sweet spot for most ops use cases |
| 10+ | Noise increases, LLM gets confused, token cost goes up |
| 20+ | Answer quality often gets worse, not better |

Start with K=3. If you keep missing answers you know exist in your docs, try K=5. Beyond that, fix your chunking or add reranking — do not just retrieve more.

In code, K is the  parameter:

```python
# n_results=3 means retrieve the top 3 most relevant chunks (K=3)
# This is the K in Top-K — start here and tune up only if needed
results = collection.query(
    query_embeddings=[question_embedding],
    n_results=3
)
```

### Basic evaluation: is your RAG working?

Before going to production, test your system with questions you already know the answer to:

```
Test Question: "How do I restart the auth service?"
Expected: The answer should mention kubectl rollout restart in the auth namespace

If your system returns something generic about restarting services in general
→ Your retrieval is failing

If it returns the right procedure but also adds made-up steps
→ Your prompt needs tighter grounding instructions

If it returns the right answer with the right steps
→ Your RAG is working
```

Build a small set of 20–30 test questions with known answers. Run them regularly. If the pass rate drops, something broke in your pipeline.

---

## Hands-On Project: Build a Runbook RAG Assistant

### What you are building

A command-line tool that lets you ask questions in plain English and get answers from your own runbooks. You type: "what do I do when Redis memory is high?" and it searches your markdown runbooks, finds the relevant section, and gives you an answer grounded in your actual documentation.

### What you need

```bash
pip install chromadb sentence-transformers openai python-dotenv
```

You do not need an OpenAI API key for retrieval — only for the final answer generation. You can substitute any LLM call.

### Step 1: Create sample runbooks

Create a folder `runbooks/` with a few markdown files. Here are examples to get started:

`runbooks/redis-runbook.md`:
```markdown
# Redis High Memory Runbook

## When to use this
Use this runbook when the Redis memory alert fires or when
the Redis memory usage exceeds 80% in the monitoring dashboard.

## Step 1: Check current memory usage
Connect to the Redis instance and run:
redis-cli INFO memory | grep used_memory_human

## Step 2: Identify what is using memory
Run the following to see the top keys by memory:
redis-cli --bigkeys

## Step 3: If memory is above 80%
Flush expired keys first. This is safe and does not delete active data:
redis-cli DEBUG SLEEP 0

If that does not help, check your application for key expiry settings.
Do NOT flush the entire cache without approval from the team lead.

## Step 4: Escalate if needed
If memory exceeds 95%, page the database team immediately.
Do not wait for it to hit 100%.
```

`runbooks/kubernetes-runbook.md`:
```markdown
# Kubernetes Pod Crash Runbook

## When to use this
Use this when you receive a PodCrashLooping alert or when
kubectl get pods shows a pod in CrashLoopBackOff state.

## Step 1: Identify the crashing pod
kubectl get pods --all-namespaces | grep CrashLoop

## Step 2: Get the crash logs
kubectl logs <pod-name> -n <namespace> --previous

The --previous flag shows logs from the last crashed container,
which is often more useful than current logs.

## Step 3: Common causes and fixes
Out of memory: Increase the pod memory limit in the deployment spec.
Config error: Check the ConfigMap and Secret mounts are correct.
Image pull error: Verify the image tag exists in the registry.

## Step 4: Restart the deployment
If the issue is resolved, restart cleanly:
kubectl rollout restart deployment/<name> -n <namespace>

Monitor with: kubectl rollout status deployment/<name> -n <namespace>
```

### Step 2: Index your runbooks

```python
# index_runbooks.py

import os
import os
import chromadb
from sentence_transformers import SentenceTransformer

# PersistentClient saves data to disk so it survives restarts
# The path is a folder — ChromaDB creates it if it does not exist
client = chromadb.PersistentClient(path="./ops-knowledge-base")

# A collection is like a table — it holds all your chunks and their vectors
# hnsw:space: "cosine" tells ChromaDB to use cosine similarity for comparisons
# This is the right choice when using sentence-transformers embeddings
collection = client.get_or_create_collection(
    name="runbooks",
    metadata={"hnsw:space": "cosine"}
)

# This free model runs locally — no API key, no internet needed after first download
# It produces 384-dimensional vectors and is fast enough for most ops use cases
embedder = SentenceTransformer("all-MiniLM-L6-v2")

def chunk_text(text, chunk_size=400, overlap=50):
    """
    Split text into overlapping chunks.

    chunk_size=400 means each chunk has ~400 words
    overlap=50 means the last 50 words of one chunk repeat
    at the start of the next — this preserves context at boundaries
    """
    words = text.split()
    chunks = []
    start = 0
    while start < len(words):
        end = min(start + chunk_size, len(words))
        chunk = " ".join(words[start:end])
        chunks.append(chunk)
        # Move forward by (chunk_size - overlap) so the next chunk
        # starts 50 words back — that is the overlap
        start += chunk_size - overlap
    return chunks

def index_runbooks(folder="runbooks"):
    """Read all markdown files and index them into the vector database."""
    all_chunks = []
    all_metadatas = []
    all_ids = []
    chunk_counter = 0

    for filename in os.listdir(folder):
        if not filename.endswith(".md"):
            continue

        filepath = os.path.join(folder, filename)
        with open(filepath, "r") as f:
            content = f.read()

        # Pull service name from filename: "redis-runbook.md" -> "redis"
        service_name = filename.replace("-runbook.md", "").replace("-", " ")

        # Split this document into chunks
        chunks = chunk_text(content)

        for i, chunk in enumerate(chunks):
            # Each chunk needs a unique ID — filename + position works well
            chunk_id = f"{filename}-chunk-{i}"
            all_chunks.append(chunk)

            # Metadata lets you filter searches later
            # e.g., only search runbooks for the redis service
            all_metadatas.append({
                "source": filename,      # which file this came from
                "service": service_name, # which service this covers
                "chunk_index": i,        # position in the original document
                "type": "runbook"        # document type for filtering
            })
            all_ids.append(chunk_id)
            chunk_counter += 1

    # Batch embed all chunks at once — much faster than one at a time
    # .tolist() converts numpy arrays to plain Python lists for ChromaDB
    print(f"Embedding {chunk_counter} chunks...")
    embeddings = embedder.encode(all_chunks).tolist()

    # Store chunks, their vectors, and metadata in one call
    collection.add(
        documents=all_chunks,    # original text (so you can display it)
        embeddings=embeddings,   # the vectors (so you can search)
        metadatas=all_metadatas, # extra info (so you can filter)
        ids=all_ids              # unique identifiers
    )

    print(f"Done. Indexed {chunk_counter} chunks from {folder}/")

if __name__ == "__main__":
    index_runbooks()
```

Run it:

```bash
python index_runbooks.py
# Done. Indexed 8 chunks from runbooks/
```

### Step 3: Query your runbooks

```python
# query_runbooks.py

import chromadb
from sentence_transformers import SentenceTransformer

# Connect to the same persistent database we created during indexing
# The path must match exactly — this is how ChromaDB finds your data
client = chromadb.PersistentClient(path="./ops-knowledge-base")
collection = client.get_collection("runbooks")

# IMPORTANT: This must be the exact same model used during indexing
# If you used a different model here, vectors would be incompatible
# and similarity search would return garbage results
embedder = SentenceTransformer("all-MiniLM-L6-v2")

def search_runbooks(question, n_results=3):
    """
    Convert question to a vector and find the closest chunks.
    n_results=3 means return the top 3 most relevant chunks (K=3)
    """

    # Convert the question into a vector — same process as indexing
    # The model maps the question's meaning into the same vector space
    # as your stored chunks, so similarity comparison works correctly
    question_embedding = embedder.encode(question).tolist()

    # Query the vector database for the nearest neighbours
    # include= tells ChromaDB what to return alongside the vectors
    # "distances" gives similarity scores (lower = more similar for cosine)
    results = collection.query(
        query_embeddings=[question_embedding],
        n_results=n_results,
        include=["documents", "metadatas", "distances"]
    )

    return results

def build_prompt(question, search_results):
    """
    Build the prompt that will be sent to the LLM.
    We combine the retrieved chunks as context with the original question.
    """
    # results["documents"][0] — the [0] is because ChromaDB supports
    # batch queries, so results are nested one level deep
    docs = search_results["documents"][0]
    metadatas = search_results["metadatas"][0]

    # Label each chunk with its source file so the LLM knows where it came from
    # This also helps generate citations in the final answer
    context_parts = []
    for doc, meta in zip(docs, metadatas):
        context_parts.append(
            f"[Source: {meta['source']}]\n{doc}"
        )

    # Join chunks with a separator so they are clearly distinct
    context = "\n\n---\n\n".join(context_parts)

    # The prompt instructs the LLM to ONLY use the provided context
    # This is the key instruction that reduces hallucination
    # "say so clearly and escalate" gives the LLM a safe fallback
    prompt = f"""You are an ops assistant. Answer using ONLY the context below.
If the context does not contain enough information, say so clearly
and suggest escalating to the on-call engineer.

Context from runbooks:
{context}

Question: {question}

Answer:"""

    return prompt

if __name__ == "__main__":
    print("Ops Runbook Assistant")
    print("Type your question. Press Ctrl+C to exit.\n")

    while True:
        question = input("You: ").strip()
        if not question:
            continue

        # Step 1: Search the knowledge base for relevant chunks
        results = search_runbooks(question)

        # Step 2: Show which source files were retrieved (for transparency)
        sources = [m["source"] for m in results["metadatas"][0]]
        print(f"\nRetrieved from: {', '.join(set(sources))}")

        # Step 3: Build the augmented prompt
        prompt = build_prompt(question, results)

        # Step 4: Show a preview of what was retrieved
        print("\nContext retrieved:")
        print("-" * 50)
        for doc in results["documents"][0]:
            print(doc[:200] + "...")
            print()

        # Step 5: Send to LLM for the final answer
        # Uncomment this block if you have an OpenAI API key:
        # from openai import OpenAI
        # llm = OpenAI()
        # response = llm.chat.completions.create(
        #     model="gpt-4o-mini",
        #     messages=[{"role": "user", "content": prompt}]
        # )
        # print("Answer:", response.choices[0].message.content)
```

Run it:

```bash
python query_runbooks.py

Ops Runbook Assistant
Type your question. Press Ctrl+C to exit.

You: redis memory is high what should I do

Retrieved from: redis-runbook.md

Context retrieved:
--------------------------------------------------
Redis High Memory Runbook

When to use this
Use this runbook when the Redis memory alert fires or when
the Redis memory usage exceeds 80%...

Step 1: Check current memory usage
Connect to the Redis instance and run:
redis-cli INFO memory...
```

### Step 4: Test with real scenarios

Try these queries and see which runbook sections come back:

```
"pods keep crashing after deployment"
"how do I check what is using redis memory"
"service is in CrashLoopBackOff"
"redis at 90 percent what next"
"rollout stuck how to check status"
```

Notice that queries with different words than the runbooks still return the right content. "pods keep crashing" retrieves the Kubernetes crash runbook even though those exact words are not in the runbook title.

### What to build next

This is a working foundation. Here is how you extend it:

**Add more document types** — Index your postmortems, alert definitions, architecture docs. Use the `type` metadata field to filter by document type when searching.

**Connect to a real LLM** — Uncomment the OpenAI section or replace with Ollama for a fully local setup. The prompt is already built for you.

**Plug into Slack** — Replace the `input()` loop with a Slack Bolt app. When someone types a question in your ops channel, the assistant responds with grounded answers.

**Auto-index on push** — Add a GitHub Action that runs `index_runbooks.py` whenever a runbook is updated in your repo. Your knowledge base stays current automatically.

**Add metadata filtering** — When a specific service alert fires, pre-filter results to only that service's runbooks using the `where` parameter in the query.

---

## Showing Your Sources: Citation Generation

### Why citations matter in ops

When your RAG assistant gives an answer, an engineer needs to trust it. Especially during an incident, they should be able to verify where the answer came from.

Without citations:

```
Answer: Flush expired Redis keys using redis-cli DEBUG SLEEP 0.
If memory is still high, check bigkeys and consider increasing
the maxmemory limit.
```

The engineer thinks: *is this from our actual runbook or did the AI make this up?*

With citations:

```
Answer: Flush expired Redis keys using redis-cli DEBUG SLEEP 0.
If memory is still high, check bigkeys and consider increasing
the maxmemory limit.

Sources:
- redis-runbook.md
- incident-2024-11-redis-outage.md
```

Now they know exactly where to look to verify or get more detail.

### Adding citations to your query function

You already have the source metadata from every retrieved chunk. You just need to surface it in the output.

```python
def search_and_cite(question, n_results=3):
    """Search runbooks and return answer with source citations."""

    # Embed the question
    question_embedding = embedder.encode(question).tolist()

    # Retrieve top chunks
    results = collection.query(
        query_embeddings=[question_embedding],
        n_results=n_results,
        include=["documents", "metadatas"]
    )

    docs = results["documents"][0]
    metadatas = results["metadatas"][0]

    # Build the context with source labels inline
    # This way the LLM sees which source each piece came from
    context_parts = []
    for doc, meta in zip(docs, metadatas):
        context_parts.append(
            f"[From: {meta['source']}]
{doc}"
        )

    context = "

".join(context_parts)

    # Collect unique source filenames for the citations section
    # Using a set removes duplicates if two chunks came from the same file
    sources = list({meta["source"] for meta in metadatas})

    # Build the prompt that asks the LLM to use sources inline
    prompt = f"""You are an ops assistant. Answer using ONLY the context below.
At the end of your answer, list the sources you used.

Context:
{context}

Question: {question}

Answer (end with Sources: list):"""

    return prompt, sources

# Use it
prompt, sources = search_and_cite("redis memory is at 90 percent")

print("Sources found:")
for s in sources:
    print(f"  - {s}")

# Then send prompt to your LLM of choice
```

The output will look like:

```
Answer: Based on your runbook, Redis memory at 90% is close to the
critical threshold. First run redis-cli INFO memory to confirm usage,
then use redis-cli --bigkeys to find large keys. Do not flush the
full cache without team lead approval.

Sources:
- redis-runbook.md
- incident-2024-11-redis-outage.md
```

> **Note:** You already collect metadata for every chunk during indexing. Citations cost you nothing extra — you just print what you already have. If you are not showing sources, you are leaving trust on the table.

---

## When NOT to Use RAG

### A common beginner mistake

RAG is powerful and it is tempting to use it for everything once you understand it. But vector search over documents is the right tool only for a specific type of problem — unstructured knowledge that does not change every minute.

Many beginners try things like:

* Storing CPU metrics in a vector database and asking "is the CPU high right now?"
* Storing Kubernetes pod states and asking "which pods are running?"
* Storing deployment logs and asking "did the latest deploy succeed?"

These are all the wrong tool. Vector search does not give you live data. It gives you the closest match from whatever was indexed last — which could be hours or days old.

### The right tool for the right job

| What you need to know | Right tool | Wrong tool |
|----------------------|-----------|-----------|
| Current CPU / memory usage | Prometheus query | RAG |
| Current pod status | kubectl / Kubernetes API | RAG |
| Latest deployment status | CI/CD API | RAG |
| Live error rate right now | Grafana / metrics API | RAG |
| What a 502 means for our service | RAG (runbook) | Prometheus |
| How we handled a past Redis outage | RAG (postmortem) | kubectl |
| Step-by-step failover procedure | RAG (runbook) | metrics |
| Which team owns the auth service | RAG (architecture doc) | API |
| Why a past incident happened | RAG (postmortem) | live data |

### The rule

**RAG is for knowledge that changes slowly — procedures, history, architecture.**

**Live tools are for data that changes every second — metrics, states, logs.**

A well-built AIOps agent uses both. RAG gives it knowledge. Live tool calls give it awareness. Neither replaces the other.

---

## Giving Your Agent a Retrieval Tool

### RAG alone is not an agent

Everything we have built so far is a retrieval pipeline. It is very useful — but it always retrieves. Every question goes through search, every time, no matter what.

An agent is different. An agent **decides** what to do. It can look at a question and choose: do I need to search my runbooks for this, or do I already know the answer? Should I search once, or search twice with different queries? Should I combine what I retrieved with a live kubectl command?

To give an agent this ability, you wrap your RAG pipeline as a **tool** — a function the agent can call whenever it decides retrieval is needed.

If you have not read the How AI Agents Work module yet, the short version is: an agent is an LLM that runs in a loop. Each turn it reads the situation, picks a tool to call, gets the result back, and decides what to do next. Tools are just Python functions with a description the LLM reads to understand when to use them.

### Wrapping RAG as a tool

Here is how you turn the retrieval pipeline into a tool an agent can call:

```python
import chromadb
from sentence_transformers import SentenceTransformer

# Set up the knowledge base (same as before)
client = chromadb.PersistentClient(path="./ops-knowledge-base")
collection = client.get_collection("runbooks")
embedder = SentenceTransformer("all-MiniLM-L6-v2")

def search_ops_knowledge(query: str) -> str:
    """
    Search internal ops runbooks, postmortems, and alert playbooks.
    Use this when you need to find procedures, steps, or context
    from internal documentation. Input should be a plain English question
    or a description of the problem you are investigating.
    """
    question_embedding = embedder.encode(query).tolist()

    results = collection.query(
        query_embeddings=[question_embedding],
        n_results=3,
        include=["documents", "metadatas"]
    )

    docs = results["documents"][0]
    metas = results["metadatas"][0]

    if not docs:
        return "No relevant runbooks found for this query."

    formatted = []
    for doc, meta in zip(docs, metas):
        formatted.append(f"[Source: {meta['source']}]\n{doc}")

    return "\n\n---\n\n".join(formatted)
```

The function docstring is critical — the agent reads it to understand when and how to use this tool. Write it clearly: what does this tool search, what kind of input does it expect, what does it return.

### Connecting it to an agent

Using the Claude API with tool calling (from the agents module):

```python
import anthropic
import json

client = anthropic.Anthropic()

# Define the tool so the agent knows it exists
tools = [
    {
        "name": "search_ops_knowledge",
        "description": (
            "Search internal ops runbooks, postmortems, and alert playbooks. "
            "Use this when you need to find procedures, troubleshooting steps, "
            "or context from internal documentation. Input should be a plain "
            "English question or description of the problem."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The question or problem description to search for"
                }
            },
            "required": ["query"]
        }
    }
]

def run_ops_agent(user_message: str):
    messages = [{"role": "user", "content": user_message}]

    print(f"User: {user_message}\n")

    while True:
        response = client.messages.create(
            model="claude-opus-4-6",
            max_tokens=1024,
            tools=tools,
            messages=messages
        )

        # Agent wants to call a tool
        if response.stop_reason == "tool_use":
            tool_call = next(b for b in response.content if b.type == "tool_use")
            tool_name = tool_call.name
            tool_input = tool_call.input

            print(f"Agent is searching: '{tool_input['query']}'")

            # Run the actual retrieval
            result = search_ops_knowledge(tool_input["query"])

            print(f"Retrieved {len(result)} characters from knowledge base\n")

            # Add agent response and tool result to conversation
            messages.append({"role": "assistant", "content": response.content})
            messages.append({
                "role": "user",
                "content": [{
                    "type": "tool_result",
                    "tool_use_id": tool_call.id,
                    "content": result
                }]
            })

        # Agent has a final answer
        else:
            final_answer = next(b for b in response.content if hasattr(b, "text"))
            print(f"Agent: {final_answer.text}")
            break

# Try it
run_ops_agent("Redis memory alert fired at 87%, what are the steps to handle this?")
```

Output:

```
User: Redis memory alert fired at 87%, what are the steps to handle this?

Agent is searching: 'Redis high memory alert runbook steps'
Retrieved 1240 characters from knowledge base

Agent: Based on your runbook, here is what to do for Redis at 87% memory:

1. First check current memory usage with: redis-cli INFO memory | grep used_memory_human
2. Identify the top keys using: redis-cli --bigkeys
3. Since you are at 87% (above the 80% threshold), flush expired keys with: redis-cli DEBUG SLEEP 0
4. Do NOT flush the entire cache without team lead approval
5. If memory exceeds 95%, page the database team immediately

Monitor the memory metric after step 3 before escalating.
```

The agent searched the knowledge base on its own, retrieved the right runbook section, and gave a grounded answer. You did not tell it to search — it decided to based on the question and the tool description.

### When the agent searches more than once

The real power shows up with complex questions. The agent is not limited to one search:

```python
run_ops_agent(
    "We have a CrashLoopBackOff on the auth service pods AND "
    "Redis memory is at 90%. Which should I handle first?"
)
```

```
Agent is searching: 'CrashLoopBackOff auth service pods runbook'
Retrieved 980 characters from knowledge base

Agent is searching: 'Redis memory 90 percent critical steps'
Retrieved 1100 characters from knowledge base

Agent: Based on your runbooks, handle Redis first in this case.
Redis at 90% is 5% away from the critical threshold where you need
to page the database team immediately. The auth pod crash may also
be caused by Redis connection failures if the cache is exhausted...
```

Two searches, two different runbooks, one synthesized answer. This is agent orchestration with RAG — the agent uses retrieval as one of several tools to reason through a complex ops situation.

---

## Always Retrieve vs Decide When to Retrieve

### Two different patterns

There are two ways to use RAG inside an agent system. Both are valid — they just suit different situations.

**Pattern 1: Always retrieve (RAG chain)**

Every question automatically goes through retrieval before hitting the LLM. No decision needed.

```
User question
     ↓
Always search knowledge base
     ↓
Inject results into prompt
     ↓
LLM generates answer
```

Simple, predictable, low latency. Good for: dedicated ops bots where every question is about your infrastructure.

Weakness: wastes a search call on questions that do not need it. "What time is it in Singapore?" does not need a runbook search.

**Pattern 2: Agent decides (tool calling)**

The LLM reads the question first and decides whether retrieval is needed.

```
User question
     ↓
LLM reads question + available tools
     ↓
If retrieval needed → call search tool → get results → answer
If not needed → answer directly from knowledge
```

More flexible, handles general questions without wasting searches. Good for: general-purpose ops assistants that answer both infra questions and general DevOps questions.

Weakness: one extra LLM call before the search happens, slightly more latency.

### Which to use for ops

| Situation | Use |
|-----------|-----|
| Dedicated runbook bot, every question is infra-specific | Always retrieve |
| General ops assistant, mix of specific and general questions | Agent decides |
| Alert fires and you need an answer fast, latency matters | Always retrieve |
| Multi-step incident investigation, agent needs to reason | Agent decides |
| Simple CLI tool for on-call engineers | Always retrieve |
| Slack bot used for many different questions | Agent decides |

For most production AIOps tools, **always retrieve** is the right starting point. It is simpler, faster, and more predictable. Move to agent-decides only when you hit the limitations of always retrieving.

### The full AIOps agent picture

Now that you have both the agent foundation (from the How AI Agents Work module) and the RAG knowledge base, here is what a complete AIOps agent looks like:

```
User / Alert System
        ↓
   [ AIOps Agent ]
        ↓
   Decides which tools to use:
   ┌─────────────────────────────────────────┐
   │  search_ops_knowledge()   ← RAG (this module)
   │  run_kubectl()            ← Live cluster data
   │  query_prometheus()       ← Live metrics
   │  create_incident_ticket() ← Action tool
   │  notify_slack_channel()   ← Action tool
   └─────────────────────────────────────────┘
        ↓
   Retrieves context + live data
        ↓
   Reasons over everything
        ↓
   Gives grounded answer OR takes action
```

RAG gives the agent its long-term knowledge — the "what does our team do when X happens" memory. Live tools give it real-time awareness. Together, they make an agent that is both knowledgeable and aware of the current state of your system.

