# Stage 4: Plan

Implementation order for the unchanged [assignment](../../Design_Round.md),
reviewed [Frame](stage-1-framing.md), [Explore](stage-2-explore.md) and
[Design](stage-3-design.md). [UI DESIGN.md](../../wms-ui/DESIGN.md) and the
[API README](../../wms-api/README.md) remain the application contract owners;
this document sequences their implementation rather than redefining them.
[PROJECT.md](../../PROJECT.md) is the sole progress tracker. Nothing below
authorizes implementation, installation, publication or deployment.

## Budget and deadline feasibility

The **8–12 hours are total active effort**, including setup, research,
discussion, documentation, implementation, checks and delivery. Earlier
active effort was not measured reliably. The Frame's preparation allocation
was an estimate; the recorded Design span of 41 minutes 25 seconds includes
an interruption and tool waits, so it is not an active-effort total. Do not
substitute either for actual time already spent or sum overlapping agent time
as the user's active time.

Let **P** be all active effort through review of this Plan, including this
planning work. The allowances below total **450 minutes (7 hours 30 minutes)**,
plus **30 minutes of contingency**, making **8 future active hours** through
delivery. That forecast is **P + 8 hours**, within the upper target only if
**P ≤ 4 hours**. Later active sustainment **M** also counts: the full project
must satisfy **P + 8 hours + M ≤ 12 hours**, so any maintenance needs remaining
headroom. These conditions are unverified. If prior effort exceeds the available
headroom, flag the excess
and revisit the forecast; do not reset the budget or silently remove required
behavior. These are optimistic planning allowances, not measured durations
or a promise that untested tooling/provider setup will fit.

At the first clock check on **1 December 2026, 21:02:38 IST**, only
**2 hours 56 minutes 22 seconds** remained before the **23:59 IST** deadline.
The nominal future work alone exceeds that window by about **4 hours 34
minutes**, before Plan review, authorization waits or deployment cold starts;
contingency raises the shortfall to about **5 hours 4 minutes**. The remaining
window continues to shrink. Full delivery by that deadline is not credible
under these allowances. No extension or larger effort budget is assumed.
Review must resolve how to proceed with this shortfall and establish prior
active effort if it can be recovered; no settled product decision needs reopening.

Re-estimate after the first runnable seed slice and after the early hosting
checkpoint. Each allowance includes its incremental checks, short explanation
and relevant documentation updates. Begin recording actual active effort
from Execute; distinguish passive install/build/provider waits, which still
consume deadline time. Keep the 30-minute contingency for observed setup,
integration or recovery problems and report overruns when they occur.

## Ordered slices

These are bounded outcomes and acceptance checks, not a second task tracker.
Learning checkpoints are brief explanations, normally 1–3 minutes within
each allowance, with no quizzes. Dependencies express implementation order;
external authorization can remain pending while independent local work proceeds.

### 1. API foundation, data and repeatable seed — 45 minutes

- **Owner:** API repository. **Depends on:** reviewed Plan and authorization
  to begin Execute/install its required tooling.
- **Outcome:** root-level Django/DRF setup, pinned compatible runtime/dependencies,
  settings, models/constraints, migrations, seed command and health/readiness
  contracts from the API README; local SQLite takes evaluator precedence.
- **Acceptance:** a fresh selected SQLite database migrates and seeds all
  locations, shuttle, eight pallets and three supplied accounts. Singleton
  creation precedes locking in the atomic seed. Repeat setup preserves live
  data; unrelated account collisions roll back. Complete the unchanged-password
  token preservation check with working authentication in slice 3.
  Missing credentials fail clearly, readiness distinguishes uninitialized
  storage from an active process, and ordinary restart preserves records.
- **Learning:** trace seed ownership and explain why creating a missing
  singleton must precede relying on its lock. Test repeat-after-unload when
  stock mutations become available in slice 5.

### 2. Early hosting/persistence checkpoint — 15 minutes

- **Owner:** parent for evidence; API/UI own any eventual hosting configuration.
  **Depends on:** slice 1 for a minimal runnable API candidate.
- **Outcome:** read-only Render eligibility/capacity/expiry checks and a
  concrete minimal API/PostgreSQL deployment proposal ready for review.
  Keep the chosen Render direction; use the Explore contingency only if a
  documented free-service constraint prevents it.
