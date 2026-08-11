# Contributing

This repository is the published ecosystem for the BHIL Advisory Stack. Corrections, questions, and suggestions are welcome. Content changes to locked material follow the stack's own law: canonical specifications are the source of truth, and locked names are locked.

## Reporting an Error

Use the **Correction** issue form. Name the page, quote the error, and state the suggested correction with a source where one exists. Corrections to canonical specs in `docs/specs/` are treated as errata: the spec is amended only at a version bump, so accepted corrections land first in the derived documentation with a note.

## Asking a Question

Use the **Question** issue form for anything the [FAQ](docs/support/faq.md) and [Glossary](docs/support/glossary.md) do not answer. Tell us what you already checked so answers can go straight to the gap.

## Suggesting Content

Use the **Suggestion** issue form. State the addition, the rationale, and where in the structure it belongs. Suggestions that touch naming go to the batch-lock queue, not directly into the register.

## Contributing Tournament Material

Avatar-register posture trios and rubric guidance for the
[AgentTeam-Tournament](https://github.com/PolymathWizard/AgentTeam-Tournament)
integration are welcome here (`docs/tournament/` and
`integrations/agentteam-tournament/`). Contributions to the tournament harness
itself belong in its own repository.

## Submitting a Pull Request

1. Branch from `main`, make the change, open a PR using the template.
2. Derived documentation (`docs/architecture/`, `docs/seats/`, `docs/frameworks/`, `docs/support/`) may be edited directly.
3. Canonical specifications (`docs/specs/`) change only with a version bump and maintainer approval.
4. Every docs page keeps its YAML frontmatter. Internal links are relative and must resolve; the quality gate checks them.
5. Match the voice protocol: compressed declaratives, no em-dashes, no inspirational endings.

If you have no GitHub experience: every page on the published site has an edit link that opens GitHub's web editor. Make the change there and the PR is created for you.

## Review Process

Maintainer review applies the same standards as the stack itself: provenance or silence, evidence tiers on factual claims, and dismissal is final (a declined suggestion is logged and not re-litigated).

## Licensing of Contributions

By contributing you agree your contributions are licensed under the repository's licenses: MIT for code and configuration, CC BY 4.0 for written content.
