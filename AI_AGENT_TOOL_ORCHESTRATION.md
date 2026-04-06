# AI Agent Tool Orchestration — Interview Guide

Use this doc to explain **LLM tool calling** (also called **function calling**) in interviews. The first sections are **general**—any interviewer can follow them without knowing our codebase. A short **work experience** section and an **optional appendix** tie the ideas to Convin Activate.

---

## 1. What problem does tool calling solve?

Large language models are strong at language and reasoning, but they **do not** have reliable access to:

- **Live or private data** (your database, CRM, order status today)
- **Accurate arithmetic** on large or business-critical numbers
- **Side effects** (send an email, book a slot, charge a card)

**Tool calling** means: the model does **not** perform those actions itself. Instead, it outputs a **structured request** (“call function X with arguments Y”). Your **application** runs the real code (HTTP client, DB query, calendar API), then you feed the **result** back into the model (or show it to the user). The LLM becomes a **router and explainer**, not the executor.

---

## 2. How tool calling works (general)

### 2.1 The “contract”: tool definitions

Before the model can use tools, you send **tool definitions** (schemas). Each tool usually has:

- A **name** (e.g. `get_order_status`)
- A **natural-language description** so the model knows *when* to use it
- **Parameters** (often JSON Schema): field names, types, which are required

The model never sees your implementation—only this contract.

### 2.2 How does the model decide which tool to call?

**Your application does not usually pick the tool with hand-written `if/else` rules.** With **`tool_choice: auto`**, the **LLM** chooses zero, one, or several tools in a single completion. The decision is **not** a separate “classifier service”—it comes from the same forward pass that generates text, using:

| Signal | Role |
|--------|------|
| **User message + history** | What the user is trying to do (“check my order” vs “book Tuesday”). |
| **Each tool’s `name` and `description`** | Main signal for *when* that tool applies. The model matches intent to descriptions (semantic similarity baked into the model). |
| **Parameter schemas** | Hints for *what* to extract (`order_id` vs `phone_number`). |
| **System prompt** | Global rules (“prefer tools for live data”, “never guess order status”). |

So the “agent” is really: **context + tool list + model weights** → output either **`tool_calls`** (with a **`function.name`** per call) or plain **`content`**.

**Practical tips (what you actually tune):**

- Make **descriptions distinct** so two tools are not both “for customer data.”
- Prefer **specific** parameter descriptions (`order_id`, not `id`).
- If only **one** tool should run in a pipeline step, **narrow** what you pass in `tools` for that request (smaller set = less ambiguity).
- Use **`tool_choice: required`** or **force a named tool** only when you *know* you need structured output (e.g. extraction), not for open-ended chat.

**In our product (Convin Activate):** the set of tools is **campaign/agent configuration** (which custom APIs, RAG indexes, calendars, etc. exist). The model still chooses among *that* set using the same mechanism; we add **guardrails** (e.g. only attach tools when the last message is from the customer, channel rules) so tools are not offered in the wrong situations.

### 2.3 What the model returns

On each turn, the API can return either:

- **Normal text** (a reply to the user), or  
- **One or more tool calls**: function name + **arguments** (typically JSON)

Your service **parses** those calls. The model does **not** run HTTP or SQL; **your code** does.

### 2.4 Who runs the tools?

**Always your backend (or a trusted agent runtime).** Typical steps:

1. Receive user message + conversation context.
2. Call the LLM with **messages** + **available tools**.
3. If the response is a tool call → **validate** arguments → **execute** the matching handler (API, DB, RAG search, calculator).
4. Append a **tool result** message to the conversation (many APIs use a dedicated “tool” or “function” role).
5. Call the LLM **again** with the updated history so it can **phrase the final answer** in natural language.

Steps 3–5 can repeat if the workflow needs multiple tools (e.g. look up ID, then fetch details).

### 2.5 “Tool choice”

Providers usually let you configure:

- **`auto`** — the model decides whether to answer from knowledge or call a tool  
- **`required` / forced tool** — used when you *know* you need structured extraction (e.g. parse fields from unstructured text)

