# NIST AI RMF Mapping

A crosswalk between the **AI Asset Governance Framework** and the **NIST AI Risk Management Framework 1.0** (NIST AI 100-1, January 2023), the **NIST AI RMF Playbook**, and the **NIST AI RMF Generative AI Profile** (NIST AI 600-1, July 2024).

This document is the bridge between the policy and operational artifacts in this repository and the NIST guidance that internal audit, external assessors, and regulators are likely to use as their evaluation baseline.

---

## Table of Contents

- [1. About the NIST AI RMF](#1-about-the-nist-ai-rmf)
- [2. How to read this mapping](#2-how-to-read-this-mapping)
- [3. The four (plus one) core functions](#3-the-four-plus-one-core-functions)
- [4. Risk categories](#4-risk-categories)
- [5. Risk assessment methodology](#5-risk-assessment-methodology)
- [6. Governance workflow alignment](#6-governance-workflow-alignment)
- [7. Compliance and audit checklist](#7-compliance-and-audit-checklist)
- [8. Generative AI profile considerations](#8-generative-ai-profile-considerations)
- [9. Crosswalk to other frameworks](#9-crosswalk-to-other-frameworks)
- [10. References](#10-references)

---

## 1. About the NIST AI RMF

The National Institute of Standards and Technology (NIST) published the **AI Risk Management Framework (AI RMF) 1.0** in January 2023, in response to a Congressional directive in the National AI Initiative Act of 2020 to develop a voluntary framework for managing risks to individuals, organizations, and society associated with the design, development, deployment, and use of AI systems.

The RMF is **voluntary**, **rights-preserving**, **non-sector-specific**, and **use-case agnostic**. It is intended to be adaptable across the AI lifecycle and across organization sizes. It does not prescribe specific controls; it organizes outcomes that, taken together, constitute trustworthy AI.

The framework is composed of two parts:

1. **Part 1 &mdash; Foundational Information.** Defines AI risk, the audience, characteristics of trustworthy AI systems, and the effectiveness criteria for the framework itself.
2. **Part 2 &mdash; Core and Profiles.** Defines the four Core functions (GOVERN, MAP, MEASURE, MANAGE), their categories and subcategories, and how organizations build Profiles to apply the framework to their context.

The seven **trustworthy AI characteristics** that underpin the RMF are:

1. Valid and Reliable
2. Safe
3. Secure and Resilient
4. Accountable and Transparent
5. Explainable and Interpretable
6. Privacy-Enhanced
7. Fair &mdash; with Harmful Bias Managed

Each control in this framework supports one or more trustworthy characteristics. Each phase of the intake workflow is anchored in at least one Core function.

---

## 2. How to read this mapping

Throughout this document you will see references of the form `GOVERN 1.1`, `MAP 2.3`, `MEASURE 4.2`, `MANAGE 1.4`, etc. These are NIST AI RMF subcategory identifiers. The mapping tables in each section show:

- The **RMF subcategory** (the canonical NIST identifier).
- A **paraphrased intent** (so you do not have to keep flipping back to the source).
- The **framework artifact** in this repository that implements or evidences the subcategory.
- The **governance phase** (1&ndash;7) in which the activity occurs.

A subcategory may be implemented by more than one artifact. An artifact may implement more than one subcategory. This is normal and expected.

Where the framework intentionally **exceeds** the RMF baseline (typical for high-stakes use cases), the table notes that with a `+` symbol. Where the framework **does not yet implement** a subcategory and a future release is planned, the table notes it with a `→ vX.Y`.

---

## 3. The four (plus one) core functions

The RMF Core has four primary functions. We treat **GOVERN** as a foundational function that wraps the other three, which is how NIST describes it as well. The framework artifacts map across all four.

### 3.1 GOVERN

**Purpose.** Cultivate a culture of risk management. The GOVERN function establishes policies, processes, procedures, accountability structures, and risk-tolerance criteria.

| RMF Subcategory | Intent | Framework Artifact | Phase |
|---|---|---|---|
| GOVERN 1.1 | Legal and regulatory requirements involving AI are understood, managed, and documented. | `AI-governance-policy.md` §3 (Scope), §10 (Compliance) | 1, 5, 7 |
| GOVERN 1.2 | Trustworthy AI characteristics are integrated into organizational policies and procedures. | `AI-governance-policy.md` §4 (Principles), §7 (Controls) | All |
| GOVERN 1.3 | Processes are in place to determine the needed level of risk management activities based on the org's risk tolerance. | `AI-governance-policy.md` §6 (Risk Tiers); `ai-intake-questionnaire.md` §8 (Risks) | 2 |
| GOVERN 1.4 | The risk management process and its outcomes are established through transparent policies that are reviewed and updated periodically. | `AI-governance-policy.md` §12 (Policy Maintenance) | 7 |
| GOVERN 1.5 | Ongoing monitoring and periodic review of the risk management process is planned. | `feature-enablement-checklist.md` Phase 9 | 7 |
| GOVERN 1.6 | Mechanisms are in place to inventory AI systems and are resourced according to org risk priority. | `taxonomy.json`; `ai-intake-workflow.json` Phase 1 | 1, 7 |
| GOVERN 1.7 | Processes and procedures are in place for decommissioning and phasing out AI systems safely. | `AI-governance-policy.md` §5.7 (Retirement); `ai-intake-workflow.json` Phase 7 | 7 |
| GOVERN 2.1 | Roles, responsibilities, and lines of communication related to mapping, measuring, and managing AI risks are documented and clear. | `AI-governance-policy.md` §5 (Structure); `ai-intake-workflow.json` `assigned_role` per step | All |
| GOVERN 2.2 | The org's personnel and partners receive AI risk management training. | `AI-governance-policy.md` §5.4 (Training) | Pre-program |
| GOVERN 2.3 | Executive leadership takes responsibility for decisions about risks. | `AI-governance-policy.md` §6 (Authority Levels) | 5 |
| GOVERN 3.1 | Decision-making related to mapping, measuring, and managing AI risks throughout the lifecycle is informed by a diverse team. | `AI-governance-policy.md` §5.2 (AI Governance Board composition) | All |
| GOVERN 3.2 | Policies and procedures are in place to define and differentiate roles and responsibilities for human-AI configurations and oversight of AI systems. | `AI-governance-policy.md` §7.4 (Human Oversight) | 3, 4, 6 |
| GOVERN 4.1 | Organizational policies and practices are in place to foster a critical thinking and safety-first mindset. | `AI-governance-policy.md` §4 (Principles) | All |
| GOVERN 4.2 | Organizational teams document the risks and potential impacts of the AI technology they design, develop, deploy, evaluate, and use. | `ai-intake-questionnaire.md` §8 (Risks & Mitigation) | 2 |
| GOVERN 4.3 | Organizational practices are in place to enable AI testing, identification of incidents, and information sharing. | `AI-governance-policy.md` §11 (Incident Management) | 7 |
| GOVERN 5.1 | Organizational policies and practices are in place to collect, consider, prioritize, and integrate feedback from those external to the team that developed or deployed the AI system. | `AI-governance-policy.md` §11.2 (External feedback channels) | 7 |
| GOVERN 5.2 | Mechanisms are established to enable the team that developed or deployed AI systems to regularly incorporate adjudicated feedback. | `feature-enablement-checklist.md` Phase 9 | 7 |
| GOVERN 6.1 | Policies and procedures are in place that address AI risks associated with third-party entities, including risks of infringement of third-party intellectual property or other rights. | `ai-intake-questionnaire.md` §3 (third-party components); `AI-governance-policy.md` §7.6 (Third-party) | 1, 3 |
| GOVERN 6.2 | Contingency processes are in place to handle failures or incidents in third-party data or AI systems deemed to be high-risk. | `AI-governance-policy.md` §11.3 (Third-party incidents) | 7 |

### 3.2 MAP

**Purpose.** Establish the context to frame risks related to an AI system. The MAP function is about understanding the system, its environment, the people it affects, and what could go wrong.

| RMF Subcategory | Intent | Framework Artifact | Phase |
|---|---|---|---|
| MAP 1.1 | Intended purposes, beneficial uses, context-specific laws, norms, expectations, and prospective settings are understood and documented. | `ai-intake-questionnaire.md` §2 (Business Context), §5 (Intended Use) | 1 |
| MAP 1.2 | Interdisciplinary AI actors, competencies, skills, and capabilities for establishing context reflect demographic diversity and broad domain and user experience expertise. | `AI-governance-policy.md` §5.2 (Board composition) | All |
| MAP 1.3 | The org's mission and relevant goals for the AI technology are understood and documented. | `ai-intake-questionnaire.md` §2 (Business Context) | 1 |
| MAP 1.4 | The business value or context of business use has been clearly defined. | `ai-intake-questionnaire.md` §2.4 (Business value) | 1 |
| MAP 1.5 | Organizational risk tolerances are determined. | `AI-governance-policy.md` §6 (Risk Tiers) | 2 |
| MAP 1.6 | System requirements (e.g., "the system shall respect the privacy of users") are elicited and understood from relevant AI actors. | `ai-intake-questionnaire.md` §5 (Intended Use), §6 (Data & Privacy) | 1, 3 |
| MAP 2.1 | The specific tasks and methods used to implement the tasks that the AI system will support are defined. | `ai-intake-questionnaire.md` §3 (AI System Description) | 1 |
| MAP 2.2 | Information about the AI system's knowledge limits and how outputs may be utilized and overseen by humans is documented. | `ai-intake-questionnaire.md` §7 (Model Performance) | 3, 4 |
| MAP 2.3 | Scientific integrity and TEVV (Test, Evaluation, Verification, Validation) considerations are identified and documented. | `feature-enablement-checklist.md` Phase 3 | 4 |
| MAP 3.1 | Potential benefits of intended AI system functionality and performance are examined and documented. | `ai-intake-questionnaire.md` §2.4, §5.1 | 1, 2 |
| MAP 3.2 | Potential costs, including non-monetary costs, that result from expected or realized AI errors or system functionality are examined and documented. | `ai-intake-questionnaire.md` §8 (Risks); `AI-governance-policy.md` §6 | 2 |
| MAP 3.3 | Targeted application scope is specified and documented based on the system's capability, established context, and AI system categorization. | `ai-intake-questionnaire.md` §5.3 (Out-of-scope uses) | 1 |
| MAP 3.4 | Processes for operator and practitioner proficiency with AI system performance and trustworthiness, and relevant technical standards and certifications are defined, assessed and documented. | `AI-governance-policy.md` §5.4 (Training) | All |
| MAP 3.5 | Processes for human oversight are defined, assessed, and documented in accordance with organizational policies. | `AI-governance-policy.md` §7.4 (Human Oversight); `feature-enablement-checklist.md` Phase 6 | 3, 4, 6 |
| MAP 4.1 | Approaches for mapping AI technology and legal risks of its components &mdash; including third-party software and data &mdash; are in place, followed, and documented. | `ai-intake-questionnaire.md` §3, §6.4 (Third-party data) | 1, 3 |
| MAP 4.2 | Internal risk controls for components of the AI system, including third-party AI technologies, are identified and documented. | `feature-enablement-checklist.md` Phase 5 | 3, 5 |
| MAP 5.1 | Likelihood and magnitude of each identified impact (both potentially beneficial and harmful) based on expected use is identified and documented. | `ai-intake-questionnaire.md` §8.2 (Impact assessment) | 2 |
| MAP 5.2 | Practices and personnel for supporting regular engagement with relevant AI actors and integrating feedback about positive, negative, and unanticipated impacts are in place and documented. | `AI-governance-policy.md` §11.2 | 7 |

### 3.3 MEASURE

**Purpose.** Employ quantitative, qualitative, or mixed-method tools, techniques, and methodologies to analyze, assess, benchmark, and monitor AI risks and related impacts.

| RMF Subcategory | Intent | Framework Artifact | Phase |
|---|---|---|---|
| MEASURE 1.1 | Approaches and metrics for measurement of AI risks enumerated during the MAP function are selected for implementation. | `feature-enablement-checklist.md` Phase 3 (Validation metrics) | 4 |
| MEASURE 1.2 | Appropriateness of AI metrics and effectiveness of existing controls is regularly assessed. | `feature-enablement-checklist.md` Phase 9 | 7 |
| MEASURE 1.3 | Internal experts who did not serve as front-line developers for the system and/or independent assessors are involved in regular assessments and updates. | `AI-governance-policy.md` §5.3 (Independent validation) | 4, 7 |
| MEASURE 2.1 | Test sets, metrics, and details about the tools used during test, evaluation, validation, and verification (TEVV) are documented. | `feature-enablement-checklist.md` Phase 3, Phase 4 | 4 |
| MEASURE 2.2 | Evaluations involving human subjects meet applicable requirements (including human subject protection) and are representative of the relevant population. | `AI-governance-policy.md` §8.2 (Special requirements); `feature-enablement-checklist.md` Phase 3 (Fairness) | 4 |
| MEASURE 2.3 | AI system performance or assurance criteria are measured qualitatively or quantitatively and demonstrated for conditions similar to deployment setting(s). Measures are documented. | `feature-enablement-checklist.md` Phase 3 | 4 |
| MEASURE 2.4 | The functionality and behavior of the AI system and its components &mdash; as identified in the MAP function &mdash; are monitored when in production. | `feature-enablement-checklist.md` Phase 8 (Monitoring) | 6, 7 |
| MEASURE 2.5 | The AI system to be deployed is demonstrated to be valid and reliable. Limitations of the generalizability beyond the conditions under which the technology was developed are documented. | `feature-enablement-checklist.md` Phase 3, Phase 4 | 4, 5 |
| MEASURE 2.6 | The AI system is evaluated regularly for safety risks &mdash; as identified in the MAP function. | `feature-enablement-checklist.md` Phase 8 | 7 |
| MEASURE 2.7 | AI system security and resilience &mdash; as identified in the MAP function &mdash; are evaluated and documented. | `feature-enablement-checklist.md` Phase 3 (Security testing) | 4 |
| MEASURE 2.8 | Risks associated with transparency and accountability &mdash; as identified in the MAP function &mdash; are examined and documented. | `feature-enablement-checklist.md` Phase 4 (Documentation) | 4 |
| MEASURE 2.9 | The AI model is explained, validated, and documented, and AI system output is interpreted within its context &mdash; as identified in the MAP function &mdash; to inform responsible use and governance. | `feature-enablement-checklist.md` Phase 4 (Explainability) | 4 |
| MEASURE 2.10 | Privacy risk of the AI system &mdash; as identified in the MAP function &mdash; is examined and documented. | `ai-intake-questionnaire.md` §6 (Privacy DPIA) | 2, 4 |
| MEASURE 2.11 | Fairness and bias &mdash; as identified in the MAP function &mdash; are evaluated and results are documented. | `feature-enablement-checklist.md` Phase 3 (Fairness testing) | 4 |
| MEASURE 2.12 | Environmental impact and sustainability of AI model training and management activities &mdash; as identified in the MAP function &mdash; are assessed and documented. | `ai-intake-questionnaire.md` §11.3 (Sustainability) → v1.1 | 2 |
| MEASURE 2.13 | Effectiveness of the employed TEVV metrics and processes in the MEASURE function are evaluated and documented. | `feature-enablement-checklist.md` Phase 9 | 7 |
| MEASURE 3.1 | Approaches, personnel, and documentation are in place to regularly identify and track existing, unanticipated, and emergent AI risks based on factors such as intended and actual performance in deployed contexts. | `AI-governance-policy.md` §11; `feature-enablement-checklist.md` Phase 8 | 7 |
| MEASURE 3.2 | Risk tracking approaches are considered for settings where AI risks are difficult to assess using currently available measurement techniques or where metrics are not yet available. | `AI-governance-policy.md` §6.3 (Qualitative tiering) | 2 |
| MEASURE 3.3 | Feedback processes for end users and impacted communities to report problems and appeal system outcomes are established and integrated into AI system evaluation metrics. | `AI-governance-policy.md` §8.3 (Appeals) | 6, 7 |
| MEASURE 4.1 | Measurement approaches for identifying AI risks are connected to deployment context(s) and informed through consultation with domain experts and other end users. | `feature-enablement-checklist.md` Phase 3 (Domain review) | 4 |
| MEASURE 4.2 | Measurement results regarding AI system trustworthiness in deployment context(s) and across the AI lifecycle are informed by input from domain experts and relevant AI actors to validate whether the system is performing consistently as intended. | `feature-enablement-checklist.md` Phase 9 (Periodic re-attestation) | 7 |
| MEASURE 4.3 | Measurable performance improvements or declines based on consultations with relevant AI actors, including affected communities, and field data about context-relevant risks and trustworthiness characteristics are identified and documented. | `feature-enablement-checklist.md` Phase 9 | 7 |

### 3.4 MANAGE

**Purpose.** Allocate risk resources to mapped and measured risks on a regular basis and as defined by the GOVERN function. The MANAGE function is about acting on what MAP and MEASURE surfaced.

| RMF Subcategory | Intent | Framework Artifact | Phase |
|---|---|---|---|
| MANAGE 1.1 | A determination is made as to whether the AI system achieves its intended purposes and stated objectives and whether its development or deployment should proceed. | `feature-enablement-checklist.md` Phase 5 (Go/No-go) | 5 |
| MANAGE 1.2 | Treatment of documented AI risks is prioritized based on impact, likelihood, and available resources or methods. | `AI-governance-policy.md` §6 (Risk Tiers) | 2, 3 |
| MANAGE 1.3 | Responses to the AI risks deemed high priority &mdash; as identified by the MAP function &mdash; including response, recovery, and communication plans for the identified and measured AI risks &mdash; are developed, planned, and documented. | `AI-governance-policy.md` §11 (Incident Management) | 3, 7 |
| MANAGE 1.4 | Negative residual risks (defined as the sum of all unmitigated risks) to both downstream acquirers of AI systems and end users are documented. | `feature-enablement-checklist.md` Phase 5 (Residual risk acceptance) | 5 |
| MANAGE 2.1 | Resources required to manage AI risks are taken into account &mdash; along with viable non-AI alternative systems, approaches, or methods &mdash; to reduce the magnitude or likelihood of potential impacts. | `ai-intake-questionnaire.md` §2.5 (Alternatives considered) | 1, 5 |
| MANAGE 2.2 | Mechanisms are in place and applied to sustain the value of deployed AI systems. | `feature-enablement-checklist.md` Phase 9 | 7 |
| MANAGE 2.3 | Procedures are followed to respond to and recover from a previously unknown risk when it is identified. | `AI-governance-policy.md` §11 (Incident Management) | 7 |
| MANAGE 2.4 | Mechanisms are in place and applied, responsibilities are assigned and understood to supersede, disengage, or deactivate AI systems that demonstrate performance or outcomes inconsistent with intended use. | `AI-governance-policy.md` §11.4 (Kill switch); `feature-enablement-checklist.md` Phase 7 | 6, 7 |
| MANAGE 3.1 | AI risks and benefits from third-party resources are regularly monitored, and risk controls are applied and documented. | `feature-enablement-checklist.md` Phase 9 (Vendor reassessment) | 7 |
| MANAGE 3.2 | Pre-trained models which are used for development are monitored as part of AI system regular monitoring and maintenance. | `feature-enablement-checklist.md` Phase 8 (Drift monitoring) | 7 |
| MANAGE 4.1 | Post-deployment AI system monitoring plans are implemented, including mechanisms for capturing and evaluating input from users and other relevant AI actors, appeal and override, decommissioning, incident response, recovery, and change management. | `feature-enablement-checklist.md` Phase 8, Phase 9 | 6, 7 |
| MANAGE 4.2 | Measurable activities for continual improvements are integrated into AI system updates and include regular engagement with interested parties, including relevant AI actors. | `feature-enablement-checklist.md` Phase 9 | 7 |
| MANAGE 4.3 | Incidents and errors are communicated to relevant AI actors, including affected communities. Processes for tracking, responding to, and recovering from incidents and errors are followed and documented. | `AI-governance-policy.md` §11 | 7 |

---

## 4. Risk categories

The framework groups AI risks into **four primary categories**, each aligned to one or more trustworthy AI characteristics. The categories are the lens through which the intake questionnaire elicits risk evidence, and the lens through which the AI Governance Board scrutinizes proposals.

### 4.1 Safety and reliability risk

**Definition.** The risk that an AI system causes physical, psychological, or environmental harm, or fails to perform reliably under expected operating conditions.

**Trustworthy characteristics covered.** Valid and Reliable, Safe.

**Common manifestations.** Model produces wrong answers with high confidence (hallucination); model degrades silently when input distribution shifts (drift); model fails open under unusual inputs (no graceful degradation); model interacts with safety-critical physical systems (robotics, vehicles, medical devices) without adequate fail-safes.

**Controls.** TEVV (Test, Evaluation, Verification, Validation) per MEASURE 2.1&ndash;2.6; drift monitoring per MANAGE 3.2 / 4.1; human oversight per GOVERN 3.2 and MAP 3.5; documented operating envelope per MAP 2.2.

**Where evidence is captured.** `ai-intake-questionnaire.md` §7 (Model Performance), §9 (Monitoring); `feature-enablement-checklist.md` Phase 3 (Validation), Phase 8 (Monitoring).

### 4.2 Security and resilience risk

**Definition.** The risk that an AI system or its supporting infrastructure is compromised by adversarial action, including model theft, model evasion, model inversion, data poisoning, prompt injection, supply-chain compromise, or denial-of-service.

**Trustworthy characteristics covered.** Secure and Resilient.

**Common manifestations.** Prompt injection in LLM applications; poisoned training data in retrained models; model extraction via query APIs; jailbreaks bypassing safety filters; compromised third-party model weights; lack of authentication on inference endpoints.

**Controls.** Adversarial testing aligned to MITRE ATLAS and OWASP LLM Top 10; secure development lifecycle for ML; signed model artifacts and supply chain attestation (e.g., SLSA, SBOMs); rate limiting and abuse monitoring; sandboxing of agent tool use.

**Where evidence is captured.** `feature-enablement-checklist.md` Phase 3 (Security testing); `ai-intake-questionnaire.md` §8 (Risks & Mitigation).

### 4.3 Privacy and data protection risk

**Definition.** The risk that an AI system, in training or in inference, processes personal data unlawfully or in ways that violate individuals' reasonable expectations.

**Trustworthy characteristics covered.** Privacy-Enhanced.

**Common manifestations.** Training data scraped without lawful basis; personal data leaked through model outputs (memorization); inference logs retaining identifiable inputs; cross-border data transfers without safeguards; lack of data-subject rights mechanisms for AI processing; model trained on data subjects who never consented.

**Controls.** Data Protection Impact Assessment (DPIA) per GDPR Article 35; privacy-by-design per ISO 31700 / NIST PRAM; data minimization in training and inference; differential privacy where applicable; data-subject rights mechanisms; data residency controls.

**Where evidence is captured.** `ai-intake-questionnaire.md` §6 (Data & Privacy); `AI-governance-policy.md` §7.3 (Privacy Controls); cross-references to the org's privacy program.

### 4.4 Fairness, equity, and societal impact risk

**Definition.** The risk that an AI system produces outcomes that are systematically unfair to individuals or groups, including outcomes that disadvantage protected characteristics, that exclude or stereotype, or that produce wider societal harms (concentration of power, labor displacement without mitigation, environmental degradation, erosion of democratic institutions).

**Trustworthy characteristics covered.** Fair (Harmful Bias Managed), Accountable and Transparent, Explainable and Interpretable.

**Common manifestations.** Disparate error rates across demographic groups; proxy discrimination (a non-protected variable correlated with a protected one); feedback loops that amplify historical inequity; opaque decisions affecting livelihood (credit, employment, housing); deployment without appeal mechanisms.

**Controls.** Disaggregated performance metrics by demographic slice; fairness audits per MEASURE 2.11; explainability artifacts proportionate to decision impact per MEASURE 2.9; appeal mechanisms per MEASURE 3.3; disparate-impact analysis aligned to applicable anti-discrimination law (Title VII, ECOA, FHA, EU AI Act Annex III).

**Where evidence is captured.** `ai-intake-questionnaire.md` §5 (Intended Use), §8.3 (Fairness assessment); `feature-enablement-checklist.md` Phase 3 (Fairness checklist), special checklist for protected-characteristic systems.

---

## 5. Risk assessment methodology

The framework's risk assessment combines a **structured questionnaire** with an **inherent-residual scoring model** and a **tiering decision**. The output of the assessment is a risk tier (Critical / High / Medium / Low) and a control set selected from the policy.

### 5.1 Inputs

Five inputs feed the assessment, each captured in a defined section of the intake questionnaire:

| Input | Source | Weight |
|---|---|---|
| **Data sensitivity** | Questionnaire §6 | 25% |
| **Use-case criticality** | Questionnaire §5 | 20% |
| **Vendor / provenance trust** | Questionnaire §3 | 15% |
| **NIST RMF coverage gap** | Assessor evaluation | 25% |
| **Trustworthy AI gap** | Assessor evaluation | 15% |

The first three are self-reported by the proposing team. The latter two are evaluated by the AI Governance Office during Phase 2. Self-reported scores are spot-checked during Phase 3 design review; material misstatement is grounds for rejection and re-submission.

### 5.2 Scoring

Each input produces a **0&ndash;100 sub-score**. The five sub-scores are combined with the weights above into a **composite risk score (0&ndash;100)**. The composite score maps to a tier:

| Composite Score | Tier |
|---|---|
| 75 &ndash; 100 | Critical |
| 50 &ndash; 74 | High |
| 25 &ndash; 49 | Medium |
| 0 &ndash; 24 | Low |

The score is **a recommendation, not a verdict**. The Governance Office may upgrade or downgrade a tier with documented rationale, particularly when:

- The use case touches **protected characteristics** (mandatory floor of High).
- The use case is **safety-critical** or **regulated high-risk** under the EU AI Act (mandatory floor of Critical).
- The use case is **fully internal**, **low-volume**, and **demonstrably reversible** (eligible for downgrade with sign-off).

### 5.3 Re-assessment cadence

Risk is not static. Re-assessment is required:

| Trigger | Cadence / Window |
|---|---|
| Routine re-attestation, Critical tier | Quarterly |
| Routine re-attestation, High tier | Semi-annually |
| Routine re-attestation, Medium tier | Annually |
| Routine re-attestation, Low tier | Annually (lightweight) |
| Model update or retraining | Before deployment |
| Material change in data sources | Before next inference |
| Material change in intended use | Before change goes live |
| Incident at this asset | Within 30 days of root-cause closure |
| Incident at a comparable asset (industry) | Within 90 days |
| Regulatory change | Within the window specified by the regulator |

Re-assessment uses the same questionnaire and produces the same artifacts. The history is retained for the life of the asset plus the statutory retention period for the relevant regulatory regime.

---

## 6. Governance workflow alignment

The seven phases of the intake-to-retirement workflow each anchor to a primary RMF function, with secondary anchors. The mapping is intentional: it ensures that no NIST function is left without an operational home.

| Phase | Primary RMF Function | Secondary RMF Functions | Key Artifacts |
|---|---|---|---|
| 1. Intake & Registration | GOVERN (1.6, 2.1) | MAP (1.1, 1.3) | `ai-intake-questionnaire.md`, `taxonomy.json` |
| 2. Risk Assessment & Classification | MAP (1.5, 5.1) | MEASURE (3.2) | `ai-intake-questionnaire.md` §8, `AI-governance-policy.md` §6 |
| 3. Design Review & Control Selection | MAP (4.1, 4.2) | GOVERN (3.2), MEASURE (2.10) | `AI-governance-policy.md` §7, `feature-enablement-checklist.md` Phases 1&ndash;2 |
| 4. Build & Validation | MEASURE (2.1&ndash;2.11) | MAP (2.3) | `feature-enablement-checklist.md` Phases 3&ndash;4 |
| 5. Pre-Deployment Approval | MANAGE (1.1, 1.4) | GOVERN (2.3) | `feature-enablement-checklist.md` Phase 5 |
| 6. Deployment & Operations | MANAGE (2.4, 4.1) | MEASURE (2.4) | `feature-enablement-checklist.md` Phases 6&ndash;7 |
| 7. Ongoing Governance & Retirement | MANAGE (2.2, 4.1, 4.3) | MEASURE (4.2), GOVERN (1.7) | `feature-enablement-checklist.md` Phases 8&ndash;9, `AI-governance-policy.md` §5.7 |

Auditors reviewing the program can therefore start from any RMF subcategory and arrive at the phase, the artifact, and the evidence record that demonstrates conformance &mdash; or start from any phase and demonstrate which RMF subcategories it implements.

---

## 7. Compliance and audit checklist

Use this checklist when preparing for an internal or external audit, regulator engagement, or board-level governance review. Items are organized by the four primary RMF functions, with practical evidence pointers.

### 7.1 GOVERN audit checklist

- [ ] Current, approved AI Governance Policy (`framework/policies/AI-governance-policy.md`) signed by the CEO, Chief AI Officer, or equivalent.
- [ ] AI Governance Board charter, membership, and meeting minutes for the trailing 12 months.
- [ ] Documented roles and RACI for AI risk management.
- [ ] Evidence of AI risk-management training for in-scope personnel.
- [ ] A populated AI asset inventory derived from `taxonomy.json`, current within 30 days.
- [ ] Retired-asset register demonstrating documented decommissioning.
- [ ] Third-party AI vendor list with current risk assessments.
- [ ] Policy version history with rationale for material changes.

### 7.2 MAP audit checklist

- [ ] Intake questionnaire on file for every asset in the inventory, current to the most recent material change.
- [ ] Documented intended use and out-of-scope uses for each Critical and High-tier asset.
- [ ] DPIAs on file for assets processing personal data.
- [ ] Threat models on file for assets exposed to external users.
- [ ] Stakeholder consultation evidence for assets affecting external populations.

### 7.3 MEASURE audit checklist

- [ ] TEVV plan and results for each Critical and High-tier asset.
- [ ] Fairness evaluation results for assets affecting protected characteristics.
- [ ] Security testing results aligned to MITRE ATLAS / OWASP LLM Top 10 where applicable.
- [ ] Documented model cards and datasheets per the framework's documentation requirements.
- [ ] Production monitoring dashboards with retention sufficient for the regulatory regime.
- [ ] Periodic re-assessment records per §5.3 cadence.

### 7.4 MANAGE audit checklist

- [ ] Documented approval records for every production AI asset.
- [ ] Residual risk acceptance records signed at the appropriate authority level.
- [ ] Incident register with root-cause analyses and corrective actions.
- [ ] Tested rollback / disengagement procedures for Critical and High-tier assets.
- [ ] Change management records for model updates, including pre-deployment re-assessment.
- [ ] Communication records for incidents disclosed to affected parties.

A reviewer should be able to pull a random asset from the inventory and trace it forward through every required artifact for its tier. Inability to do so is itself an audit finding.

---

## 8. Generative AI profile considerations

NIST published the **AI RMF Generative AI Profile (NIST AI 600-1)** in July 2024. The profile identifies twelve risks that are unique to or amplified by generative AI:

1. CBRN information or capabilities
2. Confabulation (hallucination)
3. Dangerous, violent, or hateful content
4. Data privacy
5. Environmental impacts
6. Harmful bias or homogenization
7. Human-AI configuration
8. Information integrity
9. Information security
10. Intellectual property
11. Obscene, degrading, and abusive content
12. Value chain and component integration

The framework's controls cover these risks as follows:

| GenAI Risk | Primary Coverage |
|---|---|
| Confabulation | `feature-enablement-checklist.md` Phase 3 (RAG grounding, citation requirements); `AI-governance-policy.md` §7.4 (Human oversight) |
| Dangerous content / abuse | `feature-enablement-checklist.md` Phase 3 (Red-teaming, content policy alignment) |
| Data privacy | `ai-intake-questionnaire.md` §6 (DPIA); §6.5 (training data provenance) |
| Harmful bias / homogenization | `feature-enablement-checklist.md` Phase 3 (Fairness testing), special checklist for protected characteristics |
| Human-AI configuration | `AI-governance-policy.md` §7.4 (Human-in/on/over-the-loop selection criteria) |
| Information integrity | `AI-governance-policy.md` §7.5 (Disclosure / labeling of AI-generated content) |
| Information security | `feature-enablement-checklist.md` Phase 3 (OWASP LLM Top 10 alignment) |
| Intellectual property | `ai-intake-questionnaire.md` §6.5 (Training data IP attestation); `AI-governance-policy.md` §7.6 (Third-party) |
| Value chain integration | `ai-intake-questionnaire.md` §3 (Third-party components); `AI-governance-policy.md` §7.6 |
| Obscene/abusive content | Content policy alignment (org-specific) |
| Environmental impact | `ai-intake-questionnaire.md` §11.3 (planned for v1.1) |
| CBRN | Out of scope by default; orgs in regulated sectors should add a screening question |

For generative AI assets specifically, the Critical/High tier floor applies whenever the asset:

- Generates content visible to external users without clear AI labeling.
- Is permitted to take autonomous action via tool use, function calling, or agentic loops.
- Can be queried with personal data in the prompt and returns model output incorporating that data.
- Is integrated into a workflow that materially affects a person's livelihood, liberty, or access to essential services.

---

## 9. Crosswalk to other frameworks

The NIST AI RMF deliberately maps to other standards. The framework inherits those mappings and extends them. The high-level crosswalk:

| NIST AI RMF Function | ISO/IEC 42001 Clause | ISO/IEC 23894 Section | EU AI Act Articles | SR 11-7 Section |
|---|---|---|---|---|
| GOVERN | 5 (Leadership), 6 (Planning), 7 (Support) | 5 (Framework) | 16, 17 (QMS) | III (Governance) |
| MAP | 8.2 (Risk assessment) | 6.4 (Risk identification) | 9 (Risk management), 10 (Data) | IV.1 (Use & purpose) |
| MEASURE | 8.3 (Risk treatment), 9 (Performance) | 6.5 (Risk analysis) | 13, 14, 15 (Transparency, oversight, accuracy) | V (Validation) |
| MANAGE | 10 (Improvement) | 6.6 (Risk treatment) | 17 (QMS), 26 (Provider obligations) | VI (Ongoing monitoring) |

A detailed clause-by-clause crosswalk to ISO/IEC 42001 is planned for v1.3 of this framework. A detailed Article-by-Article crosswalk to the EU AI Act is planned for v1.4.

---

## 10. References

**NIST**

- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023. <https://doi.org/10.6028/NIST.AI.100-1>
- NIST AI 600-1, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, July 2024. <https://doi.org/10.6028/NIST.AI.600-1>
- NIST. *AI RMF Playbook* (knowledge base). <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook>
- NIST. *AI RMF Roadmap*. <https://www.nist.gov/itl/ai-risk-management-framework/roadmap-nist-artificial-intelligence-risk-management-framework-ai>

**ISO/IEC**

- ISO/IEC 42001:2023, *Information technology &mdash; Artificial intelligence &mdash; Management system*.
- ISO/IEC 23894:2023, *Information technology &mdash; Artificial intelligence &mdash; Guidance on risk management*.
- ISO/IEC 22989:2022, *Artificial intelligence &mdash; Concepts and terminology*.
- ISO/IEC TR 24028:2020, *Overview of trustworthiness in AI*.

**Regulatory**

- Regulation (EU) 2024/1689 (the EU AI Act).
- OMB Memorandum M-24-10, *Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence*, March 2024.
- Federal Reserve / OCC. *SR 11-7: Guidance on Model Risk Management*, April 2011.

**Adjacent technical references**

- MITRE. *ATLAS &mdash; Adversarial Threat Landscape for AI Systems*. <https://atlas.mitre.org/>
- OWASP. *Top 10 for Large Language Model Applications*. <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- Mitchell, M., et al. *Model Cards for Model Reporting*. FAT* 2019.
- Gebru, T., et al. *Datasheets for Datasets*. Communications of the ACM, 2021.

---

*This mapping document is maintained alongside the rest of the AI Asset Governance Framework. When NIST updates the RMF or publishes a new profile, this document is updated within one minor release cycle.*
