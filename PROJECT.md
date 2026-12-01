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

Initial setup, Frame, Explore, Design and Plan are reviewed. Execute Slice 1
is reviewed; Slice 2's hosting preflight/proposal is prepared with account
eligibility and persistence gates still open. Remaining application features
and deployment have not begun. The public parent coordinates
the independent public UI/API repositories and is excluded from submission.
The deadline shortfall and uncertain total active-effort headroom remain explicit.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [ ] Execute — [Slice 2 preflight/proposal ready for review](docs/stages/stage-5-execute.md#slice-2-hosting-preflight-and-deployment-proposal).
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** review the minimal API/PostgreSQL deployment proposal.
Authenticated Render account facts were inaccessible and remain unverified;
published limits support conditional feasibility only. No authentication,
application edits or resource creation occurred in Slice 2.

**Blockers:** the planned work exceeds the remaining submission window;
prior active effort is unmeasured, so fit within the 8–12-hour total cannot
be confirmed. See [timing and shortfall](docs/stages/stage-4-plan.md#budget-and-deadline-feasibility).
Render eligibility, capacity, quota headroom and existing database expiry
remain unverified; actual new-database expiry and hosted durability require
separately authorized creation/deployment and checks.

**Next action:** review the proposal, account-access gaps and
[remaining forecast](docs/stages/stage-5-execute.md#slice-2-handoff-effort-and-remaining-forecast).
The hosting gate needs authenticated read-only evidence, reviewed production
configuration and separate authorization for later changes/resources/deployment.
No authentication work, installs, provisioning, deployment, staging, commits,
pushes or submission are authorized by this preflight.

**Review state:** all three repositories were clean at Slice 2 start. Only
PROJECT.md and the existing Execute record change, unstaged. Both application
repositories, assignment, completed stage documents, HEADs/indexes and submodule
pins are preserved. The Execute record distinguishes inspected public sources,
inaccessible account facts and runtime checks still required.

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
- [Stage 5 Execute](docs/stages/stage-5-execute.md) — Slice 1 implementation
  evidence and Slice 2 hosting preflight/proposal, effort and handoffs.
- [README.md](README.md) — repository links and checkout instructions.
