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

Use a working ten-hour allocation: about two hours for Frame through Plan
(including setup), five for Execute, two and a half for Verify and deliver,
and half an hour for initial learning and sustainment. Adjust within 8–12
active hours as evidence changes. Protect verification and delivery time;
reduce optional scope before adding process or features. Demo availability
is a calendar requirement; any active maintenance still counts as effort.

## Repository ownership

- `wms-development` — coordination repository, currently public from Step 1.
  Owns assignment documents, development plans, internal AI guidance,
  progress and handoffs.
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
filesystem dependencies pointing to the parent.

Keep public architecture and product decisions in UI DESIGN.md, and the
implemented API contract in the API README. Avoid competing copies in the
parent. Public links between UI and API are appropriate.

## Seven-stage workflow

Follow Frame → Explore → Design → Plan → Execute → Verify and deliver →
Learn and sustain. Return to an earlier stage when new evidence changes a
decision; update its owning document and the current task here. Defining this
workflow does not mean its stages have been completed.

Outputs belong in the files identified under Repository ownership. Keep one
current progress record here, with brief findings or links to substantive
work. Create an additional parent document only when a useful investigation
or development plan needs more space; give it one purpose and no competing
task tracker. Do not create empty stage files or copy employer-facing design
and setup guidance into the parent. Record an output as pending if editing
its owning repository is outside the current authorization.

### 1. Frame

- **Purpose:** establish the required outcome, boundaries, constraints and
  acceptance criteria before choosing an implementation.
- **Expected output:** the scope, constraints and delivery acceptance already
  owned here, plus material open questions and clearly labelled assumptions.
- **Complete when:** every mandatory assignment area is accounted for,
  exclusions do not remove required behavior, and uncertainties that could
  affect feasibility have an explicit next step. Check the effort budget.

Learning checkpoint: briefly explain the roles, the A1 pallet lifecycle and
what evidence will make the assignment deliverable.

### 2. Explore

- **Purpose:** resolve uncertainties that could change the design or prevent
  local evaluation and free, persistent hosting.
- **Expected output:** short findings with evidence, a proposed choice and its
  limitations. Keep small findings here; link a separate investigation only
  when its substance warrants one. Research is not an implementation task.
- **Complete when:** high-impact unknowns have been checked or are explicit
  assumptions with consequences and a validation step. Timebox investigation
  to the current question; carry lower-impact uncertainty into the plan.

### 3. Design

- **Purpose:** make the data, permissions, API and user interactions consistent
  across normal, denied and failure outcomes.
- **Expected output:** architecture, data relationships, workflows, responsive
  UI behavior, validation and history semantics in UI DESIGN.md; the agreed
  contract in the API README, labelled proposed until implemented. Keep
  development-only planning in the parent and link to the owning decisions.
- **Complete when:** the design covers required roles and workflows, state
  changes and conflicting operations, accessible loading/error states, and
  current versus historical counts. Assumptions and trade-offs are explicit,
  and UI/API expectations agree without silently narrowing the assignment.

Learning checkpoint: trace a Load request from the dialog through backend
permissions, validation and persistence to the refreshed grid. Explain one
rejected operation and why its failure leaves warehouse state consistent.

### 4. Plan

- **Purpose:** turn the design into small, ordered, verifiable feature slices
  that fit the remaining active-time budget.
- **Expected output:** a short ordered slice list here, or a linked parent
  implementation plan if substantial. Give each slice a bounded outcome,
  dependencies, time allowance and observable acceptance checks. Keep live
  progress here. Include tests, documentation and delivery work in the budget.
- **Complete when:** the next slice can be started and checked without
  unresolved design blockers, required work has a feasible order, and optional
  work has a clear cut line. Authorization rules still apply to every action.

### 5. Execute

- **Purpose:** implement the planned slices and validate behavior as it changes.
- **Expected output:** application code and focused tests at their repository
  roots, matching application documentation and truthful AI disclosure; record
  actual check results and the next task here.
- **Complete when:** each required slice meets its acceptance checks, including
  relevant denied/failure paths, and its documentation matches the behavior.
  Record failures and uncertainty; unfinished slices return to the plan rather
  than being marked complete. Integrated delivery checks remain a later gate.

Learning checkpoint: after a consequential change, explain the request/ORM
path or UI state change and one assertion that checks its behavior. Inspect
the code together if the explanation reveals a gap.

### 6. Verify and deliver

- **Purpose:** establish reproducibility and assess the exact candidate that
  would be submitted, then complete the authorized delivery actions.
- **Expected output:** recorded setup and integrated-test commands/results,
  gaps and limitations in the application READMEs; accurate DESIGN.md and
  AI_USAGE.md; the delivery package required by the assignment. Keep candidate
  revisions, evidence links and delivery state here.
- **Complete when:** Delivery acceptance below is supported by actual checks
  of the exact candidate, and the separately authorized publication,
  deployment and submission actions have succeeded. A prepared package stays
  labelled ready for review until those actions and their checks are complete.
  Report failed, skipped or unavailable checks honestly.

Learning checkpoint: reproduce setup from the two application repositories
and explain what the passing Playwright checks prove and what remains untested.

### 7. Learn and sustain

- **Purpose:** retain technical ownership and keep the submitted demonstration
  available for the assignment's qualified availability period.
- **Expected output:** a brief lesson, correction or justified follow-up here
  when useful; update the owning application document if behavior or a known
  limitation changes. Record availability issues and recovery evidence.
