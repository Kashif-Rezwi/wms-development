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

Initial setup, Frame, Explore, Design and Plan are reviewed. Execute Slices 1
and 2 are reviewed; Slice 3 backend authentication is ready for review.
Hosting eligibility and persistence gates remain open. Remaining application features
and deployment have not begun. The public parent coordinates
the independent public UI/API repositories and is excluded from submission.
The deadline shortfall and uncertain total active-effort headroom remain explicit.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [ ] Execute — [Slice 3 authentication results ready for review](docs/stages/stage-5-execute.md#slice-3-backend-authentication-and-current-permissions).
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** review Slice 3 login/me/logout, expiring opaque tokens and
current-role permission checks. All 51 backend tests and an isolated HTTP
authentication rehearsal passed. No UI, admin/reset or hosting work occurred.

**Blockers:** the planned work exceeds the remaining submission window;
prior active effort is unmeasured, so fit within the 8–12-hour total cannot
be confirmed. See [timing and shortfall](docs/stages/stage-4-plan.md#budget-and-deadline-feasibility).
Render eligibility, capacity, quota headroom and existing database expiry
remain unverified; actual new-database expiry and hosted durability require
separately authorized creation/deployment and checks.

**Next action:** review Slice 3 and the
[remaining forecast](docs/stages/stage-5-execute.md#slice-3-effort-and-handoff),
then consider Slice 4 UI foundation/restored sessions under separate scope.
Hosting verification is still pending and independent. No later-slice work,
hosting changes, provisioning, deployment, staging, commits, pushes or submission
are authorized by this slice.

**Review state:** all three repositories were clean at Slice 3 start. API auth
source/tests/settings/routes/README and these parent progress/execution records
change, unstaged. UI, assignment, completed stages, migrations, dependencies,
seed and probe code, HEADs/indexes and submodule pins are preserved.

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
- [Stage 5 Execute](docs/stages/stage-5-execute.md) — Slice 1 foundation,
  Slice 2 hosting proposal and Slice 3 authentication evidence and handoffs.
- [README.md](README.md) — repository links and checkout instructions.
