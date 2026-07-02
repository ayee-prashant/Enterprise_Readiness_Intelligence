# Roadmap

> Milestone-based, not version-numbered, during research. Each milestone has an objective and a gate;
> you do not pass a gate on opinion, you pass it on evidence. Nothing here is scheduled in calendar
> time until the architecture is approved.

## Milestone 0 — Architecture Freeze (this phase) ← 🔒 FROZEN 2026-07-03
- **Objective:** a complete, internally consistent set of architecture/research documents.
- **Deliverables:** all docs in this repo (see [README](../README.md) document map).
- **Gate:** owner architecture review approves and **freezes** the problem statement, product vision,
  architecture, domain model, knowledge model, research questions, benchmark, and success metrics.
- **Status:** **FROZEN.** Owner-approved on 2026-07-03 with one required change applied — the product
  is framed as **Enterprise Readiness Intelligence** (readiness artifacts, not just documents;
  [D-011](../DECISIONS.md)), plus the [Enterprise Readiness Register](ENTERPRISE_READINESS_REGISTER.md)
  ([D-012](../DECISIONS.md)) and facts-first [Company Facts](COMPANY_FACTS.md) input ([D-013](../DECISIONS.md)).
  **No further architecture documents.** Implementation begins only after owner approval to start M1.
- **Exit rule:** **no code** until this gate passes ([DECISIONS](../DECISIONS.md) D-008).

## Milestone 1 — MVP Reasoning Loop (facts-first)
- **Objective:** prove determination end-to-end on **one** standard, **one** jurisdiction, **one**
  expert-labeled company, reasoning from a hand-written [Company Facts](COMPANY_FACTS.md) input (**no
  repository parsing**, [D-013](../DECISIONS.md)); generate **one** document ([MVP](MVP.md)). First act
  of M1 is standing up `/contracts/*.md` (prose contracts frozen into files) before any code.
- **Gate:** meets V0.1 [SUCCESS_CRITERIA](SUCCESS_CRITERIA.md) on the benchmark case; Traceability Law
  holds; at least one Unnecessary item correctly identified.
- **Freeze:** the first working configuration becomes the **frozen baseline** for all later
  comparisons.

## Milestone 2 — Knowledge Reliability & Coverage
- **Objective:** widen knowledge (more standards, more jurisdictions) **without** losing explainability
  (RQ7). Every new source implements the **Knowledge Reliability Contract** (Scope · Jurisdiction ·
  Time · Trust · Freshness).
- **Gate:** trace completeness and human-audit agreement hold as knowledge scales; benchmark corpus
  grows to cover multiple jurisdictions/standards.
- **Guardrail:** knowledge scales only as fast as reasoning is *proven* to use it (anti "knowledge
  becomes the product" — [RISKS](RISKS.md)).

## Milestone 3 — Benchmark Corpus & Reasoning Hardening
- **Objective:** grow the expert-labeled benchmark; harden determination against the metrics
  ([BENCHMARK](BENCHMARK.md)) via one-variable experiments against the frozen baseline.
- **Gate:** improvements demonstrably raise metrics *together* (no Goodhart regressions).

## Milestone 4 — Provider Abstraction & On-Prem Reasoning
- **Objective:** make reasoning runnable where the customer requires (hosted → on-prem/local), so code
  and private facts never leave customer infrastructure ([SECURITY](SECURITY.md)).
- **Gate:** the same benchmark passes across at least one hosted and one local provider.

## Milestone 5 — Readiness Artifacts & Audit Package
- **Objective:** expand from one document to the full **Readiness Plan** — documents *and* non-document
  artifacts/actions (controls, configurations, evidence, activities, training, reviews;
  [D-011](../DECISIONS.md)) — plus the auditor-ready **Audit Package** (artifacts + evidence + traces).
- **Gate:** generated documents are correctly stamped and traceable; non-document actions are surfaced
  with owners and traces; auditor-usability reviewed.

## Milestone 6 — Human Validation with Real Companies
- **Objective:** put ERI in front of real companies/experts; measure usefulness, trust, and *what
  knowledge was missing*.
- **Gate:** experts agree the determination is useful and trustworthy on real (non-benchmark) cases.

## Sequencing principle

**Reasoning and knowledge before generation and scale.** Determination must be proven and trusted
before generation breadth, performance optimization, or productization. Performance is optimized only
*after* correctness is benchmarked ([RISKS](RISKS.md)).

## What is explicitly deferred (all phases)

- **Repository/cloud fact-extraction adapter** — the facts-first loop ([D-013](../DECISIONS.md)) is
  proven on hand-written [Company Facts](COMPANY_FACTS.md) *before* any automated extraction is built
  (added after M1: repo parser → existing-artifact detection → richer gap analysis).
- Shared reasoning-runtime extraction (vision only — [VISION](VISION.md), D-009).
- Large-scale ingestion automation (until curated packs prove the reasoning).
- UI/product surface beyond what a benchmark and a design partner need.

## Relationship to versioning

- **Research phase:** milestones (M0–M6) + a frozen baseline configuration.
- **First implementation release:** semantic versioning begins ([CHANGELOG](../CHANGELOG.md)).
