# Claude Debug Team

A prompt framework for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that gives you 7 specialized debug agents, a self-improving pattern database, and structured output you can actually act on.

Drop the files into any repo. Run `/setup-debug-team`. Get a QA team that catches more bugs every time it runs.

## Best for / Not for

**Best for**: Teams using Claude Code who want systematic, repeatable debug sweeps with structured findings. Especially strong on web apps with APIs, databases, and frontend components.

**Not for**: CI/CD integration (this runs interactively in Claude Code), non-Claude AI tools, or projects that need real-time monitoring. This is a prompt framework, not a runtime or a testing harness.

## Stack support tiers

| Tier | Stacks | Coverage |
|------|--------|----------|
| **Tier 1** (full) | TypeScript/JavaScript, React, Next.js, Node, PostgreSQL, Supabase, Prisma | Deep patterns, stack-specific rules, comprehensive checklists |
| **Tier 2** (strong) | Python, FastAPI, Django, Flask, SQLAlchemy | Good pattern coverage, stack-specific rules |
| **Tier 3** (basic) | Go, Ruby, Rust, Java, Swift/Kotlin, React Native/Expo, MongoDB, Firebase | Universal patterns apply, fewer stack-specific rules |

The core patterns (IDOR, N+1, orphaned code, field mismatches, etc.) work across all stacks. Stack-specific rules and patterns get deeper at higher tiers.

## The 7 agents

| Agent | What it catches |
|-------|----------------|
| `/debug-api` | Bad HTTP semantics, unvalidated input, missing auth, field name mismatches |
| `/debug-domain` | Business logic bugs, state machine errors, scoring edge cases |
| `/debug-security` | IDOR, fail-open checks, missing encryption, rate limit gaps |
| `/debug-mobile` | RN/Expo lifecycle leaks, async flag timing, cleanup on unmount |
| `/debug-ux` | Dead-end flows, missing loading/error states, double-submit |
| `/debug-db` | N+1 queries, missing indexes, enum drift, nullable mismatches |
| `/debug-ui` | Layout breaks, a11y gaps, dead UI code, contrast issues |

Run them all at once with `/debug`, or individually.

## Structured output

Every finding includes mandatory fields — not just "there's a bug here":

```
- CRITICAL src/app/api/projects/[id]/route.ts:45
  - Description: DELETE endpoint missing ownership check
  - Confidence: HIGH
  - Evidence: no .eq('user_id', session.user.id) filter on delete query
  - How to reproduce: Authenticate as User A, DELETE User B's project
  - Why this matters: Any user can destroy another user's data (IDOR)
  - False-positive risk: LOW
  - Recommended fix shape: Add ownership filter, return 404 if no rows affected
```

**Severity rubric**: CRITICAL (data loss/security breach) > HIGH (affects normal usage) > MEDIUM (edge cases/scale issues) > LOW (code smells/hygiene).

See [`examples/sample-debug-output.md`](examples/sample-debug-output.md) for a full report.

## Setup (60 seconds)

### 1. Copy into your repo

```bash
cp -r .claude/ /path/to/your/repo/.claude/
```

### 2. Run setup

```
/setup-debug-team
```

Detects your stack, generates `CODING-STANDARDS.md` (with severity tiers: MUST/SHOULD/CONTEXT-DEPENDENT), seeds `debug-patterns.md`, and wires `CLAUDE.md`.

### 3. Run your first sweep

```
/debug
```

## Commands

| Command | What it does | Mutates code? |
|---------|-------------|---------------|
| `/debug` | Full sweep — all 7 agents + structural checks + tests | No |
| `/debug-<agent>` | Single agent sweep (e.g., `/debug-security`) | No |
| `/report-bugs "..."` | Classify a missed bug, propose pattern, show candidate matches | No |
| `/apply-bug-pattern` | After reviewing `/report-bugs`, fix bugs and learn the pattern | **Yes** |
| `/setup-debug-team` | One-time bootstrap (stack detection, standards, patterns) | **Yes** (creates files) |

### The report → review → apply workflow

