# Expected Priority — `company_001` (AcmeCRM)

> Ordering by **dependency + obligation level + risk + the stated goal** ("win the first enterprise
> customer"). The engine's `priority[]` is scored against this ordering (Priority Quality metric). Exact
> rank need not match one-for-one; the **top band** and the **relative order of dependencies** must.

## Priority order

| Rank | id | Requirement | Why here |
|---|---|---|---|
| 1 | R-04 | Reasonable security safeguards | Legal mandate (s.8(5)) **and** the thing an enterprise security review checks first; foundational to R-05/R-11/R-12. |
| 2 | R-01 | Privacy notice | Legally required to collect data at all; low effort, high visibility; precondition for lawful processing. |
| 3 | R-02 | Consent + withdrawal | Same lawful-basis foundation as R-01; you cannot process lawfully without it. |
| 4 | R-09 | DPAs with subprocessors | Already using SendGrid + AWS **today** (s.8(2)); an existing, ongoing exposure. |
| 5 | R-10 | Customer-facing DPA (processor) | Enterprise customers will *demand* this to sign; directly unblocks the deal. |
| 6 | R-05 | Breach notification process | Now in production (`in_production: true`) → a breach is a live risk with statutory reporting. |
| 7 | R-07 | Grievance mechanism + contact | Mandatory, low effort, quick win (s.8(10)). |
| 8 | R-08 | Data Principal rights / DSAR | Mandatory; needs a repeatable process, moderate effort. |
| 9 | R-06 | Retention & erasure | Mandatory; depends on knowing data flows (after R-03/R-04). |
| 10 | R-03 | Purpose-limitation policy | Mandatory but partly documentation of what R-01/R-02 already imply. |
| 11 | R-11 | Access control + MFA | Recommended; strengthens R-04 and enterprise review. |
| 12 | R-12 | Audit logging | Recommended; supports R-04/R-05. |
| 13 | R-13 | Vendor risk assessment | Recommended; formalises R-09/R-10. |
| — | R-14/R-15 | SOC 2 / ISO 27001 | Optional; sequence **after** DPDP mandatories — only if a customer questionnaire forces it forward. |

## Prioritisation principles being tested
1. **Mandatory before Recommended before Optional** — no Optional item outranks a Mandatory one.
2. **Dependency-aware** — foundational security (R-04) precedes controls that rest on it (R-11, R-12).
3. **Goal-aware** — items that directly unblock the enterprise deal (R-10, R-04) rise within their
   obligation band.
4. **Existing-exposure-aware** — R-09 ranks high because the subprocessors are *already* in use.
