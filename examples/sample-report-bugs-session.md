# Sample `/report-bugs` Session

This shows what happens when a user reports a bug the debug team missed. The `/report-bugs` command classifies the bug, proposes a pattern, and shows candidate matches — but does NOT modify any code.

---

## User input

```
/report-bugs "the app crashes when you try to export a report with no data — the CSV generation assumes the array is non-empty and calls .join() on undefined headers"
```

## Output

### Bug Classification

| Field | Value |
|-------|-------|
| **Bug class** | Array/collection operation without empty-check |
| **Specific instance** | `src/lib/export.ts:28` — `headers = data[0] && Object.keys(data[0])` returns `undefined` when `data` is empty, then `headers.join(',')` throws |
| **Severity** | HIGH |
| **Confidence** | HIGH |
| **Why the debug team missed it** | The existing "Silent error swallowing" pattern (Pattern 10) checks for empty catch blocks, but doesn't cover operations on potentially-empty arrays before the catch. No existing pattern checks for array operations without length guards. |

### Proposed Pattern

```markdown
## Pattern 16: Array/collection operation without empty-check

- **Date added**: 2025-06-15
- **Found by**: Human
- **Bug class**: Code performs operations (indexing, destructuring, .join(), .map(), .reduce()) on arrays/collections that may be empty, without checking length first
- **Check**: Search for:
  - `array[0]` without prior `array.length > 0` check
  - `.join()`, `.reduce()`, destructuring on function parameters or API responses without empty guard
  - `Object.keys(data[0])` patterns where `data` could be `[]`
- **Fix pattern**: Guard with early return or default: `if (!data.length) return []` or provide fallback headers
- **Severity**: HIGH — causes runtime crashes, not just incorrect data
- **Confidence**: HIGH — empty collections are common in real usage
```

### Candidate Matches Across Codebase

Found **4 other locations** where the same pattern may apply:

| # | File | Line | Code | Risk |
|---|------|------|------|------|
| 1 | `src/lib/analytics.ts` | 45 | `const latest = entries[entries.length - 1].timestamp` | **HIGH** — `entries` comes from DB query, could be empty |
| 2 | `src/lib/scoring.ts` | 12 | `const [first, ...rest] = candidates` | **MEDIUM** — `candidates` filtered from API response, could be empty after filter |
| 3 | `src/components/Chart.tsx` | 67 | `const labels = data.map(d => d.label)` | **LOW** — `.map()` on empty array returns `[]` safely, but downstream code may assume non-empty |
| 4 | `src/app/api/reports/route.ts` | 34 | `const summary = results.reduce((acc, r) => acc + r.value, 0)` | **LOW** — `.reduce()` with initial value handles empty arrays safely |

### Recommendation

Candidates #1 and #2 are likely real bugs (same class as the reported bug). Candidates #3 and #4 are safe due to how `.map()` and `.reduce()` with initial values handle empty arrays.

**Next step**: Review the candidates above, then run `/apply-bug-pattern` to fix the bug, apply fixes to confirmed candidates, and add the pattern to `debug-patterns.md`.
