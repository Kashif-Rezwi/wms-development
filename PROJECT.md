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

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [ ] Plan — not started.
- [ ] Execute — not started.
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** Design documentation corrections and consistency review are complete.
Core features take priority; the server-active indicator stays near the end.
Plan has not begun.

**Blockers:** none for Design. Render account eligibility, free
capacity and database expiry remain unverified before authorized provisioning;
[remaining risks](docs/stages/stage-2-explore.md#review-decisions-and-remaining-risks)
are explicit.

**Next action:** review these documentation corrections, then request Plan.
No implementation, installation, provisioning,
deployment, staging, commits, pushes or submission are authorized.

**Review state:** staged PROJECT.md, Design stage, UI DESIGN.md and API README
versions are preserved. Corrections to those files and the Explore note are
unstaged. Documentation checks passed; [review evidence](docs/stages/stage-3-design.md#validation-and-observed-effort)
records scope and gaps. No runtime verification occurred.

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
- [README.md](README.md) — repository links and checkout instructions.
