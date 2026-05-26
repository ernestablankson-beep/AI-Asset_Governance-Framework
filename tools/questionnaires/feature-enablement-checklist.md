# Feature Enablement Checklist

**Purpose.** The pre-deployment gate for any AI feature reaching production under the AI Asset Governance Framework. Every item is evidenced (not asserted) and signed off by the named owner. A completed checklist with evidence links is the input to the Phase 5 approval decision.

**How to use.** Work through the phases sequentially. Each item is `[ ]` until evidence exists and the owner has signed. `N/A` is acceptable with a one-line rationale &mdash; do not skip items silently. Required items vary by risk tier; the **Tier** column shows the minimum tier at which each item is mandatory (so a "Medium" item is required for Medium, High, and Critical).

---

## Asset Header

| Field | Value |
|---|---|
| Asset ID | _from inventory_ |
| Asset Name | _enter_ |
| Risk Tier | _Critical / High / Medium / Low_ |
| Subtype | _from taxonomy_ |
| Approved Control Set Reference | _link_ |
| Checklist Started | _YYYY-MM-DD_ |
| Target Launch | _YYYY-MM-DD_ |
| Checklist Owner | _name_ |

---

## Phase 1 &mdash; Requirements and Planning

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 1.1 | Approved intake questionnaire on file | Low | Tech Owner | _link_ | [ ] |
| 1.2 | Risk tier assigned and approved by appropriate authority | Low | AI Gov Office | _link_ | [ ] |
| 1.3 | Control set selected and approved | Low | AI Gov Office | _link_ | [ ] |
| 1.4 | Product requirements documented (user stories, acceptance criteria) | Low | Product Owner | _link_ | [ ] |
| 1.5 | Success metrics defined (headline + operational + governance) with target thresholds | Low | Product Owner | _link_ | [ ] |
| 1.6 | Non-AI baseline performance documented (where applicable) | Medium | Tech Owner | _link_ | [ ] |
| 1.7 | Stakeholder map identified (users, decision subjects, regulators, internal forums) | Medium | Product Owner | _link_ | [ ] |
| 1.8 | Acceptable use boundaries documented and reviewed | Medium | Product Owner | _link_ | [ ] |
| 1.9 | Out-of-scope uses enumerated and monitored | High | Product Owner | _link_ | [ ] |
| 1.10 | Communication plan drafted (internal announce, external disclosure) | Medium | Product Owner | _link_ | [ ] |

**Phase 1 sign-off:** Product Owner _____ Date _____

---

## Phase 2 &mdash; Data and Infrastructure

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 2.1 | Training / fine-tuning data sourced with documented lawful basis and licensing | Low | Data Owner | _link_ | [ ] |
| 2.2 | Evaluation dataset prepared, held out, and not leaked into training | Medium | Tech Owner | _link_ | [ ] |
| 2.3 | Data provenance recorded (sources, time ranges, transformations) | Medium | Data Owner | _link_ | [ ] |
| 2.4 | Datasheet produced per Gebru et al. (or equivalent) | High | Data Owner | _link_ | [ ] |
| 2.5 | Data residency validated against applicable regimes | High | Data Owner | _link_ | [ ] |
| 2.6 | Data minimization applied; excluded fields documented | Medium | Data Owner | _link_ | [ ] |
| 2.7 | Retention policy defined and operationalized (inputs, outputs, logs, artifacts) | Low | Data Owner | _link_ | [ ] |
| 2.8 | Inference infrastructure provisioned with required isolation and access controls | Low | Tech Owner | _link_ | [ ] |
| 2.9 | Authentication and rate limiting on inference endpoints | Medium | Tech Owner | _link_ | [ ] |
| 2.10 | Logging configured with retention sufficient for forensic and regulatory needs | Medium | Tech Owner | _link_ | [ ] |
| 2.11 | Secrets management for any credentials (API keys, model registry, data stores) | Low | Tech Owner | _link_ | [ ] |
| 2.12 | Model registry entry created with provenance metadata | Medium | Tech Owner | _link_ | [ ] |

**Phase 2 sign-off:** Data Owner _____ Tech Owner _____ Date _____

---

