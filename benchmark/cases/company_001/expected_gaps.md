# Expected Gaps — `company_001` (AcmeCRM)

> Gap = required − existing, computed over stable requirement ids
> ([contract](../../../contracts/decision_object.md)). The company's `existing_artifacts` are only
> `README` and `Architecture.md` (no controls, no evidence), so almost everything is **missing**. That
> is realistic for a pre-enterprise startup and is the point of the case.

## Gap status vs company state

| id | Requirement (short) | Status | Evidence of existing |
|---|---|---|---|
| R-01 | Privacy notice | missing | — |
| R-02 | Consent + withdrawal | missing | — |
| R-03 | Purpose limitation policy | missing | — |
| R-04 | Reasonable security safeguards | **partial** | Architecture.md implies AWS + auth, but no documented/enforced controls or evidence |
| R-05 | Breach notification process | missing | — |
| R-06 | Retention & erasure | missing | — |
| R-07 | Grievance mechanism + contact | missing | — |
| R-08 | Data Principal rights / DSAR | missing | — |
| R-09 | DPAs with subprocessors | missing | — |
| R-10 | Customer-facing DPA (processor) | missing | — |
| R-11 | Access control policy + MFA | missing | — |
| R-12 | Audit logging | unknown | Not evidenced either way in `existing_artifacts` |
| R-13 | Vendor risk assessment | missing | — |

*(Optional R-14/R-15 and Unnecessary U-01…U-05 are not gaps — you do not have a "gap" for something you
are not required to have. Listing an Unnecessary item as a missing gap would be an over-generation
error.)*

## What the Gap Analyzer is being tested on
- Correctly reading `existing_artifacts` = {README, Architecture.md} as satisfying **no** DPDP
  requirement outright.
- The single **partial** (R-04): the architecture hints at security but there is no documented control
  or evidence — the engine should not score this as fully present.
- The single **unknown** (R-12): absence in the facts is *unknown*, not *present* and not *missing-for-
  certain* ([company_facts contract](../../../contracts/company_facts.md), invariant 2).
- **Not** inventing gaps for Optional/Unnecessary items.

## Illustrative readiness (spectrum, not binary)
With 10 Mandatory requirements essentially unmet (1 partial), AcmeCRM's DPDP readiness is **low — on the
order of ~8–12%**. The exact number depends on the (still-open) scoring weights (Q13); what matters for
this case is that it is *low, reproducible, and monotonic* — closing R-04 or R-01 must raise it, never
lower it.
