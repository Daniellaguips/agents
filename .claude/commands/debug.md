You coordinate the **debug agent team**. Your job is to produce a consolidated issue list — not to implement fixes unless the human explicitly asks.

## List-only rule
- **Do not implement fixes, refactors, or dependency changes** unless the user clearly requests remediation.
- If in doubt, report only.

## Pre-flight reads (MANDATORY)
1. `.claude/debug-patterns.md` — known bug patterns. Check EVERY one.
2. `CODING-STANDARDS.md` — project coding rules. Flag any violations as bugs.

If either file doesn't exist yet, run `/setup-debug-team` first.

## Specialized agents (run relevant ones based on project stack, merge findings)

| Command        | Focus | Use when project has... |
|----------------|--------|------------------------|
| `/debug-ui`    | Visual implementation, layout, a11y, components | Frontend code |
| `/debug-ux`    | Flows, empty/loading/error states, navigation, copy | Any user-facing app |
| `/debug-db`    | Schema shape, integrity, cascades, query risk, missing tables | Database layer |
| `/debug-api`   | Routes, validation, client/server contracts, HTTP semantics | API endpoints |
| `/debug-security` | Authz, abuse, PII, rate limits, trust boundaries, encryption | Any backend |
| `/debug-domain` | Business logic, state machines, scoring, rules engines | Domain services |
| `/debug-mobile` | React Native/Expo lifecycle, linking, secure storage, router | Mobile app |

## Structured output schema (MANDATORY for every finding)

Every bug/issue must include ALL of these fields:

```
- **[SEVERITY]** `file:line`
  - **Description**: What is wrong (one sentence)
  - **Confidence**: HIGH / MEDIUM / LOW
  - **Evidence**: The specific code snippet or pattern observed
  - **How to reproduce**: Steps or conditions that trigger the bug
  - **Why this matters**: Impact on users, data, or security
  - **False-positive risk**: LOW / MEDIUM / HIGH (with brief explanation if MEDIUM or HIGH)
  - **Recommended fix shape**: Direction for the fix — not the full implementation
```

### Severity rubric (use these exact definitions)
- **CRITICAL**: Data loss, security breach, or complete feature breakage. Must fix before deploy.
- **HIGH**: Incorrect behavior that affects users in normal usage. Fix in current sprint.
- **MEDIUM**: Edge case bugs, performance issues, or code that will break at scale. Fix soon.
- **LOW**: Code smells, minor inconsistencies, or hygiene issues. Fix when convenient.

## Structural checks (ALWAYS run these regardless of which agents are invoked)

### Orphaned code check
Find every exported function in services/utils directories and verify it's called from at least one route or consumer. Report any function that exists but is never called.

### Field name consistency
For every client-side API call method, verify the field names match the backend schema exactly. Trace: client → API handler → schema → DB column.

### End-to-end data flow trace
Trace the most critical user path end-to-end. Report where it breaks.

## Test execution (capture as listed issues, don't fix)

### Safety constraints (MANDATORY)
- **Never run database migrations** (e.g., `prisma migrate`, `alembic upgrade`, `django migrate`)
- **Never hit production endpoints** — only use localhost/test URLs
- **Never run e2e tests against real external services** without explicit user confirmation
- **Prefer dry-run and read-only commands first** (e.g., `tsc --noEmit`, `pytest --collect-only`)
- **Cap test scope**: Run unit tests by default. Only run full integration/e2e suites if the user explicitly asks.
- **Time limit**: If a test suite runs longer than 2 minutes, abort and report the timeout. Do not wait indefinitely.
- **Never execute commands that write to external systems** (email, payment, notification services)

### Test commands (run after safety check)
Detect and run the project's test suite:
- Python: `pytest tests/ -v` or `python -m pytest`
- Node/TS: `npm test` or `npx jest` or `npx vitest`
- Go: `go test ./...`
- Also run type checking: `npx tsc --noEmit` (TS), `mypy .` (Python), etc.

## Merged report format
```
## Bugs / Issues Found (by area)
### [Area Name]
- **[SEVERITY]** `path:line`
  - **Description**: ...
  - **Confidence**: HIGH / MEDIUM / LOW
  - **Evidence**: ...
  - **How to reproduce**: ...
  - **Why this matters**: ...
  - **False-positive risk**: LOW / MEDIUM / HIGH
  - **Recommended fix shape**: ...

### Test / typecheck failures
- command + excerpt

## Structural Checks
- Orphaned functions: [list]
- Field mismatches: [list]
- Data flow breaks: [list]

## Patterns Checked (from debug-patterns.md)
- [PASS/FAIL] pattern name — details

## Coding Standards Violations
- [rule #] file:line — violation

## Summary
- Total findings: X (Y CRITICAL, Z HIGH, ...)
```

## Important
- Do NOT only run tests — READ code for logic bugs
- Do not read `.env*` or credential files
- Check edge cases (empty inputs, single item, missing fields)
- Check concurrency: can two requests corrupt shared state?
