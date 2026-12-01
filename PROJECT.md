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

Initial setup, Frame, Explore, Design and Plan are reviewed. Execute Slices 1–4
are reviewed; Slices 5–7 (warehouse API, connected UI and dashboard) are implemented
and checked locally, ready for review. Slice 8 administration remains unstarted
because it cannot fit the pre-deadline feature cutoff. Hosting and delivery
remain incomplete. The public parent coordinates the independent public UI/API
repositories and is excluded from submission. Deadline/total-effort risks remain.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [ ] Execute — [Slices 5–7 results and remaining work](docs/stages/stage-5-execute.md#prioritized-slices-58-block--1-december-2026).
- [ ] Verify and deliver — not started.
- [ ] Learn and sustain — not started.

## Current status and active setup

**Current task:** review the verified Slices 5–7 increment: warehouse snapshots,
transactional Load/Unload, map/details/dialogs, shuttle and live/sample dashboard.
64 backend and 16 real-API browser tests passed; five warehouse/dashboard tests
also passed again against the same changed test database.

**Blockers:** administration and later delivery work cannot fit the remaining
window before the unchanged 1 December 23:59 IST deadline. Earlier active effort
is unmeasured, so fit within 8–12 total active hours cannot be confirmed.
Render eligibility, free capacity/quota/expiry, authorized deployment and hosted
persistence remain unverified. See the
[block forecast and gaps](docs/stages/stage-5-execute.md#block-outcome-forecast-and-next-handoff).

**Next action:** review the Slices 5–7 diff and evidence. Administration (Slice 8)
is the next feature if separately resumed with an explicit timing decision;
no deadline extension is assumed. Remaining original allowances total 200 minutes
plus the existing 30-minute contingency; hosting and delivery require separate
authorization. Stop this execution block after verification and handoff.

**Review state:** all repositories started clean on `develop`; parent progress/
evidence and UI/API implementation/tests/docs are unstaged. No staged changes,
HEADs, indexes or parent submodule pins were changed. Assignment and existing
local environments/data/development processes were preserved. No hosting,
staging, commits, pushes or submission occurred.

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
- [README.md](README.md) — repository links and checkout instructions.
