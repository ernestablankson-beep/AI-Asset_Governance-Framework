# AI Intake Questionnaire

**Purpose.** This questionnaire is the front door for any proposed AI asset under the AI Asset Governance Framework. It is filled in by the Proposer, reviewed by the AI Governance Office, and becomes the foundational evidence record for the asset's lifecycle.

**How to use.** Complete every section in order. Where a section does not apply, write `N/A` with a brief justification &mdash; do not leave blank. Attach supporting documents as appendices. Submit to the AI Governance Office to initiate Phase 1 of the workflow.

**Time to complete.** First-time submissions typically take 3&ndash;6 hours of focused work. The Office is available for consultation; reach out before the submission, not after.

---

## Form Header

| Field | Value |
|---|---|
| Asset Working Title | _enter_ |
| Submission Date | _YYYY-MM-DD_ |
| Proposer (name, role, email) | _enter_ |
| Executive Sponsor (name, role) | _enter_ |
| Target Deployment Date | _YYYY-MM-DD_ |
| Estimated Tier (Proposer view) | _Critical / High / Medium / Low_ |
| Office Use Only &mdash; Asset ID | _assigned by Office_ |
| Office Use Only &mdash; Received By | _Office reviewer name_ |
| Office Use Only &mdash; Received Date | _YYYY-MM-DD_ |

---

## Section 1 &mdash; System Identification

> Establishes the basic identity and classification of the proposed asset against the framework taxonomy.

**1.1 Asset name (final).** A short, stable name. Cannot be a project codename that will change at launch.
> _enter_

**1.2 One-sentence description.** Plain English, no jargon. What does the asset do?
> _enter_

**1.3 Asset category and subtype** (from `framework/inventory/taxonomy.json`).

- [ ] AI Model &mdash; subtype: _____
- [ ] Data Asset &mdash; subtype: _____
- [ ] AI System &mdash; subtype: _____
- [ ] Infrastructure &mdash; subtype: _____
- [ ] AI Process &mdash; subtype: _____

**1.4 Current deployment stage.**
- [ ] Ideation
- [ ] Exploration / PoC
- [ ] Development
- [ ] Pre-production / Staging
- [ ] Production (legacy backfill)
- [ ] Retired (registering for inventory completeness)

**1.5 Business domain.** Primary domain from the taxonomy:
> _enter_

**1.6 Owners (named individuals, not teams).**
| Role | Name | Email | Manager |
|---|---|---|---|
| Product Owner | | | |
| Tech Owner | | | |
| Data Owner | | | |

**1.7 Predecessor or related assets.** Does this replace, extend, or depend on any asset already in the inventory? Provide asset IDs.
> _enter_

---

## Section 2 &mdash; Business Context

> Why are we building or buying this? What is the value, and what would happen without it?

**2.1 Business problem.** What problem does this address? Be specific about the population, the frequency, and the cost of the current state.
> _enter_

**2.2 Business value.** What measurable outcome will success produce? State both the headline metric and the secondary metrics. Quantify where possible.
> _enter_

**2.3 Sponsor commitment.** How is the Executive Sponsor staking their accountability on the outcome? What does success look like in their KPIs?
> _enter_

**2.4 Strategic alignment.** Which corporate strategic objective(s) does this serve? Cite the objective.
> _enter_

**2.5 Alternatives considered.** What non-AI or simpler-AI alternatives were considered, and why were they rejected? (Per MANAGE 2.1 &mdash; the existence of viable non-AI alternatives is itself relevant evidence.)
> _enter_

**2.6 Cost of doing nothing.** What is the explicit cost to the business and to stakeholders if this asset is not built or procured?
> _enter_

---

## Section 3 &mdash; AI System Description

> Tells the assessor what the thing actually is, technically and architecturally.

**3.1 Build / buy / hybrid.**
- [ ] Built internally
- [ ] Procured from third-party (vendor: ____, product: ____)
- [ ] Hybrid (describe)

**3.2 Model(s).** For each model the asset uses, provide: name, provider/version, modality, parameter count if known, training approach (pre-trained, fine-tuned, RAG over pre-trained).
> _enter_

**3.3 Architecture.** Attach an architecture diagram as Appendix A. Briefly describe the components, the data flow, and the trust boundaries.
> _enter_

**3.4 Tooling and platforms.** Inference platform, ML platform, observability platform, vector database, RAG framework, agent framework. Cite versions for security review.
> _enter_

