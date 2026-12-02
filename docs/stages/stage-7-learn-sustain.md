# Stage 7: Learn and sustain

Learning notes for the independent project; assessment submission is closed and
was not performed. [PROJECT.md](../../PROJECT.md) is the sole progress tracker.
Assume strong frontend knowledge and basic Python/Django. Walkthroughs 1 and 2
are source reading and paper examples, not live operations or test runs.
Verification/operations walkthrough 3 has not begun.

Use the existing [stock contract](../../wms-api/README.md#warehouse-and-shuttle-contracts),
[integrity design](../../wms-ui/DESIGN.md#stock-integrity-conflicts-and-uncertain-outcomes)
and [Stage 6 evidence](stage-6-verify-deliver.md#technical-completion-and-publication-handoff)
for authoritative behavior and recorded results; do not duplicate their checklists.

## Walkthrough 1: one pallet operation

**Example only:** in a fresh seeded local database, B3 is free at version 0.
A Load creates pallet U1 there: B3 version 1, warehouse revision 1, nine occupied
slots. Unload of U1/version 1 leaves B3 free at version 2, revision 2, eight
occupied slots. U1 means the actual server-generated UUID, not a literal input.
A1 never stores a pallet and needs no clear step. These are hypothetical values,
not an observation of the hosted database.

- [WarehousePage](../../wms-ui/src/WarehousePage.tsx) opens
  [StockDialog.submit](../../wms-ui/src/StockDialog.tsx), capturing location version
  and, for Unload, pallet UUID. Quantity becomes a JSON number. UI busy/stale/
  review gates guide safe submission; the server still enforces permission.
- [WarehouseProvider.mutate](../../wms-ui/src/WarehouseProvider.tsx) holds pending
  intent and invalidates older reads. [AuthProvider.request](../../wms-ui/src/AuthProvider.tsx)
  supplies the token; [apiRequest](../../wms-ui/src/api.ts) sends JSON with a
  12-second limit, unwraps `data`/throws `ApiError`, and never retries writes.
- [config/urls.py](../../wms-api/config/urls.py) maps to `LoadView.post`/
  `UnloadView.post` in [stock_views.py](../../wms-api/warehouse/stock_views.py).
  A view is the request handler. DRF authentication and
  [CanMutateStock](../../wms-api/warehouse/permissions.py) run first; `validated()`
  checks actual JSON fields/types, rather than using a separate serializer class.
- `with transaction.atomic()` encloses `lock_and_recheck()`, version/occupancy/
  identifier checks, pallet creation/deletion, location-version increment and
  `snapshot()`. The first stock query writes `F("revision") + 1` on the singleton:
  SQL increments the counter and the shared write serializes writers. Access is
  rechecked after waiting. A failing transaction rolls back stock and counters.
  This small global gate limits throughput; SQLite contention can return `503`.
- `snapshot()` joins positions/pallets/revision once and derives matching counts.
  It is materialized inside the transaction; the response is sent after commit.
  The UI adopts that snapshot, ignores older revisions and closes the successful
  dialog. Visible polling refreshes other sessions; no optimistic occupancy toggle
  supplies the confirmed warehouse state.

Explanation checkpoint: browser controls guide the user; backend permissions,
runtime validation and database constraints enforce the operation. A successful
response follows commit; an unsuccessful delivery does not prove rollback.

## Models, migrations and stale intentions

[models.py](../../wms-api/warehouse/models.py) defines ORM classes; `.objects`
queries tables, while `create/save/delete` write rows. Location persists when
empty; Pallet has a UUID and a one-to-one location. Database constraints enforce
occupancy, identifiers, A1 exclusion and quantity bounds.
[0001_initial.py](../../wms-api/warehouse/migrations/0001_initial.py) is the schema
recipe applied by `migrate`; editing a model alone does not alter existing tables.
[seed_demo](../../wms-api/warehouse/management/commands/seed_demo.py) creates rows
separately. Later schema changes need a new migration, not edits to the applied
initial migration. See Django's [migrations](https://docs.djangoproject.com/en/5.2/topics/migrations/)
and [transactions](https://docs.djangoproject.com/en/5.2/topics/db/transactions/#controlling-transactions-explicitly).

Location version identifies the selected slot state; UUID identifies the pallet;
warehouse revision orders snapshots. A delayed Unload cannot remove a replacement
pallet, even if someone substitutes a newer version. These are not idempotency
receipts. A committed write can lose its response: retain the unconfirmed intent,
refresh and require deliberate review before a new intent. Matching stock is
consistent with the request, not proof of causation. No silent version upgrade or
write replay occurs; closing the dialog/aborting fetch cannot undo a transaction.

Explanation checkpoint: database atomicity and knowing the outcome in the
browser are separate guarantees.

## Finding a failure or a small change

- For **HTTP 400 Bad Request with a quantity field error**, inspect the browser
  request number/string, dialog conversion, `validated()` and field errors from
  [errors.py](../../wms-api/warehouse/errors.py). A `409` is a state/identifier
  conflict; a `503` can be database busy/unavailable, with an uncertain client
  outcome. Follow the provider's refresh/review branch before another mutation.
  The earlier “quantity 400” wording was ambiguous: quantity **400 is valid**
  within the existing range. HTTP 400 is the response status for invalid input;
  for example, JSON `"quantity": "7"` is rejected as a string, while numeric
  `"quantity": 7` satisfies the quantity rule. Other fields still need to be valid.
- If later changing the quantity limit, find the UI bound, request-validation
  bound and model validator/check constraint; check existing rows, add a new
  migration and adjust focused tests/contracts together. Nothing is changed here.
- Read [stock tests](../../wms-api/warehouse/tests/test_stock.py) for persistence,
  stale/replacement rejection and rollback, [competing-load test](../../wms-api/warehouse/tests/test_concurrency.py)
  for exactly one commit, and [warehouse Playwright tests](../../wms-ui/tests/warehouse.spec.ts)
  for a committed write with its response deliberately dropped and only one POST.
  Prior passes are in Stage 6; none was executed for this walkthrough.

## Walkthrough 2: restored sessions, permissions and revocation

Contracts remain in the [API authentication section](../../wms-api/README.md#authentication-and-current-permissions)
and [UI session design](../../wms-ui/DESIGN.md#authentication-and-current-role-access).

### Restoration and fixed expiry

[sessionStorage.ts](../../wms-ui/src/sessionStorage.ts) restores only token and
expiry from `wms.session`, never a trusted cached role. [AuthProvider](../../wms-ui/src/AuthProvider.tsx)
starts in `validating` with no user, calls `/me/` with the token header through
`apiRequest`, and accepts a correctly shaped current user response. [App's
SessionGate](../../wms-ui/src/App.tsx) withholds protected routes/navigation until
that succeeds. Token presence alone does not establish authentication.

[The URL mapping](../../wms-api/config/urls.py) selects `MeView.get` in
[auth_views.py](../../wms-api/warehouse/auth_views.py). DRF's configured
[ExpiringTokenAuthentication](../../wms-api/warehouse/authentication.py) first
loads the token and linked current User/Profile, checks expiry/activation/role,
and supplies `request.user`/`request.auth`. `select_related` loads those related
records together. `MeView` returns their summary; no token save/renewal occurs.
`timedelta(hours=8)` is a Python duration: expiry is token creation plus eight
hours. A hypothetical 09:00 token still expires at 17:00 after a 16:59 reload;
the backend rejects it at the boundary, independently of stored `expiresAt`.

If `/me/` fails temporarily, `validate()` retains the token, sets `retryable`
and clears the displayed identity. Retry validates the same token; it cannot
extend expiry or undo revocation. Relevant `401` clears storage/memory instead.
Database failures map to `503` in `errors.py`, not automatic credential rejection.
Background `/me/` checks run every two seconds while visible and on focus; a
successful background check keeps the authenticated page, while failed validation
gates it. This is subject to network timing, not a guarantee during outages.

Explanation checkpoint: authentication establishes a currently valid identity;
[permissions.py](../../wms-api/warehouse/permissions.py) separately checks whether
that identity's current database role may perform the requested action. A `403`
can mean a valid session lacks permission; the UI revalidates identity rather
than automatically signing out. A role change affects the next permission check,
even before the UI's next poll; in-flight work is not retroactively cancelled.

### Replacement, logout and revocation

- **New login:** `LoginView.post` locks the Profile using a no-op write, reloads
  activation/password hash/role, deletes the old token and creates one new token.
  A new eight-hour lifetime belongs to that explicit login, not restoration.
- **Logout:** the UI captures the old token, immediately clears local state,
  then sends logout. The backend deletes only the presented key, so a delayed
  logout for K1 cannot delete a newer K2. A lost response leaves local sign-out
  complete and server revocation unconfirmed; it does not restore the token.
- **Role change:** [UserDetailView](../../wms-api/warehouse/admin_views.py) updates
  Profile but keeps the token. **Deactivation** deletes the token and marks the
  account inactive; re-enabling requires a new login, not resurrection of K1.
- **Password reset:** `ResetPasswordView` hashes the new password and deletes
  the token in one transaction. Reset/login share the Profile lock: if reset wins,
  login's hash recheck rejects the old password; if login wins, reset deletes
  its token. [AdminDialog](../../wms-ui/src/AdminDialog.tsx) clears the local
  session on self-reset success **or uncertain outcome**, because that write may
  have revoked the token. This differs from retrying a temporary `/me/` failure.

### Delayed responses and a debugging route

`clear()` increments a session generation on login start, logout and relevant
401 cleanup. Login, validation and ordinary authenticated requests capture it;
an older response/error cannot update a newer generation. AbortController reduces
work but is not the correctness guarantee. In [main.tsx](../../wms-ui/src/main.tsx),
the generation also keys WarehouseProvider, discarding the old session's stock
state/drafts. An old successful `/me/` cannot resurrect K1; an old 401 cannot
clear K2. A delayed logout-error message also checks its generation.

**Hypothetical failure:** reload shows “Connection interrupted.” Inspect the
`/me/` request status without exposing its token. Trace `apiRequest` →
`AuthProvider.validate` → `SessionGate`: network/503 should retain storage and
offer Retry; 401 follows the authentication expiry/revocation lookup instead.
A 200 that still fails validation points to `isUser`/response shape or an obsolete
generation. Do not remove generation guards, invent a token renewal, or replay
a password-reset write as a fix. No failure is reproduced or application changed.

Read-only test connections: [session.spec.ts](../../wms-ui/tests/session.spec.ts)
holds `/me/` across reload, checks unchanged expiry, network/503 recovery,
replacement 401, lost logout and late success/401 even with ineffective abort.
[test_authentication.py](../../wms-api/warehouse/tests/test_authentication.py)
controls time at eight hours, replacement and delayed old logout.
[test_administration.py](../../wms-api/warehouse/tests/test_administration.py)
covers current role, disable/re-enable and reset; [test_concurrency.py](../../wms-api/warehouse/tests/test_concurrency.py)
covers reset/login ordering. [self-reset.spec.ts](../../wms-ui/tests/self-reset.spec.ts)
covers confirmed/lost reset responses using an isolated extra fixture; its
intentional hosted skip remains disclosed in Stage 6. None is run here.

Explanation checkpoint: current database access and frontend generation guards
protect different boundaries; a successful new login replaces the server token,
while generation checks stop older browser work affecting its UI.

## Understanding and discussion boundary

The explanation is prepared; independent navigation/debugging by the owner has
not been observed. ORM execution, migration versus seed, locks versus versions/
UUIDs and commit versus response delivery are discussion points, not diagnosed
misunderstandings. The HTTP 400 wording is clarified as requested. Walkthrough 2
adds stored-token versus validated identity, fixed expiry, role change versus
revocation, self-reset uncertainty and generation guards for discussion; no
independent understanding has been demonstrated or diagnosed as missing.
Record actual questions/corrections after discussion. No mastery is claimed and
no quiz is assigned; walkthrough 3 remains for later.

## Owner-led demo sustainment and recovery outline

This is a proposed manual plan; no automation or provider action is created.

1. When retaining/using the independent demo, manually check HTTPS login, API
   health then readiness; record date/deployed SHA and provider warnings. Consult
   [hosting limits](../../wms-api/README.md#hosted-verification-and-remaining-release-gates)
   and Stage 6's dated quota/expiry observations. Verify the actual provider
   expiry before relying on the recorded **31 December 2026, 18:24:01 UTC** date.
2. On failure, distinguish UI routing, cold start and database readiness. Wait/
   retry reads as documented; inspect status and redacted logs. Refresh before
   another uncertain stock write. Do not reset/reseed to force a green probe.
3. Before expiry/destructive recovery, review backup/export options, privately
   preserve data/source/configuration provenance and verify restoration only in
   an explicitly isolated database. Seed cannot recover non-demo data. Without
   a usable backup, disclose data loss. Hosting changes/restores/fresh synthetic
   setup need separate authorization; none happens here.
4. Record real outages/recovery here and coordination in PROJECT.md. Future
   availability is not proven; no automation, coordinator contact, purchase or
   assessment delivery is planned. Sustainment remains open.

## Source and check record

**Walkthrough 1 checkpoint:** read parent `9ca49d534892575265c6eb21f5bba79a2a1382c7`, API
`f76b41f6a69262d39678da36779b6b89e1859ba4`, UI
`547446148aafbb0a491a79704ad7f8286934d845`. All began clean on develop.
Only parent learning/status documents change. No runtime checks, installs,
application edits, service/data changes or release/submission actions occur.
Checks passed: assignment SHA-256 matches the preserved original; **104 local
Markdown links/anchors**, staged/unstaged/new-file whitespace and application
independence passed. Both diffs and this new file were reviewed. Application
trees, HEADs/indexes/main refs and gitlinks are unchanged. The first explicit
clock record was **14:04:30 IST on 2 December 2026**; the review checkpoint was
**14:10:24 IST**, 5 minutes 54 seconds elapsed between these records, with earlier
reading and final handoff additional. This is not precise active effort or a
reset of the 8–12-hour total. Learning/sustainment remain open.

Walkthrough 2 resumed with the existing unstaged PROJECT.md and untracked Stage 7
notes from walkthrough 1; these are extended, not discarded. The source revisions
remain the same. Only parent explanations/status change; no tests, application
imports, live requests, installs or release actions are performed. An interruption
separates the reading segments, so elapsed wall time is not an active-effort total.

Walkthrough 2 documentation checks passed **121 local Markdown links/anchors**,
assignment integrity, whitespace and application-document independence. Reviewed
staged/unstaged diffs and the full untracked notes; only the two existing parent
learning/status files are changed. Application trees, all HEADs/main refs,
indexes and gitlinks are preserved. No tests or live service requests ran.
