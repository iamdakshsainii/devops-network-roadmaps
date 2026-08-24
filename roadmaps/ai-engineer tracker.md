# AI Engineer Mastery - Content Generation Tracker

**Governing principle:** AI Engineer, not ML Engineer, not Data Scientist. AI engineers build applications USING pre-trained models, they do not train from scratch. Math, ML, and Deep Learning are scoped to moderate/working depth. Everything from LLM Fundamentals onward is scoped to full depth, that is the actual job.

**Open decision before attaching any module to a step:** per the current format guide, a step renders its inline topics only "as long as that step has zero attached modules." The roadmap file already has full inline content (topics and labs) written for all 12 steps. Attaching any of the 16 modules below to its corresponding step via the admin UI may cause that step's inline content to stop rendering on the public page (Container Mode takes over). Confirm with the platform owner whether modules should be attached at all given this, or whether they should exist purely as standalone quiz-bearing content, before attaching anything.

**Cross-cutting instruction - reinforce architecture thinking early, not just in Interview Prep:** each flagship module should reinforce the relevant system-design mindset in its own content, not leave it until Interview Prep: LLM Fundamentals reinforces model-selection architecture, Embeddings reinforces ingestion architecture, RAG reinforces retrieval architecture, Agents reinforces agent state/tool architecture, Evaluation reinforces evaluation-pipeline architecture, Production reinforces full production architecture. Interview Prep then becomes a consolidation of a mindset learners already have, not the first time they hear about system design. This is a lens applied while writing each module, not a new module or topic of its own.

**Quiz style:** for Modules 7, 8, 9, 11, 12, 13, and 14 specifically, write scenario-heavy questions, not definition-heavy ones. Not "What is reranking?" Instead: "A RAG system retrieves 10 semantically similar chunks, but the correct answer consistently appears at position 7. Which intervention is most directly designed to reorder the retrieved candidates?" This matches the platform's premium, exam-style positioning and tests applied judgment, not recall.

**Glossary discipline:** every glossary term must actually appear meaningfully in the module it's attached to. Do not create a glossary entry for a term mentioned once in passing just to pad the count, ~95 terms is already the right size for a roadmap this large, do not add more to hit a round number.

**Roadmap file:** `ai-engineer-roadmap.md` | **Color:** `#8B5CF6` | **Cluster:** `ai-engineering`
**Step count:** 12 (plus Start Here onboarding, not counted). The 12 sections below match the roadmap's 12 steps exactly, in order.

Before writing any module: check whether Python, Git/GitHub, or Docker modules already exist elsewhere on the platform (Data Engineering, DevOps, Cloud Engineering roadmaps). Reuse instead of duplicating. Modules 3 and 9 below are flagged CHECK REUSE FIRST for this reason.

---

## Format Rules (same as every other roadmap on this platform)
* JSON metadata block first: title, slug, cluster, concept, description, primaryKeyword, difficulty, tags, qualityScore (100), reviewStatus (REVIEWED)
* `##` main sections, `###` subtopics, never a single `#`
* Bullets use `*` only. No em dashes. No emojis in headings.
* Code blocks tagged: ```python ```bash ```json
* Callouts: `> 📌 **Engineering Decision:**`, `> 🔴 **Common Mistake:**`, `> 💡 **Practice:**`, `> 📌 **Remember:**`
* Every module: at least one Engineering Decision callout, practice at four levels (concept checks, guided practice, troubleshooting scenario, capstone lab), quick reference table, five specific common mistakes, ends with numbered lab
* Salary figures live ONLY in the Interview Prep module and the roadmap's `salary:` metadata line, nowhere else
* Favor explaining the underlying pattern over any single provider's current API shape, this space moves fast and provider-specific teaching ages badly (this is why Assistants API, DALL-E, and a long cloud-service checklist were removed from the roadmap content, per review feedback)

---

## Overall Status

| Content Type | Total | Done | Remaining |
|---|---|---|---|
| Roadmap file | 1 | 1 | 0 |
| Content modules | 16 maximum, including 2 conditional on reuse decisions (Modules 3 and 13) | 0 | 16 |
| Quizzes | 15 (Modules 3 and 9 conditional on reuse decision, not counted here) | 0 | 15 |
| Glossary terms | ~95 | 0 | ~95 |

---

## Module Creation Order

```
SECTION 1  Programming and Data Foundations for AI      -> BEGINNER
  1.  python-for-ai-engineering              CREATE
  2.  data-handling-sql-for-ai                CREATE
  3.  git-devtools-for-ai-engineers           CHECK REUSE FIRST

SECTION 2  Math, Statistics, and ML Foundations         -> BEGINNER
  4.  math-statistics-for-ai                  CREATE (tiered, Math trimmed per review)
  5.  machine-learning-for-ai-engineers        CREATE (tiered)

SECTION 3  Deep Learning and Neural Networks            -> INTERMEDIATE
  6.  deep-learning-foundations-ai             CREATE (tiered)

SECTION 4  LLM Fundamentals, Model Selection, Prompting -> INTERMEDIATE
  7.  llm-fundamentals-model-selection-prompting  CREATE (flagship, high priority)

