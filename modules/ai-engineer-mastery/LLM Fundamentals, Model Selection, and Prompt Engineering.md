---
title: "LLM Fundamentals, Model Selection, and Prompt Engineering"
slug: "llm-fundamentals-model-selection-prompting"
tags: "LLM,MODEL-SELECTION,PROMPT-ENGINEERING,CONTEXT-WINDOWS,STRUCTURED-OUTPUT"
description: "Learn how LLMs generate text, select models on capability, cost, latency, and reliability, and design prompts and structured output for production."
primaryKeyword: "llm fundamentals model selection prompt engineering"
---

## Understanding Why This Module Comes Before Everything Else

Your team at Razorpay ships a support bot. It uses GPT-4-class model for every single query, including "what are your business hours." The bill for the first month is 40,000 rupees higher than projected, and half the responses are three paragraphs long when a one-line answer would do.

Nobody misconfigured anything. The team just skipped the step this module covers: understanding what the model is actually doing before deciding which one to call and how to talk to it.

Everything downstream in your AI engineering work - RAG, agents, fine-tuning, evaluation - sits on top of three decisions you make constantly: which model, what prompt, what parameters. Get those wrong and no amount of clever retrieval or agent orchestration fixes it. This module builds that foundation in the order it actually gets used on the job: what an LLM is, how you pick one, how inference works, how the API contract works, and only then, prompting technique.

### Why prompting comes last, not first

Most tutorials open with prompting tricks. That is backwards for an engineer. Prompting is one lever among several, and it is often not the right one. A badly chosen model, or a request format the model was never trained to expect, will not be fixed by a cleverer prompt. Understand the machine first, then learn to talk to it.

---

## Understanding What a Large Language Model Actually Is

A language model is trained to model sequences of **tokens**. For the autoregressive LLMs this module focuses on, the core pretraining objective is next-token prediction: given all the tokens before it, predict what comes next, across trillions of examples pulled from massive amounts of text. Modern LLMs then typically go through additional post-training for instruction following, reasoning, tool use, and safety, which is covered below. Much of what the model appears to "know" - facts, code syntax, reasoning patterns, tone - is a side effect of getting extremely good at that core prediction task.

**Tokens** are the units the model actually processes. Not words, not characters - sub-word chunks from a fixed vocabulary. The word "tokenization" might split into `Token`, `ization`. A rare word might split down to individual characters. A common rough heuristic: for typical English text, one token is often around three-quarters of a word - but this ratio varies significantly by tokenizer, language, code, and text structure, so treat it as a starting estimate, not a universal rule.

> 💡 **Tip:** Every model provider exposes a tokenizer you can test against. Paste a sentence in and look at how it splits - this builds intuition fast, is the most reliable way to measure actual token counts for your text, and explains why prompts in some languages cost more tokens than the same meaning expressed in English.

Two things make up a model: the **weights** (billions of learned numbers) and the **architecture** (almost always a Transformer) that runs those weights to produce output. When people say "GPT-4" or "Claude," they mean a specific set of weights running on a specific architecture.

### How a model goes from text-predictor to assistant

A freshly pretrained model - a **base model** - is primarily optimized to continue token sequences plausibly. It may answer questions or follow some instructions incidentally, since those patterns exist in its training data, but it has not been specifically post-trained to reliably behave like a helpful assistant. Ask it a question and it might answer, or it might just keep writing more questions, because "predict the next token" does not inherently mean "be helpful."

Getting from base model to assistant takes additional post-training stages:

* **Supervised fine-tuning (SFT)** - the model is shown curated examples of good assistant behavior: answering clearly, declining harmful requests, following instructions. This is what teaches it to act like an assistant instead of an autocomplete engine.
* **Preference-based post-training** - human or other preference data is used to make desirable responses more likely. Traditional reinforcement learning from human feedback (RLHF) trains a reward model from human comparisons of response pairs, then optimizes the policy against that reward; newer approaches can use direct preference-optimization methods instead. Either way, this stage helps the model learn judgment calls with no single correct answer, like "is this response too terse or appropriately concise."
* **Reasoning-focused post-training** - some models are further trained to spend additional computation on difficult reasoning tasks, particularly math, logic, and code, where there is a checkable right answer to reward.

