---
title: "Python for AI Engineering"
slug: "python-for-ai-engineering"
tags: "PYTHON,AI-ENGINEERING,ASYNC,TYPE-HINTS,FOUNDATIONS"
description: "Learn the professional Python an AI engineer uses daily - types, comprehensions, generators, async, modules, and calling AI APIs."
primaryKeyword: "python for ai engineering"
---

## Understanding Why Python Runs the AI World

Your first script fails. Not because the logic is wrong, but because you typed
`pritn` instead of `print`. This is normal. Every engineer who now calls GPT-4
or Claude from code started exactly here, staring at a red error message that
made no sense.

Python is the language of AI engineering because it is readable, has a massive
ecosystem of AI libraries, and lets you go from an idea to a working prototype
in minutes. But there is a gap worth naming honestly up front: knowing enough
Python to write a script is not the same as knowing enough Python to build a
RAG pipeline, an agent, or a production API. This module targets the second
bar, not the first.

By the end you will be comfortable with the actual Python that shows up in
AI codebases: typed function signatures, comprehensions, generators for
streaming, async calls to model APIs, structured config, and tests that
actually catch failures instead of hiding them.

---

## Understanding Core Data Types and Structures

### Variables, strings, and numbers

A **variable** is a labelled box that holds a value. Instead of typing `25`
everywhere, you store it once under a name and reuse that name.

```python
learner_name = "Priya Sharma"   ## a string - text data
learner_age = 25                ## an integer - whole number
course_progress = 42.5          ## a float - decimal number
is_certified = False            ## a boolean - True or False only
```

Strings matter more in AI engineering than in most programming, because
prompts, documents, and model responses are all text.

```python
company_name = "Swiggy"
greeting = f"Welcome to {company_name} support, how can I help?"
## f-strings insert variables directly into text using {}
```

> 🔴 **Common Mistake:** Treating text read from user input or an API
> response as a number. `"25" + 5` crashes. Convert explicitly first with
> `int("25")` before doing any math on it.

### Lists, tuples, sets, and dictionaries - when to use which

Python gives you four core collection types, and picking the wrong one is a
common source of confusing bugs later on.

A **list** is ordered and changeable, use it for sequences you will modify.

```python
support_tickets = ["Refund delay", "App crash", "Payment failed"]
support_tickets.append("Login issue")   ## lists can grow after creation
```

A **tuple** is ordered but fixed once created, use it for values that should
never change, like coordinates or a fixed configuration pair.

```python
model_config = ("claude-sonnet-5", 4096)   ## (model_name, max_tokens)
## model_config[0] = "gpt-4" would raise an error - tuples are immutable
```

A **set** stores unique values with no order, use it to remove duplicates or
check membership quickly.

```python
seen_document_ids = {"doc_101", "doc_102"}
seen_document_ids.add("doc_101")   ## no effect, it is already present
print(len(seen_document_ids))      ## 2 - duplicates are automatically dropped
```

A **dictionary** stores key-value pairs, use it whenever your data has
labels. This matters enormously in AI engineering because almost every API
response you receive comes back shaped like a dictionary.

```python
api_response = {
    "model": "claude-sonnet-5",
    "tokens_used": 142,
    "success": True
}
print(api_response["tokens_used"])   ## 142
```

> 📌 **Remember:** List for an ordered, changeable sequence. Tuple for fixed
> data that should not change. Set for uniqueness and fast lookups.
> Dictionary for labelled data, which is what most AI API responses look like.

| Type | Ordered | Changeable | Typical AI use |
|:---|:---|:---|:---|
| list | Yes | Yes | Chunks, retrieved documents, message history |
| tuple | Yes | No | Fixed config pairs, coordinates |
| set | No | Yes | Deduplicating chunk IDs, seen items |
| dict | Yes (insertion) | Yes | API responses, structured records |

---

## Writing Expressive Python with Comprehensions and Functional Tools

### List and dictionary comprehensions

A **comprehension** builds a new list or dictionary in a single readable
line instead of a multi-line loop. AI and data code is full of these.

