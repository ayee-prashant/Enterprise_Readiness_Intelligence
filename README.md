# Enterprise Readiness Intelligence (ERI)

> Internal codename: **AI Documentation Engineer (AI DE)**
> Version: **Research V0.1** · Status: **Architecture Phase (no code)**

## The one sentence

ERI determines **"What does this software company actually need to become enterprise-ready?"** —
*and explains why* — **before it generates a single document.**

## What this is

A reasoning engine for enterprise readiness. Given a company's facts (and later a repository, profile,
and business context), it reasons from **applicable laws → standards → controls → required policies,
controls & actions → required readiness artifacts → required evidence → gaps → priority → readiness**,
and only *then* generates the **document** subset and surfaces the rest as actions with an owner.

Readiness artifacts are broader than documents — controls, configurations, evidence, activities
(e.g. a penetration test), training, and reviews all count. **Documents are one output category, not
the goal** ([D-011](DECISIONS.md)).

**Reasoning is the product. Generation is a side effect.**

## What this is NOT

- ❌ An AI document generator
- ❌ A ChatGPT wrapper
- ❌ A generic RAG assistant
- ❌ A generic repository summarizer
- ❌ A documentation website
- ❌ A compliance checklist

If a feature does not improve the engine's ability to **determine what a company actually needs**, it
does not get built. See [PRODUCT_PHILOSOPHY](docs/PRODUCT_PHILOSOPHY.md).

## Engineering discipline (inherited, proven)

Architecture before implementation · Research before coding · Benchmark before optimization · Freeze
before implementation · One experiment, one variable · Evidence over opinion. This project reuses the
*discipline* (not the code) that worked on a prior reasoning engine.

## This phase

**Architecture only.** No code, no parsers, no prompts, no RAG, no vector DB, no APIs, no UI, no
runtime extraction. This phase produces a frozen problem statement, product vision, architecture,
domain model, knowledge model, research questions, benchmark, and success metrics — then **stops for
review**. See [ROADMAP](docs/ROADMAP.md) and the Stop Condition below.

## How to read this repository

Recommended reading order (also see [QUICK_START](QUICK_START.md)):

1. [PROBLEM_STATEMENT](docs/PROBLEM_STATEMENT.md) — the pain, who has it, why now
2. [VISION](docs/VISION.md) — where this goes; the shared reasoning-runtime ecosystem
3. [PRODUCT_PHILOSOPHY](docs/PRODUCT_PHILOSOPHY.md) — reasoning-first; non-goals; the one filter
4. [ARCHITECTURE](docs/ARCHITECTURE.md) — the reasoning pipeline, layer by layer
5. [DOMAIN_MODEL](docs/DOMAIN_MODEL.md) — the canonical entities (the **Requirement** primitive)
6. [KNOWLEDGE_MODEL](docs/KNOWLEDGE_MODEL.md) · [KNOWLEDGE_ACQUISITION](docs/KNOWLEDGE_ACQUISITION.md) — public/private/personal knowledge; where regulations come from
7. [RESEARCH](docs/RESEARCH.md) · [BENCHMARK](docs/BENCHMARK.md) · [SUCCESS_CRITERIA](docs/SUCCESS_CRITERIA.md) — how we know it works
8. [MVP](docs/MVP.md) · [ROADMAP](docs/ROADMAP.md) — the smallest first thing, and the sequence
9. [SECURITY](docs/SECURITY.md) · [RISKS](docs/RISKS.md) · [OPEN_QUESTIONS](docs/OPEN_QUESTIONS.md) — trust boundaries, watch-items, unknowns
10. [COMPANY_FACTS](docs/COMPANY_FACTS.md) — the canonical *input*: the facts the engine reasons from (facts-first MVP)
11. [ENTERPRISE_READINESS_REGISTER](docs/ENTERPRISE_READINESS_REGISTER.md) — ERI's own Decision Object: what *this repo* needs, what it doesn't, and why
12. [DECISIONS](DECISIONS.md) — the architectural decision log

## Document map

| Root | Purpose |
|---|---|
| [README.md](README.md) | This file |
| [QUICK_START.md](QUICK_START.md) | How to navigate this repo (there is no code to run) |
| [DECISIONS.md](DECISIONS.md) | Architectural decision log (Problem·Alternatives·Decision·Reason·Evidence·Date) |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [LICENSE](LICENSE) | Licensing (owner decision pending) |

| docs/ | Purpose |
|---|---|
| VISION · PROBLEM_STATEMENT · PRODUCT_PHILOSOPHY | Why this exists |
| ARCHITECTURE · DOMAIN_MODEL · KNOWLEDGE_MODEL · KNOWLEDGE_ACQUISITION | How it is shaped |
| RESEARCH · BENCHMARK · SUCCESS_CRITERIA | How it is validated |
| ROADMAP · MVP | What order things happen in |
| SECURITY · RISKS · OPEN_QUESTIONS | What could go wrong; what we don't know |
| COMPANY_FACTS | The canonical input the engine reasons from (facts-first) |
| ENTERPRISE_READINESS_REGISTER | ERI's own Decision Object: what this repo needs vs deliberately does not (the thesis, dogfooded) |

| Milestone 1 | Purpose |
|---|---|
| [benchmark/cases/company_001/](benchmark/cases/company_001/README.md) | **The first benchmark case (AcmeCRM)** — synthetic company + curated DPDP ground truth the engine replays against |
| [contracts/](contracts/) | Prose interfaces between planes; the reasoning ones are **draft/benchmark-shaped** (grown by evidence) |
| [ASSUMPTIONS.md](ASSUMPTIONS.md) | Load-bearing assumptions (A1–A12) with status + validating research question |

## Stop condition (this phase)

When all documentation is complete, **stop**. Do not write code, build parsers/prompts/RAG/vector
DBs/APIs/UI, or extract any external runtime. Present: folder structure, architecture, research
questions, benchmarks, risks, unknowns, and owner decisions required — then **wait for architecture
review**. Implementation begins only after approval.
