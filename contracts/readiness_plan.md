# Contract: Readiness Plan

> 🟠 **DRAFT M1 — subject to first benchmark replay.** The dependency/owner/evidence fields are
> *candidates*; the first run decides which are real ([D-015](../DECISIONS.md)). Not frozen.
>
> **Boundary:** Readiness Planner → Generator / Report. The ordered set of artifacts **and actions**
> required to close the Decision Object's gaps. Documents are one type; most items are **actions with an
> owner** ([D-011](../DECISIONS.md)). Planning ≠ writing.

## Minimal core (M1)
```
ReadinessPlan
  items[]   ordered by the Decision Object's priority

PlanItem
  requirement_ids  → [Requirement.id] this item satisfies
  artifact_type    Document | Policy | Control | Configuration | Evidence |
                   Activity | Training | Review | Audit
  generatable      bool   (true only for Document/Policy prose)
  action           imperative for non-generatable items ("Notify the Data Protection Board of a breach")
```

## Invariants (contract-critical, even in draft)
1. **Only `generatable` items reach the Generator.** Everything else is *reported as an action*, never
   fabricated. The Generator writing a "penetration test" would be a defect.
2. **No new requirements** — a PlanItem may only reference `requirement_id`s already in the Decision
   Object (renderer contract).
3. **Every item traces** to the Requirement(s) it satisfies, so the audit trail holds.

## Candidate fields (NOT yet in the contract)
`owner` · `evidence_needed` · `depends_on` — promoted only if `company_001` needs them.

## M1 scope
The MVP produces a plan but **generates exactly one** `Document` item; all others are surfaced as
actions ([MVP](../docs/MVP.md)). Generation breadth is Milestone 5.