> 📌 **Remember:** A base model completes text without reliably following instructions. A post-trained assistant model follows instructions and reflects human preferences. A reasoning-trained model spends extra computation on hard problems, at the cost of more tokens and higher latency. Knowing what stages a model went through tells you what to expect from it before you write a single prompt.

### Why this matters for engineering, not trivia

You do not need to reproduce this training pipeline. You need it to explain behavior you will see constantly: why a cheap, lightly-tuned model sometimes rambles or ignores instructions, why a reasoning model is slower and pricier but more reliable on multi-step logic, and why "just prompt harder" cannot fix a model that was never trained on the behavior you are asking for.

---

## Choosing the Right Model for the Job

Picking a model is an engineering tradeoff, not a leaderboard lookup. The strongest available model is rarely the correct default for a production feature.

### The four dimensions you are actually trading off

Every model choice balances five things, and you cannot maximize all of them at once:

* **Capability** - reasoning depth, language quality, how well it handles ambiguity
* **Latency** - how fast a response comes back
* **Cost** - price per token, input and output counted separately
* **Controllability** - how reliably it follows a requested format, like strict JSON
* **Reliability** - uptime, rate limits, throughput, and regional availability; a model can be brilliant and cheap but useless if it cannot meet your production SLA

A frontier reasoning model wins on capability and loses on latency and cost. A small, fast model wins on latency and cost but may need more careful prompting to stay controllable.

| Task type | Needs a frontier model? |
|:---|:---|
| Casual text generation, drafting | No |
| Customer support replies | Usually no |
| Structured JSON extraction | Usually no |
| Multi-step logical reasoning | Yes |
| Code generation | Depends on complexity |
| Embeddings | Use a dedicated embedding model instead |

Most application features do not need the strongest model on the market. They need the cheapest model that reliably clears the bar for that specific task.

### Closed versus open-weight models

**Closed models** (accessed only through an API, weights never released) trade control for convenience: no infrastructure to manage, frequent capability upgrades, but you are dependent on the provider's uptime, pricing, and data policies.

**Open-weight models** (weights downloadable, self-hostable) trade convenience for control: you can run them on your own infrastructure, which matters for data residency or cost at very high volume, but you take on the operational burden of serving them yourself.

> 📌 **Engineering Decision:** Default to a managed API unless you have a concrete reason to self-host - such as data residency, network isolation, offline requirements, vendor independence, deep model customization, or measured economics at sufficiently high volume. "Measured" is the operative word: a cost comparison based on real numbers, not a hunch that self-hosting must be cheaper.

### Reading a model card before you commit

Before wiring a model into your application, check its model card or documentation for: context window size, whether it supports structured/JSON output natively, whether it supports tool/function calling, its knowledge cutoff date, and published benchmark scores for tasks similar to yours. Skipping this step is how teams discover mid-project that their chosen model has no native JSON mode.

### Model routing: using more than one model at once

Mature production systems rarely call one model for everything. A common pattern is tiering:

    Incoming Request
          |
      Router / Rules
      /      |      \
   Simple  Medium  Complex
     |        |        |
   Cheap    Mid      Strong
   Model    Model    Model

Route the majority of simple requests - FAQ-style questions, basic classification - to a cheap, fast model, once evaluation shows that model actually meets your quality bar for that task. Route ambiguous, high-value, or multi-step requests up to a stronger model. This is not premature optimization; it is usually one of the biggest levers on both cost and latency in a real deployment.

Deciding what counts as "simple enough for the cheap model" is not a one-time guess - it follows a repeatable loop:

    Define the task
          |
    Build an evaluation set
          |
    Test candidate models against it
          |
    Compare quality, latency, and cost
          |
    Choose a model / routing rule
          |
    Monitor in production
          |
    Re-evaluate periodically  ---> back to the top

**Fallback models** are a related pattern: if your primary model's API times out, hits a rate limit, or the provider has an outage, retry against a secondary model rather than failing the request outright.

> **Note:** A fallback is only safe when the secondary model supports the same output schema, tool-calling capabilities, latency budget, and safety constraints as the primary. Falling back to a model that can't produce the format your application expects just trades one failure mode for a different, harder-to-debug one.

