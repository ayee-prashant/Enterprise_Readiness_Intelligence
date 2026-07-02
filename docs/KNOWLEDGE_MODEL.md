# Knowledge Model (design only)

> How ERI organizes what it *knows*. Knowledge is a **separate plane** from reasoning ([D-002](../DECISIONS.md)):
> the engine queries knowledge; it never hardcodes it.

## Three knowledge tiers

### PUBLIC — the world's requirements
Authoritative, external, shared across all customers.
- Government regulations: **DPDP** (India), **GDPR** (EU), and others by jurisdiction.
- Standards & frameworks: **ISO 27001**, **SOC 2**, **NIST**, **OWASP**.
- Open-source **license** rules.
- Security standards & best practices.
- Reference **templates** (structure referenced; copyrighted text not reproduced — see
  [KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md)).

### PRIVATE — the company's own facts
Confidential to one customer; **must be able to stay on the customer's infrastructure** ([SECURITY](SECURITY.md)).
- Repository, architecture, existing documentation, policies, infrastructure, CI/CD, database, API
  definitions, deployment.
- These become **CompanyFacts** and **ExistingArtifacts** (see [DOMAIN_MODEL](DOMAIN_MODEL.md)).

### PERSONAL — the owner's intent
The company's *preferences and goals* that shape obligation levels and priority.
- Business goals, risk appetite, target customers, launch timeline, preferred certifications,
  preferred standards.
- Personal knowledge **tunes** reasoning (e.g. "pursuing SOC 2 in 6 months" makes SOC 2 controls
  Mandatory rather than Recommended); it is never injected as raw text that overrides the law.

## The Knowledge Reliability Contract

**Every knowledge record — regardless of tier — must answer the same five questions.** This single
interface is what lets ERI add new sources (a new regulator, a financial API, company docs, personal
notes) by *plugging in*, rather than special-casing each one.

| Field | Question | Example |
|---|---|---|
| **Scope** | What domain is this source authoritative for? | "EU data protection" / "this repo" |
| **Jurisdiction** | Which country / org does it apply to? | India (DPDP) · EU (GDPR) · this company |
| **Time** | Live, historical, or versioned? Effective/expiry dates? | "ISO 27001:2022" · "as of 2026-01" |
| **Trust** | What confidence should reasoning assign it? | authoritative regulator > blog post |
| **Freshness** | When was it last updated/verified? | last synced 2026-06-30 |

A knowledge record without these fields is **not admissible** to reasoning. This mirrors the
Traceability Law on the knowledge side: reasoning may only stand on knowledge that can describe its own
authority and currency.

## How the tiers combine in reasoning

```
PUBLIC   →  defines what requirements EXIST and their obligation baseline (Mandatory by law/standard)
PRIVATE  →  defines what the company IS and what it ALREADY HAS (applicability signals + existing)
PERSONAL →  tunes obligation level & priority (goals, timeline, risk appetite, chosen certifications)
```

- **PUBLIC × PRIVATE** → *which* requirements apply (applicability).
- **× PERSONAL** → *how mandatory* and *in what order* (obligation + priority).

## Non-negotiables

1. **Knowledge never decides.** It supplies sourced facts + reliability metadata. Determination is
   reasoning's job.
2. **No hardcoded regulations in the engine.** Regulations live in the knowledge layer, versioned and
   replaceable. Adding India or the EU is a knowledge change, not an engine change.
3. **Provenance always survives.** A requirement traces back through knowledge to an authoritative
   source with a version (Traceability Law).
4. **Private/Personal data honors the security model.** It can be kept on customer infrastructure; it
   is never required to transit a vendor cloud (see [SECURITY](SECURITY.md)).

## Trust ordering (design principle)

When sources conflict, reasoning prefers the higher-authority, more-jurisdiction-specific, fresher
source. Concretely: *statute/regulator > official standard > auditor guidance > best-practice article
> generic template.* Conflict resolution rules are sketched in
[KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md).

## Explicitly out of scope this phase

No vector database, no embedding scheme, no ingestion pipeline, no storage format decision, no
retrieval implementation. This document defines *what knowledge must carry and how it is tiered*, not
how it is stored or fetched.
