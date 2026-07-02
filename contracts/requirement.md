# Contract: Requirement (the canonical primitive)

> 🟠 **DRAFT M1 — subject to first benchmark replay.** Intentionally tiny. The schema **grows from real
> usage**, not up front — the first `company_001` run decides which extra fields are actually needed
> ([D-015](../DECISIONS.md)). Do not treat as frozen.
>
> **Boundary:** the Requirement Graph → every downstream layer.
> Everything the engine determines is a `Requirement`, referenced **by stable id** ([D-003](../DECISIONS.md)).

## Minimal core (M1)
```
Requirement
  id                stable identity (opaque; the reference every layer uses)
  statement         the obligation in one line ("Provide notice before collecting personal data")
  obligation_level  Mandatory | Recommended | Optional | Unnecessary
  trigger           the authoritative source that makes it apply ("DPDP Act 2023 s.5")
  status            present | partial | missing | unknown   (filled by Gap Analyzer)
```
That is **enough** to produce and score the first Decision Object. Nothing more is defined yet.

## Invariants (contract-critical, even in draft)
1. **Traceability Law** — a Requirement without a valid `trigger` is **invalid and must not be
   emitted** ([D-004](../DECISIONS.md)). This holds regardless of how the schema grows.
2. **Obligation is derived where possible, not guessed** — and `Unnecessary` is a first-class value,
   not an omission ([D-005](../DECISIONS.md)).
3. **Identity is semantic** — `id` is incidental; the *obligation* is the identity.

## Fields the benchmark may promote (candidates, NOT yet in the contract)
Recorded so they aren't lost, but **deliberately excluded** until `company_001` shows they're needed:
`applies_because` (which CompanyFact triggered it) · `depends_on` (other Requirement ids) ·
`satisfied_by` (the ReadinessArtifact that would satisfy it) · `confidence`. If the first run reasons
correctly without one of these, it does not enter the schema.

## Recorded, not adopted
`Obligation` as a deeper primitive than `Requirement` (Q18) — keep `Requirement` for M1.
