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

Initial setup and Frame are complete. No application implementation, runtime
verification or deployment has begun. The public parent coordinates the
independent public UI/API repositories and is excluded from submission.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [ ] Explore — not started.
- [ ] Design — not started.
- [ ] Plan — not started.
- [ ] Execute — not started.
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** Stage 1 framing is updated to focus on the required features,
with the two administrative evidence sections removed. Ready for review;
Explore has not begun.

**Blockers:** none for Frame. Later choices are listed under
[remaining technical decisions](docs/stages/stage-1-framing.md#remaining-technical-decisions).

**Next action:** review the Stage 1 update, then explicitly request Explore.
No implementation, staging, commits, pushes, deployment or submission are
authorized.

**Review state:** existing staged changes and submodule differences are
preserved. This task's documentation edits remain unstaged.

## Documents

- [Assignment](Design_Round.md) — authoritative, unchanged requirements.
- [Development guide](docs/development.md) — repository/document ownership,
  reusable seven-stage procedures, authorization, verification and handoffs;
  includes [historical setup evidence](docs/development.md#setup-evidence-historical).
- [Stage 1 framing](docs/stages/stage-1-framing.md) — required behavior,
  evaluation/delivery criteria, constraints, remaining technical decisions
  and the understanding explanation.
- [README.md](README.md) — repository links and checkout instructions.
