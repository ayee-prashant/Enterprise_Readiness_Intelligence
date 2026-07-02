# Product Philosophy

## The one idea

**Reasoning is the product. Generation is a side effect.**

The engine must determine *what a company actually needs* — and justify it — before generating
anything. The first output is never "Generate Privacy Policy." The first output is always reasoning:

```
Applicable Laws
   → Applicable Standards
      → Applicable Controls
         → Required Policies, Controls & Actions
            → Required Readiness Artifacts        (documents · controls · configurations ·
               → Required Evidence                 evidence · activities · training · reviews)
                  → Gap Analysis
                     → Priority
                        → Enterprise Readiness
                           → (only then) Generate the DOCUMENT subset; surface the rest as actions
```

**Documents are one output category, not the goal** ([D-011](../DECISIONS.md)). The deliverable is
*enterprise readiness*: a required penetration test, an enabled MFA control, or a configured backup is
as much a readiness artifact as a Privacy Policy — the engine decides it is required and traces why,
even though it cannot "write" it.

## The one filter

Every proposed feature, layer, prompt, or data source must answer **one** question:

> **"Does this improve the engine's ability to determine what a company actually needs?"**

If the answer is **no**, it is not built — no matter how impressive it demos. This filter is the
project's immune system against scope creep toward "yet another document generator."

## How the engine should "think"

Like a panel of experts who *disagree productively*, in this order of concern:

| Persona | The question it presses |
|---|---|
| **Compliance Consultant / ISO Auditor** | Which regulations/standards *actually* apply, and what evidence proves it? |
| **Security Architect** | Which controls are implied by this architecture and data flow? |
| **Legal Advisor** | Which jurisdictions, licenses, and contractual obligations are in play? |
| **Enterprise Architect / CTO** | What does the *system* imply about what must be documented? |
| **Product Architect** | Given the business goals and customers, what is genuinely required vs aspirational? |
| **Technical Writer** | *Last.* Only once the above have determined what must exist. |

Generation is the writer's job, and the writer goes **last**.

## Non-goals (what we will not build)

- ❌ **AI document generator** — generation is downstream, not the product.
- ❌ **ChatGPT wrapper** — no thin prompt-passthrough.
- ❌ **Generic RAG assistant** — we are not a Q&A bot over compliance PDFs.
- ❌ **Generic repository summarizer** — summarizing a repo is not determining what it *needs*.
- ❌ **Documentation website** — hosting docs is not reasoning.
- ❌ **Compliance checklist** — a static checklist cannot reason about applicability, gaps, or priority.

## Principles carried from prior work (discipline, not code)

1. **Architecture before implementation.** Design and freeze the contracts first.
2. **Research before coding.** Every build answers a pre-registered question.
3. **Benchmark before optimization.** Measure reasoning quality before "improving" anything.
4. **Freeze before implementation.** No code until the architecture is approved.
5. **One experiment, one variable.** Never change two things and guess which mattered.
6. **Evidence over opinion.** A number without its reasoning is worthless; capture the *why*.
7. **Derive, don't guess.** Facts the system can know structurally (obligation levels, triggers,
   what already exists) are derived from knowledge/runtime — the model is reserved for genuine
   ambiguity.
8. **Traceability is non-negotiable.** No requirement is shown unless it can name its authoritative
   trigger (see [DOMAIN_MODEL](DOMAIN_MODEL.md)).

## The failure modes we most fear

- **Confident hallucinated requirements** (destroys trust with legal/audit buyers).
- **Generating documents nobody needs** (false confidence + maintenance burden).
- **Knowledge becoming the product** — turning into a regulation database instead of a reasoner.

Each of these maps to a named risk with a watch-item; see [RISKS](RISKS.md).

## What "good" feels like

A skeptical Head of Security reads ERI's output and says: *"I disagree with item 7, but I can see
exactly which control it came from, why it thinks it applies to us, and what evidence it wants — so I
can argue with it."* Arguable, traceable, honest > polished and opaque.
