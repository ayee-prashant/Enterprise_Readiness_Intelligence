# Company Facts (canonical input — design only)

> **This is the front door of the reasoning engine.** Everything ERI decides is downstream of a set of
> **Company Facts**. This document defines that input *conceptually* — it is a template and a contract
> sketch, **not** code, not a JSON Schema, not an implementation ([D-008](../DECISIONS.md)).
>
> **Design decision ([D-013](../DECISIONS.md)):** the MVP reasons **from Company Facts first**, before
> any repository parsing. Fact *extraction* (from a repo, cloud, CI/CD) is a later input adapter; the
> reasoning loop must be proven against a hand-written fact set first. This removes an enormous amount
> of engineering while proving the reasoning layer — *prove the reasoning, then automate the inputs.*

## Where this sits in the pipeline

```
   Company Facts   ← this document (hand-written for the MVP)
        │
        ▼
   Knowledge Base  ── applicability rules ──▶  Requirement Graph
        │
        ▼
   Gap Analysis  →  Enterprise Readiness Register (the Decision Object)
        │
        ▼
   Generated outputs (documents · checklists · audit package · roadmap)
```

Later, an **extraction adapter** turns a real repository/cloud/profile into this same Company Facts
shape. The engine never sees the repo directly — it sees *facts*. This is the
[CompanyFact](DOMAIN_MODEL.md#company-plane-entities-the-company) concept from the domain model, made
concrete as an input.

## Every fact is an applicability signal, not a requirement

A fact states *what is true about the company* ("stores personal data"). It never states *what the
company needs* ("must have a Privacy Policy") — that is the reasoning engine's job. Each fact should
carry, eventually, a **provenance** (which repo file / profile field / interview answer produced it)
and a **confidence**, because a wrong fact mis-triggers requirements ([RISKS](RISKS.md) R12).

## Template (illustrative — not a schema)

```yaml
company:
  name: "Acme SaaS"
  industry: "SaaS"              # SaaS | fintech | healthtech | manufacturing | ...
  stage: "seed"                 # idea | seed | series-a | growth
  employees: 12

jurisdiction:
  incorporated_in: "India"
  operates_in: ["India"]        # overlapping jurisdictions allowed (reasoned later — OPEN_QUESTIONS Q19)
  customers_in: ["India"]

data:
  stores_personal_data: true    # ← triggers privacy/data-protection obligations
  data_types: ["email", "name"] # special categories (health, biometric) raise the bar
  processes_payments: false     # ← would trigger PCI-scope reasoning
  is_data_processor_for_customers: false  # ← would trigger DPA obligations

system:
  cloud: "AWS"
  hosting_regions: ["ap-south-1"]
  in_production: false          # ← gates operational controls (backups, IR, monitoring)
  public_internet_facing: false # ← gates pentest / vuln-scan obligations
  has_ci_cd: true
  third_party_subprocessors: [] # ← non-empty triggers vendor-management obligations

business:
  customer_type: "B2B"          # B2B | B2C | B2G
  target: "enterprise"          # ← "enterprise" raises the readiness bar (security reviews)
  pursuing_certifications: []    # e.g. ["SOC 2", "ISO 27001"] ← turns Recommended → Mandatory
  launch_timeline: "not set"

existing_artifacts:             # what the company ALREADY has → feeds Gap Analysis
  documents: ["README", "Architecture"]
  controls: []
  evidence: []
```

## How facts drive obligations (the point of the whole thing)

Each fact is an **applicability signal**; a knowledge-plane **applicability rule** turns signals into
[Requirements](DOMAIN_MODEL.md#the-canonical-primitive-the-requirement) with an obligation level and a
trace. Illustrative mappings:

| Fact | Fires (obligation) | Trigger direction |
|---|---|---|
| `stores_personal_data: true` + `operates_in: India` | Privacy/data-protection obligations under DPDP | Mandatory |
| `processes_payments: true` | PCI-DSS scope reasoning | Mandatory |
| `in_production: true` + `stores_personal_data: true` | Incident Response, Backups, Monitoring (docs **and** controls) | Mandatory |
| `public_internet_facing: true` | Penetration test / vuln scan (an **activity**) | Recommended→Mandatory |
| `pursuing_certifications: ["SOC 2"]` | The SOC 2 control set + Security-awareness Training | Mandatory |
| `target: "enterprise"` | Higher readiness bar (vendor security questionnaires) | Recommended |
| all `false` / empty | **Unnecessary** — and saying so is the deliverable | Unnecessary |

> The last row is the whole thesis: an honest engine reasons to **Unnecessary** when the facts don't
> fire, instead of "recommending everything to be safe." This is exactly why ERI's own
> [Enterprise Readiness Register](ENTERPRISE_READINESS_REGISTER.md) is mostly `Not now` — ERI's own
> facts (no users, no data, no production) don't fire the triggers.

## Explicitly out of scope this phase

No schema file, no validation code, no extraction/parsing implementation, no interview UI. The
**minimum viable fact taxonomy** (which facts actually drive requirements) is an open research question
([OPEN_QUESTIONS](OPEN_QUESTIONS.md) Q14). This document only fixes the *shape and role* of the input.
