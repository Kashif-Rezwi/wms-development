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

Frame, Explore, Design, Plan, required Execute work and Stage 6 technical
verification/project handoff are complete. Reviewed UI/API documentation is
published on develop, and parent develop already pins those child revisions.
Main and the live Render deployments retain the verified runtime; develop adds
only documentation corrections. Historical failures/skips and provider limits
remain disclosed. The optional indicator stays deferred.

**Assessment submission is closed after the missed deadline and was not
performed.** Technical completion is independent project completion, not
assessment delivery, an extension or acceptance. Stage 7 is proposed, not started.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [x] Execute — [required implementation and local checks complete](docs/stages/stage-5-execute.md#post-review-execute-gap-closure--2-december-2026); optional indicator deferred.
- [x] Verify and deliver — [technical verification and project handoff complete](docs/stages/stage-6-verify-deliver.md#technical-completion-and-publication-handoff); assessment submission closed, not performed.
- [ ] Learn and sustain — [brief agenda proposed](docs/stages/stage-6-verify-deliver.md#proposed-stage-7-agenda); not started.

## Current status and active setup

**Current task:** review the Stage 6 technical closure, published-develop
provenance and refreshed independent-project package. Child documentation
publication and parent gitlinks are confirmed; no further implementation blocker
is identified. Local evidence remains 82 backend tests on SQLite/isolated
PostgreSQL and two 24/24 Chromium runs. Hosted evidence retains the earlier
21-pass/2-failure/1-skip report, targeted 3/3 and latest full 23-pass/0-failure/
1-intentional-skip run with a 90-second allowance and no retries.

**Blockers:** none to technical closure. Historical transport resets remain
unexplained, default hosted test timing is limited and future availability is
not guaranteed. The owner confirms card-free hosting; quota headroom is supported
by the recorded snapshot. Assessment submission is closed. Earlier active effort
is unmeasured; total 8–12-hour compliance cannot be confirmed.

**Next action:** review this parent documentation update and project handoff,
then choose a short Stage 7 code walkthrough. Learning and future sustainment
are not marked complete. Keep the optional indicator deferred; main promotion,
deployment changes and assessment submission are outside this handoff.

**Review state:** parent/API/UI are on develop; published revisions and exact
main/deployment boundaries are recorded in the
[Stage 6 handoff](docs/stages/stage-6-verify-deliver.md#technical-completion-and-publication-handoff).
Only PROJECT.md and the Stage 6 record are changed locally, unstaged for review.
Application trees, gitlinks, all HEADs/indexes, main refs and assignment are
unchanged by this task. The refreshed package contains the published child
develop source and preserved evidence. No runtime suite was rerun for these
parent-only edits; read-only live health/readiness/login checks passed.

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
