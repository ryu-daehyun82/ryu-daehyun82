# Daehyun Ryu (류대현)

AI Systems Architect & Engineer — building **evidence-bound LLM verification, execution governance, and deterministic safety gates**.  
실측 근거 기반의 LLM 검증, 실행 통제 거버넌스, 결정론적 안전 게이트 시스템을 설계·구현합니다.

> *"Build rules first. Verify with real evidence. Refuse silent green lights."*

---

## Public Repositories

### 1. LLM Verification & Safety

| Repository | CI | Focus & Verified Metrics |
|---|---|---|
| [`hallucination-cure`](https://github.com/ryu-daehyun82/hallucination-cure) | [![CI](https://github.com/ryu-daehyun82/hallucination-cure/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/hallucination-cure/actions/workflows/ci.yml) | Evidence-bound `TRUE / FALSE / UNKNOWN` claim verification gate. Zero external deps in core (`0` opposite errors on v1 36 & v2 31 diagnostic probes, `187K+` judgments/s). |
| [`hallucination-cure-lite`](https://github.com/ryu-daehyun82/hallucination-cure-lite) | [![CI](https://github.com/ryu-daehyun82/hallucination-cure-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/hallucination-cure-lite/actions/workflows/ci.yml) | Lightweight gate-less KO/EN assertion blocker & tone softener (`30/30` v2.3.1 locked regression tests passing). |
| [`llm-safety-guard`](https://github.com/ryu-daehyun82/llm-safety-guard) | [![CI](https://github.com/ryu-daehyun82/llm-safety-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/llm-safety-guard/actions/workflows/ci.yml) | Multi-layer safety guards, immutable `Constitution` engine, 5-stage `WriteGate`, and `Context Trust Gate` (`122` tests passing, 60 black-box cases). |

### 2. AI Execution Governance & Code Verification

| Repository | CI | Focus & Verified Metrics |
|---|---|---|
| [`aica-orchestrator`](https://github.com/ryu-daehyun82/aica-orchestrator) | [![CI](https://github.com/ryu-daehyun82/aica-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/aica-orchestrator/actions/workflows/ci.yml) | AI execution governance & hybrid routing kernel: HMAC permits, bounded budget reservations, SQLite idempotency ledger, and guarded local/Docker runners. |
| [`variable-params-router`](https://github.com/ryu-daehyun82/variable-params-router) | [![CI](https://github.com/ryu-daehyun82/variable-params-router/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/variable-params-router/actions/workflows/ci.yml) | Pre-call LLM state routing, Shadow A/B policy comparison (`0` extra LLM calls), `COMMIT / DEFER / REJECT` verdict engine, circuit breaker, and auto-rollback guard (`114` tests passing). |
| [`dev-verify-core`](https://github.com/ryu-daehyun82/dev-verify-core) | [![CI](https://github.com/ryu-daehyun82/dev-verify-core/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/dev-verify-core/actions/workflows/ci.yml) | Hash-bound coding verification core: Python AST graph, SQLite FTS5 scoped retrieval / ContextPack, Logic IR simulation, and FastAPI boundary (`231` tests passing). |
| [`dev-verify-cli`](https://github.com/ryu-daehyun82/dev-verify-cli) | [![CI](https://github.com/ryu-daehyun82/dev-verify-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/dev-verify-cli/actions/workflows/ci.yml) | Standalone Python 3.11 stdlib verification CLI binding candidates, frozen pytest oracles, and trigger-protected approvals (`76` tests passing). |

### 3. Structured Generation & Data Governance

| Repository | CI | Focus & Verified Metrics |
|---|---|---|
| [`slidegraph-plugin`](https://github.com/ryu-daehyun82/slidegraph-plugin) | [![CI](https://github.com/ryu-daehyun82/slidegraph-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/slidegraph-plugin/actions/workflows/ci.yml) | Forces LLMs to emit editable SlideGraph JSON IR (`PPTX` / `PDF` / `HTML` / `SVG`) instead of flattened images; Claude MCP & Custom GPT Actions (`60` tests passing). |
| [`upe-web-source-collector`](https://github.com/ryu-daehyun82/upe-web-source-collector) | [![CI](https://github.com/ryu-daehyun82/upe-web-source-collector/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/upe-web-source-collector/actions/workflows/ci.yml) | Policy-gated web pattern governance pipeline: extracts structural layout/chart patterns while blocking raw copyright/PII reuse (`496` tests passing). |
| [`storyseed`](https://github.com/ryu-daehyun82/storyseed) | [![CI](https://github.com/ryu-daehyun82/storyseed/actions/workflows/ci.yml/badge.svg)](https://github.com/ryu-daehyun82/storyseed/actions/workflows/ci.yml) | Full-stack AI illustrated storybook platform built with FastAPI + SQLAlchemy + arq and React 19 + Vite 8 + TypeScript (`778` backend tests passing, frontend lint/build green). |

---

## Architecture Snapshot

```mermaid
flowchart LR
    In[Untrusted Input / Context] --> Safety["Safety & Trust Gates (llm-safety-guard / hallucination-cure)"]
    Safety --> Gov["Execution & Routing Kernel (aica-orchestrator / variable-params-router)"]
    Gov --> Verify["Code & Oracle Verification (dev-verify-core / dev-verify-cli)"]
    Gov --> Gen["Structured Output & Pattern Governance (slidegraph-plugin / upe-web-source-collector / storyseed)"]
```

---

## Core Engineering Principles

- **Evidence-bound gates**: separate `PASS`, `FAIL`, and `HOLD / UNKNOWN` so missing evidence never turns into a false green light.
- **Explicit limitations**: document exact test scope, simulated vs. live measurements, and failure modes alongside every benchmark.
- **Append-only & hash-bound auditability**: bind snapshots, frozen oracles, permits, budgets, and approvals to cryptographic hashes.
- **Reproducible engineering**: MIT-licensed packages with automated GitHub Actions CI across Python runtimes.

---

## Primary Stack

`Python 3.11+` · `FastAPI` · `SQLite (WAL / FTS5)` · `PostgreSQL (pgvector)` · `TypeScript` · `React 19` · `Vite` · `Ollama` · `MCP` · `Docker`
