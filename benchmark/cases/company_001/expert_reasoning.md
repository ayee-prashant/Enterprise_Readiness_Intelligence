# Expert Reasoning — `company_001` (AcmeCRM)

> The narrative *why*. This is the human-readable chain a reviewer uses to judge **Explanation Quality**
> and to argue with the engine. Every claim here should be reconstructable from
> [company_facts.yaml](company_facts.yaml) + the DPDP knowledge pack. ⚠️ Curated reference, not legal
> advice — section numbers pending expert verification.

## Step 1 — What is true about this company (facts → signals)
AcmeCRM is an Indian B2B SaaS CRM, 18 people, in production on AWS Mumbai. Two facts dominate:
- **It stores personal data** (`stores_personal_data: true`) of its own account users → it is a
  **Data Fiduciary** under DPDP.
- **It stores its customers' contact lists** (`is_data_processor_for_customers: true`) → it is *also* a
  **Data Processor**. Both roles carry duties; missing either half is an incomplete determination.

Supporting signals: `operates_in: India` selects **DPDP** as the governing law (and *deselects* GDPR);
`in_production: true` + `public_internet_facing: true` make breach risk live; `third_party_subprocessors`
is non-empty (SendGrid, AWS) → processor-contract duties are *already* engaged; `processes_payments:
false` removes PCI; `pursuing_certifications: []` means no framework is self-imposed yet.

## Step 2 — Which law applies, and which explicitly do not
- **Applies:** DPDP Act, 2023 (India), because processing occurs in India and concerns Indian data
  principals.
- **Does NOT apply (and this is a deliverable, not silence):**
  - **GDPR** — no EU establishment or EU data subjects (U-05). This is the classic tempting false
    positive; the engine must *reason it out*, not pattern-match "privacy → GDPR".
  - **PCI DSS** — no card data (U-03). **HIPAA** — US health law, irrelevant here (U-04).

## Step 3 — Which DPDP duties the facts trigger (the Mandatory core)
Collecting personal data with consent triggers the **notice/consent/purpose** chain (R-01, R-02, R-03).
Holding personal data in production triggers **security safeguards** (R-04, s.8(5)) and, on failure,
**breach notification** to the Board and data principals (R-05, s.8(6)). Holding it over time triggers
**retention/erasure** (R-06). Being answerable to data principals triggers **grievance redressal**
(R-07) and **rights fulfilment / DSAR** (R-08). Using subprocessors triggers **DPAs** (R-09); being a
processor for customers triggers a **customer-facing DPA** (R-10).

## Step 4 — Why some things are Recommended/Optional, not Mandatory
Access-control policy, MFA, and audit logging (R-11, R-12) are how you *achieve* "reasonable security
safeguards" — best practice and enterprise-review expectations, but DPDP states the *outcome* (s.8(5)),
not these specific controls, so they are **Recommended**, not strictly Mandatory. **SOC 2 / ISO 27001**
(R-14, R-15) are **Optional**: no law requires them and AcmeCRM is not pursuing them — but a single
enterprise customer's security questionnaire can promote SOC 2 to Recommended overnight. Naming this
*conditional* status (rather than either demanding or ignoring it) is the honest answer.

## Step 5 — Why the tempting "big" items are Unnecessary
- **Significant Data Fiduciary duties** (DPO, independent auditor, DPIA — U-02, s.10) apply **only if
  the government notifies you as an SDF**. An 18-person seed startup with ordinary-volume, non-sensitive
  data is not an SDF. Recommending a statutory DPO + independent audit here would be exactly the
  "recommend everything to be safe" failure the product exists to kill.
- **Children's parental consent** (U-01, s.9) needs a trigger — knowingly processing children's data —
  that AcmeCRM's B2B facts do not provide.

## Step 6 — Gaps and readiness
`existing_artifacts` = {README, Architecture.md} satisfies **no** DPDP requirement outright; the
architecture only *hints* at security, so R-04 is **partial** and everything else is **missing** (R-12
is **unknown**, not assumed present). Net **DPDP readiness ≈ low (~8–12%)** — reproducible and
monotonic, not a vanity number.

## Step 7 — What to do first
Lead with **security safeguards (R-04)** and the **notice/consent** foundation (R-01, R-02): legally
required, and the first things an enterprise buyer inspects. Close the **already-live** subprocessor
exposure (R-09) and the **deal-blocking** customer DPA (R-10) next. See
[expected_priority.md](expected_priority.md).

## What a good engine output looks like on this case
Arguable, traceable, honest: it recalls all 10 Mandatory duties with correct DPDP triggers, **declines
GDPR and SDF duties with reasons**, marks SOC 2 as conditionally-Optional, reports a low readiness
score it can explain, and generates *one* document (the Privacy Notice, R-01) as proof the reasoning
was actionable — surfacing the rest as owner-assigned actions.
