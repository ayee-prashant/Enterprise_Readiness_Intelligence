# Benchmark (design only)

> **Benchmark reasoning, not document generation.** Beautiful documents are not success; correct
> determination is ([D-007](../DECISIONS.md)). The benchmark scores the **Decision Object** — the
> reasoning result — *without* looking at any generated prose.

## The comparison

```
                 Same inputs (Repository + Company Profile + Business Context)
                                        │
                 ┌──────────────────────┴──────────────────────┐
                 ▼                                              ▼
        Human Expert(s)                                Enterprise Readiness Intelligence
                 │                                              │
        Required-Artifact List                          Decision Object
        (the ground truth)                              (requirements, obligation, gaps, priority, trace)
                 └──────────────────────┬──────────────────────┘
                                        ▼
                                  Scored comparison
```

The **human expert's required-artifact list** (with obligation levels, gaps, priority, and the
regulation/standard each item comes from) is the ground truth. ERI is graded against it.

## Metrics

| Metric | Question | Why it matters |
|---|---|---|
| **Requirement Precision** | Of what ERI required, how much did the expert also require? | Guards against over-generation |
| **Requirement Recall** | Of what the expert required, how much did ERI find? | Guards against missing obligations |
| **False Requirement Rate** | How often did ERI require something not needed? | The trust-killer metric |
| **Missing Requirement Rate** | How often did ERI miss a real obligation? | The audit-failure metric |
| **Gap Detection Quality** | Did ERI correctly identify present/partial/missing vs the company's actual state? | Tests the Gap Analyzer |
| **Priority Quality** | Does ERI's ordering match expert prioritization (dependency + risk)? | Tests actionability |
| **Explanation Quality** | Is each requirement's trace correct and sufficient (human-rated)? | Tests the Traceability Law |
| **Reasoning Quality** | Holistic expert rating of the determination as a whole | Catches issues metrics miss |
| **Enterprise Readiness Accuracy** | Does the readiness score match expert judgment? (RQ5) | Tests the headline number |

**Obligation-aware scoring:** errors are weighted by obligation level. Missing a **Mandatory**
requirement is far worse than missing an Optional one; requiring an **Unnecessary** document is worse
than omitting an Optional one. The single most-tracked error is **Mandatory↔Unnecessary confusion**.

## Design principles

1. **Score the Decision Object, not the documents.** Generation quality is a separate, later concern.
2. **Blind where possible.** Experts label ground truth *before* seeing ERI's output; raters of
   Explanation/Reasoning Quality should not know which items ERI was confident about.
3. **Control for LLM prior knowledge.** Include companies/profiles the model is unlikely to have
   memorized (obfuscated names, synthetic-but-realistic profiles, cross-jurisdiction cases) so we
   measure *reasoning*, not *recall* (RQ6).
4. **Domain independence.** Prefer metrics/cases that generalize across standards (SOC 2, ISO 27001,
   GDPR, DPDP) and jurisdictions, so the benchmark isn't overfit to one framework.
5. **Freeze a baseline.** The first working ERI configuration becomes the frozen baseline; every later
   change is a one-variable experiment measured against it.
6. **Pre-register pass/fail.** Define target numbers before running (see [SUCCESS_CRITERIA](SUCCESS_CRITERIA.md)).

## The benchmark corpus (design)

A small set of **benchmark companies**, each with:
- realistic inputs (repo characteristics + profile + business context),
- an **expert-labeled** required-artifact list with obligation levels, gaps, priority, and source
  triggers.

Diversity axes to cover as the corpus grows: jurisdiction (India/EU/US/...), industry, data
sensitivity (PII / payments / health), customer type (SMB vs enterprise), and target standard.

**MVP benchmark:** *one* company, *one* standard, *one* jurisdiction, expert-labeled — enough to prove
the reasoning loop works end-to-end before scaling the corpus ([MVP](MVP.md)).

## What the benchmark deliberately does NOT measure (yet)

- Prose quality, formatting, or completeness of generated documents.
- Speed/cost (a [RISK](RISKS.md) watch-item: benchmark correctness before optimizing performance).
- End-user satisfaction (that's a later, human-validation milestone in the [ROADMAP](ROADMAP.md)).

## Anti-Goodhart guardrail

Do **not** optimize prompts to push a single metric (e.g. recall) upward — that invites over-generation
(hurting precision/false-requirement) or citation-padding (hurting explanation correctness). Track the
metrics **together**; an improvement must not regress the others. A change that raises recall while
raising the false-requirement rate is a *regression*, not progress.
