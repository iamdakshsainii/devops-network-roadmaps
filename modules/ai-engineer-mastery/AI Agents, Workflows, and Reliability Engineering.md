---
title: "AI Agents, Workflows, and Reliability Engineering"
slug: "ai-agents-workflows-reliability"
tags: "AI-AGENTS,FUNCTION-CALLING,LANGGRAPH,MCP,AGENT-RELIABILITY"
description: "Build reliable AI agents with function calling, agent state, LangGraph, MCP, and production guardrails: retries, step limits, checkpointing, approval."
primaryKeyword: "AI agent reliability engineering"
---

## Understanding Why Agent Reliability Matters as Much as Agent Intelligence

An agent processing refund requests for a PhonePe-style payments app gets a slightly
ambiguous transaction ID. Instead of asking for clarification, it calls the refund tool,
gets an error, calls it again with a guess at the correct ID, gets another error, and
tries again. And again. Forty-three tool calls later, someone notices the bill for that
one support ticket costs more than the refund itself, and three of those attempted calls
actually went through, because nobody built in a check for whether the same refund had
already been issued.

Nothing about this agent was unintelligent. The underlying model reasoned reasonably well
at every single step. What was missing was engineering: a limit on how many times it
could retry, a check for whether an action had already succeeded before trying it again,
and a point at which an uncertain action should have stopped and asked a human instead of
guessing.

This is the central lesson of this module. A capable model is necessary but not
sufficient to build a production agent. Many production agent failures are not primarily
model-intelligence failures. They come from missing guardrails, unreliable tools, poor
state handling, or uncontrolled execution, and the gap between an agent that works in a
demo and one that survives contact with real users is often determined as much by
reliability engineering as by model capability.

> 📌 **Remember:** A production agent failure is often caused by a missing guardrail
> rather than poor reasoning: no retry limit, no idempotency check, no human checkpoint,
> or no mechanism for recovering state.

### What makes an agent different from a regular LLM call

As covered in the LLM Fundamentals module, a single prompt-response call takes one
question and returns one answer. An **AI agent** is a system where the model can take an
action, observe the result of that action, and decide what to do next based on that
result, repeating this cycle until the task is done. The model is not just answering, it
is deciding what to do, checking what happened, and adjusting.

This loop is often called **ReAct**, short for Reason and Act, in the research
literature. ReAct is one important agent pattern, reasoning about the next action, taking
that action, observing the result, and continuing from the new information. It is a
pattern, not a synonym for every agent architecture. Frameworks such as LangGraph,
covered later in this module, can implement a ReAct-style loop, but they are not limited
to it, the same graph structure can just as easily represent a deterministic workflow, a
branching decision tree, an approval pause, or a fixed retry sequence.

    Reason: what should I do next given the goal and what I know so far?
                    |
                    v
    Act: call a tool (check balance, issue refund, send message)
                    |
                    v
    Observe: what did the tool actually return?
                    |
                    v
        (loop back to Reason, or stop if the task is done)

This diagram sits directly beneath the explanation above, showing the same three-step
cycle described in words: reasoning about the next action, acting on it through a tool,
and observing the real result before deciding whether to continue or stop.

An agent's **trajectory** is the ordered sequence of decisions, tool calls, observations,
and state transitions produced during one run. That term reappears later in this module
around logging, and again in the Evaluation module, so it is worth fixing now: a
trajectory is not the final answer, it is the entire path the agent took to get there.

### Deterministic workflows vs autonomous agents

Not every AI-powered feature needs full agent autonomy, and defaulting to maximum
autonomy is a common source of unreliability. A **deterministic workflow** is a fixed
sequence of steps you define in code, where an LLM call might handle one or two steps
inside that sequence, but the overall path is not decided by the model at runtime. An
**autonomous agent** decides its own sequence of actions based on the situation, which is
more flexible but harder to predict and harder to test.

Most production systems need less autonomy than a demo suggests. If you already know the
steps a task requires, checking a policy document, then checking an account status, then
issuing a refund, hardcode that sequence and use the LLM only for the specific judgment
calls inside it. Reserve full agent autonomy for tasks where the correct sequence of
steps genuinely cannot be known in advance.

> 📌 **Engineering Decision:** Default to a deterministic workflow with the LLM handling
> only the steps that genuinely require judgment. Move to a fully autonomous agent only
> once you can show a fixed sequence cannot handle the variation the task actually
> requires.

### Three kinds of failure an agent system can have

Before going further, it helps to separate three failure categories this module will keep
returning to, because each one is fixed differently.

A **model failure** is the model itself choosing wrong given correct, well designed
tools, the wrong tool, wrong arguments, an incorrect decision given the information it
had. A **tool or infrastructure failure** is something breaking outside the model's
control, a timeout, a rate limit, a malformed response, a network drop. A **control
failure** is neither of those, it is the absence of a guardrail around the loop itself, no
step limit, no approval gate, no idempotency check, no way to recover lost state.

| Failure Type | Example | Fixed By |
|:---|:---|:---|
| Model failure | Wrong tool selected given clear options | Better tool design, evaluation |
| Tool/infrastructure failure | Timeout, rate limit, malformed response | Retry, backoff, timeout handling |
| Control failure | Infinite loop, no approval, duplicate action | Limits, idempotency, approval, state design |

Nearly everything in this module maps to fixing one of these three categories, and
recognizing which one you are looking at is usually the fastest way to diagnose a real
agent failure. Worth flagging now, because the next section will complicate it slightly:
a lot of what looks like a model failure, the model "picking the wrong tool," actually
traces back to a design decision on your side, not a limitation of the model's reasoning.

---

## Designing Tools for Reliable Function Calling

