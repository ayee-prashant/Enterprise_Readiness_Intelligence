# Contract: Company Facts (the input)

> **Boundary:** the engine's front door → Knowledge Builder / Reasoning.
> The canonical input. The engine reasons over **facts**, never over a repo directly. Narrative and
> rationale live in [docs/COMPANY_FACTS.md](../docs/COMPANY_FACTS.md); this file fixes the **frozen
> shape** for M1.

## Producer / Consumer
- **Produced by (M1):** a human, hand-written (facts-first, [D-013](../DECISIONS.md)). Later: an
  extraction adapter over repo/cloud/profile.
- **Consumed by:** the Knowledge Builder (to select applicable knowledge) and the Requirement Graph
  (facts are the applicability signals).

## Shape (M1 frozen subset)
Each field is an **applicability signal**. Fields marked ⚑ are the minimum that drive requirements in
the M1 knowledge pack; the full taxonomy is [OPEN_QUESTIONS](../docs/OPEN_QUESTIONS.md) Q14.

```
company
  name              string
  industry        ⚑ enum  (SaaS | fintech | healthtech | manufacturing | ...)
  stage             enum  (idea | seed | series-a | growth)
  employees         int

jurisdiction
  incorporated_in ⚑ country
  operates_in     ⚑ [country]     (overlap allowed; combined reasoning is Q19, post-MVP)
  customers_in    ⚑ [country]

data
  stores_personal_data      ⚑ bool
  data_types                  [enum]   (email | name | health | biometric | financial | ...)
  processes_payments        ⚑ bool
  is_data_processor_for_customers  bool

system
  cloud             string          (AWS | GCP | Azure | on-prem | ...)
  in_production     ⚑ bool
  public_internet_facing  ⚑ bool
  has_ci_cd         bool
  third_party_subprocessors  [string]

business
  customer_type     enum  (B2B | B2C | B2G)
  target            enum  (smb | mid-market | enterprise)
  pursuing_certifications  ⚑ [string]   (e.g. "SOC 2", "ISO 27001")
  launch_timeline   string

existing_artifacts                   (feeds Gap Analysis — required − existing)
  documents         [string]
  controls          [string]
  evidence          [string]
```

## Per-field metadata (reserved, not required in M1)
Every fact may carry:
- `provenance` — where it came from (profile field / repo path / interview answer). Reserved in M1
  (facts are hand-written); mandatory once extraction exists — a wrong fact mis-triggers requirements
  ([RISKS](../docs/RISKS.md) R12).
- `confidence` — how sure the fact is. Reserved.

## Invariants
1. A fact states **what is true**, never **what is required**. "Needs a Privacy Policy" is *not* a fact.
2. Unknown ≠ false. A missing field is `unknown` and must not silently read as `false` (an unknown may
   itself trigger a "clarify" requirement, not a wrong determination).
3. The M1 subset is **additive-only**: later phases may add fields; they may not repurpose an existing
   field's meaning without a new contract version.

## Out of scope (M1)
No schema file, no validation code, no extraction/parsing, no interview UI. This contract fixes the
input's *shape and role* only.