The self-improvement loop is split into two steps to prevent accidental repo churn:

1. **Report**: `/report-bugs "the checkout crashes when cart is empty"` — classifies the bug, proposes a pattern, searches the codebase for similar instances. **No code changes.**

2. **Review**: You review the proposed pattern and candidate matches.

3. **Apply**: `/apply-bug-pattern` — fixes the bug, applies fixes to confirmed matches, adds the pattern to `debug-patterns.md`, re-runs `/debug` to verify.

See [`examples/sample-report-bugs-session.md`](examples/sample-report-bugs-session.md) for a walkthrough.

## How it works

```
                    You find a bug manually
                            |
                            v
                    /report-bugs "..."
                    (classify + propose pattern)
                            |
                            v
                    Review proposed pattern
                    and candidate matches
                            |
                            v
                    /apply-bug-pattern
                    (fix + learn + verify)
                            |
                    +-------+-------+
                    |               |
                    v               v
            Fix the bug     Add pattern to
            + similar       debug-patterns.md
            instances               |
                                    v
                        Next /debug run checks
                        this pattern automatically
                                    |
                                    v
                        System gets smarter
                        (repeat forever)
```

## File structure

```
your-repo/
  .claude/
    commands/
      debug.md               # Coordinator — runs all agents
      debug-api.md            # API routes, validation, contracts
      debug-domain.md         # Business logic, state machines
      debug-security.md       # Auth, encryption, abuse resistance
      debug-mobile.md         # React Native/Expo lifecycle
      debug-ux.md             # User flows, states
      debug-db.md             # Schema, queries, integrity
      debug-ui.md             # Visual implementation, a11y
      report-bugs.md          # Classify + propose (no mutation)
      apply-bug-pattern.md    # Fix + learn (after review)
      setup-debug-team.md     # One-time setup agent
    debug-patterns.md         # Auto-growing pattern database
  CODING-STANDARDS.md         # Project-specific coding rules
  CLAUDE.md                   # Claude Code project instructions
```

## Sample artifacts

The `examples/` directory contains sample outputs so you can see what the system produces:

- [`sample-debug-output.md`](examples/sample-debug-output.md) — Full `/debug` sweep report
- [`sample-report-bugs-session.md`](examples/sample-report-bugs-session.md) — `/report-bugs` classification session
- [`sample-debug-patterns.md`](examples/sample-debug-patterns.md) — A mature `debug-patterns.md` with 15 patterns
- [`sample-CODING-STANDARDS.md`](examples/sample-CODING-STANDARDS.md) — Generated standards with severity tiers

## Customization

### Adding your own agents

Create `.claude/commands/debug-<name>.md` with:
1. Scope (what files/areas to check)
2. "Read first" section pointing to debug-patterns.md and CODING-STANDARDS.md
3. Checklist (8-15 specific things to look for)
4. Report format using the structured output schema (severity, confidence, evidence, fix shape)

Then add it to the table in `debug.md`.

### Adding patterns manually

Edit `.claude/debug-patterns.md` and add entries following the existing format. Each pattern needs a description, a generalizable check, and a fix pattern.

## Limitations

- **Not a CI tool** — runs interactively in Claude Code, not in pipelines
- **No runtime analysis** — reads code statically, doesn't execute your app to find bugs
- **Pattern quality depends on usage** — the system learns from bugs you report; new repos start with only seed patterns
- **Tier 3 stacks get less depth** — universal patterns still apply, but you won't get stack-specific rules for Go, Rust, etc.
- **Agent quality varies** — structured output and severity rubrics improve consistency, but findings should still be reviewed by a human
- **No auto-fix by default** — `/debug` reports only; mutations require explicit `/apply-bug-pattern`

## Roadmap

- [ ] CI-friendly output format (JSON/SARIF) for pipeline integration
- [ ] Pattern sharing marketplace — import community patterns
- [ ] Deeper Tier 2/3 stack coverage
- [ ] Cross-repo pattern sync
- [ ] Confidence calibration based on historical false-positive rates

## License

MIT — see [LICENSE](LICENSE).