- **Complete when:** the initial review demonstrates that the user can explain
  important decisions and navigate the code without AI. Sustainment remains
  open until the required 14-day period after the deadline is met, subject to
  the assignment's free-provider limits and outage-reporting requirements.

Keep learning checkpoints to roughly 1–3 minutes at important decisions or
completed slices, within the active-time budget. Ask what changed, why, the
trade-off and how it was checked; record only useful corrections or open gaps.
They do not require a separate document or an approval at every stage.

## Development expectations

- Derive commands from actual tooling. Report executed results separately from
  planned, skipped or unavailable checks.
- Preserve existing work and applied migrations. Never reset an unspecified
  database or weaken assertions to obtain a passing result.
- Use develop for unfinished work. Publish child revisions before updating
  parent gitlinks. Main promotion requires review and authorization.
- Do not commit or push in any repository without separate, explicit user
  authorization for each action. Keep changes uncommitted for diff and
  verification review. Completing work or passing checks does not authorize
  either action.
- Deployment and form submission require separate explicit authorization.

## AI workflow and disclosure

Leave ai-dev-workflow for setup Step 3; it has not been applied. That step
should preserve this workflow and fill only genuine gaps in instructions,
verification and handoffs, without duplicate rules, empty templates,
unsupported commands or unnecessary tooling.

Document actual AI assistance, supplied planning material, substantial code
reuse, corrections, verification and uncertainty in UI AI_USAGE.md.

The assignment requires an accurate summary of actual AI assistance and
checks; full conversation exports, private prompts, token logs and
subscription details are not required. Do not fabricate a development
narrative or claim that one conversation contains all assistance unless true.

## Current status and active setup

Repository setup is complete. All three repositories are public, with initial
documentation commits on `main` and `develop`. UI/API are independent
repositories registered here as pinned HTTPS submodules. All three working
checkouts are on `develop`. Application development, runtime checks and
deployment have not started.

- [x] Create the public parent and public UI/API repositories; establish
      independent histories, branches, remotes and pinned submodules.
- [x] Draft the seven-stage workflow, outputs, completion criteria and learning
      checkpoints in this document; ready for user review.
- [ ] Apply ai-dev-workflow to fill remaining instruction and coordination gaps.

**Current task:** setup Step 2 documentation is prepared for review. Lifecycle
work is still in Frame/setup; Explore through Learn and sustain have not been
completed merely by defining their criteria. Changes remain uncommitted.

**Blockers:** none for this documentation task. Repository visibility was not
changed; the parent remains public as recorded above.

**Next action:** review the parent-document diff and checks, then request any
revisions or setup Step 3. No implementation, application-document edits,
commits, pushes, deployment or submission are authorized by this step.

**Step 2 review evidence:** PROJECT.md defines the workflow and remains the
single tracker; README.md points to its rules. No extra stage documents were
created. Assignment integrity, unchanged Git HEADs/indexes and unchanged
application working trees passed comparison with this step's starting
snapshot. Documentation whitespace and local-link checks passed. The existing
UI AI_USAGE.md edit is from Step 1 and is outside this step's changes. Add this
workflow assistance to that disclosure when application-document edits are
authorized. Step 1 effort was unmeasured. Step 2 used approximately four
minutes for reading, workflow revision and checks on 1 December 2026; this is
an elapsed-session estimate, not a precise active-time measurement. No
passive dependency or network waits occurred.

### Repository setup handoff — 1 December 2026

- Public remotes:
  [parent](https://github.com/Kashif-Rezwi/wms-development),
  [UI](https://github.com/Kashif-Rezwi/wms-ui),
  [API](https://github.com/Kashif-Rezwi/wms-api).
- Published baseline commits, present on both `main` and `develop`:
  parent `d86a140b473a31cd15db01162cd00ce5eef3e8c6`,
  UI `d4443c924b8399369347acc8dfeca6322fa9b131`,
  API `d502ca2461b754d3018055ac5674627c2198216b`.
- Added repository READMEs and independent ignore rules; UI AI_USAGE.md
  records actual setup assistance. Deferred DESIGN.md until there are design
  decisions to document. No implementation, dependencies, CI or deployment.
- Checks passed: anonymous HTTPS access to all three repositories with Git
  credentials/configuration disabled; published branches; a fresh recursive
  parent clone; standalone UI/API clones; HTTPS submodule configuration;
  `160000` gitlink modes and exact published child SHAs; no application links,
  paths or symlinks to the parent; ignore rules and example-file exceptions.
- Design_Round.md matches its original SHA-256. New/edited setup files passed
  whitespace checks. The full initial check reported three pre-existing
  trailing-whitespace lines in the preserved assignment; they were not edited.
- Initial commits and pushes happened before the user introduced the explicit
  commit/push approval rule. Subsequent PROJECT.md and UI AI_USAGE.md changes
  remain uncommitted and unstaged for review. No later commits or pushes.
- Active effort was not precisely timed; repository review, setup and
  verification were performed. Passive network waits were not timed
  separately. No runtime testing has occurred. No repository setup blockers.

At meaningful handoffs, refresh the current task, blockers and next action
above; include changed files, branches/commits, decisions, actual checks and
active effort. Preserve substantial earlier evidence as history without
maintaining another active checklist.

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

Apply the authorization rules under Development expectations before delivery.
