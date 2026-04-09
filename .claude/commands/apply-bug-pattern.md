The user has reviewed the output of `/report-bugs` and wants to apply the proposed fixes and learn the pattern. This command performs mutation — it changes code and updates the pattern database.

**Only run this after the user has reviewed `/report-bugs` output and explicitly approved the changes.**

## Input

$ARGUMENTS — should reference the bug(s) from the prior `/report-bugs` output. If no argument is given, ask the user which bug(s) from the last `/report-bugs` session to apply.

## Process

1. **Fix the specific bug** described by the user or referenced from the `/report-bugs` output.

2. **Search the entire codebase** for other instances of the same pattern identified in `/report-bugs`. List every candidate match with file:line.

3. **Fix other confirmed instances** — only fix matches that are clearly the same bug class. Skip ambiguous matches and list them as "needs manual review."

4. **Update `.claude/debug-patterns.md`**:
   - Add a new numbered pattern entry for the bug class
   - Increment the "Bugs caught by human" counter
   - Update the "Last updated" date
   - Include: date, "Found by: human", description, where found, generalizable check, fix pattern

5. **Run `/debug`** after updating patterns to verify the fix AND check if the new pattern catches anything else.

6. **Report back**:
   ```
   ## Bugs Fixed
   - What was wrong, where, and how it was fixed

   ## New Patterns Added to debug-patterns.md
   - Pattern name + what it checks for

   ## Other Instances Found and Fixed
   - file:line — what was fixed

   ## Ambiguous Matches (needs manual review)
   - file:line — why this might or might not be the same bug class

   ## Verification
   - /debug results after fix
   ```

## Safety rules
- Do not fix bugs the user hasn't reviewed or approved
- Do not modify files outside the scope of the reported bug pattern
- If a candidate match is ambiguous, list it but do not fix it
- Show a summary of all changes before committing
