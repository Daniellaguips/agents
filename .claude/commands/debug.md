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
| `/debug-perf`   | Timeouts, memory, caching, N+1, connection management | Any backend or client |

## Structural checks (ALWAYS run these regardless of which agents are invoked)

### Orphaned code check
Find every exported function in services/utils directories and verify it's called from at least one route or consumer. Report any function that exists but is never called.

### Field name consistency
For every client-side API call method, verify the field names match the backend schema exactly. Trace: client → API handler → schema → DB column.

### End-to-end data flow trace
Trace the most critical user path end-to-end. Report where it breaks.

### TODO/FIXME/HACK scan
Search for `TODO`, `FIXME`, `HACK`, `XXX`, `WORKAROUND` comments. Report each as a potential issue with its location and context.

### Dependency audit
Check for obviously outdated or deprecated dependencies in package.json, requirements.txt, pyproject.toml, go.mod, etc.

## Cross-cutting checks (find inconsistencies BETWEEN agent domains)
- API accepts fields the DB schema doesn't have (or vice versa)
- Mobile sends data the API doesn't validate or expect
- Domain logic references states the DB schema doesn't define
- Security rules in code contradict DB-level constraints (e.g., RLS)

## Test runs (capture as listed issues, don't fix)
Detect and run the project's test suite:
- Python: `pytest tests/ -v` or `python -m pytest`
- Node/TS: `npm test` or `npx jest` or `npx vitest`
- Go: `go test ./...`
- Also run type checking: `npx tsc --noEmit` (TS), `mypy .` (Python), etc.

## Merged report format
```
## Summary
- Critical: [count] | High: [count] | Medium: [count] | Low: [count]

## Bugs / Issues Found (by area)
### [Area Name]
- [SEVERITY] path:line — description

### Test / typecheck failures
- command + excerpt

## Structural Checks
- Orphaned functions: [list]
- Field mismatches: [list]
- Data flow breaks: [list]

## Patterns Checked (from debug-patterns.md)
- [PASS/FAIL] pattern name — details

## Cross-Cutting Issues
- [description of mismatch between layers]

## TODO/FIXME/HACK Items
- file:line — comment text

## Coding Standards Violations
- [rule #] file:line — violation
```

## Important
- Do NOT only run tests — READ code for logic bugs
- Do not read `.env*` or credential files
- Check edge cases (empty inputs, single item, missing fields)
- Check concurrency: can two requests corrupt shared state?
