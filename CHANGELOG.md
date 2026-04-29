# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-04-29

### Added

- New "What makes an override valuable" subsection in `README.md` (Customization area) describing the two patterns that distinguish a useful override from a mere translation: "deliberate conventions explicitly listed as not-to-flag" and "accepted domain jargon".
- `.claude-plugin/marketplace.json` manifest, enabling marketplace-based installation via `/plugin marketplace add lornova/multimodel-editorial-review`. Cross-marketplace dependency on `openai-codex` is whitelisted.

### Changed

- Mandatory verification pass now also evaluates the orchestrator's filtering decisions: for each rejected finding, the reviewer is asked to confirm or push back with a counter-argument. Disagreements that don't converge are recorded as open questions for human supervision. Methodology budget unchanged (still max 3 reviewer invocations per phase).

## [0.1.0] - 2026-04-27

### Added

- Initial release.
- `editorial-review` skill: methodology for two-phase editorial review of technical prose, with severity scale (blocking / significant / minor), default focus texts in English, filtering criteria, anti-bias rules, mandatory post-patch verification, iteration budget, synthesis format.
- `/multimodel-editorial-review:content <file>` slash command for the content-phase review.
- `/multimodel-editorial-review:style <file>` slash command for the style-phase review.
- `/multimodel-editorial-review:verify <file>` slash command for standalone post-patch verification.
- Override mechanism: project-specific focus texts can be placed in `.claude/multimodel-editorial-review/focus-{content,style,verify}.md` of the user repository.
- Dependency on `openai-codex` plugin for the Codex bridge.