> 🔴 **Common Mistake:** Defaulting to the most expensive model available "to be safe," then never measuring whether a cheaper model would have worked, or the reverse - assuming a fixed percentage of traffic can always go to the cheap tier without ever building an evaluation set to check. Start with a mid-tier model, measure quality and cost against real examples, and only upgrade when you have evidence the weaker model is genuinely failing - not just a feeling that it might.

---

## Understanding Inference: How a Response Actually Gets Generated

When you send a request to an LLM, it does not compose the whole answer at once. It generates one token at a time, in a loop:

1. Your full prompt - system instructions, conversation history, user input - is converted to tokens.
2. The model looks at the entire sequence so far and produces a probability distribution over every possible next token.
3. One token is selected from that distribution.
4. Conceptually, that new token becomes part of the growing sequence, and the model uses the full sequence to generate the next token. Production inference engines use techniques like KV caching (below) so previously computed attention states do not need to be recomputed from scratch at every step.
5. This repeats until the model emits a stop signal or hits a length limit.

This is why LLMs have a fixed **context window**: the model's input and generated output must fit within the limits defined by that model and API - system instructions, conversation history, any retrieved documents, and the response being generated, all sharing the same budget. A model with a 128,000 token context window is not promising you 128,000 tokens of "memory" in the human sense; it is telling you the maximum size of everything that can be in view at once.

> 📌 **Engineering Decision:** More context is not automatically better. Include the smallest amount of relevant context that lets the model solve the task. A bloated prompt increases token cost, can increase latency, and can bury the relevant information in noise the model has to sift through. This becomes especially important once you're assembling context from retrieval - covered in the RAG module.

    Context Window (e.g. 128K tokens)
    +--------------------------------------------------+
    | System   | History | User  | <- Response tokens ->|
    | prompt   |         | input |                      |
    +--------------------------------------------------+

> **Note:** Because generation is token-by-token, longer responses take proportionally longer to produce. This is why streaming - sending each token to the user as it is generated, rather than waiting for the full response - is standard practice in production chat and agent interfaces. Without it, a long response feels like the application has frozen.

### Why the first token is slower than the rest

Production inference engines cache the intermediate computation for tokens already processed, so generating the next token does not require reprocessing the entire sequence from scratch. The initial processing of the full input prompt is called the **prefill** phase. Once prefill finishes, the model enters the **decode** phase, generating output tokens one at a time using that cache. Prefill is why there's often a noticeable delay before the very first output token appears - if your application has ever felt like it "hangs" for a moment before streaming starts, this is why.

---

## Working With the Request and Response Pattern

Many LLM APIs expose a conversational, message-based interface - you send a list of structured messages and the model returns the next message in that sequence - though the exact request and response schema differs by provider, and some also expose structured outputs, tool calls, and multimodal inputs beyond this basic shape.

| Role | Purpose |
|:---|:---|
| System | Sets behavior, persona, and constraints |
| User | The human's question or instruction |
| Assistant | The model's own prior responses, for multi-turn context |

The following is a conceptual, chat-style representation of a request:

```json
{
  "messages": [
    { "role": "system", "content": "You are a support assistant for a Zerodha-style trading app. Answer only questions about account setup and order status." },
    { "role": "user", "content": "Why is my order still pending after 10 minutes?" }
  ]
}
```

> **Note:** Under the hood, these role-tagged messages get converted into a single token sequence the model actually reads, often using special formatting tokens the provider handles for you. You do not need to construct this by hand - the API does it - but knowing it happens explains why system, user, and assistant messages all consume tokens from the same context window budget.

This request-response pattern is stateless: the model does not remember your previous call. Every piece of context it needs - including earlier turns of the conversation - has to be resent in the messages list each time. Later modules on memory and sessions build directly on top of this fact.

### Getting structured output back

Applications rarely want free-form prose; they want data they can parse. Most providers support a structured or JSON output mode where you specify a schema, or you can prompt for JSON directly and validate what comes back.

