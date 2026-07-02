# Open Questions

> Unknowns and decisions that need an **owner** answer before (or early in) implementation. Grouped by
> whether they block the architecture freeze, the MVP, or later phases.

## A. Owner decisions needed to unblock the MVP

| # | Question | Why it matters | Decision (2026-07-03, [D-014](../DECISIONS.md)) |
|---|---|---|---|
| Q1 | **Which single standard** for the MVP? | Sets the entire MVP knowledge pack and benchmark | ✅ **DPDP** — public text, no copyright issue, small scope, India-aligned |
| Q2 | **Which single jurisdiction**? | Determines applicable law + benchmark case | ✅ **India** — single jurisdiction; overlapping-jurisdiction reasoning stays Q19 |
| Q3 | **Which benchmark company** (the first ground truth)? | No reasoning benchmark without it | ✅ **Synthetic** — `AcmeCRM` ([company_001](../benchmark/cases/company_001/README.md)); repeatable, publishable, no NDA |
| Q4 | **Who provides expert ground truth**? | The benchmark's validity depends on label quality | ✅ **Curated reference** (public DPDP + in-house reasoning), frozen; independent expert review later (A11) |
| Q5b | MVP input depth | see Q5 above | ✅ facts-first ([D-013](../DECISIONS.md)) |
| Q5 | ~~**MVP input depth:** deep repo parsing vs structured fact input?~~ **RESOLVED → facts-first** ([D-013](../DECISIONS.md)) | Controls MVP scope and R12 (wrong facts) | ✅ Decided: hand-written [COMPANY_FACTS](COMPANY_FACTS.md); repo extraction is a later adapter |

## B. Legal / IP (need a decision, possibly counsel)

| # | Question | Why it matters |
|---|---|---|
| Q6 | How do we **legally source and reference** standards text (esp. copyrighted ISO)? | R9 — cannot redistribute ISO text; shapes the whole knowledge design |
| Q7 | What **license** does this project ship under? | Currently pending ([LICENSE](../LICENSE)); affects openness and contribution |
| Q8 | Do we need **legal review** of any compliance determination before showing it to customers? | Liability of asserting legal obligations |

## C. Architecture questions to resolve during/after freeze

| # | Question | Why it matters |
|---|---|---|
| Q9 | **Requirement identity & dedup** across overlapping standards (ISO vs SOC 2 both want an access policy) — merge, or keep separate with links? | Affects the [DOMAIN_MODEL](DOMAIN_MODEL.md) and gap-analysis math |
| Q10 | How is **obligation level derived** when the authoritative source is not machine-readable? | Determines how much reasoning must lean on the model (D-005, R14) |
| Q11 | How are **conflicts** between admissible sources resolved beyond "flag for review"? | Trust ordering vs human-in-the-loop ([KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md)) |
| Q12 | What exactly makes a knowledge source **authoritative** (the Trust field's rubric)? | Prevents "plausible blog = source" drift |
| Q13 | How is the **readiness score** formally computed (weights, monotonicity guarantee)? | RQ5; must be reproducible + monotonic. Note: readiness is a **spectrum, never binary** ([DOMAIN_MODEL](DOMAIN_MODEL.md)) — decided |
| Q14 | What is the minimum viable **CompanyFact taxonomy** (which facts actually drive requirements)? | Bounds extraction scope; drives applicability rules ([COMPANY_FACTS](COMPANY_FACTS.md)) |
| Q18 | Should the canonical primitive be **Obligation** rather than **Requirement**? An obligation ("protect personal data") produces many requirements (policy, control, retention, encryption, audit logs) — it may be the more fundamental concept. | Affects the [DOMAIN_MODEL](DOMAIN_MODEL.md) root primitive. **Recorded, not changed:** keep `Requirement` for now (D-003); revisit if the one-obligation→many-requirements pattern recurs in the benchmark |
| Q19 | How does the engine reason across **overlapping jurisdictions** (e.g. India + EU + Singapore at once)? | Combining/deduplicating obligations from multiple legal surfaces; distinct from "wrong jurisdiction" (R4). Not MVP (single jurisdiction) — recorded for post-MVP |

## D. Product / GTM questions (later, but worth naming now)

| # | Question | Why it matters |
|---|---|---|
| Q15 | **Who is the first customer persona**? | Validates the [PROBLEM_STATEMENT](PROBLEM_STATEMENT.md) hypotheses | ✅ **Indian B2B SaaS startup, 5–50 employees**, approaching its first enterprise customer, no compliance team ([D-014](../DECISIONS.md)) |
| Q16 | Is the wedge **"tell me what I need"** (determination) or **"get me audit-ready"** (outcome)? | Shapes positioning and MVP framing | ✅ **Determination** — the persona is chosen precisely because "what do I actually need?" is unanswered (the eng-leader-"get SOC 2" outcome wedge is deferred to M2) |
| Q17 | What is the **on-prem story** for the first design partner (do they require it on day one)? | Prioritizes provider-abstraction work ([SECURITY](SECURITY.md), M4) |

## E. Known unknowns (research, not decisions)

- Whether repo + profile is genuinely *sufficient* to determine requirements (RQ1) or whether a short
  structured interview is also needed.
- How much LLM prior-knowledge contaminates apparent reasoning quality (RQ6) and how well obfuscation
  controls it.
- Whether explainability truly holds as knowledge scales (RQ7) or degrades subtly.
- The real cost/time of producing expert-labeled benchmark companies (R10).

## What is NOT open (already decided this phase)

Reasoning-first product identity, the three-plane separation, the Requirement primitive, the
Traceability Law, provider abstraction, benchmark-reasoning-not-generation, freeze-before-implementation,
no-runtime-extraction, **readiness artifacts (not just documents)** ([D-011](../DECISIONS.md)), **the
Enterprise Readiness Register as ERI's Decision Object** ([D-012](../DECISIONS.md)), **facts-first MVP**
([D-013](../DECISIONS.md)), and **readiness-as-a-spectrum (never binary)** — see
[DECISIONS](../DECISIONS.md).
