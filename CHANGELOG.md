# Changelog

All notable changes to this project are recorded here. This project uses milestone-based versioning
during research (see [ROADMAP](docs/ROADMAP.md)); semantic versioning begins at first implementation.

## [Unreleased] — Milestone 1 (in progress)

**M1 started 2026-07-03** (owner-approved unfreeze). Reasoning-loop implementation has begun with its
first, decision-independent act:

### Added
- **`benchmark/cases/company_001/` — the first benchmark case (`AcmeCRM`), the heart of M1.** A synthetic
  Indian B2B SaaS startup with curated DPDP ground truth: `company_facts.yaml` + `expected_requirements`
  (10 Mandatory / 3 Recommended / 2 Optional / 5 Unnecessary, each traced to a DPDP section) +
  `expected_gaps` + `expected_priority` + `expert_reasoning`. Every future engine version replays against
  it. Built **before** expanding any schema.
- `contracts/` — prose interfaces: [company_facts](contracts/company_facts.md) +
  [knowledge_record](contracts/knowledge_record.md) (stable); [requirement](contracts/requirement.md),
  [decision_object](contracts/decision_object.md), [readiness_plan](contracts/readiness_plan.md) marked
  **🟠 Draft — benchmark-shaped** (minimal; grown by evidence, [D-015](DECISIONS.md)).
- [ASSUMPTIONS.md](ASSUMPTIONS.md) — testable assumption register (A1–A12) with status + validating RQ.

### Decided (owner, 2026-07-03 — [D-014](DECISIONS.md))
- **M1 config:** DPDP (India) · Indian B2B SaaS startup persona (5–50) · synthetic benchmark company ·
  curated reference ground truth. Resolves [OPEN_QUESTIONS](docs/OPEN_QUESTIONS.md) Q1–Q4, Q15, Q16.
- Contracts are **drafts, not frozen** — the benchmark shapes the schema ([D-015](DECISIONS.md)).

### Still open
- LICENSE (Q7); independent expert review of the ground truth (later milestone, A11).

## [V0.1.1] — Architecture Review & Freeze — 2026-07-03

Owner architecture review approved the package **with one required change** (documents → readiness
artifacts), now applied. **Milestone 0 is FROZEN**; no further architecture documents.

### Changed (required review change — [D-011](DECISIONS.md))
- Reframed the product from documentation-centric to **Enterprise Readiness Intelligence**: the engine
  reasons about **all** readiness artifacts — documents, controls, configurations, evidence, activities
  (e.g. penetration test), training, reviews, audits — of which **documents are one generatable
  subset**. Renamed the `Document Planner` → **`Readiness Planner`**; the generation plane is now the
  **Fulfillment plane**. Non-document artifacts are surfaced as *actions with an owner*.
- Broadened `Requirement.satisfied_by` and added the `ReadinessArtifact` type set + `ReadinessPlan` in
  the [DOMAIN_MODEL](docs/DOMAIN_MODEL.md); recorded that **readiness is a spectrum, never binary**.

### Added
- [ENTERPRISE_READINESS_REGISTER](docs/ENTERPRISE_READINESS_REGISTER.md) — ERI's **Decision Object,
  dogfooded on itself** (elevated and renamed from the earlier `DOCUMENTATION_DECISION.md`;
  [D-012](DECISIONS.md)). Classifies every candidate readiness artifact Mandatory / Recommended /
  Optional / **Unnecessary-now**, each traced to a project fact.
- [COMPANY_FACTS](docs/COMPANY_FACTS.md) — the canonical **input** template the engine reasons from;
  establishes the **facts-first MVP** ([D-013](DECISIONS.md)): no repository parsing until the reasoning
  loop is proven on hand-written facts.
- Decisions [D-011](DECISIONS.md), [D-012](DECISIONS.md), [D-013](DECISIONS.md); open questions Q18
  (Obligation vs Requirement primitive — recorded, not changed) and Q19 (overlapping multi-jurisdiction
  reasoning); a **Knowledge-Acquisition research roadmap** and its elevation to the **top structural
  risk**; and a **reasoning-benchmark-platform** identity in [VISION](docs/VISION.md).

### Deliberately NOT done (resisting Phase-0 scope creep)
- No `/contracts/*.md` and no `ASSUMPTIONS.md` — implementation-support docs, deferred to **M1**.
- No code, parsers, prompts, RAG, vector DBs, APIs, or UI. The primitive stays `Requirement` (D-003).

## [V0.1] — Architecture Phase — 2026-07-02

**Status:** Architecture only. No code.

### Added
- Initial repository of research/architecture documentation.
- Problem statement, product vision, and reasoning-first product philosophy.
- Reasoning pipeline architecture: `Knowledge → Knowledge Builder → Requirement Graph → Gap Analyzer
  → Decision Object → Document Planner → Generator → Audit Package → Enterprise Readiness Report`.
- Domain model with the **Requirement** as the canonical primitive; a **Traceability Law** (no
  requirement without a traceable authoritative trigger).
- Knowledge model (public/private/personal) and a **Knowledge Reliability Contract**
  (Scope · Jurisdiction · Time · Trust · Freshness).
- Research questions RQ1–RQ7; a reasoning benchmark (expert vs engine) with precision/recall/gap/
  priority/explanation metrics; V0.1 success criteria.
- MVP definition (intentionally minimal), roadmap, security model (provider abstraction; code never
  leaves customer infrastructure), risk register, and open questions requiring owner decisions.
- Decision log ([DECISIONS.md](DECISIONS.md)) seeded with the foundational architecture decisions.

### Deliberately NOT done
- No source code, parsers, prompts, RAG, vector databases, APIs, or UI.
- No extraction of any external reasoning runtime.
- License not finalized (owner decision pending).