```python
def extract_order_details(raw_message: str) -> dict:
    """
    Sends a support message to the model and asks for structured
    JSON containing the order ID and the customer's issue category.
    Returns a validated dict, or raises if the output doesn't match
    what the application actually needs.
    """
    # System prompt pins the exact schema - without this the model
    # may add extra fields or return prose instead of JSON
    system_prompt = (
        "Extract order_id and issue_category from the message. "
        "Respond with only valid JSON: {\"order_id\": str, \"issue_category\": str}"
    )

    # Prefer the provider's native structured-output/schema mode when
    # available - it enforces the shape at the model interface itself,
    # rather than relying on the model choosing to follow instructions
    response = call_llm(system_prompt, raw_message, temperature=0)
    parsed = json.loads(response)  # will raise if not even valid JSON

    # Even with a schema-enforced response, validate against your own
    # business rules before trusting it - a schema-valid order_id can
    # still be one that doesn't exist in your system
    if not is_known_order_id(parsed["order_id"]):
        raise ValueError(f"Unrecognized order_id: {parsed['order_id']}")
    return parsed
```

> 🔴 **Common Mistake:** Asking for JSON in plain English with no explicit schema or format instruction, then being surprised when the model wraps it in explanatory prose or markdown code fences. Always specify the exact shape you want, and where the provider offers a native structured-output mode, prefer it over prompting alone - then still validate the result against your application's business rules, since schema-valid is not the same as correct.

### Fluency is not the same as factuality

A model can produce a confident, well-formatted, entirely wrong answer. LLMs generate plausible continuations of a sequence; that is not the same guarantee as "every statement produced is true." This matters most in exactly the structured-output pattern above: a response can be valid JSON, match your schema perfectly, and still contain a fabricated order ID or a made-up policy detail.

Production systems handle this with layers outside the model itself: retrieval grounded in real data, tool calls that fetch verified information, deterministic business-logic checks, and evaluation against known-good answers. This is also the seed of the RAG module - retrieval exists specifically because the model's own fluency is not a substitute for actually looking something up.

### Managing tokens, cost, and rate limits

Pricing is per-token, input and output counted separately and usually at different rates. Input tokens are everything sent in - system prompt, conversation history, retrieved documents, and the user's message. Output tokens are just the generated response. A long-running conversation can get expensive even when the user's latest message is short, because every earlier turn in the conversation is resent as input tokens on every single call.

A few habits prevent silent cost blowups:

* Cap `max_tokens` on the response so a runaway generation cannot produce an unexpectedly long, expensive reply.
* Trim or summarize conversation history instead of resending an ever-growing transcript on every call.
* Build retry logic with exponential backoff for rate-limit errors - do not just fail the request on the first `429`.

> ⚠️ **Security:** Never log full prompts or responses containing customer PII to a plaintext file or third-party logging service without checking your data handling policy first. Prompts sent to a managed API may also be subject to the provider's own data retention terms - know what those are before sending sensitive data.

---

## Controlling Output With Temperature and Sampling

**Temperature** controls how much randomness goes into picking the next token from the model's probability distribution.

* Low temperature strongly concentrates probability mass around the most likely tokens, producing more repeatable behavior. Often appropriate for extraction, classification, and structured output - though temperature alone doesn't make a model factual, it only makes its choices more consistent.
* Higher temperature (commonly around 0.7 to 1.0, though ranges vary by provider) samples more broadly across likely tokens. More varied and creative, better for brainstorming or creative writing, worse for anything that needs to be consistent or precise.

> 📌 **Engineering Decision:** Start low (0 to 0.3, where the provider supports it) for anything that feeds into downstream logic - extraction, classification, tool arguments, code generation. Reserve higher temperature for genuinely generative, user-facing creative tasks where variety is the point.

> **Note:** Even at low or zero temperature, LLM output is not guaranteed to be perfectly deterministic across calls, due to floating point arithmetic and how requests get batched on the server side, unless a provider explicitly guarantees determinism. Do not design a system that assumes identical input always produces byte-identical output.

---

## Prompting: The Layer You Reach for Last, Not First

Everything above this section exists so that prompting is not the first tool you reach for. A prompt cannot fix a model that lacks the capability for the task, and it cannot substitute for a context window that is too small for what you are stuffing into it. Prompting is what you do once the model and the request shape are already right.

### Zero-shot versus few-shot