An agent is only as reliable as the tools it can call. Many agent failures that look like
"the model got confused" can actually originate in poor tool design: ambiguous tool
boundaries, overlapping responsibilities, weak descriptions, or unclear parameter
schemas. Better tool design reduces the number of decisions the model has to infer
incorrectly, and this section is where most of those problems are prevented before they
ever reach the model.

### How function calling actually works

**Function calling** is the mechanism by which a model can request that a specific
function be run, with specific arguments, instead of just generating text. The model does
not execute the function itself, it returns a structured request, your application
validates and runs the actual function, and the result is fed back to the model as the
next piece of context in the conversation.

    User
      |
      v
    Agent application
      |
      v
    LLM reasons about the next step
      |
      v
    LLM returns a structured tool call request
      |
      v
    Application validates the call  <- this step is easy to skip, and shouldn't be
      |
      v
    Tool executes
      |
      v
    Structured result returned to the LLM

That validation step deserves its own emphasis. A model returning a syntactically valid
tool call is not the same thing as that call being safe or authorized to run. A model
producing `{"transaction_id": "TXN123", "reason": "customer requested"}` for
`issue_refund` does not mean your application should execute it without question. Before
a side-effecting tool actually runs, the request should pass through schema validation,
authorization, any relevant business-rule checks, and an idempotency check, in that
order, not straight from model output to execution.

> 📌 **Remember:** Never treat a model's tool selection as authorization. The application,
> not the model, is responsible for independently enforcing permissions, business rules,
> and safety constraints before executing a side-effecting tool.

```python
refund_tool_schema = {
    "name": "issue_refund",
    "description": (
        "Issues a refund for a completed transaction. Use this only after "
        "confirming the transaction exists and has not already been refunded. "
        "Do not use this to check refund eligibility, use check_refund_eligibility for that."
    ),
    "parameters": {
        "type": "object",
        "properties": {
            "transaction_id": {
                "type": "string",
                "description": "The exact transaction ID, format TXN followed by 12 digits."
            },
            "reason": {
                "type": "string",
                "description": "Short reason for the refund, shown in the audit log."
            }
        },
        "required": ["transaction_id", "reason"]
    }
}
```

> **Note:** The `description` field is not documentation for a human reading the code, it
> is the primary signal the model uses to decide when and how to call this tool. A vague
> description like "handles refunds" gives the model far less to work with than one that
> states exactly when to use it and when not to.

### Why narrow, well-described tools beat broad, vague ones

A tool named `handle_transaction` that can check status, issue refunds, and send
notifications depending on which arguments you pass it is harder for a model to use
correctly than three separate tools, each doing exactly one thing. When tool
responsibilities overlap or a single tool tries to do too much, the model has to guess
which mode you meant, and it will sometimes guess wrong.

* Give each tool one clear responsibility, not several bundled behind a mode flag.
* Write the description to say explicitly when to use this tool and, where relevant, when
  not to, pointing at the correct tool instead.
* Keep parameter names literal and specific, `transaction_id` rather than `id`, so the
  model does not have to infer what an ambiguous field is supposed to contain.

> 🔴 **Common Mistake:** Two tools with overlapping responsibilities and similar
> descriptions, for example a `refund_transaction` tool and a `reverse_payment` tool that
> both technically do the same thing. The model picks inconsistently between them because
> nothing in either description tells it which one is correct for a given situation. The
> fix: merge overlapping tools into one, or make the descriptions mutually exclusive about
> when each applies.

### Structured tool outputs and schema validation

A tool call is only half of the reliability picture. What the tool returns also needs
structure, and that structure needs to be validated before your system trusts it,
especially before feeding it back into the next reasoning step.

```python
from pydantic import BaseModel, ValidationError

class RefundResult(BaseModel):
    """
    Defines the exact shape a refund tool result must have. Validating
    against this before returning the result to the agent catches a
    malformed or unexpected response before it corrupts the next step
    of the reasoning loop.
    """
    success: bool
    refund_id: str | None
    amount: float
    already_refunded: bool

def issue_refund(transaction_id, reason):
    raw_result = payments_api.refund(transaction_id, reason)
    try:
        # Validate the raw API response against the expected schema before
        # it is trusted anywhere else in the agent loop
        return RefundResult(**raw_result).model_dump()
    except ValidationError as e:
        # A malformed result should surface as a clear tool error, not
        # silently pass through and confuse the next reasoning step
        return {"success": False, "error": f"Malformed tool response: {e}"}
```

> **Note:** `already_refunded` is deliberately part of the schema, not an afterthought.
> As covered later in this module, checking whether an action already happened before
> retrying it is the core idea behind idempotency, and that check only works if the tool
> result actually reports it.

### Eligibility is not authorization

For a scenario like this refund tool, confirming a transaction is eligible for a refund
and confirming this specific request is authorized to proceed are two separate checks,
and it is worth not collapsing them into one. `check_refund_eligibility` answers "does
policy allow a refund here at all." A separate authorization step answers "is this
specific agent, in this specific context, permitted to actually issue it, and does it
need human sign-off first." The full sequence for a side-effecting action like this looks
like eligibility check, then authorization, then a check for whether approval is required,
then an idempotency check, only then execution. Approval and idempotency are both covered
in full later in this module, they are introduced here because this is where they fit
into the request path.

### Tool permissions and least privilege

Reliability is not only about preventing accidental loops or bad retries, it is also
about limiting what an agent is capable of doing in the first place. An agent should
never receive every tool the wider application has available, only the ones its specific
task actually requires.

```
Support Agent Toolset
├── get_transaction_status        allowed
├── check_refund_eligibility      allowed
├── issue_refund                  allowed, routed through approval
├── delete_account                not exposed to this agent
├── modify_payment_credentials    not exposed to this agent
└── admin_database_query          not exposed to this agent
```

