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
verified restart persistence. Hosted test failures, quota confirmation and delivery
remain open, so the whole phase is not marked complete.
The public parent remains coordination-only; no deadline extension is assumed.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [ ] Execute — [local corrections checked; release gates remain](docs/stages/stage-5-execute.md#post-review-execute-gap-closure--2-december-2026).
- [ ] Verify and deliver — [candidate review and Render preflight](docs/stages/stage-6-verify-deliver.md).
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** review the deployed candidate and remaining delivery gaps.
82 backend tests passed; fresh standalone UI/API Chromium checks passed 24/24
twice with no skips/flaky results. Production/Gunicorn checks pass locally;
82 tests plus four repeated race cases also pass on an owned TLS PostgreSQL
15.14 cluster. Hosted readiness, role access, HTTPS/CORS/SPA and ordinary restart
persistence pass. Two full hosted Chromium runs each had 21 passes/2 failures/
1 intentional skip; focused administration/recovery then passed 2/2.

**Blockers:** the 1 December 23:59 IST deadline has passed; no extension or
submission is assumed. Render database expiry is verified as 31 December 2026;
account-specific eligibility/quota headroom and future availability remain
unverified. Hosted connection-reset causes remain unproven. Final published/
deployed SHAs and the refreshed package are recorded in the release evidence.
Earlier active effort is unmeasured; total 8–12-hour compliance
cannot be confirmed.

**Next action:** review the disclosed hosted failures, confirm Render quota
headroom and resolve missed-deadline handling before authorizing submission.
The user authorized the completed application publication/main merges and
existing-setup deployment. Follow the
[release evidence and remaining gates](docs/stages/stage-6-verify-deliver.md);
submission remains unauthorized. Keep the optional indicator deferred.

**Review state:** authorized API/UI commits, pushes and main merges succeeded;
both child checkouts are clean on deployment `main` at the recorded checkpoint.
This parent handoff records the published child pins and release evidence. Runtime/
test inputs match the passing standalone rehearsal; only release documentation
changed afterward. Assignment remains unchanged. Final Git/deployment state
belongs in the [release evidence](docs/stages/stage-6-verify-deliver.md), with
interim revisions distinguished from final submission candidates.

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
