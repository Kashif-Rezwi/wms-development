# Warehouse Management System

## Purpose and requirements

Build a working, explainable warehouse application using React + TypeScript
and Django REST Framework.

[Design_Round.md](Design_Round.md) is the authoritative assignment.
Preserve it unchanged. This document owns project coordination, current
status and the active checklist. Record implementation decisions separately
from employer requirements.

The application must provide:

- A labelled 5×5 warehouse map with 24 one-pallet storage positions and
  a distinct A1 transfer point.
- Login and backend-enforced admin, auditor and technician permissions.
- Pallet details and technician/admin Load and Unload workflows.
- Database-backed shuttle identifier, status and battery percentage.
- An auditor/admin dashboard with current counts and seven-day occupancy
  history, including reproducible samples and clearly explained daily values.
- Desktop/mobile usability, accessible state indicators and changes from
  another active session appearing within five seconds under normal conditions.
- Persistent data, reproducible setup, meaningful Chromium Playwright tests,
  accurate documentation and a free HTTPS demonstration.

Operations complete immediately. Hardware integration, movement animation,
battery simulation and additional warehouse features are outside the scope.

## Constraints and effort

- Project target: 8–12 active hours.
- Assignment deadline: 1 December 2026, 11:59 PM IST.
- Target approximately 30 active minutes for initial repository/workflow setup.
  Reassess if setup exceeds 40 minutes.
- Count planning, AI discussion, setup, implementation, debugging, testing and
  documentation honestly. Record preparation and passive waits separately.
- Use synthetic data. Keep credentials, private correspondence, databases,
  local environments and generated artifacts out of committed source.
- Hosting must require no payment, payment card, paid external API or custom
  domain. Hosted data must survive ordinary service restarts.
- Document unfinished work and limitations accurately.

## Repository ownership

- `wms-development` — public coordination repository. Owns assignment
  documents, development plans, internal AI guidance, progress and handoffs.
  It is excluded from the assessment submission.
- `wms-ui` — public frontend repository. Owns the application, build
  configuration, Playwright suite and root README.md, DESIGN.md and AI_USAGE.md.
- `wms-api` — public backend repository. Owns the application, migrations,
  reproducible data setup, backend tests, evaluator configuration and root
  setup/contract README.md.

Keep each application at its repository root. Track UI/API in the parent
as Git submodules using HTTPS URLs and pinned commits.

Both applications must install, build, test and run independently. Their
committed content must contain no links, imports, symlinks, required files or
filesystem dependencies pointing to the public parent.

Keep public architecture and product decisions in UI DESIGN.md, and the
implemented API contract in the API README. Avoid competing copies in the
parent. Public links between UI and API are appropriate.

## Seven-stage workflow

1. **Frame:** confirm scope, constraints, acceptance criteria and open questions.
2. **Explore:** investigate uncertainties that could materially change the approach.
3. **Design:** define data, API, permissions, interactions and failure behavior.
4. **Plan:** order bounded feature slices with acceptance checks and time budgets.
5. **Execute:** implement and verify those slices, explaining consequential changes.
6. **Verify and deliver:** reproduce setup, assess the exact candidate and prepare
   the complete delivery package.
7. **Learn and sustain:** demonstrate technical ownership, record lessons and
   maintain the demo for the assignment’s qualified availability period.

Create stage documents only when substantive findings or decisions justify
them. Keep current task status here rather than maintaining duplicate trackers.
Do not mark work complete without evidence.

## Development expectations

- Explain significant decisions in plain language, particularly Django request
  handling, validation, authentication, ORM operations and database changes.
- Establish visual direction and responsive behavior early; protect time for
  frontend quality, keyboard use and clear loading/error states.
- Define normal, denied and failure outcomes before implementing authentication,
  schema or API-contract changes.
- Build small end-to-end slices. Run focused checks during development and
  complete the required integrated checks before delivery.
- Derive commands from actual tooling. Report executed results separately from
  planned, skipped or unavailable checks.
- Preserve existing work and applied migrations. Never reset an unspecified
  database or weaken assertions to obtain a passing result.
- Use develop for unfinished work. Publish child revisions before updating
  parent gitlinks. Main promotion requires review and authorization.
- Deployment and form submission require separate explicit authorization.

## AI workflow and disclosure

Apply ai-dev-workflow after the repository boundaries and lifecycle are
established. Preserve existing guidance and fill only genuine gaps in
instructions, verification and handoffs. Avoid duplicate rules, empty
templates, unsupported commands and unnecessary tooling.

Document actual AI assistance, supplied planning material, substantial code
reuse, corrections, verification and uncertainty in UI AI_USAGE.md.

Verify the exact employer instructions concerning AI-history sharing before
delivery. Do not fabricate a development narrative, omit required disclosures
or claim that one conversation contains all assistance unless that is true.

## Current status and active setup

Repository setup is in progress. The public UI/API repositories have initial
documentation commits on `main` and `develop` and are registered here as
HTTPS submodules. Parent publication, anonymous access and fresh-clone checks
are pending. Application development, runtime checks and deployment have not
started.

- [ ] Create the public parent and public UI/API repositories; establish
      independent histories, branches, remotes and pinned submodules.
- [ ] Establish the compact seven-stage workflow and document ownership.
- [ ] Apply ai-dev-workflow to fill remaining instruction and coordination gaps.

Next action: complete repository setup only, verify its boundaries and access,
and report the result before beginning application implementation.

At meaningful handoffs, record the current task, branches/commits, changed
files, decisions, actual checks, active time, blockers and next action.

## Delivery acceptance

Before delivery, verify:

- Mandatory workflows, backend permissions, persistence, responsive use and
  active-session freshness.
- Fresh SQLite setup, supplied evaluator variables and repeatable data setup.
- Real Chromium execution against the running UI/API, full JSON reporting,
  truthful results and at least one passing test.
- Self-contained application documentation matching the actual code.
- Two anonymously accessible public application repositories and their full
  40-character submission SHAs.
- Working HTTPS UI/API/login URLs, durable hosted data and the required demo
  accounts, with passwords supplied privately.
- Exact form fields, declaration, AI-disclosure requirements and known limits.

Submission is a separate authorized action. Do not submit automatically.