Enforce this in application code, at the layer that decides which tool definitions get
sent to the model in the first place, and again at execution time. Never rely on the
system prompt alone, an instruction telling the model "you are not allowed to delete
accounts" is not a security boundary, it is a suggestion the model may fail to follow. If
a tool should never be called by a given agent, do not give that agent the ability to call
it at all.

---

## Designing Agent State Before You Orchestrate Anything

Tool calling, then state, then orchestration, then validation, then reliability, in that
order, is the real engineering focus of building an agent. State comes right after tool
calling for a reason: before you can meaningfully orchestrate a loop, checkpoint it, or
add limits to it, you need to know exactly what information that loop is carrying at
every step.

### What actually belongs in agent state

**Agent state** is the complete set of information the agent carries forward from one
step of the loop to the next, everything it needs to decide what to do next without
re-deriving it from scratch each time.

```
Agent State
├── goal                  the task the agent is trying to complete
├── conversation_context  relevant history so far
├── tool_calls            the sequence of actions taken
├── tool_results          what each action actually returned
├── step_count            completed reason-act loop iterations
├── tool_attempt_count     individual tool execution attempts this step
├── retry_count           retries for the current logical operation
├── pending_approval      whether a high-risk action is awaiting human sign-off
├── task_status           in_progress, complete, blocked, or failed
└── error_state           the most recent error, if any, and its type
```

Notice `step_count`, `tool_attempt_count`, and `retry_count` are listed separately rather
than folded into one number. This distinction matters more than it looks: `step_count` is
completed agent loop iterations, one reason-act-observe cycle. `tool_attempt_count` is how
many times a tool was actually invoked, which can be higher than the step count if a
single step retries internally. `retry_count` tracks retries specifically for the current
logical operation, covered in full in the reliability section later in this module. If you
collapse these into a single counter, a hard step limit and a retry limit end up fighting
over the same number, and neither one does its job cleanly.

Not everything belongs in state. Raw, unstructured internal reasoning text is usually not
something you want carried forward as state to be inspected or branched on, that belongs
in a log, covered later in this module, not in the state object the graph reasons over.
Large binary content, full document text that was only needed for one step, or anything
that can be cheaply re-fetched when needed is also usually better left out of state and
referenced instead.

Whether a given piece of state should be treated as append-only, like `tool_calls`
growing with each step, or replaced outright, like `task_status` changing from
`in_progress` to `complete`, is a decision worth making explicitly for each field rather
than leaving to convention. Getting this wrong is a common source of bugs where a later
step overwrites information an earlier step still needed.

> 📌 **Remember:** Good checkpointing, covered later in this module, only works as well as
> the state design underneath it. A checkpoint saves whatever is in state, if state is
> missing something the agent needs to resume correctly, the checkpoint will not fix that.

### Why explicit state design pays off before orchestration

Once state is designed deliberately, the orchestration layer covered next has a clear
contract to work against, rather than an implicit, ad hoc bag of variables that grows
however each step happens to need it. This is what makes the difference between an agent
loop you can reason about and test, and one where every change risks breaking something
elsewhere in a hidden way.

---

## Building Agent Orchestration with LangGraph

With tools designed and state defined, you need a way to run the reason-act-observe loop
with explicit control over transitions and error handling, rather than an unstructured
while loop that is hard to test or reason about.

### Why explicit control matters more than framework choice

**LangGraph** models an agent as a graph: nodes represent steps, edges represent
transitions between them, and state is passed explicitly between nodes rather than
implicitly hidden inside a loop. This matters because it makes the agent's behavior
inspectable and testable, you can look at the graph and know every possible path the
agent can take, rather than trusting that a free-form loop will behave correctly. As
covered above, LangGraph is a general graph-based orchestration approach, capable of
representing a ReAct-style loop but not limited to it.

> **Note:** The code below is an illustrative pattern showing how a typed state schema
> and explicit conditional transitions fit together in a graph-based orchestrator.
> LangGraph's exact API surface changes across versions, treat the pattern as the lesson,
> and check current LangGraph documentation for the exact syntax at the time you build.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, END

class AgentState(TypedDict):
    """
    A typed contract for what this agent carries between steps, following
    the state design covered earlier in this module. Declaring this
    explicitly, instead of passing a raw dict, catches a missing or
    mistyped field at development time rather than deep inside a run.
    step_count is incremented exactly once per completed reason-act cycle,
    inside act_node below, so it always means "completed cycles", not
    "tool calls attempted" if a retry happens inside a single cycle.
    task_complete is set explicitly by check_completion_node below, it is
    never inferred implicitly from a tool result alone.
    """
    goal: str
    step_count: int
    max_steps: int
    next_action: dict | None
    last_result: dict | None
    task_complete: bool

def reason_node(state: AgentState) -> AgentState:
    # Decide the next action based on current state and the goal
    next_action = decide_next_step(state)
    return {**state, "next_action": next_action}

def act_node(state: AgentState) -> AgentState:
    # Execute the chosen tool and record the result in state.
    # step_count increments here, once per completed cycle through this
    # node, regardless of how many retries happened inside execute_tool.
    result = execute_tool(state["next_action"])
    return {**state, "last_result": result, "step_count": state["step_count"] + 1}

def check_completion_node(state: AgentState) -> AgentState:
    # Explicit node whose only job is deciding whether the goal is met.
    # task_complete is never set anywhere else, this is the single place
    # that owns it, which is what makes should_continue's condition below
    # actually reachable and testable in isolation.
    is_done = evaluate_goal_completion(state["goal"], state["last_result"])
    return {**state, "task_complete": is_done}

def should_continue(state: AgentState) -> str:
    # Explicit stopping conditions, not left to the model to decide alone
    if state["step_count"] >= state["max_steps"]:
        return "stop"
    if state["last_result"] and state["last_result"].get("success") and state["task_complete"]:
        return "stop"
    return "continue"