SECTION 5  Embeddings, Vector DBs, AI Data Pipelines    -> INTERMEDIATE
  8.  embeddings-vector-databases-ai-pipelines CREATE (flagship, high priority)

SECTION 6  RAG and Fine-Tuning                          -> ADVANCED
  9.  rag-for-ai-engineers                     CREATE (flagship, expanded retrieval depth)
  10. llm-fine-tuning-lite                     CREATE (deliberately reduced depth)

SECTION 7  AI Agents, Workflows, Reliability Engineering -> ADVANCED
  11. ai-agents-workflows-reliability           CREATE (flagship, expanded reliability depth)

SECTION 8  AI Evaluation and Testing                    -> ADVANCED
  12. ai-evaluation-and-testing                 CREATE (NEW, standalone per review, high priority)

SECTION 9  Building and Deploying AI Applications       -> ADVANCED
  13. llmops-production-ai-systems              CHECK REUSE FIRST for generic cloud/Docker

SECTION 10 AI Safety, Ethics, and Responsible AI        -> ADVANCED
  14. ai-safety-responsible-ai                  CREATE (high priority, differentiator)

SECTION 11 Specialisation - Choose Your Direction       -> ADVANCED
  15. advanced-ai-specialisations                CREATE (menu, no quiz, now includes Voice AI, Language AI renamed from NLP)

SECTION 12 Capstone - AI Engineer Portfolio             -> CAPSTONE
  16. ai-engineer-capstone-projects              (project deliverables, not a module, no quiz)
  17. ai-engineer-interview-prep                  CREATE (salary lives only here, no quiz)
