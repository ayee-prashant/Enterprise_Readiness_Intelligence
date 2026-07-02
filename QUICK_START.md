# Quick Start

> **There is nothing to run.** This is the Architecture Phase (Research V0.1). This project is
> documentation only — no code, no services, no dependencies. "Quick start" here means: *how to
> review this repository efficiently*.

## If you have 5 minutes

Read, in order:
1. [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md) — the problem.
2. [docs/PRODUCT_PHILOSOPHY.md](docs/PRODUCT_PHILOSOPHY.md) — the one idea: *reasoning is the product*.
3. [docs/MVP.md](docs/MVP.md) — the smallest thing we'd build first.

## If you have 30 minutes (full architecture review)

Follow the reading order in the [README](README.md#how-to-read-this-repository). The critical four:
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — the pipeline (Knowledge → … → Enterprise Readiness Report).
- [docs/DOMAIN_MODEL.md](docs/DOMAIN_MODEL.md) — the **Requirement** primitive and its provenance.
- [docs/KNOWLEDGE_MODEL.md](docs/KNOWLEDGE_MODEL.md) — public/private/personal knowledge + the reliability contract.
- [docs/BENCHMARK.md](docs/BENCHMARK.md) — how we prove reasoning quality (not document beauty).

## What to review *for*

This phase is asking you (the owner) to confirm four things before any code is written:
1. **Is the problem framed correctly?** (PROBLEM_STATEMENT)
2. **Is reasoning-first the right bet, and are the non-goals right?** (PRODUCT_PHILOSOPHY)
3. **Is the architecture sound and are the layers correctly separated?** (ARCHITECTURE, DOMAIN_MODEL)
4. **Will the benchmark actually measure reasoning quality?** (BENCHMARK, SUCCESS_CRITERIA)

Then answer the [OPEN_QUESTIONS](docs/OPEN_QUESTIONS.md) that need an owner decision.

## What NOT to expect here

No install steps, no API keys, no example commands, no sample outputs. Those belong to the
implementation phase, which does not begin until this architecture is approved and frozen
(see [ROADMAP](docs/ROADMAP.md)).
