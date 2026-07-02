# Architecture (design only)

> Design intent, not implementation. No code, no prompts, no schemas-in-code. Every layer below is a
> **contract**: a defined input, a defined output, and a single responsibility. Every layer must be
> **independently replaceable**.

## Three independent planes

The system is organized into three planes that must never bleed into each other:

```
   KNOWLEDGE plane        REASONING plane                         FULFILLMENT plane
   (what is true /        (what THIS company needs / why)         (plan ALL required artifacts &
    what exists)                                                   actions; generate the doc subset)
```

- **Knowledge** answers *"what requirements exist in the world, and what does this company already
  have?"* It is versioned, sourced, and country-aware. It never decides what a company needs.
- **Reasoning** answers *"given the knowledge, what does THIS company need, why, and in what order?"*
  It never hardcodes regulations and never writes prose.
- **Fulfillment** answers *"plan the decided-upon missing artifacts — documents, controls,
  configurations, evidence, activities, training, reviews, audits — and generate the ones that are
  documents."* Readiness is broader than documentation: most required artifacts are **actions with an
  owner**, not files. This plane never introduces, removes, or strengthens a requirement — it only
  renders and plans what reasoning decided ([D-011](../DECISIONS.md)).

This separation is decision [D-002](../DECISIONS.md). It is what makes the system auditable, updatable
without touching reasoning, and portable across jurisdictions.

## The pipeline

```
   INPUTS
   ├─ Repository (code, architecture, infra, CI/CD, DB, cloud, existing docs)
   ├─ Company Profile (country, industry, hosting, customer type, certifications, risk appetite)
   └─ Business Context (goals, launch timeline, target customers)
        │
        ▼
 ┌──────────────────────────────────────────────────────────────────────────┐
 │ 1. KNOWLEDGE                → the raw, sourced, versioned facts            │  Knowledge plane
 │ 2. KNOWLEDGE BUILDER        → normalized, query-ready knowledge + repo facts│
 ├──────────────────────────────────────────────────────────────────────────┤
 │ 3. REQUIREMENT GRAPH        → what applies + WHY (traceable Requirements)  │  Reasoning plane
 │ 4. GAP ANALYZER             → required − existing = gaps                   │
 │ 5. DECISION OBJECT          → the reasoning result: requirements, gaps,    │
 │                                obligation levels, priority, readiness       │
 ├──────────────────────────────────────────────────────────────────────────┤
 │ 6. READINESS PLANNER        → which artifacts & actions are required,       │  Fulfillment plane
 │                                in what order (docs, controls, config,        │
 │                                evidence, activities, training, reviews)      │
 │ 7. GENERATOR                → produce the DOCUMENT subset from the plan      │
 │ 8. AUDIT PACKAGE            → artifacts + evidence + trace, bundled         │
 └──────────────────────────────────────────────────────────────────────────┘
        │
        ▼
   9. ENTERPRISE READINESS REPORT  (reasoning first; generated docs last)
```

## Layer-by-layer contracts

### 1. Knowledge
- **Responsibility:** hold the world's requirements (regulations, standards, controls, license rules,
  best practices, templates) as sourced, versioned records; and hold the company's *existing* private
  facts (repo, infra, existing docs). See [KNOWLEDGE_MODEL](KNOWLEDGE_MODEL.md).
- **In:** authoritative sources (public), the company's repo/docs (private), owner preferences
  (personal).
- **Out:** retrievable knowledge records, each carrying its **Reliability Contract** metadata
  (Scope · Jurisdiction · Time · Trust · Freshness).
- **Never:** decides applicability. It is a library, not a judge.

### 2. Knowledge Builder
- **Responsibility:** normalize heterogeneous knowledge into a query-ready form, and extract structured
  **facts** from the repository/profile (e.g. "stores PII", "hosts in EU", "processes payments",
  "has third-party subprocessors"). These facts are the *applicability signals* reasoning will use.
- **In:** raw knowledge + raw inputs.
- **Out:** (a) normalized requirement knowledge; (b) a **Company Fact Set** (structured, typed facts
  with provenance back to the repo/profile line/file that produced them).
- **Never:** decides what is required. It states *what is true about the company*, not *what the
  company needs*.

### 3. Requirement Graph
- **Responsibility:** the core reasoning act. Match **Company Facts** against **Applicability Rules**
  in the knowledge to produce a graph of **Requirements** — each with an obligation level and a
  **trace** to its authoritative trigger. Requirements have dependencies (a policy may require an
  underlying control; evidence may require a process).
