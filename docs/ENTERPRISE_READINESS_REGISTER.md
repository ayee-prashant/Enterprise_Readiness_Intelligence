# Enterprise Readiness Register

> **This is the Decision Object for ERI — dogfooded on ERI itself.**
> ERI's product claim is: *given a company's current state, decide which readiness artifacts it
> actually needs — and which it does not — before producing anything.* This register applies that exact
> reasoning to **ERI's own repository**. It is not a documentation wish-list. It is a **decided**
> readiness map: what we have, what we genuinely need next, and what we are **deliberately not doing
> yet — with the reason and the trigger that would change the answer.**
>
> The register is the canonical truth; documents, policies, checklists, and the audit package are all
> *generated from it*. See [ARCHITECTURE](ARCHITECTURE.md#the-reasoning-ir-decision-object--why-it-matters),
> [DOMAIN_MODEL](DOMAIN_MODEL.md#the-decision-object), and [DECISIONS](../DECISIONS.md) D-011/D-012.

## Readiness is more than documents

A document is only one *kind* of readiness artifact. The engine reasons about **all** of them, and
this register is classified across the full set — not just files to write:

| Artifact type | Examples |
|---|---|
| **Document / Policy** | Privacy Policy, ISMS, README, Architecture |
| **Control** | access control, encryption at rest, audit logging |
| **Configuration** | enable MFA, rotate secrets, configure backups |
| **Evidence** | logs, scan reports, signed approvals |
| **Activity** | penetration test, security review, DR exercise |
| **Training** | security-awareness training, incident drill |
| **Review / Audit** | vendor assessment, internal audit, external audit |

Documents are the subset the [Generator](ARCHITECTURE.md) can *write*. The rest are **actions with an
owner** the [Readiness Planner](ARCHITECTURE.md) surfaces — the engine does not perform them, it
decides they are required and traces why.

## The decision, not a checklist

A checklist guilt-trips you into producing everything "a mature company has." That is exactly the
failure ERI exists to kill: **artifacts nobody validated the need for.** This register instead
**classifies every candidate artifact** using the same obligation levels ERI assigns any company
([DOMAIN_MODEL](DOMAIN_MODEL.md#obligation-level-the-highest-stakes-distinction)):

| Level | Meaning *for this repo, right now* |
|---|---|
| **Mandatory** | This phase (Architecture Freeze) is not complete/coherent without it. |
| **Recommended** | Strengthens the freeze or the review; expected by a serious reviewer. |
| **Optional** | Situationally useful; defensible to skip today. |
| **Unnecessary (now)** | Correct answer is *"do not do this yet."* Saying so is a feature, not a gap. |

**Status** (what actually exists) is separate from **obligation** (whether it should):
`✅ Have` · `🟡 Planned` · `🕓 Deferred` (correct in a later milestone) · `⛔ Not now` (unnecessary
until a trigger fires).

## The rule that makes it "decided"

> **An artifact is Mandatory only if a current, real fact about this project triggers it.**
> No trigger → not Mandatory → we do not do it, and we record *why*.

This is the [Traceability Law](DOMAIN_MODEL.md#the-traceability-law-invariant) turned inward. The
triggering facts about ERI **today** are:

```
ERI project facts (today)
  ✓ Pre-code research artifact  ✓ Architecture-only phase   ✓ Single/small owner group
  ✗ No production system        ✗ No end users              ✗ No PII / customer data collected
  ✗ No payments                 ✗ No hosted service         ✗ No third-party subprocessors
  ✗ No paying customers         ✗ No employees-as-subjects  ⧗ License: pending owner decision
```

Every `⛔ Not now` below traces back to one of these `✗` facts. Flip the fact, and the obligation
flips — that is the "trigger" column.

---

# Readiness snapshot

*Reasoning-first, exactly like the product's [Enterprise Readiness Report](ARCHITECTURE.md). Readiness
is a **spectrum, never a binary "ready/not-ready"** ([DOMAIN_MODEL](DOMAIN_MODEL.md#reasoning-plane-entities)).
The score measures **this phase's** readiness, not a hypothetical mature company's.*

| Category | Obligation for this phase | Status |
|---|---|---|
| A. Product & Vision | Mandatory | ✅ Complete |
| B. Architecture & Technical Design | Mandatory | ✅ Complete |
| C. Domain & Knowledge Model | Mandatory | ✅ Complete |
| D. Research & Validation | Mandatory | ✅ Complete |
| E. Governance & Decision Records | Mandatory | ✅ Complete (this file + COMPANY_FACTS close the last gaps) |
| F. Interface Contracts | Recommended (this phase) | 🕓 Deferred to M1 — prose contracts suffice for the freeze |
| G. Engineering & Developer artifacts | **Unnecessary until code (M1)** | 🕓 Deferred — correct |
| H. Operational controls & runbooks | **Unnecessary until a running system** | ⛔ Not now |
| I. Company compliance artifacts (docs + controls + activities) | **Unnecessary until users/data exist** | ⛔ Not now |
| J. Legal & Licensing | Mandatory (one item) | 🟡 LICENSE pending owner |

**Architecture-Freeze readiness: ~95%.** The one thing standing between the repo and a clean freeze is
an **owner decision, not missing work**: the LICENSE choice ([OPEN_QUESTIONS](OPEN_QUESTIONS.md) Q7).

> The headline is deliberately **not** "we are missing 15 policies and a pentest." A tool that told a
> pre-code research repo it needed a PCI-DSS attestation would be the exact product we refuse to build.

---

# The decided register

## A. Product & Vision — **Mandatory**, ✅ complete
| Artifact | Status | Decision & trigger |
|---|---|---|
| [README](../README.md) | ✅ Have | Entry point. Mandatory for any repo a human opens. |
| [PROBLEM_STATEMENT](PROBLEM_STATEMENT.md) | ✅ Have | The pain must be frozen before design. |
| [VISION](VISION.md) | ✅ Have | North star / where this goes. |
| [PRODUCT_PHILOSOPHY](PRODUCT_PHILOSOPHY.md) | ✅ Have | The one filter + non-goals. |
| [QUICK_START](../QUICK_START.md) | ✅ Have | "How to read this repo" (there is no code to run). |

## B. Architecture & Technical Design — **Mandatory**, ✅ complete
| Artifact | Status | Decision & trigger |
|---|---|---|
| [ARCHITECTURE](ARCHITECTURE.md) | ✅ Have | The pipeline + layer contracts. The core of the freeze. |
| [SECURITY](SECURITY.md) | ✅ Have | Trust boundaries; on-prem/provider constraint. Mandatory *as design* because data-residency gates the buyer. |
| C4 / sequence diagrams | ⛔ Not now | **Unnecessary until code (M1).** Trigger: first implemented layer whose call-flow a reader cannot infer from [ARCHITECTURE](ARCHITECTURE.md). |
| Threat model (STRIDE) | 🕓 Deferred | Optional now; becomes **Mandatory at M4** (on-prem reasoning) when there is a real attack surface. |

## C. Domain & Knowledge — **Mandatory**, ✅ complete
| Artifact | Status | Decision & trigger |
|---|---|---|
| [DOMAIN_MODEL](DOMAIN_MODEL.md) | ✅ Have | The `Requirement` primitive. Nothing downstream is definable without it. |
| [KNOWLEDGE_MODEL](KNOWLEDGE_MODEL.md) | ✅ Have | How knowledge is organized; the Reliability Contract. |
| [KNOWLEDGE_ACQUISITION](KNOWLEDGE_ACQUISITION.md) | ✅ Have | Where knowledge comes from / stays correct. **Flagged as the top structural risk** ([RISKS](RISKS.md)). |

## D. Research & Validation — **Mandatory**, ✅ complete
| Artifact | Status | Decision & trigger |
|---|---|---|
| [RESEARCH](RESEARCH.md) | ✅ Have | Pre-registered research questions. This is a research-driven project. |
| [BENCHMARK](BENCHMARK.md) | ✅ Have | How reasoning is scored (not generation). |
| [SUCCESS_CRITERIA](SUCCESS_CRITERIA.md) | ✅ Have | What V0.1 must prove. |
| [MVP](MVP.md) · [ROADMAP](ROADMAP.md) | ✅ Have | Smallest first slice (facts-first) + milestone sequence. |

## E. Governance & Decision Records — **Mandatory**, ✅ complete
| Artifact | Status | Decision & trigger |
|---|---|---|
| [DECISIONS](../DECISIONS.md) | ✅ Have | The ADR log. The freeze *is* a set of decisions. |
| [RISKS](RISKS.md) · [OPEN_QUESTIONS](OPEN_QUESTIONS.md) | ✅ Have | Watch-items + owner decisions. |
| [CHANGELOG](../CHANGELOG.md) | ✅ Have | Milestone-based history. |
| **This register** | ✅ Have | ERI's canonical readiness Decision Object, dogfooded. |
| [COMPANY_FACTS](COMPANY_FACTS.md) | ✅ Have | The canonical *input* template — the facts the register reasons from. |
| `ASSUMPTIONS.md` | 🕓 **Deferred to M1** | Assumptions currently live in [OPEN_QUESTIONS](OPEN_QUESTIONS.md)/[RISKS](RISKS.md). A dedicated register is an *implementation-support* doc — **explicitly not written this phase** (no Phase-0 scope creep). |
| `GLOSSARY.md` | ⛔ Not now | Optional; core terms are defined inline. Trigger: a second contributor mis-uses a term. |

## F. Interface Contracts — **Recommended this phase**, 🕓 deferred to M1
The contracts **exist as prose** inside [ARCHITECTURE](ARCHITECTURE.md) and [DOMAIN_MODEL](DOMAIN_MODEL.md)
(`Requirement`, `DecisionObject`, `Gap`; layer in/out/never). That is **sufficient for the freeze.**

| Candidate | Status | Decision & trigger |
|---|---|---|
| `contracts/*.md` (company_profile, requirement, decision_object, knowledge_record) | 🕓 **Deferred to M1** | Standing up a `/contracts` folder is the **first act of M1**, *not* Phase 0. These are implementation-support docs; writing them now is scope creep into a phase we are freezing. |
| Contracts **as JSON Schema / code** | ⛔ Not now | Out of scope until the freeze passes ([D-008](../DECISIONS.md)). Trigger: architecture-review approval → M1. |

## G. Engineering & Developer artifacts — **Unnecessary until code (M1)**, 🕓 deferred (correct)
`CONTRIBUTING`, `CODE_OF_CONDUCT`, coding standards, API reference, `TESTING`, build/dev-setup, and a
root vuln-report `SECURITY.md` are all `🕓 Deferred`. **Trigger:** the first line of source code (or the
repo going public). Writing them now would document a codebase that does not exist.

## H. Operational controls & runbooks — **Unnecessary until a running system**, ⛔ not now
Deployment guide, runbooks, on-call/escalation, SLOs, monitoring/alerting, **backup/restore**, DR
plan, **MFA/secret-rotation configuration** — every one is `⛔ Not now`. **Trigger:** a deployed,
always-on service (no earlier than M4). *These are the clearest non-document artifacts:* "configure
backups" and "enable MFA" are readiness actions, not files — and ERI itself does not need them yet.

## I. Company compliance artifacts — **Unnecessary until users/data exist**, ⛔ not now
The section that most demonstrates the thesis. A generic AI would emit all of these "to be safe." ERI
emits the **reason each is not yet required** and the exact fact that would trigger it — and note these
span documents, controls, **and activities**:

| Artifact (type) | Status | Trigger (the CompanyFact that makes it Mandatory) |
|---|---|---|
| Privacy Policy *(doc)* | ⛔ Not now | ERI collects PII from real users. *(Today: none.)* |
| Terms of Service *(doc)* | ⛔ Not now | A hosted service is offered to users. |
| Cookie Policy *(doc)* | ⛔ Not now | A public web front-end sets cookies / analytics. |
| Data Processing Agreement *(doc)* | ⛔ Not now | ERI processes a customer's personal data as a processor. |
| Refund Policy *(doc)* | ⛔ Not now | ERI charges money. *(No payments.)* |
| Information Security Policy / ISMS *(doc)* | ⛔ Not now | ERI pursues ISO 27001/SOC 2, or a buyer's security review demands it. |
| Incident Response Plan + **drill** *(doc + activity)* | ⛔ Not now | A production system holds customer data. |
| Access Control / **MFA** *(doc + control)* | ⛔ Not now | Employees/systems access production customer data. |
| Backup Policy + **configured backups** *(doc + config)* | ⛔ Not now | Customer data is stored and must survive loss. |
| Vendor / Subprocessor Assessment *(activity + doc)* | ⛔ Not now | ERI onboards third-party subprocessors handling data. |
| Secure SDLC Policy *(doc)* | ⛔ Not now | A shipping codebase with a release process exists. |
| **Penetration Test / Vulnerability Scan** *(activity)* | ⛔ Not now | A deployed, internet-facing system exists. |
| **Security-awareness Training** *(training)* | ⛔ Not now | Employees handle customer data / a SOC 2 audit is in progress. |
| HIPAA / PCI-DSS / FedRAMP / DGCA | ⛔ **Never (as scoped)** | Would require healthcare data / card processing / US-gov / drone-flight facts ERI's own product will *never* have. Naming these as *out* is itself the deliverable. |

> **Meta-point:** the table above is a *worked example of ERI's own output*. For a real company, its
> equivalent has `✅ Required` rows because that company's facts (`collects PII`, `processes payments`,
> `pursuing SOC 2`) fire the triggers — and those rows include **actions** (pentest, training) and
> **controls** (MFA, backups), not only policy documents. For **this** repo, every trigger is unfired.

## J. Legal & Licensing — **Mandatory (one item)**, 🟡 owner-blocked
| Artifact | Status | Decision & trigger |
|---|---|---|
| [LICENSE](../LICENSE) | 🟡 Pending owner | **Mandatory decision** — "all rights reserved (pending)" is a *placeholder, not a decision*. Must be resolved before any external sharing. [OPEN_QUESTIONS](OPEN_QUESTIONS.md) Q7. |
| `NOTICE` / third-party attributions | 🕓 Deferred | First bundled third-party dependency. |
| Prior-work boundary note (reference-only) | 🟡 Optional | The prior reasoning engine is referenced as *discipline, not code* ([D-009](../DECISIONS.md)). A one-paragraph explicit boundary would harden it; currently implied. Not blocking. |

---

# What we are choosing NOT to do, consolidated

The single most valuable output — the "Unnecessary" list an AI generator would never produce:

- **All company compliance artifacts** (Section I) — documents *and* controls *and* activities. No
  users, no data, no payments, no certification in progress.
- **All operational controls & runbooks** (Section H) — nothing is deployed (backups, MFA, monitoring).
- **All developer/engineering artifacts** (Section G) — no code exists yet.
- **`/contracts` and `ASSUMPTIONS.md`** (Sections E/F) — implementation-support; **deferred to M1** to
  avoid Phase-0 scope creep.
- **Contracts-as-code, threat model, SBOM, pentest** — no implementation to attack or diagram.

Not doing these is not an oversight. It is the **same discipline the product sells**: `Unnecessary` is
a first-class answer.

# The short list of what is actually next

Ranked — the register's own prioritized roadmap:

1. **Owner: decide the LICENSE** (Section J) — the only unresolved Mandatory item.
2. **Freeze Phase 0** — no further architecture docs (see [ROADMAP](ROADMAP.md) M0 freeze banner).
3. **At M1 (post-freeze, post-approval):** stand up `/contracts/*.md`, add `ASSUMPTIONS.md`, and build
   the smallest facts-first reasoning loop ([MVP](MVP.md)).

Everything else is correctly `Deferred` or `Not now` and should stay that way until its trigger fires.

# Maintenance rule

This register is **living**. When a project fact changes — first line of code, first user, first paying
customer, a certification decision, going public — revisit the triggered rows and reclassify. A row
moving from `⛔ Not now` to `🟡 Planned` should cite the fact that fired its trigger, exactly as a
[CompanyFact triggers a Requirement](DOMAIN_MODEL.md#the-canonical-primitive-the-requirement). If an
artifact ever gets produced that this register does not justify, that is a defect in the register *or*
in the decision to produce it — resolve it here first.
