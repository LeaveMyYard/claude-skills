# Changelog

Versions are git tags (`vX.Y.Z`) on this repo, covering all skills together.
Minor: rule or behaviour changes. Patch: wording only.

## v1.3.1 — 2026-12-24

- `cartoon-hands`: table of contents in the full guide.

## v1.3.0 — 2026-12-24

- New `gamedev/` folder: `character-model-quality`, `cartoon-hands`,
  `character-shading`, `character-animation`, `cutscene-animation` and
  `cutscene-review`.

## v1.2.0 — 2026-12-11

- `conductor`: picks a shape up front (solo, team, or lanes) from the size and
  spread of the work and states why; moves up a shape when the work outgrows it.
  "Coordinate, never implement" applies in team and lanes only.

## v1.1.0 — 2026-12-11

Prompt audit against Claude Opus 5.5.

- `brief`: "fit on one screen" replaces the 15/25-line caps.
- `review-cycle`: every agent (authors, reviewers, lane lead) runs on `opus`;
  dropped the dated model-history note and the ten-line cap on agent reports.
- `conductor`: lanes are examples, split by kind of work, dependency and the
  context each part needs; all agents default to `opus`.

## v1.0.0

State before versioning (commit 22e9a2c).