- **In:** normalized knowledge + Company Fact Set.
- **Out:** a **Requirement Graph** of Requirement nodes (see [DOMAIN_MODEL](DOMAIN_MODEL.md)) linked by
  `triggered_by`, `depends_on`, `satisfied_by`.
- **Law:** **Traceability Law** — a Requirement with no traceable authoritative trigger is invalid and
  is not emitted ([D-004](../DECISIONS.md)).

### 4. Gap Analyzer
- **Responsibility:** compare **required** (Requirement Graph) against **existing** (Company Fact Set:
  what policies/docs/controls/evidence the company already has) to compute **Gaps**.
- **In:** Requirement Graph + existing artifacts/controls from the Company Fact Set.
- **Out:** a set of **Gap** records (`requirement_id`, status ∈ {present, partial, missing, unknown},
  evidence-of-existing-if-any). Gap analysis is deliberately a *set operation over stable IDs*, not a
  fuzzy text comparison — enabled by the Requirement primitive.

### 5. Decision Object
- **Responsibility:** the single, structured reasoning result the rest of the system renders from.
  Carries: applicable Requirements (with obligation level + trace), Gaps, **Priority** (dependency- and
  risk-ordered), and the **Enterprise Readiness** assessment. This is the analog of a compiler's IR:
  everything downstream reads it; nothing downstream re-reasons.
- **In:** Requirement Graph + Gaps + priority/readiness computation.
- **Out:** the **Decision Object** (see [DOMAIN_MODEL](DOMAIN_MODEL.md#decision-object)).
- **Contract:** downstream layers may format/order/render it but must **never** add, drop, or
  strengthen a requirement (the "renderer contract").

### 6. Readiness Planner
- **Responsibility:** decide *which* missing artifacts and **actions** are required and in *what
  order*, from the Decision Object's Gaps + Priority + dependencies. Readiness artifacts span
  **documents, controls, configurations, evidence, activities, training, reviews, audits** — documents
  are only one type. Planning ≠ writing. Non-document artifacts are surfaced as **actions with an
  owner** (e.g. "run a penetration test", "enable MFA", "configure backups"); the engine decides they
  are required and traces why — it does not perform them ([D-011](../DECISIONS.md)).
- **In:** Decision Object.
- **Out:** a **Readiness Plan** (ordered list of artifacts *and* actions, each tagged with its type and
  linked to the Requirement(s) it satisfies and the evidence it must reference).

### 7. Generator
- **Responsibility:** produce the **document-type** artifacts named by the plan (the subset that is
  writable prose). Non-document actions from the plan are reported, not generated. In MVP, exactly
  **one** document.
- **In:** Readiness Plan + relevant knowledge (templates/standards references) + company facts.
- **Out:** generated artifact(s), each stamped with the Requirement IDs it satisfies.
- **Never:** invents a requirement. If the plan doesn't call for it, it isn't written.

### 8. Audit Package
- **Responsibility:** bundle generated artifacts + the evidence each requirement needs + the full
  trace (`document → requirement → control → standard/regulation → source`) into an
  auditor-consumable package.
- **Out:** a self-describing bundle where every artifact can prove *why it exists*.

### 9. Enterprise Readiness Report
- **Responsibility:** the human-facing output. **Reasoning first** (applicable requirements, gaps,
  priority, readiness score + explanation); **generated documents last**. Never leads with generated
  prose.

## The reasoning IR (Decision Object) — why it matters

Making the reasoning result an explicit, structured **Decision Object** (not free text) is what lets
generation stay "dumb" and keeps behavior separable from presentation. It also makes the benchmark
possible: you can score the Decision Object's requirements/gaps/priority against a human expert's list
*without* looking at any generated document. See [BENCHMARK](BENCHMARK.md).

## Provider abstraction (cross-cutting)

Reasoning and generation both call a language model *through an abstraction* that supports hosted and
on-prem/local providers (OpenRouter, OpenAI, Azure OpenAI, Anthropic, Ollama, vLLM, local, enterprise
on-prem). The customer chooses where reasoning happens; source code and private facts never leave the
chosen environment. See [SECURITY](SECURITY.md). *(Design requirement only — not implemented in this
phase.)*

## Replaceability test

Each layer passes if it can be swapped without touching its neighbors' contracts:
- Swap the **Knowledge** source (add a new country's regulator) → nothing else changes.
- Swap the **Generator** (new template engine) → reasoning untouched.
- Swap the **provider** (hosted → on-prem) → contracts untouched.
If a change forces edits across planes, the separation has leaked — treat that as a defect.

## Explicitly out of scope this phase

No implementation of any layer; no prompt design; no data schemas in code; no vector store; no API;
no UI; no runtime extraction. This document defines *contracts and responsibilities* only.
