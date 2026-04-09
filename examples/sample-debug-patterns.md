# Debug Patterns - Auto-Improving Checklist

This file is automatically updated when bugs are reported via `/report-bugs` and applied via `/apply-bug-pattern`.
Each pattern represents a class of bug the debug team should check for on every run.

**Last updated**: 2025-06-15
**Total patterns**: 15
**Bugs caught by human that debug team missed**: 5

---

## Pattern 1: Orphaned code — functions defined but never called
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Functions exist in services/utils that no route or consumer ever calls
- **Check**: For every exported function in services/, verify it's imported and called somewhere
- **Fix pattern**: Delete orphaned code, or wire it to a route

## Pattern 2: API returns success without persisting data
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Endpoint returns 2xx but only console.log'd — no actual DB write
- **Check**: Any POST endpoint returning 2xx — verify it actually writes to database
- **Fix pattern**: Wire real DB operation; handle constraints

## Pattern 3: Field name mismatch between client and server
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Client sends `userName` but server expects `username` — data silently dropped
- **Check**: Compare all client API method bodies against server schemas
- **Fix pattern**: Single source of truth for field names; match exactly end-to-end

## Pattern 4: IDOR — missing ownership checks on mutating endpoints
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Any authenticated user can modify any resource by guessing the ID
- **Check**: Every POST/PATCH/DELETE must verify the acting user owns the resource
- **Fix pattern**: Fetch resource, check ownership/membership before mutation

## Pattern 5: Fail-open on security/safety checks
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Safety check returns PASS/CLEAR on error or timeout
- **Check**: Any external verification call — what happens on failure?
- **Fix pattern**: Return PENDING/HOLD on failure, require manual review

## Pattern 6: N+1 database queries
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Loop makes individual DB call per item instead of batch query
- **Check**: Any for/forEach loop containing a DB query
- **Fix pattern**: Batch query with IN clause or join, then map results

## Pattern 7: Missing data treated as favorable signal
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Missing profile field defaults to best-case value in scoring/matching
- **Check**: Any scoring/matching function — what happens when input is null/undefined?
- **Fix pattern**: Missing = neutral (0.5 or equivalent), never favorable default

## Pattern 8: State machine accepts events after terminal state
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Completed/cancelled entities still accept update events, corrupting data
- **Check**: Any state machine — are terminal states guarded?
- **Fix pattern**: Guard all transitions with current-state check

## Pattern 9: UI shows success before async operation completes
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: UI sets success state before await completes — user sees success even on failure
- **Check**: Any setState(true) or flag-set before an await in the same function
- **Fix pattern**: Success state only after API response; show failure UI on error

## Pattern 10: Silent error swallowing
- **Date added**: 2025-05-15
- **Found by**: Setup (seed pattern)
- **Bug**: Empty catch blocks or catch-and-ignore patterns hide real errors
- **Check**: Search for catch blocks with empty bodies or only console.log
- **Fix pattern**: At minimum re-throw or show user feedback; never silently swallow

## Pattern 11: Supabase RLS policy missing on new table
- **Date added**: 2025-05-15
- **Found by**: Setup (stack-specific: Supabase)
- **Bug**: New table created without RLS enabled — all rows visible to all authenticated users
- **Check**: Every table in Supabase schema — verify `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` and at least one policy exists
- **Fix pattern**: Enable RLS, add SELECT/INSERT/UPDATE/DELETE policies scoped to `auth.uid()`

---

*Patterns below were added by the team via `/report-bugs` + `/apply-bug-pattern`:*

## Pattern 12: Unguarded .env access crashes at startup
- **Date added**: 2025-05-20
- **Found by**: Human
- **Bug**: `process.env.API_KEY` used directly without checking if defined — app silently uses `undefined` as API key, fails later with cryptic 401
- **Check**: Every `process.env.X` access — verify it's checked at startup with a clear error message
- **Fix pattern**: Validate all required env vars at app init; fail fast with descriptive error
- **Other instances found**: 3 (all fixed)

## Pattern 13: Date comparison ignores timezone
- **Date added**: 2025-05-28
- **Found by**: Human
- **Bug**: `new Date()` compared with DB timestamp stored in UTC — off by hours depending on server timezone
- **Check**: Any date comparison or arithmetic — verify both sides are in the same timezone
- **Fix pattern**: Always compare UTC timestamps; convert to local only for display

## Pattern 14: Webhook handler not idempotent
- **Date added**: 2025-06-03
- **Found by**: Human
- **Bug**: Stripe webhook handler processes the same event twice if retried — creates duplicate orders
- **Check**: Any webhook/callback handler — is there an idempotency check (event ID stored and checked)?
- **Fix pattern**: Store processed event IDs, check before processing, return 200 for duplicates

## Pattern 15: Race condition on optimistic UI update
- **Date added**: 2025-06-10
- **Found by**: Human
- **Bug**: Two rapid clicks trigger two mutations — optimistic UI shows first result, then second overwrites with stale base state
- **Check**: Any optimistic update pattern — is the mutation serialized or debounced?
- **Fix pattern**: Disable UI during mutation, or use server state as source of truth after response

## Pattern 16: Array/collection operation without empty-check
- **Date added**: 2025-06-15
- **Found by**: Human
- **Bug**: Code performs operations (indexing, destructuring, .join()) on arrays that may be empty, without checking length first
- **Check**: `array[0]` without prior length check, `Object.keys(data[0])` where data could be `[]`, destructuring from potentially-empty arrays
- **Fix pattern**: Guard with early return: `if (!data.length) return []` or provide fallback
- **Other instances found**: 2 (analytics.ts, scoring.ts — both fixed)
