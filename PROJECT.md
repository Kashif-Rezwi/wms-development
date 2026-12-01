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

Initial setup, Frame, Explore and Design are complete. No application
implementation, runtime verification or deployment has begun. The public parent coordinates the
independent public UI/API repositories and is excluded from submission.
Plan is prepared for review, with a deadline shortfall and uncertain total
active-effort headroom explicitly recorded.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [ ] Plan — [ordered slices and timing ready for review](docs/stages/stage-4-plan.md).
- [ ] Execute — not started.
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** review the implementation plan and its budget/deadline
feasibility. Required workflows, quality, verification and delivery have
bounded allowances; the server-active indicator stays near the end.
Execute has not begun.

**Blockers:** the planned work exceeds the remaining submission window;
prior active effort is unmeasured, so fit within the 8–12-hour total cannot
be confirmed. See [timing and shortfall](docs/stages/stage-4-plan.md#budget-and-deadline-feasibility).
Render eligibility, capacity, expiry and durability remain later authorized
hosting checks.

**Next action:** review the plan and timing shortfall, then authorize the
recommended first Execute slice: API foundation, data and repeatable seed.
This task authorizes no implementation, installation, provisioning, deployment,
staging, commits, pushes or submission.

**Review state:** all three repositories were clean at Plan start. Only
PROJECT.md is modified and the Stage 4 document is untracked; both are unstaged.
Application files, Git HEADs, indexes and submodule pins are preserved.
[Plan review evidence](docs/stages/stage-4-plan.md#planning-review-evidence)
records documentation checks and remaining gaps; no runtime verification occurred.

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
- [README.md](README.md) — repository links and checkout instructions.
