# Sample `/debug` Output

This is an example of what a `/debug` sweep produces on a Next.js + Supabase project. All findings use the structured output schema.

---

## Bugs / Issues Found (by area)

### API

- **CRITICAL** `src/app/api/projects/[id]/route.ts:45`
  - **Description**: DELETE endpoint missing ownership check — any authenticated user can delete any project by ID
  - **Confidence**: HIGH
  - **Evidence**: `const { error } = await supabase.from('projects').delete().eq('id', params.id)` — no `.eq('user_id', session.user.id)` filter
  - **How to reproduce**: Authenticate as User A, send DELETE to `/api/projects/{User B's project ID}`
  - **Why this matters**: Any user can destroy another user's data. Classic IDOR vulnerability.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Add `.eq('user_id', session.user.id)` to the delete query, return 404 if no rows affected

- **HIGH** `src/app/api/tasks/route.ts:12`
  - **Description**: GET /api/tasks returns all tasks without pagination — unbounded query
  - **Confidence**: HIGH
  - **Evidence**: `const { data } = await supabase.from('tasks').select('*')` — no `.range()` or `.limit()`
  - **How to reproduce**: Create 10,000+ tasks, call GET /api/tasks
  - **Why this matters**: Will cause timeouts and memory issues at scale. Supabase has a default 1000-row limit, but the API contract doesn't communicate this to the client.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Add `.range(offset, offset + limit)` with defaults (e.g., limit=50), accept `?limit=` and `?offset=` query params

- **MEDIUM** `src/app/api/tasks/route.ts:28`
  - **Description**: POST handler returns 200 instead of 201 for resource creation
  - **Confidence**: HIGH
  - **Evidence**: `return NextResponse.json(data)` — no status code specified, defaults to 200
  - **How to reproduce**: POST to /api/tasks, observe 200 instead of 201
  - **Why this matters**: Incorrect HTTP semantics. Clients may not distinguish create from update responses.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: `return NextResponse.json(data, { status: 201 })`

### Domain

- **HIGH** `src/lib/scoring.ts:34`
  - **Description**: Score calculation divides by `totalVotes` without zero-check — NaN when no votes exist
  - **Confidence**: HIGH
  - **Evidence**: `const score = positiveVotes / totalVotes * 100` — if `totalVotes === 0`, result is NaN
  - **How to reproduce**: Call `calculateScore()` on a new item with zero votes
  - **Why this matters**: NaN propagates through all downstream calculations. UI may show "NaN%" to users.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Guard with `if (totalVotes === 0) return 0` before the division

- **MEDIUM** `src/lib/workflow.ts:67`
  - **Description**: State machine allows transition from "completed" to "in_progress" — terminal state not guarded
  - **Confidence**: MEDIUM
  - **Evidence**: `function transition(task, newState)` checks `task.state !== 'archived'` but not `task.state !== 'completed'`
  - **How to reproduce**: Complete a task, then call `transition(task, 'in_progress')`
  - **Why this matters**: Completed tasks can be reopened without audit trail, corrupting workflow data.
  - **False-positive risk**: MEDIUM — may be intentional if "reopen" is a product feature
  - **Recommended fix shape**: Add 'completed' to the terminal states guard, or add explicit 'reopen' transition with audit logging

### Security

- **CRITICAL** `src/app/api/users/[id]/route.ts:15` — **Likely vulnerability**
  - **Description**: PATCH endpoint accepts `role` field from request body — mass assignment allows privilege escalation
  - **Confidence**: HIGH
  - **Evidence**: `const updates = await request.json(); await supabase.from('users').update(updates).eq('id', params.id)` — no field allowlist
  - **How to reproduce**: Send PATCH with `{"role": "admin"}` to /api/users/{your-id}
  - **Why this matters**: Any user can make themselves an admin.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Destructure only allowed fields: `const { name, bio } = await request.json()` and pass only those to `.update()`

