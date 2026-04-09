# Changelog

All notable changes to this project will be documented in this file.

## [0.2.0] - 2025-06-01

### Added
- **Structured output schema**: All agents now report with mandatory severity, confidence, evidence, false-positive risk, and recommended fix shape fields.
- **Severity rubric**: CRITICAL / HIGH / MEDIUM / LOW with exact definitions across all agents.
- **Security finding classification**: Code smell, likely vulnerability, and confirmed exploitable categories in the security agent.
- **`/apply-bug-pattern` command**: New command that performs code mutation and pattern learning after user review. Previously this was bundled into `/report-bugs`.
- **Safety constraints for test execution**: Hard rules against running migrations, hitting production endpoints, or executing unbounded test suites.
- **Stack support tiers**: Explicit Tier 1 / Tier 2 / Tier 3 classification for language and framework support.
- **Severity tiers on coding standards**: MUST / SHOULD / CONTEXT-DEPENDENT classification with exception allowances.
- **Example artifacts**: Sample `/debug` output, `/report-bugs` session, `debug-patterns.md`, and `CODING-STANDARDS.md` in the `examples/` directory.
- `LICENSE` (MIT)
- `CONTRIBUTING.md`
- `CHANGELOG.md`

### Changed
- **`/report-bugs` is now report-only**: Classifies bugs, proposes patterns, and shows candidate matches — but does NOT mutate code or update pattern files. Use `/apply-bug-pattern` after review.
- **README restructured**: Value prop, best-for/not-for section, stack support tiers, sample output links, limitations, and roadmap.
- **Universal coding standards** now use severity tiers instead of absolute rules. Exceptions are allowed with justification for SHOULD and CONTEXT-DEPENDENT rules.
- **Product positioning**: Explicitly framed as a "prompt framework for Claude Code" rather than a standalone tool.

## [0.1.0] - 2025-05-15

### Added
- Initial release: 7 specialized debug agents, coordinator, self-improvement loop, and bootstrap setup.
- `/debug` coordinator command.
- `/debug-api`, `/debug-db`, `/debug-domain`, `/debug-mobile`, `/debug-security`, `/debug-ui`, `/debug-ux` specialized agents.
- `/report-bugs` self-improvement command.
- `/setup-debug-team` bootstrap command.
- `README.md` with setup instructions and architecture overview.