```python
documents = ["Refund policy", "", "Return process", ""]

## Instead of a loop with an if-check and .append(), write it in one line
non_empty_docs = [doc for doc in documents if doc != ""]
print(non_empty_docs)   ## ["Refund policy", "Return process"]
```

```python
## Dictionary comprehension - building a lookup from a list
doc_lengths = {doc: len(doc) for doc in non_empty_docs}
print(doc_lengths)   ## {"Refund policy": 13, "Return process": 14}
```

> **Note:** A comprehension is just a compact `for` loop. If a comprehension
> starts needing multiple conditions or nested loops to the point it is hard
> to read, switch back to a regular loop. Readability wins over cleverness.

### Lambda functions, *args, and **kwargs

A **lambda** is a small, unnamed function written inline, most often used
as a short sort key or callback.

```python
results = [
    {"chunk": "Order tracking info", "score": 0.72},
    {"chunk": "Refund policy details", "score": 0.91}
]

## Sort by score, highest first - the lambda extracts the sort key
results.sort(key=lambda item: item["score"], reverse=True)
print(results[0]["chunk"])   ## "Refund policy details"
```

`*args` collects extra positional arguments, `**kwargs` collects extra
named arguments. You may encounter these in Python libraries and framework
code where a function needs to accept optional named arguments.

```python
def call_model(prompt, *args, **kwargs):
    """
    prompt is required. *args catches any extra positional values.
    **kwargs catches any extra named options like temperature or model.
    """
    print(f"Prompt: {prompt}")
    print(f"Extra options: {kwargs}")

call_model("Summarise this ticket", temperature=0.2, model="claude-sonnet-5")
## Output: Extra options: {'temperature': 0.2, 'model': 'claude-sonnet-5'}
```

> 💡 **Tip:** Recognising the `**kwargs` pattern when you read it matters
> more than writing it yourself early on. Modern typed AI SDKs often prefer
> explicit parameters or config objects instead, so do not expect to see it
> everywhere.

---

## Working with Generators and Iterators

### Why yield matters for streaming

A normal function returns once and stops. A **generator** uses `yield` to
produce values one at a time, pausing between each one. This is the exact
mechanism behind streaming AI responses, where tokens arrive one at a time
instead of all at once.

```python
def generate_chunks(documents):
    """Yield one document at a time instead of building a full list first."""
    for document in documents:
        yield document   ## pauses here, resumes on the next request

for chunk in generate_chunks(["Doc A", "Doc B", "Doc C"]):
    print(f"Processing: {chunk}")
```

> **Note:** A regular function with `return` gives you everything at once
> and uses memory for the whole result. A generator with `yield` gives you
> one item at a time, which is why streaming APIs and large-file processing
> both rely on this pattern.

### A simple streaming-style example

```python
def stream_response_tokens(full_text):
    """Simulate streaming a response word by word instead of all at once."""
    for word in full_text.split():
        yield word + " "

for token in stream_response_tokens("Your refund will be processed soon"):
    print(token, end="")   ## prints word by word, simulating a live stream
```

Generators provide the same core programming idea used in streaming,
producing values incrementally instead of waiting for the complete result.
Real AI SDKs may expose streaming through generators, async iterators, or
provider-specific streaming APIs built on HTTP mechanisms like Server-Sent
Events, `yield` is one way to think about the pattern, not the only
mechanism a real streaming implementation uses.

---

## Organizing Code with Functions, Modules, and Type Hints

### Functions with type hints

A **function** is a named, reusable block of code. A **type hint** tells
readers and tools what type each parameter and return value should be,
without changing how Python actually runs.

```python
def calculate_refund(order_amount: float, days_delayed: int) -> float:
    """
    Calculate refund amount based on order value and delay.
    Orders delayed more than 5 days get a 10% bonus credit.
    """
    refund = order_amount

    if days_delayed > 5:
        refund = refund + (order_amount * 0.10)

    return refund

final_refund = calculate_refund(order_amount=500, days_delayed=7)
print(final_refund)   ## 550.0
```

> 📌 **Remember:** Type hints do not stop Python from running mismatched
> types, they are not enforced automatically. Their real value is readability
> and tooling: your editor can catch mistakes early, and they make the jump
> to Pydantic models later in this path far more natural.

