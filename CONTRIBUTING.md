# Contributing to Claude Debug Team

Thanks for your interest in improving the debug team. This project is a prompt framework — contributions are mostly markdown files, not traditional code.

## How to contribute

### Adding a new debug agent

1. Create `.claude/commands/debug-<name>.md` following this structure:
   - **Role statement**: One line explaining the agent's focus
   - **Scope**: What files/areas it checks
   - **Read first**: Point to `debug-patterns.md` and `CODING-STANDARDS.md`
   - **Checklist**: Specific things to look for (8-15 items)
   - **Do not**: Boundaries (what other agents handle)
   - **Report format**: Use the structured output schema (severity, confidence, evidence, fix shape)

2. Add the agent to the table in `debug.md` (coordinator).

3. Add the agent to the README commands reference.

### Adding universal patterns

Edit the seed patterns in `setup-debug-team.md` (Step 3). Each pattern needs:
- Description of the bug class
- A generalizable check
- The fix pattern
- Severity and confidence defaults

### Improving existing agents

When updating agent checklists:
- Keep items specific and actionable (not vague)
- Each item should be independently checkable
- Include the "why" — what breaks if this is wrong
- Maintain the structured report format

### Improving coding standards

When updating universal rules in `setup-debug-team.md`:
- Assign a severity tier: MUST / SHOULD / CONTEXT-DEPENDENT
- For SHOULD and CONTEXT-DEPENDENT, note when exceptions are valid
- Avoid absolute rules that don't apply to all project types

## Submitting changes

1. Fork the repo
2. Create a branch (`git checkout -b improve-security-agent`)
3. Make your changes
4. Test by copying into a real project and running the relevant commands
5. Open a pull request with:
   - What you changed
   - Why (what problem it solves or what it catches that was missed)
   - How you tested it

## What makes a good contribution

- **Patterns from real bugs**: If you found a bug class that the debug team misses, add a pattern for it
- **Sharper checklists**: Replace vague items with specific, actionable checks
- **Better examples**: Sample outputs that show the system working on real-world code
- **Stack-specific rules**: Especially for Tier 2 and Tier 3 stacks that need more coverage
