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
implements the API foundation and isolated backend verification; the remaining
application features and deployment have not begun. The public parent coordinates
the independent public UI/API repositories and is excluded from submission.
The deadline shortfall and uncertain total active-effort headroom remain explicit.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [ ] Execute — [Slice 1 results ready for review](docs/stages/stage-5-execute.md).
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** review Slice 1: API foundation, models/migration, atomic
seed and health/readiness. The 23 backend tests and isolated CLI/HTTP restart
checks passed. No later slice or UI implementation has begun.

**Blockers:** the planned work exceeds the remaining submission window;
prior active effort is unmeasured, so fit within the 8–12-hour total cannot
be confirmed. See [timing and shortfall](docs/stages/stage-4-plan.md#budget-and-deadline-feasibility).
Render eligibility, capacity, expiry and durability remain later authorized
hosting checks.

**Next action:** review the Slice 1 diff/results and the
[remaining forecast](docs/stages/stage-5-execute.md#effort-risks-and-next-handoff),
then decide whether to proceed to the early hosting/persistence checkpoint.
No hosting, provisioning, UI work, staging, commits, pushes or submission
are authorized; deployment and publication still need separate permission.

**Review state:** all three repositories were clean at Slice 1 start. API
foundation/setup/test changes and the parent tracker, development-guide
correction and new Execute record are unstaged. The UI, assignment, completed
stage documents, Git HEADs/indexes and submodule pins are preserved.
[Execute evidence](docs/stages/stage-5-execute.md#verification-performed) records
actual checks and gaps; no authentication or hosted behavior is claimed.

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
- [Stage 5 Execute](docs/stages/stage-5-execute.md) — Slice 1 implementation,
  verification, explanation, observed effort and next handoff.
- [README.md](README.md) — repository links and checkout instructions.
