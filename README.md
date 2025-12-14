# 📁 Repo Structure (Initial)

```
llm-engineer-playground/
├─ apps/
│  ├─ api/                 # FastAPI backend
│  ├─ playground/          # scripts & experiments
├─ core/
│  ├─ llm/
│  ├─ rag/
│  ├─ agents/
│  ├─ prompts/
│  ├─ evaluation/
├─ data/
│  ├─ raw/
│  ├─ processed/
├─ tests/
├─ README.md
```

---

# 🟦 MILESTONE 1 — Python & API Foundations

## ✅ Task 1: Project Bootstrap

**Goal:** Clean Python project setup

* [ ] Create virtual environment
* [ ] Setup `pyproject.toml`
* [ ] Configure formatting (`black`, `ruff`)
* [ ] Enable type checking (`mypy`)
* [ ] Create base folder structure

📌 **Acceptance**

* `black .` runs clean
* `mypy` passes
* No unused imports

---

## ✅ Task 2: Typed Domain Models

**Goal:** Think in Python types

* [ ] Create `Prompt`, `LLMResponse`, `Usage` dataclasses
* [ ] Add strict typing
* [ ] Handle optional fields safely

📌 **Acceptance**

* No `Any`
* All models serializable

---

## ✅ Task 3: FastAPI Chat Endpoint

**Goal:** LLM-ready API

* [ ] `/chat` POST endpoint
* [ ] Accept prompt + config
* [ ] Return structured response
* [ ] Handle validation errors

📌 **Acceptance**

* Bad input returns `422`
* Response matches schema

---

# 🟦 MILESTONE 2 — LLM Core & Prompt Engineering

## ✅ Task 4: LLM Client Abstraction

**Goal:** Vendor-agnostic LLM layer

* [ ] Create `BaseLLMClient`
* [ ] Implement OpenAI client
* [ ] Support:

  * temperature
  * max tokens
  * streaming (optional)

📌 **Acceptance**

* Can swap LLM provider without API change

---

## ✅ Task 5: Prompt Templates as Code

**Goal:** Prompt = contract

* [ ] Store prompts in `/prompts`
* [ ] Version prompts
* [ ] Inject dynamic variables
* [ ] Enforce output JSON schema

📌 **Acceptance**

* Invalid output is rejected
* Prompt changes are tracked

---

## ✅ Task 6: Output Validation Layer

**Goal:** Kill hallucinations

* [ ] Validate JSON shape
* [ ] Retry on failure
* [ ] Fallback safe response

📌 **Acceptance**

* No unvalidated LLM output reaches API

---

# 🟦 MILESTONE 3 — RAG (Retrieval Augmented Generation)

## ✅ Task 7: Document Ingestion Pipeline

**Goal:** Prepare data for RAG

* [ ] Load `.md`, `.txt`, `.ts`, `.js` files
* [ ] Chunk documents
* [ ] Add metadata (path, type)

📌 **Acceptance**

* Chunks are traceable to source file

---

## ✅ Task 8: Embeddings & Vector Store

**Goal:** Semantic search

* [ ] Generate embeddings
* [ ] Store vectors (FAISS or equivalent)
* [ ] Persist index locally

📌 **Acceptance**

* Restart does NOT lose vectors

---

## ✅ Task 9: Context Retrieval

**Goal:** Relevant context only

* [ ] Similarity search
* [ ] Top-k retrieval
* [ ] Token budget aware

📌 **Acceptance**

* Context never exceeds limit
* Irrelevant chunks filtered

---

# 🟦 MILESTONE 4 — RAG Quality & Trust

## ✅ Task 10: RAG Answer Generator

**Goal:** Answer only from data

* [ ] Inject retrieved context
* [ ] Enforce “no external knowledge”
* [ ] Require citations

📌 **Acceptance**

* Each answer references chunk IDs

---

## ✅ Task 11: Hallucination Detection

**Goal:** Safety layer

* [ ] Detect unsupported claims
* [ ] Reject unsafe answers
* [ ] Return “not found” when needed

📌 **Acceptance**

* LLM cannot invent facts

---

# 🟦 MILESTONE 5 — Agents & Tools

## ✅ Task 12: Tool Definition Framework

**Goal:** LLM that acts

* [ ] Define tool schema
* [ ] Validate tool input
* [ ] Execute tool safely

📌 **Acceptance**

* Invalid tool calls are rejected

---

## ✅ Task 13: Planner–Executor Agent

**Goal:** Multi-step reasoning

* [ ] Task planning prompt
* [ ] Step execution
* [ ] Final verification step

📌 **Acceptance**

* Agent retries failed steps
* Stops on repeated failure

---

# 🟦 MILESTONE 6 — Memory & State

## ✅ Task 14: Conversation Memory

**Goal:** Long chats

* [ ] Summarize old messages
* [ ] Store short + long memory
* [ ] Rehydrate context

📌 **Acceptance**

* Context remains coherent after 50+ turns

---

# 🟦 MILESTONE 7 — Evaluation & Testing

## ✅ Task 15: Prompt Regression Tests

**Goal:** CI for LLMs

* [ ] Create golden prompts
* [ ] Assert structured output
* [ ] Detect behavior changes

📌 **Acceptance**

* Prompt changes trigger test failures

---

## ✅ Task 16: Cost & Token Tracking

**Goal:** Production thinking

* [ ] Track token usage
* [ ] Cost per request
* [ ] Daily budget cap

📌 **Acceptance**

* Over-budget calls are blocked

---

# 🟦 FINAL CAPSTONE ISSUE

## 🚀 Task 17: AI Codebase Reviewer (Portfolio)

**Goal:** Ship something real

### Features

* Upload JS/TS repo
* RAG over files
* Structured review
* Severity classification
* Streaming output

📌 **Acceptance**

* Works on real GitHub repo
* Output is deterministic
* Clear architecture


