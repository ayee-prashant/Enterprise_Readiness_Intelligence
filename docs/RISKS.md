# Risks

> Risks are managed as **watch-items**, not eliminated up front. Each has a signal to watch for and an
> action. Most require *discipline*, not code.

## Risk register

| # | Risk | Watch for | Action / Mitigation |
|---|---|---|---|
| R1 | **Knowledge becomes the product** (turns into a regulation database instead of a reasoner) | Effort/roadmap tilting toward ingestion volume over reasoning quality | Knowledge scales only as fast as reasoning is *proven* to use it; benchmark gates knowledge growth ([ROADMAP](ROADMAP.md) M2) |
| R2 | **Generating documents nobody needs** | High false-requirement rate; "recommend everything" behavior | Model **Unnecessary** as first-class; obligation levels; precision + false-requirement metrics ([BENCHMARK](BENCHMARK.md)); RQ4 |
| R3 | **Supporting regulations incorrectly** (wrong control mapping) | Traces that don't hold up under expert audit | Traceability Law + human-audited Explanation Quality; conflict flagging |
| R4 | **Country-specific legal differences** (wrong jurisdiction, e.g. US rules for an Indian company) | Requirements citing the wrong jurisdiction's law | Jurisdiction is first-class in knowledge + profile; cross-jurisdiction benchmark cases (RQ1/RQ7) |
| R5 | **Outdated regulations** | Decisions resting on superseded versions | Versioned knowledge + freshness policy; superseded records marked, not deleted ([KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md)) |
| R6 | **Hallucinated compliance requirements** | Any requirement without a correct authoritative trigger | **Traceability Law** — untraceable requirements are suppressed by construction (D-004); RQ3 measures leakage |
| R7 | **Over-engineering before validation** | Building the full pipeline before the MVP loop works | Freeze-before-implementation; intentionally tiny MVP (D-008, [MVP](MVP.md)) |
| R8 | **Building features before understanding customers** | Features with no benchmark/customer justification | The one filter: *"does this improve determination?"*; human-validation milestone (M6) |

## Additional risks surfaced during architecture

| # | Risk | Watch for | Action / Mitigation |
|---|---|---|---|
| R9 | **Copyrighted standards text** (ISO etc. cannot be redistributed) | Any design that stores/ships standard full text | Reference by clause/control identifier + own control mapping; legal review (owner decision) |
| R10 | **Ground-truth scarcity** (expert-labeled companies are expensive) | Benchmark stalls for lack of labeled cases | Start with ONE expert case (MVP); grow corpus deliberately; treat labeling as a core investment |
| R11 | **LLM prior-knowledge contamination** (recall mistaken for reasoning) | Suspiciously good results on famous regulations | Obfuscated/synthetic profiles, cross-jurisdiction cases in the benchmark (RQ6) |
| R12 | **Wrong company facts** (bad extraction → mis-triggered requirements) | Requirements traced to a false CompanyFact ("stores PII" when it doesn't) | Fact provenance + confidence; MVP may accept structured facts rather than deep parsing |
| R13 | **Provider/data-residency failure** | A path that forces private code to a vendor cloud | On-prem/local reasoning as first-class; benchmark across providers ([SECURITY](SECURITY.md), M4) |
| R14 | **Obligation over-confidence** (model asserts Mandatory/Unnecessary it can't justify) | Mandatory↔Unnecessary confusions in benchmark | Derive obligation from knowledge, not model guess (D-005); track the confusion rate as the top metric |

## The top structural risk: Knowledge Acquisition & currency

> **The hardest long-term problem is not the LLM or the reasoning — it is keeping knowledge correct and
> current.** When DPDP is amended, SOC 2 revises, ISO publishes a new edition, OWASP/NIST change — *who
> updates all of it, and how is currency proven?* Left unmanaged, the maintenance of authoritative
> knowledge quietly *becomes the product* (a lower-margin regulation-database business — see R1).

This risk (the union of R1, R3, R4, R5, R9, R14) deserves its own **research track**, not an
implementation sprint. [KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md) carries a staged research
roadmap for it. The governing guardrails: versioned + freshness-flagged knowledge; the Traceability
Law; and **knowledge scales only as fast as reasoning is proven to use it** ([ROADMAP](ROADMAP.md) M2).
Currency is a first-class, ongoing obligation — treat "our knowledge is stale" as a red gate.

## Meta-risk

> **The project drifts from a reasoner into a document generator.** This is the gravitational failure
> mode. Every risk above is partly a symptom of it. The one filter and the reasoning-first benchmark
> are the immune system; if metrics ever start rewarding output volume over correct determination,
> stop and re-align ([PRODUCT_PHILOSOPHY](PRODUCT_PHILOSOPHY.md)).

## How risks gate progress

A milestone does not pass its [ROADMAP](ROADMAP.md) gate while a **red** watch-item is active for that
milestone. Risks are reviewed at each gate, not just at the start.
