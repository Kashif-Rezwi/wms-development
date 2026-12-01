# Stage 2: Explore

Official sources checked on 1 December 2026. The reviewed
[Frame](stage-1-framing.md) remains the requirements baseline;
[PROJECT.md](../../PROJECT.md) owns progress. Explore is reviewed and complete.
Opaque tokens are confirmed; core features take priority, with the library
reserved for server-availability feedback near the end. Other recommendations
inform Design, not implemented behavior or finalized contracts.
Research is limited to likely feasibility failures and expensive rework.

## Render hosting and durable data

Recommend **Render Static Site for React, a Free Web Service for Django,
and managed PostgreSQL**. Static hosting avoids running a second application
server; Render supplies an `onrender.com` URL and free managed HTTPS.
[Render static sites](https://render.com/docs/static-sites)

Use SQLite only for local evaluation. Render service files are ephemeral;
persistent disks require paid services, so a hosted SQLite file cannot meet
the durability requirement. A separate managed database survives API
restarts. [Persistent disks](https://render.com/docs/disks)

Render's Free Postgres has 1 GB storage, expires 30 days after creation and
has no backups. **Inference:** a fresh database created on 1 December can
cover the required demonstration through 15 December; verify its actual
expiry before delivery. Expiration is a real availability cutoff, not an
extra grace period of usable service. [Free Postgres limits](https://render.com/docs/free#free-postgres)

The API sleeps after 15 idle minutes and takes about a minute to wake. Free
usage without a payment method is documented, but exhausted bandwidth can
suspend services and exhausted build minutes pause builds. Disclose cold
starts, keep usage within allowances and do not add a payment method to
solve quota problems. Actual account eligibility/capacity was not checked.
[Render FAQ](https://render.com/docs/faq)

Avoid a deployment plan that requires an interactive shell or a paid
pre-deploy hook. Render's free plan lacks shell/one-off jobs; its Django
guide supports build-time preparation. Plan repeatable migration/seed setup
through a supported noninteractive path, with exact commands left to Design
and implementation. Do not copy a quickstart's versions or shell-created
admin account blindly. [Free service limits](https://render.com/docs/free),
[deploy phases](https://render.com/docs/deploys#deploy-steps),
[Django deployment guide](https://render.com/docs/deploy-django)

If the available Render database cannot cover the required dates, keep the
UI/API on Render and consider Neon Free for PostgreSQL. Neon documents no
time limit and no credit card requirement; usage limits still apply.
This adds another provider and database network dependency,
so it is a fallback rather than the default. [Neon pricing](https://neon.com/pricing)

### Availability feedback with server-active-indicator

The user has selected their existing `server-active-indicator` library solely
to indicate whether the server is active. Integrate it near the end, after
the required core features are working. The inspected
upstream manifest reports version 0.3.2, TypeScript declarations, a React
adapter, React 17–19 peer support and no runtime dependencies. Confirm the
published artifact and pin a compatible version when installing later.
[Package manifest](https://github.com/Kashif-Rezwi/server-active-indicator/blob/main/package.json)

Use one shared React monitor and a non-blocking status banner, with a public,
uncached, CORS-enabled availability probe on the Django API. Validate that a
response comes from the API rather than a proxy's HTML page; the default
checker accepts any 2xx. Indicate server reachability only, without claiming
database health, authenticated access or warehouse readiness. Keep evaluator
readiness checks and business-request errors separate. Auth failures on
protected requests remain login/permission errors, not server downtime.
[Checker behavior](https://github.com/Kashif-Rezwi/server-active-indicator/blob/main/src/core/check.ts)

Document these limits alongside the integration:

- It observes requests, not the cause of slowness. Use wording such as
  “Connecting; the free service may be starting” rather than asserting sleep.
  It cannot repair outages, quotas, lost data or database expiry.
- Defaults reveal after three seconds, allow ten seconds per attempt and
  stop the episode after sixty seconds. That last budget can be too short
  for a Render wake; choose a longer finite budget in Design and retain Retry.
  Health checks stop after success by default and pause when hidden; this is
  not continuous monitoring or the required five-second warehouse refresh.
  Keep stock refresh independent and avoid an always-on keep-alive loop.
  [Timing defaults](https://github.com/Kashif-Rezwi/server-active-indicator/blob/main/src/core/defaults.ts)
- Offline status stops automatic server retries; Retry/focus behavior and
  browser connectivity must be checked against the chosen release. A Retry
  must not blindly resubmit a Load/Unload whose outcome is uncertain.
  Modern AbortSignal APIs are required; verify supported browsers. Test warm,
  slow, failed and recovered probes; database/business failures need their
  own application feedback even when the server responds.
  [Library behavior](https://github.com/Kashif-Rezwi/server-active-indicator#how-it-works)

In the UI README/DESIGN and AI_USAGE, identify this as the candidate's
pre-existing MIT package and explain the new WMS integration and checks.
Describe it as availability feedback, not a cold-start or uptime guarantee.
No library installation, integration or runtime verification has occurred.

## Local evaluator compatibility

Keep SQLite selected by the supplied local database path and hosted
PostgreSQL selected separately. Django supports both, but database behavior
is not identical; shared integrity rules and checks must work on each.
The assignment's local server commands remain intact while hosted serving
uses production configuration. No need for Docker or hosted dependencies
in local evaluation. [Django database support](https://docs.djangoproject.com/en/5.2/ref/databases/)

Vite is a reasonable small-SPA option, with two compatibility traps:

- Map the supplied API URL/aliases deliberately into one public frontend
  setting; arbitrary `API_BASE_URL` is not exposed to browser code by default.
  Production values are embedded at build time, so changing the hosted API
  URL requires rebuilding the static UI. Never expose seed credentials.
  Test-target `BASE_URL` is distinct from Vite's built-in application base path.
- Read evaluator `HOST`/`PORT` explicitly and fail on an occupied port instead
  of silently choosing another. Document compatible runtime versions when
  dependencies are selected; no versions or scripts are pinned in Explore.

[Vite environment behavior](https://vite.dev/guide/env-and-mode),
[configuration loading](https://vite.dev/config/),
[server options](https://vite.dev/config/server-options)

## Authentication and access revocation

**Browser-storage recommendation superseded by Design:** the memory-only/no
browser persistence advice below is historical. Design now uses
`sessionStorage` with reload validation; see the
[Design decision](stage-3-design.md#consequential-choices-and-trade-offs).
The original reasoning is retained here.

**Confirmed choice:** DRF's opaque database-backed header tokens over HTTPS, with CORS
restricted to the actual UI origin. Separate `onrender.com` subdomains are
separate sites under the Public Suffix List; browser restrictions make
cross-site session cookies a deployment risk. Tokens avoid that cookie
dependency and JWT refresh/blacklist machinery. Same-origin Django sessions
remain reasonable if hosting changes. [DRF authentication](https://www.django-rest-framework.org/api-guide/authentication/),
[Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat),
[browser cookie restrictions](https://developer.mozilla.org/en-US/docs/Web/Privacy/Guides/Third-party_cookies)

Read current account/role permissions on every protected request. DRF's
token authenticator looks up the database user and rejects inactive users,
but does not compare password hashes: changing a password alone does not
revoke these tokens. Recommend deactivation plus token deletion for access
removal, and explicit token deletion/rotation on password reset and logout.
Revocation takes effect on the next protected request.
[Authenticator implementation](https://github.com/encode/django-rest-framework/blob/main/rest_framework/authentication.py),
[DRF permissions](https://www.django-rest-framework.org/api-guide/permissions/)

Trade-off: built-in tokens are one per user with no automatic expiry;
server logout may invalidate that user's other sessions. Prefer memory-only
browser storage for the exercise, accepting login again after a reload.
Design should enforce a documented finite server-side token lifetime and
test expiry; built-in DRF tokens do not provide this automatically. Browser
persistence remains a separate choice. Memory storage does not prevent XSS,
and neither expiry nor password-reset revocation should be assumed.
[Token authentication limitations](https://www.django-rest-framework.org/api-guide/authentication/#tokenauthentication)

### JWT and familiar Node-style authentication

JWT is viable through the maintained Simple JWT integration.
The familiar login → token → authorization middleware → logout flow also
maps directly to opaque DRF tokens: authentication identifies `request.user`,
then permission classes check current access. That flow is independent of
token format and backend language. [Simple JWT](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/),
[DRF authentication flow](https://www.django-rest-framework.org/api-guide/authentication/)

JWT adds automatic access-token expiry, but persistent login usually adds
refresh-token storage, refresh/retry coordination, rotation and blacklist
management. Access-only JWT avoids refresh machinery at the cost of login
again on expiry. A refresh blacklist does not revoke an already-issued
access token; immediate server logout needs an additional revocation check
or an explicitly accepted remaining access-token lifetime.
[Refresh settings](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/settings.html),
[Blacklist scope](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/blacklist_app.html)

Ordinary Simple JWT authentication loads the current database user, so inactive accounts can be
rejected immediately and permissions can use current roles. Avoid its
stateless user backend or stale role claims for these decisions. Password
reset invalidation also needs explicit policy; Simple JWT offers
`CHECK_REVOKE_TOKEN` for password-change checks in supported releases.
[JWT authentication implementation](https://github.com/jazzband/djangorestframework-simplejwt/blob/v5.5.1/rest_framework_simplejwt/authentication.py),
[Stateless backend](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/stateless_user_authentication.html),
[Password-change setting](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/settings.html#check-revoke-token)

**User decision:** retain opaque tokens for this single-API exercise. They
preserve the familiar token/guard flow with simpler immediate logout and
revocation, leaving more of the 8–12-hour budget for required workflows.
Finite expiry still requires policy code and tests. Use Django password
helpers, HTTPS, exact-origin CORS, current database permissions, explicit
logout/reset revocation, login throttling and no credentials in browser
logs or persistent storage by default. DRF's stock token endpoint has no
throttling by default, so do not adopt it unchanged.
[Token endpoint behavior](https://www.django-rest-framework.org/api-guide/authentication/#by-exposing-an-api-endpoint)

JWT is not selected. The comparison above is retained as decision rationale.
For reference, a JWT alternative would use maintained Simple JWT with
short access lifetimes, explicit refresh/logout policy and strict signature,
algorithm and applicable issuer/audience validation. Use a separate signing
key, server-side role checks and the library's cryptographic validation.
HttpOnly refresh cookies still face Render's cross-site restrictions.
[JWT best current practices](https://www.rfc-editor.org/rfc/rfc8725.html),
[Signing configuration](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/settings.html#signing-key)

## Conflicting stock operations

Recommend database-enforced occupancy uniqueness, short atomic stock/history
changes and a conditional mutation that succeeds only if the expected stock
state still holds. A prior “is this empty?” check alone can race. One competing
load must lose without overwriting another pallet; repeated/stale unloads
must not remove a replacement pallet or decrement capacity twice.
[Django constraints](https://docs.djangoproject.com/en/5.2/ref/models/constraints/),
[transactions](https://docs.djangoproject.com/en/5.2/topics/db/transactions/)

Do not rely on `select_for_update()` alone: it has no effect on SQLite.
SQLite can also report lock contention. Roll back and report a controlled
conflict/retryable failure, then refresh state; do not leave partial history
or silently lose an update. Exercise simultaneous requests against SQLite
and PostgreSQL later. Exact mutation/constraint choices belong in Design.
[SQLite concurrency and locking](https://docs.djangoproject.com/en/5.2/ref/databases/#sqlite-notes)

## Daily history semantics

Recommend seven labelled dates: six completed days' closing occupancies,
plus today's current occupancy explicitly labelled as partial/live. Free
capacity is `24 - occupied`; carry the last count through days with no moves.
Use timezone-aware timestamps and an explicit chart timezone; UTC-labelled
dates are the simplest default. These are proposed semantics, not employer
rules. [Django timezone behavior](https://docs.djangoproject.com/en/5.2/topics/i18n/timezones/)

Derive values from a reproducible baseline and persisted successful stock
changes, committed with each mutation, rather than requiring a midnight cron
job on a sleeping service. Reconcile initial history with seeded live stock;
label pre-deployment samples synthetic. Design must define date boundaries,
the baseline and storage representation. Check midnight, no-move days and
rejected operations; failed moves must not change history.

## Reproducible seed data and integration evidence

Recommend a small Django management command, named when implemented. Require
all six supplied `EVAL_*` values locally; use Django password helpers and
stable demo-owned identities. Create/update designated demo accounts,
initialize missing warehouse/history fixtures, and preserve ordinary stock
on repeat setup. Reject collisions with unrelated accounts rather than
taking them over. Keep a documented fixture reference date; do not regenerate
random history on every restart. Verify seeding twice leaves stable counts
and usable supplied credentials. [Management commands](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/),
[ORM create/update helpers](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#update-or-create),
[password helpers](https://docs.djangoproject.com/en/5.2/topics/auth/default/#changing-passwords)

Prioritize a small real-UI suite: technician login/load/details/counts/unload;
auditor denial through both UI and direct API; admin creation/revocation of
a disposable user; invalid/conflicting stock requests; and two-session
freshness within five seconds while active. Use API requests for controlled
setup and persisted postconditions, not mocked business responses as the
main integration evidence. [Playwright API testing](https://playwright.dev/docs/api-testing)

Start shared-warehouse tests with one worker, unique test records, baseline
counts and cleanup limited to records created by that test. Browser contexts
isolate sessions, not database stock; use multiple contexts deliberately for
freshness/races. Do not revoke supplied demo users or introduce a public
reset endpoint. Rerun against changed stock, not only a freshly emptied map.
[Backend data isolation](https://playwright.dev/docs/test-parallel),
[browser isolation](https://playwright.dev/docs/browser-contexts)

Omit Playwright `webServer` during evaluation; the evaluator owns startup.
Use Chromium and a complete JSON reporter honoring the required output path;
keep `onlyFailures` disabled and preserve failures/skips. Keep credentials
out of logs and committed reports/traces. Reporting and actual passing tests
remain verification obligations, not research results.
[Web-server configuration](https://playwright.dev/docs/test-webserver),
[JSON reporting](https://playwright.dev/docs/test-reporters#json-reporter)

## Review decisions and remaining risks

No missing requirement blocks Design. Opaque tokens are agreed; do not reopen
the token-format choice without a concrete new constraint. Prioritize the
required core workflows. The library is limited to server-active feedback
and will be integrated near the end, independently of stock refresh.

Render remains the preferred UI/API host. Its temporary managed database is
the simplest recommended fit for the stated demonstration period; the
additional free provider remains a contingency if required dates cannot be met.
Actual card-free access, free capacity and database expiry need checking
before separately authorized provisioning; none is guaranteed by this review.

Design should settle token persistence/lifetime, revocation policy,
portable stock-integrity mechanics, UTC versus warehouse-local dates and
seed/test ownership. These are bounded technical decisions, not new features.
The library's availability probe, retry budget and later integration checks
remain bounded Design/implementation work; they must not displace core features.
Do not add OAuth, queues, workers, cron or infrastructure tooling merely to
resolve this exercise. Exact schema, endpoints and scripts remain for Design.

## Evidence limits and handoff

This was official-document research with independent reviews of access/data
risks and evaluator/testing risks. No application or hosting experiment was
run; no account/resource was provisioned. Current sources support feasibility,
not a guarantee that a selected dependency combination or Render account
will work. Recheck versions and relevant free limits when implementing and
before deployment. No application files, dependencies or services were
changed; Git HEADs/indexes and application checkouts are preserved.
Documentation checks passed for local links/anchors, placeholders, whitespace
and the two-file edit scope. `git diff --check` and `git diff --cached --check`
passed; assignment SHA-256 and before/after file/Git-state comparison match
the starting state. The new document and PROJECT.md diff were reviewed;
independent technical reviews found no corrections. No runtime checks were
run, no commands/scripts were added, and Design has not begun.

The availability/JWT follow-up inspected upstream source and current official
documentation without running the package. Earlier independent reviews
predate this follow-up; it received a direct source/diff review. Existing
staged Explore changes and application state remain preserved.