**3.5 Third-party components.** Enumerate every third-party model, dataset, framework, library, or service that is on the critical path. For each: provider, version, license, country of origin (if known), and provenance attestation status.
> _enter_

**3.6 Where it runs.** Cloud provider(s), region(s), VPC isolation, network egress posture. If data crosses borders, list jurisdictions.
> _enter_

**3.7 Who and what it integrates with.** Upstream data sources, downstream systems, identity providers, authoring tools, observability tools.
> _enter_

---

## Section 4 &mdash; Data Specifications

> The data is often the dominant source of risk. This section is read closely.

**4.1 Training data.** For each training dataset (if the asset is trained or fine-tuned):
| Dataset | Source | Volume | Time range | Lawful basis | License | Provenance attestation |
|---|---|---|---|---|---|---|
| | | | | | | |

**4.2 Evaluation data.** Same structure as 4.1.

**4.3 Grounding / RAG corpus.** Same structure as 4.1; plus index refresh cadence and access-control propagation.

**4.4 Operational inference data.** What data flows through the asset at inference time? Include: what is in the prompt or feature vector, what is logged, retention period, who can access logs.
> _enter_

**4.5 Data sensitivity classification.** Per the taxonomy:
- [ ] Public
- [ ] Internal
- [ ] Confidential
- [ ] Restricted (includes most personal data)
- [ ] Regulated / Special Category (GDPR Art. 9, PHI, CJI, children's data, etc.)

**4.6 Personal data detail.** If any personal data is processed:
- Categories of data subjects: _____
- Categories of personal data: _____
- Lawful basis under GDPR / local privacy law: _____
- Cross-border transfers (jurisdictions, mechanism): _____
- DPIA status: _____ (draft / final / N/A with rationale)

**4.7 Data minimization.** What data is excluded from the asset that could have been included? Why? (Demonstrates the minimization principle.)
> _enter_

**4.8 Data residency and retention.** Where does data live, for how long, and what is the deletion mechanism?
> _enter_

---

## Section 5 &mdash; Intended Use and Decisions

> Defines the asset's purpose and, critically, its boundaries.

**5.1 Intended use.** What is the asset for? Who uses it? Under what circumstances?
> _enter_

**5.2 Beneficiaries.** Who benefits from the asset, and how?
> _enter_

**5.3 Out-of-scope uses.** Enumerate uses the asset is NOT intended for. These become the basis for the acceptable-use disclosure and for monitoring misuse.
> _enter_

**5.4 Decision-making.** Does the asset make or substantially influence decisions about identifiable individuals?
- [ ] No
- [ ] Yes &mdash; about: _____ (employees / customers / applicants / patients / etc.)
- [ ] Yes &mdash; with the following consequences: _____ (livelihood / credit / employment / housing / health / liberty / education / essential services)

**5.5 Automation level.** Is the decision fully automated or human-mediated?
- [ ] Fully automated (no human in the loop)
- [ ] Human-in-the-loop (AI proposes; human decides)
- [ ] Human-on-the-loop (AI acts; human monitors)
- [ ] Human-over-the-loop (AI operates; human audits periodically)

**5.6 Protected characteristics.** Does the asset make or substantially influence a decision involving a protected characteristic (race, ethnicity, sex, gender identity, sexual orientation, religion, age, disability, etc.)?
- [ ] No
- [ ] Yes &mdash; specify which: _____ and the applicable legal regime(s): _____

**5.7 Reversibility.** If the asset is wrong, can the decision be reversed? At what cost to the affected party?
> _enter_

---

## Section 6 &mdash; Data & Privacy

> The privacy module. Read in conjunction with Section 4.

**6.1 Personal data processed.** Restate from §4.6 for the assessor's convenience.
> _enter_

**6.2 Lawful basis.** Per GDPR, CCPA, or applicable regime, what is the lawful basis for each processing activity?
> _enter_

**6.3 Data-subject rights handling.** How does the asset support access, rectification, erasure, restriction, portability, and objection rights specifically as they apply to AI processing?
> _enter_

**6.4 Third-party data.** If any data comes from third parties: what contractual basis, what notice to data subjects, what indemnities?
> _enter_

**6.5 Training-data IP and provenance.** For any pre-trained or fine-tuned model whose training data is not under the organization's control, what provenance attestation does the provider supply? What is the IP indemnity?
> _enter_

**6.6 Memorization and leakage.** What is the risk that the asset's outputs could leak training data? For fine-tunes on sensitive data, what memorization testing has been or will be done?
> _enter_

**6.7 DPIA reference.** If a DPIA is required, where is the current version? Status (draft / final / approved by DPO)?
> _enter_

---

## Section 7 &mdash; Model Performance

> Tells the assessor whether the asset actually works.

**7.1 Performance metrics.** What metrics define "the model is performing acceptably"? Specify both headline (e.g., accuracy, F1, ROUGE, MAUVE, MMLU) and operational (latency, cost-per-request) metrics with target thresholds.
> _enter_

**7.2 Evaluation methodology.** How is the asset evaluated, on what dataset, with what protocol? Is the evaluation reproducible?
> _enter_

**7.3 Disaggregated performance.** For each relevant demographic dimension (where decisions about individuals are involved), what is the performance? What disparities are acceptable, and what is the threshold for unacceptable disparity?
> _enter_

**7.4 Failure modes.** What known failure modes does the model exhibit? Hallucination patterns, common confusions, brittleness conditions, distribution-shift behavior?
> _enter_

**7.5 Operating envelope.** What inputs is the model designed to handle? What is out-of-distribution behavior? How is OOD detected?
> _enter_

**7.6 Baseline comparison.** How does the asset perform against (a) a no-AI baseline, (b) a simpler-AI baseline, (c) the human baseline (if applicable)?
> _enter_

**7.7 Performance over time.** What is the expected drift rate? What is the retraining or refresh cadence?
> _enter_

---

## Section 8 &mdash; Risks and Mitigation

> Where the assessor expects honest engagement with what could go wrong.

**8.1 Risk enumeration.** For each of the four primary risk categories (safety/reliability, security/resilience, privacy/data, fairness/societal), enumerate the top risks specific to this asset. Use a likelihood-impact framing.

| Category | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| Safety/Reliability | | | | |
| Security/Resilience | | | | |
| Privacy/Data | | | | |
| Fairness/Societal | | | | |

**8.2 Impact assessment.** For the top three risks, describe the worst plausible outcome if the mitigation fails. Quantify exposure where possible (number of affected people, financial impact, regulatory exposure).
> _enter_

**8.3 Fairness assessment.** If the asset affects individuals: which dimensions of fairness have been or will be evaluated? What is the methodology? What disparate-impact thresholds will trigger remediation?
> _enter_

**8.4 Security threats.** Threats relevant to this asset's deployment surface. For LLM-based assets, address each relevant item from OWASP LLM Top 10. For agentic assets, address tool-use authorization and sandboxing. For models exposed via inference APIs, address model theft, model inversion, and abuse.
> _enter_

**8.5 Residual risk.** After all mitigations described above, what risk remains? Who will accept that residual risk on the organization's behalf?
> _enter_

**8.6 Risk acceptance.** Sign-off signature lines are in §12.

---

## Section 9 &mdash; Monitoring and Maintenance

> How we know the asset is still doing what it was approved to do.

**9.1 Monitoring plan.** What is monitored in production? Specify input drift, output drift, performance, fairness, safety, security, business outcome.
> _enter_

**9.2 Alerting.** What thresholds trigger an alert? Who is paged? What is the SLA to acknowledge and to resolve?
> _enter_

**9.3 Drift response.** What is the playbook when drift is detected? Refresh, retrain, rollback, freeze new requests?
> _enter_

**9.4 Re-attestation cadence.** What is the planned cadence (Critical: quarterly; High: semi-annually; Medium/Low: annually)?
> _enter_

**9.5 Maintenance ownership.** Who is on-call? Who maintains the model artifact, the data pipeline, the integrations? Holidays and coverage?
> _enter_

**9.6 Retraining strategy.** If retraining is planned: trigger conditions, data refresh approach, validation re-run before deployment, regression testing.
> _enter_

---

## Section 10 &mdash; Governance and Compliance

> The regulatory and policy alignment section.

**10.1 Applicable regulations.** From the taxonomy `regulatory_frameworks` list, which apply? Provide jurisdiction and the specific obligations the asset triggers.
> _enter_

**10.2 EU AI Act classification.** If the asset is or may be deployed in the EU: is it in scope of the AI Act? What classification (prohibited / high-risk Annex III / limited risk / minimal risk)? Provide Annex reference.
> _enter_

**10.3 Sector-specific obligations.** If the asset is in a regulated sector: financial services (SR 11-7 / SS 1/23 / MIFID II); healthcare (HIPAA / FDA SaMD / EU MDR); insurance (state regs / NAIC); employment (Title VII / NYC LL144); credit (FCRA / ECOA).
> _enter_

**10.4 NIST AI RMF coverage.** For each of GOVERN / MAP / MEASURE / MANAGE, what is the asset's coverage status? Reference `docs/NIST-AI-RMF-MAPPING.md`.
> _enter_

**10.5 Trustworthy AI characteristics.** For each of the seven characteristics (valid/reliable; safe; secure/resilient; accountable/transparent; explainable/interpretable; privacy-enhanced; fair), how does the asset address it?
> _enter_

**10.6 Documentation artifacts.** What artifacts will be produced (model card, datasheet, system documentation, user-facing disclosures)? Where will they live?
> _enter_

---

## Section 11 &mdash; Deployment and Operations

> The operational readiness module.

**11.1 Rollout plan.** Shadow / canary / staged / full-cutover. Specify population, duration, and success criteria at each stage.
> _enter_

**11.2 User communication.** How will users be informed of the asset's existence, role, and AI nature? Where are the disclosures? In what languages?
> _enter_

**11.3 Sustainability and resource footprint.** Estimated training compute (GPU-hours), inference cost (per request and projected monthly), estimated emissions (where measurable).
> _enter_

**11.4 Operational runbook.** Has a runbook been drafted? Coverage of: rollback, kill switch, common alerts, escalation tree, known issues.
> _enter_

**11.5 Business continuity.** What is the BCP if the asset is unavailable? Fallback procedure? Tolerable downtime?
> _enter_

**11.6 Cost ownership.** Who pays for compute, model API spend, observability spend? Is cost monitored and capped?
> _enter_

---

## Section 12 &mdash; Escalation and Approval

> The sign-off block. No signatures = no progression to Phase 2.

**12.1 Escalations.** Are there any items above where the Proposer wishes to flag a concern for the Office's attention before Phase 2?
> _enter_

**12.2 Pre-conditions to approval.** Are there any open items that must be resolved before this asset can be reviewed?
> _enter_

**12.3 Proposer attestation.** I attest that the information in this questionnaire is accurate to the best of my knowledge as of the submission date, that I have consulted with the relevant Tech, Product, and Data Owners, and that I will promptly update the Office if material information changes.

> _Proposer signature, date_

**12.4 Owner sign-offs.**

| Role | Name | Signature | Date |
|---|---|---|---|
| Product Owner | | | |
| Tech Owner | | | |
| Data Owner | | | |
| Executive Sponsor | | | |

---

## Appendices Checklist

Attach the following as applicable. Check the box for each item attached or mark N/A.

- [ ] Appendix A &mdash; Architecture diagram
- [ ] Appendix B &mdash; Data flow diagram
- [ ] Appendix C &mdash; Threat model (preliminary, if completed)
- [ ] Appendix D &mdash; DPIA (draft or final)
- [ ] Appendix E &mdash; Vendor due-diligence pack (third-party only)
- [ ] Appendix F &mdash; Model card or datasheet (if existing)
- [ ] Appendix G &mdash; Performance evaluation results to date
- [ ] Appendix H &mdash; Fairness evaluation results to date
- [ ] Appendix I &mdash; Legal opinion on regulatory classification (if obtained)
- [ ] Appendix J &mdash; Existing approvals from other forums (security, privacy, change board)
- [ ] Appendix K &mdash; User-facing disclosure mockups
- [ ] Appendix L &mdash; Runbook draft

---

## Governance Office Notes (do not complete &mdash; for Office use only)

**Triage notes.**
> _Office to complete after STEP-1.4_

**Routing decision.**
- [ ] Proceed to Phase 2
- [ ] Return to Proposer (gaps: _____)
- [ ] Out of scope (rationale: _____)

**Risk scoring (Phase 2).**

| Input | Sub-score (0&ndash;100) | Notes |
|---|---|---|
| Data sensitivity (25%) | | |
| Use-case criticality (20%) | | |
| Vendor / provenance trust (15%) | | |
| NIST RMF coverage gap (25%) | | |
| Trustworthy AI gap (15%) | | |
| **Composite** | | |

**Tier recommendation.**
- [ ] Critical
- [ ] High
- [ ] Medium
- [ ] Low

**Tier override applied?** Yes / No (rationale: _____)

**Required control set:** Reference to control-set document.

**Approval body convened:** Date, members, decision.

---

*Submitting this questionnaire initiates Phase 1 of the framework's workflow. The Office acknowledges receipt within 2 business days and completes triage within 5 business days.*
