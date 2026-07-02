# Decision Log

Every architectural decision is recorded here with: **Problem · Alternatives · Decision · Reason ·
Evidence · Date**. Decisions are append-only; a superseded decision is marked, not deleted.

Status legend: 🟢 accepted · 🟡 proposed (needs owner sign-off) · 🔵 reserved (design only) · ⛔ superseded.

---

## D-001 — Reasoning is the product; generation is downstream 🟢
- **Problem:** Enterprise-readiness tools overwhelmingly *generate* documents. Buyers get artifacts
  but still don't know what they actually need or why.
- **Alternatives:** (a) Build an AI document generator; (b) build a RAG Q&A assistant over compliance
  text; (c) build a reasoning engine that first determines *what is required* and only then generates.
- **Decision:** (c). The first output is always **reasoning** (applicable requirements + gaps +
  priority + why), never "Generate Privacy Policy."
- **Reason:** The unmet need is *determination*, not prose. Generation is easily commoditized by any
  LLM; correct, explainable determination is not.
- **Evidence:** Non-goals in the brief; the observation that current products "mostly generate
  documents" and "very few determine WHAT should exist first."
- **Date:** 2026-07-02

## D-002 — Knowledge, Reasoning, and Generation are independent, replaceable layers 🟢
- **Problem:** Coupling regulation knowledge into the reasoning engine makes it un-auditable,
  un-updatable, and country-locked.
- **Alternatives:** (a) Hardcode regulations/controls into engine logic/prompts; (b) keep knowledge in
  an external, versioned, provider-abstracted layer the engine queries.
- **Decision:** (b). The reasoning engine **never hardcodes regulations**. Knowledge is a separate
  layer with its own reliability contract; generation is a separate layer that only renders decisions.
- **Reason:** Regulations change, differ by country, and go obsolete. Auditors must be able to see
  *which authoritative source* triggered each requirement. Layer independence enables updates without
  touching reasoning.
- **Evidence:** Brief: "Knowledge must remain independent from reasoning"; "The reasoning engine must
  never hardcode regulations." See [KNOWLEDGE_ACQUISITION](docs/KNOWLEDGE_ACQUISITION.md).
- **Date:** 2026-07-02

## D-003 — The **Requirement** is the canonical primitive 🟢
- **Problem:** Documents, controls, laws, and evidence are different things; conflating them makes
  traceability and gap analysis mushy.
- **Alternatives:** (a) Treat "documents to generate" as the primitive; (b) treat the **Requirement**
  (an obligation with a trigger, obligation-level, and provenance) as the primitive that every layer
  references by stable ID.
- **Decision:** (b). Everything (gaps, priority, generated docs, evidence, readiness score) is
  expressed as references to Requirements. See [DOMAIN_MODEL](docs/DOMAIN_MODEL.md).
- **Reason:** A stable Requirement identity makes traceability structural (by reference), makes gap
  analysis a set operation (required − existing), and lets generation stay "dumb."
- **Evidence:** Direct analog of a proven pattern: making the *reasoning unit* the primitive
  (not the English output) is what enabled traceability elsewhere.
- **Date:** 2026-07-02

## D-004 — Traceability Law: no Requirement without a traceable authoritative trigger 🟢
- **Problem:** Hallucinated compliance requirements are the fastest way to destroy trust with
  enterprise/legal buyers.
- **Alternatives:** (a) Allow the model to assert requirements it "believes" apply; (b) forbid any
  requirement that cannot trace `requirement → control → standard/regulation → authoritative source`.
- **Decision:** (b). An untraceable requirement is **invalid** — it is not shown. Stronger than a
  disclaimer.
- **Reason:** Compliance credibility is existential. A requirement that cannot name its trigger is a
  liability, not a feature.
- **Evidence:** Risk register: "Hallucinated compliance requirements." See [DOMAIN_MODEL](docs/DOMAIN_MODEL.md)
  and [RISKS](docs/RISKS.md).
- **Date:** 2026-07-02

