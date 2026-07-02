# Knowledge Acquisition (research — design only)

> This document answers *where knowledge comes from and how it stays correct*. It is **research**, not
> implementation. No ingestion code, no crawlers, no parsers in this phase.

The governing rule: **knowledge must remain independent from reasoning, and the engine must never
hardcode regulations** ([D-002](../DECISIONS.md)). Everything below is about keeping the *knowledge
plane* authoritative, current, and traceable.

## The seven questions this phase must answer

### 1. Where do regulations come from?
Candidate authoritative sources (to be confirmed per jurisdiction):
- **Regulations:** official government/regulator publications (e.g. India's DPDP Act text and rules;
  EU GDPR official journal). Primary text, not secondary summaries.
- **Standards:** the standards bodies (ISO/IEC, AICPA for SOC 2, NIST, OWASP). **Caveat:** some
  standards texts (notably ISO/IEC 27001) are **copyrighted and paywalled** — ERI must reference them
  by identifier and control mapping, **not** reproduce their text (see Risk below).
- **Licenses:** SPDX license list and canonical license texts (mostly redistributable).
- **Best practices:** reputable, attributable guidance (OWASP, CIS, cloud provider well-architected
  guidance).

### 2. Who maintains them?
Each source has an owner (a regulator, a standards body, a foundation). The knowledge record stores the
**maintainer** and the **canonical URL/citation** so currency can be re-verified.

### 3. How are versions tracked?
Every knowledge record is **versioned** (Time field of the Reliability Contract): standard edition
(e.g. "ISO 27001:2022"), regulation amendment, effective/expiry dates. Reasoning always cites the
*version* it used, so a decision is reproducible against the knowledge as it was.

### 4. How are obsolete regulations removed?
- Superseded records are **marked superseded** (pointing to their replacement), never silently
  deleted — historical decisions must remain explainable.
- A **freshness policy** flags records past a re-verification interval as *stale* (lower Trust) until
  re-checked.

### 5. How are conflicts resolved?
Design principle (trust ordering): *statute/regulator > official standard > auditor guidance >
best-practice > generic template*, and *more-jurisdiction-specific > more-general*, and *fresher >
staler*. When two admissible sources still conflict, the Requirement is emitted with **both traces**
and flagged `conflict` for human review — ERI surfaces the conflict rather than hiding it.

### 6. Which sources are authoritative?
Authority is explicit in the **Trust** field, not implicit. A blog post and a regulator are both
storable, but reasoning weights them by declared Trust, and the Traceability Law means a Requirement
must ultimately rest on an authoritative (not merely plausible) source.

### 7. How are country-specific rules supported?
Jurisdiction is a first-class field. The **CompanyProfile.country** (+ where it hosts, + where its
customers are) selects the applicable jurisdictional knowledge. Adding a country = adding knowledge
records with that Jurisdiction; **no engine change**. This is the direct answer to the
"wrong-jurisdiction" failure mode (e.g. applying US 401(k)-style rules to an Indian company).

## Acquisition modes (design options, not chosen)

To be decided in a later phase (recorded in [OPEN_QUESTIONS](OPEN_QUESTIONS.md)):
- **Curated packs:** hand-curated, versioned knowledge packs per standard/jurisdiction (highest trust,
  slowest to scale).
- **Assisted ingestion:** tooling-assisted extraction from authoritative sources with human
  verification (faster, needs QA).
- **Hybrid:** curated control mappings + referenced (not reproduced) standard identifiers.

The **MVP assumption** (see [MVP](MVP.md)) is a *small, curated, single-standard, single-jurisdiction*
knowledge pack — deliberately tiny, to validate reasoning before investing in acquisition scale.

## Legal / IP constraint (must-carry)

> **Standards text may be copyrighted.** ERI must not redistribute ISO (and similar) standard texts.
> It references them by clause/control identifier and its own control mapping. This constraint shapes
> the whole knowledge design and is tracked as a risk ([RISKS](RISKS.md)) and an owner decision
> ([OPEN_QUESTIONS](OPEN_QUESTIONS.md)).

## Knowledge acquisition is the top structural risk → a research roadmap

Keeping knowledge **correct and current** is ERI's hardest long-term problem — bigger than the LLM or
the reasoning ([RISKS](RISKS.md), "top structural risk"). Regulations amend, standards revise, guidance
changes; *who updates it, and how is currency proven?* This is treated as a **research track**, not an
implementation sprint. Staged (research questions, not build tasks):

| Stage | Research question | "Answered" looks like |
|---|---|---|
| **KA-1 (MVP)** | Can a *tiny, hand-curated* single-standard/single-jurisdiction pack support correct, traceable reasoning at all? | The MVP benchmark passes on curated knowledge. |
| **KA-2** | What is the **currency model** — how do we detect and flag a source as stale before it corrupts a decision? | Freshness policy + superseded-marking proven on a real amendment (e.g. a DPDP rule change). |
| **KA-3** | How far can **assisted ingestion** (tool-extracted + human-verified) scale a pack **without** losing trace/trust (RQ7)? | Explainability metrics hold as a pack grows across editions. |
| **KA-4** | How is **conflict/authority** resolved at scale beyond "flag for review"? | A trust-ordering rubric validated against expert adjudication. |
| **KA-5** | What is the **cost/cadence** of keeping N standards × M jurisdictions current, and who owns it? | A defensible maintenance model (not a growing liability). |

**Guardrail across all stages:** knowledge grows only as fast as reasoning is *proven* (by benchmark)
to use it — never ahead of it.

## The anti-pattern to avoid

**Knowledge becoming the product.** It is tempting to pour effort into an ever-larger regulation
database. That is a different (lower-margin, commoditizable) business. Knowledge exists *to serve
reasoning*; acquisition scales only as fast as reasoning can be *proven* to use it well
([BENCHMARK](BENCHMARK.md), [RISKS](RISKS.md)).