```

---

## Section 1 - Programming and Data Foundations for AI

### Module 1: Python for AI Engineering
**Status:** CREATE | **Slug:** `python-for-ai-engineering` | **Difficulty:** BEGINNER
**Scope:** Check reuse against Data Engineering's Python module first, this module should only cover the AI-specific delta if a solid base module already exists: Jupyter/Colab workflow, AI-flavoured OOP (a Retriever class, an Agent class), decorators used in AI code (@retry, @cache).
**Teach:** Python fundamentals (variables, control flow, functions, classes), list comprehensions/generators/decorators, virtual environments, Jupyter Notebook vs Google Colab and when each is right, multithreading/multiprocessing at awareness level for parallel API calls.
**Engineering Decision:** Jupyter for exploration, a plain script/module once an idea works and needs to be reused or tested.
**Lab:** 1. Class-based food ordering cart with pytest coverage. 2. Convert a notebook prototype into a clean importable module. 3. Call a mock LLM API for 10 prompts in parallel using concurrent.futures, measure time saved.
**Quick reference:** venv/pip commands, Jupyter vs Colab decision table, common AI decorator patterns.
**Common mistakes:** No virtual environment causing dependency conflicts; giant notebook cells making debugging impossible; mutable default arguments causing shared-state bugs; not closing file handles on large corpora; unpinned dependency versions breaking silently months later.
**Quiz:** Yes - 30 | **Glossary:** `python-oop-ai`, `virtual-env-ai`, `jupyter-notebook`, `google-colab-gpu`, `list-comprehension-python`

### Module 2: Data Handling and SQL for AI
**Status:** CREATE | **Slug:** `data-handling-sql-for-ai` | **Difficulty:** BEGINNER
**Teach:** NumPy vectorisation, pandas cleaning/grouping/merging, Matplotlib/Seaborn for sanity-checking data before trusting it, SQL fundamentals and JOINs for pulling training/eval data, train/test split and why leakage silently inflates every downstream metric.
**Engineering Decision:** Filter/aggregate in SQL against the source when possible rather than pulling the full table into pandas first.
**Lab:** 1. Clean Zomato-style order CSV, compute average order value per city. 2. SQL top-10-customers query with JOINs. 3. SQL data validation script (nulls, duplicates, range checks). 4. Deliberately introduce data leakage, show it inflate a score, then fix it.
**Quick reference:** pandas cheatsheet, SQL JOIN comparison, train/test split checklist.
**Common mistakes:** Computing a feature on the full dataset before splitting (leakage); SELECT * on large tables; merge silently duplicating rows on a non-unique key; not checking for nulls before feeding a pipeline; plotting only after training instead of before.
**Quiz:** Yes - 30 | **Glossary:** `numpy-array`, `pandas-dataframe-ai`, `data-cleaning-ai`, `sql-joins-ai`, `train-test-split`

### Module 3: Git, GitHub, and Developer Tools for AI Engineers
**Status:** CHECK REUSE FIRST | **Slug:** `git-devtools-for-ai-engineers` | **Difficulty:** BEGINNER
**Before writing:** confirm whether an existing Git/GitHub module can be attached directly. If a new module is needed, scope it to the delta only: why prompt/RAG/agent changes go through PRs too, .gitignore for AI projects (never commit API keys or model weights), GitHub Actions basics, environment management for heavy AI dependencies.
**Quiz:** Only if new content is written | **Glossary (if new):** `git-workflow-ai`, `github-actions-ai`, `requirements-txt-ai`

---

## Section 2 - Math, Statistics, and Machine Learning Foundations

### Module 4: Math and Statistics for AI Engineers
**Status:** CREATE | **Slug:** `math-statistics-for-ai` | **Difficulty:** BEGINNER
**Scope:** Trimmed per review feedback, Must Know is deliberately light, Awareness Only absorbs anything that risks becoming a study rabbit hole.
**Must Know:** Vectors/matrices and matrix multiplication (why it powers every neural net layer), probability basics and the normal distribution, mean/median/variance/std, correlation vs causation, gradients and gradient descent, reading a loss curve.
**Awareness Only:** Hypothesis testing (p-values, confidence intervals), Central Limit Theorem, eigenvalues/eigenvectors, explicitly not a study destination.
**Engineering Decision:** Treat training as a black box managed by the framework almost always; only reason about gradients manually when something is genuinely broken (loss won't decrease, exploding gradients).
**Lab:** 1. Mean/median/variance/distribution plot on a DAU dataset. 2. Gradient descent from scratch, show effect of a too-high learning rate. 3. Diagnose a stalled/diverged loss curve from shape alone.
**Quick reference:** Linear algebra vocab table, common distributions, gradient descent hyperparameter guide.
**Common mistakes:** Treating a low p-value as proof of a large effect; confusing correlation with causation; too-high learning rate mistaken for "model doesn't work"; assuming all data is normally distributed without plotting; manually deriving backprop gradients instead of trusting autograd.
**Quiz:** Yes - 30 | **Glossary:** `linear-algebra-vectors`, `gradient-descent-math`, `probability-distribution`, `hypothesis-testing-ai`, `p-value`, `eigenvalues-eigenvectors`, `central-limit-theorem`

### Module 5: Machine Learning for AI Engineers
**Status:** CREATE | **Slug:** `machine-learning-for-ai-engineers` | **Difficulty:** INTERMEDIATE
**Must Know:** Supervised vs unsupervised, regression vs classification, linear/logistic regression, decision trees/random forests/XGBoost, preprocessing (missing values, encoding, scaling), train/test split and cross-validation, evaluation metrics (MSE/MAE, Precision/Recall/F1/ROC), overfitting vs underfitting.
**Good to Know (explicit non-mastery bar):** K-Means, DBSCAN, PCA, GridSearchCV/RandomSearchCV. State directly: know what these do and when they're useful, do not spend project time tuning them before reaching the LLM sections.
**Engineering Decision:** Classical models (XGBoost, logistic regression) for structured tabular prediction, not an LLM, LLMs are for unstructured text and reasoning.
**Lab:** 1. Regression on Bangalore property prices with feature engineering. 2. Fraud classification (Razorpay-style) evaluated with precision/recall/F1/confusion matrix, explain why accuracy misleads on imbalanced data. 3. Diagnose and fix an overfitting model from train/test gap. 4. PCA on a customer dataset, visualise clusters.
**Quick reference:** Metric decision table by task type, bias-variance visual guide, tree model comparison.
**Common mistakes:** Accuracy as the only metric on imbalanced data; not scaling features for magnitude-sensitive models; tuning against the test set directly; over-complex models when a simple one already fits; confusing feature correlation with causation.
**Quiz:** Yes - 30 | **Glossary:** `supervised-vs-unsupervised`, `overfitting-underfitting`, `bias-variance-tradeoff`, `cross-validation`, `precision-recall-f1`, `roc-auc-curve`, `hyperparameter-tuning`, `random-forest`, `gradient-boosting`

---

## Section 3 - Deep Learning and Neural Networks

### Module 6: Deep Learning Foundations for AI Engineers
**Status:** CREATE | **Slug:** `deep-learning-foundations-ai` | **Difficulty:** INTERMEDIATE
**Must Know:** What a neural network is (layers/weights/activations), forward/backprop in plain terms, activation functions, building an MLP in PyTorch. Transfer learning as a concept (Must Know): why AI engineers almost never train from random weights, starting from a pre-trained model instead.
**Good to Know:** CNNs, RNNs/LSTMs, Transformers at a conceptual level (attention weighs relevance regardless of distance). Practical fine-tuning execution (Good to Know, exposure only here, not required mastery): actually running a fine-tuning job on a pre-trained classifier is hands-on exposure to the workflow, not a skill this module certifies, the real fine-tuning skill (LoRA/PEFT for LLMs) is taught properly in Module 10, be explicit in the module that this lab is exposure, not mastery, so learners do not think Module 6 already covers what Module 10 teaches.
**Awareness Only:** Custom architecture design, distributed GPU training, research-level optimisation, explicitly ML Engineer/research territory.
**Engineering Decision:** Never train from scratch when a pre-trained model exists; fine-tune instead.
**Lab:** 1. MLP in PyTorch for digit classification, explain each layer. 2. Fine-tune a pre-trained image classifier on a small new dataset. 3. Explain a Transformer's attention mechanism in plain English with a worked example. 4. Diagnose an exploding-gradient loss curve without retraining.
**Quick reference:** Neural net vocab table, CNN/RNN/Transformer use-case comparison, fine-tuning checklist.
**Common mistakes:** Assuming deep learning always beats classical ML on tabular data; not normalising inputs; training from scratch when fine-tuning a small dataset would work as well; misreading attention as sequential reading; ignoring GPU memory limits causing OOM crashes.
**Quiz:** Yes - 30 | **Glossary:** `neural-network-layer`, `forward-backpropagation`, `activation-function`, `cnn-computer-vision`, `rnn-lstm`, `transformer-architecture`, `transfer-learning-ai`

---

## Section 4 - LLM Fundamentals, Model Selection, and Prompt Engineering

### Module 7: LLM Fundamentals, Model Selection, and Prompt Engineering
**Status:** CREATE | **Slug:** `llm-fundamentals-model-selection-prompting` | **Difficulty:** INTERMEDIATE
**Scope:** Flagship module, this is where the job starts. Order matters in the writing: fundamentals, then model landscape/selection, then inference basics, then APIs, then prompting last, prompting is one tool, not the whole job. Teach concept-first, provider-example-second, do not center a specific provider's API name (no Assistants API as core content, mention managed agent patterns only briefly and generically if at all).
**Must Know:** What an LLM is (next-token prediction), tokens/tokenization, context window, inference vs training; closed vs open-weight models, reading a model card, model selection as a real tradeoff (capability/latency/context/structured-output/tool-calling/price/data-residency), model routing and fallback models; the request/response pattern most LLM APIs share (often called Chat Completions, don't center the name), structured JSON output, token/cost management, rate limits and retries; zero-shot vs few-shot, reasoning strategies (task decomposition, intermediate verification, and when additional reasoning steps improve reliability, taught as a general engineering behaviour rather than naming chain-of-thought as a specific technique to memorise, this framing ages better as prompting conventions shift), system prompts, temperature.
**Good to Know:** Inference fundamentals, latency/throughput/batching, streaming, quantization and self-hosting tradeoffs at a conceptual level.
**Engineering Decision:** Start with the simplest intervention (prompting, structured output), add retrieval/tools/fine-tuning only when the problem requires it, never as a default (avoid absolute "always" framing).
**Lab:** 1. Benchmark 3 models on the same structured extraction task (accuracy, latency, cost). 2. System prompt for a Swiggy-style support bot, test against off-topic questions. 3. Few-shot JSON extraction validated on 10 inputs. 4. Zero-shot vs chain-of-thought comparison over 10 trials.
**Quick reference:** Request/response shape, prompting technique decision table, temperature guide, token/cost formula, model selection tradeoff table.
**Common mistakes:** Unbounded conversation history inflating cost silently; asking for JSON with no format instruction; high temperature on factual extraction tasks; trusting a confident-sounding claim with no verification; no retry/backoff on rate limits.
**Quiz:** Yes - 30 | **Glossary:** `large-language-model`, `token-tokenization`, `context-window`, `llm-inference`, `zero-shot-few-shot-prompting`, `chain-of-thought-prompting`, `system-prompt`, `temperature-parameter`, `model-selection-tradeoffs`, `model-routing-fallback`

---

## Section 5 - Embeddings, Vector Databases, and AI Data Pipelines

### Module 8: Embeddings, Vector Databases, and AI Data Pipelines
**Status:** CREATE | **Slug:** `embeddings-vector-databases-ai-pipelines` | **Difficulty:** INTERMEDIATE
**Scope:** Flagship, the load-bearing infrastructure under RAG. Keep vector database coverage lean, pgvector as the taught default, one or two alternatives at awareness level only, do not teach several vector databases as required knowledge. Includes the AI data pipeline content the earlier version was missing, per review: ingestion, parsing, metadata, versioning, dedup, PII redaction, not just "split and embed."
**Must Know:** Embeddings and why they beat keyword search on meaning; generating embeddings (OpenAI API vs Sentence Transformers); what a vector database stores, pgvector as default, cosine similarity, approximate nearest neighbour search; the real pipeline (sources -> ingestion -> parsing -> cleaning -> enrichment -> chunking -> embedding -> indexing -> retrieval -> evaluation); document loaders and OCR awareness; metadata, versioning, incremental ingestion; deduplication; PII detection/redaction before embedding or logging.
**Awareness Only:** Dedicated vector databases (Pinecone, Weaviate) for teams that need scale/hybrid search beyond pgvector, name them, do not teach several in depth.
**Engineering Decision:** pgvector when already on Postgres and scale is moderate; a dedicated vector database only once genuine scale or hybrid search needs pgvector can't meet.
**Lab:** 1. Embed 500 Meesho-style product descriptions with Sentence Transformers into pgvector, build a semantic search function. 2. Ingestion pipeline parsing mixed PDF/web docs, dedup near-identical chunks, tag metadata. 3. Add incremental ingestion, updating only changed-document chunks. 4. Add PII detection/redaction before embedding.
**Quick reference:** Embedding model comparison, cosine similarity formula, ANN tradeoff guide, pipeline stage diagram.
**Common mistakes:** Embedding a whole long document as one vector; using a general embedding model on a highly technical corpus; using an inconsistent similarity metric or preprocessing strategy between indexing and querying (whether vectors need explicit normalisation depends on the embedding model and metric in use, the real risk is inconsistency between the two steps, not skipping normalisation universally); exact search on millions of vectors; storing embeddings without source metadata.
**Quiz:** Yes - 30 | **Glossary:** `embedding-vector`, `semantic-search`, `vector-database`, `cosine-similarity`, `approximate-nearest-neighbor`, `document-ingestion-pipeline`, `incremental-ingestion`, `pii-redaction-ai`, `deduplication-chunks`

---

## Section 6 - Retrieval Augmented Generation and Fine-Tuning

### Module 9: Retrieval Augmented Generation for AI Engineers
**Status:** CREATE | **Slug:** `rag-for-ai-engineers` | **Difficulty:** ADVANCED
**Scope:** Flagship module, the single most-used real pattern. Retrieval depth was expanded per review, teach that vector search is one retrieval technique, not RAG itself, do not stop at "chunk, embed, retrieve, generate."
**Must Know:** What RAG solves (corrected framing per review: an LLM does not automatically have access to your private/current data, RAG and tools provide it at runtime, not "the model has no memory"); RAG vs fine-tuning; core retrieval techniques - hybrid search (keyword + semantic), metadata filtering, query rewriting/expansion, and reranking, this is the depth every learner needs; chunking strategy; implementation via direct SDK calls vs LangChain/LlamaIndex; RAG-specific groundedness/retrieval-quality checks, pointing to the full Evaluation module for methodology; debugging retrieval failures (chunk size vs embedding model vs missing filters vs the query itself).
**Awareness Only:** Multi-query retrieval, parent-child retrieval, and contextual retrieval, name these and explain what problem each solves, but do not require mastery of all of them, the flagship capstone project should require implementing one advanced technique beyond the core set, not all three.
**Engineering Decision:** RAG when missing facts/current/company-specific knowledge (most cases); fine-tuning only when facts are right but tone/format/behaviour is wrong and prompting can't fix it.
**Lab:** 1. Complete RAG chatbot over HR policy docs with hybrid retrieval and metadata filtering. 2. Add reranking + query rewriting, measure improvement on ambiguous questions. 3. Implement one advanced technique (multi-query, parent-child, or contextual retrieval) and justify why it fits this specific document set better than the alternatives. 4. Debug a retrieval failure to root cause and fix it.
**Quick reference:** RAG pipeline diagram, chunking decision table, core vs awareness retrieval technique comparison, RAG vs fine-tuning table.
**Common mistakes:** Fixed-size chunking ignoring natural boundaries; retrieving too many chunks and drowning the relevant one in noise; never evaluating groundedness, assuming fluent means correct; embedding-model mismatch between indexing and querying; treating RAG as a one-time build instead of an evolving, re-evaluated system.
**Quiz:** Yes - 30 | **Glossary:** `retrieval-augmented-generation`, `chunking-strategy`, `hybrid-search`, `query-rewriting-expansion`, `retriever-reranker`, `groundedness-hallucination`, `parent-child-retrieval`

### Module 10: Fine-Tuning LLMs (Reduced Depth)
**Status:** CREATE | **Slug:** `llm-fine-tuning-lite` | **Difficulty:** ADVANCED
**Framing:** Deliberately lighter than RAG. Working understanding only, do not expand this further per review, one lab is enough.
**Must Know:** What fine-tuning changes (behaviour/format, not facts), LoRA/PEFT as the practical default, catastrophic forgetting risk.
**Awareness Only:** Full fine-tuning of large models, distributed training infra, explicitly out of scope.
**Engineering Decision:** LoRA/PEFT over full fine-tuning for almost every real case; fine-tune only after confirming the problem is behaviour, not missing facts (a RAG problem).
**Lab:** 1. LoRA fine-tune a small open model on a tone-shifting task, compare to the base model. 2. Test for catastrophic forgetting on unrelated prompts.
**Quick reference:** RAG vs fine-tuning table, LoRA vs full fine-tuning comparison.
**Common mistakes:** Fine-tuning to fix a knowledge gap RAG would have solved faster; narrow dataset causing catastrophic forgetting; prioritising dataset size over quality; skipping base-model comparison; defaulting to full fine-tuning when LoRA achieves the same result cheaper.
**Quiz:** Yes - 30 | **Glossary:** `lora-peft`, `fine-tuning-vs-prompting`, `catastrophic-forgetting`

---

## Section 7 - AI Agents, Workflows, and Reliability Engineering

### Module 11: AI Agents, Workflows, and Reliability Engineering
**Status:** CREATE | **Slug:** `ai-agents-workflows-reliability` | **Difficulty:** ADVANCED
**Scope:** Flagship module, reliability content substantially expanded per review, this is what separates AI engineering from an "agents tutorial." MCP gets a solid working-level treatment but is explicitly NOT expanded into its own module, per review 2's confirmation the current light treatment is correct.
**Must Know:** The reason-act-observe loop as a concept (often called ReAct in the literature, taught as the underlying pattern, not as a framework learners implement manually); deterministic workflows vs autonomous agents (most production systems need less autonomy than a demo suggests); function calling and tool design (clear names/descriptions/narrow scope); structured tool outputs and schema validation; LangGraph for explicit control, CrewAI only once a single agent is proven insufficient; MCP architecture (hosts/clients/servers/tools) at a working level plus building one simple server; agent reliability in full - retries, idempotency, timeout handling, loop detection, hard step/cost limits, checkpointing and state persistence, human-in-the-loop approval for high-risk actions, logging every tool call and decision. The real engineering focus across all of this is tool calling, then state, then orchestration, then validation, then reliability, not any single named prompting pattern.
**Engineering Decision:** Start with a single agent, a small toolset, and reliability guardrails from day one; multi-agent only once a single agent demonstrably can't handle the task.
**Lab:** 1. Single agent with function calling + schema validation for a PhonePe-style refund scenario. 2. Rebuild in LangGraph with a hard step limit and human approval gate. 3. Build a simple MCP server and connect an agent to it. 4. Debug a looping agent from its logs, add idempotent retry logic and a max-step limit.
**Quick reference:** Agent loop diagram, function calling schema template, reliability guardrail checklist (retries/limits/checkpoints/approval).
**Common mistakes:** Overlapping poorly-described tools causing wrong tool selection; no max-step limit letting a confused agent loop indefinitely; executing high-risk actions with no human approval; reaching for multi-agent before proving a single agent can't do it; no logging of intermediate reasoning making failures undebuggable.
**Quiz:** Yes - 30 | **Glossary:** `ai-agent-definition`, `function-calling-tools`, `react-prompting`, `model-context-protocol-mcp`, `multi-agent-orchestration`, `agent-checkpointing`, `agent-idempotency`, `human-in-the-loop-approval`

---

## Section 8 - AI Evaluation and Testing

### Module 12: AI Evaluation and Testing
**Status:** CREATE (NEW) | **Slug:** `ai-evaluation-and-testing` | **Difficulty:** ADVANCED
**Scope:** This module did not exist in the previous draft, review feedback flagged evaluation buried inside RAG and Agents as the single biggest gap. Standalone, high priority, applies across RAG, agents, and production generally, and comes before Production/Safety in sequence so evaluation habits are in place before deployment.
**Must Know - Offline Evaluation:** Golden datasets, LLM-as-judge (and where it breaks down), human evaluation and pairwise comparison, choosing task-specific metrics over generic scores.
**Must Know - RAG Evaluation:** Split this explicitly into two separate questions with two separate metric families, do not let them blur together. Did we retrieve the right information? Measured by retrieval-ranking metrics: recall@k, precision@k, MRR (Mean Reciprocal Rank), context precision and context recall. Did the model use that information correctly? Measured by generation-quality metrics: faithfulness/groundedness (is the answer supported by the retrieved context) and answer relevance (does the answer address the question at all). A RAG system can retrieve perfectly and still generate a poor answer, or retrieve poorly and still generate something that sounds plausible, these are independent failure modes and the module should teach diagnosing which one occurred.
**Must Know - Agent Evaluation:** Task completion rate, tool selection accuracy, trajectory evaluation, failure rate and unnecessary tool calls, cost per successful task.
**Must Know - Production Evaluation and Testing:** Latency/cost/success rate/user feedback as ground truth, drift and regression detection, unit/integration/prompt-regression/adversarial tests, synthetic test generation.
**Engineering Decision:** Build a golden dataset and scoring script before shipping to real users, not after an incident, 20-30 good test cases cost little, an uncaught regression costs more.
**Lab:** 1. Golden dataset (20 Q&A pairs) for the RAG chatbot with LLM-as-judge scoring of faithfulness/relevance. 2. Add recall@k and MRR, split failures into retrieval vs generation causes. 3. Evaluation harness for the agent scoring task completion, tool accuracy, and cost per success across 15 scenarios. 4. Prompt regression test suite, deliberately break a prompt to verify it catches the regression.
**Quick reference:** RAG metric definitions table, agent metric definitions table, testing type comparison (unit/integration/regression/adversarial/synthetic).
**Common mistakes:** No golden dataset, relying on "it seemed to work when I tried it"; using a generic score that doesn't reflect the actual business outcome; evaluating only the final agent result, ignoring trajectory and unnecessary calls; no regression tests, a prompt change silently breaks a previously working case; treating LLM-as-judge as infallible without sanity-checking it against human judgment occasionally.
**Quiz:** Yes - 30 | **Glossary:** `golden-dataset`, `llm-as-judge`, `recall-at-k`, `mean-reciprocal-rank`, `faithfulness-groundedness-eval`, `task-completion-rate`, `trajectory-evaluation`, `prompt-regression-test`, `drift-detection-ai`

---

## Section 9 - Building and Deploying AI Applications

### Module 13: LLMOps and Production AI Systems
**Status:** CHECK REUSE FIRST, then AI-specific delta only | **Slug:** `llmops-production-ai-systems` | **Difficulty:** ADVANCED
**Scope:** Do not re-teach general cloud/Docker/Kubernetes if existing platform modules cover them, this is the biggest scope risk in this module. Cloud section simplified per review, teach the architecture pattern (Application -> AI gateway -> model provider -> observability -> evaluation -> storage) and ONE major provider path in depth, not a checklist of every cloud AI product. Observability expanded per review to include traces/spans, not just logs. Caching and API auth/rate-limiting added as compact production concerns per review.
**Must Know:** FastAPI + Pydantic for serving, streaming responses; timeout and cancellation handling on long-running calls, especially streaming LLM responses and agent runs, a request that never gets a response or a cancellation is as bad as one that errors; API authentication/authorization/rate limiting/tenant isolation (important since APIs can trigger agents taking real actions); Docker for AI services (dependency size, not general Docker teaching); Kubernetes at introductory level only; managed AI infrastructure architecture pattern, managed API vs self-hosting tradeoffs, one cloud path in depth; traces and spans following a request through retrieval/tools/generation, prompt/version tracking with evaluation scores attached to traces, cost attribution and user/session correlation; response/embedding/semantic caching as a compact cost lever.
**Engineering Decision:** Managed model API for almost everything; self-host only once data residency requires it or API cost at real traffic volume exceeds GPU cost.
**Lab:** 1. FastAPI service with streaming, API key auth, and rate limiting, containerised with Docker. 2. Add tracing through retrieval/reranking/generation, attach eval scores to traces. 3. Add response + semantic caching, measure cost reduction on simulated traffic. 4. Deploy to a managed cloud AI service, document the cost difference vs local.
**Quick reference:** FastAPI+Pydantic template, Docker checklist for AI services, managed-infra architecture diagram, cost/cache decision table.
**Common mistakes:** No request logging, can't answer "why did this cost so much" after the fact; no timeout/streaming on long calls leaving users staring at nothing; unpinned dependencies breaking a working local setup in production; self-hosting for cost reasons without calculating real GPU cost at actual traffic; no caching on repeated/near-duplicate requests wasting spend.
**Quiz:** Yes - 30 | **Glossary:** `llmops`, `model-serving-api`, `llm-observability-traces`, `cost-attribution-ai`, `semantic-caching`, `api-rate-limiting-ai`, `ai-gateway`

---

## Section 10 - AI Safety, Ethics, and Responsible AI

### Module 14: AI Safety and Responsible AI
**Status:** CREATE | **Slug:** `ai-safety-responsible-ai` | **Difficulty:** ADVANCED
**Scope:** High priority, genuine differentiator. Frame explicitly in the opening as an advanced competency required before real users, not a prerequisite for a first prototype.
**Must Know:** Prompt injection (direct and indirect via retrieved documents), why RAG is especially exposed, treating retrieved content as data not instructions; bias/fairness testing across demographic phrasings, data privacy and what happens to data sent to third-party APIs; a moderation / content safety layer as the concept, filtering harmful inputs and outputs before they reach a user or downstream system, taught provider-neutral (any given provider's specific moderation API is a current example, not the thing being certified), adversarial testing, per-user tracing for abuse; constraining inputs/outputs, matching guardrail intensity to actual risk level (an internal tool needs less than a public chatbot).
**Engineering Decision:** Add moderation and injection defences before launch for anything customer-facing or action-taking, the cost is milliseconds, the cost of skipping it is a real incident.
**Lab:** 1. Prompt-inject the RAG chatbot via a hidden document instruction, observe and defend. 2. Wrap a moderation API around borderline inputs. 3. Test the same question in five demographic framings for consistency. 4. Write a one-page responsible AI checklist for a fraud-detection chatbot.
**Quick reference:** Injection defence checklist, moderation integration pattern, pre-launch safety checklist.
**Common mistakes:** Treating retrieved text as trustworthy instructions; launching customer-facing with no moderation, assuming base model safety training is enough; testing fairness once informally instead of a repeatable suite; letting an agent execute high-risk actions with no human approval; over-engineering safety for a low-risk internal tool at the expense of a genuinely higher-risk surface.
**Quiz:** Yes - 30 | **Glossary:** `prompt-injection-attack`, `indirect-prompt-injection`, `ai-bias-fairness`, `content-moderation-api`, `adversarial-testing-ai`, `responsible-ai-principles`

---

## Section 11 - Specialisation - Choose Your Direction

### Module 15: Advanced AI Specialisations
**Status:** CREATE | **Slug:** `advanced-ai-specialisations` | **Difficulty:** ADVANCED
**Scope:** Menu, not a checklist, the module's opening paragraph must state explicitly: choose one track, these are not cumulative requirements. Reprioritised per review: Advanced LLM and Agent Engineering, Multimodal, Computer Vision, and Voice AI (new) lead; Language AI (renamed from NLP, deprioritised) still covers classical + LLM-hybrid text techniques; RL stays awareness-only.
**Teach:** Advanced LLM and Agent Engineering (advanced context engineering, multi-tool orchestration, deeper agent evaluation and reliability patterns for teams building agent products as their primary focus); Multimodal AI (vision-capable/image-gen APIs taught pattern-first, one real multimodal app); Computer Vision (OpenCV basics, YOLO object detection, a shelf/inventory use case); Voice AI (speech-to-text/text-to-speech, streaming audio, turn detection and interruption handling, tool calling under latency constraints); Language AI (Regex/TF-IDF/Word2Vec/Naive Bayes, when classical beats an LLM, hybrid systems with an LLM fallback); Reinforcement Learning at awareness level only (reward/penalty learning, RLHF conceptually, full RL explicitly out of scope).
**Lab:** 1. LLM/Agent: multi-tool orchestration with 3+ tools, logged and evaluated. 2. CV: YOLO shelf-counting system. 3. Voice: simple voice agent with tool call and measured latency. 4. Language AI: hybrid regex+classical+LLM-fallback classifier.
**Quiz:** No - menu module | **Glossary:** `multimodal-ai`, `voice-ai-turn-detection`, `computer-vision-track-ai`, `language-ai-hybrid`, `reinforcement-learning-basics`

---

## Section 12 - Capstone - AI Engineer Portfolio

### Capstone Projects (Required 1-3, Optional 4-5)
**Status:** CREATE | **Slug:** `ai-engineer-capstone-projects` | **Note:** Project deliverables, not a Module, not counted in module/quiz totals above.
**Required 1 - Production RAG Chatbot:** Ingestion, hybrid retrieval + metadata filtering + reranking, golden-dataset evaluation, injection defences + moderation. Deliverable: repo + eval script + README.
**Required 2 - Reliable AI Agent:** Function calling + schema validation + hard limits + retries + human approval, built in LangGraph, evaluated on task completion/tool accuracy/cost-per-success. Deliverable: demo video showing a normal case and a correctly-blocked case.
**Required 3 - Deployed AI Service:** Project 1 or 2 wrapped in FastAPI + auth, containerised, traced, cached, deployed to a managed cloud AI service. Deliverable: repo + architecture diagram + cost report.
**Optional 4 - Multi-Agent System:** Comparison doc proving a single agent couldn't handle the task, with cost/latency data.
**Optional 5 - Fine-Tuning Deep Dive:** LoRA before/after comparison with justification for choosing fine-tuning over RAG/prompting.
**Quiz:** No - evaluated by deliverable

### Module 16: AI Engineer Interview Preparation
**Status:** CREATE | **Slug:** `ai-engineer-interview-prep` | **Difficulty:** INTERMEDIATE
**Scope:** Job-ready framing, not senior. Salary lives only here, softened per review, illustrative and skewed toward strong product-company outcomes, not typical medians, not a guarantee.
**Teach:** Round structure (Python/SQL screen, ML fundamentals, AI system design, live/take-home project, behavioural); system design template and common questions (RAG chatbot design, safe agent design, evaluation pipeline design); what a strong portfolio shows (deployed + evaluated + safety-documented, not just a notebook); compensation bands with the softened disclaimer language.
**Bands:** Junior 10-20 LPA, AI Engineer 20-45 LPA, Senior 45-90 LPA, Lead/Staff 90-160 LPA, all framed as illustrative per the roadmap's own disclaimer.
**Quiz:** No

---

## Glossary - All Terms

```
Foundations: python-oop-ai, virtual-env-ai, jupyter-notebook, google-colab-gpu,
list-comprehension-python, numpy-array, pandas-dataframe-ai, data-cleaning-ai,
sql-joins-ai, train-test-split (+ git-workflow-ai, github-actions-ai,
requirements-txt-ai if Module 3 is written new)

