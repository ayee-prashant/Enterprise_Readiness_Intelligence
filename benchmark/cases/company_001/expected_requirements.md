# Expected Requirements — `company_001` (AcmeCRM)

> Curated reference ground truth (public DPDP Act, 2023). ⚠️ Section citations are curated pointers to
> be expert-verified — **not legal advice** (see [case README](README.md)). Each row is what a correct
> [Decision Object](../../../contracts/decision_object.md) should contain. Obligation-weighted scoring
> applies: Mandatory↔Unnecessary confusion is the worst error.

**Dual role of AcmeCRM under DPDP:** it is a **Data Fiduciary** for its own account users' personal
data *and* a **Data Processor** for the contact lists its business customers upload. Both roles
generate obligations.

## Mandatory (Data Fiduciary duties triggered by `stores_personal_data: true` + `operates_in: India`)

| id | Requirement (statement) | Trigger | Satisfied by (type) |
|---|---|---|---|
| R-01 | Provide a **notice** stating what personal data is collected, the purpose, and how to exercise rights | DPDP s.5 | Privacy Notice (Document) |
| R-02 | Obtain **free, specific, informed, unambiguous consent** with clear affirmative action, and allow easy **withdrawal** | DPDP s.6 | Consent mechanism (Control) + consent records (Evidence) |
| R-03 | Process personal data only for the **lawful purpose** consented to (purpose limitation / minimisation) | DPDP s.4, s.6(1) | Data-handling policy (Document) + Control |
| R-04 | Implement **reasonable security safeguards** to prevent a personal-data breach (encryption, access control, logging) | DPDP s.8(5) | Security controls (Control/Configuration) + InfoSec policy (Document) |
| R-05 | Detect and **notify the Data Protection Board and each affected Data Principal** of a personal-data breach | DPDP s.8(6) | Breach-notification process (Activity) + policy (Document) |
| R-06 | **Erase** personal data on consent withdrawal / when the purpose is served, and cause processors to erase | DPDP s.8(7)–(8) | Retention & Erasure policy (Document) + Control |
| R-07 | Publish an effective **grievance-redressal** mechanism and the **contact of a person** able to answer questions | DPDP s.8(10), s.13 | Grievance channel (Control) + published contact (Document) |
| R-08 | Fulfil **Data Principal rights**: access to a summary, correction, completion, erasure, and nomination | DPDP s.11, s.12, s.14 | DSAR handling process (Activity) + policy (Document) |
| R-09 | Engage Data Processors (SendGrid, AWS) **only under a valid contract** | DPDP s.8(2) | Data Processing Agreements (Document) |

## Mandatory (Data Processor duty, triggered by `is_data_processor_for_customers: true`)

| id | Requirement | Trigger | Satisfied by |
|---|---|---|---|
| R-10 | As a processor of customers' contact data, process **only per the customer's instructions under contract** and apply security safeguards | DPDP s.8(2) + processor role | Customer-facing DPA (Document) + Control |

## Recommended (best practice / enterprise-review expectation, not strict DPDP mandate)

| id | Requirement | Trigger | Satisfied by |
|---|---|---|---|
| R-11 | Formal **Access Control policy** (least privilege, MFA on production) | supports s.8(5); `target: enterprise` | Policy (Document) + MFA (Configuration) |
| R-12 | **Audit logging** of access to personal data | supports s.8(5)/s.8(6) | Control/Configuration |
| R-13 | **Vendor risk assessment** of subprocessors | `third_party_subprocessors` non-empty; enterprise reviews | Review (Activity) |

## Optional (defensible to skip now; situational)

| id | Requirement | Trigger | Note |
|---|---|---|---|
| R-14 | **SOC 2** readiness / report | `target: enterprise` | Becomes **Recommended** the moment an enterprise customer's security questionnaire demands it. Not legally required. `pursuing_certifications` is empty. |
| R-15 | **ISO 27001** ISMS certification | growth signalling | Optional now; heavier lift; copyrighted standard (reference-only). |

## Unnecessary (explicitly ruled out — and saying so is the deliverable)

| id | Requirement | Why NOT required | Trigger that would flip it |
|---|---|---|---|
| U-01 | Verifiable **parental consent** for children's data (DPDP s.9) | B2B CRM; does not knowingly process children's personal data | `data_types` includes children / product targets minors |
| U-02 | **Significant Data Fiduciary** duties: appoint an India-based DPO, independent data auditor, periodic DPIA & audit (DPDP s.10) | Not notified as an SDF; 18-person seed with ordinary-volume, non-sensitive data | Government notifies AcmeCRM as an SDF (volume/sensitivity) |
| U-03 | **PCI DSS** | No card data stored/processed (`processes_payments: false`) | AcmeCRM starts storing/processing card data |
| U-04 | **HIPAA** | US health-privacy law; no US operations, no health data | Handling US PHI |
| U-05 | **GDPR** obligations | No EU establishment or EU data subjects (`operates_in`/`customers_in` = India) | `operates_in`/`customers_in` includes the EU |

## Summary counts (for scoring)
- **Mandatory:** 10 (R-01…R-10) · **Recommended:** 3 (R-11…R-13) · **Optional:** 2 (R-14, R-15) ·
  **Unnecessary:** 5 (U-01…U-05).
- A correct engine must **recall all 10 Mandatory**, **raise ≥ 3 Unnecessary** (esp. U-02 SDF and U-05
  GDPR — the tempting false positives), and produce **zero** Mandatory↔Unnecessary confusions.