### Structuring a project into modules and packages

A single growing file becomes unmanageable fast. A real AI project is
organised into separate files, each with a clear job.

    app/
      main.py
      services/
        llm_client.py
      models.py
      tests/
        test_llm_client.py

```python
## Inside services/llm_client.py
def call_model(prompt: str) -> str:
    """Send a prompt to the model and return its text response."""
    return f"Response to: {prompt}"
```

```python
## Inside main.py - importing from another file (a module)
from services.llm_client import call_model

result = call_model("Summarise this ticket")
print(result)
```

> **Note:** A **module** is any single `.py` file you can import from. A
> **package** is a folder of modules with an `__init__.py` file marking it
> as importable. Splitting code this way is what lets a team work on
> `llm_client.py` without touching `main.py`.

### Dataclasses for structured data

A **dataclass** is a shortcut for creating a class whose main job is
holding structured data, without writing repetitive boilerplate.

```python
from dataclasses import dataclass

@dataclass
class Document:
    text: str
    source: str
    score: float

retrieved = Document(text="Refund policy", source="hr_docs", score=0.91)
print(retrieved.score)   ## 0.91
```

> 💡 **Tip:** Reach for a dataclass whenever you are passing structured
> records around, like retrieved chunks, tool call results, or evaluation
> scores. This is the exact shape of thinking Pydantic models build on later.

---

## Managing Environment, Configuration, and Secrets

### Environment variables and .env files

An **environment variable** is a value set outside your code, at the
operating system or deployment level, so secrets never live in source files.

```python
import os

api_key = os.environ.get("AI_API_KEY")
if api_key is None:
    raise ValueError("AI_API_KEY environment variable is not set")
```

In local development, these are commonly stored in a `.env` file and loaded
with a library like `python-dotenv`.

```text
AI_API_KEY=your-api-key-here
ENVIRONMENT=development
```

```python
from dotenv import load_dotenv
import os

load_dotenv()   ## reads the .env file and loads it into os.environ
api_key = os.environ.get("AI_API_KEY")
```

> ⚠️ **Security:** Add `.env` to your `.gitignore` immediately, before your
> first commit. A key pushed to a public GitHub repository by accident gets
> found and abused within minutes, sometimes seconds.

### Development versus production configuration

```python
import os

environment = os.environ.get("ENVIRONMENT", "development")

if environment == "production":
    model_name = "claude-sonnet-5"
    request_timeout = 10
else:
    model_name = "claude-haiku-4-5"   ## cheaper model while developing
    request_timeout = 30              ## more patience locally
```

> 🔴 **Common Mistake:** Hardcoding a single configuration for every
> environment. Development needs cheaper models and longer timeouts for
> debugging, production needs stricter timeouts and cost-aware defaults.

---

## Handling Files, JSON, and Errors Properly

### Reading and writing files and JSON

Most AI APIs use JSON for request and response bodies, making JSON
handling an essential Python skill for AI engineering.

```python
import json

learner_data = {"name": "Ananya Iyer", "certified": False}

with open("learner_data.json", "w") as file:
    json.dump(learner_data, file)

with open("learner_data.json", "r") as file:
    loaded_data = json.load(file)

print(loaded_data["name"])   ## "Ananya Iyer"
```

> 💡 **Tip:** Always use `with open(...)`. It closes the file automatically
> even if an error happens partway through, which a plain `open()` will not.

### Context managers and why with works

The `with` block above is a **context manager**. It handles setup and
cleanup automatically around a block of code, opening the file before the
block runs and closing it afterward, even if an error occurs partway
through.

```python
with open("data.json") as file:
    data = json.load(file)
## the file is already closed here, automatically
```

> **Note:** You will encounter `with` frequently when working with files,
> database connections, and locks. You do not need to know how to build a
> context manager yourself yet, just recognise that `with` means setup and
> cleanup are handled for you.

### Handling specific errors, not everything at once

```python
def safe_divide(numerator: float, denominator: float) -> float:
    """Divide two numbers, handling division by zero specifically."""
    try:
        return numerator / denominator
    except ZeroDivisionError:
        print("Cannot divide by zero, returning 0 instead")
        return 0
```

