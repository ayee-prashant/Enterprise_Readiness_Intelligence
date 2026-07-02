# Security (design only)

> Design constraints, not implementation. Security here is an **architectural requirement**, because
> the buyer's hardest gate is *"does our source code / private data leave our infrastructure?"*

## The governing constraint

> **Enterprise companies may never allow source code to leave their infrastructure.**

Therefore ERI's architecture must let the **customer choose where reasoning happens**, including
entirely on-premises / air-gapped. Any design that *requires* shipping code or private facts to a
vendor cloud is disqualified.

## Provider abstraction (mandatory from day one — design)

Reasoning and generation call language models **through an abstraction** ([D-006](../DECISIONS.md))
that must support:

- **OpenRouter**
- **OpenAI**
- **Azure OpenAI**
- **Anthropic**
- **Ollama** (local)
- **vLLM** (self-hosted)
- **Local models**
- **Enterprise on-prem**

The customer selects the provider and the deployment location. The engine's contracts do not change
when the provider changes (the [ARCHITECTURE](ARCHITECTURE.md) replaceability test).

## Data classification maps to the knowledge tiers

| Tier | Sensitivity | Must be able to stay on customer infra? |
|---|---|---|
| **PUBLIC** (regulations, standards, licenses) | low | no (shareable) |
| **PRIVATE** (repo, infra, existing docs) | **high** | **yes — this is the hard requirement** |
| **PERSONAL** (goals, risk appetite, preferences) | high | yes |

The reasoning over PRIVATE/PERSONAL data must be runnable in the customer's environment. PUBLIC
knowledge may be shipped to that environment (or referenced), never the reverse.

## Trust boundaries (design)

```
   Customer environment (may be air-gapped)
   ┌──────────────────────────────────────────────────────────┐
   │  PRIVATE + PERSONAL data · reasoning · generation          │
   │  language model via provider abstraction (local/on-prem)   │
   │  PUBLIC knowledge pack (shipped in or referenced)          │
   └──────────────────────────────────────────────────────────┘
             ▲ code/private facts NEVER required to cross this boundary
```

- Private facts and generated artifacts stay inside the boundary the customer controls.
- Only PUBLIC, non-confidential knowledge crosses inbound.
- Telemetry, if any, must be opt-in and must never contain private facts (design rule; details later).

## Security-relevant design rules

1. **No mandatory egress of PRIVATE/PERSONAL data.** On-prem/local reasoning must be a first-class path.
2. **Provider-agnostic contracts.** Swapping to a local model must not change reasoning behavior/quality
   contracts (benchmarked across providers — [ROADMAP](ROADMAP.md) M4).
3. **Least knowledge.** Reasoning receives only the facts it needs; provenance is retained but scoped.
4. **Traceability ≠ exfiltration.** Traces reference *sources* (public) and *company facts by
   reference*; they do not require shipping raw code out.
5. **Copyright-safe knowledge.** Do not embed/redistribute copyrighted standards text
   ([KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md), [RISKS](RISKS.md)).

## Explicitly out of scope this phase

No authn/authz design, no secrets management, no threat model document, no deployment topology, no
encryption choices. Those belong to the implementation phase. This document fixes the **one
non-negotiable**: customers choose where reasoning happens, and private code need never leave their
infrastructure.
