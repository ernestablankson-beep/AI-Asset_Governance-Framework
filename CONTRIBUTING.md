# Contributing to the AI Asset Governance Framework

First &mdash; thank you. This framework gets better every time a practitioner who has lived with real AI governance work spots a gap, fixes a wording, contributes a mapping, or adds a worked example. Contributions of any size are welcome.

This document explains how to contribute, what we expect of contributions, and how the maintainers review and merge changes.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Ways to contribute](#ways-to-contribute)
- [Before you start](#before-you-start)
- [Development process](#development-process)
- [Branching and commits](#branching-and-commits)
- [Pull request process](#pull-request-process)
- [Content standards](#content-standards)
- [Testing requirements](#testing-requirements)
- [Reviewing other contributions](#reviewing-other-contributions)
- [Security disclosures](#security-disclosures)
- [Governance of this project](#governance-of-this-project)
- [Recognition](#recognition)

---

## Code of Conduct

This project follows the **Contributor Covenant 2.1**. In short: be respectful, assume good faith, give and accept feedback gracefully, and remember that we are working on a topic &mdash; AI governance &mdash; where reasonable practitioners can and do disagree. Discussion is welcome; personal attacks are not.

Unacceptable behavior includes harassment, discriminatory language, sustained disruption, doxxing, or any conduct that would not be appropriate in a professional setting. Maintainers may warn, restrict, or ban contributors who violate the code.

To report a violation, contact the maintainers privately (see [Security disclosures](#security-disclosures) for the channel). All reports are handled confidentially.

---

## Ways to contribute

You do not have to be a programmer to contribute meaningfully to this framework. Most of what we ship is words and structured data, both of which benefit enormously from review by practitioners.

**High-leverage contributions**

- **New regulatory or standards mappings.** If you have implemented ISO/IEC 42001, the EU AI Act, SR 11-7, the UK AI Assurance roadmap, Singapore's Model AI Governance Framework, or a sectoral regulation, contribute a crosswalk.
- **Industry-specific worked examples.** Healthcare, financial services, public sector, education, and critical infrastructure each have idiosyncratic needs. A worked example in `docs/examples/<sector>/` accelerates adoption.
- **New questionnaire sections.** If your organization has had to add a question that turned out to be load-bearing, the rest of us probably need it too.
- **Workflow-engine import recipes.** ServiceNow, Jira, Asana, Backstage &mdash; a tested import script for any of these saves the next adopter days of work.
- **Translations.** The policy and the questionnaire in additional languages.

**Smaller, equally welcome contributions**

- Typo and grammar fixes.
- Link updates when standards bodies move URLs.
- Clarifications where current wording is ambiguous.
- Additional entries to the taxonomy (new business domains, new regulatory regimes, new asset subtypes).
- Markdown rendering fixes.
- Updated references and citations.

**Contributions we generally decline**

- Vendor-specific lock-in or product placements masquerading as guidance.
- Removal of standards alignment in favor of a single proprietary framework.
- Politicized commentary unrelated to the technical and procedural substance.
- Changes that lower the floor on responsible-AI controls (e.g., removing fairness testing for high-stakes systems).

---

## Before you start

For anything larger than a typo or a clear bug fix, **open a discussion or an issue first**. We would rather spend ten minutes aligning on direction than reject a PR that took someone a weekend.

Specifically, please open an issue before:

- Restructuring the repository layout.
- Renaming or removing fields from `taxonomy.json` or `ai-intake-workflow.json` (these are schemas other consumers depend on).
- Adding a major new artifact (e.g., a new policy document, a new workflow).
- Changing the risk-tier definitions or the approval-authority mapping.
- Adding a dependency on a runtime or build tool.

For typos, broken links, dead references, factual corrections, or additions to the taxonomy and references &mdash; just send the PR.

---

## Development process

You do not need a build system to contribute. The repository is documentation and JSON. The recommended local setup is:

1. **Fork** the repository on GitHub.
2. **Clone** your fork:
   ```
   git clone https://github.com/<your-user>/AI-Asset_Governance-Framework.git
   cd AI-Asset_Governance-Framework
   ```
3. **Create a branch** off `main`:
   ```
   git checkout -b feat/<short-description>
   ```
4. **Make your changes** with your editor of choice. We recommend an editor with Markdown preview and JSON schema validation.
5. **Validate** locally (see [Testing requirements](#testing-requirements)).
6. **Commit** in small, logical units (see [Branching and commits](#branching-and-commits)).
7. **Push** to your fork and **open a pull request** against `main`.

Optional tooling that makes the experience nicer:

- **markdownlint** (`npm i -g markdownlint-cli`) for Markdown consistency.
- **prettier** for Markdown and JSON formatting.
- **ajv-cli** for JSON Schema validation if you are modifying the workflow or taxonomy schemas.
- A spellchecker plugin for your editor.

---

## Branching and commits

**Branch names** follow the convention `<type>/<short-description>`:

- `feat/` &mdash; new content or features
- `fix/` &mdash; corrections, typos, broken links
- `docs/` &mdash; documentation changes that are not corrections (e.g., new section)
- `refactor/` &mdash; restructuring without changing meaning
- `chore/` &mdash; tooling, dependencies, repository housekeeping

Examples: `feat/iso-42001-mapping`, `fix/broken-nist-link`, `docs/healthcare-example`.

**Commits** follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

<optional body explaining what and why, not how>

<optional footer: refs #123, BREAKING CHANGE: ...>
```

Examples:

- `feat(taxonomy): add ISO/IEC 42001 to regulatory_frameworks`
- `fix(readme): correct quick start step ordering`
- `docs(nist-mapping): add MEASURE 2.7 crosswalk`

Keep commits **small and focused**. A single PR may contain multiple commits, but each commit should make sense on its own. Squash trivial fixups before requesting review.

---

## Pull request process

Every pull request should:

1. **Have a clear title** that summarizes the change in one line.
2. **Have a description** that covers:
   - **What** the change is.
   - **Why** it is needed (link to the issue if there is one).
   - **How** to verify the change (especially for content changes &mdash; tell the reviewer what to read).
   - Any **breaking changes** for downstream consumers.
3. **Be focused.** One logical change per PR. Bundle taxonomy additions and policy clarifications into separate PRs.
4. **Pass CI.** Linting, link checking, and JSON validation must be green.
5. **Be up to date with `main`.** Rebase before requesting review if your branch has fallen behind.
6. **Update the CHANGELOG** if the change is user-visible. New entries go under the `## [Unreleased]` heading.

Once opened, a maintainer will triage within a few business days. Expect at least one round of review for non-trivial changes. The reviewer may ask for substantive edits &mdash; this is normal; do not take it personally. Once approved, a maintainer will merge.

For changes that touch multiple artifacts (e.g., adding a new control category requires updates to the policy, the workflow, the checklist, and the NIST mapping), consider opening a **draft PR** early so reviewers can give directional feedback before you finish all the edits.

---

## Content standards

Because this is a governance framework, **wording matters**. Vague language becomes ambiguous controls, which become unenforceable controls. We apply higher editorial standards than a typical README would warrant.

**Voice and style**

- **Plain English.** Write for an intelligent reader who is not necessarily an AI specialist. Define jargon on first use, or link to the glossary in the policy document.
- **Active voice and present tense** where possible. "The owner reviews the asset quarterly," not "The asset shall be reviewed by the owner on a quarterly basis."
- **Specific and falsifiable.** "Within five business days of intake" is enforceable. "Promptly" is not.
- **Distinguish MUST, SHOULD, and MAY** in the policy in the [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) sense. Use them consistently.
- **No marketing language.** No "world-class," "cutting-edge," "best-of-breed," or "comprehensive solution." We are aiming for an auditor's reading level, not a homepage hero section.

**Structure**

- **Headings are stable.** Other artifacts and external consumers may link to them. If you must rename a heading, leave a forwarding anchor.
- **Tables for comparison, lists for enumeration, prose for explanation.** Pick the right structure for the content.
- **Cross-link** between artifacts using relative paths, so links survive forking.

**Citations**

- Cite the **primary source** (NIST, ISO, the regulation itself), not a secondary commentary.
- Include **publication date or version**. Standards evolve; pin to a version.
- Prefer **stable URLs** (DOIs, archive.org snapshots) over blog posts that may disappear.

**Inclusive language**

- Avoid culturally specific idioms.
- Use gender-neutral phrasing.
- "Allowlist" / "denylist" rather than the older terms.
- "Primary" / "replica" rather than "master" / "slave."

---

## Testing requirements

We "test" content the same way we would test code: by running automated checks before review.

**Required checks (run in CI)**

- **Markdown lint.** `markdownlint '**/*.md'` &mdash; consistent formatting.
- **Link check.** All internal links must resolve; external links should resolve (broken external links produce warnings, not failures, because the web breaks).
- **JSON validation.** `taxonomy.json` and `ai-intake-workflow.json` must parse and conform to their schemas (see `schemas/` once added in v1.2).
- **Spellcheck.** US English by default; the project dictionary lives in `.codespellrc`.

**Recommended checks (run locally before pushing)**

- **Manual read-through.** Read your change aloud. If you stumble, the reader will too.
- **Diff against the previous version.** Make sure your change is minimal &mdash; no accidental whitespace churn, no reformatted unrelated sections.
- **Cross-artifact consistency.** If you added a field to the taxonomy, does the questionnaire still align? If you changed a phase name in the workflow, did you update the policy and the checklist?

**Acceptance criteria for content changes**

A reviewer will not approve a content change unless:

1. The change is internally consistent (no contradiction with other artifacts).
2. The change cites its source if it introduces a new requirement or framework mapping.
3. The change uses MUST/SHOULD/MAY correctly in the policy.
4. The change does not introduce regressions in the NIST mapping (each control item must still trace to an RMF subcategory).

---

## Reviewing other contributions

If you have signed off as a reviewer on a PR, you are part of the quality bar. A few things we ask:

- **Read the entire diff.** Skimming misses ambiguity.
- **Be specific.** "This is unclear" is less useful than "This sentence allows two readings: X or Y. Which did you mean?"
- **Suggest, do not demand.** Use GitHub's suggestion blocks where you can &mdash; it makes the author's life easier.
- **Distinguish blocking from non-blocking comments.** Prefix non-blocking ones with `nit:` so the author knows what is optional.
- **Approve when you are confident.** "Looks fine to me" is not approval; if you are not sure, ask another reviewer to take a look.
- **Be kind.** The author is volunteering their time.

A PR needs at least one maintainer approval to merge. Substantive changes (new artifact, breaking schema change, policy rewrite) need two.

---

## Security disclosures

If you discover that the framework contains a defect that could lead to a governance bypass, weakened control, or misleading guidance &mdash; do not open a public issue. Email the maintainers (channel listed in `SECURITY.md` once added) or use GitHub's private security advisory feature. We will acknowledge within five business days, work with you on a fix, and credit you in the release notes unless you prefer to remain anonymous.

If you are reporting an AI incident inside your own organization, follow your own incident-response process. Do not file it as an issue against this repo.

---

## Governance of this project

The project is maintained by a small group of practitioners. Decision-making is **lazy consensus**: a proposal is accepted unless a maintainer objects within five business days. Disagreements are resolved by discussion; when discussion stalls, the project lead makes a call and records the rationale.

Maintainer status is granted by existing maintainers based on sustained, high-quality contribution. There is no committee and no application form &mdash; if you have been contributing thoughtfully for a few months, expect an invitation.

**Communication channels**

- **GitHub Issues** for bug reports, feature requests, and discussion of specific changes.
- **GitHub Discussions** for open-ended questions and design conversations.
- **Pull Requests** for actual changes.

We do not have a Slack, Discord, or mailing list. Asynchronous and public is the default.

---

## Recognition

Contributors are credited in:

- The Git commit history (kept clean and meaningful via squash-and-rebase merges).
- The release notes for each MINOR or MAJOR release.
- A `CONTRIBUTORS.md` file (added at v1.1).

Co-authored commits are honored &mdash; if a teammate contributed to the work, add a `Co-authored-by:` trailer.

---

Thank you for taking the time to read this far, and thank you in advance for whatever you contribute. The framework is better because you are here.
