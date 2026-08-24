---
title: "Prompting Techniques for Ops Reasoning"
slug: "prompting-techniques-for-ops"
tags: "PROMPT-ENGINEERING, LLM, AIOPS, CHAIN-OF-THOUGHT, FEW-SHOT-PROMPTING"
description: "Learn prompt engineering from scratch - master zero-shot, few-shot, chain-of-thought, and ops-specific patterns to get reliable results from any LLM."
primaryKeyword: "prompt-engineering"
---

## What is Prompt Engineering?

Prompt engineering is the skill of writing better instructions for AI models to get better results. Think of it like learning how to give clear directions to a very smart person who is new to your team. The clearer and more specific you are, the better the output.

Before you start tweaking prompts, make sure you have:
* A clear definition of what a good response looks like for your use case
* A way to test and measure whether your prompts are working
* A first draft prompt you want to improve

---

## The Golden Rule

> Show your prompt to a colleague with no context. If they would be confused by it, the AI will be confused too.

Write prompts the way you would write instructions for a smart but brand-new team member. Be specific. Do not assume they know your context or your preferences.

---

## Core Principles

### 1. Be Clear and Direct

Vague prompts produce vague results. The more precisely you explain what you want, the better.

**Instead of:**
```
Write something about our product.
```

**Write:**
```
Write a 3-sentence product description for a B2B SaaS tool that helps DevOps teams monitor server health. The tone should be professional and direct. The audience is engineering managers.
```

Tips:
* Be specific about the format and length you want
* Use numbered steps when order or completeness matters
* If you want the AI to go above and beyond, say so explicitly - do not assume it will infer that

---

### 2. Give Context and Reason

Explaining WHY you want something helps the AI understand your actual goal, not just the surface request.

**Without context:**
```
Keep responses short.
```

**With context:**
```
Keep responses under 3 sentences. Our users read on mobile and long text causes drop-off.
```

The AI is smart enough to generalise from a good explanation. You do not need to anticipate every edge case if the reasoning is clear.

---

### 3. Use Examples

Examples are one of the most reliable ways to get consistent output. A few good examples (called few-shot prompting) can dramatically improve results.

When adding examples:
* Make them relevant to your actual use case
* Cover edge cases so the AI does not pick up unintended patterns
* Wrap examples in `<example>` tags (multiple examples in `<examples>` tags) so the AI can distinguish them from instructions
* 3 to 5 examples is the sweet spot

```
<examples>
  <example>
    Input: "Server went down at 3am"
    Output: "CRITICAL - Production outage at 03:00 IST. Immediate response required."
  </example>
  <example>
    Input: "CPU above 80% for 10 minutes"
    Output: "WARNING - Elevated CPU usage on prod-api-01. Monitor and investigate."
  </example>
</examples>
```

---

### 4. Structure Prompts with XML Tags

When your prompt has multiple parts - instructions, context, examples, input data - XML tags help the AI understand what is what.

```
<instructions>
Summarise the following incident report in 2 sentences.
</instructions>

<context>
This summary will be sent to non-technical stakeholders.
</context>

<report>
At 14:23 IST the payment service experienced a database connection pool exhaustion...
</report>
```

Best practices:
* Use consistent, descriptive tag names
* Nest tags when content has a natural hierarchy
* This is especially important for long or complex prompts

---

### 5. Give the AI a Role

Setting a role in your system prompt focuses the AI's tone and behaviour. Even one sentence makes a difference.

```python
system="You are a helpful coding assistant specialising in Python and DevOps automation."
```

The role does not need to be elaborate. Just enough to anchor the type of responses you want.

---

### 6. Long Context Tips

When working with large documents (20,000+ tokens):

* Put the long documents at the TOP of your prompt, above your instructions and questions. This can improve response quality by up to 30%.
* Wrap each document in `<document>` tags with subtags like `<document_content>` and `<source>`
* Ask the AI to quote relevant parts of the document before answering. This helps it focus on what matters.

```
<documents>
  <document index="1">
    <source>incident-report-june-2026.pdf</source>
    <document_content>
      [paste document here]
    </document_content>
  </document>
</documents>

First, quote the sections of the document that are relevant to the root cause. Then summarise what happened in plain language.
```

---

## Controlling Output Format

### Tell the AI what to do, not what NOT to do

**Instead of:**
```
Do not use bullet points.
```

**Write:**
```
Write your response in flowing prose paragraphs.
```

Positive instructions are clearer and more reliably followed.

### Match your prompt style to the output you want

If you write your prompt in bullet points, the AI tends to respond in bullet points. If you write in prose, it responds in prose. Your prompt style is itself a formatting signal.

### For detailed formatting control

If you need very specific formatting, be explicit:

```
Write in clear prose paragraphs. Use markdown only for inline code and code blocks.
Do not use bold text, bullet lists, or numbered lists unless the content is genuinely list-like.
```

---

## Effort and Thinking Depth

Claude models support an `effort` parameter that lets you trade off intelligence against speed and cost.

| Level | Use When |
| :--- | :--- |
| `max` | Most demanding tasks — may have diminishing returns |
| `xhigh` | Best for coding and agentic tasks |
| `high` | Minimum for intelligence-sensitive work |
| `medium` | Cost-sensitive workloads, some intelligence tradeoff |
| `low` | Short, scoped tasks, latency-sensitive work |

If the AI seems to be under-thinking a complex problem, raise the effort level rather than trying to prompt around it.