- **MEDIUM** `src/middleware.ts:8` — **Code smell**
  - **Description**: CORS allows wildcard origin in all environments
  - **Confidence**: MEDIUM
  - **Evidence**: `headers.set('Access-Control-Allow-Origin', '*')` — no environment check
  - **How to reproduce**: Check response headers from any origin
  - **Why this matters**: Allows any website to make authenticated requests if credentials are included.
  - **False-positive risk**: MEDIUM — acceptable for public APIs with no auth
  - **Recommended fix shape**: Use environment-specific allowlist: `process.env.ALLOWED_ORIGINS?.split(',')` with fallback to same-origin

### Database

- **HIGH** `prisma/schema.prisma:42`
  - **Description**: `email` field on User model missing unique constraint
  - **Confidence**: HIGH
  - **Evidence**: `email String` — no `@unique` attribute
  - **How to reproduce**: Insert two users with the same email via direct DB access
  - **Why this matters**: Duplicate accounts, login confusion, potential account takeover via password reset.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Add `@unique` to the email field, create migration

- **MEDIUM** `src/lib/db/queries.ts:23`
  - **Description**: N+1 query — fetching project members in a loop
  - **Confidence**: HIGH
  - **Evidence**: `for (const project of projects) { const members = await getMembers(project.id) }` — individual query per project
  - **How to reproduce**: Load dashboard with 50+ projects, observe 50+ DB queries
  - **Why this matters**: Linear query growth. 100 projects = 101 queries instead of 2.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Batch query: `SELECT * FROM members WHERE project_id IN (...)` then group by project_id in application code

### UX

- **MEDIUM** `src/components/TaskForm.tsx:45`
  - **Description**: Submit button not disabled during async submission — allows double-submit
  - **Confidence**: HIGH
  - **Evidence**: `<button onClick={handleSubmit}>Save</button>` — no `disabled={isSubmitting}` prop
  - **How to reproduce**: Click "Save" rapidly twice on a slow connection
  - **Why this matters**: Creates duplicate tasks. Users on slow connections hit this regularly.
  - **False-positive risk**: LOW
  - **Recommended fix shape**: Add `isSubmitting` state, disable button and show spinner during submission

### Test / typecheck failures
- `npx tsc --noEmit`: 2 errors
  - `src/lib/scoring.ts:34` — Type 'number | NaN' not assignable to type 'number' (related to the zero-division bug above)
  - `src/components/Dashboard.tsx:12` — Property 'role' does not exist on type 'User' (likely stale after schema change)

## Structural Checks
- **Orphaned functions**: `src/lib/utils/formatCurrency.ts:exportFormatCurrency()` — defined but never imported anywhere
- **Field mismatches**: Client sends `projectName` (`src/components/ProjectForm.tsx:23`) but API expects `name` (`src/app/api/projects/route.ts:15`)
- **Data flow breaks**: None found on critical path (create task → list tasks → complete task)

## Patterns Checked (from debug-patterns.md)
- [FAIL] Pattern 4: IDOR — `projects/[id]/route.ts` DELETE missing ownership check
- [FAIL] Pattern 6: N+1 queries — `db/queries.ts` member fetch loop
- [FAIL] Pattern 3: Field name mismatch — `projectName` vs `name`
- [FAIL] Pattern 1: Orphaned code — `formatCurrency` unused
- [PASS] Pattern 2: API returns success without persisting — all POST endpoints write to DB
- [PASS] Pattern 5: Fail-open security — no safety check endpoints found
- [PASS] Pattern 7: Missing data as favorable — scoring returns 0 for missing (after fix)
- [PASS] Pattern 8: State machine terminal states — partially passes (see workflow.ts finding)
- [PASS] Pattern 9: UI success before async — all mutations await before state update
- [PASS] Pattern 10: Silent error swallowing — all catch blocks show user-facing errors

## Coding Standards Violations
- [Rule 1] `src/lib/utils/formatCurrency.ts` — orphaned code, never called
- [Rule 3] `src/components/ProjectForm.tsx:23` — field name mismatch (`projectName` vs `name`)
- [Rule 4] `src/app/api/projects/[id]/route.ts:45` — DELETE without ownership check
- [Rule 10] `src/app/api/tasks/route.ts:12` — list endpoint without pagination

---

**Summary**: 11 findings (2 CRITICAL, 4 HIGH, 5 MEDIUM), 2 typecheck errors, 4 pattern failures, 4 standards violations.
