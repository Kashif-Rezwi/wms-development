# Stage 1: Framing

## Purpose and requirements

Build a working, explainable warehouse application using React + TypeScript
and Django REST Framework.

[Design_Round.md](../../Design_Round.md) is the authoritative assignment.
Preserve it unchanged. This document owns substantive Frame content;
[PROJECT.md](../../PROJECT.md) owns progress and the current task. Record
implementation decisions separately from employer requirements.

### Roles and access

All roles log in and can view the map, pallet details and shuttle status.

- **Admin:** every feature, including creating users, setting/resetting
  passwords, assigning auditor/technician roles and removing access.
- **Auditor:** read-only inspection plus the current/history dashboard;
  cannot perform stock operations or administer users.
- **Technician:** Load and Unload; no auditor dashboard or user administration.

Acceptance requires the same restrictions in the UI and backend: direct API
requests cannot bypass a role restriction, and unauthenticated users cannot
access protected warehouse/account features.

### Required behavior and acceptance

These are observable targets, not claims of implemented or passing behavior.

- **Map:** show all 25 labelled A–E/1–5 locations and a legend. Distinguish A1
  from the 24 one-pallet storage locations. Free storage is green, occupied
  storage red, with text or another non-colour indicator. Selecting occupied
  storage reveals that pallet's details.
- **Load:** technician/admin opens a dialog for pallet number, barcode,
  item/product name, quantity and destination. A successful load represents
  palletization at A1 and transfer to the selected free storage location:
  details match the input, occupied count increases by one and free count
  decreases by one. No location holds more than one pallet.
- **Unload:** technician/admin selects occupied storage and unloads it. Its
  pallet returns through A1 and leaves warehouse stock; the location becomes
  free and the counts reverse. A1 is transient, with no separate clear step.
- **Shuttle:** every role can view a page showing one shuttle's identifier,
  status and battery percentage, backed by database values.
- **Dashboard:** auditor/admin sees current occupied/free storage counts that
  match the map and sum to 24, plus a seven-day occupancy/free-capacity chart
  and useful pallet/warehouse inspection information. Reproducible history
  and the meaning of each daily value, including its relationship to current
  stock, are documented.
- **Feedback and freshness:** communicate success/failure clearly and update
  the initiating user's map after operations. Another active session sees
  changes within five seconds under normal local/network conditions. Map,
  dialogs and dashboard are usable on desktop/mobile without obscured controls.
  Keyboard operation is an agreed project quality target.
- **Persistence:** accounts and warehouse state survive application restarts;
  the result is a functioning UI, API and database rather than a static mock
  or browser-only simulation. Safe rejection without partial stock changes
  is a project engineering assumption; validation details remain for Design.

Operations complete immediately. Hardware integration, movement animation,
shuttle-status editing, battery simulation and additional warehouse features
are outside the planned scope. Required permissions, persistence, user
administration, history, tests and hosting cannot be cut as optional features.

## Technical and evaluation requirements

