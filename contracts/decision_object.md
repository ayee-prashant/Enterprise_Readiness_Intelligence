# Contract: Decision Object (the reasoning IR / the Register)

> 🟠 **DRAFT M1 — subject to first benchmark replay.** Kept minimal on purpose; the `company_001` run
> may reveal a missing layer (e.g. a richer explanation object) — let evidence add it ([D-015](../DECISIONS.md)).
>
> **Boundary:** Reasoning plane → Fulfillment plane. The single structured result the Fulfillment plane
> renders from — the same shape as the [Enterprise Readiness Register](../docs/ENTERPRISE_READINESS_REGISTER.md)
> dogfooded on ERI ([D-012](../DECISIONS.md)). Everything downstream reads it; **nothing re-reasons.**

## Minimal core (M1)
```
DecisionObject
  requirements[]   Requirement refs (with obligation_level + trigger)   → requirement.md
  gaps[]           { requirement_id, status }        (status: present | partial | missing | unknown)
  priority[]       ordered [ requirement_id ] + one-line rationale each
  unnecessary[]    Requirements explicitly ruled out (with why)  — anti-over-generation
  readiness        { value: 0..100, explanation }
```

## Invariants (contract-critical, even in draft)
1. **Renderer contract** — consumers may format/order/render; they may **never introduce, remove,
   reinterpret, or strengthen** a requirement. All determination happens *before* this object.
2. **Gap analysis is a set operation** over stable `requirement_id`s (required − existing), not fuzzy
   text matching.
3. **Readiness is a spectrum, never binary** — `readiness.value` is an explained percentage; there is
   no `ready: true/false` field. Must be reproducible + monotonic (formal weights = Q13).
4. **`unnecessary[]` is required output** — an empty list on a non-trivial company signals the
   "recommend everything" failure ([RISKS](../docs/RISKS.md) R2).

## The benchmark scores THIS, not the documents
`company_001`'s `expected_*` files are the ground truth; the Decision Object is graded against them on
precision / recall / gap / priority / explanation — **without** looking at any generated prose
([BENCHMARK](../docs/BENCHMARK.md), [D-007](../DECISIONS.md)).
