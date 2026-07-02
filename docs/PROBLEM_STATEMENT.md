# Problem Statement

## The gap

Software companies reliably build the *technical* half of their business:

- source code, architecture, infrastructure, deployment, CI/CD, APIs, databases, cloud.

They reliably **do not** know the *organizational/compliance* half:

- which **policies** they require,
- which **documents** they require,
- which **licenses** apply,
- which **standards** apply,
- which **certifications** are relevant,
- which **audit evidence** is required,
- **what is missing**,
- **what should be created first**.

## Why this is painful

The knowledge needed to answer those questions is scattered across regulations, standards bodies,
auditor expectations, legal counsel, and hard-won tribal experience. A founder or engineer trying to
become "enterprise-ready" (to close a large customer, pass a vendor-security review, or pursue SOC 2 /
ISO 27001 / GDPR / DPDP) typically:

1. Googles fragments and finds contradictory, jurisdiction-mismatched advice.
2. Buys templates they cannot evaluate for applicability.
3. Hires a consultant late and expensively.
4. Generates documents that may or may not correspond to anything actually required.
5. Discovers gaps during the audit or the customer's security questionnaire — the worst time.

**The wasted effort is enormous, and most of it is spent on *determination*, not writing.**

## Why current AI products don't solve it

Today's AI tooling in this space is overwhelmingly **generative**: "describe your company, get a
Privacy Policy / DPA / security policy." This inverts the real problem:

```
What most tools do:            What is actually needed:
  "Generate document X"          "Do you even need X? Why? What triggers it?
                                   What else is required? What's missing? What first?"
```

Generation without determination produces **documents nobody validated the need for** — which is
worse than nothing in an audit, because it creates false confidence and unmaintained artifacts.

## The problem we are solving

> Given a **repository** + a **company profile** + **business context**, determine
> **"what does this company actually need to become enterprise-ready?"** — with an explanation and a
> traceable justification for every item — **before** generating anything.

## Who has this problem (initial hypotheses — to be validated)

- **Seed/Series-A B2B SaaS** approaching their first enterprise customer or vendor-security review.
- **Engineering leaders** told to "get us SOC 2 / ISO 27001" with no compliance staff.
- **Companies entering a new jurisdiction** (e.g. an Indian company selling into the EU, or vice
  versa) who must map a *different* legal surface.

*(These are hypotheses. Validating who feels this pain most acutely is itself an open question — see
[OPEN_QUESTIONS](OPEN_QUESTIONS.md) and [ROADMAP](ROADMAP.md).)*

## What "solved" looks like

A company points ERI at its repo and profile and receives, **in this order**:

1. The **applicable** regulations, standards, and certifications — *and why each applies to them*.
2. The **required** policies, documents, and evidence those trigger.
3. A **gap analysis**: what already exists vs what is missing.
4. A **prioritized, dependency-aware plan** of what to create first.
5. An **Enterprise Readiness Score** with a defensible explanation.
6. *Only then*, generation of the missing artifacts.

## Explicit scope boundary

This problem is about **determination and reasoning**. Document generation is included only as the
*last* step and only to prove the reasoning was actionable. See [PRODUCT_PHILOSOPHY](PRODUCT_PHILOSOPHY.md)
for the non-goals, and [MVP](MVP.md) for the smallest first slice.