For adaptive thinking (where the model decides when to think deeply):

```python
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},
    messages=[{"role": "user", "content": "..."}]
)
```

---

## Tool Use

### Be Explicit About When to Use Tools

Claude is trained to follow precise instructions. If you say "can you suggest some changes", it may suggest rather than implement. To get action:

**Be explicit:**
```
Edit the file directly. Do not just suggest changes — make them.
```

### Parallel Tool Calling

Claude can run multiple tools at the same time. To ensure this happens:

```
If you intend to call multiple tools and there are no dependencies between them,
make all of the independent tool calls in parallel. For example, when reading 3 files,
run 3 tool calls simultaneously rather than one at a time.
```

To slow it down and run sequentially:
```
Execute operations one at a time, confirming each step before proceeding.
```

---

## Thinking and Reasoning

### Encouraging Step-by-Step Reasoning

When thinking is off, you can still encourage careful reasoning:

```
Think through this step by step before giving your answer.
Use <thinking> tags for your reasoning and <answer> tags for your final response.
```

### Asking the AI to Self-Check

Appending a self-check instruction is very effective for catching errors:

```
Before you finish, verify your answer against the original requirements.
```

### Stopping Overthinking

If the AI is spending too many tokens reasoning through simple problems:

```
Thinking adds latency and should only be used when it meaningfully improves the answer.
For straightforward questions, respond directly without extended reasoning.
```

---

## Agentic Systems (Multi-Step Tasks)

### State Management Across Long Tasks

For tasks that span many steps, help the AI track progress:

* Use JSON for structured state data (task lists, test results)
* Use plain text notes for general progress tracking
* Use git for checkpointing - Claude works very well with git logs

### Balancing Autonomy and Safety

Without guidance, Claude may take irreversible actions. If you want confirmation before risky steps:

```
Take local, reversible actions freely (editing files, running tests).
For actions that are hard to reverse or affect shared systems, ask me before proceeding.
This includes: deleting files, force-pushing, posting to external services.
```

### Research Tasks

For complex research that requires synthesising multiple sources:

```
Search for information in a structured way. Develop competing hypotheses as you gather data.
Track your confidence levels. Self-critique your approach regularly.
Update a research notes file to persist findings across steps.
```

### Preventing Overengineering

Claude can sometimes add unnecessary complexity. To keep things focused:

```
Only make changes that are directly requested or clearly necessary.
Do not add features, refactor unrelated code, or build in flexibility that was not asked for.
Keep solutions simple. The right amount of complexity is the minimum needed for this task.
```

---

## Common Mistakes and How to Fix Them

**Problem: AI gives vague or generic answers**
Fix: Add more context, specify the audience, and provide examples of the output style you want.

**Problem: AI ignores formatting instructions**
Fix: Use positive instructions ("write in prose") instead of negative ones ("don't use bullets"). Match your prompt formatting to your desired output style.

**Problem: AI does too much — adds unrequested features or explanations**
Fix: Explicitly scope the request. "Only do X. Do not do Y or Z."

**Problem: AI uses a tool when you want a suggestion, or vice versa**
Fix: Be explicit: "Suggest changes, do not edit files" or "Make the changes directly."

**Problem: AI overthinks simple questions**
Fix: Lower the effort level, or add: "For straightforward questions, respond directly without extended reasoning."

**Problem: AI under-thinks complex problems**
Fix: Raise the effort level to `high` or `xhigh`. Add: "This requires multi-step reasoning. Think carefully before answering."

**Problem: AI produces the same generic aesthetic for frontend designs**
Fix: Specify a concrete visual direction with exact colours, fonts, and layout details. Or ask the AI to propose 3-4 distinct directions for you to choose from before building.

---

## Quick Reference - Prompt Snippets

**For concise responses:**
```
Provide concise, focused responses. Skip non-essential context and keep examples minimal.
```

**For prose instead of bullets:**
```
Write in clear, flowing prose paragraphs. Reserve lists for genuinely list-like content only.
```

**For proactive tool use:**
```
By default, implement changes rather than only suggesting them. Use tools to discover missing details instead of guessing.
```

**For careful, safe agentic work:**
```
Consider the reversibility of your actions. For destructive or shared-system operations, ask before proceeding.
```

**For covering edge cases in code review:**
```
Report every issue you find, including low-severity ones. Include your confidence level and estimated severity for each finding. Coverage is the goal at this stage - filtering happens later.
```

**For long autonomous tasks:**
```
Continue working systematically until the task is complete. Save progress notes as you go. Do not stop early due to context concerns.
```

**For avoiding AI-slop frontend aesthetics:**
```
Avoid overused fonts (Inter, Roboto, Arial), clichéd color schemes (purple gradients), and predictable layouts.
Use unique fonts, cohesive themes, and animations. Make choices that feel genuinely designed for this context.
```

---

## Summary

| Technique | When to Use |
| :--- | :--- |
| Be specific and direct | Always |
| Add context and reasoning | When the AI might misunderstand your intent |
| Use examples | When format, tone, or style matters |
| XML tags | Complex prompts with multiple sections |
| Give a role | Anytime you have a specific use case |
| Long docs at the top | When using large documents as input |
| Positive formatting instructions | When controlling output structure |
| Explicit tool instructions | When you want action vs suggestion |
| Raise effort level | When reasoning seems shallow |
| Self-check instruction | For coding, math, and fact-sensitive tasks |
| Scope the task clearly | When AI adds unrequested complexity |