**Zero-shot** prompting asks directly, with no examples: "Classify this support ticket as billing, technical, or account." This works well when the task is simple or the model is strong.

**Few-shot** prompting includes a small number of worked examples in the prompt before the real request:

```text
Classify the ticket category.

Ticket: "I was charged twice for my subscription."
Category: billing

Ticket: "The app crashes when I try to place an order."
Category: technical

Ticket: "I can't remember which email I signed up with."
Category: account

Ticket: "My payment went through but the order still shows pending."
Category:
```

Few-shot examples are most valuable when the task has a specific format or edge cases that are hard to describe in words but easy to demonstrate. They cost tokens on every single call, so use them when zero-shot is genuinely inconsistent, not as a default habit.

### Giving the model room to reason before it answers

For tasks with real multi-step logic - debugging a config, working through a calculation, deciding between several valid-looking options - models are generally more reliable when the problem is broken into sub-steps rather than answered in one jump: identify what's known, rule out inconsistent possibilities, then commit to a conclusion. This is a general engineering behavior, the same way you'd want a junior engineer to work through a diagnosis methodically rather than guess.

Some models are specifically post-trained to spend additional computation on difficult reasoning tasks, and expose a controllable reasoning-effort setting rather than needing to be asked to "think step by step" in the prompt at all - for these, structured decomposition happens internally regardless of how you phrase the request. For older or non-reasoning models, explicitly prompting for structured decomposition still helps. Either way, applications should generally ask for a concise final conclusion rather than relying on exposing the model's full private reasoning trace to the end user.

```text
A user's order shows "payment successful" but "order pending" for 15 minutes.
Analyze the possible causes systematically:
1. Identify what "payment successful" but "order pending" implies about
   which system component is stalled.
2. Eliminate causes that would produce a different symptom.
3. Rank the remaining causes.
4. Give the most likely cause and the next diagnostic step.

Return only the diagnosis and recommended next step.
```

> 📌 **Remember:** Whether a model does structured decomposition automatically through a reasoning mode, or needs it spelled out in the prompt, depends entirely on which model you picked back in the model-selection step. This is exactly why model selection comes before prompting technique in this module, not after.

### System prompts: setting the frame once

The system message sets behavior that should hold for the entire interaction: persona, scope, constraints, output format. Keep it specific and testable.

```text
You are a support assistant for a Swiggy-style food delivery app.
Only answer questions about order status, refunds, and delivery time.
If asked anything outside this scope, say you can only help with
delivery-related questions and suggest contacting general support.
Never guess an order status - only state what tools return to you.
```

A vague system prompt like "be helpful and polite" gives the model almost nothing to enforce. A specific one, with explicit scope and explicit refusal behavior, is something you can actually test against.

> ⚠️ **Security:** A system prompt is an instruction, not a security boundary. A sufficiently determined user can sometimes get a model to ignore or contradict its system prompt. Authorization, access control, tool permissions, and data filtering must be enforced by application code and infrastructure - never assume the system prompt alone is what's keeping a user from an action or a piece of data they shouldn't have.

---

## Seeing the Full Picture: Where This Fits in the System You're Building

Every module after this one leans on something taught here. Retrieval-augmented generation depends on understanding the context window, because retrieved chunks compete for the same token budget as everything else - and RAG does not increase the model's intrinsic knowledge, it supplies additional information into the model's current context. That distinction matters because a model's attention mechanism, which lets it weigh and connect information across its current input, is not persistent memory: it can only use what's actually present in the context window right now. Persistent memory requires deliberately storing and retrieving information outside that window, which is what the sessions and memory module covers.

Agent tool calling depends on the request-response pattern, because a tool call is just structured output the model was trained to produce. Evaluation depends on knowing that output is not fully deterministic, because a scoring pipeline that assumes identical input always gives identical output will produce false regressions.

Model selection is not a one-time decision either. As your application's traffic and requirements change, revisit the choice using the evaluate-route-monitor loop above: a model that was the right tradeoff at prototype stage may not be the right one once you have real cost and latency data from production.

---

## Hands-On Lab: Model and Prompting Fundamentals

1. Set up API access to at least two different models - for example, one lightweight/fast model and one stronger reasoning-capable model.

