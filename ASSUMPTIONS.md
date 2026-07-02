# Assumptions

> Every load-bearing assumption ERI rests on, in one place, each with a **status** and the **evidence
> that would validate or refute it**. An assumption is not a fact until measured. Stood up at the start
> of Milestone 1 (see [ROADMAP](docs/ROADMAP.md)); previously scattered across
> [OPEN_QUESTIONS](docs/OPEN_QUESTIONS.md) and [RISKS](docs/RISKS.md).

Status: 🔴 Unvalidated · 🟡 Testing (in an active milestone) · 🟢 Validated · ⛔ Refuted (record the pivot).

## Core reasoning assumptions

| # | Assumption | Status | Validates / refutes via |
|---|---|---|---|
| A1 | **CompanyFacts are sufficient** to determine the right requirements (a repo isn't strictly needed for correct determination). | 🔴 | RQ1 · the M1 benchmark (does facts-only reasoning match the expert?) |
| A2 | **Obligation level is derivable** from the authoritative source + applicability rule, not a model guess, in most cases. | 🔴 | RQ2/RQ3 · [D-005](DECISIONS.md); measure Mandatory↔Unnecessary confusion (R14) |
| A3 | **Traceability holds as knowledge scales** — every requirement keeps a valid trigger as packs grow. | 🔴 | RQ7 · trace-completeness across an expanding pack (KA-3) |
| A4 | **Apparent reasoning is reasoning, not LLM recall** of famous regs. | 🔴 | RQ6 · obfuscated/synthetic profiles + cross-jurisdiction cases (R11) |
| A5 | **A stable Requirement primitive** makes gap analysis a clean set operation (no fuzzy text matching needed). | 🟡 | Falls out of the M1 loop working; dedup across standards deferred (Q9) |
| A6 | **Readiness is a meaningful spectrum** — a reproducible, monotonic score is definable. | 🔴 | RQ5 · Q13 (formal weights + monotonicity guarantee) |

## Scope / generalization assumptions

| # | Assumption | Status | Validates / refutes via |
|---|---|---|---|
| A7 | Proving **one standard × one jurisdiction** meaningfully de-risks the many-standard case. | 🔴 | M1 → M2/M3 (does adding a second pack preserve metrics?) |
| A8 | **Curated knowledge is enough** for the MVP; scale acquisition only after reasoning is proven. | 🟡 | KA-1; guardrail — knowledge grows only as fast as benchmark proves use (R1) |
| A9 | The **document set is ~10% of readiness**; actions/controls/evidence are the majority. | 🟡 | [D-011](DECISIONS.md); confirmed as real cases are labeled (M5/M6) |

## Market / operational assumptions

| # | Assumption | Status | Validates / refutes via |
|---|---|---|---|
| A10 | A **specific first-customer persona** exists who feels this pain acutely. | 🔴 | Q15/Q16 · owner decision + M6 human validation |
| A11 | **Expert ground truth is obtainable and affordable** enough to build a benchmark corpus. | 🔴 | R10 · Q3/Q4 — the real cost of one labeled case (measured at M1) |
| A12 | **Data-residency / on-prem** is a gating buyer requirement worth designing for from day one. | 🟡 | Q17 · [SECURITY](docs/SECURITY.md); confirmed with the first design partner (M4) |

## How to use this file
When a milestone tests an assumption, update its status here and link the evidence. A **⛔ Refuted**
assumption is not deleted — it is kept with the pivot it forced, so the reasoning stays legible.