React + TypeScript and Django REST Framework are fixed. Supported Node.js and
Python versions, UI library, authentication, API routes, schema, bundler and
component structure are later decisions. The commands below are assignment
contracts to implement later, not runnable commands or checks available today.
Use [assignment section 7](../../Design_Round.md#7-public-repositories-and-local-execution)
for the full evaluator contract.

- **API root/setup:** include manage.py, requirements.txt, migrations and a
  setup README with the supported Python version. Local evaluation uses
  SQLite and honours `SQLITE_PATH`. Support
  `python manage.py migrate --noinput` and
  `python manage.py runserver 127.0.0.1:<port> --noreload`. A different hosted
  database must remain persistent and relational; document material differences.
- **Reproducible data:** fresh setup prepares synthetic warehouse/shuttle/history
  data and the three demo accounts using all six organizer-supplied `EVAL_*`
  username/password variables. Repeating setup must not duplicate accounts or
  unnecessarily destroy non-demo data. Tests read those variables; local
  examples contain placeholders, never hosted credentials.
- **UI root/start:** include package.json with application and Playwright
  dependencies and document the supported Node.js version. Support
  `npm install` and `npm start`, honouring `HOST` and `PORT`. Honour supplied
  `API_BASE_URL`, with the appropriate frontend mapping of
  `VITE_API_BASE_URL`/`REACT_APP_API_BASE_URL`; tests use `UI_BASE_URL`/`BASE_URL`.
- **Integrated tests:** candidate-authored Playwright tests exercise the running
  local UI and API in Chromium. `npm test` is the default noninteractive command
  unless an alternative is supplied in the form. Produce a full JSON report
  honouring `PLAYWRIGHT_JSON_OUTPUT_FILE`, finish with an appropriate exit code,
  and do not start competing servers through Playwright during evaluation.
  At least one actually executed passing test meets the basic execution
  condition; useful assertions, repeatability and role/failure coverage are
  assessed separately. Record failed/skipped tests and gaps honestly.
- **Evaluator setup/readiness:** optional evaluation.json can declare environment,
  setup commands and readiness paths. Setup follows dependency installation and
  migrations, before servers; API setup runs first. `/`, or the configured
  `ready_path`, must succeed without authentication when ready. Supplied URLs,
  ports and database path take precedence; do not override protected evaluator
  or system variables. Select actual commands/paths only once tooling exists.

## Constraints and effort

- Project target: 8–12 active hours.
- Working deadline: 1 December 2026, 11:59 PM IST.
- Count planning, AI discussion, setup, implementation, debugging, testing and
  documentation honestly. Record preparation and passive waits separately.
- Use synthetic data. Keep credentials, private correspondence, databases,
  local environments and generated artifacts out of committed source.
- Hosting must require no payment, payment card, paid external API or custom
  domain. Hosted data must survive ordinary service restarts.
- Document unfinished work and limitations accurately.

Use a working ten-hour allocation: about two hours for Frame through Plan
(including setup), five for Execute, two and a half for Verify and deliver,
and half an hour for initial learning and sustainment. Adjust within 8–12
active hours as evidence changes. Protect verification and delivery time;
reduce optional scope before adding process or features. Demo availability
is a calendar requirement; any active maintenance still counts as effort.
This is the total project budget, including setup already performed.

## Remaining technical decisions

The main required features are clear; no unresolved requirement questions
block Frame. These technical decisions belong to Explore/Design:

- **Authentication:** how login and backend permissions work.
- **History:** what each daily chart value represents.
- **Hosting:** which free services provide HTTPS and durable data.
- **Evaluation:** how to seed demo data and run repeatable UI/API tests.

Detailed validation rules can be decided alongside the required workflows;
they are not additional features or blockers for Frame.

## Understanding

technicians and admins may Load/Unload; auditors and admins
may view the dashboard, and admins alone administer users. All roles can view
the map, pallet details and shuttle. Loading passes through A1 into storage;
unloading B2 frees it and removes that pallet from stock through A1. A1 never
becomes an extra storage slot, and no separate clear step is needed.

## Delivery acceptance

Before delivery, obtain evidence for the behavior/role criteria and
[evaluation requirements](#technical-and-evaluation-requirements) above, then verify:

- The UI/API repositories are anonymously accessible, self-contained and have
  the exact full 40-character submission SHAs. Verify those candidates rather
  than relying on branch names or checks from an older revision.
- UI-root README.md links DESIGN.md, AI_USAGE.md and the API setup README.
  It documents supported runtimes, real setup/environment/test commands and
  results, hosted links and limitations. Design/history explanations and AI
  disclosures match actual work; substantial reuse is attributed. Examples
  contain placeholder values and no hosted passwords or secrets.
- HTTPS UI, API and browser-login URLs work together. Hosted `demo_admin`,
  `demo_auditor` and `demo_technician` log in with their intended permissions.
  Their three different disposable passwords are 12–128 characters without
  whitespace, supplied privately in separate form fields, never in code/logs.
- Hosting meets the no-payment/card/domain conditions and survives ordinary
  restarts. Keep the demo accessible for 14 days after the deadline where free
  providers permit; report restrictions/outages as the assignment requires.
- The single Google Form submission includes both repository URLs/full SHAs,
  all three hosted URLs, demo credentials, the Playwright command, UI-relative
  `README.md` path, limitations and the requested declaration. Confirm the form
  from the invitation; submission requires separate explicit authorization.

Apply the [authorization rules](../development.md#development-expectations)
before delivery.
