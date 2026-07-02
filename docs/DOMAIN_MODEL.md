# Domain Model (design only)

> The semantic backbone. These are *conceptual* entities and relationships — not database tables, not
> code classes. Naming and fields are illustrative to make the reasoning precise.

## The canonical primitive: the **Requirement**

Everything the engine determines is expressed as **Requirements**. A Requirement is an *obligation*
that applies (or might apply) to the company, with a stable identity, an obligation level, and a
**trace** to why it exists. Every other layer references Requirements **by ID** — gaps, priority,
generated documents, evidence, and the readiness score are all *about* Requirements.

```
Requirement
  id                 stable identity (the reference every layer uses)
  statement          the obligation, in one line ("Maintain an Information Security Policy")
  obligation_level   Mandatory | Recommended | Optional | Unnecessary        (see below)
  applies_because    Applicability trace: which Company Fact(s) triggered it
  triggered_by       → Control / Standard / Regulation (the authoritative trigger)
  depends_on         → other Requirement ids (a policy may require an underlying control)
  satisfied_by       → a ReadinessArtifact: Document | Policy | Control | Configuration |
                        Evidence | Activity | Training | Review/Audit that would satisfy it
  status             (filled by Gap Analyzer) present | partial | missing | unknown
  confidence         how sure applicability is (reserved; derived, not guessed where possible)
```

**Why a stable primitive (analogous to a proven pattern):** if the reasoning unit is the Requirement
(not an English sentence or a "document to generate"), then traceability is *by reference*, gap
analysis is a *set operation*, and generation can be "dumb." This is decision [D-003](../DECISIONS.md).

**Identity is semantic, not numeric.** The `id` is an implementation detail; the *obligation* is the
real identity. Deduplication/merging of equivalent requirements from different sources is a known,
deferred problem (not solved this phase).

## Obligation level (the highest-stakes distinction)

| Level | Meaning | Source of truth |
|---|---|---|
| **Mandatory** | Legally/contractually required, or required by a standard the company is pursuing | Derived from the authoritative source's own language + applicability rule |
| **Recommended** | Strong best practice; expected by auditors/customers though not strictly mandated | Standard/best-practice knowledge + risk appetite |
| **Optional** | Situationally useful; defensible to skip | Reasoning over profile/goals |
| **Unnecessary** | Explicitly *not* needed for this company (and saying so is valuable) | Reasoning: applicability rule evaluates to false |

**Principle:** obligation level is **derived from knowledge, not guessed by the model** wherever the
source permits ([D-005](../DECISIONS.md)). Naming *Unnecessary* items is a feature — it prevents the
"generate documents nobody needs" failure.

## The Traceability Law (invariant)

> **Every emitted Requirement must carry a full trace:**
> `Requirement → Control → Standard/Regulation → Authoritative Source (with version)`.
> A Requirement that cannot name its trigger is **invalid** and is not emitted.

This is stronger than a disclaimer: untraceable requirements do not appear at all. It is the primary
defense against hallucinated compliance requirements ([D-004](../DECISIONS.md), [RISKS](RISKS.md)).
The generated-document trace extends it one more link:
`Document → Requirement → Control → Standard/Regulation → Source`.

## Supporting entities

### Knowledge-plane entities (the "world")
```
Regulation      a law/reg (GDPR, DPDP, ...) — jurisdiction, version, effective date, source
Standard        a framework (ISO 27001, SOC 2, NIST, OWASP ...) — version, scope
Control         an atomic control within a standard/reg (e.g. "access control policy exists")
LicenseRule     open-source / commercial license obligations
BestPractice    non-mandated but expected guidance
Template        a reference structure for an artifact (referenced, not necessarily reproduced)
```
Every knowledge entity carries **Reliability Contract** metadata (Scope · Jurisdiction · Time · Trust ·
Freshness) — see [KNOWLEDGE_MODEL](KNOWLEDGE_MODEL.md).

### Company-plane entities (the "company")
```
CompanyProfile  country, industry, hosting, customer type, certifications held, risk appetite, goals
CompanyFact     a typed, provenance-bearing fact extracted from repo/profile
                 ("stores PII" ← users table; "hosts in EU" ← infra config; "processes payments" ← code)
ExistingArtifact a policy/doc/control/evidence the company ALREADY has (feeds Gap Analysis)
```
A **CompanyFact** is an *applicability signal*, not a requirement. Its provenance points back to the
file/line/profile-field that produced it.

### Reasoning-plane entities
```
RequirementGraph  Requirements linked by triggered_by / depends_on / satisfied_by
Gap               { requirement_id, status, evidence_of_existing? } — required minus existing
Priority          an ordering over gaps, by dependency + obligation + risk appetite + goals
ReadinessScore    an explained, derived measure of enterprise readiness (NOT a vanity number)
```
**Readiness is a spectrum, never binary.** ERI never emits a single "ready / not-ready" flag —
enterprises are never "done." Readiness is a derived, explained percentage (e.g. 47% → 65% → 91%) that
moves as gaps close. A binary verdict would hide exactly the prioritized, partial progress that is the
point.

### The Decision Object
The structured reasoning result — the IR the whole generation plane renders from.
```
DecisionObject
  requirements[]   Requirement refs (with obligation_level + trace)
  gaps[]           Gap refs
  priority[]       ordered requirement/gap ids + rationale
  readiness        ReadinessScore + explanation
  unnecessary[]    Requirements explicitly ruled out (with why) — anti-over-generation
```
**Renderer contract:** the Readiness Planner, Generator, Audit Package, and Report may *format, order,
and render* the Decision Object; they may **never introduce, remove, reinterpret, or strengthen** a
requirement.

### Fulfillment-plane entities
```
ReadinessArtifact type ∈ {Document, Policy, Control, Configuration, Evidence, Activity,
                          Training, Review, Audit} — documents are ONE type; most are actions
ReadinessPlan    ordered artifacts & actions to fulfill, each ↔ Requirement ids it satisfies,
                  tagged by type (only Document-type items are generatable prose)
GeneratedArtifact a produced document, stamped with satisfied Requirement ids
AuditPackage     artifacts + required evidence + full traces, bundled for an auditor
EnterpriseReadinessReport  reasoning-first human output
```
**Documents are one artifact type, not the goal** ([D-011](../DECISIONS.md)). A required penetration
test, an enabled MFA control, or a configured backup is a first-class readiness artifact the plan
surfaces as an **action with an owner** — the engine decides it is required and traces why; it does not
perform it, and the Generator does not "write" it.

## Relationship map (conceptual)

```
CompanyFact ──applies_because──▶ Requirement ──triggered_by──▶ Control ──part_of──▶ Standard/Regulation ──from──▶ Source
                                    │  ▲                                                        (version, jurisdiction,
                          depends_on│  │satisfied_by                                             effective date)
                                    ▼  │
                                 Requirement                Gap ──about──▶ Requirement
                                                            GeneratedArtifact ──satisfies──▶ Requirement
```

## Design tensions recorded (not resolved this phase)

- **Requirement identity/dedup** across overlapping standards (ISO 27001 vs SOC 2 both want an access
  policy) — merge or keep separate with links? Deferred.
- **Obligation derivation** depends on whether authoritative sources are machine-readable/licensable
  (see [KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md), [OPEN_QUESTIONS](OPEN_QUESTIONS.md)).
- **CompanyFact extraction confidence** — a wrong fact ("stores PII") mis-triggers requirements; fact
  provenance + confidence is how we contain this. Extraction *method* is out of scope this phase.