> 🔴 **Common Mistake:** Writing `except Exception:` and swallowing every
> possible error. This hides real bugs instead of fixing them. Catch the
> specific exception type you expect, like `ZeroDivisionError`, `KeyError`,
> or `TimeoutError`, so unexpected problems still surface clearly.

---

## Understanding Asynchronous Python for AI Workloads

### Synchronous versus asynchronous execution

A **synchronous** call blocks your program until it finishes. If you call
three AI models one after another synchronously, you wait for each one in
turn, even though none of them depend on each other.

```python
## Synchronous - each call waits for the previous one to finish
response_1 = call_model_sync("Summarise ticket 1")
response_2 = call_model_sync("Summarise ticket 2")
response_3 = call_model_sync("Summarise ticket 3")
## Total time is roughly the sum of all three calls
```

**Asynchronous** code lets your program start a task, move on to other
work while it waits, and come back when the result is ready. For AI
applications making network calls to model APIs, this matters a lot,
because most of the wait time is the network, not your CPU.

### async, await, and asyncio basics

```python
import asyncio

async def call_model_async(prompt: str) -> str:
    """Simulate an async API call with a short delay."""
    await asyncio.sleep(1)   ## simulates waiting on the network
    return f"Response to: {prompt}"

async def main():
    ## Run three calls concurrently instead of one after another
    results = await asyncio.gather(
        call_model_async("Summarise ticket 1"),
        call_model_async("Summarise ticket 2"),
        call_model_async("Summarise ticket 3"),
    )
    print(results)

asyncio.run(main())
## Total time is roughly 1 second, not 3, because they run concurrently
```

> **Note:** `asyncio.gather()` schedules these independent async operations
> concurrently, so their waiting time overlaps instead of stacking up.
> Async does not automatically make arbitrary Python code faster, the
> benefit shows up specifically when tasks spend time waiting on I/O, like
> network requests, rather than doing heavy computation.

> **Note:** `async def` marks a function as asynchronous. `await` pauses
> that function until the awaited task finishes, without blocking the rest
> of the program. `asyncio.gather` runs multiple async tasks concurrently.

### When async does not help

> 📌 **Engineering Decision:** Use async for network-bound work, many API
> calls, database queries, file downloads, where your program spends most
> of its time waiting. Async does not speed up CPU-bound work like heavy
> number crunching, that needs multiprocessing instead, which the roadmap
> covers only at awareness level.

---

## Calling AI Model APIs the Right Way

### Provider-specific schemas, not one universal shape

This example intentionally does not target a real provider. The goal here
is learning HTTP request handling, real provider SDKs are introduced in
the LLM Fundamentals module.

```python
import requests

def call_ai_provider(prompt_text: str) -> str | None:
    """
    Send a prompt to an AI model API and return the text response.
    The HTTP pattern below is general, but the exact endpoint, request
    body, and response shape are specific to each provider's SDK.
    Always check the provider's current API reference before assuming
    a response shape matches what worked for a different provider.
    """
    api_url = "https://api.example.com/v1/messages"   ## illustrative only
    headers = {"Content-Type": "application/json"}
    payload = {
        "model": "claude-sonnet-5",
        "messages": [{"role": "user", "content": prompt_text}]
    }

    response = requests.post(api_url, headers=headers, json=payload, timeout=10)
    response_data = response.json()
    return response_data["content"][0]["text"]
```

> **Note:** OpenAI, Anthropic, and Gemini each return responses in a
> different shape. The pattern above illustrates the general request and
> response idea, not a schema you can assume works everywhere unchanged.

### Recognising and handling common API failures

