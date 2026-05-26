# Security Policy

The AI Asset Governance Framework ships documentation, structured data (JSON schemas, taxonomies, workflows), and templates. It does not ship executable code. That said, the artifacts in this repository are intended for use inside organizations that handle sensitive data, regulated workloads, and high-stakes decisions &mdash; so defects in the framework can have real downstream consequences.

This document explains what we consider a security defect, how to report one, and what to expect from us.

---

## Table of Contents

- [What we consider a security defect](#what-we-consider-a-security-defect)
- [What is out of scope](#what-is-out-of-scope)
- [How to report a vulnerability](#how-to-report-a-vulnerability)
- [What to include in your report](#what-to-include-in-your-report)
- [Our response process and SLAs](#our-response-process-and-slas)
- [Coordinated disclosure](#coordinated-disclosure)
- [Recognition](#recognition)
- [Reporting AI incidents in your own organization](#reporting-ai-incidents-in-your-own-organization)

---

## What we consider a security defect

For a documentation-and-data framework, "security defects" extend beyond the usual code-vulnerability categories. We treat the following as in scope:

**Governance-bypass defects.** A wording, control gap, or logical inconsistency in the policy, the workflow, or the checklists that, if followed exactly, would allow a high-risk AI asset to reach production without an evidence-backed approval at the appropriate authority level. Example: a checklist item that is only required for Critical tier but covers a risk that also applies at High.

**Risk-tiering errors.** A defect in the tiering rubric (in `docs/NIST-AI-RMF-MAPPING.md` §5 or in `framework/inventory/taxonomy.json`) that would cause a class of assets that should be Critical or High to be scored Medium or Low. Example: a missing mandatory floor for a category that, under EU AI Act Annex III, must be treated as high-risk.

**NIST mapping errors.** A subcategory in `docs/NIST-AI-RMF-MAPPING.md` that misstates a NIST AI RMF requirement, or that claims coverage by a framework artifact that does not actually implement it. Auditors rely on this mapping; an incorrect claim is a control failure.

**Schema defects in `taxonomy.json` or `ai-intake-workflow.json`.** A schema construction that would allow ambiguous, contradictory, or unverifiable inventory records. Example: enum values that overlap in meaning, or required fields that an automation could silently drop.

**Misleading guidance with security implications.** Wording that, read naturally by a practitioner, would lead to weaker security or privacy controls than the relevant regime requires. Example: a suggestion that an LLM application can skip prompt-injection testing because it's "internal-only."

**Confidentiality defects in templates.** A template (questionnaire, checklist, runbook) that, when filled out and stored in a typical configuration, would systematically capture more sensitive data than necessary, or that would direct sensitive data to insufficiently controlled fields.

**Outdated regulatory references.** A citation that points to a regulation, control, or standard that has been materially updated or superseded, where the framework's current wording would now conflict with the binding text.

---

## What is out of scope

The following are not security defects under this policy. Open a regular issue or PR for them.

- Typographical or grammatical errors that do not change meaning.
- Suggestions for additional content (new mappings, new questionnaire sections, additional regulatory regimes).
- Stylistic preferences (Markdown formatting, table layout, link style).
- Personal disagreement with editorial choices that are within the maintainers' design intent.
- Vulnerabilities in third-party tools you happen to use alongside this framework (report those to the tool's maintainer).
- Issues in incidents inside your own organization &mdash; those follow your internal incident-response procedure, not this one (see [Reporting AI incidents in your own organization](#reporting-ai-incidents-in-your-own-organization)).

---

## How to report a vulnerability

**Please do not open a public GitHub issue for a security defect.** Public disclosure before a fix is available exposes downstream adopters to the same defect with no mitigation in hand.

Use one of these private channels instead:

1. **GitHub Private Security Advisory** (preferred). On the repository page, go to **Security → Advisories → New draft security advisory**. This creates a private discussion thread visible only to maintainers and to the reporters you nominate. <https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability>
2. **Email the maintainers** at the address listed on the maintainers' GitHub profiles. Encrypt with PGP if you wish; keys are linked from the same profiles.

Either channel reaches us; the GitHub advisory channel gives us better tooling for coordinated disclosure and CVE assignment if applicable.

If you are reporting on behalf of a customer, regulator, or other third party, please indicate that and confirm you have their authorization to disclose.

---

## What to include in your report

Reports that include the following are triaged fastest:

- **Affected artifact.** File path and, where applicable, line or section reference.
- **Defect type.** One of the categories above, or a short description if it does not fit cleanly.
- **Reproduction.** The specific reading or scenario that exposes the defect. For governance-bypass defects: the path through the policy or workflow that allows the bypass.
- **Impact.** The downstream consequence if the defect is followed in a real adoption. Who is harmed, how, and at what scale.
- **Suggested remediation.** A specific wording change, schema change, or structural change. Optional but appreciated.
- **References.** Citations to the authoritative source (regulation, standard, NIST RMF subcategory) that the framework conflicts with.
- **Disclosure timeline preference.** When (if at all) you intend to publish your own write-up.

---

## Our response process and SLAs

We aim to meet the following timelines from receipt of a complete report:

| Step | SLA |
|---|---|
| Acknowledge receipt | 3 business days |
| Initial triage and severity assessment | 7 business days |
| Plan and communicate the remediation approach | 14 business days |
| Ship the fix in a tagged release | 30&ndash;90 days, depending on severity and scope |
| Publish a security advisory and (where applicable) request a CVE | concurrent with the fix release |

Severity is assessed using the categories above. A governance-bypass defect affecting a Critical-tier scenario is treated with the highest urgency. A documentation clarification with no governance consequence is treated as a normal correction.

If we determine that a report is not a security defect (for example, a stylistic disagreement or an out-of-scope concern), we will say so within the triage window and ask whether you would like us to convert the report into a public issue or PR.

---

## Coordinated disclosure

We support coordinated disclosure. We will work with you on a timeline that gives downstream adopters a reasonable window to apply any required changes before public disclosure. For the document defects this repository concerns itself with, that window is typically 30&ndash;60 days from the fix being available; longer if the defect requires adopters to refile assessments, retrain reviewers, or amend policy artifacts that have been published into their own internal channels.

Where the defect involves an external standard, regulation, or third-party reference, we may coordinate with the relevant standards body or regulator before publishing.

We will credit you in the security advisory unless you ask to remain anonymous.

---

## Recognition

We are a small, primarily volunteer project and cannot offer monetary bounties. We do offer:

- **Public credit** in the security advisory and in the CHANGELOG entry for the release that contains the fix.
- **A "Security Acknowledgments" entry** in `CONTRIBUTORS.md` (added at v1.1).
- **A direct line** to the maintainers for any follow-up questions, future reports, or invitations to review related changes.

If you are a security researcher who would like to develop a long-term relationship with the project &mdash; for example, by reviewing major policy revisions before they ship &mdash; please reach out. We are always glad of additional independent challenge.

---

## Reporting AI incidents in your own organization

This policy covers defects in the framework itself. It does **not** cover AI incidents in your own organization &mdash; for example, a model in your production environment that has misbehaved, a data leak from an LLM application, a fairness failure surfaced in a deployed system, or a vendor AI feature that has caused harm.

For those, follow your own organization's incident-management procedure. If you have adopted this framework as your internal program, that procedure is the one defined in `framework/policies/AI-governance-policy.md` §11. The maintainers of this repository are not a route for your internal incident response.

If, while investigating an incident in your own environment, you discover that the framework's guidance contributed to or failed to prevent the incident &mdash; that is a security defect in the framework, and we want to hear about it through the channels above.

---

*This security policy is maintained alongside the rest of the framework. It is reviewed at every minor or major release, and on any incident or report that suggests the process itself needs to change.*
