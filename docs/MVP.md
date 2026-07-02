# MVP (design only)

> **Keep the MVP intentionally small.** Its only job is to prove the *reasoning loop* works end-to-end
> on one real case — not to be a product. Over-engineering before validation is a named risk
> ([RISKS](RISKS.md)).

## The MVP loop

**Facts-first** ([D-013](../DECISIONS.md)): the MVP reasons from a hand-written
[Company Facts](COMPANY_FACTS.md) input — **not** from repository parsing. Repository/cloud extraction
is a later input adapter; the reasoning loop must be proven against curated facts first. *Prove the
reasoning, then automate the inputs.*

```
   Company Facts  (hand-written — see COMPANY_FACTS.md)
        │
        ▼
   Determine applicable requirements     ← reasoning (with obligation level + trace)
        │
        ▼
   Determine gaps (required − existing)  ← gap analysis over the facts' existing_artifacts
        │
        ▼
   Generate ONE document                 ← the single generation act (proves actionability)
        │
        ▼
   Generate Enterprise Readiness Report  ← reasoning first; the one document last
```

**Nothing more.** No repository parser, no GitHub, no RAG, no vector DB in the MVP.

## Deliberate MVP constraints

| Axis | MVP scope |
|---|---|
| **Standards** | Exactly **one** (owner picks — e.g. SOC 2 *or* ISO 27001 *or* GDPR *or* DPDP; see [OPEN_QUESTIONS](OPEN_QUESTIONS.md)) |
| **Jurisdiction** | Exactly **one** |
| **Knowledge** | A **small, curated** knowledge pack for that one standard/jurisdiction (not a large database) |
| **Inputs** | A hand-written [Company Facts](COMPANY_FACTS.md) file — **no repository parsing** ([D-013](../DECISIONS.md)) |
| **Generation** | Exactly **one** missing document |
| **Benchmark** | **One** expert-labeled company for that standard/jurisdiction |
| **Output** | One Enterprise Readiness Report (reasoning-first) |

## What the MVP must demonstrate (tied to success criteria)

- Correctly determines the **applicable requirements** for the one standard, each with a **correct
  trace** (Traceability Law holds).
- Correctly labels **obligation level**, including at least one **Unnecessary** item (proves it avoids
  over-generation).
- Correct **gap analysis** against the company's existing artifacts.
- A defensible **priority** ordering.
- A reproducible **readiness score** with an explanation.
- One generated document, **stamped with the Requirement(s) it satisfies**.

Success is judged on the **reasoning** (the Decision Object) vs the expert label — not the document's
prose ([BENCHMARK](BENCHMARK.md), [SUCCESS_CRITERIA](SUCCESS_CRITERIA.md)).

## Explicitly OUT of the MVP

- ❌ Multiple standards or jurisdictions.
- ❌ A large knowledge base / ingestion pipeline / vector DB.
- ❌ Generating a full document set (only ONE document).
- ❌ **Any repository parsing** — the MVP consumes a hand-written [Company Facts](COMPANY_FACTS.md)
  file. Fact *extraction* from a real repo/cloud is a later input adapter, added only after the
  reasoning loop is proven ([D-013](../DECISIONS.md)).
- ❌ UI, API, multi-user, persistence-at-scale.
- ❌ Any shared-runtime extraction.

## Why one document, not zero and not many

- **Not zero:** generating one artifact proves the reasoning was concrete enough to act on (the trace
  actually points at something buildable).
- **Not many:** generating a full set this early would pull effort into the generation plane and invite
  the "document mill" failure mode before determination is proven.

## The MVP's single question

> *"On one real, expert-labeled company, for one standard in one jurisdiction, does ERI determine the
> right requirements — with correct traces, honest gaps, and a sensible priority — before generating
> anything?"*

If yes → proceed to the next reasoning/knowledge milestone. If no → fix determination before anything
else. Implementation of even this MVP does not begin until the architecture is approved and frozen
([ROADMAP](ROADMAP.md)).