This affects safety and cost: more tools and broader descriptions can increase mistaken tool use; stricter prompts and validation reduce that.

### 2.6 How a tool is actually “called” (runtime)

The word **call** here means **your application** does the work—not the LLM.

1. **Request:** Your backend sends a **chat completion** (or equivalent) with `messages` plus a **`tools`** list (function schemas).
2. **Decision:** The model responds with either **plain text** or **`tool_calls`** on the assistant message.
3. **Parse:** For each `tool_call`, you read `function.name` and parse `function.arguments` (JSON string) into a struct or map.
4. **Execute:** You dispatch to your code: e.g. `get_order_status("ORD-123")` → HTTP GET to your API → JSON result.
5. **Return result to the model:** You append new messages to the thread: the assistant message that contained `tool_calls`, then one **`tool`** message per call, with **`tool_call_id`** matching the id from step 2, and `content` = stringified tool output (often JSON).
6. **Synthesis:** You call the chat API **again** with this longer history. The model usually answers with **normal `content`** (no more tools), using the tool output as facts.

So: **tool calling = structured output from the LLM + real execution in your service + optional second (or third) completion to speak to the user.**

### 2.7 Example: chat completion — request shape and two response shapes

Below is a **representative** shape (OpenAI-style **Chat Completions** with `tools`). Other vendors use the same ideas; field names may differ slightly.

**First request** — user asks something that needs live data; you attach one tool:

