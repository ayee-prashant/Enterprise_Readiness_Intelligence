# Benchmark Case `company_001` — AcmeCRM

> **The heart of M1.** This is ERI's equivalent of a `decision_cases/` entry: a fixed input plus a
> **curated reference ground truth**, so every future engine version can be *replayed* and scored
> ([BENCHMARK](../../../docs/BENCHMARK.md)). Build the case, then build the engine to match it.

## The case at a glance
- **Standard/jurisdiction:** DPDP (India) — the single M1 knowledge pack.
- **Persona:** Indian B2B SaaS startup, 5–50 employees, approaching its first enterprise customer.
- **Company:** synthetic (`AcmeCRM`) — no NDA, no changing facts, publishable, obfuscation-friendly
  (controls LLM-recall contamination, RQ6 / [RISKS](../../../docs/RISKS.md) R11).

## Files
| File | Role |
|---|---|
| [company_facts.yaml](company_facts.yaml) | The **input** ([contract](../../../contracts/company_facts.md)). The only thing the engine sees. |
| [expected_requirements.md](expected_requirements.md) | Ground-truth requirement list: obligation level + trigger, incl. **Unnecessary** items. |
| [expected_gaps.md](expected_gaps.md) | Present / partial / missing vs the company's `existing_artifacts`. |
| [expected_priority.md](expected_priority.md) | Expert ordering + rationale. |
| [expert_reasoning.md](expert_reasoning.md) | The narrative *why* — how the facts produce the obligations. |

## How it is scored
The engine's [Decision Object](../../../contracts/decision_object.md) is compared to the `expected_*`
files on the [BENCHMARK](../../../docs/BENCHMARK.md) metrics (requirement precision/recall, false &
missing rates, gap quality, priority quality, explanation quality). **Obligation-weighted:** a
Mandatory↔Unnecessary confusion is the worst error class.

## Provenance & status of the ground truth
- **Curated reference**, derived from the **public DPDP Act, 2023** text and official guidance, plus
  structured in-house reasoning ([OPEN_QUESTIONS](../../../docs/OPEN_QUESTIONS.md) Q4 resolved →
  curated reference; independent expert review is a later milestone, A11 in [ASSUMPTIONS](../../../ASSUMPTIONS.md)).
- ⚠️ **Not legal advice.** Section citations (e.g. `s.8(5)`) are curated pointers into DPDP 2023 and
  **must be verified by a compliance expert** before any real-world use. Verifying them is itself an
  M1 task (it exercises the freshness/trust discipline, A2).
- **Frozen once agreed.** Do not edit ground truth to make the engine "pass." If the engine surfaces a
  genuinely correct item the ground truth missed, fix the ground truth deliberately and record why.
