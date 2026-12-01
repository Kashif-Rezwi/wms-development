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

The checkouts started clean on develop: parent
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

Next is review of this slice, then the Plan's early hosting/persistence
checkpoint if authorized. No hosting activity started here; provisioning,
deployment, commits and pushes retain separate authorization requirements.
Authentication is still Slice 3, and no later slice has been implemented.
The eight-hour opaque-token/sessionStorage/restoration policy remains unchanged.

Remaining runtime gaps: PostgreSQL, authentication/expiry/token preservation,
repeat-after-Unload and all business APIs, UI/Playwright, full evaluator
reproduction and hosting/durability gates. Accurate UI AI_USAGE updates remain
a later authorized documentation obligation: AI assisted this implementation,
test authoring, inspection, checks and the matching-hash correction. The UI
repository was not changed in this task.