## D-005 — Obligation level is derived from knowledge, not guessed by the model 🟡
- **Problem:** Mandatory vs Recommended vs Optional vs Unnecessary is the highest-stakes distinction
  ERI makes; an LLM guess here is dangerous.
- **Alternatives:** (a) Let the LLM classify obligation level; (b) derive obligation level from the
  authoritative source's own language/mapping wherever possible, using the model only for genuinely
  ambiguous applicability.
- **Decision:** (b) as the target. Obligation is a property carried by the knowledge source and the
  applicability rule, not a free model judgment.
- **Reason:** Mirrors a proven lesson: derive facts the system can know structurally rather than
  asking a model to re-derive them; reserve the model for real ambiguity.
- **Evidence:** RQ2, RQ3; the "hallucinated requirements" and "documents nobody needs" risks.
- **Status note:** 🟡 proposed — depends on how authoritative sources are licensed/structured
  ([OPEN_QUESTIONS](docs/OPEN_QUESTIONS.md)).
- **Date:** 2026-07-02

## D-006 — Provider abstraction is mandatory from day one (design) 🟢
- **Problem:** Enterprises may never allow source code to leave their infrastructure.
- **Alternatives:** (a) Single hosted LLM; (b) provider abstraction supporting hosted + on-prem/local.
- **Decision:** (b). Reasoning must be runnable via OpenRouter, OpenAI, Azure OpenAI, Anthropic,
  Ollama, vLLM, local models, and enterprise on-prem. Customers choose where reasoning happens.
- **Reason:** Data-residency and code-confidentiality are hard gating requirements for the buyer.
- **Evidence:** Security section of the brief. See [SECURITY](docs/SECURITY.md).
- **Date:** 2026-07-02

## D-007 — Benchmark reasoning, not generation 🟢
- **Problem:** "Beautiful documents" is a vanity metric; it does not measure whether the engine
  determined the right requirements.
- **Alternatives:** (a) Judge output documents; (b) benchmark the *determination* against a human
  expert's required-artifact list (precision/recall/false/missing/gap/priority/explanation).
- **Decision:** (b). Success = correct reasoning. Document quality is secondary.
- **Reason:** The product thesis is determination; the benchmark must test the thesis.
- **Evidence:** Benchmark philosophy + success criteria in the brief. See [BENCHMARK](docs/BENCHMARK.md).
- **Date:** 2026-07-02

## D-008 — Freeze before implementation; MVP is intentionally tiny 🟢
- **Problem:** Over-engineering before validation is a named risk.
- **Alternatives:** (a) Start building the full pipeline; (b) freeze architecture, then build the
  smallest end-to-end slice (one repo + profile → requirements → gaps → ONE document → report).
- **Decision:** (b). No implementation until this architecture is approved and frozen; MVP scope is
  capped. See [MVP](docs/MVP.md).
- **Reason:** Learn from the smallest correct slice; avoid building features before understanding
  customer need.
- **Evidence:** Brief's Research Freeze, MVP, and Stop Condition sections.
- **Date:** 2026-07-02

## D-009 — Do NOT extract a shared reasoning runtime yet 🔵
- **Problem:** A shared reasoning runtime across future "packs" is attractive but premature.
- **Alternatives:** (a) Extract/share a runtime now; (b) build ERI standalone; extract later only if
  evidence demands it.
- **Decision:** (b). Treat ERI as an independent startup. The shared runtime is vision, not this phase.
- **Reason:** Extraction before two real consumers exist creates the wrong abstraction.
- **Evidence:** Brief: "DO NOT extract it yet. This phase is architecture only."
- **Date:** 2026-07-02

## D-010 — Dogfood the thesis: maintain a decided readiness register 🟢
- **Problem:** ERI's product decides *which artifacts a company needs and which it does not*, yet the
  repository had no such decision for **itself** — leaving it exposed to the exact failure it sells
  against (producing artifacts nobody validated the need for, or being told it "lacks" policies it
  should not have yet).
