The user is reporting bugs they found that the debug team missed. This is how the system improves.

## Process

1. **Read the user's bug report** from the argument: $ARGUMENTS

2. **Check for duplicate patterns**: Read `.claude/debug-patterns.md` and check if an existing pattern already covers this bug class. If so, refine that pattern instead of adding a new one.

3. **For each NEW bug class reported**:
   a. Classify the bug into a generalizable pattern (not just the specific instance)
   b. Create a check that would catch this class of bug anywhere in any codebase
   c. Tag the pattern with the agent(s) that should have caught it: `[api]`, `[domain]`, `[security]`, `[mobile]`, `[ux]`, `[db]`, `[ui]`, `[perf]`
   d. Fix the specific bug immediately
   e. Run the check across the entire codebase to find other instances of the same pattern

4. **Update `.claude/debug-patterns.md`**:
   - Add a new numbered pattern entry for each new bug class
   - Increment the "Bugs caught by human" counter
   - Update the "Last updated" date
   - Include: date, "Found by: human", agent tags, description, where found, generalizable check, fix pattern
   - If a pattern already existed but was too narrow, update it with broader scope

5. **Update the responsible agent's checklist** (if the pattern reveals a gap):
   - If the tagged agent's checklist (e.g., `.claude/commands/debug-domain.md`) doesn't cover this bug class, add a new checklist item so future sweeps catch it without relying on debug-patterns.md alone.

6. **Run `/debug`** after updating patterns to verify the fix AND check if the new pattern catches anything else in the codebase.

7. **Report back** with:
   ```
   ## Bugs Fixed
   - What was wrong, where, and how it was fixed

   ## New Patterns Added to debug-patterns.md
   - Pattern name + what it checks for + agent tags

   ## Patterns Updated (if existing pattern was refined)
   - Which pattern was updated and how

   ## Agent Checklists Updated
   - Which agent file was updated with a new checklist item (if any)

   ## Other Instances Found
   - Any other places in the codebase where the same pattern appeared
   ```

## Example
User says: "the checkout crashes when the cart is empty"

You would:
1. Check debug-patterns.md — no existing pattern covers this
2. Fix the specific bug (guard against empty array before processing)
3. Tag: `[domain]` `[api]`
4. Add pattern: "Array operation without empty-check on user-provided collections"
5. Search all files for array operations (map, reduce, filter, [0]) on data from API/user input without length checks
6. Check if `debug-domain.md` checklist covers "empty collection handling" — if not, add it
7. Fix any other instances found
8. Update debug-patterns.md