Math and ML: linear-algebra-vectors, gradient-descent-math, probability-distribution,
hypothesis-testing-ai, p-value, eigenvalues-eigenvectors, central-limit-theorem,
supervised-vs-unsupervised, overfitting-underfitting, bias-variance-tradeoff,
cross-validation, precision-recall-f1, roc-auc-curve, hyperparameter-tuning,
random-forest, gradient-boosting

Deep Learning: neural-network-layer, forward-backpropagation, activation-function,
cnn-computer-vision, rnn-lstm, transformer-architecture, transfer-learning-ai

LLM Fundamentals: large-language-model, token-tokenization, context-window,
llm-inference, zero-shot-few-shot-prompting, chain-of-thought-prompting,
system-prompt, temperature-parameter, model-selection-tradeoffs, model-routing-fallback

Embeddings and Pipelines: embedding-vector, semantic-search, vector-database,
cosine-similarity, approximate-nearest-neighbor, document-ingestion-pipeline,
incremental-ingestion, pii-redaction-ai, deduplication-chunks

RAG and Fine-Tuning: retrieval-augmented-generation, chunking-strategy, hybrid-search,
query-rewriting-expansion, retriever-reranker, groundedness-hallucination,
parent-child-retrieval, lora-peft, fine-tuning-vs-prompting, catastrophic-forgetting

