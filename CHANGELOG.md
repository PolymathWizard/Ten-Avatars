# Changelog

All notable changes to this repository are documented here. The format follows
Keep a Changelog conventions; canonical specification versions are tracked
per document.

## [1.2.0] - 2026-08-11

### Added

- Ten illustrated avatar cards in `docs/assets/avatars/`, generated from the
  series-locked imagery prompts: numbered 01 ENVISION through 10 DECIDE.
- README gallery: all ten cards with short helps-with descriptions and links
  to each avatar page.
- Each avatar page now opens with its card.

## [1.1.0] - 2026-08-11

### Changed

- Repository reflavored to **The Ten Avatars**, the working nickname of the
  BHIL Advisory Stack: `docs/seats/` renamed to `docs/avatars/`, avatar
  vocabulary adopted across all derived documentation, README and site
  identity rewritten. Canonical specifications remain verbatim and retain
  "seat"; the glossary records the equivalence.
- Repository renamed `BHIL-Advisory-Stack` to `BHIL-Ten-Avatars`; all
  self-references and publishing configuration updated.

### Added

- **AgentTeam-Tournament integration**: `docs/tournament/integration.md`
  (the Avatar-Tournament Concordance: phase-to-avatar mapping, post-tournament
  avatar gates, jurisdiction rules) and `docs/tournament/avatar-postures.md`
  (the Avatar Trio: Builder / Far-Seer / Breaker, with rubric guidance).
- `integrations/agentteam-tournament/`: machine-readable `avatar-map.yaml`,
  drop-in `postures-avatar-trio.md`, and wiring instructions.
- Glossary and FAQ entries covering avatars, the tournament, the blind judge
  jurisdiction line, and the scorecard-is-not-the-stamp rule.

## [1.0.0] - 2026-08-04

### Added

- Repository ecosystem built from the eleven canonical BHIL Advisory Stack
  specifications via the Document Deconstruction & GitHub Publishing pipeline.
- Canonical specs preserved verbatim in `docs/specs/`:
  Advisory Stack Overview v1.0, MIMIR v1.0, HUGINN v1.0, MARGIN v1.0,
  DAEDALUS v1.0, FORGE v1.1, WINTERMUTE v1.0, VOIGHT-KAMPFF v1.0,
  TACHIKOMA v1.0, LOKI v1.0, TESLA v1.0.
- Derived documentation: architecture (overview, shared law, two skins,
  evidence tiers, commercial rationale), ten seat pages, framework pages
  (FORGE, MARGIN, candidate queue), invocation router, FAQ, glossary,
  deployment chooser.
- Contribution infrastructure: three issue forms, PR template, CONTRIBUTING.
- Publishing pipeline: MkDocs Material configuration, quality-gate and
  publish workflows.
- Dual licensing (MIT code, CC BY 4.0 content) and third-party name notices.