graph = StateGraph(AgentState)
graph.add_node("reason", reason_node)
graph.add_node("act", act_node)
graph.add_node("check_completion", check_completion_node)
graph.add_edge("act", "check_completion")
graph.add_conditional_edges("check_completion", should_continue, {"continue": "reason", "stop": END})
graph.set_entry_point("reason")
```

> **Note:** `should_continue` is where a hard step limit lives directly in the graph
> structure, not as an afterthought bolted onto the model's own judgment. This is one of
> the reliability guardrails covered in full later in this module, introduced here
> because the graph structure is exactly where it belongs. Notice it reads `max_steps`
> straight out of the typed state defined above, this is the payoff of designing state
> explicitly before writing the orchestration layer. Giving completion detection its own
> node, rather than leaving `task_complete` to be set implicitly somewhere inside
> `act_node`, means you can test "did the agent correctly recognize the goal was met" as
> its own unit, separately from "did the tool call succeed."

### When to add a second agent, and when not to

**CrewAI** and similar frameworks coordinate multiple specialized agents working
together, for example one agent that researches and another that writes. This adds real
complexity: more moving parts, more places for a handoff to fail, and a much harder
system to debug when something goes wrong.

> 📌 **Engineering Decision:** Start with a single agent, a small toolset, and reliability
> guardrails from day one. Move to multiple agents only once you can demonstrate, not
> assume, that a single agent genuinely cannot handle the task's variation or scope.

Most tasks that seem to need multiple specialized agents actually need one agent with
better tool design and a clearer prompt. Reach for multi-agent orchestration only after a
single well-built agent has actually been tried and shown to fall short, not as a default
starting architecture.

---

## Connecting Agents to Tools via the Model Context Protocol

So far, tools have been functions defined directly inside your codebase. The **Model
Context Protocol**, or **MCP**, standardizes how an agent connects to tools that live
outside its own codebase, in a separate service, without needing custom integration code
for each one.

### MCP architecture at a working level

MCP defines a host-client-server architecture. A **host** is the application the user
interacts with, your agent application. A **client** lives inside the host and manages
the connection to one MCP server. A **server** exposes capabilities to that client, most
commonly **tools**, functions the agent can call, but a server can also expose resources
and prompts as additional capability types. The host can connect to several servers at
once through separate clients, each one exposing a different set of tools.

    Host (your agent app)
       |
       +-- Client A --- Server A (internal HR tools)
       |
       +-- Client B --- Server B (payments tools)

This diagram follows the role definitions above: one host application, multiple clients,
each client connected to one independent server that exposes its own set of capabilities,
so an agent can draw on tools from several separate systems without custom glue code for
each.

The practical benefit is that a tool built as an MCP server can be reused across any MCP
compatible agent, and a team can build and own their own server independently of the
agent application that ends up calling it.

> ⚠️ **Security:** MCP standardizes tool connectivity, it does not automatically make a
> tool safe, authorized, idempotent, or reliable. Connecting to an MCP server is not a
> substitute for the schema validation, authorization, least-privilege access, timeout
> handling, retry logic, and approval gates covered throughout this module. Every one of
> those controls still needs to exist around an MCP tool call, exactly as it would around
> a tool defined directly in your own codebase.

### Building a simple MCP server

> **Note:** This is an illustrative MCP server pattern. Conceptually, an MCP server needs
> to expose a mechanism for capability discovery and a mechanism for tool invocation, the
> exact SDK method names, signatures, and interfaces vary by MCP implementation and
> version, so check current MCP documentation for the exact syntax at build time.

```python
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("refund-tools")

