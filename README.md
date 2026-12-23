# Hi, I'm Okan Çolakoğlu 👋

**Computer Engineering student · Backend, AI & Full-Stack Developer**

I'm a 4th-year Computer Engineering student (honors student, graduating 2027) who builds
**secure, tested and observable services** with Python and TypeScript. I enjoy software where
correctness matters: payments that never move money twice, and AI answers that can be traced
back to their source.

🎯 **Open to internship and junior developer roles** in backend, AI engineering and fintech.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Okan%20%C3%87olako%C4%9Flu-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/okan-%C3%A7olako%C4%9Flu-650932456)

---

## 🔭 Featured projects

| [DocuMind](https://github.com/okancolakglu/documind) | [FinGuard](https://github.com/okancolakglu/finguard) |
|---|---|
| [![DocuMind: an answer with a verified citation](https://raw.githubusercontent.com/okancolakglu/documind/main/docs/images/ui/2a-answered.png)](https://github.com/okancolakglu/documind) | [![FinGuard: customer dashboard in the web console](https://raw.githubusercontent.com/okancolakglu/finguard/main/docs/images/dashboard-light.png)](https://github.com/okancolakglu/finguard) |
| Document question answering with verified citations | Payment processing with real-time fraud detection |
| Python · FastAPI · pgvector · Redis · Ollama | Python · FastAPI · PostgreSQL · Redis · React |

### [DocuMind](https://github.com/okancolakglu/documind): RAG that refuses rather than guesses

[![CI](https://github.com/okancolakglu/documind/actions/workflows/ci.yml/badge.svg)](https://github.com/okancolakglu/documind/actions/workflows/ci.yml)

Answers questions over PDF and Markdown documents, in Turkish and English, using a local or hosted LLM.

- **Hybrid retrieval**: pgvector and PostgreSQL full-text search run concurrently, are fused with
  RRF and reordered by a cross-encoder reranker
- **Three refusal layers**: an evidence gate, the model's own "not answerable" flag, and citation
  verification that requires every quote to appear verbatim in the source
- **Measured, limits included**: retrieval compared across three configurations with 95% confidence
  intervals and a separate holdout set; the README also reports what did not improve
- **Durable ingestion**: a PostgreSQL job queue (`FOR UPDATE SKIP LOCKED`, leases, heartbeats) and
  atomic chunk swaps, with no extra message broker
- **Fast repeats**: exact cache hits return in 3.5 ms, against 2.4 s for a full answer (p50, on a laptop GPU)
- **Quality**: 700+ automated tests, a retrieval regression gate in CI, nightly evaluation runs and
  16 architecture decision records

### [FinGuard](https://github.com/okancolakglu/finguard): payment API with real-time fraud detection

[![CI](https://github.com/okancolakglu/finguard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/okancolakglu/finguard/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/okancolakglu/finguard/badges/coverage-badge.json)](https://github.com/okancolakglu/finguard/actions/workflows/ci.yml)

A REST API plus a web console for customers, fraud analysts and admins.

- **Double-entry ledger**: append-only, enforced by a database trigger; reconciliation checks every balance
- **Idempotent transfers**: Redis is the fast path and a PostgreSQL `UNIQUE` constraint is the
  guarantee, so a retry never moves money twice even if Redis loses its data
- **Concurrency safety**: ordered row locks, so opposite transfers cannot deadlock; tested with dozens
  of simultaneous requests
- **Fraud engine**: four rules score each transfer in real time; suspicious ones are held for
  four-eyes analyst review
- **Security**: rotating refresh tokens with reuse detection, argon2id, role-based access and atomic
  rate limiting in Redis Lua
- **Quality**: 500+ automated tests across the API, web console and browser, `mypy --strict`,
  Prometheus metrics, k6 load tests and 26 architecture decision records

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · SQL |
| **Backend** | FastAPI (async) · SQLAlchemy 2.0 · Alembic · asyncpg · Pydantic · JWT · REST API design |
| **AI & retrieval** | RAG · pgvector · embeddings (bge-m3) · cross-encoder reranking · Ollama · guardrails · LLM evaluation |
| **Data** | PostgreSQL (transactions, locking, full-text search) · Redis (caching, Lua scripting, rate limiting) |
| **Frontend** | React 18 · Vite · TanStack Query · Tailwind CSS · Streamlit · accessibility (WCAG 2.1 AA) |
| **DevOps & quality** | Docker · GitHub Actions · pytest · Testcontainers · Vitest · Playwright · k6 · ruff · mypy · Prometheus |

## 🎓 Education

**B.Sc. Computer Engineering** · 2023 – 2027 (expected) · honors student

Relevant coursework: Data Structures & Algorithms, Database Management Systems, Operating Systems,
Computer Architecture, Software Requirements Analysis, Cloud Programming, Financial Technologies,
Information Systems & Security, Artificial Intelligence & Expert Systems.

## 🌱 Interests

Backend architecture · retrieval and LLM systems · financial technology · secure software development

## 🌍 Languages

Turkish (native) · English (technical reading and writing)