- **Acceptance:** establish whether card-free HTTPS and durable managed data
  can cover the required demonstration period, with actual account evidence.
  Provisioning/deployment need separate authorization; any candidate commit
  and push also need their own permissions. Once authorized, obtain early
  database/seed/readiness and API-restart persistence evidence before investing
  in the full UI. Pending authorization leaves durability explicitly unverified,
  rather than passing this checkpoint. Local feature work can continue.
- **Learning:** explain why local SQLite persistence does not prove hosted
  durability, and why database expiry is a separate calendar risk.

The 15 minutes cover preflight/proposal only. Actual early provisioning,
deployment and persistence checks draw from the **single shared 30-minute
allowance in slice 13**; time used early reduces what remains there. That
allowance is optimistic. Provider trouble or prolonged setup requires a
reforecast, not an unrecorded extra deployment budget.

### 3. Backend authentication and current permissions — 35 minutes

- **Owner:** API repository. **Depends on:** slice 1; not on hosting approval.
- **Outcome:** login, `/api/auth/me/`, logout and reusable current-role checks,
  with the agreed token/error/throttle and account-locking policy.
- **Acceptance:** one active opaque token per account; eight-hour absolute
  expiry without renewal; another login replaces it. Direct requests check
  current database activation/role. Old-token logout cannot delete a newer
  token. Exercise expiry with controlled time, not an eight-hour wait; test
  invalid credentials, role denials and reseeding without rotating an
  unchanged-password token. Complete reset/revocation races with
  administration in slice 8 using the existing API session checklist.
- **Learning:** distinguish authentication, current permissions and revocation;
  explain why reading `/me/` never extends token life.

### 4. UI foundation and restored sessions — 40 minutes

- **Owner:** UI repository. **Depends on:** slice 3.
- **Outcome:** root-level React/TypeScript/Vite setup, public API URL mapping,
  API client, AuthProvider, login and role-aware navigation/route guards.