```bash
## Create an isolated environment before installing anything
python -m venv llm-env
source llm-env/bin/activate   ## Windows: llm-env\Scripts\activate

## Install the SDK for whichever provider you're using
pip install openai   ## swap for your provider's package
```

> **Note:** If your system Python is externally managed and blocks `pip install` outside a virtual environment, use the venv steps above rather than reaching for `--break-system-packages` as a default - that flag is an exception for specific constrained setups, not a standard install habit.

2. Write a small benchmark script that sends the same structured-extraction task to both models and records accuracy, latency, and estimated cost.

```python
import time

def benchmark_model(model_name: str, prompt: str, expected: dict,
                     price_per_1k_input: float, price_per_1k_output: float) -> dict:
    """
    Sends a single extraction prompt to the given model, times the
    response, checks whether the parsed JSON matches expected output,
    and estimates cost from the token usage the API returns.
    """
    start = time.time()
    response = call_llm(model=model_name, prompt=prompt, temperature=0)
    elapsed = time.time() - start

    try:
        parsed = json.loads(response.text)
        correct = parsed == expected
    except json.JSONDecodeError:
        correct = False  # model didn't return valid JSON at all

    # Token usage is returned by most provider APIs alongside the response -
    # check your provider's SDK for the exact field names
    input_cost = (response.usage.input_tokens / 1000) * price_per_1k_input
    output_cost = (response.usage.output_tokens / 1000) * price_per_1k_output

    return {
        "model": model_name,
        "latency_sec": elapsed,
        "estimated_cost": round(input_cost + output_cost, 5),
        "correct": correct,
    }
```

Run this across 10 realistic support tickets per model and compare the results.

3. Write a system prompt for a Swiggy-style delivery support bot. Test it against five off-topic questions (for example, "what's the weather like") and confirm it stays in scope every time.

4. Take one extraction task and compare zero-shot versus few-shot accuracy across 10 inputs. Note where few-shot actually changed the outcome and where it made no difference - that difference is the signal for when few-shot is worth its token cost.

5. Validation: your benchmark script should print an illustrative results table like the one below, and your system prompt should correctly decline all five off-topic test questions.

```text
model              latency_sec   estimated_cost   correct
fast-model         0.8           0.00021          True
strong-model       1.9           0.00184          True
```

Replace `fast-model` and `strong-model` with whichever current models you're actually testing from your chosen provider. Your real latency, cost, and accuracy numbers will vary by provider, region, and workload - the table above shows the shape of the result, not a target to match.

---

## Quick Reference

| Concept | Rule of thumb |
|:---|:---|
| Token size | ~0.75 English words per token as a rough estimate; measure actual usage with your tokenizer |
| Temperature for extraction/classification | Start low, often 0-0.3 where supported |
| Temperature for creative generation | Experiment higher, commonly ~0.7-1.0 where supported |
| Model tiering | Route the majority of simple traffic to a cheap model once evaluation confirms it clears the quality bar; reserve strong models for hard or high-value cases |
| Structured output | Use native JSON/schema mode over prompt-only JSON when available |
| Reasoning tasks | Prefer a reasoning-capable model, or explicitly ask for step-by-step work |
| Self-hosting | Default to managed API; self-host only for a concrete reason - residency, isolation, offline use, vendor independence, or measured cost at scale |

### Common Mistakes

A common first mistake is letting conversation history grow without bound across a long session, which silently inflates cost on every single call since the entire history gets resent each time; the fix is trimming or summarizing older turns before they pile up. Another frequent issue is asking for JSON with no explicit schema, then treating the model's inconsistent formatting as a model quality problem when it is actually a prompt specificity problem - always state the exact shape you want, or use the provider's structured output mode. Teams also commonly set temperature high on tasks that feed into other logic, like extraction or tool argument generation, and then wonder why the same input produces different results across runs; keep temperature low anywhere downstream code depends on consistency. It is just as common to trust a confident-sounding response without any verification step, forgetting that fluency and correctness are two different things a model can produce independently of each other. Finally, teams frequently skip retry and backoff logic entirely, so a single rate-limit error takes down a request that a short retry would have recovered, which becomes a real reliability problem the moment traffic increases.

