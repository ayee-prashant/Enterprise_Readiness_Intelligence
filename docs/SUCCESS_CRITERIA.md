# Success Criteria

> **Beautiful documents are NOT success. Correct reasoning is.**

## What V0.1 must prove

V0.1 succeeds if, for the benchmark company/companies, the engine correctly determines:

1. **What documents are required** — the required-artifact set matches expert ground truth.
2. **Why they are required** — every requirement carries a correct, sufficient trace.
3. **What evidence supports them** — each requirement names the evidence that would satisfy it.
4. **What regulations triggered them** — the regulation link in the trace is correct.
5. **What standards triggered them** — the standard/control link in the trace is correct.
6. **What is missing** — gap analysis (present/partial/missing) matches the company's actual state.
7. **What should be prioritized** — the ordering matches expert prioritization.

If those seven hold, the reasoning thesis is validated — *independently of any generated document*.

## Framing as measurable bars (pre-registered before running)

Exact target numbers are set at benchmark-build time ([BENCHMARK](BENCHMARK.md)); the *shape* of the
bar is fixed now:

| Dimension | Bar (direction) |
|---|---|
| Mandatory **recall** | Very high — missing a Mandatory requirement is a hard fail |
| **False requirement** rate | Very low — near zero for Mandatory-level false positives |
| **Mandatory↔Unnecessary** confusion | ≈ zero — the single most damaging error class |
| **Trace completeness & correctness** | 100% of emitted requirements carry a *correct* trace |
| **Gap detection** | Matches actual company state on a clear majority of requirements |
| **Priority** | Ordering agrees with expert on the top-priority items |
| **Readiness score** | Reproducible, monotonic, and correlated with expert judgment |

A number without its reasoning is not accepted as evidence — every result is stored with its *why*.

## Explicit non-criteria (things that are NOT success)

- ❌ Document aesthetics, formatting, or length.
- ❌ Volume of documents generated.
- ❌ Demo impressiveness.
- ❌ Speed or cost (a later concern; correctness first — see [RISKS](RISKS.md)).
- ❌ The model "sounding confident."

## The disqualifiers (any one = not ready)

- Any **hallucinated** requirement (one that cannot name a correct authoritative trigger) reaches the
  output. *(By design the Traceability Law suppresses these; if one leaks, that is a correctness
  failure, not a cosmetic one.)*
- A **Mandatory** requirement is labeled Unnecessary/Optional, or vice-versa, on a benchmark case.
- The readiness score is **non-reproducible** (same inputs, different score) or **non-monotonic**
  (closing a gap lowers the score).

## How success gates the next phase

V0.1 success does **not** authorize scaling generation. It authorizes the next *reasoning/knowledge*
milestone (more standards, more jurisdictions, larger benchmark corpus) per the [ROADMAP](ROADMAP.md).
Generation breadth is deferred until determination is proven and trusted.

## Long-form definition of done (this architecture phase)

This phase (documentation) is "done" when: all deliverable docs exist and are internally consistent;
the architecture, domain model, knowledge model, research questions, benchmark, and success metrics
are frozen pending owner review; and the open questions requiring owner decisions are surfaced. Then:
**stop and present for review** — no code until approved.
