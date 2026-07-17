# Changelog

All notable changes to CRIT are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses semantic versioning where practical.

## [1.2.1] - 2026-07-17

### Changed

- Renamed the public package from `crit` to **Clarify (CRIT)**; frontmatter `name` is now `clarify-crit`. The underlying method name, `CRIT`, is unchanged.
- Activation now accepts explicit invocation by either `CRIT` or `Clarify`.
- README restructured with a top-of-file Quick Start section.
- README now states the known limitation around invisible-reasoning reliability on smaller or less capable models.
- Repository folder renamed from `crit/` to `clarify-crit/` for consistency with the package name.

### Verified

- Confirmed the existing regression set includes explicit `Conflicted`-state coverage (`state-conflicted-001`); no gap found.

### Notes

- No changes to `SKILL.md` decision logic, activation conditions, routing rules, or reference content in this release — packaging and documentation only.

## [1.2.0] - 2026-07-17

### Added

- Standalone public **CRIT** edition with no companion-skill dependency.
- Direct execution as a first-class outcome when a visible brief would be redundant.
- Explicit `Conflicted` request state.
- `Reuse` as an explicit unknown-routing outcome.
- Research-value threshold to prevent unnecessary retrieval.
- Conversation-level clarification budget.
- Conditional reference-loading rules.
- Creative, urgent, excessive-context, unavailable-tool, and untrusted-file edge cases.
- Public README, contribution guide, MIT licence, regression prompts, and results structure.

### Changed

- Governing principle now targets a correct executable result, not always a visible brief.
- Automatic activation now depends on unresolved material uncertainty rather than complexity alone.
- Internal reasoning is explicitly non-visible by default.
- Answer choices use the smallest meaningful set rather than a fixed menu.
- Runtime evaluation material has moved outside the skill package into `tests/`.
- Visible framing is permitted only when it communicates a blocker, assumption, status, limitation, or next action.

### Removed

- Companion-capability recommendations and orchestration behaviour from the standalone edition.
- Runtime instruction to consult all reference files.
- Requirement to display a brief before every refinement-plus-execution task.

## [1.1.0] - 2026-07-17

### Added

- Request states: Clear, Ambiguous, Incomplete, and Undefined.
- Unknown routing: Ask, Research, Default, and Ignore.
- Internal material-divergence test.
- Runtime quality gate.
- Modular response patterns, examples, failure modes, and evaluation tests.

### Changed

- Main skill file compressed substantially from the original version.
- Complete context mapping moved out of visible output by default.
- Questions reduced and prioritised around material uncertainty.
- Companion capability recommendations reduced to one only when useful and available.

## [1.0.0] - 2026-07-17

### Added

- Initial CRIT framework using Context, Role, Interview, and Task.
- Quick, Standard, and Deep modes.
- Portable execution brief structure.
- Critical and improvement-question distinction.