```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "You help customers with order questions. Use tools when you need live data."
    },
    {
      "role": "user",
      "content": "What is the status of order ORD-123?"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_order_status",
        "description": "Returns the current status and ETA for an order.",
        "parameters": {
          "type": "object",
          "properties": {
            "order_id": {
              "type": "string",
              "description": "Customer-facing order id"
            }
          },
          "required": ["order_id"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

**First response** — model asks to run the tool (note: `content` may be `null`; `finish_reason` is often `tool_calls`):

```json
{
  "id": "chatcmpl-example",
  "model": "gpt-4o",
  "choices": [
    {
      "index": 0,
      "finish_reason": "tool_calls",
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "get_order_status",
              "arguments": "{\"order_id\":\"ORD-123\"}"
            }
          }
        ]
      }
    }
  ]
}
```

Your code parses `arguments`, runs `get_order_status`, then builds a **second request** that includes the assistant `tool_calls` **and** a `tool` message with the outcome:

```json
{
  "model": "gpt-4o",
  "messages": [
    { "role": "system", "content": "You help customers with order questions. Use tools when you need live data." },
    { "role": "user", "content": "What is the status of order ORD-123?" },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [
        {
          "id": "call_abc123",
          "type": "function",
          "function": {
            "name": "get_order_status",
            "arguments": "{\"order_id\":\"ORD-123\"}"
          }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_abc123",
      "content": "{\"status\":\"shipped\",\"eta_days\":2}"
    }
  ],
  "tools": [ "..." ]
}
```

**Second response** — model turns the tool JSON into a natural answer (typical `finish_reason`: `stop`):

```json
{
  "choices": [
    {
      "finish_reason": "stop",
      "message": {
        "role": "assistant",
        "content": "Your order ORD-123 has shipped and should arrive in about 2 days."
      }
    }
  ]
}
```

**Direct answer (no tool):** If the user had said something that does not need live data, the first response might look like:

```json
{
  "choices": [
    {
      "finish_reason": "stop",
      "message": {
        "role": "assistant",
        "content": "I can look that up if you tell me your order ID."
      }
    }
  ]
}
```

No `tool_calls` array—only `content`.

---

## 3. Typical end-to-end flow (language-agnostic)

```mermaid
sequenceDiagram
    participant User
    participant App as Your application
    participant LLM
    participant Tool as Tool implementation

    User->>App: Message + context
    App->>LLM: Chat completion + tool schemas
    alt Model answers directly
        LLM->>App: Text reply
        App->>User: Reply
    else Model requests a tool
        LLM->>App: Tool name + JSON arguments
        App->>Tool: Execute (HTTP, DB, RAG, etc.)
        Tool->>App: Structured result or error
        App->>LLM: Tool result appended to thread
        LLM->>App: Final natural-language answer
        App->>User: Reply
    end
```

**Interview one-liner:** *“We expose schemas to the model; it emits structured calls; our service executes real I/O and passes results back; the model turns that into user-facing text.”*

---

## 4. Common tool types (examples any interviewer knows)

| Type | What it does | Why use a tool |
|------|----------------|----------------|
| **HTTP / custom API** | Call a partner or internal REST endpoint | Live business data |
| **RAG / retrieval** | Search a knowledge base, return chunks | Up-to-date docs, policies |
| **Calendar** | Check availability or book | Real-time scheduling |
| **Calculator / code** | Deterministic math or expressions | Correct numbers |
| **Messaging actions** | Send SMS/WhatsApp from templates | Channel-specific workflows |

The **orchestration layer** is the code that maps each tool name to the right implementation and handles errors consistently.

---

## 5. Challenges (general patterns)

| Topic | What goes wrong | What teams usually do |
|--------|------------------|------------------------|
| **Latency** | External APIs or search are slow | Timeouts, async flows, “I’m checking…” messages |
| **Bad tool args** | Hallucinated IDs, wrong types | Schema validation, retries, fallbacks |
| **Tool failures** | 5xx, network | User-safe error copy, logging, optional retry |
| **Infinite loops** | Model keeps calling tools | Limit rounds, disable tools on the “synthesis” pass |
| **Safety** | Tools that mutate state | Authz checks, human-owned cases, audit logs |
| **Cost** | Extra LLM rounds per tool | Batch where possible, smaller models for routing |

### 5.1 What happens if the tool fails?

Failures include **timeouts**, **network errors**, **HTTP 4xx/5xx** from a partner API, **empty or invalid** tool output, and **business errors** (e.g. “order not found”). The orchestration layer should handle them **predictably**—never leak raw stack traces to end users.

**Typical handling (layers):**

1. **Detect:** Timeouts and bounded waits; classify HTTP status vs. network vs. parse errors.
2. **Retry (only when safe):** **Idempotent** reads can retry with **exponential backoff**; **writes** need **idempotency keys** or no blind retry.
3. **Log and metric:** Tool name, tenant, latency, status code—**not** PII in logs unless required and compliant.
4. **User-facing path (choose one or combine):**
   - **A — Fixed / templated message:** Show a short, friendly line (“I couldn’t reach that service right now. Try again in a moment.”). Product teams often make this **configurable per tenant** or per tool.
   - **B — Feed the error to the LLM:** Send a **`tool` message** whose `content` describes the failure (or `"error": "..."` JSON). The model generates a **polite** explanation. **Do not** paste raw API bodies if they contain secrets.
   - **C — Degrade:** Skip the tool and answer from **cached** or **static** policy text if you have a fallback.
5. **No infinite tool loops:** After a failure, **do not** automatically re-call the same tool in a tight loop; cap **tool rounds** per user turn.
6. **Partial UX for slow tools:** If the call is slow but not failed yet, some systems send an **interim** message (“Checking…”) then complete or fail.

**Interview one-liner:** *“We catch timeouts and HTTP errors at the integration layer, log with correlation IDs, retry only idempotent calls, and either show a tenant-safe fallback string or pass a structured error back into the model so it can apologize in natural language—without exposing internals.”*

**In our product (pattern):** retrieval tools often use **tenant-configured failure copy**; calendar-style tools may use **timeouts** with a **“still checking”** vs **hard failure** message; the pipeline is **designed so one failed tool does not always abort the whole reply**—depending on product rules.

---

## 6. “How do you scale this to 1M users?” (interview framing)

**Clarify first:** “1M users” usually means **daily active**, **registered tenants**, or **messages/day**—each implies different bottlenecks. Below is a standard layered answer for an **LLM + tool orchestration** platform.

### 6.1 Application and traffic layer

- **Stateless services:** Run **multiple replicas** of API / workers behind a **load balancer** (Kubernetes HPA on CPU, latency, or queue depth). No session affinity if sessions live in Redis/DB.
- **Rate limiting:** Per **tenant**, per **user**, and per **IP** at the edge (API gateway) to protect LLM spend and downstream tools.
- **Async where possible:** Non-urgent work (reports, bulk, retries) on **queues** (e.g. RabbitMQ, Kafka consumers) so spikes do not block interactive chat paths.

### 6.2 Data and multi-tenancy

- **PostgreSQL:** **Connection pooling** (PgBouncer), **read replicas** for read-heavy dashboards and history, **partitioning** or **shard by tenant** if single-DB hotspots appear.
- **Caching (Redis):** Tenant config, feature flags, hot **prompt/config** cache with **TTL**—avoid stampedes with jitter.
- **Isolation:** **Tenant ID** on every row and every request; consider **per-tenant rate limits** and quotas for LLM tokens.

### 6.3 LLM-specific scaling (usually the real limiter)

- **Provider limits:** OpenAI/Gemini have **RPM/TPM** caps—use **multiple keys**, **regions**, **fallback providers**, and **request queuing** when you approach limits.
- **Cost control:** **Smaller/cheaper models** for routing or simple replies; **caching** of semantically similar prompts where safe; **batch** non-interactive scoring.
- **Concurrency:** Cap concurrent LLM calls per tenant; **back-pressure** (429 + retry-after) instead of unbounded goroutines.

### 6.4 Tool execution and integrations

- **HTTP tools:** **Connection pools**, **timeouts**, **circuit breakers** so one slow partner API does not exhaust threads.
- **RAG / search:** Dedicated **vector/search** tier, **replicas**, **index sharding** at large corpus size; **cache** frequent queries where policy allows.
- **Idempotency** for tools that mutate state (bookings, payments) when retries happen.

### 6.5 Observability and operations

- **Metrics:** p95 latency for LLM and per-tool calls, error rates, token usage per tenant.
- **Tracing:** Correlate user message → LLM spans → tool spans across services.
- **DLQ / replay** for failed generations at scale (you already pattern this for resilience).

### 6.6 One-minute answer you can say out loud

*“We scale the stateless API tier horizontally behind a load balancer, pool DB connections and use read replicas and Redis for hot config. The hard part is usually the LLM and tool limits—we enforce per-tenant rate limits, queue or throttle when providers cap RPM/TPM, use fallbacks and cheaper models where appropriate, and treat tool calls like any other integration: timeouts, circuit breakers, and async workloads for anything that is not on the critical reply path. We measure p95 end-to-end and token cost per tenant so we can see who hits limits first.”*

---

## 7. How this maps to my work (Convin Activate) — short pitch

At a high level, our **conversational follow-up** product lets campaigns attach **tools** to an AI agent: things like **calling customer APIs**, **querying knowledge bases (RAG)**, **calendar checks**, **calculations**, and **messaging-related actions**. The **LLM** decides when a tool is needed; our **service** executes it, applies **guardrails** (e.g. when automation is allowed), and produces the **next message** on the right channel (WhatsApp, SMS, etc.). We support **multiple LLM providers** behind a common integration pattern so we are not locked to one vendor.

You do **not** need to name internal modules in the first round—only if they ask for implementation detail.

---

## 8. Optional: implementation appendix (our repo)

If the interviewer wants **file-level** detail:

- **Orchestration** after the model returns tool calls: `internal/service/next_best_action.go` (e.g. `processCustomActionFunctionCalls`, `GenerateNextBestActionWithFunctionResult`).
- **Building tool schemas for the API**: `internal/llm/openai_client.go` (conversion helpers for each tool type).
- **Multiple providers**: `internal/llm/factory.go`, `tenant_aware_client.go`.
- **Custom HTTP actions**: `internal/service/custom_action_service.go`.

Stack note: this service is **Go**; other company services may use **Python**—state what you actually touched.

---

## License

Proprietary — Convin AI.