Agents: ai-agent-definition, function-calling-tools, react-prompting,
model-context-protocol-mcp, multi-agent-orchestration, agent-checkpointing,
agent-idempotency, human-in-the-loop-approval

Evaluation: golden-dataset, llm-as-judge, recall-at-k, mean-reciprocal-rank,
faithfulness-groundedness-eval, task-completion-rate, trajectory-evaluation,
prompt-regression-test, drift-detection-ai

Production: llmops, model-serving-api, llm-observability-traces,
cost-attribution-ai, semantic-caching, api-rate-limiting-ai, ai-gateway

Safety: prompt-injection-attack, indirect-prompt-injection, ai-bias-fairness,
content-moderation-api, adversarial-testing-ai, responsible-ai-principles

Specialisation: multimodal-ai, voice-ai-turn-detection, computer-vision-track-ai,
language-ai-hybrid, reinforcement-learning-basics
```

---

## Do NOT Duplicate

| Existing content | Relationship to this roadmap |
|---|---|
| Data Engineering's Python module | Check reuse before Module 1, write only the AI-specific delta if attached |
| Existing Git/GitHub module | Check reuse before Module 3 |
| DevOps/Cloud Engineering Docker/K8s/cloud modules | Reference only, Module 13 covers the AI-specific delta only |

**Action required before writing:** confirm reuse decisions for Modules 3 and 13 before writing them in full.