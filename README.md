# Claude Debug Team

A self-improving team of 7 AI debug agents for Claude Code. Drop into any repo, run `/setup-debug-team`, and get an automated QA team that gets smarter every time it misses a bug.

## What is this?

7 specialized debug agents that run in parallel to find bugs in your codebase:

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

## The self-improving loop

This is the key differentiator. When you find a bug the debug team missed:

```
/report-bugs "the checkout crashes when the cart is empty"
```

This does 4 things:
1. Fixes the specific bug
2. Generalizes it into a pattern ("array operation without empty-check")
3. Searches the entire codebase for other instances of the same pattern
4. Adds the pattern to `debug-patterns.md` so `/debug` catches it forever

Your `debug-patterns.md` starts with 10-15 seed patterns and **grows automatically**. After a few weeks of use, you'll have 50+ patterns specific to YOUR codebase and YOUR team's blind spots.

## Build Inclusion Manifest

Fixes often disappear because "implemented on a branch" is not the same as "included in the build." Before a TestFlight build, production deploy, release tag, or any rebuild where people expect specific fixes, create a Build Inclusion Manifest and verify each item against the exact candidate ref.

Use this table in release notes, handoffs, PR descriptions, or build logs:

| Expected change | Issue / PR | Required commit or merge commit | Intended state | Proof command | Result |
|-----------------|------------|----------------------------------|----------------|---------------|--------|
| Checkout empty-cart crash fixed | BUG-123 / PR #45 | `abc1234` | `IN` | `git merge-base --is-ancestor abc1234 <candidate-ref>` | pass |
| New onboarding screen | PR #46 | `def5678` | `EXPLICITLY DEFERRED` | n/a | deferred to next build |

Allowed states:
- `IN` — the candidate ref must contain the required commit or PR merge commit.
- `EXPLICITLY DEFERRED` — intentionally not in this build, with owner and next target.
- `SUPERSEDED` — replaced by a newer commit/PR, with that replacement listed.
- `NOT APPLICABLE` — the change does not apply to this build target.

For every `IN` row, prove ancestry with the real candidate ref, for example:

```bash
git fetch origin
git merge-base --is-ancestor <required-sha> <candidate-ref>
```

Only mark the item shipped after the command passes and the uploaded artifact or deploy log points at that same candidate ref.

## Setup (2 minutes)

### 1. Copy the files into your repo

```bash
# From this directory
cp -r .claude/ /path/to/your/repo/.claude/
```

### 2. Run the setup agent

Open Claude Code in your repo and run:

```
/setup-debug-team
```

This will:
- Detect your tech stack (Python, TS, Go, React Native, etc.)
- Generate `CODING-STANDARDS.md` customized to your stack
- Seed `debug-patterns.md` with starter patterns + stack-specific ones
- Wire `CLAUDE.md` so Claude always reads your standards before coding

### 3. Run your first debug sweep

```
/debug
```

You'll get a consolidated report of every bug found, grouped by area and severity.

## Usage

### Full sweep (recommended)
```
/debug
```
Runs all 7 agents, structural checks, and test suites. Reports only — doesn't auto-fix.

### Single agent
```
/debug-security
```
Run one agent when you want to focus on a specific area.

### Report a missed bug
```
/report-bugs "description of what you found"
```
Teaches the system. This is how it gets smarter.

### Fix bugs after a sweep
After reviewing the `/debug` report, tell Claude:
```
"implement fixes"
```
It will fix the reported issues, run tests, and commit.

### Verify a build or deploy
Before a rebuild or deploy, tell Claude:
```
"make a Build Inclusion Manifest for this candidate ref"
```
It will list each expected fix or feature, classify it as `IN`, `EXPLICITLY DEFERRED`, `SUPERSEDED`, or `NOT APPLICABLE`, and run ancestry checks for every item that must ship.

## How it works

```
                    You find a bug manually
                            |
                            v
                    /report-bugs "..."
                            |
                    +-------+-------+
                    |               |
                    v               v
            Fix the bug     Add pattern to
                         debug-patterns.md
                                |
                                v
                    Next /debug run checks
                    this pattern automatically
                                |
                                v
                    Catches this bug class
                    across entire codebase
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
      debug.md              # Coordinator — runs all agents
      debug-api.md           # API routes, validation, contracts
      debug-domain.md        # Business logic, state machines
      debug-security.md      # Auth, encryption, abuse resistance
      debug-mobile.md        # React Native/Expo lifecycle
      debug-ux.md            # User flows, states
      debug-db.md            # Schema, queries, integrity
      debug-ui.md            # Visual implementation, a11y
      report-bugs.md         # Self-improvement feedback loop
      setup-debug-team.md    # One-time setup agent
    debug-patterns.md        # Auto-growing pattern database
  CODING-STANDARDS.md        # Project-specific coding rules
  CLAUDE.md                  # Claude Code project instructions
```

## Customization

### Adding your own agents

Create a new `.claude/commands/debug-<name>.md` following the same structure:
1. Scope (what files/areas to check)
2. "Read first" section pointing to debug-patterns.md and CODING-STANDARDS.md
3. Checklist of specific things to look for
4. Report format

Then add it to the table in `debug.md`.

### Adding patterns manually

Edit `.claude/debug-patterns.md` and add entries following the existing format. Each pattern needs:
- Description of the bug class
- A generalizable check (regex, code pattern, or logic rule)
- The fix pattern

## FAQ

**Q: Does this work with any language/framework?**
A: Yes. The setup agent detects your stack and customizes accordingly. The core patterns (IDOR, N+1, orphaned code, etc.) are universal.

**Q: How many patterns should I expect after a month?**
A: Active projects typically reach 30-50 patterns. Each one represents a class of bug your team will never ship again.

**Q: Can I share patterns between repos?**
A: Yes — copy `debug-patterns.md` between repos. Universal patterns transfer directly. Stack-specific ones transfer to repos with the same stack.

**Q: Does it modify my code?**
A: `/debug` only reports. It never auto-fixes unless you explicitly ask. `/report-bugs` fixes the specific bug you reported and adds a pattern.