## Phase 3 &mdash; Model Validation and Testing

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 3.1 | TEVV plan executed; results documented | Medium | Tech Owner | _link_ | [ ] |
| 3.2 | Performance on held-out test set meets defined thresholds | Low | Tech Owner | _link_ | [ ] |
| 3.3 | Performance on representative shifted inputs (robustness) | High | Tech Owner | _link_ | [ ] |
| 3.4 | Out-of-distribution behavior characterized | Medium | Tech Owner | _link_ | [ ] |
| 3.5 | Latency and throughput meet operational SLOs | Low | Tech Owner | _link_ | [ ] |
| 3.6 | Cost per inference within budgeted envelope | Low | Tech Owner | _link_ | [ ] |
| 3.7 | Disaggregated performance evaluated across relevant demographic dimensions | High | Tech Owner + AI Gov Office | _link_ | [ ] |
| 3.8 | Disparate-impact analysis aligned to controlling legal regime | High | Legal + Tech Owner | _link_ | [ ] |
| 3.9 | Fairness thresholds defined; observed disparities within thresholds (or accepted with rationale) | High | AI Gov Office | _link_ | [ ] |
| 3.10 | Security testing complete (OWASP LLM Top 10 for LLM apps; MITRE ATLAS where applicable) | Medium | Security | _link_ | [ ] |
| 3.11 | Adversarial / red-team engagement (external for Critical, internal for High) | High | Security | _link_ | [ ] |
| 3.12 | For generative AI: hallucination / groundedness evaluation with citation requirements | High | Tech Owner | _link_ | [ ] |
| 3.13 | For agentic AI: tool-use authorization, sandboxing, and bounded action space verified | High | Tech Owner + Security | _link_ | [ ] |
| 3.14 | Memorization / training-data leakage testing (for fine-tunes on sensitive data) | High | Tech Owner + Privacy | _link_ | [ ] |
| 3.15 | Domain-expert review of validation results | High | Domain SME | _link_ | [ ] |
| 3.16 | Independent validation attestation (Critical only) | Critical | Independent Validator | _link_ | [ ] |

**Phase 3 sign-off:** Tech Owner _____ Security _____ AI Gov Office _____ Date _____

---

## Phase 4 &mdash; Documentation and Explainability

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 4.1 | Model card produced per Mitchell et al. (or equivalent) | Medium | Tech Owner | _link_ | [ ] |
| 4.2 | System documentation (architecture, data flow, integrations, dependencies) | Low | Tech Owner | _link_ | [ ] |
| 4.3 | Intended use and out-of-scope use documented and published to users | Medium | Product Owner | _link_ | [ ] |
| 4.4 | Explainability artifacts proportionate to decision impact (feature importance, instance-level explanations, decision rationale templates) | High | Tech Owner | _link_ | [ ] |
| 4.5 | User-facing AI disclosures drafted and reviewed | Medium | Product Owner + Legal | _link_ | [ ] |
| 4.6 | Operational runbook published (rollback, kill switch, alerts, escalation) | Medium | Tech Owner | _link_ | [ ] |
| 4.7 | Model lineage traceable from inventory record → registry → deployed artifact | High | Tech Owner | _link_ | [ ] |
| 4.8 | Change history captured (data versions, code versions, model versions) | Medium | Tech Owner | _link_ | [ ] |
| 4.9 | SBOM / CycloneDX-ML for the model and its critical dependencies | High | Tech Owner + Security | _link_ | [ ] |

**Phase 4 sign-off:** Tech Owner _____ Product Owner _____ Date _____

---

## Phase 5 &mdash; Compliance and Approvals

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 5.1 | DPIA approved (where personal data is processed) | High | Privacy Office | _link_ | [ ] |
| 5.2 | Records of Processing Activities (ROPA) updated | High | Privacy Office | _link_ | [ ] |
| 5.3 | Cross-border transfer mechanism in place (where applicable) | High | Privacy + Legal | _link_ | [ ] |
| 5.4 | Sector-specific compliance evidence (HIPAA, PCI, SR 11-7, etc.) | High | Compliance | _link_ | [ ] |
| 5.5 | EU AI Act conformity assessment complete (where in scope) | Critical | Legal + AI Gov Office | _link_ | [ ] |
| 5.6 | Third-party vendor contractual safeguards verified (DPA, training-data restriction, audit rights) | High | Procurement + Legal | _link_ | [ ] |
| 5.7 | Intellectual property review (training-data IP, output IP, license compatibility) | Medium | Legal | _link_ | [ ] |
| 5.8 | Residual risk register signed at appropriate authority level | Medium | Owners + Approver | _link_ | [ ] |
| 5.9 | Tier-appropriate approval body convened; decision recorded | Low | AI Gov Office | _link_ | [ ] |
| 5.10 | Any approval conditions tracked to closure or in-flight to closure | Medium | Tech Owner | _link_ | [ ] |
| 5.11 | Independent validation attestation on file (Critical only) | Critical | Independent Validator | _link_ | [ ] |
| 5.12 | Regulatory notification submitted (where required: GDPR, sector regulators) | Critical | Legal | _link_ | [ ] |

