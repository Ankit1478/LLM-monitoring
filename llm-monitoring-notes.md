# LLM Monitoring — Complete Study Notes

> A beginner-friendly guide to understanding LLM monitoring, ending with hands-on Langfuse.
> Read this once → you'll be ready to build a video or production LLM monitoring system.

---

## Table of Contents

1. [Phase 1 — Foundations](#phase-1--foundations)
2. [Phase 2 — Core Monitoring Concepts](#phase-2--core-monitoring-concepts)
3. [Phase 3 — LLM-Specific Concerns](#phase-3--llm-specific-concerns)
4. [Phase 4 — Langfuse Hands-On (Main Phase)](#phase-4--langfuse-hands-on-main-phase)
5. [Phase 5 — System Design](#phase-5--system-design)
6. [Glossary (Jargon Explained Simply)](#glossary-jargon-explained-simply)
7. [Video Script Outline](#video-script-outline)

---

# Phase 1 — Foundations

## Goal
Understand what an LLM call actually looks like, how it's priced, and why it's harder to monitor than a normal API.

---

## 1.1 What an LLM API Call Is

An LLM (Large Language Model) like GPT-4 or Claude is accessed via an API. You send a **prompt**, you get back a **completion** (the model's answer).

**A simple example (OpenAI):**

```python
response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is 2+2?"}
    ],
    temperature=0.7
)
```

**Key parts:**
- `model` — which LLM to use (gpt-4o, claude-opus, etc.)
- `messages` — the conversation history (system + user + assistant turns)
- `temperature` — randomness (0 = deterministic, 1 = creative)
- `max_tokens` — limit on response length

**The response includes:**
- The generated text
- **Token usage** (input tokens + output tokens) — this is what you pay for

📖 **Read:** [OpenAI Chat Completions Guide](https://platform.openai.com/docs/guides/text-generation)

---

## 1.2 Tokens & Pricing

### What is a token?
A **token** is a chunk of text the model processes. Roughly:
- 1 token ≈ 4 characters in English
- 1 token ≈ 0.75 words
- "Hello world" ≈ 2 tokens

### Why tokens matter
- You pay **per token** (both input and output)
- **Output tokens cost 3–5x more** than input tokens
- Long prompts + long answers = expensive

### Example pricing (GPT-4o, approx)
- Input: $2.50 per 1 million tokens
- Output: $10.00 per 1 million tokens

📖 **Try it:** [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — paste text and see how it splits into tokens.

📖 **Pricing:** [OpenAI Pricing Page](https://openai.com/api/pricing)

---

## 1.3 Why LLMs Are Hard to Monitor

Normal APIs are easy: you get a `200 OK` or `500 error`. LLMs are different.

### The 4 Big Problems

**1. Non-deterministic outputs**
Same input → different output every time. You can't write `assertEqual()` tests.

**2. Hidden costs**
Each call uses a variable number of tokens. A small prompt can produce a long expensive answer.

**3. Quality is subjective**
There's no HTTP status code for "this answer is wrong." A confident hallucination still returns `200 OK`.

**4. Multi-step chains**
Real apps do: user query → search docs → call LLM → call tool → call LLM again → final answer.
You need to trace ALL these steps, not just the final call.

📖 **Read:** [Langfuse — LLM Observability Overview](https://langfuse.com/docs/observability/overview)

---

## Phase 1 Summary

You should now be able to answer:
> **"Why can't I just use normal logs or Datadog for my LLM app?"**

Answer: Because LLM apps have unique problems — non-determinism, token costs, subjective quality, and multi-step chains — that traditional monitoring tools don't capture.

---

# Phase 2 — Core Monitoring Concepts

## Goal
Learn the building blocks of LLM observability: traces, spans, and the key metrics to track.

---

## 2.1 Traces & Spans (Most Important Concept)

### What is a Trace?
A **trace** is the full record of ONE user request from start to finish.

### What is a Span?
A **span** is ONE step inside that trace.

### Visual example
Imagine a user asks your chatbot: *"What's our refund policy?"*

```
TRACE: "user chat request"
  ├─ SPAN: embed user query (turn text into numbers)
  ├─ SPAN: vector database search (find relevant docs)
  ├─ SPAN: LLM call (generate answer from docs)
  └─ SPAN: format response (clean up output)
```

- The **whole tree** = 1 trace
- Each **branch** = 1 span
- Spans can have children (nested)

> 💡 **Think of it like a flame graph** — a horizontal timeline showing what happened, in what order, and how long each step took.

📖 **Read:** [OpenTelemetry Traces Concept](https://opentelemetry.io/docs/concepts/signals/traces/)
(*Note: OpenTelemetry is just the industry standard way to record traces. Don't worry about implementation details yet — just understand the trace/span idea.*)

---

## 2.2 How Traces Apply to LLM Apps

In Langfuse, there's a special span type called a **Generation**.

- **Span** = any step (search, format, tool call)
- **Generation** = a span specifically for LLM calls. It captures:
  - The prompt sent
  - The completion received
  - The model used
  - Input + output tokens
  - Cost (calculated automatically)

### A typical LLM trace tree

```
TRACE: "user chat request"
  ├─ SPAN: embed user query
  ├─ SPAN: vector DB retrieval
  ├─ GENERATION: LLM call (prompt + completion + tokens + cost)
  └─ SPAN: format response
```

📖 **Read:** [Langfuse Tracing Concept](https://langfuse.com/docs/tracing)

---

## 2.3 Key Metrics to Track

| Metric | What it measures | Why it matters |
|--------|------------------|----------------|
| **Latency** | Total time for the request | User experience |
| **TTFT** | Time To First Token (streaming) | Perceived speed |
| **Token usage** | Input + output tokens | Cost driver |
| **Cost** | Tokens × model price | Budget control |
| **Error rate** | Failed calls, timeouts, content filter blocks | Reliability |
| **Quality signals** | 👍/👎 feedback, eval scores | Output correctness |

### Jargon explained
- **TTFT (Time To First Token)** — In streaming mode, how long until the first word appears. Matters because users feel speed by when text *starts* showing, not when it *finishes*.

---

## 2.4 Sessions & Users

### Session
A **session** groups multiple traces together. Example: a full chat conversation has many user messages = many traces = one session.

### User ID
Tag each trace with a user ID to see:
- Cost per user
- Which users hit errors
- Power users vs casual users

📖 **Read:** [Langfuse Sessions](https://langfuse.com/docs/tracing-features/sessions)

---

## Phase 2 Summary

You should now be able to **draw on a whiteboard**:
> "Here's a user request → here's the trace → here are the spans inside → here's what we measure at each step."

---

# Phase 3 — LLM-Specific Concerns

## Goal
Understand the failures that ONLY happen with LLMs: hallucination, quality scoring, prompt drift, RAG issues, agent loops.

---

## 3.1 Hallucination — The #1 Problem

**Definition:** The LLM makes up information that sounds correct but isn't.

### 3 Types

| Type | Example |
|------|---------|
| **Factual** | "The Eiffel Tower is in London." (Just wrong) |
| **Faithfulness** | You give it a doc saying "price is $50", it says "$80" (ignores your data) |
| **Instruction** | You ask for JSON, it returns plain text (ignores your prompt) |

**Why it's dangerous:** Users trust confident answers. Wrong answers destroy trust.

---

## 3.2 Evaluation Methods (How to Score LLM Output)

Since there's no "200 OK" for quality, you need **evals** (evaluations).

| Method | How it works | Cost | Speed | Accuracy |
|--------|--------------|------|-------|----------|
| **User Feedback** | 👍/👎 buttons, star ratings | Free | Real-time | Real signal |
| **LLM-as-Judge** | Another LLM rates the output | $ | Fast | ~80% |
| **Rule-based** | Regex, JSON schema, length checks | Free | Instant | 100% (for rules) |
| **Human Review** | Team manually labels samples | $$$ | Slow | Gold standard |

### Jargon explained
- **LLM-as-Judge** — Use a second LLM (often GPT-4) to score the first LLM's output. Example: "Rate this answer's helpfulness 1–5."
- **Regex** — A pattern for matching text. Useful for checking format (e.g., "does the output contain a valid email?").

### Rule of thumb
1. Start with **user feedback** (cheapest, real signal)
2. Add **rule-based** checks for format (valid JSON, length)
3. Scale with **LLM-as-judge**
4. Use **human review** for critical samples only

📖 **Read:** [Langfuse Evaluations Overview](https://langfuse.com/docs/scores/overview)

---

## 3.3 Prompt Management

### The Problem
You tweak a prompt → some old features break → no one notices for 2 weeks.

### The Solution
Treat prompts like code:
- **Versioning** — v1, v2, v3 (with history)
- **A/B testing** — run v1 and v2 in parallel, compare quality
- **Regression testing** — keep a test set of questions, re-run them when the prompt changes

**Track:** Which prompt version was used in each trace.

📖 **Read:** [Langfuse Prompt Management](https://langfuse.com/docs/prompts/get-started)

---

## 3.4 RAG Monitoring

### What is RAG?
**RAG = Retrieval-Augmented Generation**. The LLM looks up your documents before answering. Example: a chatbot that searches your help docs.

### Why it needs its own monitoring
RAG has 2 steps: **retrieval** (find docs) + **generation** (write answer). Either can fail.

### 3 Key Metrics
| Metric | Question it answers |
|--------|---------------------|
| **Context Relevance** | Did the retriever fetch the RIGHT documents? |
| **Faithfulness** | Does the answer USE the retrieved documents? |
| **Answer Relevance** | Does the answer ADDRESS the user's question? |

**Common failure:** Retrieval is perfect, but the LLM ignores the docs and hallucinates anyway.

📖 **Read:** [Ragas — RAG Evaluation Metrics](https://docs.ragas.io/en/stable/concepts/metrics/)

---

## 3.5 Agents & Tool Calls

### What is an Agent?
An LLM that can call **tools** (search, calculator, send email) in a loop until a task is done.

### What to Monitor
- **Tool call success rate** — Did the tool return valid data?
- **Loop detection** — Is the agent stuck calling the same tool repeatedly?
- **Step count** — How many steps to finish? (cost indicator)
- **Task completion** — Did it actually solve the user's request?

---

## Phase 3 Summary

You should now be able to explain:
> **"Monitoring LLMs isn't just latency and errors — it's also: is the answer correct? Is it grounded in retrieved data? Did the prompt change break things? Is the agent looping?"**

---

# Phase 4 — Langfuse Hands-On (Main Phase)

## Goal
Set up Langfuse, instrument an LLM app, and see traces in the dashboard.

---

## 4.1 What is Langfuse?

**Langfuse** is an open-source LLM observability platform. It captures traces, costs, prompts, and evals — all in one tool.

### Why Langfuse (vs others)
- **Open source** — self-host it (your data stays yours)
- **Framework-agnostic** — works with OpenAI SDK, LangChain, LlamaIndex, raw HTTP
- **Built-in evals + prompt management** — no need for 3 separate tools
- **Async ingestion** — sending traces doesn't slow your app down

### Jargon explained
- **Async ingestion** — Your app fires off the trace in the background (doesn't wait for Langfuse to respond). So Langfuse adds **zero latency** to your user-facing requests.
- **Self-host** — Run Langfuse on your own server instead of using their cloud. Useful for privacy/compliance.

📖 **Main docs:** [langfuse.com/docs](https://langfuse.com/docs)

---

## 4.2 Setup Options

### Option A — Langfuse Cloud (easiest)
1. Sign up at [cloud.langfuse.com](https://cloud.langfuse.com)
2. Create a project
3. Get your API keys (public + secret)

### Option B — Self-Host (Docker)
```bash
git clone https://github.com/langfuse/langfuse.git
cd langfuse
docker compose up
```
Then open `http://localhost:3000`.

📖 **Self-host guide:** [Langfuse Self-Hosting](https://langfuse.com/self-hosting)

---

## 4.3 Instrument Your First LLM Call (Python)

### Install
```bash
pip install langfuse openai
```

### Set env vars
```bash
export LANGFUSE_PUBLIC_KEY="pk-..."
export LANGFUSE_SECRET_KEY="sk-..."
export LANGFUSE_HOST="https://cloud.langfuse.com"
```

### Easiest way — Use the OpenAI drop-in wrapper
```python
from langfuse.openai import openai  # only change vs normal OpenAI

response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "What is LLM monitoring?"}]
)
print(response.choices[0].message.content)
```

**That's it.** Open the Langfuse dashboard → you'll see the trace, prompt, completion, tokens, cost, and latency.

---

## 4.4 Adding Custom Spans (for multi-step apps)

Use the `@observe()` decorator:

```python
from langfuse.decorators import observe
from langfuse.openai import openai

@observe()
def retrieve_docs(query):
    # your vector DB code
    return ["doc1", "doc2"]

@observe()
def answer_question(query):
    docs = retrieve_docs(query)
    response = openai.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": f"Use these docs: {docs}"},
            {"role": "user", "content": query}
        ]
    )
    return response.choices[0].message.content

answer_question("What's our refund policy?")
```

Now the dashboard shows the full trace tree: `answer_question` → `retrieve_docs` → LLM generation.

📖 **Read:** [Langfuse Python SDK](https://langfuse.com/docs/sdk/python/decorators)

---

## 4.5 Dashboard Walkthrough

In the Langfuse UI you'll find:
- **Traces** — every request, with full tree, prompt, completion
- **Sessions** — grouped traces (one conversation)
- **Users** — per-user activity and cost
- **Dashboard** — charts: cost over time, latency p95, error rate
- **Prompts** — versioned prompt library
- **Evals** — scores attached to traces (manual or automated)
- **Datasets** — test sets for regression testing

---

## 4.6 Adding Evals

### Manual feedback (from your app)
```python
from langfuse import Langfuse

langfuse = Langfuse()
langfuse.score(
    trace_id="...",
    name="user_feedback",
    value=1,  # 1 for thumbs up, 0 for thumbs down
)
```

### LLM-as-Judge (automated)
Set this up in the Langfuse UI: pick a model, define a scoring prompt, choose which traces to evaluate. Langfuse runs it automatically.

📖 **Read:** [Langfuse Scores & Evals](https://langfuse.com/docs/scores/overview)

---

## 4.7 Prompt Management in Langfuse

### Save a prompt
In the UI: create a prompt named `support-bot-v1` with text + variables.

### Use it in code
```python
prompt = langfuse.get_prompt("support-bot-v1")
compiled = prompt.compile(user_question="What's the refund policy?")

response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": compiled}]
)
```

Now if you update the prompt in the UI, your code uses the new version automatically.

---

## Phase 4 Summary

You should now have:
- A working Langfuse setup (cloud or local)
- One LLM app instrumented with traces
- Visibility into prompts, tokens, costs, and latency

---

# Phase 5 — System Design

## Goal
Understand how Langfuse works under the hood — useful for the architecture diagram in your video.

---

## 5.1 Architecture (High Level)

```
┌──────────────┐
│   Your App   │
│  (Python/TS) │
└──────┬───────┘
       │
       │ 1. LLM call → OpenAI / Anthropic
       │ 2. Trace sent (async, background)
       ▼
┌──────────────────────────────────────┐
│       Langfuse SDK (client)          │
│  - Batches events                    │
│  - Sends async (no latency added)    │
└──────┬───────────────────────────────┘
       │  HTTPS
       ▼
┌──────────────────────────────────────┐
│       Langfuse Server                │
│  - API ingestion                     │
│  - Auth & multi-tenancy              │
└──────┬───────────────────────────────┘
       │
       ├──> Postgres (metadata: users, projects, prompts)
       ├──> ClickHouse (analytics: traces, spans, metrics)
       └──> Redis (queues + cache)

       │
       ▼
┌──────────────────────────────────────┐
│       Langfuse UI (Dashboard)        │
│  - Traces, costs, evals, prompts     │
└──────────────────────────────────────┘
```

---

## 5.2 Why These Components?

### Jargon explained
- **Postgres** — Standard SQL database. Used here for the "boring" data: user accounts, project settings, prompt templates. Strong consistency, slower for analytics.
- **ClickHouse** — A database built for fast analytics on huge tables. Used here for traces and spans (millions of rows). Lets the dashboard show "cost per day for the last 30 days" in milliseconds.
- **Redis** — In-memory key-value store. Used for queues (buffer incoming traces) and caching.
- **Async ingestion** — Your app sends traces in the background. Even if Langfuse is slow/down, your app keeps running.

### Why separate Postgres + ClickHouse?
- Postgres is great for transactional data but slow for analytics on billions of rows.
- ClickHouse is great for analytics but not for transactional updates.
- Using both = best of both worlds.

---

## 5.3 Production Concerns

### Sampling
At high traffic, logging every request is expensive. **Sample** (e.g., log 10%) for routine traffic; log 100% for errors.

### PII Redaction
**PII = Personally Identifiable Information** (names, emails, credit cards). Strip it before sending traces. Langfuse supports masking via SDK config.

### Cost
Langfuse Cloud is free up to a quota. Self-hosting = your infra cost (small for most apps).

---

# Glossary (Jargon Explained Simply)

| Term | Meaning |
|------|---------|
| **APM** | Application Performance Monitoring (e.g., Datadog, New Relic). Tracks latency, errors. NOT built for LLMs. |
| **OpenTelemetry** | An open standard for sending traces/metrics/logs. Like USB-C for observability. |
| **Trace** | The full record of one user request. |
| **Span** | One step inside a trace. |
| **Generation** | A span specifically for an LLM call (Langfuse term). |
| **Token** | A chunk of text (~4 characters). You pay per token. |
| **TTFT** | Time To First Token — how fast streaming output starts. |
| **Hallucination** | LLM makes up wrong info confidently. |
| **RAG** | Retrieval-Augmented Generation — LLM + your docs. |
| **Agent** | An LLM that calls tools in a loop. |
| **Eval** | A score for output quality. |
| **LLM-as-Judge** | Using a second LLM to score the first one's output. |
| **PII** | Personally Identifiable Information (names, emails). |
| **Async ingestion** | Sending data in the background so it doesn't slow your app. |
| **Self-hosting** | Running the tool on your own server. |
| **ClickHouse** | A fast analytics database. |
| **Postgres** | A standard relational database. |
| **Sampling** | Logging only a fraction of requests to save cost. |

---

# Video Script Outline

Use this as a guide when filming.

### 1. Hook (15s)
> "Your LLM app works in demos but fails in production. Here's why — and how to fix it with Langfuse."

### 2. The Problem (30s)
- LLMs are non-deterministic
- Costs spiral (token usage hidden)
- Hallucinations look like normal responses
- Traditional APM (Datadog) doesn't capture prompts/tokens

### 3. What to Monitor (45s)
- **Traces** — full request flow
- **Cost & tokens** — per request, user, feature
- **Latency** — per model and step
- **Quality** — evals, user feedback, hallucination scores
- **Prompts** — versioning, A/B tests

### 4. System Design with Langfuse (90s)
Show the architecture diagram from Phase 5. Explain:
- SDK sends traces async (zero latency)
- Server stores in Postgres (metadata) + ClickHouse (analytics)
- Dashboard reads from ClickHouse

### 5. Live Demo (60s)
- Show `from langfuse.openai import openai` (one-line change)
- Make a call
- Open dashboard → trace appears with prompt, tokens, cost
- Show nested spans (RAG retrieval → LLM call)

### 6. Why Langfuse (30s)
- Open source, self-hostable
- Framework-agnostic
- Built-in evals + prompt management

### 7. CTA (10s)
> "Follow for more LLM infra content. Code + this guide in the repo link below."

---

# All Resources (Single List)

### Foundations
- [OpenAI Chat Completions Guide](https://platform.openai.com/docs/guides/text-generation)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [OpenAI Pricing](https://openai.com/api/pricing)
- [Langfuse — Observability Overview](https://langfuse.com/docs/observability/overview)

### Tracing Concepts
- [OpenTelemetry Traces Concept](https://opentelemetry.io/docs/concepts/signals/traces/)
- [Langfuse Tracing](https://langfuse.com/docs/tracing)
- [Langfuse Sessions](https://langfuse.com/docs/tracing-features/sessions)

### LLM-Specific
- [Langfuse Evaluations](https://langfuse.com/docs/scores/overview)
- [Langfuse Prompt Management](https://langfuse.com/docs/prompts/get-started)
- [Ragas RAG Metrics](https://docs.ragas.io/en/stable/concepts/metrics/)

### Langfuse Hands-On
- [Langfuse Main Docs](https://langfuse.com/docs)
- [Langfuse Python SDK](https://langfuse.com/docs/sdk/python/decorators)
- [Langfuse Self-Hosting](https://langfuse.com/self-hosting)
- [Langfuse GitHub](https://github.com/langfuse/langfuse)

---

**End of notes. Good luck with the video! 🎬**