- **Alternatives:** (a) Follow a generic "mature repo" checklist; (b) leave documentation ad hoc;
  (c) apply ERI's own obligation-level reasoning (Mandatory/Recommended/Optional/Unnecessary) to ERI's
  own candidate artifacts, each traced to a triggering project fact.
- **Decision:** (c). The living, decided register is
  [ENTERPRISE_READINESS_REGISTER](docs/ENTERPRISE_READINESS_REGISTER.md) (elevated from the original
  `DOCUMENTATION_DECISION.md` by [D-011](DECISIONS.md#d-011)/[D-012](DECISIONS.md#d-012)). An artifact
  is Mandatory for this repo only if a current project fact triggers it; absent a trigger it is
  `Deferred`/`Not now` **with the reason recorded**. Sub-decision: interface contracts and
  `ASSUMPTIONS.md` are **implementation-support** docs — **not written this phase**; they are stood up
  at M1 (contracts as prose→`/contracts/*.md`, never schema-in-code before the freeze, per
  [D-008](DECISIONS.md#d-008)).
- **Reason:** If the thesis cannot survive being applied reflexively, it cannot be sold. The register
  also makes "what NOT to do" a first-class, defensible output — the product's key differentiator.
- **Evidence:** [PRODUCT_PHILOSOPHY](docs/PRODUCT_PHILOSOPHY.md) (the one filter; "Unnecessary is a
  feature"); [DOMAIN_MODEL](docs/DOMAIN_MODEL.md) obligation levels + Traceability Law.
- **Date:** 2026-07-02

## D-011 — Readiness artifacts, not just documents (product reframing) 🟢
- **Problem:** The pipeline read as documentation-centric (`… → Document Planner → Generator`),
  implying the deliverable is documents. But enterprise readiness also requires **actions** (pentest,
  security review, DR exercise), **controls** (MFA, encryption), **configurations** (backups, secret
  rotation), **evidence**, **training**, and **audits** — none of which are documents.
- **Alternatives:** (a) Keep documents as the output primitive; (b) make the output a **Readiness
  Artifact** with a type ∈ {Document, Policy, Control, Configuration, Evidence, Activity, Training,
  Review, Audit}, of which documents are the only *generatable* subset; rename `Document Planner` →
  `Readiness Planner`.
- **Decision:** (b). The product is **Enterprise Readiness Intelligence**: it decides and traces *all*
  required readiness artifacts; the Generator only *writes* the document subset, and non-document
  artifacts are surfaced as **actions with an owner**. This was the reviewer's one required change
  before freeze.
- **Reason:** Documents are ~10% of readiness; scoping the engine to documents would rebuild the
  "document mill" the project refuses to be. The `Requirement` primitive is unchanged — only its
  `satisfied_by` range and the fulfillment plane broaden.
- **Evidence:** Architecture review, 2026-07-03. See [ARCHITECTURE](docs/ARCHITECTURE.md),
  [DOMAIN_MODEL](docs/DOMAIN_MODEL.md), [PRODUCT_PHILOSOPHY](docs/PRODUCT_PHILOSOPHY.md).
- **Date:** 2026-07-03

## D-012 — The Enterprise Readiness Register IS ERI's Decision Object 🟢
- **Problem:** The register created for ERI's own repo is more fundamental than a documentation aid —
  it is structurally identical to the [Decision Object](docs/DOMAIN_MODEL.md#the-decision-object) the
  engine produces for any company (facts → applicable obligations → required artifacts → decision).
- **Alternatives:** (a) Treat it as a one-off internal doc; (b) recognize it as the canonical
  readiness **decision** — the truth from which documents, checklists, roadmap, and audit package are
  all *generated*.
- **Decision:** (b). The register is renamed
  [ENTERPRISE_READINESS_REGISTER](docs/ENTERPRISE_READINESS_REGISTER.md) and treated as the Decision
  Object dogfooded on ERI itself. Generation is downstream of the register, never the reverse.
- **Reason:** This aligns ERI's self-model with its product model (`Knowledge → Reasoning → the
  Register → Generation`) and validates the reasoning-first architecture: for this repo the reasoning
  exists and generation has (correctly) not happened.
- **Evidence:** Architecture review, 2026-07-03; mirrors the Decision-Object/IR pattern in
  [ARCHITECTURE](docs/ARCHITECTURE.md#the-reasoning-ir-decision-object--why-it-matters).
- **Date:** 2026-07-03

## D-013 — Facts-first MVP: Company Facts is the canonical input 🟢
- **Problem:** Starting the MVP from repository parsing front-loads heavy extraction engineering before
  the *reasoning* is proven — the same mistake that stalls reasoning projects.
- **Alternatives:** (a) MVP ingests a real repo/GitHub and extracts facts; (b) MVP reasons from a
  hand-written [Company Facts](docs/COMPANY_FACTS.md) file, with repo/cloud extraction added later as
  an input adapter.
- **Decision:** (b). Company Facts is the canonical engine input. The MVP does **no** repository
  parsing; extraction adapters are layered on only after the facts-first reasoning loop passes the
  benchmark. *Prove the reasoning, then automate the inputs.*
- **Reason:** Removes enormous engineering while isolating the variable that matters (reasoning
  quality). Mirrors the discipline that made the prior engine work.
- **Evidence:** Architecture review, 2026-07-03. See [MVP](docs/MVP.md), [COMPANY_FACTS](docs/COMPANY_FACTS.md),
  [OPEN_QUESTIONS](docs/OPEN_QUESTIONS.md) Q5/Q14.
- **Date:** 2026-07-03

## D-014 — M1 configuration: DPDP · India · Indian SaaS startup · synthetic · curated ground truth 🟢
- **Problem:** M1 needs a single, low-variable configuration to prove the reasoning loop without
  confounding factors.
- **Decision (owner, 2026-07-03):** **Standard/jurisdiction = DPDP (India)** (public text, no ISO
  copyright issue, small scope); **persona = Indian B2B SaaS startup, 5–50 employees** approaching its
  first enterprise customer (determination wedge, Q16); **benchmark company = synthetic** (`AcmeCRM`,
  [company_001](benchmark/cases/company_001/README.md)); **ground truth = curated reference**
  (public DPDP + in-house reasoning), frozen, independent expert review deferred.
- **Reason:** Minimises variables while maximising learning; a synthetic, curated case is repeatable,
  publishable, NDA-free, and controls LLM-recall contamination (RQ6). Resolves Q1–Q4, Q15, Q16.
- **Alternatives rejected:** SOC 2/ISO 27001 first (bigger scope / copyright); real design partner
  first (changing facts, NDA — deferred to a later milestone); hired auditor labels (cost/slow — later).
- **Evidence:** Architecture-review answers, 2026-07-03. See [BENCHMARK](docs/BENCHMARK.md),
  [MVP](docs/MVP.md).
- **Date:** 2026-07-03

## D-015 — M1 contracts are benchmark-shaped drafts, not frozen 🟢
- **Problem:** Freezing the reasoning contracts (`Requirement`, `DecisionObject`, `ReadinessPlan`)
  before a single real reasoning run risks committing to the wrong schema.
- **Decision:** These three contracts are **Draft — subject to first benchmark replay**, kept
  intentionally *minimal*; the schema grows from evidence produced by the [company_001](benchmark/cases/company_001/README.md)
  run, not up front. (`company_facts` and `knowledge_record` are more stable, as the benchmark input
  depends on them.) The benchmark case is built **before** expanding any schema.
- **Reason:** "Let the benchmark shape the architecture, not the reverse" — the discipline that
  strengthened the prior engine. Candidate fields are recorded but excluded until proven needed.
- **Alternatives rejected:** freezing contracts now (premature); deleting them (loses the design work).
- **Evidence:** Architecture-review guidance, 2026-07-03. See [contracts/README](contracts/README.md).
- **Date:** 2026-07-03

---

## Template for new decisions

```
## D-0NN — <short title> 🟡
- **Problem:**
- **Alternatives:**
- **Decision:**
- **Reason:**
- **Evidence:**
- **Date:**
```
