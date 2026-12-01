# Stage 3: Design

This records development reasoning for the reviewed
[Frame](stage-1-framing.md) and [Explore](stage-2-explore.md). Application
decisions belong in [UI DESIGN.md](../../wms-ui/DESIGN.md); the proposed
wire/setup contract belongs in the [API README](../../wms-api/README.md).
[PROJECT.md](../../PROJECT.md) remains the single lifecycle tracker.
This task produces documentation only and stops before Plan.

## Consequential choices and trade-offs

**Choose seven completed days of reproducible samples.** Explore considered
stock-change records and six closing days plus a live partial day. The simpler
option requested for Design meets the brief's explicit allowance for samples:
generate stable values from each completed UTC date, label them synthetic and
keep current database counts separate. A fixed seven-row seed would become
stale during the demo; a date function keeps seven days available without
cron, GET-side writes or future fixture rows. No history model/event log is
needed. The limitation is deliberate: this chart cannot audit real activity.
The exact formula and response fields are owned by the application documents.

**Keep opaque tokens and current database permissions.** Eight-hour absolute
expiry and one token per user keep the session lifecycle small. Design
supersedes Explore's memory-only recommendation: `sessionStorage` retains the
token across reloads, but `/api/auth/me/` must validate it and fetch current
permissions before protected content appears. Restoration never extends
expiry. Logout or `401` clears stored/in-memory session state; temporary
network/server failures retain the token with retryable feedback. The trade-off
is browser-readable storage, so this does not protect a token from XSS. Role
changes retain the token but change permissions; disabling/reset revokes it.
Last login replaces the previous token.
Self-reset signs out, while self-disable/demotion and last-admin removal are
guarded. There is no JWT reopening or refresh subsystem. Profile locking and
password-hash rechecks prevent a login validated before reset from minting a
token afterward; logout deletes only its presented key. Login throttling is
bounded per process, not claimed as distributed attack protection.

**Serialize writes for a 24-slot warehouse.** A singleton first write inside
the stock transaction obtains the write lock before reading versions/state.
This is important on SQLite, where upgrading a deferred read transaction can
fail and row-lock helpers provide no safeguard. PostgreSQL serializes the
same singleton update. Persistent slot versions plus new pallet UUIDs reject
stale load/unload intentions even after reuse. The trade-off is serial stock
writes, acceptable at this scale. [SQLite transactions](https://www.sqlite.org/lang_transaction.html),
[Django atomic/error handling](https://docs.djangoproject.com/en/5.2/topics/db/transactions/)

**Read a coherent snapshot and reconcile uncertain writes.** Locations,
pallets and revision must be one SQL statement, with counts derived from its
rows. PostgreSQL Read Committed can expose different commits to separate
queries. Prepare mutation response data before releasing its lock and send
only after commit; do not turn a later read failure into a purported rollback.
An interrupted request can have committed, so the UI refreshes before a new
deliberate action. No operation ledger means some sequences remain uncertain;
report current state honestly instead of inventing exactly-once confirmation.
[PostgreSQL isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

**Keep the frontend small and accessible.** Context plus native fetch is enough
for one shared snapshot and session. Two-second visible-session polling leaves
room for the five-second freshness target; version/generation guards handle
late responses. A maintained modal primitive avoids building focus behavior
from scratch. CSS and a seven-bar SVG avoid a component/chart platform. Warm,
stale, failed and uncertain states remain core UI behavior. The user's library
is a separate late integration for server reachability, never stock freshness
or automatic mutation retry.

**Bootstrap once, then preserve live state.** Stable demo ownership prevents
username takeover. The API seed contract first inserts the singleton without
overwriting an existing row, then locks it before seed reads or other changes;
it never relies on locking a missing row. Atomic initial warehouse setup
creates the structure, eight pallets and initialization flag together.
Repeated seeds update owned accounts and missing structure, but cannot
resurrect a pallet already unloaded.
Unchanged supplied passwords do not rotate tokens. Sample history is generated
reproducibly and needs no database seed. This meets repeatability without a
destructive reset or public test-only endpoint.

## Compatibility and checks to carry forward

The proposed baseline is Node.js 24 LTS with React/Vite, and Python 3.13 with
Django 5.2 LTS plus compatible DRF. Official compatibility references support
these families; exact patch pins and installations remain untested. Keep
local evaluator commands/env mapping independent of hosted PostgreSQL and
production serving. [Node releases](https://nodejs.org/en/about/previous-releases),
[Vite prerequisites](https://vite.dev/guide/),
[Django Python support](https://docs.djangoproject.com/en/5.2/faq/install/),
[DRF requirements](https://www.django-rest-framework.org/#requirements)

The application documents own the detailed focused verification list. Its
highest-risk checks are competing stock writes, stale unload after reuse,
committed write with a dropped response, login/reset ordering, old-token
logout after a newer login, seed twice/after unload, UTC date rollover and
two-session freshness. These are future execution obligations, not test results.

## Review and remaining work

The API draft received independent integrity review. It corrected response
snapshot timing, atomic bootstrap and actor activation rechecks; the review
also confirmed that role changes may keep tokens when permissions read current
roles. UI decisions use the same fields, version guards, history semantics,
session policy and error categories. No application document links to or
depends on a separate coordination repository.

No unresolved product decision blocks Plan. Exact dependency patch pins and
visual refinement remain implementation choices within these decisions.
Render eligibility, available capacity, database expiry and real hosted
durability stay later deployment gates. Updating the UI setup README and AI
disclosure to describe subsequent actual work is still a delivery obligation.

## Validation and observed effort

**Initial Design checks (historical):** local references/heading anchors, unresolved
placeholders, whitespace, application independence, shared contract decisions
and sample-formula bounds passed. The parent/UI/API unstaged and staged whitespace
checks passed. Diffs and new documents were reviewed. Assignment SHA-256,
completed stages, instructions/configuration, Git HEADs/indexes/branches and
all non-design application files match the preservation baseline. No runtime
tests, installations or live service checks were performed.

The initial recorded check was 19:23:32 IST on 1 December 2026; work resumed
after interruption at 19:55:18 IST. The closing recorded check was at
20:04:57 IST: an observed span of 41 minutes 25 seconds, including the
interruption, tool round trips and parallel reviews. Active human effort and
the cumulative project total were not separately measured; this span is not
an active-hour total or a reset of the 8–12-hour budget.

**Close-out review:** session restoration, failure handling and expiry agree
across UI/API and this summary; Explore's original storage advice is labelled
superseded. The UI references the existing API session checklist, and the
resolved API follow-up note is removed. Seed bootstrap now creates the
singleton before acquiring its lock, without overwriting existing state.
Staged and unstaged diffs were reviewed. Local links/heading anchors, the UI's
API checklist anchor (checked against local API content), whitespace in all
three repositories and assignment SHA-256 passed. Application documents stay
self-contained; stock safeguards, current permissions and synthetic history
sections are unchanged. No runtime, browser, database or deployment checks
were run; implementation and hosting gates remain as described above.

Source revisions remain parent `39a426ace10cd52e3c323175e35905584c78a94b`,
UI `5e4f46798cbf8c172eeb620ff9d416f7adab66ee` (detached), and API
`d502ca2461b754d3018055ac5674627c2198216b` on develop. At close-out start,
PROJECT.md and this document were staged in the parent, UI DESIGN.md was
staged in the UI, and API README was staged in the API; no unstaged changes
were present. Those exact index versions remain preserved. This close-out
adds only unstaged revisions to those four documents and the Explore note;
all other files, HEADs, branches and submodule pins match the starting state.
Plan has not begun.