**Phase 5 sign-off:** AI Governance Board chair _____ Chief AI Officer (Critical) _____ Date _____

---

## Phase 6 &mdash; Operational Readiness

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 6.1 | Monitoring dashboards live (input drift, output drift, performance, fairness, safety, business outcome) | Medium | Tech Owner | _link_ | [ ] |
| 6.2 | Alerting configured with named on-call and SLAs | Medium | Tech Owner | _link_ | [ ] |
| 6.3 | On-call rotation staffed; coverage including holidays validated | Medium | Tech Owner | _link_ | [ ] |
| 6.4 | Runbook tested in tabletop exercise | High | Tech Owner | _link_ | [ ] |
| 6.5 | Kill switch tested end-to-end | High | Tech Owner | _link_ | [ ] |
| 6.6 | Rollback procedure tested | Medium | Tech Owner | _link_ | [ ] |
| 6.7 | Incident playbook in place; team trained | Medium | Tech Owner + AI Gov Office | _link_ | [ ] |
| 6.8 | Human-oversight workflow staffed and trained (where HITL/HOTL applies) | High | Product Owner | _link_ | [ ] |
| 6.9 | Appeal mechanism live and tested (where the asset affects individuals) | High | Product Owner | _link_ | [ ] |
| 6.10 | Cost monitoring with caps and alerts | Medium | Tech Owner | _link_ | [ ] |
| 6.11 | Capacity planning validated against projected load | Medium | Tech Owner | _link_ | [ ] |
| 6.12 | Disaster recovery and BCP procedure in place | High | Tech Owner | _link_ | [ ] |

**Phase 6 sign-off:** Tech Owner _____ Product Owner _____ Date _____

---

## Phase 7 &mdash; Deployment Execution

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 7.1 | Pre-deployment approval record retrieved and verified | Low | Tech Owner | _link_ | [ ] |
| 7.2 | Deployment plan reviewed in change-management forum | Medium | Tech Owner | _link_ | [ ] |
| 7.3 | Rollout stage 1 (shadow / dark launch) executed; metrics reviewed | High | Tech Owner | _link_ | [ ] |
| 7.4 | Rollout stage 2 (canary / limited population) executed; metrics reviewed | High | Tech Owner | _link_ | [ ] |
| 7.5 | Rollout stage 3 (staged / full) executed; metrics reviewed | Medium | Tech Owner | _link_ | [ ] |
| 7.6 | User-facing disclosures live and visible | Medium | Product Owner | _link_ | [ ] |
| 7.7 | Stakeholder communications sent per plan | Medium | Product Owner | _link_ | [ ] |
| 7.8 | Go-live confirmation recorded with timestamp | Low | Product Owner | _link_ | [ ] |
| 7.9 | Inventory record updated to STAGE-PRODUCTION | Low | AI Gov Office | _link_ | [ ] |

**Phase 7 sign-off:** Tech Owner _____ Product Owner _____ Date _____

---

## Phase 8 &mdash; Post-Deployment Monitoring

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 8.1 | First-week dashboard review completed; no critical anomalies | Medium | Tech Owner | _link_ | [ ] |
| 8.2 | First-month performance and fairness review completed | High | Tech Owner + AI Gov Office | _link_ | [ ] |
| 8.3 | Drift baseline established | Medium | Tech Owner | _link_ | [ ] |
| 8.4 | User feedback channel active and triaged | Medium | Product Owner | _link_ | [ ] |
| 8.5 | Incident log started (even if empty) | Low | Tech Owner | _link_ | [ ] |
| 8.6 | Cost actuals vs. plan reviewed | Medium | Tech Owner | _link_ | [ ] |
| 8.7 | Override / appeal rate monitored (for HITL / human-affected systems) | High | Product Owner | _link_ | [ ] |
| 8.8 | Quarterly Board update prepared for Critical assets | Critical | AI Gov Office | _link_ | [ ] |

**Phase 8 sign-off:** Tech Owner _____ AI Gov Office _____ Date _____

---

## Phase 9 &mdash; Ongoing Governance