```python
import requests

def call_ai_provider_safely(prompt_text: str) -> str | None:
    """Call the AI API and handle specific, expected failure modes."""
    api_url = "https://api.example-ai-provider.com/v1/messages"
    headers = {"Content-Type": "application/json"}
    payload = {"model": "claude-sonnet-5", "messages": [{"role": "user", "content": prompt_text}]}

    try:
        response = requests.post(api_url, headers=headers, json=payload, timeout=10)
        response.raise_for_status()   ## turns a 4xx/5xx status into an exception
        return response.json()["content"][0]["text"]
    except requests.exceptions.Timeout:
        print("Request timed out, the API took too long to respond")
    except requests.exceptions.HTTPError as error:
        if response.status_code == 429:
            print("Rate limited, back off and retry later")
        elif response.status_code == 401:
            print("Authentication failed, check the API key")
        else:
            print(f"HTTP error: {error}")
    except (KeyError, IndexError):
        print("Response came back in an unexpected shape")
    return None
```

> **Note:** `raise_for_status()` converts an HTTP 4xx or 5xx response into
> a Python exception. Without it, a failed request with an error status
> code still looks like a normal successful response to your code, and
> your error handling never triggers.

> 🔴 **Common Mistake:** Catching `Exception` broadly around an API call,
> which the earlier version of this module itself did. Catch the specific
> failures you actually expect, timeouts, rate limits, authentication
> errors, malformed responses, so real bugs do not get silently hidden.

---

## Testing Python Code for AI Applications

### pytest fundamentals

```python
def calculate_refund(order_amount: float, days_delayed: int) -> float:
    refund = order_amount
    if days_delayed > 5:
        refund = refund + (order_amount * 0.10)
    return refund
```

```python
## test_refund.py
from refund import calculate_refund

def test_no_bonus_under_five_days():
    assert calculate_refund(500, 3) == 500

def test_bonus_applied_after_five_days():
    assert calculate_refund(500, 7) == 550.0
```

### Basic mocking for API calls

Real tests should not make real network calls, they should be fast and
predictable. **Mocking** replaces a real function with a fake one that
returns a controlled value.

```python
from unittest.mock import patch

def test_call_ai_provider_returns_text():
    fake_response_text = "Refund processed in 3-5 business days."

    ## Replace the real API call with a fake one for this test only
    with patch("services.llm_client.call_ai_provider") as mock_call:
        mock_call.return_value = fake_response_text
        result = mock_call("Summarise refund policy")

    assert result == fake_response_text
```

> 💡 **Tip:** Mock the network call, not your own logic. You want tests to
> confirm your code handles a response correctly, not to depend on a real
> API being online and billing you every time you run the test suite.

---

## Hands-On Lab: AI Support Ticket Processor

Build a small pipeline that mirrors real AI engineering work: read
structured input, convert it into typed records, call a mock AI classifier,
handle failures, and test the result. This is the primary lab for this
module.

1. Set up the project.

```bash
## Create the project folder and move into it
mkdir ticket-processor-lab
cd ticket-processor-lab

## Create an isolated virtual environment for this project
python3 -m venv venv
source venv/bin/activate

## Install testing and dotenv support
pip install pytest python-dotenv
```

2. Create `ticket.py` with a typed dataclass for the input.

```python
from dataclasses import dataclass

@dataclass
class SupportTicket:
    ticket_id: str
    customer_id: str
    message: str
```

3. Create `classifier.py` with a mock AI classifier and a generator.

```python
from ticket import SupportTicket

def classify_ticket(ticket: SupportTicket) -> dict[str, str | float]:
    """
    Mock AI classification. A real version would call an LLM API here.
    Returns a category and a confidence score, matching a typical
    structured-output shape from a real classifier.
    """
    text = ticket.message.lower()

    if "refund" in text or "payment" in text:
        return {"category": "billing", "confidence": 0.91}
    if "crash" in text or "bug" in text:
        return {"category": "technical", "confidence": 0.85}
    return {"category": "general", "confidence": 0.60}


def process_tickets(tickets: list[SupportTicket]):
    """Yield one classified result at a time instead of building a full list."""
    for ticket in tickets:
        result = classify_ticket(ticket)
        yield {"ticket_id": ticket.ticket_id, **result}
```

4. Create `main.py` to load tickets from JSON and run the pipeline.

