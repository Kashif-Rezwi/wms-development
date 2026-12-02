# Stage 6: Verify and deliver

Release review of the accepted [Plan](stage-4-plan.md), current application
source and [Execute evidence](stage-5-execute.md#post-review-execute-gap-closure--2-december-2026).
[PROJECT.md](../../PROJECT.md) remains the sole progress tracker. Application
contracts and reproducible commands remain in the
[UI README](../../wms-ui/README.md), [UI DESIGN](../../wms-ui/DESIGN.md) and
[API README](../../wms-api/README.md).

## Authorization and timing

The user reports an existing Render configuration and authorizes its deployment
after required gaps are resolved. The same request explicitly authorizes staging,
committing, pushing the respective branches and merging to deployment `main`
when ready. This supersedes the earlier prohibition for that reviewed release;
it does not authorize a form submission, paid resources or a database reset.
Publish children before updating parent gitlinks. Inspect production configuration
before a main push can trigger deployment.

The **1 December 2026, 23:59 IST** deadline has passed. No extension is assumed.
Earlier active effort remains unmeasured; this release work does not reset the
**8–12 total active-hour** target. Record observed work windows separately from
precise active effort or passive provider waits.

## Independent Slices 8–13 review

- **8, administration — locally complete:** account lifecycle and revocation
  behavior are implemented. Portable tests cover current-role checks, reset/login
  ordering, concurrent versioned edits and disposable self-reset. Account-list
  refresh rejects older responses and starts after mutations; stale dialogs
  require successful refresh and a separate confirmation using current data.
- **9, responsive/accessibility finish — locally checked:** Chromium scenarios
  cover 320/768/1024/1440px layouts, keyboard login, stock/admin dialog focus and
  containment, Escape/return focus and failure/recovery states. Screen-reader
  certification and exhaustive browser/assistive-technology coverage are not claimed.
- **10, verification — locally complete on SQLite and isolated PostgreSQL:** all
  **82 backend tests** passed in the fresh rehearsal and again in this release
  review. The real-Gunicorn production/proxy smoke check also passed locally.
  Fresh and repeated real-UI/API Chromium runs each passed **24/24**, with no
  skips or flaky results. The four concurrency cases are repository tests, not
  temporary rehearsal assertions. The same **82 tests** also passed on an owned
  local **PostgreSQL 15.14** cluster over TLS, with the four race cases passing
  separately. Render's actual PostgreSQL 18 deployment and persistence remain
  provider checks, rather than inferred from this different-version local run.
- **11, optional indicator — deferred:** required release checks take priority.
- **12, reproducibility/documentation — locally checked:** fresh independent
  application copies installed and ran without parent dependencies. Migrations,
  seed repeatability after changed stock, readiness, role logins, token/non-demo
  preservation and ordinary SQLite restart persistence passed. Evaluator URL,
  HOST/PORT and full noninteractive JSON-reporter contracts are present. Hosted
  URLs, checks and limits now match actual deployment evidence.
- **13, hosting/delivery — partial:** initial reviewed candidates are published
  and deployed successfully through the existing resources. Hosted readiness,
  role access, HTTPS/CORS/SPA and managed-data restart checks pass. Final public
  revisions/package are verified below. Full hosted Chromium runs have disclosed
  failures; quota confirmation and submission remain open. A prepared draft is
  not a submitted assessment.

The current source was compared with the standalone rehearsal input manifest:
**43 API files and 31 UI files**. Only API README, UI README and UI AI_USAGE
changed afterward, for factual release documentation. All runtime, configuration
and test inputs still match the passing rehearsal. This supports the current
**82/24** local claim; the earlier **71/19** counts are historical.

The retained JSON results are `wms-ui/test-results/execute-closure-fresh.json`
(36.7s, 2 December 06:03:38 UTC) and `execute-closure-repeat.json` (34.7s,
06:05:20 UTC). The failed immediate repeat is also retained: **21 passes and
3 sign-in failures**, consistent with aggregate login throttling. The final
repeat respected the existing rate window; no throttle increase or test retry
was used. Reports are local ignored artifacts and are included in the review
package rather than committed as application source.

The isolated PostgreSQL check ran on **2 December, 06:38:02–06:38:20 UTC**:
82 tests in **1.345s**, followed by four concurrency tests in **0.187s**. It used
an owned loopback-only PostgreSQL 15.14 cluster with TLS. Only that owned test
database/cluster was stopped and removed afterward; no Render database was
tested or altered by this run. This closes the previously unperformed isolated
PostgreSQL test gap while retaining the hosted PostgreSQL 18 acceptance boundary.

## Existing Render preflight

Authenticated dashboard observations on **2 December 2026**:

- API `srv-dc7hajrm8hqs7380bqag`, Free Python service in Singapore, source
  `Kashif-Rezwi/wms-api` branch `main`, repository root,
  `https://wms-api-ymqz.onrender.com`.
- UI `srv-dc7hc78m7kps73a9dbb0`, existing static site, source
  `Kashif-Rezwi/wms-ui` branch `main`, root build `npm ci && npm run build`,
  publish `dist`, `https://wms-ui-bs8j.onrender.com`.
- Database `dpg-dc7h1ga9lscs73akrr9g-a`, **Free PostgreSQL 18**, Available,
  Singapore; dashboard actual expiry **31 December 2026**. This date extends
  beyond the requested 14 days after the 1 December deadline (**15 December**).
  Calendar coverage does not prove continuous availability, account eligibility
  or quota headroom. No password or connection secret belongs in these records.
- Initial API/UI deployments used the old `main` commits and failed before
  the reviewed implementation was published: missing `requirements.txt` for API,
  `npm ci` failure for UI. These failures do not test the current candidate.

The API initially listed the incorrect allowed host `wms-api.onrender.com` and
lacked explicit production-mode/proxy/CORS settings. Corrections are now saved
and read back: production mode, debug disabled, exact API hostname, trusted HTTPS
proxy and exact UI CORS origin, Python 3.13.7, `sh scripts/build.sh`,
`sh scripts/start.sh` and `/ready/` health path. Its database URL selects the
existing Free PostgreSQL hostname; there is no `SQLITE_PATH` override.

The UI's placeholder API origin is corrected to the existing HTTPS API; Node
24.14.1 and the `/*` → `/index.html` SPA rewrite are saved and read back. The
three configured hosted usernames match `demo_admin`, `demo_auditor` and
`demo_technician`; their private passwords were checked as distinct, 12–128
characters with no whitespace. No credential is included in candidate source
or these records. The user separately authorized official Render CLI access;
its temporary seven-day authentication material stays outside the repositories.

Both auto-deploy settings were temporarily paused for controlled release and
restored to the user's `main`-based automatic deployment after publication.
Saving existing build/start settings also caused attempts to build old `main`:
those failed on missing script files before application/database setup ran.
These are actual failed provider attempts, not current-candidate verification.
No destructive database reset is required. Account free eligibility/card history
and quota headroom remain unverified: the available API did not expose those
details, and the native dashboard controls could not reliably be reached.

## Initial published and deployed candidate — 2 December 2026

The authorized child publication and main promotion succeeded:

- API `develop`: `ea7ef1440780e40e10fbe8099e40b17a8ede05ff`;
  deployment `main`: `fdc5c5473f724b8d25fa853e8500c14155f850ff`.
- UI `develop`: `23842e7c31f78639c3f362a38b52eb66958070ed`;
  deployment `main`: `ae629d5f71aba7c704deed3ab9d8d80d7896c36a`.

Both develop/main source trees compare identical. These are verified release
checkpoints, **not final submission SHAs**: final documentation updates may create
later revisions and require another deployment check. Both child checkouts are
clean on `main` at the 06:51:08 UTC Git checkpoint. Parent documentation and child
gitlink changes remain uncommitted at that checkpoint.

Independent anonymous checks returned **HTTP 200** for both exact GitHub commit
records and both source archives, without login, cookies or an authorization
header. Hashing the downloaded archives against the rehearsal manifest matches
all **43 API / 31 UI** runtime/test inputs; only API README and UI README/AI_USAGE
documentation differ. Thus the published runtime source is the source that
received the recorded local acceptance checks.

Render reports API deploy `dep-dc7rt4eq1p3s73ego07g` live at
**06:46:44.651661 UTC**, and UI deploy `dep-dc7rt4m8bjmc73cmj14g` live at
**06:45:55.302305 UTC**, at the exact respective main revisions above. API logs
show production checks, migrations and seed completing successfully.

Actual hosted preflight checks pass: `/health/` and `/ready/` return **200 JSON**;
all three role accounts log in, read `/me/` and warehouse data. Initial warehouse
data has **25 locations, 8 occupied and 16 free storage slots**. Dashboard and
users endpoints return the expected 200/403 by role. HTTPS/HSTS is present;
the exact UI origin receives CORS permission and an untrusted origin does not.
Direct `/login`, `/users` and `/dashboard` UI paths return 200 through the SPA
rewrite. These route checks do not replace the hosted browser workflow run.

The subsequent hosted browser and restart checks are recorded below. The optional
disposable-admin self-reset fixture was intentionally not configured on the hosted
database; both isolated local runs passed it. No hosted database reset occurred.

## Final candidate and hosted acceptance

The final published `main` revisions are:

- API **`359822fbfb6f2d54af76d08217c19dc9e9e1283f`**;
  Render `dep-dc7s7ad9el5s73930b70` live **07:08:34.798047 UTC**.
- UI **`d5ad1a130c55ee2309335983f935e64caad91f91`**;
  Render `dep-dc7s7adg1s2s73fvsoqg` live **07:07:35.677834 UTC**.

Anonymous GitHub commit/archive access returned 200; every downloaded file matches
the clean child checkout. All runtime/test/configuration inputs still match the
passing standalone rehearsal; only factual README/AI_USAGE release documentation
changed. The final rollout also passed readiness/direct SPA checks and preserved
the same opaque token, every stock field and all account state across repeat
migrate/seed and deployment. Automatic deploys from `main` are restored.

Two full hosted Chromium runs each had **21 passes, 2 failures, 1 skip**. The first
hit the 25-second administration allowance and a connection reset during create.
The second used `npm test -- --timeout=90000`; it hit a dashboard-read connection
reset and a five-second login expectation while sign-in was pending. A focused
administration/stock-recovery repeat passed **2/2 in 41.9s** (administration 31.8s).
No assertion, throttle or mutation retry was changed. Provider logs inspected
for these windows showed no matching exception/worker timeout or 429/500/503
record; the transport cause is unproven. The full hosted suite is not green.
The skipped test requires the deliberately local-only extra self-reset admin.

The first hosted full JSON was overwritten by Playwright output cleanup. The full
second report and focused report are retained outside that directory with request
authentication redacted. The original full local reports were recovered from the
verified earlier archive; both local 24/24 results remain intact. The UI README
now explains report retention before repeat runs.

An ordinary Render API restart was explicitly triggered and reported successful.
At **07:01:24 UTC**, the same token, all warehouse revisions/location versions/
pallet UUIDs/values, and all account IDs/roles/activation/versions were unchanged.
The baseline included one uniquely owned pallet and non-demo auditor. Cleanup
checked its original UUID/version/values, unloaded only that pallet and disabled
confirmed owned accounts. All eight original pallets survive; only the three
demo accounts are active. Disabled test account records remain intentionally.
Public HTTP endpoints also return 301 to HTTPS. No new service/database, paid
upgrade, payment method, demo password change or form submission was performed.

The refreshed package at `/private/tmp/wms-review-20261201-oxmztltd/wms-review.zip`
contains the **43 API / 31 UI** files at the final SHAs, current source hashes,
full retained local/hosted JSON, isolated PostgreSQL/standalone evidence,
sanitized hosted/persistence/deploy records and a submission draft. ZIP integrity,
all source hashes, rehearsal correspondence and private-secret exclusion pass.
SHA-256: **`b35fed27392a668b7e5ddbd702d3ce5a150275ce8b0ab3c8b2470c3b4bb8cdcb`**.
The parent is excluded from that application delivery package.

## Remaining evidence before delivery

1. Confirm workspace free instance-hour/build/bandwidth headroom and any
   account-specific eligibility restriction. Existing resources are Free, but the
   public API does not expose these totals; user input was requested. No payment
   or upgrade was required by these deployment actions.
2. Retain the disclosed hosted transport/timing failures; investigate if they
   recur. Do not describe the hosted suite as fully passing. Screen-reader
   certification and exhaustive failure coverage remain unperformed; the optional
   indicator stays deferred.
3. Resolve missed-deadline handling and obtain separate authorization before the
   single form submission. Use the final full SHAs above and private password
   fields. Qualified availability through 15 December remains sustainment work;
   the verified 31 December database expiry provides calendar coverage only.

Assignment SHA-256 remains
`781567f428ff0c028353f9fd702194ef5e7c4eaf6e9098e66b53aa7bef2f2a5c`.
Current documentation checks pass **82 local Markdown links/anchors**, assignment
integrity, staged/unstaged/new-file whitespace and application independence.
The final deployment and managed-data restart persistence are verified; quota,
hosted test reliability, submission and future availability remain open. The
overall Execute/delivery phase is not marked complete while these gates remain.

The observed release-work window is **11:47:22–12:42:13 IST on 2 December** at
this check, about 55 minutes elapsed including provider/browser/authentication
waits and an interruption. This is not a precise active-effort measurement or a
claim that Slice 13's shared 30-minute allowance was met. Earlier active effort
remains uncertain, so total 8–12-hour compliance cannot be established. No deadline
extension is assumed. Authorized parent publication records these final child
pins and the evidence; it does not submit the assignment or close the open gates.
