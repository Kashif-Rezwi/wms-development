# Warehouse Management System

## Purpose and scope

Build a working, explainable warehouse application for inspecting stock and
controlling pallet loading/unloading, with persistent data and reproducible
setup.

Scope covers the warehouse map and pallet details, role-based stock operations
and user administration, shuttle status and the occupancy/history dashboard.
The [Frame document](docs/stages/stage-1-framing.md) owns detailed requirements,
acceptance criteria and exclusions; hardware integration and movement/battery
simulation are outside the planned scope.

## Key constraints

- **Stack:** React + TypeScript frontend and Django REST Framework API.
- **Budget:** 8–12 total active hours, including setup. Earlier active effort
  was not precisely timed.
- **Working deadline:** 1 December 2026, 11:59 PM IST.
- **Data:** use synthetic records; keep credentials and private data out of
  committed source.
- **Hosting:** free HTTPS UI/API with durable data across ordinary restarts;
  no hosting payment, payment card, paid external API or custom domain required.
- **Independence:** UI/API remain self-contained at their repository roots,
  without links or dependencies on the parent.

## Overall status

Initial setup, Frame, Explore, Design and Plan are reviewed. The post-review local
Execute gaps are corrected and checked: account refresh/confirmation, safe cleanup,
portable race/self-reset tests and production serving/configuration. Fresh standalone
checks pass; the optional indicator remains deferred. Isolated PostgreSQL tests
pass, and the final UI/API candidates are published and live on Render with
verified restart persistence. The Stage 6 follow-up has 23 hosted passes, no
failures and one intentional skip; prior failures are retained and quota headroom
is observed. The owner confirms card-free hosting. Assessment submission is
closed after the missed deadline; the project continues independently.
Documentation publication and the refreshed project handoff remain open, so
Verify and deliver is not yet marked complete. The public parent remains
coordination-only; no deadline extension or assessment submission is claimed.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [ ] Execute — [local corrections checked; release gates remain](docs/stages/stage-5-execute.md#post-review-execute-gap-closure--2-december-2026).
- [ ] Verify and deliver — [candidate review and Render preflight](docs/stages/stage-6-verify-deliver.md).
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** reviewed Stage 6 documentation is committed locally on
develop; prepare separately authorized publication for independent project completion.
82 backend tests passed; fresh standalone UI/API Chromium checks passed 24/24
twice with no skips/flaky results. Production/Gunicorn checks pass locally;
82 tests plus four repeated race cases also pass on an owned TLS PostgreSQL
15.14 cluster. Hosted readiness, role access, HTTPS/CORS/SPA and ordinary restart
persistence pass. The retained earlier hosted report has 21 passes/2 failures/
1 intentional skip; its missing predecessor is not reconstructed. New targeted
checks pass 3/3 and the unchanged full hosted suite passes 23/0/1 with a 90-second
test allowance and no retries. All original stock/accounts are preserved.

**Blockers:** no implementation blocker is identified in the current evidence.
Documentation commits still need separately authorized publication and a refreshed
candidate/package record. Historical transport resets remain unexplained and
future availability is not guaranteed. The assessment closed after the
1 December 23:59 IST deadline and will not be submitted. Earlier active effort
is unmeasured; total 8–12-hour compliance cannot be confirmed.

**Next action:** publish the reviewed child develop commits when authorized,
then update/commit the parent gitlinks and publish parent develop. Refresh the
project package/provenance and assess Stage 6 closure for the independent project;
keep the optional indicator deferred. See the
[release evidence](docs/stages/stage-6-verify-deliver.md).

**Review state:** this handoff commits parent evidence/status and application
documentation on develop. No runtime/configuration/test source, assignment or
main revision changes. Parent gitlinks retain the published child revisions until
child publication, following the development guide. No push, main promotion,
redeployment or assessment submission is included in this commit-only request.
The [Stage 6 handoff](docs/stages/stage-6-verify-deliver.md#local-documentation-commit-handoff)
records checks and the next publication step.

## Documents

- [Assignment](Design_Round.md) — authoritative, unchanged requirements.
- [Development guide](docs/development.md) — repository/document ownership,
  reusable seven-stage procedures, authorization, verification and handoffs;
  includes [historical setup evidence](docs/development.md#setup-evidence-historical).
- [Stage 1 framing](docs/stages/stage-1-framing.md) — required behavior,
  evaluation/delivery criteria, constraints, remaining technical decisions
  and the understanding explanation.
- [Stage 2 Explore](docs/stages/stage-2-explore.md) — official-source findings,
  recommendations, trade-offs and remaining feasibility risks.
- [Stage 3 Design](docs/stages/stage-3-design.md) — development reasoning,
  canonical application-document links and review evidence.
- [Stage 4 Plan](docs/stages/stage-4-plan.md) — ordered slices, dependencies,
  time allowances, acceptance/learning checks and feasibility risks.
- [Stage 5 Execute](docs/stages/stage-5-execute.md) — foundation, hosting
  proposal, authentication, UI/session and warehouse/dashboard evidence, effort
  and handoffs.
- [Stage 6 Verify and deliver](docs/stages/stage-6-verify-deliver.md) — independent
  slice acceptance review, existing Render preflight and release evidence/gaps.
- [README.md](README.md) — repository links and checkout instructions.