| # | Item | Tier | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 9.1 | Re-attestation completed on cadence (Critical Q / High semi / Medium-Low annual) | Low | Tech Owner + Product Owner | _link_ | [ ] |
| 9.2 | Material changes triggered re-assessment per Phase 7.4 of the workflow | Medium | AI Gov Office | _link_ | [ ] |
| 9.3 | Annual fairness re-evaluation (for human-affected systems) | High | AI Gov Office | _link_ | [ ] |
| 9.4 | Annual security re-test (for High and Critical) | High | Security | _link_ | [ ] |
| 9.5 | Annual third-party vendor reassessment (where applicable) | High | Procurement + AI Gov Office | _link_ | [ ] |
| 9.6 | Kill switch drill exercised (annual tabletop, periodic live) | High | Tech Owner | _link_ | [ ] |
| 9.7 | Incident learnings reviewed and applied; cross-asset propagation considered | Medium | AI Gov Office | _link_ | [ ] |
| 9.8 | Regulatory horizon scan reviewed; new obligations triaged | Medium | Legal + AI Gov Office | _link_ | [ ] |
| 9.9 | Retirement plan drafted when the asset approaches end of life | Low | Tech Owner | _link_ | [ ] |

**Phase 9 sign-off (recurring):** AI Gov Office _____ Last completed cycle _____

---

## Special Checklists

### S1. Safety-critical systems

Applies to any asset whose failure can cause physical, psychological, or environmental harm.

- [ ] Hazard analysis performed and documented.
- [ ] Failure modes characterized with safe-fail behaviors implemented.
- [ ] Human override always available; override timing meets the hazard analysis.
- [ ] Sensors and effectors validated independently from the model.
- [ ] Documented operating envelope; OOD detection routes to safe mode.
- [ ] Drill plan with named scenarios (annual).
- [ ] Incident reporting to applicable safety regulator considered and documented.

### S2. Fairness-sensitive systems (protected characteristics involved)

Applies to any asset that makes or substantially influences decisions about individuals on dimensions enumerated in policy §8.2.

- [ ] Protected-characteristic dimensions enumerated and justified.
- [ ] Fairness methodology documented (chosen fairness definitions and rationale).
- [ ] Disparate-impact analysis aligned to the controlling legal regime.
- [ ] Disaggregated metrics computed and published in the model card.
- [ ] External or independent internal review of fairness methodology.
- [ ] Appeal mechanism live, with reasonable accessibility and SLA.
- [ ] Periodic re-evaluation cadence committed (at minimum annual).
- [ ] Disparate-impact thresholds defined and breach response prepared.

### S3. Employment-related systems

Applies to assets that participate in hiring, promotion, performance management, compensation, scheduling, or termination decisions.

- [ ] Coverage of applicable jurisdictions confirmed (Title VII, EEOC guidance, NYC Local Law 144 for AEDTs, EU AI Act Annex III, GDPR).
- [ ] Independent bias audit performed (NYC LL144 conformity if NYC employees in scope).
- [ ] Candidate / employee notice and disclosure compliant with applicable regime.
- [ ] Adverse-action procedures preserve human decision authority.
- [ ] Records retained per the employment regulatory regime.
- [ ] Vendor contractual commitments cover audit cooperation and data segregation.

---

## Exception and Waiver

When the asset cannot satisfy a required item by deployment, the owner may request a waiver. Waivers are exceptions to specific items, not blanket exemptions, and are time-bound.

| Field | Value |
|---|---|
| Item waived | _e.g., 3.14 memorization testing_ |
| Reason | _enter_ |
| Compensating control | _enter_ |
| Duration of waiver | _e.g., 90 days from launch_ |
| Required by waiver close | _enter_ |
| Approval authority | _per tier_ |
| Approved by | _name, date_ |

Multiple waivers may be requested; the AI Governance Board reviews cumulative waiver burden as a program risk indicator.

---

## Final Sign-Off (Phase 5 approval input)

By signing below, the owners attest that every required item for the asset's tier is satisfied (or appropriately waived), that the evidence is complete and accurate, and that the asset is ready to enter production.

| Role | Name | Signature | Date |
|---|---|---|---|
| Product Owner | | | |
| Tech Owner | | | |
| Data Owner | | | |
| AI Governance Office | | | |
| Security | | | |
| Privacy | | | |
| Legal (if applicable) | | | |
| AI Governance Board Chair (High / Critical) | | | |
| Chief AI Officer (Critical) | | | |

**Approval decision:**
- [ ] Approved
- [ ] Approved with conditions (conditions listed and tracked)
- [ ] Approved for limited rollout (population: _____ ; full rollout requires further approval)
- [ ] Deferred (pending: _____)
- [ ] Rejected (rationale: _____)

---

*This checklist is the controlled record of the asset's readiness at the point of deployment and the input to Phase 5 of the framework's workflow. Retain for the life of the asset plus the applicable regulatory retention period.*