- **Acceptance:** use `sessionStorage` across same-tab reloads; call
  `GET /api/auth/me/` before protected content appears and use its current
  permissions. Logout or `401` clears stored/in-memory session state. Network,
  timeout or temporary server failure retains the token with retryable feedback;
  validation retry/restoration never changes absolute expiry. Follow the
  [API session checklist](../../wms-api/README.md#seed-and-verification-obligations),
  including lost logout responses, rather than inventing a refresh flow.
  Honour evaluator API URL aliases and explicit `HOST`/`PORT` without silently
  changing a requested port. Start responsive navigation and accessible forms now.
- **Learning:** explain the difference between a restored token, a validated
  session and a temporary inability to contact the server.

### 5. Warehouse API and integrity — 40 minutes

- **Owner:** API repository. **Depends on:** slices 1 and 3.
- **Outcome:** coherent warehouse snapshot, Load/Unload and read-only shuttle
  endpoints under the established validation and transaction contract.
- **Acceptance:** single-query snapshot/count consistency; first-write
  serialization, version/UUID checks and in-transaction mutation snapshots.
  Load/Unload changes one slot with A1 remaining transient; reject A1, invalid
  fields, duplicate identifiers and denied roles. Competing loads cause exactly
  one stock change with a controlled loser; stale unload cannot remove a
  replacement. Rollback preserves counters/stock, and reseeding after unload
  does not resurrect fixtures. Add focused API checks alongside this work.
- **Learning:** trace one successful move and one rejected stale request through
  permissions, locking, constraints and rollback.

### 6. Integrated warehouse map, dialogs and shuttle — 50 minutes

- **Owner:** UI repository, using the real API. **Depends on:** slices 4–5.
- **Outcome:** complete labelled map/details, permitted Load/Unload dialogs,
  shuttle page and WarehouseProvider refresh/pending-intent handling.
- **Acceptance:** green/red plus non-colour state, distinct A1, persisted pallet
  details/counts and feedback after real operations. Two-second visible-session
  reads deliver another user's update within five seconds under normal
  conditions; guard old responses, refresh on resume, retain stale data and
  disable writes until fresh. Invalid/conflict responses retain useful inputs.
  For a lost potentially committed write, refresh/reconcile before a deliberate
  new intent; never automatically replay or silently update an old precondition.
  Dialog cancellation cannot discard knowledge of an outstanding operation.
- **Learning:** show how uncertain outcome, stale data and a confirmed rejection
  lead to different UI actions. Add the first real Chromium happy-path test here.

### 7. Dashboard and reproducible samples — 25 minutes

- **Owner:** API and UI repositories. **Depends on:** slices 5–6.
- **Outcome:** admin/auditor live counts, pallet inspection and accessible
  seven-completed-UTC-day sample chart using the existing formula/source label.
- **Acceptance:** current counts match stock; technician is denied directly
  and in navigation. Samples exclude today, remain stable by date and separate
  from live operations; test UTC rollover. Chart has exact text values and
  mobile layout. No history table, cron or stock-change log is added.
- **Learning:** explain why the last sample need not match current occupancy.

### 8. Administration and revocation — 40 minutes

- **Owner:** API and UI repositories. **Depends on:** slices 3–4 and 7 in
  the feature sequence; reuses account state/locking from earlier work.
- **Outcome:** admin user list, create, role change, password reset and access
  removal/re-enable with confirmations and versioned edits.
- **Acceptance:** disposable-account workflow exercises current permissions,
  token revocation after reset/deactivation, re-login after re-enable and
  `stale_user` handling. Role change keeps the token with new permissions;
  self-disable/demotion and last-admin removal are rejected, self-reset signs
  out. Test reset/login ordering and old-password rejection. No seed/demo
  credentials are revoked by the test suite or exposed in UI/logs.
- **Learning:** explain why role change, disable and password reset have
  different token effects, and why admin edits share a lock order.

### 9. Responsive, accessible and failure-state review — 30 minutes

- **Owner:** UI repository. **Depends on:** slices 4 and 6–8.
- **Outcome:** finish visual/layout quality already built into each screen.
- **Acceptance:** map remains usable at 320px and desktop; dashboard/users and
  navigation do not obscure controls or overflow. Verify keyboard focus,
  dialog containment/Escape/restore, Cancel focus, labels/errors, non-colour
  status, announcements and reduced motion. Exercise initial loading/retry,
  background stale state, restored-session validation and unauthorized routes.
- **Learning:** explain one focus or stale-state behavior that prevents a
  user mistake. Fix functional accessibility before decorative polish.

### 10. Focused API/Playwright integration verification — 55 minutes

- **Owner:** API tests and UI Playwright suite. **Depends on:** slices 5–9;
  extends their incremental checks, rather than postponing all testing here.
- **Outcome:** repeatable Chromium real-UI/API evidence plus targeted backend
  integrity/session checks from the application documents.
- **Acceptance:** cover the technician round trip, role denials, disposable
  admin workflow, restored sessions and temporary-failure recovery. Use two
  different users for five-second freshness, since same-account login revokes
  its old token. Exercise competing loads, stale replacement unload and a real
  committed write whose response is dropped, proving no automatic second
  mutation. Verify SQLite/PostgreSQL integrity where available; an unavailable
  PostgreSQL run remains an explicit pre-delivery gap. Repeat against changed
  stock using unique records, starting counts and cleanup of test-owned data
  only. Record actual passes/failures/skips; at least one executed passing
  Playwright test is required, without claiming full coverage from that alone.
- **Learning:** explain what a persistence assertion proves beyond a visible
  success message and what the evidence still leaves untested.

### 11. Late server-active-indicator integration — 10 minutes

- **Owner:** UI repository; API already supplies `/health/`.
  **Depends on:** core features and slice 10; keep it out of the critical path.
- **Outcome:** pin/attribute the existing library and add the agreed shared
  non-blocking reachability banner, independent of stock refresh and `/ready/`.
- **Acceptance:** loading/active/retry behavior is honest during cold starts;
  retry cannot replay a stock mutation or imply authentication/database health.
  Document sleep, quota and expiry limitations without keepalive promises.
- **Learning:** distinguish process reachability, application readiness and
  stock freshness. If the allowance is exceeded, record the integration as
  deferred and protect required verification/delivery time.

### 12. Evaluator reproducibility and accurate documents — 35 minutes

- **Owner:** UI/API application roots; parent records check evidence only.
  **Depends on:** slice 10 and either completion or explicit deferral of 11.
- **Outcome:** clean standalone setup rehearsal, evaluator configuration and
  truthful UI README/DESIGN/AI_USAGE plus API setup README and placeholder envs.
- **Acceptance:** reproduce migrations/seed/start from fresh isolated SQLite
  setup with all six `EVAL_*` variables, repeat seed without destructive reset
  and test again after stock changes. Check supplied URL/port/database-path
  precedence, public readiness and no protected variable overrides. The
  noninteractive Chromium command emits full JSON to
  `PLAYWRIGHT_JSON_OUTPUT_FILE`, appropriate exit status and no competing
  Playwright `webServer`. Record tested runtimes, real commands/results and
  gaps; explain sample history, session policy and library limits. Disclose
  actual AI work, concrete corrections/checks and substantial prior-library
  reuse. No application document depends on the parent; no hosted secrets or
  generated databases/reports enter source.
- **Learning:** reproduce from the two application roots and explain one
  evaluator setting and one honest limitation without relying on this plan.

### 13. Authorized hosting and final delivery — 30 minutes shared

- **Owner:** UI/API for delivery configuration/documents; parent for evidence.
  **Depends on:** slices 1–2 and separate permissions for the early deployment
  probe; slices 10–12 as well for final delivery.
- **Outcome:** finish the early persistence proof and the
  [Frame delivery acceptance](stage-1-framing.md#delivery-acceptance) package.
  This is the same 30-minute pool used for any early authorized deployment,
  not an additional allowance; subtract time already spent there.
- **Acceptance:** verify free HTTPS UI/API/login, exact-origin connectivity,
  direct SPA routes, demo-role access and database persistence through an API
  restart; record actual expiry and whether free terms permit the required
  14-day period. Observing that qualified availability period remains later
  sustainment work, not something this checkpoint can already prove. Keep distinct
  hosted passwords private. Prepare reviewable changes and passing/gap evidence
  before asking for separate commit, push, provisioning/deployment and single
  form-submission permissions as applicable. Once authorized, verify the exact
  public 40-character UI/API candidate SHAs and hosted URLs required by the
  assignment. Child publication precedes any authorized parent gitlink update;
  the parent is excluded from submission. Report incomplete work accurately;
  pending authorization means ready for review, not delivered.
- **Learning:** explain how an exact source revision, local test evidence and
  hosted persistence evidence support different delivery claims. Later active
  sustainment work also counts toward total effort; it is not free budget.

## Cut line and recommended first Execute slice

Keep required roles, stock integrity, responsive usability, sample history,
repeatable evaluation, truthful documentation and hosting acceptance intact.
Cut decorative refinement, extra test permutations beyond focused risk coverage
and the optional indicator integration first if time slips. Record deferred
checks explicitly rather than weakening assertions. Spend contingency only
against observed work; if required work still does not fit, surface the
budget/deadline decision instead of labelling a reduced result complete.

Recommend **slice 1: API foundation, data and repeatable seed**, bounded at
45 minutes including its check/explanation. It establishes persisted state and
the smallest candidate for the early hosting checkpoint, before UI integration.
After review and Execute authorization, confirm available tooling, choose exact
compatible pins and start there; no installs or application files are created
by this planning task. Re-estimate immediately if the foundation exceeds its
allowance. Overall deadline feasibility remains unresolved even though the
first slice has a clear technical outcome.

## Planning review evidence

Coverage and timing received independent read-only reviews. The final plan
clarifies that unchanged-password token checks follow working authentication,
and that early deployment can precede final-delivery slices while drawing
from the same allowance. Later maintenance is included in the total-budget
equation rather than treated as free effort. No application contract changed.

Checks passed for all 13 slice fields/order, allowance totals, deadline
arithmetic, session-policy consistency and the single lifecycle tracker.
Local Markdown links/heading anchors passed, including the API checklist
target checked against the local API document. New-file whitespace and
placeholder checks, staged/unstaged diff reviews and whitespace checks in
all three repositories passed. The assignment matches its preserved SHA-256.
Only PROJECT.md and this new document changed; completed stages, application
files, Git HEADs, branches, exact index contents and submodule pins match
the starting snapshot.

All three repositories started clean on develop: parent
`203e30f0ddfc55323537fd15dabf4705e1878f10`, UI
`63a2f32910f4627512327bed0a2a745433193f41`, API
`fcf71e10bef92e11ed4c42e972279e8ac87a9b9c`. At this handoff PROJECT.md is
modified and this document is untracked, with nothing staged. Both application
checkouts remain clean. No application, browser, database, dependency or
hosting checks ran during Plan. No installs, provisioning, deployment,
staging, commits, pushes or submission occurred. Execute has not begun.
