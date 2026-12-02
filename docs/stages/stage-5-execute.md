# Stage 5: Execute

Execution evidence for the accepted [Plan](stage-4-plan.md).
[PROJECT.md](../../PROJECT.md) remains the single progress tracker.
Application setup/results belong in the [API README](../../wms-api/README.md);
the [UI design](../../wms-ui/DESIGN.md) and agreed API contracts are preserved.

## Slice 1: API foundation, data and repeatable seed

Only this slice was authorized. Added API-root Django/DRF configuration,
pinned requirements, constrained models and an initial migration, the atomic
seed command, public probes, focused tests, placeholder environment values
and evaluator seed/readiness configuration. An ignored API virtual environment
was created. Python 3.13.7, SQLite 3.53.4, Django 5.2.19 and DRF 3.18.3 were
actually exercised; dependency pins match the installed environment.

The dependency choice retains the selected Django 5.2 LTS family. Current
[Django release information](https://www.djangoproject.com/download/) and
[DRF requirements](https://www.django-rest-framework.org/#requirements) were
checked, then compatible packages resolved, pinned and installed locally.
Initial sandbox DNS restrictions prevented downloading; the same authorized
install succeeded with network access. Loopback HTTP checks likewise required
permission to bind a local socket; they succeeded once that restriction was
removed. Neither was an application test failure or an approval rejection.

The development guide's old claims that no application tooling existed and
runtime checks were inapplicable were removed. Its reusable verification
procedure now applies to the implemented API without copying its commands.

## Understanding the implementation

The **models** describe records, relationships and rules in Python. The
generated **migration** is the versioned instruction for creating the tables,
foreign keys, uniqueness rules and check constraints in a **database**.
Running migration creates structure, not demo stock; `seed_demo` supplies data.
The same model/migration source supports local SQLite and the separately
configured PostgreSQL backend; PostgreSQL execution has not been tested yet.

Seeding validates the six supplied values, then starts one transaction. Its
first data statement inserts the singleton if absent without overwriting an
existing row. A no-op update locks that row before reading setup state or
changing accounts/stock. It checks demo ownership, creates missing structure
and applies initial stock only when initialization has not committed before.
Any later error rolls the seed back, including newly created accounts and the
singleton. Lock contention produces a controlled rolled-back command failure.

Repeat setup repairs missing empty structural rows and updates owned accounts,
while preserving live stock, slot versions, revision and shuttle values.
An unrelated username is never adopted. Matching passwords are checked without
the Django setter that could silently upgrade a hash; this honors the agreed
no-rehash behavior. Token-preservation behavior with real authentication and
repeat-after-Unload remain deferred to their owning slices.

## Verification performed

Working directory was the API repository root; commands used its Python 3.13
virtual environment and a disposable `DJANGO_SECRET_KEY`. No default local
or hosted database was used. The focused suite explicitly selected SQLite
memory storage, and Django created/destroyed its separate test database:

```sh
SQLITE_PATH=:memory: .venv/bin/python manage.py test warehouse --noinput
.venv/bin/python -m pip check
.venv/bin/python -m pip install --no-cache-dir --no-index -r requirements.txt
```

**23 backend tests passed.** They check evaluator database precedence,
fresh/repeated seed, all six required credentials, ownership/stock collision
rollback, preservation of changed live data and unrelated records, matching
password hashes, database constraints, readiness and public uncached CORS probes.
Test-only fast password hashing is not used by application settings.

An additional CLI/HTTP verification created three separate files inside an
owned temporary directory and removed them on exit. It supplied six disposable
credentials, a fresh local secret and an intentionally unusable hosted URL;
the explicit SQLite paths won. With normal password hashing it verified:

- Fresh `migrate --noinput` and `seed_demo` produced 25 locations, eight
  pallets, one shuttle and three accounts whose supplied passwords worked.
- Health returned `200` without initialization; readiness returned `503`
  before seed and `200` after successful initialization.
- A missing supplied password failed without seed writes. A collision on the
  third demo account rolled back the earlier accounts and new singleton.
- Repeat seed preserved an exact snapshot after changing stock/versions/shuttle
  and adding an unrelated user and pallet; supplied password hashes stayed stable.
- Two independent concurrent seed processes both exited successfully, with
  exactly one complete initial dataset and no duplicate accounts/fixtures.
- An ordinary `runserver 127.0.0.1:<port> --noreload` stop/start retained the
  full account/warehouse snapshot and successful readiness.
- `manage.py check`, `makemigrations --check --dry-run` and `migrate --check`
  passed against the explicitly isolated file database; dependency consistency
  and the pinned requirements file also passed.

Staged and unstaged diffs and new files were reviewed. Python syntax, changed-file
whitespace, local links/heading anchors, evaluator configuration/protected-variable
rules and original assignment SHA-256 checks passed. A before/after comparison
confirmed the UI, completed stages, API contracts from Models onward, Git HEADs,
exact indexes, branches and submodule pins were preserved. There are no default
SQLite files in the API root. No Playwright or UI check was attempted.

**Slice 1 handoff (historical):** the checkouts started clean on develop: parent
`ff606e8a3d4deb0723217963bdb08edc142f2ca3`, UI
`63a2f32910f4627512327bed0a2a745433193f41` and API
`fcf71e10bef92e11ed4c42e972279e8ac87a9b9c`. All changes remain unstaged,
including the new source/migration/test files and this execution record. The
virtual environment is ignored; no credentials, database files or runtime
reports were added to source. No staging, commits, pushes or hosting occurred.

## Effort, risks and next handoff

This slice began at **21:33:20 IST on 1 December 2026**, against a 45-active-minute
allowance. The closing evidence checkpoint at **21:49:22 IST** records
**16 minutes 2 seconds elapsed**, including reading, implementation, focused
checks, explanation, documentation and brief dependency/network/tool waits.
Active time was not separately instrumented; this observed session span is an
upper bound at that checkpoint, not a precise human-active measurement. Final
preservation checks followed. The 45-minute allowance has not slipped. Earlier
active effort remains unmeasured; no extension or reset is assumed.

The unstarted slices retain **405 minutes (6 hours 45 minutes)** of nominal
allowances plus the **30-minute contingency**: **7 hours 15 minutes still
forecast after this slice**, excluding later active maintenance and review
waits. Add this slice's actual effort to prior effort, not to a fresh 8–12-hour
budget. The deadline shortfall remains; finishing the foundation does not make
the remaining forecast fit tonight. Reassess after the early hosting checkpoint.

At the Slice 1 handoff, next was review, then the Plan's early hosting/persistence
checkpoint if authorized. No hosting activity started in Slice 1; provisioning,
deployment, commits and pushes retain separate authorization requirements.
Authentication is still Slice 3, and no later slice has been implemented.
The eight-hour opaque-token/sessionStorage/restoration policy remains unchanged.

Remaining runtime gaps: PostgreSQL, authentication/expiry/token preservation,
repeat-after-Unload and all business APIs, UI/Playwright, full evaluator
reproduction and hosting/durability gates. Accurate UI AI_USAGE updates remain
a later authorized documentation obligation: AI assisted this implementation,
test authoring, inspection, checks and the matching-hash correction. The UI
repository was not changed in this task.

## Slice 2: hosting preflight and deployment proposal

**Historical reviewed preflight:** the findings below describe Slice 2's
foundation-only candidate; later authentication work does not verify hosting.

This is a read-only preflight/proposal, not a passed account-eligibility or
hosted-persistence gate. Slice 1 is reviewed. No application/configuration
changes, installs, resource creation, deployment or authentication work were
authorized or performed in Slice 2. Application decisions remain in their
owning documents; the details below are an unimplemented deployment proposal.

### Access evidence and account gaps

No Render connector or installed Render CLI was available. The environment
had no `RENDER_API_KEY`, and the documented CLI configuration file was absent;
no key/token values were read or generated. The agent-browser skill could not
attach to Chrome via CDP. Desktop browser-tab access was unavailable, and
native Chrome navigation attempts were stopped by concurrent UI-state guards
before reaching the Render dashboard. No Render sign-in or authorization was
performed. An existing warehouse UI tab alone proves neither workspace
ownership, resource eligibility nor its database's lifetime.

Consequently, all account-specific facts remain **unverified**: workspace
plan/card-free eligibility and restrictions; free PostgreSQL slot availability;
regional compute capacity; instance hours, pipeline minutes and bandwidth
remaining; existing service consumption; database storage used; and any
existing database's creation/expiry timestamps. No existing database is
selected for reuse. An authenticated read-only dashboard/API inspection must
resolve these before approving creation or reuse; do not replace another
database or infer that an available free slot exists.

### Published limits and lifetime assessment

Current [Render free-service documentation](https://render.com/docs/free)
states one active Free Postgres database per workspace, 1 GB storage and
expiration 30 days after creation. An expired database is inaccessible; its
upgrade grace period is not extra usable demonstration time. Free web-service
hours total 750 per workspace per calendar month. Bandwidth and pipeline
allowances are shared, and exhaustion can suspend services or block builds.
These are provider limits, not verified account headroom.

The required period ends **15 December 2026, 23:59 IST** (14 days after the
unchanged deadline). **Inference:** a new Free database created around
1 December should outlast that date under the published 30-day rule; its
actual creation/expiry can only be confirmed after authorized creation. Reuse
requires reading the existing database's actual expiry and confirming it is
strictly later than the required end, along with ownership, data and capacity.
Neither database age nor a resource name is adequate evidence.

A continuously active API from the first preflight clock check, **21:57 IST
on 1 December**, through the required end would use about **338 hours**.
That is a conservative planning calculation, not a usage reading. The actual
remaining workspace hours must cover this API plus other services; build and
bandwidth headroom must separately cover API work and the later static UI.
Sleep can reduce runtime usage but is not the basis for claiming sufficient
quota. Quota/capacity and the qualified availability period remain open gates.

### Concrete minimal proposal and missing production configuration

- **Resources:** one Free Python web service sourced from the independent
  `wms-api` repository root, plus a dedicated Free PostgreSQL database in the
  same region. Use the database's internal TLS URL, which the existing parser
  supports with `sslmode=require`. Select the Free compute tier explicitly;
  do not add a payment method, paid disk, worker or cron. Exact workspace,
  region availability, names and database version remain to be verified.
  [PostgreSQL connections](https://render.com/docs/postgresql-creating-connecting)
- **Runtime/source:** pin `PYTHON_VERSION=3.13.7` to the locally exercised
  runtime rather than Render's default. Add and test a compatible pinned
  Gunicorn dependency, which is currently absent. Proposed start command is
  `python -m gunicorn config.wsgi:application --bind 0.0.0.0:$PORT --workers 1 --threads 2`.
  It is not runnable from the current requirements. Deploy an explicitly
  reviewed published commit with auto-deploy off; the existing foundation
  commit is not yet a production-ready candidate.
  [Python version](https://render.com/docs/python-version),
  [web-service binding](https://render.com/docs/web-services),
  [manual deploy control](https://render.com/docs/deploys#manual-deploys)
- **Environment:** set a private random `DJANGO_SECRET_KEY`,
  `DJANGO_DEBUG=false`, exact `DJANGO_ALLOWED_HOSTS` and `DATABASE_URL`.
  Leave `SQLITE_PATH` absent, not empty, so it cannot override PostgreSQL.
  Add a hosted-only guard rejecting SQLite/missing database configuration,
  plus a bounded PostgreSQL connection timeout. Set `CORS_ALLOWED_ORIGINS`
  to the eventual exact UI HTTPS origin; keep it empty for this API-only
  probe until that origin is known. Supply all six `EVAL_*` values privately
  using hosted `demo_admin`, `demo_auditor`, `demo_technician` and three distinct
  disposable passwords matching the existing policy. Do not import local
  `.env` or the evaluator-only signing key into hosting.
- **HTTPS configuration:** add environment-scoped trusted-proxy HTTPS handling
  (`SECURE_PROXY_SSL_HEADER`) and redirect policy (`SECURE_SSL_REDIRECT`)
  after checking Render's forwarded-header behavior, preserving evaluator
  loopback HTTP. Run Django's deployment checks against
  the actual production configuration and review applicable findings.
  No Django static assets/admin pages exist in this JSON-only slice, so do
  not add WhiteNoise/collectstatic merely because a quickstart includes them.
  [Django deployment guidance](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/),
  [trusted proxy setting](https://docs.djangoproject.com/en/5.2/ref/settings/#secure-proxy-ssl-header)
- **Build/setup:** propose a fail-fast build sequence:
  `python -m pip install -r requirements.txt`, then
  `python manage.py migrate --noinput`, then `python manage.py seed_demo`.
  These are proposal steps, not commands run in this preflight. Put the
  reviewed sequence in the API's build script only when application edits
  are authorized. Free services lack shell/one-off jobs, and pre-deploy
  commands require paid compute, so this cannot depend on either. Database
  migrations/seed can have committed before a later deployment failure;
  a failed deploy does not imply database rollback. Keep later migrations
  compatible with the currently live revision.
  [Render Django build preparation](https://render.com/docs/deploy-django),
  [deploy phases](https://render.com/docs/deploys#deploy-steps)
- **Readiness:** configure Render's health-check path as `/ready/`, with
  `/health/` reserved for independent process reachability. Start only the
  production server at boot, not reseeding on every wake. Existing PostgreSQL
  configuration, migrations and seed are a starting point; their hosted
  behavior is not proven by the local SQLite checks.

This proposal publishes only the Slice 1 probes. It does not provide login,
warehouse workflows or a submission-ready application. No resource should be
created until missing production changes are concrete/reviewed and separate
commit, push, provisioning and deployment permissions are obtained as needed.
The Render direction remains conditional; the already documented database
contingency is considered only if an actual Render constraint prevents it.

### Checks required after separate authorization

1. Before creation/reuse, verify the authenticated workspace, card-free tier,
   active free-database count, resource capacity and all remaining quotas.
   For reuse also inspect actual expiry and confirm the database belongs to
   this project with no unrelated workload; do not migrate an unverified store.
2. After creating an approved dedicated database, record its actual expiry,
   region/version/tier and usable storage. Confirm PostgreSQL is selected,
   run migrations and seed noninteractively, and verify migration state plus
   25 locations, eight initial pallets, one shuttle and three supplied accounts.
   Validate passwords privately without exposing them in logs.
3. Check HTTPS probe JSON and no-store headers: `/health/` active and
   `/ready/` ready after initialization. An isolated uninitialized or
   unreachable database must produce `503 not_ready`; do not disrupt a reused
   or shared database to test failure. Validate allowed Host, proxy/redirect
   behavior and exact-origin CORS; no authentication endpoint is expected yet.
4. Using an authorized database client, capture a non-secret row fingerprint
   including stable IDs, counts, quantities, versions and original loaded-at
   values. Restart only the API against the same managed database; confirm
   readiness and the unchanged fingerprint afterward. Repeat seed/redeploy
   must preserve existing data; recreating fixture counts alone is not proof
   of persistence. Free Render shell is not assumed: use an approved TLS
   client connection for the queries (the external TLS URL for a local client),
   without logging connection credentials.
5. Record the exact deployed revision, URLs, actual expiry, quota readings,
   startup/recovery limitations and any failed/skipped checks. The 14-day
   calendar availability obligation remains future sustainment evidence.

None of these hosted/runtime checks ran here. Prior Slice 1 results remain
historical local evidence, not a PostgreSQL or Render verification claim.

### Slice 2 handoff, effort and remaining forecast

All three repositories started clean on develop: parent
`1309dd39feceb3a686e02c82833c998faf2e410b`, UI
`63a2f32910f4627512327bed0a2a745433193f41`, API
`d0c4918f9237248bfb7980fbe7d64795f85c9070`. The old unstaged Slice 1 notes
above describe that historical handoff. Slice 2 changes only PROJECT.md and
this record, unstaged; application files, contracts, assignment, HEADs,
indexes and submodule pins are preserved.

The preflight began at **21:57:00 IST on 1 December 2026**, targeting 15 active
minutes. The closing evidence checkpoint at **22:06:35 IST** records
**9 minutes 35 seconds elapsed**, including source research, access attempts,
proposal writing and tool waits. Human active time was not separately metered;
the observed span remains within the allowance. Local links/heading anchors,
staged/unstaged diff and whitespace reviews, timezone/forecast arithmetic,
assignment SHA-256 and exact file/Git-state preservation checks passed.
Both applications remain clean; only these two parent documents are unstaged.
No application/runtime or hosted persistence checks were run in this slice.
Account access and runtime persistence remain unverified, so the full hosting
gate has not passed even though this preflight/proposal is ready for review.

Slices 3–13 retain **390 minutes (6 hours 30 minutes)** nominal work plus the
unchanged **30-minute contingency**: **7 future active hours**, before later
maintenance and any extra work needed to resolve inaccessible account facts.
The shared 30-minute deployment/delivery pool in Slice 13 is untouched; this
preflight did not consume it. At preflight start only **122 minutes** remained
before the deadline, so the future forecast already exceeded that window by
**4 hours 58 minutes**, before review/waits. Add actual Slice 1/Slice 2 effort
and earlier unmeasured work; do not reset the total 8–12-hour budget or assume
an extension. Review the proposal/account gaps before any further authorization.
Slice 3 authentication has not begun.

## Slice 3: backend authentication and current permissions

**Reviewed Slice 3 evidence:** the handoff below precedes the authorized UI work.

Only Slice 3 was authorized. Implemented login, `/api/auth/me/` and logout,
the expiring opaque-token authenticator, reusable role permission classes,
the JSON error handler and process-local login throttle. Existing token
tables suffice: no model, migration, seed, probe or dependency change was
needed. The API README distinguishes implemented authentication from the
unimplemented business endpoints and unchanged frontend restoration contract.

The installed DRF authentication, exception and throttling source and
[official authentication guidance](https://www.django-rest-framework.org/api-guide/authentication/),
[throttle limitations](https://www.django-rest-framework.org/api-guide/throttling/)
were reviewed. Login verifies the password outside the transaction without
a hash-upgrade setter; its first transactional data statement locks Profile
with a no-op write. It reloads account/hash/role before updating last-login
and replacing the sole token atomically. Database errors leave the transaction
before becoming retryable JSON errors; failed replacement preserves the old
token and last-login. Reset/admin handlers and their race checks remain Slice 8.

### Authentication versus authorization

**Authentication** identifies the account presenting a valid, unexpired token.
Every protected request loads its current activation and Profile from the
database. **Authorization** then decides whether that role can perform an
action; staff/superuser flags do not bypass the application roles. The reusable
classes are tested with test-only capability views, not later business APIs.
Future mutation handlers still need the agreed in-transaction access recheck.

`/me/` returns the current identity and permissions. It neither replaces the
token nor changes its creation time, so repeated reads or a later browser
reload cannot extend the eight-hour deadline. An expired/revoked token returns
`401`; a database outage returns retryable `503` rather than falsely revoking
the session. Logout deletes only the presented key, even when expired; a
delayed logout with an older key cannot delete a newer login's token.

Frontend sessionStorage persistence, restoration before protected content,
logout/401 cleanup and retryable temporary-failure states remain requirements
for Slice 4. No browser storage or UI work is implemented in this slice.

### Slice 3 verification and limitations

From the API root, using its existing Python 3.13 environment and explicitly
isolated SQLite storage:

```sh
DJANGO_SECRET_KEY=isolated-auth-tests SQLITE_PATH=:memory: .venv/bin/python manage.py test warehouse --noinput
DJANGO_SECRET_KEY=isolated-auth-check SQLITE_PATH=:memory: .venv/bin/python manage.py check
DJANGO_SECRET_KEY=isolated-auth-check SQLITE_PATH=:memory: .venv/bin/python manage.py makemigrations --check --dry-run
```

**51 tests passed:** 23 prior foundation checks plus 28 authentication,
permission and error checks. These cover invalid/missing/unknown/inactive
credentials, strict JSON fields, preserved password whitespace, exact controlled
expiry and reads without renewal, token replacement, delayed old logout,
idempotent presented-key logout, current roles/activation/missing profiles,
capability denials, no staff/superuser bypass, unchanged-password seed/hash/token
preservation, transactional replacement rollback, retryable database errors
and 60 attempts/minute/IP with Retry-After and window recovery.

One initial test failure came from replacing the token model itself while
injecting a database error, which also replaced its exception class. The
fixture was corrected to fault the database query directly; the complete
suite then passed. Assertions were retained. Django system checks and migration
drift checks passed, with no new migrations needed.

A separate HTTP rehearsal migrated/seeded one temporary SQLite file with
normal password hashing and an unusable hosted URL deliberately overridden
by `SQLITE_PATH`. The real server passed login/me/logout and uncached JSON
errors, replacement/delayed logout, current roles/inactive accounts, seed/token
preservation, controlled token-age expiry and expired-token logout. Two
concurrent HTTP logins both completed and left exactly one valid token.
The temporary database was removed and server stopped; no default or hosted
database was used. Local socket access required sandbox permission, as in
Slice 1; no hosting/provisioning was involved.

The throttle is a per-process locked local-memory cache, not distributed abuse
protection. Direct peer IP is used; arbitrary forwarded headers cannot evade
the local limit. Hosted proxy trust/client-IP configuration remains unverified,
so clients behind an unconfigured proxy would share its limit. This is a
hosting follow-up, not authorization to change hosting here.

Remaining gaps: PostgreSQL runtime behavior, admin/reset workflows and races,
business-operation permission integration, UI restoration/Playwright, full
evaluator reproduction and the existing hosting eligibility/durability gates.
No password-reset race or frontend outcome is claimed from these backend checks.

### Slice 3 effort and handoff

Slice 3 began at **22:13:13 IST on 1 December 2026**, with a 35-active-minute
allowance. The first implementation/test segment ran through **22:18:32 IST**
(5 minutes 19 seconds observed, including tools). The continuation's first
clock check was **22:44:15 IST**; the intervening **25 minutes 43 seconds**
were not metered for active work and must not be called active development.
The closing evidence checkpoint at **22:48:06 IST** records **34 minutes 53 seconds
wall time**, of which the two observed working segments total **9 minutes 10 seconds**
including tools. Human-active time was not separately instrumented; the
unmetered gap is not silently charged as development or erased from deadline
time. The observed working segments remain below the 35-minute allowance;
there is no measured active overrun to allocate to contingency.

Staged/unstaged diffs and new files were reviewed; Python syntax, whitespace,
links/heading anchors, assignment SHA-256, preserved session/other application
contracts and before/after file/Git-state checks passed. All three checkouts
started clean on develop: parent `fafacc99cdf52b9273e3dc898944b3f1ea9773cf`, UI
`63a2f32910f4627512327bed0a2a745433193f41`, API `d0c4918f9237248bfb7980fbe7d64795f85c9070`.
Changes to API authentication/settings/routes/tests/README and the two parent
records remain unstaged. Exact indexes, HEADs, branches, submodule pins, UI,
completed stages, migrations, dependencies, seed and probes are unchanged.
No installs, hosting changes, provisioning, deployment, staging, commits,
pushes or later-slice implementation occurred.

Slices 4–13 retain **355 minutes (5 hours 55 minutes)** nominal work plus the
unchanged **30-minute contingency**: **6 hours 25 minutes** future work,
excluding later maintenance and extra account-access work. The shared hosting
deployment/delivery pool is untouched. Prior effort and review/continuation
gaps remain uncertain; neither the 8–12-hour total nor the deadline is reset.
The forecast still exceeds the remaining deadline window, with no extension
assumed. Reforecast later slices from observed outcomes, not a claim that the
earlier optimistic total has become feasible.

Next is review of Slice 3, then Slice 4 UI foundation/restored sessions if
separately authorized. No later-slice work started. Hosted verification remains
pending independently. AI assisted implementation, focused tests, source/diff
review and documentation; reflect this actual work in UI AI_USAGE when that
application-document update is authorized.

## Slice 4: UI foundation and restored sessions

Implemented the UI-root React/TypeScript/Vite foundation, native fetch client,
AuthProvider, accessible login and responsive role-aware navigation. Warehouse,
shuttle, dashboard and user-administration routes are explicitly pending; no
business pages, Radix dialogs or server-active indicator were implemented.
The API code and application contracts were not changed. UI README/DESIGN and
AI_USAGE now distinguish implemented behavior, future scope and actual assistance.
The development guide's stale setup-only disclosure sentence was refreshed.

The `frontend-ui-engineering` skill guided implementation; the bundled
`web-design-guidelines` supplied the focused source review. Existing stack and
architecture remain intact: no styling/state/component platform or extra
review tool was added from skill examples. Official Vite/Router/Playwright
references and resolved npm versions informed compatibility. Tested runtime is
Node 24.14.1/npm 11.11.0, with exact dependencies and lockfile in the UI.
The initial install used the shell's Node 26 and reported an engine warning;
subsequent install reconciliation, build and browser verification used Node 24.

### Session states and safeguards

- **Signed out:** no trusted identity or token; show the accessible login form.
- **Signing in:** one submitted login is pending, with busy feedback.
- **Validating:** a restored token is not yet a trusted identity. `/me/` must
  succeed before protected content or current-role navigation appears.
- **Authenticated:** the API-confirmed identity permits navigation. Identity
  checks run every two seconds while visible and on focus; successful background
  reads keep the current page mounted.
- **Retryable:** temporary network/server failure retains the token and offers
  validation retry or deliberate sign-out, with protected content withheld.

The stored login expiry is never renewed by reload or validation. Logout/401
clears stored and in-memory session state. Request cancellation is combined with
a generation guard, so an old response cannot overwrite or sign out a newer
session even if cancellation is ineffective. A lost logout response reports
unconfirmed server revocation without restoring private state.

### Slice 4 checks and focused UI review

Using the UI root on Node 24, TypeScript and `npm run build` passed. Configuration
checks verified API alias precedence, explicit HOST/PORT, rejection of invalid
ports, strict occupied-port failure and exactly one exported public API value.
Automatic `VITE_*` exposure is disabled; arbitrary environment values are not
exported. A build without an API URL failed clearly as intended.

An existing checkout Vite process prevented a second CLI instance. It and its
local configuration were preserved. Verification instead used a temporary
copy of the UI sources with a separate cache, ports and an owned temporary
SQLite database, migrated/seeded from the unchanged API. Normal password hashing
and all six disposable `EVAL_*` variables were supplied privately. No default,
shared local or hosted database was used by these checks.

**11 Chromium Playwright tests passed, zero failures/skips**, using the real API:
login, delayed reload validation before protected content, unchanged stored
expiry, logout and real replacement-token 401 cleanup, network/503 recovery,
late old-session success/401 with cancellation deliberately ineffective,
all-role navigation/direct-route guards, keyboard/focus/mobile layout and a
lost real logout response. The strengthened stale-response checks wait for the
old response to finish before assessing the newer session. The full JSON reporter
respected `PLAYWRIGHT_JSON_OUTPUT_FILE`; there is no Playwright `webServer`.
The final repeat passed all 11 tests in 9.3 seconds. The browser was installed
Chrome for Testing 151 via the explicit executable-path override.

A supplemental browser check aged only a token in the owned test database.
The real API returned `401 token_expired`; reload cleared stored/in-memory
state with no protected content. It is separate from the portable 11-test suite,
which needs no direct database access. Fault injection in that suite supplies
transport failures/timing only; it does not replace successful API authentication.

Desktop/320px screenshots and agent-browser login inspection complemented the
source review. Focused `web-design-guidelines` findings at the final source:

- `src/App.tsx:44` — pass: labels, names, autocomplete, native validation and
  busy feedback; invalid-login feedback receives keyboard focus.
- `src/App.tsx:98` — pass: skip link, semantic navigation, current-page links,
  role guards and no unvalidated identity in the session gate.
- `src/styles.css:16` — pass: visible focus, non-colour text, wrapping long
  identity content and usable controls at 320/768/1024/1440px. No page overflow
  or JavaScript page errors appeared in the tested navigation flows.

Review fixes retained mounted pages during successful background validation,
removed an empty CSS import and disabled automatic environment-prefix export.
No outstanding issue was found in this focused implemented scope; screen-reader
use and a comprehensive accessibility audit were not performed. A config-check
fixture initially inherited the user's `.env`; moving the fixture to an empty
temporary directory verified the aliases without changing that local file.
Final review also aligned the authenticated login redirect with the requested
known internal route and verified allowed/denied deep links for all three roles.
An interim fresh-server rerun failed before React mounted: three tests timed
out, one was interrupted and seven did not run. The busy-port harness probe
had shared the verification server's optimizer cache, causing stale optimized
dependency responses. Separating that probe's cache resolved the harness fault;
the complete 11-test run then passed without weakening assertions.

Full JSON and two screenshots are retained locally under ignored UI
`test-results/`; they are not source/submission artifacts. The isolated test
servers, browser and temporary data are stopped/removed at handoff. The user's
existing development processes are not stopped.

### Slice 4 effort, Git state and next handoff

Slice 4 began at **23:03:06 IST on 1 December 2026**, with a 40-active-minute
allowance. The closing evidence checkpoint at **23:25:28 IST** records
**22 minutes 22 seconds elapsed**, including installs, browser/tool waits, the
interrupted harness run, its correction, review and documentation. Active human
effort is not separately instrumented; the observed span is an upper bound at
that checkpoint and remains within the allowance. Earlier effort remains
unmeasured, with no deadline extension or budget reset assumed. No contingency
was silently consumed to conceal a runtime-check failure.

All three checkouts started clean on develop: parent
`86181450a714e8f04119d3f2a00cd3e7e3d3fbff`, UI
`63a2f32910f4627512327bed0a2a745433193f41`, API
`70d48ab190f0fb59e6ab16d4a96b3b110bf6dbcc`.
API tracked files, assignment,
completed stages, instruction entry point and standing UI guidance are preserved.
Local UI/API `.env` files and an API `local.sqlite3` appeared independently
during the task; they and the existing servers were left untouched. Their
changing runtime data is not claimed byte-for-byte unchanged. Only the owned
temporary database was altered for the expiry check.

Final staged/unstaged diffs and new files were reviewed. Local links/heading
anchors, source whitespace, exact dependency pins/lock consistency, report
contents, ignored artifacts, assignment SHA-256 and preservation checks passed.
Git HEADs, exact indexes, branches, submodule pins and completed stages match
the starting snapshot. Our changes are limited to the UI foundation/tests/docs
and three parent documents; all are unstaged. No hosting, provisioning,
staging, commits, pushes or later-slice implementation occurred.

Slices 5–13 retain **315 minutes (5 hours 15 minutes)** nominal work plus
**30 minutes contingency**: **5 hours 45 minutes** future active work, before
later maintenance and account-access gaps. The shared hosting/delivery pool
remains untouched. This still exceeds tonight's deadline window; add actual
Slice 4 and prior effort to the same 8–12-hour total. Do not claim feasibility
from the smaller observed Slice 4 duration or remove required verification.

Next is Slice 4 review, then the planned Slice 5 warehouse API/integrity only
if authorized. No later-slice or hosting implementation started. Remaining gaps:
the warehouse/admin/dashboard/shuttle workflows, separate timeout browser case,
PostgreSQL runtime, screen-reader use, full evaluator reproduction and hosting
eligibility/durability. The selected server-active indicator stays near the end.

## Prioritized Slices 5–8 block — 1 December 2026

The user reviewed Slice 4 and authorized consecutive working increments in
warehouse API → connected UI → dashboard → administration order, without
per-slice review pauses. Fresh inspection at **23:27:57 IST** found all three
repositories clean on `develop`, with no staged changes: parent
`176911e99f043cc65372654ba200005f39e349d9`, UI
`642bf568c3d8933bbe05a4a67af43596cf4354c7`, API
`70d48ab190f0fb59e6ab16d4a96b3b110bf6dbcc`.
Feature work is bounded by **23:44 IST**, reserving 15 minutes before the
unchanged 23:59 deadline for verification, documentation and handoff. This
neither extends the deadline nor resets the uncertain 8–12 total active-hour
budget. Hosting, staging, committing, pushing and submission remain unauthorized.

### Slice 5 warehouse API evidence

Implemented the existing warehouse/shuttle contract without schema changes.
A joined snapshot reads locations, pallets and revision in one SQL statement.
A stock transaction first increments the singleton revision (serializing
writers), revalidates the presented token/current account and role, then checks
slot version and pallet identity. It changes one slot and prepares the response
before releasing the transaction. A1 stays transient; shuttle information does
not gate operations. A rejected or failed transaction rolls back stock and both
counters. Details remain in the API README rather than a second contract here.

Checks from `wms-api`, with explicit isolated databases:

- `DJANGO_SECRET_KEY=isolated-stock-tests SQLITE_PATH=:memory: .venv/bin/python manage.py test warehouse --noinput`
  passed **63 tests**, including 12 stock tests. Cases cover one-query snapshot,
  strict fields, real-token permissions, post-lock role recheck, successful
  Load/Unload, stale version/replacement UUID, duplicate identifiers,
  response-materialization failure rollback, persisted shuttle values and
  repeat seed after unload without resurrecting fixtures.
- `.venv/bin/python /private/tmp/wms-slice5-contention.py` used an owned temporary
  file-backed SQLite database, fresh migrations/seed and simultaneous real-token
  requests from two connections. Results were **201 and 409 stock_changed**;
  exactly one pallet was added and revision/slot version each became 1.
  Temporary data/connections were cleaned up; existing local data was untouched.
- Isolated `manage.py check`, `makemigrations --check --dry-run` and whitespace
  checks passed. Independent source review found no material stock blocker.
  PostgreSQL contention remains unverified; no PostgreSQL service was accessed.

### Slices 6–7 connected UI and dashboard evidence

Implemented the connected map/legend/details, role-aware Load/Unload Radix
Dialog forms, persisted shuttle page and admin/auditor dashboard. Small React
contexts/native fetch remain the architecture. Radix Dialog **1.3.1** is the
only added direct dependency; its exact version/lockfile are recorded in UI.
The dashboard reuses one coherent stock snapshot and computes the seven
completed UTC dates with the agreed formula. Samples are labelled illustrative,
with exact dated table values alongside the chart; no history persistence or
stock-change log was added.

Consequential UI safeguards: two-second visible reads, last-success/stale
feedback, writes disabled after a failed or >5-second-old stock read, monotonic
snapshot revisions and session-generation guards. Pending intent lives above
page/dialog and retryable session gates. A lost write response triggers refresh
and comparison of original version/UUID/details; the message distinguishes
consistent current stock from proof of causation. A new intent requires an
explicit action; no old request is replayed. Source review corrected lost intent
on session gating, discarded validation drafts, first-invalid-field focus and
focus restoration when an Unload removes its opening button. The agreed
sessionStorage/eight-hour/current-permission contract is unchanged.

Actual checks:

- API suite: **64 passed**, zero failures; the added dashboard test checks role
  denial, current counts, formula/source/period and UTC midnight rollover.
- UI `API_BASE_URL=http://127.0.0.1:8000 npm run build` with Node 24.14.1 passed
  TypeScript and production build. No hosted connection was made.
- `npm test` against owned temporary local UI/API processes, normal password
  hashing and a fresh file SQLite database: **16 passed**, zero failed/skipped,
  **21.4 seconds**. Full JSON was emitted to the configured path and retained
  locally as ignored `wms-ui/test-results/slices58.json`. A preceding 15-test
  session/warehouse run passed in 20.8 seconds; no failing run occurred in this block.
- Five warehouse/dashboard browser tests cover persisted Load/details/Unload,
  Cancel/Escape, responsive widths 320/768/1024/1440, another authenticated
  account's API change appearing in the auditor UI within five seconds,
  unavailable stock-read recovery, a genuinely committed load followed by a
  dropped response with exactly one write/revision change, and the exact
  dashboard samples. The same five tests then passed again in **12.1 seconds**
  against that same changed database, using unique records/current versions
  and cleanup limited to test-owned pallets. No seed reset was used between runs.
- Existing 11 real-API session tests still pass: reload validation gate,
  unchanged expiry, logout/401 cleanup, temporary network/503 retry and obsolete
  responses, role navigation and keyboard/mobile layout. No page JavaScript
  errors occurred in the checked paths.
- `frontend-ui-engineering` guided implementation; the bundled
  `web-design-guidelines` supported affected-source review. Agent-browser's
  local accessibility-tree inspection and a warehouse screenshot confirmed
  labelled controls and non-colour map state. This is not a screen-reader or
  full accessibility audit. Existing checkout servers/data were preserved by
  isolated temporary ports, UI copy/cache and database.

### Block outcome, forecast and next handoff

**Slices 5–7 are implemented and checked locally; Slice 8 remains unstarted.**
At 23:37–23:39 IST, its original 40-minute allowance plus necessary reset/login
race verification could not fit the 23:44 feature cutoff. No administration
endpoint or form was partially introduced; the existing pending page remains
honest. Existing backend current-role checks/token replacement are retained,
but administrative reset/deactivation/re-enable workflows and their races are
not implemented or verified.

The remaining original allowances total **200 minutes** (Slice 8: 40; 9–13:
30+55+10+35+30), plus the existing 30-minute contingency. Incremental verification
has supplied useful evidence but does not complete integrated delivery/evaluator
or hosting gates. These are remaining plan allowances, not a reset budget or
claim that all checks need repeating. The deadline shortfall persists; total
8–12-hour compliance cannot be established because earlier active effort was
not measured. Final block effort/closing Git checks are recorded below.

Remaining gaps: administration/reset races, PostgreSQL concurrency, exhaustive
uncertain-outcome/route/identity-failure combinations, full screen-reader and
accessibility review, complete standalone evaluator rehearsal, late
server-active-indicator integration and separately authorized HTTPS hosting,
restart durability and submission. No hosting/deployment or submission occurred.

Final review removed a fixed seeded-B2 assertion from browser readiness checks;
permanent A1 structure now establishes map availability. TypeScript and the
full **16-test suite passed again in 19.4 seconds**, using the same changed test
database. Its full JSON is the final ignored `slices58.json` report. No assertion
about a user operation or persistence was weakened. All test runs in this block
passed; Node's NO_COLOR/FORCE_COLOR warning was non-failing.

Closing review checked staged and unstaged diffs in all three repositories and
read every new source/test file (ordinary diffs omit untracked files). Assignment
SHA-256, **69 local Markdown links/anchors**, changed/new-file whitespace and
self-contained application documents passed. Starting and closing HEAD/index
hashes match in all repositories; staged diffs remain empty and parent gitlinks
are unchanged. Only parent PROJECT/execution evidence and intended UI/API
implementation/tests/docs/dependency files changed. Existing local environment
files/data and development processes were preserved. Owned temporary API/UI/
browser processes were stopped and temporary databases removed.

The block ran from **23:27:57 to approximately 23:42 IST**, roughly **14 minutes
elapsed**, including user/tool/network waits. Active effort was not separately
metered, so this elapsed interval is an upper bound rather than an invented
active-time total. Feature work stopped before 23:44, preserving at least the
requested final 15 minutes before the unchanged deadline. Stop for review here;
no Slice 8 or later feature, hosting, staging, commit, push or submission action
was performed.

## Slices 8–13 authorized continuation — 1 December 2026

The user authorized finishing local Execute work after the previous cutoff,
without extending the **23:59 IST** deadline or authorizing Git/release/hosting
actions. This block started **23:43:31 IST**. The original remaining 200-minute
allowance plus contingency exceeded the available window; work prioritized
required behavior and focused evidence. Total active-effort fit remains unknown
because earlier effort was not metered; no new 8–12-hour budget was assumed.

### Administration and focused UI finish

Implemented list/create, role change, reset and disable/re-enable in the API and
UI. Inputs/passwords are validated, edits capture expected versions, and admin
writes take the global no-op lock before current-actor recheck and the existing
Profile → User → Token lock order. Role changes retain tokens with new current
permissions; disable/reset revoke them. Self-disable/demotion and removal of
the last active admin are rejected. Login's captured password-hash recheck
prevents a delayed old-password login surviving reset. Warehouse revision is
unchanged by account operations. Contracts remain in the API README.

The UI uses existing Radix/native controls, current-role navigation and a
responsive account list. Confirmations describe revocation/self-reset, inline
validation focuses the first invalid field, and stale list reads disable edits.
Conflicting/uncertain writes refresh and require a deliberate new action; no
request is replayed. Confirmed or uncertain self-reset clears local session
state. A session-generation guard prevents an obsolete response clearing a
new login. Administration dialogs retain the saving outcome context.

`frontend-ui-engineering` guided implementation and bundled
`web-design-guidelines` informed focused source review. Review filled two
existing Design gaps: live pallet inspection in the dashboard and a labelled
shuttle battery meter. A1 is now noninteractive as designed. Mobile account
cards handle long usernames; 320/768/1024/1440 checks passed. Radix keyboard
containment, Escape/Cancel focus and self-protection were exercised. A supplemental
320px screenshot review found no functional layout blocker. Full screen-reader
or exhaustive WCAG certification is not claimed.

### Actual verification and corrections

- API: `DJANGO_SECRET_KEY=isolated-admin-tests SQLITE_PATH=:memory: .venv/bin/python manage.py test warehouse --noinput`
  passed **71 tests**, zero failures. Seven new admin cases cover the complete
  account lifecycle, strict policy/types, current permissions/token effects,
  stale versions, self reset/protection, post-lock actor recheck and rollback
  preserving account/version/token state after response preparation fails.
  `makemigrations --check --dry-run` found no changes; `pip check` found no
  broken requirements. No migration or new dependency was required.
- `.venv/bin/python /private/tmp/wms-admin-reset-race.py` with `PYTHONPATH=.`
  used an owned temporary file SQLite database and real separate connections.
  Delaying login after old-password verification, completing reset, then
  resuming returned **401/no token**. Reset also revoked an already successful
  login token. Concurrent same-version admin edits returned **200 + 409 stale_user**,
  exactly one version increment and no losing partial field; stock revision
  stayed unchanged. An initial harness timeout was fixed by allowlisting
  `testserver` in the isolated environment, without application changes.
- Final real UI/API Chromium suite: **19 passed, zero failed/skipped, 28.7s**,
  full JSON at ignored `wms-ui/test-results/slices813.json`. `npm test` used
  the same changed isolated database across runs, no seed reset, unique records
  and test-owned cleanup. The disposable account workflow opens a second browser
  context and checks role navigation/current permissions and browser cleanup
  after disable/reset. Additional cases exercise stale edits, dropped committed
  create responses, focus containment/restoration and responsive account layouts.
  Earlier session/stock/dashboard assertions continue to pass.
- Runtime verification used a temporary UI copy with distinct cache/ports,
  the real API and normal password hashing, preserving existing checkout
  servers/data. TypeScript and production build passed on Node 24.14.1.
- Interim Chromium evidence is preserved honestly: an initial **18/18** run
  passed; the expanded run had **17 pass/2 fail** (timestamp-derived password
  correctly rejected as username-similar; battery locator matched meter plus
  text). The next run had **18 pass/1 fail** because a role locator searched
  background content hidden by the modal. Independent random passwords,
  explicit meter/value checks and inspecting the refreshed list after closing
  the modal corrected test fixtures/locators with all product assertions
  retained. The last failed full JSON is ignored `slices813-interim.json`.
- `python3 /private/tmp/wms-selfreset-browser.py` created an extra **non-demo**
  admin only in the owned test database. Real confirmed and committed-but-lost
  self-reset responses both cleared sessionStorage, rejected the old password
  and accepted the new one. Organizer seed passwords were unchanged. This is
  supplemental controlled-fixture evidence, separate from the portable suite.

### Independent reproduction and optional cut

`python3 /private/tmp/wms-final-repro.py` passed with fresh standalone application
copies outside the parent, no dependency symlinks, a new Python 3.13 venv/pinned
install and Node 24 `npm ci`/build. Fresh migrate/seed produced 25 locations,
eight pallets, one shuttle and three supplied accounts; readiness changed from
503 to 200. Changed stock, an unloaded fixture, non-demo records and tokens
survived repeat setup. An ordinary API restart preserved exact persistent state.
HTTP admin create/role/reset/disable/re-enable/stale/denied checks passed without
altering seed credentials or warehouse revision. Copies, data and processes
were cleaned up. This checks local SQLite, not managed PostgreSQL.

`python3 /private/tmp/wms-final-config-check.py` dynamically verified each API
URL alias, precedence, HOST/PORT, strict port and restricted public exports.
Evaluator JSON/setup/readiness, Chromium/full-JSON reporting and absent competing
Playwright webServer were checked. After the final UI corrections,
`python3 /private/tmp/wms-final-ui-only.py` repeated fresh standalone npm install,
strict TypeScript/build, requested HOST/PORT startup and direct `/users` SPA
HTML; copied source hashes remained unchanged. Production SPA rewrite behavior
still needs hosting verification.

The optional server-active-indicator remains **deferred**, uninstalled and
unintegrated. Required verification, documentation and unresolved release gates
take priority. Existing stale/retry states remain available; no keepalive or
server-reachability/persistence claims are added.

### Delivery preparation and remaining gates

Local core implementation and focused verification/reproduction are complete;
this does **not** complete deployment or delivery. Slice 13 is prepared only
within the authorized scope. The earlier
[production proposal](#concrete-minimal-proposal-and-missing-production-configuration)
remains the basis for later work; its probes-only description is historical.
No production dependency/configuration or resource was added in this block.

The review package contains independent UI/API working-tree source, file-hash
manifest, full final/interim JSON evidence and a submission-field draft, without
parent instructions, environments, databases, dependencies or passwords. Existing
HEAD SHAs do not include this uncommitted increment and must not be submitted as
its candidate revisions. Final published 40-character SHAs remain pending.

Outstanding release gates: authenticated free Render eligibility/capacity/quota,
actual database expiry and demonstration lifetime; production WSGI dependency/
start settings, hosted-only database guard/timeout, trusted proxy/HTTPS and
private settings; PostgreSQL migration/seed/contention and restart durability;
HTTPS UI/API/login, exact-origin CORS and SPA rewrites; reviewed exact public
commits and private hosted demo credentials; then separately authorized single
submission. No provisioning, deployment, release publication or submission was
performed. Availability sustainment remains later work.

### Closing review, effort and Git preservation

Application implementation, final tests and package preparation ran from
**23:43:31 to about 23:54 IST on 1 December** (approximately 11 minutes elapsed,
including tool/network waits; active effort was not separately metered).
The session was interrupted during cleanup: automatic approval review could
not complete because of an account usage limit. That was a review-service
failure, not a determination that cleanup was unsafe. The requested process
shutdown was not executed at that point. After the user said to continue,
cleanup resumed at approximately **01:45 IST on 2 December** and the same owned
runner exited normally, stopping its temporary API/UI/browser processes and
removing its test directory. Existing development processes/data were untouched.
The intervening pause is not recorded as active development time. Earlier
unmeasured effort still prevents a defensible total active-hours figure.

The **1 December 23:59 IST deadline has passed**. No extension, deployment or
submission is assumed. Local checks completed before the interruption; resumed
work verified hashes/state, finished cleanup and recorded this handoff, without
changing application source or rerunning unchanged runtime checks.

Git state changed externally while work was in progress: the first inspection
saw the previous UI/API increment staged; a subsequent snapshot observed the
user's UI/API commits at `8ff3ad55f38103b5e801bfc23442476508bfb65a` and
`d469f1ab39ef0c6944e6036b7dc247ffc8cce032`. The parent then advanced from
`176911e99f043cc65372654ba200005f39e349d9` to
`53d2861e4e17d3d92e1cd9fdaedcaa6740b9adcd` outside agent actions. Hash comparison
confirmed its previously staged PROJECT/execution records were committed intact.
Both application index hashes match the captured post-commit baseline; final
staged diffs are empty. New changes remain unstaged/untracked. The parent pins
remain those user-published UI/API SHAs; no agent changed them or ran stage,
commit or push. No unrelated file was deleted.

Closing checks passed: staged/unstaged diffs and every new source/test file were
reviewed; changed/new-file whitespace, **70 local Markdown links/anchors**,
application-document independence and assignment SHA-256 matched expectations.
The review ZIP passed integrity checks and every packaged application file hash
matches the final working trees. The full final JSON contains 19 expected,
zero unexpected, zero skipped and zero flaky results. No runtime verification
of hosted PostgreSQL/HTTPS or exact future release commits is claimed.

Local review artifacts (temporary, outside source repositories):

- `/private/tmp/wms-review-20261201-oxmztltd/wms-review.zip` — independent source,
  final/interim JSON, source manifest and submission-field draft; no environments,
  databases, installed dependencies, parent guidance or credentials.
- `/private/tmp/wms-review-20261201-oxmztltd/review-manifest.json` and
  `submission-draft.md` — distinguish current working-tree hashes from pending
  final published SHAs/hosting fields.
- ZIP SHA-256: `e0eb17d57cd92566e22b0a1099a83db00772368ccd87e23dc79b50207a1a081f`.

Stop for review. The next required work is resolving the missed-deadline/release
status and reviewing production configuration plus free-hosting eligibility;
publication, provisioning, deployment and submission still need their separate
explicit authorizations. Optional indicator and open runtime/accessibility gaps
remain disclosed; Execute's release-dependent Slice 13 and Verify/deliver are
not marked complete.

## Post-review Execute gap closure — 2 December 2026

The latest review, rather than the prior completion summary, was the baseline.
The user authorized corrections, portable acceptance checks, standalone setup
and local production preparation only. The 1 December 23:59 IST deadline remains
passed, with no assumed extension. Existing unstaged/untracked work is retained.

Account refresh now invalidates/cancels pre-edit reads and requires a new GET
after a mutation. Obsolete responses cannot replace the newer list. Saved and
refreshed outcomes are reported independently; a failed post-save refresh stays
blocked and its retry only reads. A stale/changed open dialog needs successful
refresh, explicit current-account/version review and a separate confirmation.
Drafts remain available; no old precondition or request is silently replayed.

Cleanup now compares the original test-owned location, UUID, version, pallet
number and barcode, and submits only those captured preconditions. A replacement
already present or arriving between observation and unload is left untouched.
The regression intentionally exercises both timings. Portable self-reset tests
use a separate explicit non-demo fixture, never organizer seed passwords, and
restore/verify the original disposable password even after failed assertions.

Essential reset/login ordering, concurrent admin edits and competing loads are
now ordinary backend tests. Shared in-memory SQLite exposed a test-isolation
failure where both writers could be busy; the one-winner assertion was retained.
A small test runner now creates an owned temporary file database for SQLite and
removes it afterward, without touching the configured working database. It does
not select or create a PostgreSQL target. Local full backend checks passed
**82 tests**; the four race cases also passed separately. No mutation retries or
assertion weakening were introduced. An initial test-helper naming collision,
a transient missing-runner import during editing, and the shared-memory busy
failure were test-setup defects corrected before final verification.

Production preparation now includes Gunicorn **27.0.1**, the pinned Python
runtime, fail-fast build/start scripts and explicit production mode. Production
requires a PostgreSQL URL, rejects every SQLite override, forces TLS and a
five-second connection timeout, rejects debug/placeholder secret/wildcard hosts,
and requires explicit trusted-proxy HTTPS configuration. Business routes redirect
to HTTPS; probes preserve real status because Render counts redirects as healthy.
The seven configuration tests and portable real-Gunicorn smoke check passed:
startup/PORT, health, redirect, forwarded HTTPS/401/HSTS, exact CORS and readiness
503 against a deliberately unavailable **owned loopback address**. No existing
or hosted PostgreSQL database was contacted. Two documented HSTS subdomain/
preload policy warnings are silenced; no blanket deployment warnings are hidden.
Build-script syntax and installed dependency consistency passed.

A fresh standalone rehearsal installs the pinned API requirements into a new
Python 3.13 environment and UI dependencies with Node 24 `npm ci`, without
symlinks/imports to the parent. It runs the current backend suite and UI build,
fresh migrate/seed/readiness, all supplied logins, repeat setup preserving
changed stock/non-demo records/tokens and an ordinary API restart, then the
portable real-API Chromium suite. The optional self-reset fixture is explicitly
supplied; supplied demo credentials are unchanged. Actual final browser results,
repeat behavior and candidate hashes are recorded below after the run finishes.

The earlier 71/19 and interim 24-test results remain historical. In the first
fresh standalone attempt, 24 passed; an immediate second full run had 21 passes
and three sign-in failures. Its report is retained as
`wms-ui/test-results/execute-closure-repeat-interim.json` (ignored). The combined
login volume was consistent with the unchanged 60/minute limiter; the final
rehearsal respects that window and records HTTP 429 counts. No throttle increase,
DB reset, removed login assertion or test retry was used.

The optional indicator remains deferred. PostgreSQL acceptance is explicitly
unperformed: no already authorized isolated database was identified, and the
user prohibited provisioning or altering existing hosted databases. Local
production preparation is therefore not hosted-durability or delivery proof.

### Final candidate checks and deployment proposal

The final standalone rehearsal passed fresh Python/Node dependency installs,
all **82 backend tests**, strict TypeScript/production build, migrate/seed,
readiness, role/admin HTTP checks, non-demo/changed-stock/token preservation and
ordinary restart persistence. Full real-API Chromium runs then passed **24/24**
in **36.7s** and **34.7s**, with zero failures/skips/flaky results, on the same
changed isolated database. A 65-second interval respected the unchanged login
rate window; API logs recorded **zero login 429 responses**. The earlier rapid
repeat's failures are consistent with aggregate login throttling, not presented
as proven product regressions. Both passing JSON reports and the failed repeat
report are retained locally and included in the refreshed review package.

The 24 tests are the previous 19 plus three account-recovery regressions,
portable self-reset and replacement-safe cleanup. The self-reset fixture was
restored and verified, enabling the second run without resetting seed passwords
or the warehouse. The four concurrency tests are included in the standard
backend command and additionally passed separately. The ordinary suite passed
repeatedly after the temporary-file runner fix. No PostgreSQL test was attempted.
Standalone copies, fresh dependencies, test databases and owned processes were
cleaned up; the interrupted prior runner had already exited, and its stale owned
temporary directory was removed after confirming no listeners on its ports.

Concrete proposal for **separate authorization**, based on the current API README:

1. Verify authenticated Render free-tier/card-free eligibility, free database
   capacity, workspace hours/build/bandwidth headroom and the demonstration
   period. Existing-database reuse requires explicit isolation/ownership and
   actual expiry verification; no existing store was inspected or altered here.
2. Use one free PostgreSQL database and one free Python API web service in the
   same region, plus one independent UI static site. API root build/start:
   `sh scripts/build.sh` / `sh scripts/start.sh`, Python 3.13.7, one worker/two
   threads, provider health path `/ready/`, auto-deploy off and reviewed exact
   application commits. Build migrations/seed can persist before a later deploy
   failure; start never reseeds on cold wake.
3. API settings: `DJANGO_ENVIRONMENT=production`, `DJANGO_DEBUG=false`, private
   random 50+-character secret, exact API host, approved internal PostgreSQL TLS
   URL, **no SQLITE_PATH**, explicit trusted HTTPS proxy setting, eventual exact
   UI HTTPS CORS origin and six private hosted demo variables. Provider supplies
   PORT; TLS and a five-second DB connection timeout are enforced. Do not reuse
   the evaluator signing key or local `.env`.
4. UI root build `npm ci && npm run build`, Node 24.14.1,
   `API_BASE_URL=https://<approved-api-host>`, publish `dist`, SPA rewrite
   `/*` → `/index.html`, no custom domain/paid add-on. The API URL is public
   build-time configuration; never put credentials in the UI environment.
5. After authorization/resource creation: record actual database expiry/tier,
   migrate/seed and verify `/ready/` readiness (not a redirect), HTTPS/proxy/host
   restrictions, exact-origin CORS, all role workflows and direct SPA URLs.
   Run isolated PostgreSQL integrity/race checks only on an explicitly approved
   test database, then prove managed-data persistence through an ordinary API
   restart. Recheck the exact published candidate and private demo credentials
   before any separately authorized single submission. Qualified availability
   remains subsequent sustainment work.

Current official sources support this proposal, not account eligibility:
[Render free limits](https://render.com/docs/free) (ephemeral service filesystem,
30-day free database expiry and workspace quotas),
[web binding](https://render.com/docs/web-services),
[static hosting](https://render.com/docs/static-sites),
[health status](https://render.com/docs/health-checks), and
[Django trusted-proxy settings](https://docs.djangoproject.com/en/5.2/ref/settings/#secure-proxy-ssl-header).
A new database's actual expiry can only be established after approved creation.
No extension to the passed assignment deadline is assumed.

### Correction-block handoff and retained artifacts

The refreshed local package supersedes the earlier contents at
`/private/tmp/wms-review-20261201-oxmztltd/wms-review.zip`. It contains **31 UI and
43 API files**, both final full JSON reports, the failed repeat report, standalone
rehearsal log/input manifest, current file hashes and a submission/deployment
draft. ZIP integrity and every packaged application hash match current source.
SHA-256: `1e988ae0bedcc20e61a4a549d2c3519e04add2a78d600d31bfb9389ebb7828ea`.
No environments, databases, installed dependencies or hosted credentials are
packaged. The source manifests distinguish base HEADs from uncommitted changes.

Final checks passed: **72 local Markdown links/anchors**, assignment SHA-256,
application-document independence, and staged/unstaged/new-file whitespace.
Existing/new source and test diffs were reviewed, including the affected UI
against the bundled web guidelines. HEADs remain parent
`53d2861e4e17d3d92e1cd9fdaedcaa6740b9adcd`, UI
`8ff3ad55f38103b5e801bfc23442476508bfb65a`, API
`d469f1ab39ef0c6944e6036b7dc247ffc8cce032`; staged diffs remain empty and the
parent pins still reference those child commits. Prior unstaged/untracked work
was retained; no agent stage/commit/push/merge operation occurred. Existing
local and hosted data/processes were not changed by acceptance checks.

Work windows were approximately **02:01:28–02:05:55** and **11:28:16–11:40 IST
on 2 December** (about 16 minutes elapsed combined, including installation/test
waits and rate-window cooldown). The intervening usage-limit interruption is
excluded, not counted as active development. Active effort remains unmetered;
earlier setup effort is still uncertain, so no total 8–12-hour compliance or
budget reset is claimed. All work remains after the passed deadline without an
assumed extension.

Local acceptance corrections, portable tests, fresh reproduction and production
configuration/serving preparation are checked. **Execute remains open** for its
release-dependent acceptance: approved isolated PostgreSQL and actual provider
eligibility/expiry/HTTPS/durability, exact published candidates and authorized
delivery. Screen-reader certification and exhaustive failure permutations are
not claimed. The optional indicator remains deferred. Stop for review and
separate authorization; no provisioning, deployment, existing-hosted-database
change or submission was performed.

The handoff above is historical. Subsequent user authorization, isolated
PostgreSQL checks, application publication, Render deployment and persistence
evidence are owned by [Stage 6](stage-6-verify-deliver.md).