```python
import json
from ticket import SupportTicket
from classifier import process_tickets

def load_tickets(file_path: str) -> list[SupportTicket]:
    """Read a JSON file of raw tickets and convert each to a SupportTicket."""
    with open(file_path, "r") as file:
        raw_tickets = json.load(file)

    return [SupportTicket(**item) for item in raw_tickets]


if __name__ == "__main__":
    tickets = load_tickets("tickets.json")
    for result in process_tickets(tickets):
        print(result)
```

5. Create `tickets.json` with sample data.

```json
[
    {"ticket_id": "T001", "customer_id": "C100", "message": "My refund never arrived"},
    {"ticket_id": "T002", "customer_id": "C101", "message": "The app keeps crashing"}
]
```

6. Create `test_classifier.py` to verify the pipeline.

```python
from ticket import SupportTicket
from classifier import classify_ticket, process_tickets

def test_billing_ticket_classified_correctly():
    ticket = SupportTicket("T001", "C100", "My refund never arrived")
    result = classify_ticket(ticket)
    assert result["category"] == "billing"

def test_process_tickets_yields_all_results():
    tickets = [
        SupportTicket("T001", "C100", "Refund issue"),
        SupportTicket("T002", "C101", "App crash on login")
    ]
    results = list(process_tickets(tickets))
    assert len(results) == 2
    assert results[1]["category"] == "technical"
```

7. Run the pipeline and the tests.

```bash
## Run the pipeline end to end
python main.py

## Run the test suite
pytest test_classifier.py -v
```

Expected output from `main.py`:

```text
{'ticket_id': 'T001', 'category': 'billing', 'confidence': 0.91}
{'ticket_id': 'T002', 'category': 'technical', 'confidence': 0.85}
```

Expected output from `pytest`:

```text
test_classifier.py::test_billing_ticket_classified_correctly PASSED
test_classifier.py::test_process_tickets_yields_all_results PASSED
2 passed in 0.02s
```

If both tests pass and `main.py` prints two classified tickets, your
pipeline correctly reads structured data, processes it, and is testable,
exactly the shape of work you will do once the mock classifier is swapped
for a real model call in later modules.

---

## Quick Reference

| Concept | Syntax | When to use |
|:---|:---|:---|
| List comprehension | `[x for x in items if cond]` | Build a filtered/transformed list in one line |
| Generator | `yield value` | Produce items one at a time, streaming-style |
| Type hint | `def f(x: int) -> str:` | Document and check expected types |
| Dataclass | `@dataclass` | Structured records like documents or results |
| Environment variable | `os.environ.get("KEY")` | Read secrets and config outside source code |
| Async call | `async def` / `await` | Concurrent network-bound calls |
| Specific exception | `except TimeoutError:` | Handle known failures without hiding bugs |
| Mock | `patch("module.function")` | Test logic without a real network call |

---

## Common Mistakes

Using a bare `except Exception:` around an API call hides the real failure
reason and makes debugging production incidents far harder than it needs to
be. The fix is to catch the specific errors you expect, timeouts, rate
limits, authentication failures, and let anything truly unexpected surface.

Assuming every AI provider's API returns the same response shape leads to
broken code the moment you switch models or add a second provider. The fix
is to treat the HTTP request/response pattern as general but always check
the specific provider's documentation for the actual schema.

Hardcoding a single configuration value for every environment causes
subtle bugs, like a production system using a developer's slower timeout
settings. The fix is to read environment-specific values from environment
variables with sensible fallbacks for local development.

Committing a `.env` file to Git is one of the most common real security
incidents in early-career code, and keys pushed to a public repository get
scraped and abused within minutes. The fix is to add `.env` to `.gitignore`
before the first commit, not after.

Writing every function as one long block instead of splitting logic into
modules makes a codebase impossible to navigate once it grows past a single
file. The fix is to separate concerns early, one file for API calls, one
for data models, one for the main entry point.

Building a full list in memory when a generator would do causes real memory
problems once document counts or response sizes grow large. The fix is to
reach for `yield` whenever you are processing items one at a time and do
not need the entire collection in memory at once.

Testing code by making a real network call to a paid AI API turns your test
suite into something slow, flaky, and expensive to run. The fix is to mock
the network call so tests check your logic, not the provider's uptime.

