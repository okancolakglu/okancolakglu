# Hi, I'm Okan Çolakoğlu 👋

**Computer Engineering student · Backend & Full-Stack Developer**

I'm a 4th-year Computer Engineering student (honors student, graduating 2027) who builds
**secure, tested and observable web services** with Python and TypeScript. I enjoy software
where correctness matters: money that never moves twice, ledgers that always balance, and
systems that keep working when a dependency fails.

🎯 **Open to internship and junior developer roles** in fintech, backend architecture and software quality.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Okan%20%C3%87olako%C4%9Flu-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/okan-%C3%A7olako%C4%9Flu-650932456)

---

## 🔭 Featured project

### [FinGuard](https://github.com/okancolakglu/finguard) — payment processing API with real-time fraud detection

Designed and built end to end: a REST API plus a web console for customers, fraud analysts and admins.

- **Double-entry ledger** — every money movement writes one debit and one credit; the ledger is
  append-only (a database trigger rejects UPDATE and DELETE) and reconciliation proves every balance
- **Idempotent transfers** — Redis is the fast path, a PostgreSQL `UNIQUE` constraint is the guarantee:
  a retried request never moves money twice, even if Redis loses its data
- **Concurrency safety** — `SELECT … FOR UPDATE` in ascending id order, so opposite transfers never
  deadlock; verified with tests firing dozens of simultaneous requests
- **Fraud engine** — four rules (velocity, multiple locations, amount anomaly via Welford's algorithm,
  large payment to a new recipient); suspicious transfers are held for four-eyes analyst review
- **Security** — short-lived JWTs, rotating refresh tokens with reuse detection, argon2id, RBAC,
  sliding-window rate limiting in an atomic Redis Lua script
- **Observability** — structured JSON logs with secret redaction, Prometheus metrics, health probes,
  k6 load tests
- **Web console** — React, TypeScript, TanStack Query and Tailwind; WCAG 2.1 AA, light/dark theme
- **Quality** — ~280 tests against real PostgreSQL and Redis, Vitest and Playwright, 85% coverage gate,
  `mypy --strict`, ruff, bandit, GitHub Actions CI and 26 architecture decision records

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · SQL |
| **Backend** | FastAPI (async) · SQLAlchemy 2.0 · Alembic · asyncpg · Pydantic · JWT · REST API design |
| **Data** | PostgreSQL (transactions, locking, triggers) · Redis (Lua scripting, rate limiting) |
| **Frontend** | React 18 · Vite · TanStack Query · Tailwind CSS · accessibility (WCAG 2.1 AA) |
| **DevOps & quality** | Docker · Docker Compose · GitHub Actions · pytest · Vitest · Playwright · k6 · ruff · mypy · bandit · Prometheus |

## 🎓 Education

**B.Sc. Computer Engineering** · 2023 – 2027 (expected) · honors student

Relevant coursework: Data Structures & Algorithms, Database Management Systems, Operating Systems,
Computer Architecture, Software Requirements Analysis, Cloud Programming, Financial Technologies,
Information Systems & Security, Artificial Intelligence & Expert Systems.

## 🌱 Interests

Financial technology · payment systems · backend architecture · secure software development

## 🌍 Languages

Turkish (native) · English (technical reading and writing)
