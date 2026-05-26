# AI Governance Policy

**Policy Owner:** Chief AI Officer (or equivalent senior executive)
**Approving Body:** AI Governance Board
**Effective Date:** _to be set on adoption_
**Review Cadence:** Annual; ad-hoc on material regulatory or technology change
**Version:** 1.0.0

---

## Table of Contents

1. [Policy Statement](#1-policy-statement)
2. [Scope and Applicability](#2-scope-and-applicability)
3. [Definitions](#3-definitions)
4. [Governance Principles](#4-governance-principles)
5. [Governance Structure and Roles](#5-governance-structure-and-roles)
6. [Risk Assessment Framework](#6-risk-assessment-framework)
7. [Lifecycle Governance Requirements](#7-lifecycle-governance-requirements)
8. [Special Requirements](#8-special-requirements)
9. [Control Categories](#9-control-categories)
10. [Compliance and Audit](#10-compliance-and-audit)
11. [Incident Management](#11-incident-management)
12. [Policy Maintenance](#12-policy-maintenance)
13. [Enforcement](#13-enforcement)
14. [Glossary](#14-glossary)

---

## 1. Policy Statement

The organization is committed to the responsible design, development, deployment, and use of AI systems. We govern AI as we govern any other material risk: with executive accountability, documented controls, periodic review, and independent challenge. This policy establishes the principles, roles, processes, and minimum controls that govern every AI asset in the organization's portfolio &mdash; whether built internally, fine-tuned from open weights, accessed via third-party API, or embedded in a vendor's SaaS product.

This policy is the **first-line governance instrument** for AI. It complements, but does not replace, our information security policy, privacy policy, model risk management policy (where applicable), procurement policy, and code of conduct. Where this policy and another instrument conflict, the more stringent requirement applies unless the AI Governance Board has documented a specific exception.

This policy is **not optional**. Every AI asset within scope MUST be governed under this policy. Failure to comply is grounds for the same disciplinary actions that apply to other material policy violations.

---

## 2. Scope and Applicability

### 2.1 In scope

This policy applies to every **AI asset** the organization develops, operates, procures, or otherwise is exposed to, regardless of:

- **Build vs. buy** &mdash; internal builds, fine-tunes of open weights, third-party APIs, and AI features embedded in purchased SaaS are all in scope.
- **Maturity** &mdash; ideation, proof of concept, development, pre-production, production, and retired assets are all in scope.
- **Visibility** &mdash; assets visible to external customers, internal-only assets, and individual-productivity assets are all in scope, though required controls scale with risk tier (see §6).
- **Modality** &mdash; text, image, audio, video, code, time-series, and multimodal AI are all in scope.
- **Function** &mdash; predictive, classificatory, generative, and decisioning AI are all in scope.

An asset is "in scope" from the moment it is **first proposed** for any use that would involve organization-controlled data, organization-controlled systems, or representation of the organization to external parties.

### 2.2 Out of scope

This policy does not govern:

- **Casual personal use of consumer AI tools** outside the organization's environments and without organization data (e.g., an employee using a personal chatbot subscription on their own device with no work data).
- **Reading about AI** &mdash; research, training, conferences, and reading do not trigger this policy.
- **Internal experimentation in approved sandboxes** with synthetic or non-sensitive data, provided the experimentation is registered as STAGE-EXPLORATION and does not interact with production systems.

Edge cases are adjudicated by the AI Governance Office. When in doubt, register the asset.

### 2.3 Who must comply

All employees, contractors, vendors, and partners involved in proposing, building, operating, procuring, or using AI assets in the organization's environments. Procurement contracts MUST require third-party vendors of AI-containing services to cooperate with this policy's evidence and audit requirements.

---

## 3. Definitions

See the [Glossary](#14-glossary) for the full set. Key terms used throughout this policy:

- **AI Asset** &mdash; any model, data asset, system, infrastructure component, or business process within the framework's taxonomy.
- **Asset Owner** &mdash; the named individual accountable for the asset; in practice, the Tech Owner and Product Owner share accountability with the Data Owner.
- **Risk Tier** &mdash; one of Critical / High / Medium / Low (see §6).
- **MUST / SHOULD / MAY** &mdash; per RFC 2119, indicating mandatory, recommended, and optional requirements.

---

## 4. Governance Principles

The following six principles guide every governance decision under this policy. When a specific control is silent or ambiguous, the principles govern.

### 4.1 Accountability

Every AI asset has a named human owner. Decisions made by or with the assistance of AI remain the responsibility of the person or body who deployed or relied on the AI. Diffusion of responsibility ("the model decided") is never an acceptable defense.

### 4.2 Proportionality

The depth of governance scales with the risk tier of the asset. We will not require Critical-tier evidence for a Low-tier internal productivity tool, and we will not accept Medium-tier evidence for a Critical-tier customer-impacting decision system. The risk tiering rubric is the policy's primary instrument for proportionality.

### 4.3 Transparency

We document our AI systems, in proportion to their risk and impact. Where an AI system affects an individual, that individual is entitled to know that AI is involved, what role it plays, and how to seek human review. Generative AI outputs visible to external users are disclosed as such.

### 4.4 Fairness

We do not deploy AI that produces systematically unfair outcomes for individuals or groups. Where an AI system makes or substantially influences a decision affecting a protected characteristic, we evaluate disaggregated performance, document residual disparities, and accept them only with documented rationale, mitigations, and an appeal mechanism.

### 4.5 Security and Privacy by Design

Security and privacy are not added at the end. They are designed in from Phase 3 (Design Review). Personal data is processed lawfully, minimally, and with the safeguards required by the applicable regime. AI systems are hardened against adversarial action proportionate to their threat exposure.

### 4.6 Continuous Stewardship

AI systems drift, age, and degrade. The organization commits to ongoing monitoring, periodic re-attestation, incident learning, and controlled retirement. A deployed AI asset is never "done."

---

## 5. Governance Structure and Roles

### 5.1 Three lines of defense

The organization adopts the three-lines model for AI governance:

- **First line** &mdash; Business units, product teams, ML teams, and data teams that propose, build, and operate AI assets. Accountable for primary risk ownership.
- **Second line** &mdash; AI Governance Office, Privacy Office, Information Security, Legal, and (where applicable) Model Risk Management. Accountable for setting standards, challenging the first line, and providing assurance to leadership.
- **Third line** &mdash; Internal Audit. Accountable for independent assurance over the effectiveness of the first and second lines.

### 5.2 AI Governance Board

The **AI Governance Board** is the executive body accountable for AI risk in the organization.

**Composition (minimum).** Chief AI Officer (chair) or equivalent; Chief Information Officer or CTO; Chief Information Security Officer; Chief Privacy Officer / DPO; General Counsel or designee; Chief Risk Officer or designee; a senior representative from each major business unit operating Critical or High tier AI assets; an independent member (an internal officer with no operational AI accountability, or an external advisor) for challenge. Representation MUST be drawn from diverse functional, professional, and personal backgrounds (per NIST GOVERN 3.1 and MAP 1.2).

**Cadence.** Monthly during the first year of the program; quarterly thereafter, with emergency convenings for time-critical proposals or incidents.

**Standing agenda.** Approval of Critical and High tier proposals and material changes; review of incidents and corrective actions; review of program metrics; policy and standard changes; emerging risk horizon scan.

**Authority.** Final approval authority for High and Critical tier deployments. Authority to require additional controls, to upgrade or downgrade a tier with documented rationale, to require independent validation, to halt production assets that have lost compliance, and to escalate to the CEO for executive decisions.

### 5.3 AI Governance Office

The **AI Governance Office** is the second-line operator of the program. It runs the workflow, maintains the taxonomy, maintains the policy, conducts risk scoring, prepares Board materials, runs training, and is the first point of contact for any team with a governance question.

The Office MUST be **independent of any first-line build team**. Reporting line is to the Chief AI Officer or equivalent.

### 5.4 Training requirements

- **All employees** &mdash; baseline AI literacy training annually, covering this policy, intake procedures, and acceptable use.
- **Builders** (engineers, data scientists, ML engineers, product managers building AI) &mdash; role-based training on responsible AI development, security for ML, privacy for ML, the framework's controls, and validation expectations. Required before assignment to an AI build project.
- **Reviewers** (Governance Office, Privacy, Security, MRM staff who review intakes) &mdash; advanced training on the framework's standards, RMF mappings, and common failure modes. Required annually.
- **Board members** &mdash; quarterly briefings on emerging AI risks, regulatory developments, and program metrics.

Training completion is auditable and a precondition for the relevant roles.

### 5.5 Independence and conflict-of-interest

Reviewers and approvers MUST recuse themselves from decisions where they have a conflict of interest (e.g., reviewing an asset their own team built). The Office tracks recusals. For Critical-tier validation, the Independent Validator MUST have no role in the asset's build.

### 5.6 Whistleblower and feedback channels

Any person &mdash; employee, contractor, vendor, customer, or member of the public &mdash; may raise an AI governance concern to the Office through the publicly documented intake. Concerns are triaged, investigated, and tracked to closure. Retaliation against any person raising a concern in good faith is grounds for termination.

### 5.7 Decommissioning authority

Asset retirement is the joint responsibility of the Tech Owner, Product Owner, and Data Owner, with sign-off from the AI Governance Office. Retirement plans MUST address consumer redirection, data deletion or archival per retention, model artifact archival, and sunset of monitoring. The retirement evidence becomes a permanent record of the asset.

---

## 6. Risk Assessment Framework

### 6.1 Four-tier model

Every AI asset MUST be classified into one of four tiers. The tier determines required controls, evidence, monitoring cadence, re-attestation cadence, and approval authority. The tiering rubric is defined in `docs/NIST-AI-RMF-MAPPING.md` §5.

| Tier | Definition | Approval Authority |
|---|---|---|
| **Critical** | Safety-of-life impact, irreversible harm, EU AI Act high-risk, fully automated decisions on protected characteristics, systemic-harm potential. | AI Governance Board + Chief AI Officer; sector regulator notification where required. |
| **High** | Material customer impact, sensitive data, decisions about individuals with human review, regulated medium-risk. | AI Governance Board. |
| **Medium** | Limited customer impact, internal decisioning, operational efficiency. | Business Unit Risk Officer + AI Governance Office. |
| **Low** | No external customer impact, no sensitive data, individual productivity. | Line manager + asset registration. |

### 6.2 Mandatory floors

The following situations create mandatory tier floors that override the composite score:

- **Critical floor** &mdash; safety-of-life impact; EU AI Act high-risk classification under Annex III; fully automated decisions with legal or similarly significant effect on individuals; CBRN-relevant capability.
- **High floor** &mdash; processing of GDPR Article 9 special categories; decisions about employment, credit, housing, insurance, education, or essential public services that affect individuals; deployment to populations including children; cross-border deployment in jurisdictions with mandatory AI conformity requirements.

The Office MAY apply additional floors based on emerging risk; floors are documented in the policy's living appendix.

### 6.3 Tier downgrades

Downgrades from the score-implied tier are rare and MUST be documented with rationale. Downgrades require AI Governance Board approval. Common acceptable grounds: the use case is internal-only, low-volume, demonstrably reversible, with strong human oversight, and outside any mandatory floor.

### 6.4 Authority levels

For each tier, the authority that can approve a deployment is fixed:

| Tier | Approval | Residual Risk Acceptance | Material Change Approval |
|---|---|---|---|
| Critical | Board + CAO | CAO | Board |
| High | Board | Board chair | Office + originally approving body |
| Medium | BU Risk Officer + Office | BU Risk Officer | Office |
| Low | Line manager | Line manager | Asset owner with logged change |

Authority cannot be redelegated below the level shown.

---

## 7. Lifecycle Governance Requirements

The lifecycle is decomposed into the seven phases defined in `framework/governance-workflows/ai-intake-workflow.json`. The following are the policy-level requirements at each phase; phase-by-phase operational steps live in the workflow JSON; per-asset evidence lives in the intake questionnaire and the enablement checklist.

### 7.1 Phase 1 &mdash; Intake & Registration

Every in-scope AI asset MUST be registered before it can progress beyond ideation. Registration creates the inventory record, assigns owners, and classifies the asset under the taxonomy.

### 7.2 Phase 2 &mdash; Risk Assessment & Classification

Every registered asset MUST receive a risk score and tier. The score and tier are reviewed at the cadence in §7.7 and on every material change.

### 7.3 Phase 3 &mdash; Design Review & Control Selection

Every High and Critical tier asset MUST undergo a documented design review involving the Tech Owner, Data Owner, Security, Privacy, and (for regulated model risk) MRM. The output is a control implementation plan. Medium tier assets receive a lightweight design review by the Office. Low tier assets are exempt from design review unless the Office flags a concern.

### 7.4 Human Oversight

Every AI asset that produces an output relied upon for decisions about individuals MUST have a documented human oversight model. The oversight model takes one of three forms:

- **Human-in-the-loop (HITL)** &mdash; the AI proposes; a human reviews and decides before action.
- **Human-on-the-loop (HOTL)** &mdash; the AI acts; a human monitors and can intervene.
- **Human-over-the-loop** &mdash; the AI operates within a defined envelope; humans periodically audit outcomes.

The selected model MUST be appropriate to the consequence and reversibility of the decision. Fully automated decisions affecting protected characteristics or producing legal effects on individuals (per GDPR Article 22 and analogous regimes) MUST default to HITL absent a documented exception approved by the Board.

### 7.5 Disclosure

AI-generated content visible to external users MUST be disclosed as such. Conversational AI surfaces MUST disclose the AI nature of the interaction on first turn. Decisions taken by or with AI assistance affecting an individual MUST disclose the AI role on request, and proactively where required by regulation.

### 7.6 Third-party AI

Third-party AI (vendor APIs, embedded AI in SaaS, fine-tunes of third-party weights) MUST be subject to the same intake and tiering as internally built AI. Procurement contracts MUST include: data processing addenda specifying the vendor's permitted use of organization data; commitments not to train vendor models on organization data without explicit consent; cooperation obligations for incident investigation and audit; transparency on the vendor's own model provenance, training data, evaluation, and content moderation; right to terminate on material governance failure.

### 7.7 Phase 4 &mdash; Build & Validation

Validation rigor scales with tier:

- **Critical** &mdash; full TEVV, disaggregated fairness, adversarial security testing, red-team engagement, independent validation by a party not involved in build.
- **High** &mdash; full TEVV, disaggregated fairness where applicable, adversarial security testing, internal independent review.
- **Medium** &mdash; representative performance evaluation, baseline security testing, peer review.
- **Low** &mdash; functional evaluation, acceptable use acknowledgment.

### 7.8 Phase 5 &mdash; Pre-Deployment Approval

No AI asset enters production without an approval record from the authority level for its tier. Residual risks are documented and accepted at the authority level for the tier. Approval can be conditioned or time-limited.

### 7.9 Phase 6 &mdash; Deployment & Operations

Production rollouts use controlled techniques appropriate to the tier (shadow, canary, staged). Monitoring is live and alerting is routed before user traffic. Runbooks are published with on-call activated.

### 7.10 Phase 7 &mdash; Ongoing Governance & Retirement

Re-attestation cadence by tier: Critical quarterly; High semi-annually; Medium and Low annually. Material changes trigger return to Phase 2. Incidents follow §11.

---

## 8. Special Requirements

### 8.1 High-stakes use cases

A use case is **high-stakes** when its outputs materially affect a person's livelihood, liberty, health, safety, finances, education, housing, or access to essential services. High-stakes use cases MUST:

- Carry a tier floor of at least High.
- Implement disaggregated performance evaluation across relevant demographic dimensions, with documented thresholds for acceptable disparity.
- Provide an appeal mechanism with human review for affected individuals.
- Document the consequence model: what happens when the AI is wrong, who bears the cost, what the path to remedy is.

### 8.2 Protected characteristics

Where an AI system makes or substantially influences a decision involving a protected characteristic (race, ethnicity, color, national origin, sex, gender identity, sexual orientation, religion, age, disability, genetic information, citizenship, marital or familial status, pregnancy, veteran status, or any other category protected by applicable law in any deployment jurisdiction):

- Tier floor of High.
- Fairness evaluation across the protected dimensions, with disparate impact analysis aligned to the controlling legal regime (e.g., four-fifths rule for US employment under Title VII; EU AI Act Article 10 for high-risk; ECOA for credit).
- External or independent internal review of fairness evaluation methodology.
- Documented appeal and override mechanism.
- Periodic re-evaluation of fairness in production.

### 8.3 Appeals and overrides

Affected individuals MUST have a documented, reasonably accessible mechanism to:

1. Understand that AI was involved in the outcome affecting them.
2. Request a human review of the outcome.
3. Receive a substantive response within a defined SLA.

The appeal mechanism is described in the asset's external documentation. The override pathway is exercised by trained staff with authority to reverse the AI outcome.

### 8.4 Generative AI

Generative AI assets MUST additionally:

- Disclose AI-generated content to external recipients.
- Implement content policy alignment proportionate to the deployment surface (red-teaming for jailbreaks, abuse, and unsafe outputs).
- Mitigate hallucination through retrieval grounding, citation, or constraint, particularly for factual or advisory outputs.
- Establish provenance for training data including IP attestation from upstream model providers.
- For agentic systems with tool use: define and enforce an authorized action space; sandbox tool execution; require human-in-the-loop for high-impact actions; provide a kill switch.

### 8.5 Children and other protected populations

AI assets that may be used by, or that may produce outputs affecting, populations that the law specially protects (children, patients, prisoners, students, vulnerable adults) MUST:

- Carry a tier floor of High.
- Identify the applicable specific regime (COPPA, FERPA, HIPAA, mental health regulations, etc.) and conform to it.
- Implement age verification or population gating where required.
- Apply heightened content and interaction safety controls.

---

## 9. Control Categories

This policy organizes controls into six categories. The control implementation plan produced in Phase 3 selects the specific controls from each category appropriate to the asset's tier and subtype.

### 9.1 Data controls

- Lawful basis for processing.
- Data minimization.
- Data quality and labeling controls.
- Provenance tracking for training, evaluation, and grounding data.
- Data residency and cross-border transfer safeguards.
- Retention and deletion per the applicable regime.
- Access controls propagated through training and grounding pipelines.

### 9.2 Model controls

- Model card or equivalent documentation.
- Datasheets for datasets used in training and evaluation.
- Reproducibility: versioned code, data references, hyperparameters, environment.
- Model registry entry with provenance, evaluation results, and approval status.
- Signed model artifacts and supply-chain attestation (SBOM / CycloneDX-ML).
- Drift and performance monitoring.

### 9.3 Privacy controls

- DPIA where personal data is processed.
- Differential privacy or other anonymization where applicable.
- Memorization testing for generative models trained on personal data.
- Data subject rights handling for AI processing (access, rectification, erasure, restriction).
- Cross-border transfer mechanisms.

### 9.4 Security controls

- Threat model covering AI-specific threats (prompt injection, model inversion, evasion, poisoning, theft).
- Authentication and rate limiting on inference endpoints.
- Sandboxing of agentic tool use.
- Adversarial testing aligned to MITRE ATLAS / OWASP LLM Top 10 where applicable.
- Logging sufficient for forensic reconstruction.
- Patch management for AI dependencies and serving infrastructure.

### 9.5 Fairness and accountability controls

- Disaggregated performance metrics where protected characteristics are involved.
- Disparate impact analysis per the applicable legal regime.
- Human oversight model per §7.4.
- Appeal and override mechanism per §8.3.
- Explanation artifacts proportionate to decision impact.

### 9.6 Operational and assurance controls

- Production monitoring with alerting and routing.
- Runbook with rollback, kill switch, and incident response.
- Re-attestation per cadence.
- Audit logging.
- Independent assurance per tier.

---

## 10. Compliance and Audit

### 10.1 Compliance evidence

The framework's artifacts are the compliance evidence. Specifically:

- The asset inventory, current within 30 days, demonstrates GOVERN 1.6.
- Completed intake questionnaires demonstrate MAP 1 and MAP 5.
- Validation reports demonstrate MEASURE 2.
- Approval records demonstrate MANAGE 1.
- Monitoring and re-attestation records demonstrate MANAGE 2 and MANAGE 4.
- The NIST RMF mapping demonstrates alignment to the framework auditors are likely to use.

### 10.2 Audit rights

Internal Audit MAY sample any asset, any artifact, and any process step at any time. Asset Owners MUST produce requested evidence within five business days.

External auditors, contractually authorized regulators, and assessors performing required conformity assessments are granted equivalent access subject to confidentiality safeguards.

### 10.3 Self-assessment

The AI Governance Office performs a semi-annual self-assessment against the audit checklist in `docs/NIST-AI-RMF-MAPPING.md` §7. Findings are tracked and reported to the Board.

### 10.4 Regulatory inquiries

Regulator inquiries about AI assets are routed through Legal, with the AI Governance Office providing the substantive response from the program's evidence base. No employee may provide regulator information about an AI asset without Legal coordination.

---

## 11. Incident Management

### 11.1 Scope

An **AI incident** is any of: model misbehavior with material impact; harm report from a user or affected party; jailbreak or safety-filter bypass producing publishable harm; data leakage attributable to the model or its pipeline; severe performance degradation; control failure (e.g., kill switch did not work).

### 11.2 Severity

- **Sev-1 (Critical)** &mdash; immediate harm or imminent risk; executive notification within one hour; immediate containment (rollback, kill switch, traffic disable); RCA within 30 days; corrective action plan tracked to closure.
- **Sev-2 (High)** &mdash; material impact contained but ongoing; notification within four hours; containment within 24 hours; RCA within 30 days.
- **Sev-3 (Medium)** &mdash; limited impact; notification within one business day; containment within five business days.
- **Sev-4 (Low)** &mdash; quality or minor issues; routine handling.

### 11.3 Procedure

1. **Detect** &mdash; via monitoring, user report, internal report, third-party report.
2. **Triage and classify** &mdash; Tech Owner with Office; severity assigned.
3. **Contain** &mdash; rollback, kill switch, traffic disable, or compensating control.
4. **Communicate** &mdash; per severity, per the communication plan; regulator notification where required (e.g., GDPR 72-hour breach notification, EU AI Act incident reporting).
5. **Investigate** &mdash; root-cause analysis; for Sev-1 and Sev-2, independent of the build team.
6. **Remediate** &mdash; corrective and preventive actions; tracked to closure.
7. **Learn** &mdash; post-incident review; lessons fed into the framework's living guidance and into other potentially affected assets within 90 days.

### 11.4 Third-party incidents

When a third-party AI vendor experiences an incident affecting an asset the organization is exposed to, the exposed asset is treated as if it had the incident, with the third party as a participant. The framework does not delegate accountability to the vendor.

### 11.5 Kill switch

Every Critical and High tier asset MUST have a tested kill switch: a mechanism, exercisable by a named owner without a deploy, that disables the asset's outputs or routes traffic to a fallback. The kill switch is exercised at least annually as a tabletop and at least once in a live drill.

---

## 12. Policy Maintenance

### 12.1 Review cadence

This policy is reviewed annually by the AI Governance Office and approved by the Board. Material regulatory changes, material technology changes (e.g., a categorically new capability), and material incidents trigger ad-hoc reviews.

### 12.2 Versioning

The policy is versioned per semver. Material changes increment the major version; substantive additions increment the minor; corrections and clarifications increment the patch. All versions are retained.

### 12.3 Exceptions and waivers

Exceptions to specific requirements are granted only by the Board, with documented rationale, defined scope, defined duration, and compensating controls. Standing exceptions are not granted. The Office maintains a public (internal) register of active exceptions.

### 12.4 Sunset of legacy

Assets in production at the time this policy is adopted are subject to it. Owners of legacy assets have 180 days from the effective date to register and complete Phase 1 and Phase 2, and 365 days to bring controls into compliance, prioritized by tier. The Office maintains a backfill schedule and reports progress to the Board.

---

## 13. Enforcement

Failure to comply with this policy is a material policy violation. Consequences scale with the violation:

- **Process violation** (e.g., late attestation, missing documentation) &mdash; corrective action, escalation to the asset owner's management, audit finding.
- **Unauthorized deployment** &mdash; immediate de-provisioning of the asset; investigation; disciplinary action up to and including termination depending on the circumstances.
- **Concealment** of material risk or incident &mdash; disciplinary action up to and including termination; referred for further action per the organization's code of conduct.
- **Repeated violation** by an organizational unit &mdash; suspension of that unit's authorization to operate AI assets pending leadership commitment to remediation.

Enforcement actions are documented and reported to the Board.

---

## 14. Glossary

- **Adversarial testing** &mdash; deliberate attempts to elicit unsafe, unintended, or harmful behavior from an AI system, performed during validation and (for high-risk systems) post-deployment.
- **Agentic system** &mdash; an AI system that takes sequential actions toward a goal, typically via tool use, function calling, or planning loops.
- **AI Asset** &mdash; per the taxonomy: any AI model, data asset used for AI, AI system, AI infrastructure, or AI-driven process.
- **AI Governance Board** &mdash; the executive body accountable for AI risk; final authority for High and Critical tier approvals.
- **AI Governance Office** &mdash; the second-line operator of the program; runs the workflow and maintains the framework.
- **AI Incident** &mdash; any of the conditions defined in §11.1.
- **Asset Owner** &mdash; the named individual accountable for an asset; in practice a triad of Tech Owner, Product Owner, and Data Owner.
- **CBRN** &mdash; chemical, biological, radiological, nuclear; capability categories subject to enhanced screening.
- **Composite Risk Score** &mdash; the 0&ndash;100 weighted score combining data sensitivity, use-case criticality, vendor trust, RMF coverage, and trustworthy AI coverage.
- **Control Set** &mdash; the specific controls required for an asset given its tier and subtype.
- **Datasheet** &mdash; structured documentation describing a dataset's motivation, composition, collection, processing, and recommended uses (Gebru et al.).
- **DPIA** &mdash; Data Protection Impact Assessment, required under GDPR Article 35 for high-risk processing.
- **Drift** &mdash; change in the distribution of inputs, outputs, or relationship between them, post-deployment.
- **Fairness Audit** &mdash; structured evaluation of disaggregated performance across relevant demographic dimensions.
- **HITL / HOTL** &mdash; Human-in-the-loop / Human-on-the-loop; oversight modes defined in §7.4.
- **Kill Switch** &mdash; mechanism to disable an AI asset's outputs without a redeploy.
- **Model Card** &mdash; structured documentation describing a model's intended use, performance, limitations, and ethical considerations (Mitchell et al.).
- **NIST AI RMF** &mdash; NIST AI 100-1 Risk Management Framework, the foundational standard this policy aligns to.
- **Protected Characteristic** &mdash; any category enumerated in §8.2.
- **Red Team** &mdash; an authorized team (internal or external) that probes an AI system for vulnerabilities, harmful behaviors, or governance gaps.
- **Residual Risk** &mdash; the risk that remains after planned mitigations; documented and accepted per §6.4.
- **Retention** &mdash; the period for which data, model artifacts, and governance records are kept, per the applicable regime.
- **Re-attestation** &mdash; periodic owner re-confirmation that an asset's documented characteristics and controls remain accurate.
- **Risk Tier** &mdash; Critical, High, Medium, or Low.
- **TEVV** &mdash; Test, Evaluation, Verification, Validation (NIST terminology).
- **Three Lines** &mdash; the three-lines-of-defense model: first-line operators, second-line standard-setters and challengers, third-line independent assurance.
- **Trustworthy AI Characteristics** &mdash; the seven characteristics defined by NIST AI RMF: valid and reliable; safe; secure and resilient; accountable and transparent; explainable and interpretable; privacy-enhanced; fair (harmful bias managed).

---

*This policy is approved by the AI Governance Board and signed by the Chief AI Officer. The current effective version is maintained in this repository; printed copies are uncontrolled.*