@server.list_tools()
async def list_tools():
    # Advertises available tools to any connected client, using the same
    # kind of clear, specific description covered earlier in this module
    return [
        Tool(
            name="check_refund_eligibility",
            description="Checks whether a transaction is eligible for refund based on policy rules.",
            inputSchema={
                "type": "object",
                "properties": {"transaction_id": {"type": "string"}},
                "required": ["transaction_id"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name, arguments):
    if name == "check_refund_eligibility":
        eligible = check_eligibility(arguments["transaction_id"])
        return [TextContent(type="text", text=str(eligible))]
    raise ValueError(f"Unknown tool: {name}")
```

> **Note:** In this SDK, discovery and invocation happen to be named `list_tools` and
> `call_tool`, one to advertise what the server can do, one to actually do it. A
> connecting agent calls the discovery method first to learn available capabilities
> before ever invoking one.

---

## Engineering Agent Reliability: Retries, Idempotency, and Timeouts

This section and the two that follow are the heart of this module. Tool design and state
make an agent capable and inspectable. What follows is what makes it survivable in
production, mostly by addressing the tool/infrastructure and control failure categories
introduced earlier.

### Retries need a limit and a backoff, not infinite persistence

A tool call can fail for reasons that have nothing to do with the agent's reasoning, a
network blip, a rate limit, a momentarily overloaded downstream service, a tool or
infrastructure failure rather than a model failure. Retrying a failed call is reasonable.
Retrying it forever, or retrying it instantly in a tight loop, is how a transient blip
turns into a cascading failure.

```python
import time

def call_with_retry(tool_fn, args, max_retries=3, base_delay=1.0):
    """
    Retries a tool call up to max_retries times with exponential backoff.
    Stops immediately on a non-retryable error, only retries on failures
    that are plausibly transient, such as timeouts or rate limits.
    """
    for attempt in range(max_retries):
        try:
            return tool_fn(**args)
        except (TimeoutError, RateLimitError) as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(base_delay * (2 ** attempt))  # exponential backoff
        except ValidationError:
            raise  # not a transient failure, retrying will not help
    raise RuntimeError("Retry loop exited without returning or raising")
```

> **Note:** The `except` clauses deliberately separate transient failures, worth
> retrying, from failures like a validation error, which will happen again identically no
> matter how many times you retry. Retrying a non-transient failure just wastes time and
> money without changing the outcome.

### A timeout does not tell you what actually happened

There is a sharper point buried inside the retry logic above, worth pulling out on its
own because it is exactly what caused the failure in this module's opening scenario. A
timeout tells you that you did not receive a response in time. It does not tell you
whether the operation itself failed, succeeded, or is still in progress somewhere
downstream. For a side-effecting call like `POST /issue-refund` or `POST /charge-card`,
blindly retrying after a timeout risks running the operation a second time when the first
attempt actually went through, the server just never told you.

    Request sent
         |
         v
    Timeout, no response received
         |
         v
    Did the operation actually happen? -> unknown
         |
         v
    Check status, or retry using an idempotency key
         |
         v
    Only now is a retry safe

The rule that follows from this: retry a side-effecting operation only when it is
idempotent, covered next, or when the system gives you a way to check whether the
original attempt actually succeeded before you try again. Retrying blindly on the
assumption that a timeout means "nothing happened" is exactly how the opening scenario's
duplicate refund occurred.

### Idempotency: making retries safe

**Idempotency** means that repeating the same operation, using the same idempotency
identity, does not create additional unintended side effects, whether the underlying
request runs once or several times. This is a slightly more precise statement than saying
the result is identical every time, an idempotent API commonly returns the original
resource or result on a duplicate request rather than literally repeating the action, the
guarantee is about side effects, not necessarily about the response being byte-for-byte
the same.

The standard way to achieve this is an idempotency key: a unique identifier attached to a
specific attempt, so the receiving system can recognize a duplicate and return the
original result instead of repeating the action.

A critical detail worth being precise about: the idempotency key represents the logical
operation, not any single HTTP attempt underneath it. One logical refund can span several
network-level attempts, and every one of those attempts must reuse the same key.

    Logical refund attempt (key generated once, here)
            |
            +-- HTTP attempt #1 -> timeout
            |        (retry, same key)
            |
            +-- HTTP attempt #2 -> rate limited
            |        (retry, same key)
            |
            +-- HTTP attempt #3 -> success, key stored by payments API

```python
def issue_refund_idempotent(transaction_id, reason, idempotency_key):
    """
    idempotency_key should be generated once per logical refund attempt,
    not regenerated on every retry. The payments API is expected to store
    keys it has already processed and return the original result for a
    duplicate key rather than issuing a second refund.
    """
    return payments_api.refund(
        transaction_id=transaction_id,
        reason=reason,
        idempotency_key=idempotency_key
    )
```

> 🔴 **Common Mistake:** Generating a new idempotency key on every retry attempt instead
> of reusing one key for the whole logical attempt. This defeats the entire purpose, the
> downstream system sees each retry as a brand new request and processes it again. The
> fix: generate the key once before the first attempt, and pass that same key into every
> retry of that same logical action.

### Timeout, cancellation, cost, and concurrency as separate ceilings

It is worth being precise about which limit protects against which failure, because they
are easy to blur together but do different jobs. A **timeout** bounds how long a single
tool call is allowed to run before it is treated as failed. **Cancellation** is the
mechanism for stopping an entire agent run cleanly if it exceeds a maximum allowed
duration, not just a maximum step count, so it does not keep consuming resources
indefinitely in the background. A **cost ceiling** bounds monetary exposure directly,
tracked per run and checked before every new action, which is a different thing from
either of the above: a handful of steps that each call an expensive external API or
trigger a costly real-world action can still add up to an unacceptable bill even while
comfortably inside a generous step count and well within any timeout. A **concurrency
limit** bounds how many tool calls, or how many agent runs, are allowed to execute in
parallel, an agent can technically stay within its step limit while still launching
several expensive operations at once if nothing bounds parallel execution.

| Limit | What It Bounds |
|:---|:---|
| Timeout | How long one tool call is allowed to run |
| Cancellation | How long an entire agent run is allowed to continue |
| Step limit | How many reasoning-action cycles are allowed |
| Cost ceiling | How much money a run is allowed to spend |
| Concurrency limit | How many operations run in parallel at once |

A tool call, or an entire agent run, that never returns and is never cancelled is
functionally as bad as one that errors outright, the difference is that a hung request
also silently consumes resources indefinitely. Every tool call needs an explicit timeout,
and every agent run needs its own cancellation path independent of step counting.

---

## Preventing Runaway Agents: Loop Detection and Step Limits

Retries and idempotency guard against a single action going wrong. This section guards
against the agent as a whole going wrong, deciding to keep acting when it should stop,
squarely a control failure.

### Hard step limits

The single most important guardrail in this entire module is also the simplest: a hard
maximum on how many completed reasoning-action cycles an agent is allowed to run before
it is forced to stop, regardless of whether it believes the task is complete. This was
already shown living directly in the `should_continue` function earlier in this module,
reading `max_steps` straight from the typed agent state, and it deserves to be treated as
non-negotiable for anything reaching production.

> 🔴 **Common Mistake:** No max-step limit, letting a confused agent loop indefinitely
> when it keeps making a small variation of the same failing call, believing each attempt
> might succeed. The fix: set a hard step limit low enough to catch runaway behavior
> quickly, and treat hitting that limit as a failure state that gets logged and
> investigated, not silently ignored.

### Loop detection

A step limit catches an agent that never stops. **Loop detection** catches a narrower and
sneakier problem: an agent that keeps repeating the same action, or a small rotating set
of actions, without making real progress, well before it would hit a generous step limit.

```python
import json

def detect_loop(action_history, window=4):
    """
    A simplified teaching implementation of loop detection, not a
    production-ready one. Flags a likely loop if the same tool has been
    called with the same arguments more than once within the last `window`
    actions. json.dumps with sort_keys canonicalizes nested arguments
    (dicts, lists) into a comparable string, which a plain tuple-of-items
    approach cannot handle for anything beyond flat key-value arguments.
    """
    recent = action_history[-window:]
    seen = set()
    for action in recent:
        key = (action["tool"], json.dumps(action["args"], sort_keys=True))
        if key in seen:
            return True
        seen.add(key)
    return False
```

> **Note:** This exact-repetition check has a real blind spot worth naming: it only
> catches an identical action recurring, not a semantic loop where the agent alternates
> between two or more different-looking actions that still make no real progress, for
> example `check_status(TXN1)` followed by `get_details(TXN1)` followed by
> `check_status(TXN1)` again, no single action repeats back to back, so this function
> would miss it. Production loop detection typically combines several signals: exact
> action repetition like the check above, repeated state hashes across steps, repeated
> tool-error patterns, a lack of measurable progress toward the goal over a window of
> steps, and trajectory similarity against known-bad past runs. Treat `detect_loop` here
> as the simplest useful signal to start with, not the complete picture.

---

## Adding Checkpointing and Human-in-the-Loop Approval

An agent that fails partway through a multi-step task should not have to start over from
nothing, and an agent about to take a high-risk, hard-to-reverse action should not be
trusted to make that call entirely on its own.

### Checkpointing and state persistence

**Checkpointing** means saving an agent's state at meaningful points during its run, so
that if the process crashes, times out, or needs to pause, it can resume from the last
checkpoint instead of restarting the entire task from the beginning. This matters
especially for longer-running agents where restarting from scratch would repeat expensive
or already-successful steps, and it is only as reliable as the state design covered
earlier in this module: a checkpoint can only restore what state actually captured.

```python
def save_checkpoint(run_id, state: AgentState):
    # Persist state to durable storage, not memory, so it survives a
    # process restart, not just a single function call failure
    checkpoint_store.save(run_id, state)

def resume_from_checkpoint(run_id) -> AgentState:
    saved_state = checkpoint_store.load(run_id)
    if saved_state is None:
        raise ValueError(f"No checkpoint found for run {run_id}")
    return saved_state
```

> **Note:** Checkpoint storage needs to be durable, a database or persistent store, not
> an in-memory variable. An in-memory checkpoint disappears in exactly the scenario it
> was meant to protect against, a process crash.

Checkpointing on its own has a real gap worth naming directly: a tool can execute
successfully, the process can crash before the checkpoint recording that success is
saved, and the agent resumes believing the action never happened, only to attempt it
again. Checkpointing and idempotency solve different failure modes, and neither
substitutes for the other. A checkpoint tells the agent where to resume. Idempotency makes
resuming safe when the previous side effect may already have happened. A refund tool
called again after a crash-before-checkpoint should still rely on the same idempotency key
approach covered earlier in this module, not on the checkpoint alone, to avoid a duplicate
refund.

### Human-in-the-loop approval for high-risk actions

Not every action an agent takes carries the same risk. Checking a policy document is
low-risk and reversible. Issuing a refund, sending a message to a customer, or deleting a
record is higher-risk and often difficult or impossible to fully reverse.
**Human-in-the-loop approval** means the agent pauses before executing a designated
high-risk action and waits for explicit human confirmation before proceeding.

```python
HIGH_RISK_TOOLS = {"issue_refund", "delete_account", "send_customer_message"}

def execute_with_approval_gate(action, state: AgentState):
    if action["tool"] in HIGH_RISK_TOOLS:
        approval = request_human_approval(action, state)
        # The approval must bind to the exact action that was reviewed,
        # not just to "an issue_refund call happened". If anything about
        # the action changes after approval, treat it as unapproved.
        if not approval.approved or approval.approved_action != action:
            return {"success": False, "reason": "Blocked pending human approval"}
    return execute_tool(action)
```

> 🔴 **Common Mistake:** Letting an agent execute high-risk, hard-to-reverse actions with
> no human approval step, treating the model's confidence as sufficient justification on
> its own. The fix: maintain an explicit list of high-risk tools and route any call to
> them through a mandatory approval gate before execution, regardless of how confident the
> agent's reasoning appeared to be.

A subtler version of the same mistake is binding approval to the tool name rather than to
the exact proposed action. A human approving "refund transaction TXN123 for ₹500" has not
approved "refund transaction TXN456 for ₹5,000", even if both are technically calls to
`issue_refund`. Approval should be bound to the exact target, parameters, and relevant
policy context that were actually reviewed, and the system should require a fresh
approval if any of that changes afterward, not silently execute a modified action against
an old approval.

That binding also needs a lifespan, not just a scope. An approval granted for one exact
action can still go stale if enough time passes or if the underlying transaction state
changes before execution actually happens, a human approved a refund against the
transaction as it looked at approval time, not as it might look a few minutes later.

    Human approves: refund TXN123 for ₹500
                |
                v
    Before execution, transaction state changes
    (already refunded elsewhere, account flagged, amount edited)
                |
                v
    Treat the existing approval as invalid
                |
                v
    Re-run eligibility and authorization checks
                |
                v
    Request a fresh approval before executing

Treat any approval as time-bound and state-bound: expire it after a defined window, and
invalidate it immediately if the transaction or account state changes before the approved
action actually runs.

Matching guardrail intensity to actual risk matters here too, an internal tool used by a
handful of trained employees genuinely needs a lighter approval process than a
customer-facing agent capable of issuing real refunds. Do not apply the heaviest possible
guardrails everywhere by default, apply them where the actual risk justifies the cost of
the extra step.

---

## Logging and Debugging Agent Behavior

Every guardrail covered so far assumes you can actually see what the agent did. Without
logging, none of it is debuggable when something eventually goes wrong.

### What to log at every step

Log the model's selected action and the decision-relevant metadata around it, not raw,
unstructured internal reasoning traces. For a production system, capturing structured,
inspectable fields is both safer and more useful for debugging than trying to record a
model's full hidden reasoning verbatim.

A production log needs more than one identifier to be genuinely traceable. Four distinct
IDs each answer a different question:

| Identifier | Scope | Answers |
|:---|:---|:---|
| `run_id` | Entire agent execution | Which overall task run was this? |
| `trace_id` | Distributed request/trace | Which request across services does this belong to? |
| `step_id` | One agent loop iteration | Which reason-act-observe cycle was this? |
| `tool_call_id` | One tool invocation | Which specific tool call, including retries, was this? |

`run_id` and `trace_id` are not the same thing once MCP or other external services are
involved: a single agent run can generate a distributed trace that spans your
application, an MCP server, and a downstream payments API, and `trace_id` is what lets
you follow that specific hop-by-hop path, separately from which overall agent run it
belongs to.

```python
def log_step(run_id, trace_id, step_id, tool_call_id, action, result,
             latency_ms, cost_estimate, retry_count):
    logger.info({
        "run_id": run_id,
        "trace_id": trace_id,
        "step_id": step_id,
        "tool_call_id": tool_call_id,
        "tool": action["tool"],
        "args_hash": hash_args(action["args"]),
        "result_summary": summarize_result(result),
        "approval_status": action.get("approval_status", "not_required"),
        "latency_ms": latency_ms,
        "cost_estimate": cost_estimate,
        "retry_count": retry_count,
        "error_type": result.get("error_type"),
        "timestamp": time.time()
    })
```

> **Note:** `args_hash` rather than the raw arguments is a deliberate choice when
> arguments might contain sensitive fields, a hash is still enough to spot repeated calls
> for loop detection or debugging without logging sensitive values directly. Log raw
> arguments only where you have confirmed doing so is safe for that specific tool.

> 🔴 **Common Mistake:** Logging only the final outcome of an agent run, success or
> failure, without logging the intermediate tool calls and decisions that led there. When
> a failure is reported days later, there is nothing left to reconstruct what actually
> happened. The fix: log every step as it happens, not just a summary at the end,
> capturing the action taken and its relevant metadata, not only a pass or fail flag.

As covered in the AI Evaluation and Testing module, this same step-by-step log is exactly
what trajectory evaluation needs to score whether an agent's path was efficient or
wasteful, evaluation and debugging both depend on the same underlying record of the
agent's trajectory.

---

## Hands-On Lab: Building a Reliable Agent

> **Note:** These commands assume a Linux or macOS shell, or WSL on Windows. The core lab
> steps below use LangGraph and Pydantic directly. Connecting the agent's reasoning step
> to an actual model, needed from guided practice onward, requires an LLM provider API key
> or a local model runtime of your choice, this module stays provider-neutral and does not
> prescribe one. Before starting, you should already be comfortable with Python functions,
> calling HTTP APIs, JSON schema validation, and basic LLM API usage.

```bash
mkdir agent-reliability-lab && cd agent-reliability-lab

## Core orchestration and validation dependencies
pip install langgraph pydantic

## Also required: an LLM provider SDK or local model runtime,
## choose whichever you are using elsewhere in this course
```

A single function-calling exchange looks like this, regardless of which provider you use,
this is the shape guided practice below is asking you to build around:

```json
// The model's structured tool call request, returned instead of plain text
{
  "tool": "check_refund_eligibility",
  "arguments": {
    "transaction_id": "TXN123456789012"
  }
}
```

```
LLM returns the tool call above
        |
        v
Your application validates the arguments against the schema
        |
        v
Tool executes (check_refund_eligibility)
        |
        v
Structured result returned to the LLM as the next piece of context
```

### Concept check

Before writing any code, review this tool set for a support agent and identify the design
problem: `handle_ticket` (does status check, refund, and message sending depending on a
`mode` argument), `get_info` (returns account info, transaction history, or policy text
depending on a `type` argument). Write down what you would rename and split these into,
and what each new tool's description should say, before moving to guided practice.

### Guided practice

1. Define three narrow, well-described tools for a PhonePe-style refund scenario:
   `check_refund_eligibility`, `issue_refund`, and `get_transaction_status`, following the
   validation-before-execution sequence, schema check then authorization then business
   rules then idempotency, covered earlier in this module.

2. Add Pydantic schema validation to every tool's return value, following the
   `RefundResult` pattern shown earlier in this module, and confirm a malformed API
   response is caught before it reaches the agent's reasoning step.

3. Define a typed `AgentState` for this agent, following the state design section of this
   module, before wiring anything into a loop, including the separate `step_count`,
   `tool_attempt_count`, and `retry_count` fields. Then wire the three tools into a single
   agent using function calling, matching the request/response shape shown above, with a
   system prompt that only allows `issue_refund` after `check_refund_eligibility` has
   returned a positive result. Test it against a transaction that is eligible and one that
   is not.

### Troubleshooting scenario

4. You are given a log file showing an agent that called `check_refund_eligibility` four
   times in a row with the same transaction ID, each time getting the same error, before
   finally giving up after 20 total steps. Using `detect_loop` from this module, add loop
   detection to the agent, set a hard step limit of 6, and add idempotent retry logic
   using an idempotency key, generated once per logical operation, so a genuine transient
   failure can still be retried safely without this becoming a repeat of the same bug.

### Capstone lab

5. Rebuild the agent from guided practice as a LangGraph graph using the typed
   `AgentState` pattern shown earlier, with explicit `reason`, `act`, and
   `check_completion` nodes, a hard step limit enforced in `should_continue`, and a human
   approval gate in front of `issue_refund` using the `HIGH_RISK_TOOLS` pattern shown
   earlier, binding each approval to the exact reviewed action and invalidating it if
   transaction state changes before execution.

6. Build a simple MCP server exposing `check_refund_eligibility` as a tool, following the
   discovery-then-invocation pattern shown earlier, and connect your LangGraph agent to it
   as a client instead of calling the function directly in-process. Confirm your
   authorization and idempotency checks still run around the MCP call, not just around
   in-process tool calls.

7. Add full step-by-step structured logging following the `log_step` pattern, using all
   four identifiers (`run_id`, `trace_id`, `step_id`, `tool_call_id`), run the agent
   through both an eligible and an ineligible refund scenario, and confirm the log file
   alone is enough to reconstruct exactly what the agent did at every step, including cost
   and latency per step, without needing to re-run it.

Success looks like: your agent refuses to issue a refund without going through the
approval gate, the loop detector correctly flags the repeated-failure scenario from step
4 well before the step limit is hit, and your logs from step 7 let you answer "what did
the agent do and why" without guessing.

---

## Quick Reference

### The reliability mental model

Run-level ceilings bound the whole execution from outside. Loop detection and schema
checks sit on the loop itself, catching problems as they happen rather than only at the
edges. High-risk actions are routed through approval before they ever reach execution.
None of these apply in a strict top-to-bottom sequence, a timeout can fire mid-tool-call
while a cost ceiling is checked before the next action even starts, so think of them as
guardrails surrounding the loop rather than stacked layers it must fall through in order.

    +-------------------------------------------+
    |             RUN-LEVEL GUARDRAILS           |
    |   time limit  /  cost limit  /  step cap    |
    |          concurrency limit                  |
    +--------------------+------------------------+
                          |
                  Reason -> Act -> Observe
                    ^        |         |
                    |        |         |
              Loop detect    |    Schema check
                    |        |         |
                    +--------+---------+
                             |
                     High-risk action?
                       /            \
                     No              Yes
                     |                 |
                     v                 v
                  Execute        Approval Gate

### Guardrail table

| Guardrail | What It Prevents |
|:---|:---|
| Narrow tool design | Wrong tool selection from ambiguous responsibilities |
| Input validation and authorization | Executing an unauthorized or unsafe tool call |
| Least-privilege tool access | An agent capable of actions it should never reach |
| Explicit typed state | Lost or ambiguous agent context between steps |
| Schema validation | Malformed results corrupting the next reasoning step |
| Hard step limit | An agent that never stops |
| Loop detection | Repeated failing actions before the step limit is hit |
| Idempotency key | A retried action causing a duplicate real-world effect |
| Retry with backoff | Cascading failure from instant, unlimited retries |
| Timeout / cancellation | A hung tool call or run consuming resources forever |
| Cost ceiling | Unexpected spend even within step and time limits |
| Concurrency limit | Many expensive operations running in parallel at once |
| Checkpointing | Restarting an entire task after a crash |
| Human approval gate | An unreviewed high-risk, hard-to-reverse action |
| Structured logging | An undebuggable failure with no reconstructable trajectory |

### Common mistakes and how to avoid them

Overlapping tools with vague, similar descriptions cause the model to pick inconsistently
between them because nothing distinguishes when each one applies, the fix is to give each
tool one clear responsibility and write descriptions that are mutually exclusive about
when to use each one.

No max-step limit lets a confused agent loop indefinitely, repeating a small variation of
the same failing action in the belief that the next attempt might succeed, the fix is a
hard step limit low enough to catch runaway behavior quickly, with a hit limit treated as
a logged failure state, not a silent stop.

Executing high-risk, hard-to-reverse actions with no human approval step, or approving a
tool name rather than the exact proposed action, treats the model's confidence as
sufficient justification on its own, the fix is an explicit list of high-risk tools routed
through a mandatory approval gate bound to the exact reviewed action, with that binding
expiring if enough time passes or transaction state changes before execution.

Reaching for multi-agent orchestration before proving a single agent cannot handle the
task adds real coordination complexity for a problem a better-designed single agent could
often have solved, the fix is to start with one agent and only add more once a single
agent has demonstrably fallen short, not by default.

Retrying a side-effecting call after a timeout without knowing whether the original attempt
actually succeeded risks duplicating a real-world action, the fix is to retry only when the
operation is idempotent, using one idempotency key per logical operation across every
retry, or when the system offers a way to check the original attempt's outcome first.

Treating MCP as a reliability or security mechanism on its own, rather than as connectivity
standardization, leads teams to skip the validation, authorization, and approval controls
they would have built around an in-process tool, the fix is to apply every guardrail in
this module to an MCP-connected tool exactly as you would to a local one.

---

## Image Prompts

[image-1] Reliability guardrails surrounding the agent loop: [Style: Clean flat diagram
on white background] -> [Title: "Guardrails Around the Agent Loop"] -> [Content: an outer
rectangle in Orange #F97316 labeled "Run-Level Guardrails: time limit, cost limit, step
cap, concurrency limit" wrapping around a central "Reason -> Act -> Observe" loop box in
K8s Blue #326CE5, with "Loop Detection" and "Schema Check" as two smaller boxes in Green
#10B981 attached directly to the loop, and a branch below the loop in Red #EF4444 labeled
"High-Risk Action?" splitting into "Execute" and "Approval Gate"] -> [Exact Labels: "Run-
Level Guardrails", "Reason", "Act", "Observe", "Loop Detection", "Schema Check", "High-
Risk Action?", "Execute", "Approval Gate"] -> [Spec: White background, flat design, no
gradients, no shadows, 1600x900px]

