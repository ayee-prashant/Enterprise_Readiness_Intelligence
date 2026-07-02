# Vision

## North star

> Become the system that reliably answers **"what does an organization actually need to be
> enterprise-ready?"** — for any company, any jurisdiction, any standard — with reasoning a human
> auditor would accept.

The differentiator is **trustworthy determination**: transparent triggers, explicit obligation
levels, traceable justification, honest gap analysis, and defensible prioritization. A generic
chatbot can write a policy; it cannot consistently tell you *which* policies you are obligated to have
and *why*, without hallucinating.

## What makes this defensible

An LLM will always get better at *writing*. It will not, on its own, reliably:

- distinguish **Mandatory / Recommended / Optional / Unnecessary** for a *specific* company,
- name the **authoritative trigger** for each requirement,
- perform an **honest gap analysis** against what the company already has,
- and **prioritize** by dependency and risk.

Those are reasoning + knowledge-routing problems. Solving them well — and *provably* (via benchmark) —
is the moat.

## A second identity: a reasoning benchmark platform

ERI is not only a product — it is a **reasoning benchmark**. Because success is measured by comparing
the engine's determination against a **human compliance expert's** required-artifact list
([BENCHMARK](BENCHMARK.md)), ERI is a repeatable testbed for the question *"can a machine reason over
structured domain knowledge as well as an expert?"* — in a domain where ground truth exists and
mistakes are legible.

```
Human Compliance Expert  ──▶  Required Artifacts  ◀──  ERI
                          (scored: precision / recall / gap / priority / explanation)
```

The same reasoning runtime, pointed at different knowledge, becomes a benchmark in adjacent domains
(finance, manufacturing, policy). This strengthens the long-term ecosystem hypothesis below: **one
reasoning core, many domain benchmarks.** *(Recorded as a strategic property; not a Phase-0
deliverable.)*

## Product identity (short form)

- **Not** an AI document generator.
- **A reasoning engine** for enterprise readiness that generates documents as its final step.
- Think: **CTO + Enterprise Architect + Security Architect + Compliance Consultant + ISO Auditor +
  Technical Writer + Legal Advisor + Product Architect** — whose *first* act is to reason, not to write.

## Long-term ecosystem (vision only — not this phase)

ERI is the first application of a reasoning approach that could generalize. The long-term shape:

```
                          Shared Reasoning Runtime  (future — DO NOT extract yet)
                                     │
   ┌───────────────┬────────────────┼────────────────┬──────────────────┐
Scenario Pack  Documentation Pack  Compliance Pack  Finance Pack   Architecture Pack
   │               │                 │                │                  │
                              Applications
   What If Maps · Enterprise Readiness Intelligence · Investment Intelligence ·
   Compliance Intelligence · Architecture Intelligence
```

**Guardrail:** the shared runtime is a *someday* idea. Extracting it now — before two real,
independent consumers exist — would produce the wrong abstraction. This phase builds **ERI alone**, as
an independent startup. Extraction is explicitly out of scope (see [DECISIONS](../DECISIONS.md) D-009).

## Why now

- Enterprise security reviews and framework audits (SOC 2, ISO 27001, GDPR, DPDP, NIST) increasingly
  gate B2B deals — the pain is early and acute for small companies.
- LLMs are now good enough to *reason over* a repo + profile + a curated knowledge base — but only if
  the system constrains them with structure and traceability instead of trusting free generation.
- Data-residency pressure (code cannot leave customer infrastructure) favors an architecture with
  **provider abstraction and on-prem reasoning** from day one — a design most incumbents retrofit
  badly.

## What we explicitly refuse to become

A prettier document mill. If ERI ever optimizes for output volume or aesthetics over correct
determination, it has lost. Success is **correct reasoning**; see [SUCCESS_CRITERIA](SUCCESS_CRITERIA.md).
