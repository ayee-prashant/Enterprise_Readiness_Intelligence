# Contracts

> **Milestone 1 — first act.** These files freeze the **interfaces** between planes *before* any code
> is written. Each contract is a producer → consumer boundary with a defined input, output, and
> invariants. They promote the prose contracts that were validated in [ARCHITECTURE](../docs/ARCHITECTURE.md)
> and [DOMAIN_MODEL](../docs/DOMAIN_MODEL.md) (Phase 0, frozen) into a dedicated, freezable surface.

## The rule

> **Freeze the contract before implementing either side of it.** A layer may be rebuilt freely as long
> as it keeps its contract. If a change forces edits across a contract boundary, that is a defect in
> the separation, not a licence to couple the layers ([D-002](../DECISIONS.md)).

These are **prose/interface specs in Markdown — not schema-in-code.** A code schema (JSON Schema,
types) is generated from a contract only when the layer that needs it is being built; the Markdown
contract remains the source of truth for *meaning*.

## The contracts

| Contract | Boundary (producer → consumer) | Status |
|---|---|---|
| [company_facts](company_facts.md) | **Input** → Knowledge Builder / Reasoning | 🟡 M1 draft (stable — defines the input) |
| [knowledge_record](knowledge_record.md) | Knowledge → Reasoning | 🟡 M1 draft (stable — reliability metadata) |
| [requirement](requirement.md) | Requirement Graph → everything (the primitive) | 🟠 Draft — benchmark-shaped |
| [decision_object](decision_object.md) | Reasoning → Fulfillment (the IR / the Register) | 🟠 Draft — benchmark-shaped |
| [readiness_plan](readiness_plan.md) | Readiness Planner → Generator / Report | 🟠 Draft — benchmark-shaped |

> 🟠 **Benchmark-shaped** = intentionally minimal; the schema is grown by evidence from the first
> `company_001` reasoning run, **not** fixed up front ([D-015](../DECISIONS.md)). Let the benchmark
> shape the architecture, not the reverse. The two `company_facts` / `knowledge_record` contracts are
> more stable because they describe *inputs*, which the benchmark also depends on.

## Invariants that span all contracts

1. **Traceability Law** — no `Requirement` crosses a boundary without a full trace to an authoritative
   trigger ([DOMAIN_MODEL](../docs/DOMAIN_MODEL.md#the-traceability-law-invariant)).
2. **Renderer contract** — consumers of the [decision_object](decision_object.md) may format, order,
   and render it; they may **never** introduce, remove, reinterpret, or strengthen a requirement.
3. **Facts are signals, not requirements** — [company_facts](company_facts.md) states what is *true*
   about the company, never what it *needs*.
4. **Documents are one artifact type** — the [readiness_plan](readiness_plan.md) carries actions and
   controls too; only `Document`-type items are generatable prose ([D-011](../DECISIONS.md)).
