The user is reporting bugs they found that the debug team missed. This is how the system improves.

**This command is report-only.** It classifies the bug, proposes a pattern, and shows candidate matches across the codebase — but does NOT modify any code or files. To apply fixes and learn the pattern, the user runs `/apply-bug-pattern` after reviewing this output.

## Process

1. **Read the user's bug report** from the argument: $ARGUMENTS

2. **Classify the bug** using the structured output schema:

   ```
   ### Bug Classification

   | Field | Value |
   |-------|-------|
   | **Bug class** | Generalizable name for this class of bug |
   | **Specific instance** | file:line — what the code does wrong |
   | **Severity** | CRITICAL / HIGH / MEDIUM / LOW |
   | **Confidence** | HIGH / MEDIUM / LOW |
   | **Why the debug team missed it** | Which existing pattern is closest, and why it didn't catch this |
   ```

3. **Propose a new pattern** for `.claude/debug-patterns.md` (do NOT write it yet):

   ```markdown
   ## Pattern [N]: [Name]

   - **Date added**: [today]
   - **Found by**: Human
   - **Bug class**: Description of the general bug class
   - **Check**: What to search for / how to detect this
   - **Fix pattern**: The general shape of the fix
   - **Severity**: Expected severity when found
   - **Confidence**: Expected confidence level
   ```

4. **Search the entire codebase** for other instances of the same pattern. List every candidate match:

   ```
   ### Candidate Matches Across Codebase

   | # | File | Line | Code | Risk |
   |---|------|------|------|------|
   | 1 | `file.ts` | 45 | `snippet` | **HIGH/MEDIUM/LOW** — why |
   ```

5. **Recommend next step**:
   ```
   **Next step**: Review the candidates above, then run `/apply-bug-pattern` to fix the bug,
   apply fixes to confirmed candidates, and add the pattern to `debug-patterns.md`.
   ```

## Important
- Do NOT fix bugs, modify code, or update `debug-patterns.md` — report only
- Do NOT run `/debug` — that happens in `/apply-bug-pattern`
- DO search the full codebase for candidate matches
- DO read `.claude/debug-patterns.md` to identify the closest existing pattern and explain the gap
