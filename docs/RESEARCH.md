# Research

> ERI is a research-driven project. Each research question is stated with a **hypothesis**, a **test**,
> and the **evidence** that would confirm or refute it. Nothing is "true" until measured. No question is
> answered by building a feature — only by an experiment that changes one variable
> ([PRODUCT_PHILOSOPHY](PRODUCT_PHILOSOPHY.md)).

## RQ1 — Can repository + company profile determine required documentation?
- **Hypothesis:** Structured facts extracted from a repo + profile, matched against curated
  applicability rules, are sufficient to determine the required-artifact set for a company — better
  than a human working from the same inputs unaided.
- **Test:** On benchmark companies with an expert-labeled required-artifact list, compare ERI's
  Requirement set to the expert's (precision/recall). See [BENCHMARK](BENCHMARK.md).
- **Confirms if:** recall of Mandatory requirements is high with a low false-requirement rate.
- **Refutes if:** determination needs information not present in repo+profile (→ the input model is
  wrong, revisit before building).

## RQ2 — Can AI distinguish Mandatory / Recommended / Optional / Unnecessary?
- **Hypothesis:** Obligation level can be **derived** from the authoritative source + applicability
  rule (with the model only disambiguating), not guessed.
- **Test:** Compare ERI's obligation labels to expert labels per requirement; measure agreement, and
  specifically the rate of Mandatory↔Unnecessary confusions (the most damaging errors).
- **Confirms if:** obligation-level agreement is high and Mandatory↔Unnecessary confusion is near zero.
- **Refutes if:** the model must free-guess obligation (→ dangerous; redesign toward stronger
  knowledge derivation, revisit [D-005](../DECISIONS.md)).

## RQ3 — Can every recommendation explain WHY it exists?
- **Hypothesis:** The Traceability Law is satisfiable in practice: every emitted Requirement can name
  `Requirement → Control → Standard/Regulation → Source`.
- **Test:** Measure the fraction of emitted Requirements with a complete, valid trace; audit a sample
  by hand for trace correctness (not just presence).
- **Confirms if:** 100% of emitted requirements carry a *correct* trace (by construction, untraceable
  ones are suppressed).
- **Refutes if:** producing traces forces the model to fabricate citations (→ the knowledge layer is
  too thin; slow down acquisition-vs-reasoning balance).

## RQ4 — Can unnecessary documentation be avoided?
- **Hypothesis:** Explicitly modeling **Unnecessary** (applicability = false) prevents over-generation.
- **Test:** On companies where experts marked certain common documents *not needed*, measure ERI's
  false-requirement rate and whether it *actively* flags Unnecessary items.
- **Confirms if:** false-requirement rate is low and Unnecessary items are correctly identified.
- **Refutes if:** ERI defaults to "recommend everything" (→ it's drifting toward a document mill).

## RQ5 — Can enterprise readiness be measured objectively?
- **Hypothesis:** A readiness score derived from (satisfied Mandatory requirements / all applicable
  Mandatory requirements, weighted by priority) is meaningful and reproducible — not a vanity number.
- **Test:** Correlate ERI's readiness score with expert readiness judgments across benchmark companies;
  check reproducibility (same inputs → same score) and monotonicity (closing a gap never lowers it).
- **Confirms if:** score correlates with expert judgment and is reproducible + monotonic.
- **Refutes if:** the score is arbitrary or non-reproducible (→ redefine or drop the score).

## RQ6 — What benchmark measures reasoning quality (not generation)?
- **Hypothesis:** Reasoning quality can be scored on the **Decision Object** alone (requirements, gaps,
  priority, traces) without inspecting any generated document.
- **Test:** Build the expert-labeled benchmark; score the Decision Object; confirm scores are stable
  and discriminating (a deliberately bad reasoner scores worse). See [BENCHMARK](BENCHMARK.md).
- **Confirms if:** the benchmark separates good from bad reasoning independent of prose quality.
- **Refutes if:** scores are dominated by wording (→ the benchmark is measuring the wrong thing).

## RQ7 — Can the engine remain explainable while scaling knowledge?
- **Hypothesis:** Because knowledge is separate and every requirement is traceable, adding standards/
  jurisdictions increases coverage **without** reducing explainability.
- **Test:** Measure trace completeness and human-audit agreement as the knowledge base grows from 1
  standard/jurisdiction to several; watch for explanation degradation.
- **Confirms if:** trace completeness and audit agreement hold as knowledge scales.
- **Refutes if:** explanations degrade with scale (→ the separation is leaking; treat as a defect).

## Meta-rules for this research program

1. **One variable per experiment.** Never change the knowledge pack and the reasoning approach at once.
2. **Freeze a baseline.** The first working configuration is the baseline every change is measured
   against.
3. **Pre-register success.** Define the pass/fail number *before* running.
4. **Evidence over opinion.** Store the *why*, not just the score.
5. **Domain independence.** Prefer questions/metrics that hold across standards and jurisdictions.

## Open research risks

- **Ground truth is expensive:** expert-labeled companies are the scarce resource (see
  [BENCHMARK](BENCHMARK.md), [OPEN_QUESTIONS](OPEN_QUESTIONS.md)).
- **LLM prior knowledge contamination:** the model may "know" GDPR from training and appear to reason
  when it is recalling. Benchmark design must control for this (e.g. novel/obfuscated company profiles).
- **Jurisdictional correctness** is a correctness problem, not a UX problem (the Indian-law-vs-US
  failure mode). RQ1/RQ7 must include cross-jurisdiction cases.
