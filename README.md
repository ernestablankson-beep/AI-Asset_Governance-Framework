# AI Asset Governance Framework

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![NIST AI RMF](https://img.shields.io/badge/Aligned-NIST%20AI%20RMF%201.0-success.svg)](https://www.nist.gov/itl/ai-risk-management-framework)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)](CONTRIBUTING.md)

A production-ready, organization-agnostic **AI Asset Governance Framework** that helps teams discover, inventory, assess, approve, deploy, and monitor every AI asset in their portfolio &mdash; from foundation models and fine-tunes to data pipelines, decision systems, and embedded ML features &mdash; while aligning to the **NIST AI Risk Management Framework (AI RMF 1.0)** and to applicable regulatory regimes (GDPR, CCPA, HIPAA, EU AI Act, SR 11-7, ISO/IEC 42001, ISO/IEC 23894).

This repository ships the artifacts a governance program actually needs on day one: a controlled vocabulary for AI assets, a phased intake workflow with role-based decision points, an opinionated AI governance policy, an intake questionnaire, a feature-enablement / launch checklist, and a NIST RMF mapping document that ties the framework's controls back to the published guidance.

---

## Table of Contents

- [Why this framework exists](#why-this-framework-exists)
- [Who it is for](#who-it-is-for)
- [Key features](#key-features)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Architecture overview](#architecture-overview)
- [The seven governance phases](#the-seven-governance-phases)
- [Risk tiers and authority levels](#risk-tiers-and-authority-levels)
- [How the artifacts fit together](#how-the-artifacts-fit-together)
- [Use cases](#use-cases)
- [Integrating with your stack](#integrating-with-your-stack)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Versioning and release policy](#versioning-and-release-policy)
- [Security and responsible disclosure](#security-and-responsible-disclosure)
- [License](#license)
- [References](#references)

---

## Why this framework exists

Most organizations did not adopt AI; AI adopted them. SaaS vendors silently added LLM features, departments expensed API keys against credit cards, analysts started piping production data into chat assistants, and security teams woke up one morning to find a shadow AI estate they could not name, let alone govern. Meanwhile regulators &mdash; the EU AI Act, the U.S. Office of Management and Budget (OMB M-24-10), the UK AI Safety Institute, and dozens of state and sectoral bodies &mdash; began asking pointed questions that boards cannot defer.

A governance program needs three things to be credible:

1. **An inventory of every AI asset the organization is exposed to**, including third-party features it did not build.
2. **A repeatable workflow** that walks a new asset from "someone proposed it" to "approved for production, monitored in life, and retired safely."
3. **A defensible control framework** mapped to a recognized standard so that internal audit, external auditors, and regulators all see the same picture.

This repository provides all three out of the box, written to be lifted into a private fork and tuned for the organization's risk appetite, regulatory footprint, and operating model. It assumes nothing about the underlying tech stack, the ML platform, or whether the AI estate is two models or two thousand.

---

## Who it is for

- **Chief AI Officers, Heads of Responsible AI, and AI Governance Boards** establishing first-line and second-line oversight.
- **Risk, Compliance, Privacy, and Legal teams** that need defensible controls and audit-ready evidence.
- **Security and Architecture teams** wiring AI assets into existing GRC, CMDB, and SDLC processes.
- **ML platform, MLOps, and product engineering teams** that need a clear definition of "done" before an AI feature can ship.
- **Internal Audit and Model Risk Management** teams adapting SR 11-7-style model risk practices to modern generative and agentic AI.
- **Procurement and Vendor Management** teams evaluating third-party AI services and embedded AI features in SaaS.

---

## Key features

- **NIST AI RMF 1.0 aligned.** Every control, workflow step, and questionnaire item maps to one or more RMF subcategories under the GOVERN, MAP, MEASURE, and MANAGE functions. See [`docs/NIST-AI-RMF-MAPPING.md`](docs/NIST-AI-RMF-MAPPING.md).
- **A controlled AI asset taxonomy.** A single source of truth for what counts as an AI asset, what subtype it is, what stage of the lifecycle it lives in, what business domain it serves, what data it touches, and which regulatory regimes apply. See [`framework/inventory/taxonomy.json`](framework/inventory/taxonomy.json).
- **A seven-phase intake-to-retirement workflow.** Twenty-four discrete steps with role assignments, dependencies, approval gates, escalation paths, and metrics. Encoded as machine-readable JSON for direct import into ServiceNow, Jira, Asana, or any workflow engine. See [`framework/governance-workflows/ai-intake-workflow.json`](framework/governance-workflows/ai-intake-workflow.json).
- **An opinionated AI Governance Policy.** Six governance principles, lifecycle requirements, risk tiers, control categories, special requirements for high-stakes and protected-characteristic use cases, incident management, and a glossary. See [`framework/policies/AI-governance-policy.md`](framework/policies/AI-governance-policy.md).
- **A twelve-section intake questionnaire.** Captures system identification, business context, data, intended use, risks, monitoring, and approval &mdash; structured to drive consistent risk scoring across teams. See [`tools/questionnaires/ai-intake-questionnaire.md`](tools/questionnaires/ai-intake-questionnaire.md).
- **A nine-phase launch checklist.** Pre-deployment gates for requirements, data, validation, documentation, compliance, operational readiness, deployment, monitoring, and ongoing governance, with special checklists for safety-critical, fairness-sensitive, and employment-related systems. See [`tools/questionnaires/feature-enablement-checklist.md`](tools/questionnaires/feature-enablement-checklist.md).
- **Permissively licensed.** Apache 2.0. Fork it, adapt it, ship it inside your enterprise.

---

## Repository layout

```
AI-Asset_Governance-Framework/
├── README.md                                       # You are here
├── CONTRIBUTING.md                                 # How to propose changes
├── LICENSE                                         # Apache 2.0
├── .gitignore                                      # Standard ignores + governance-specific
├── docs/
│   └── NIST-AI-RMF-MAPPING.md                      # Crosswalk to NIST AI RMF 1.0
├── framework/
│   ├── inventory/
│   │   └── taxonomy.json                           # Controlled vocabulary for AI assets
│   ├── governance-workflows/
│   │   └── ai-intake-workflow.json                 # 7 phases, 24 steps, machine-readable
│   └── policies/
│       └── AI-governance-policy.md                 # The policy itself
└── tools/
    └── questionnaires/
        ├── ai-intake-questionnaire.md              # 12-section intake form
        └── feature-enablement-checklist.md         # 9-phase launch checklist
```

---

## Quick start

The framework is documentation-first; there is no runtime to install. To stand it up in your organization:

1. **Fork or vendor the repository.** Copy the tree into a private repo under your governance org. Keep the file paths stable so the cross-links between artifacts continue to resolve.

2. **Adapt the policy.** Open [`framework/policies/AI-governance-policy.md`](framework/policies/AI-governance-policy.md). Replace placeholder roles (e.g., "AI Governance Board," "Chief AI Officer") with the actual names of your bodies and officers. Trim or expand the principles to match your risk appetite. Have legal, privacy, and security sign off before you publish it internally.

3. **Localize the taxonomy.** Open [`framework/inventory/taxonomy.json`](framework/inventory/taxonomy.json). Add the business domains that exist in your organization. Add any regulatory regimes you are subject to that are not listed. Add internal data-sensitivity labels that match your data classification standard.

4. **Wire the workflow into your tooling.** The workflow JSON is consumable by ServiceNow, Jira Service Management, Asana, GitHub Issues with workflow automation, or any custom engine. The `steps[].assigned_role`, `inputs`, `outputs`, and `decision_gate` fields are the contract; map them onto your tooling's primitives.

5. **Publish the questionnaire and checklist.** Make [`tools/questionnaires/ai-intake-questionnaire.md`](tools/questionnaires/ai-intake-questionnaire.md) the front door for any team proposing an AI asset. Make [`tools/questionnaires/feature-enablement-checklist.md`](tools/questionnaires/feature-enablement-checklist.md) the precondition for any AI feature reaching production.

6. **Backfill the existing estate.** Run a discovery pass &mdash; expense data, SaaS inventory, network logs, vendor questionnaires, and developer self-disclosure &mdash; to populate the inventory with assets that pre-date the program. Triage by risk tier; high and critical first.

7. **Stand up the governance board.** Quarterly cadence at minimum; monthly during the first year. Standing agenda is in the policy document.

A reasonable first 90 days looks like: weeks 1&ndash;2 adapt, weeks 3&ndash;4 socialize, weeks 5&ndash;8 backfill the inventory, weeks 9&ndash;12 run the first cohort of assets through the full workflow end-to-end.

---

## Architecture overview

The framework is organized as three layers that read top-down:

```
┌──────────────────────────────────────────────────────────────────┐
│                     LAYER 1 — POLICY                             │
│  AI-governance-policy.md                                         │
│    • Principles, scope, lifecycle requirements                   │
│    • Risk tiers and authority levels                             │
│    • Control categories                                          │
│    • Special requirements (high-stakes, protected groups)        │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     LAYER 2 — PROCESS                            │
│  ai-intake-workflow.json    (7 phases, 24 steps)                 │
│    • Roles, inputs, outputs, decision gates                      │
│    • Escalation paths, SLAs, metrics                             │
│                                                                  │
│  Backed by:                                                      │
│  taxonomy.json              (what gets governed)                 │
│  NIST-AI-RMF-MAPPING.md     (why each step exists)               │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     LAYER 3 — INSTRUMENTS                        │
│  ai-intake-questionnaire.md       (intake evidence capture)      │
│  feature-enablement-checklist.md  (launch evidence capture)      │
└──────────────────────────────────────────────────────────────────┘
```

- **Layer 1** is what auditors and regulators want to read. It is what the board approves.
- **Layer 2** is what the program operator runs. It is what gets wired into the workflow engine.
- **Layer 3** is what the proposing team fills out. It is the evidence that survives audit.

The taxonomy and the NIST mapping sit underneath Layer 2 as shared vocabulary &mdash; they tell the workflow what kind of thing it is governing and which control it satisfies at each gate.

---

## The seven governance phases

The end-to-end lifecycle is decomposed into seven phases, encoded in [`ai-intake-workflow.json`](framework/governance-workflows/ai-intake-workflow.json):

| # | Phase | Purpose | Typical SLA |
|---|---|---|---|
| 1 | **Intake & Registration** | Capture the proposal, register the asset, assign owners, perform initial triage. | 5 business days |
| 2 | **Risk Assessment & Classification** | Score the asset against the risk model, classify into a tier, identify applicable controls. | 10 business days |
| 3 | **Design Review & Control Selection** | Review the proposed architecture, data sources, and intended use; select and design controls. | 15 business days |
| 4 | **Build & Validation** | Implement the asset and its controls; perform fairness, robustness, security, and privacy testing. | Variable |
| 5 | **Pre-Deployment Approval** | Final review against the launch checklist; obtain risk-tier-appropriate approvals. | 10 business days |
| 6 | **Deployment & Operations** | Controlled rollout, monitoring instrumentation, runbooks, on-call. | 5 business days |
| 7 | **Ongoing Governance & Retirement** | Periodic re-assessment, incident handling, drift monitoring, controlled decommissioning. | Continuous |

Phases 1&ndash;3 are mandatory for every asset. Phases 4&ndash;7 scale to the asset's risk tier &mdash; a Low-tier internal productivity tool does not need the same evidence as a Critical-tier customer-impacting decision system.

---

## Risk tiers and authority levels

The framework uses a four-tier risk model. The tier drives required controls, evidence, and the authority needed to approve deployment.

| Tier | Definition | Examples | Approval Authority |
|---|---|---|---|
| **Critical** | Safety-of-life, irreversible legal/financial harm, regulated high-risk under EU AI Act, fully automated decisions affecting protected characteristics. | Medical diagnosis assist, automated credit denial, automated hiring shortlist. | AI Governance Board + Chief AI Officer + sector regulator notification where required. |
| **High** | Material customer impact, sensitive data, decisions with human review, regulated medium-risk. | LLM-powered customer support, content moderation, fraud-scoring assist. | AI Governance Board. |
| **Medium** | Limited customer impact, internal decisions, operational efficiency. | Internal knowledge assistant over non-sensitive corpora, sales-lead scoring. | Business unit risk officer + AI Governance Office. |
| **Low** | No customer impact, no sensitive data, individual productivity. | Code assistant for non-sensitive repos, individual transcription. | Line manager + asset registration. |

The tiering rubric and the scoring inputs are defined in the policy document and operationalized in the intake questionnaire.

---

## How the artifacts fit together

A proposed AI asset travels through the framework like this:

1. A proposer fills out [`ai-intake-questionnaire.md`](tools/questionnaires/ai-intake-questionnaire.md) and submits it.
2. The intake workflow ([`ai-intake-workflow.json`](framework/governance-workflows/ai-intake-workflow.json)) creates a record using the controlled vocabulary in [`taxonomy.json`](framework/inventory/taxonomy.json).
3. The assessor scores the asset against the policy ([`AI-governance-policy.md`](framework/policies/AI-governance-policy.md)) and assigns a risk tier.
4. Required controls are selected; the NIST mapping ([`docs/NIST-AI-RMF-MAPPING.md`](docs/NIST-AI-RMF-MAPPING.md)) tells the team which RMF subcategories each control satisfies.
5. Before deployment, the team works through [`feature-enablement-checklist.md`](tools/questionnaires/feature-enablement-checklist.md) and produces evidence for each item required at the asset's tier.
6. The approval body signs off; the asset enters Phase 6.
7. Phase 7 governance &mdash; periodic re-attestation, incident handling, retirement &mdash; runs for the asset's entire production life.

Every artifact in the repo exists to support a specific step in that journey. Nothing in the repo is decorative.

---

## Use cases

**Standing up an AI governance program from zero.** Fork the repo, brand it, replace the placeholders, hold an executive review, and you have a defensible v1 inside a quarter. The framework is opinionated enough to short-circuit months of policy debates and flexible enough to absorb your organization's specifics.

**Backfilling governance for an existing AI estate.** The taxonomy gives you a single way to talk about what you already have. The intake questionnaire works retroactively &mdash; treat each undocumented asset as a "proposal" that needs the full intake. The risk tiers let you triage so that Critical and High get attention first.

**Responding to a regulatory mandate.** The NIST mapping document is structured to drop into a regulator response as evidence that the program is aligned to a recognized framework. The policy document, the workflow, and the checklists provide the supporting evidence chain.

**Procuring third-party AI features.** Vendors are AI assets too. Run their offerings through the same intake. The questionnaire asks specifically about training data provenance, model provenance, data residency, and the vendor's own governance program &mdash; the answers feed directly into vendor-risk scoring.

**Embedding AI governance into the SDLC.** The launch checklist is designed to slot into a release-readiness review. Wire it into your CI/CD release gates: the checklist must be complete and signed before a deployment workflow will run for any artifact tagged as `ai-asset`.

**Model risk management at financial institutions.** The framework is compatible with SR 11-7 / SS 1/23 / TRIM-style model risk management. The validation phase, the documentation requirements, and the periodic re-assessment cadence map onto the three lines of defense.

**EU AI Act readiness.** The Critical and High tiers correspond closely to "prohibited" and "high-risk" under the Act. The control categories include conformity assessment, technical documentation, logging, transparency, human oversight, accuracy, robustness, and cybersecurity &mdash; mirroring the Act's Article 8&ndash;15 obligations.

---

## Integrating with your stack

The framework does not prescribe tools, but here are common integration patterns:

- **ServiceNow GRC / IRM.** Import `taxonomy.json` as a reference table; encode the workflow as a Flow Designer flow with the `steps[]` as activities; use the questionnaire as a record producer.
- **Jira / Confluence.** Make each governance phase an issue type or workflow status; embed the questionnaire as a Confluence template; use Jira Automation for SLAs and escalations.
- **GitHub.** Use issue templates for intake; use a `governance` repo with CODEOWNERS for approvals; use branch protection rules to require the checklist before merge for any `ai-feature` branch.
- **Backstage.** Add an `ai-asset` entity kind whose schema is `taxonomy.json`; add a scaffolder template that creates the intake record and links to the questionnaire.
- **GRC platforms (OneTrust, Drata, Vanta, Hyperproof, AuditBoard, etc.).** Most expose framework-mapping primitives; the NIST RMF crosswalk drops in as a custom framework or extends the built-in NIST AI RMF support.
- **Data catalogs (Collibra, Alation, Atlan, DataHub, Unity Catalog).** Link AI asset records to the underlying datasets via the asset's `data_lineage` field.
- **MLOps platforms (MLflow, Weights & Biases, Vertex AI, SageMaker, Databricks).** Tag runs and registered models with the asset ID from the inventory; reject deployments lacking a current approval record.

---

## Roadmap

This is v1.0. Planned next slices:

- **v1.1** &mdash; Add a recommendations engine (control-set templates per asset subtype) and a starter dataset of 50 example assets across industries.
- **v1.2** &mdash; Ship a CLI (`aagf`) that reads `taxonomy.json` and validates intake submissions against it; emits CycloneDX-ML SBOMs for in-scope assets.
- **v1.3** &mdash; Add a crosswalk to **ISO/IEC 42001:2023** (AI Management Systems) alongside the existing NIST mapping.
- **v1.4** &mdash; Add a crosswalk to the **EU AI Act** Annex III and Articles 8&ndash;15.
- **v1.5** &mdash; Add adversarial-testing templates aligned to **MITRE ATLAS** and **OWASP LLM Top 10**.
- **v2.0** &mdash; Reference implementation: a thin web app that consumes the JSON artifacts and runs the workflow end-to-end (for organizations without an existing workflow engine).

Open an issue or a PR if there is a slice you want sooner.

---

## Contributing

We welcome contributions of all kinds &mdash; corrections, new mappings, additional questionnaire sections, integration recipes, and translations. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the development process, code standards, and review expectations.

Good first contributions:

- Add a new business domain or regulatory regime to the taxonomy.
- Add a worked example for a specific industry (healthcare, financial services, public sector).
- Map an additional standard (ISO/IEC 42001, ISO/IEC 23894, SR 11-7, EU AI Act).
- Translate the policy or the questionnaire into another language.
- Contribute a workflow-engine import script (ServiceNow, Jira, Asana, GitLab).

---

## Versioning and release policy

The framework follows **semantic versioning** for documentation artifacts:

- **MAJOR** &mdash; breaking changes to the taxonomy schema, workflow schema, or policy structure that downstream consumers would need to adapt to.
- **MINOR** &mdash; backwards-compatible additions: new taxonomy entries, new workflow steps, new policy sections, new checklist items, new mappings.
- **PATCH** &mdash; corrections, clarifications, link updates, typographical fixes.

Each release is tagged in Git and accompanied by a CHANGELOG entry summarizing the diff and noting any migration steps for downstream forks.

---

## Security and responsible disclosure

This repository contains no executable code, but the artifacts it ships are intended to be deployed inside organizations that handle sensitive data. If you discover a defect in the framework that could lead to a governance bypass, weakened control, or misleading guidance, please open a private security advisory rather than a public issue. Contact the maintainers via the channels listed in `SECURITY.md` (forthcoming) before disclosing publicly.

For AI incidents (model misbehavior, jailbreaks, data leakage, harm reports) inside your own organization, follow the incident-management procedure in [`framework/policies/AI-governance-policy.md`](framework/policies/AI-governance-policy.md), not this section.

---

## License

This project is licensed under the **Apache License 2.0** &mdash; see [`LICENSE`](LICENSE) for the full text. You may use, modify, distribute, and sublicense the materials, including for commercial purposes, provided you retain the copyright notice and the license. There is no warranty.

---

## References

**Primary standards**

- NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023. <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST. *AI RMF Playbook*. <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook>
- NIST. *AI RMF Generative AI Profile*, NIST AI 600-1, July 2024.
- ISO/IEC 42001:2023, *Information technology &mdash; Artificial intelligence &mdash; Management system*.
- ISO/IEC 23894:2023, *Information technology &mdash; Artificial intelligence &mdash; Guidance on risk management*.
- ISO/IEC 22989:2022, *Artificial intelligence &mdash; Concepts and terminology*.

**Regulatory**

- European Parliament. *Regulation (EU) 2024/1689 (the EU AI Act)*, 2024.
- U.S. OMB Memorandum M-24-10, *Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence*, March 2024.
- Federal Reserve Board / OCC. *SR 11-7: Supervisory Guidance on Model Risk Management*, April 2011.
- UK Information Commissioner's Office. *Guidance on AI and data protection*.
- Singapore PDPC. *Model AI Governance Framework*, 2nd ed.

**Adjacent frameworks**

- MITRE. *ATLAS &mdash; Adversarial Threat Landscape for AI Systems*. <https://atlas.mitre.org/>
- OWASP. *Top 10 for Large Language Model Applications*. <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- Partnership on AI. *Responsible Practices for Synthetic Media*.
- IEEE 7000-series standards (transparency, bias, data privacy, well-being).

**Background reading**

- Mitchell et al. *Model Cards for Model Reporting*, 2019.
- Gebru et al. *Datasheets for Datasets*, 2021.
- Raji et al. *Closing the AI Accountability Gap*, 2020.
- Bender et al. *On the Dangers of Stochastic Parrots*, 2021.

---

*Maintained by the AI Asset Governance Framework Contributors. Issues and pull requests are welcome.*
