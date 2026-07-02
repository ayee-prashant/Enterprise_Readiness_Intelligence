# Contract: Knowledge Record (the Reliability Contract)

> **Boundary:** Knowledge plane → Reasoning plane.
> Every unit of knowledge ERI reasons over — a regulation, standard, control, license rule, best
> practice, template — is stored as a record carrying **Reliability Contract** metadata. The engine
> **never hardcodes regulations** ([D-002](../DECISIONS.md)); it queries records.

## Shape
```
KnowledgeRecord
  id              stable identity
  type            Regulation | Standard | Control | LicenseRule | BestPractice | Template
  identifier      canonical citation (e.g. "ISO/IEC 27001:2022 A.5.1", "DPDP Act 2023 s.8")
  applicability   the rule mapping CompanyFacts → this record applies (e.g. stores_personal_data
                  AND operates_in:India ⇒ applies). Drives Requirement.applies_because.
  obligation_hint Mandatory | Recommended | Optional  (the source's own strength, where derivable)
  body_ref        pointer/summary — NOT reproduced copyrighted text (see invariant 4)

  # --- Reliability Contract (must-carry) ---
  scope           what it governs / its boundary
  jurisdiction    country/region it applies to (first-class)
  time            version + effective/expiry dates (e.g. "ISO 27001:2022")
  trust           authority tier: statute/regulator > official standard > auditor guidance >
                  best-practice > generic template
  freshness       last_verified + staleness state (fresh | stale) per the freshness policy
```

## Invariants (contract-critical)
1. **Every record carries the full Reliability Contract** (Scope · Jurisdiction · Time · Trust ·
   Freshness). A record missing any is not admissible for triggering a Requirement.
2. **Knowledge never decides applicability by itself** — it *offers* an applicability rule; the
   Requirement Graph evaluates it against CompanyFacts. Knowledge is a library, not a judge.
3. **Superseded, not deleted** — an obsolete record is marked `superseded → replacement_id`, never
   removed; historical decisions must stay explainable ([KNOWLEDGE_ACQUISITION](../docs/KNOWLEDGE_ACQUISITION.md)).
4. **No redistribution of copyrighted text** — standards like ISO 27001 are referenced by
   `identifier` + ERI's own control mapping; `body_ref` must not embed paywalled full text
   ([RISKS](../docs/RISKS.md) R9, [OPEN_QUESTIONS](../docs/OPEN_QUESTIONS.md) Q6).
5. **Conflicts surface, not hide** — when two admissible records conflict, both traces are emitted and
   flagged `conflict` for review; trust-ordering + jurisdiction-specificity + freshness break ties.

## M1 scope
A **small, curated, single-standard / single-jurisdiction** pack (KA-1). Acquisition modes and scaling
are the Knowledge-Acquisition research track (KA-2…KA-5), gated by benchmark, not built ahead of it.
