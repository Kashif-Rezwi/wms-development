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
assessment delivery, an extension or acceptance. Stage 7 has covered the
Load/Unload and restored-session explanations; independent understanding and
future availability remain unverified.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [x] Execute — [required implementation and local checks complete](docs/stages/stage-5-execute.md#post-review-execute-gap-closure--2-december-2026); optional indicator deferred.
- [x] Verify and deliver — [technical verification and project handoff complete](docs/stages/stage-6-verify-deliver.md#technical-completion-and-publication-handoff); assessment submission closed, not performed.
- [ ] Learn and sustain — [source walkthroughs and manual sustainment outline](docs/stages/stage-7-learn-sustain.md); in progress, stopped for discussion after walkthrough 2.

## Current status and active setup

**Current task:** Stage 7 walkthrough 2: clarify HTTP 400 wording, then trace
restored sessions, current permissions, fixed expiry, revocation and delayed
responses through the actual UI/API and focused test source. Notes are prepared
for discussion; verification/operations walkthrough 3 has not begun.

**Blockers:** none to source reading. Independent understanding/navigation has
not yet been observed; discussion points are recorded without claiming mastery.
Historical transport/timing limits and future availability remain as disclosed
in Stage 6. Assessment submission is closed. Earlier active effort is unmeasured;
total 8–12-hour compliance cannot be confirmed or reset by learning work.

**Next action:** discuss restored sessions and revocation, recording actual
questions/corrections before walkthrough 3. Do not advance further in this
handoff. Learning and sustainment remain incomplete; the optional indicator
stays deferred and no provider action is planned here.

**Review state:** parent/API/UI are on develop; published revisions and exact
main/deployment boundaries are recorded in the
[Stage 6 handoff](docs/stages/stage-6-verify-deliver.md#technical-completion-and-publication-handoff).
Stage 6 closure is reviewed/published. Existing unstaged PROJECT.md and untracked
Stage 7 notes are extended for walkthrough 2, remaining unstaged for review.
Application trees,
gitlinks, all HEADs/indexes, main refs and assignment remain unchanged.
Documentation/source-reference checks passed (121 local links/anchors,
assignment integrity, whitespace and unchanged application state). No tests
or live service checks were run for this learning-only work.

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
- [Stage 7 Learn and sustain](docs/stages/stage-7-learn-sustain.md) — Load/Unload
  and session/access walkthroughs, discussion boundary and manual demo recovery.
- [README.md](README.md) — repository links and checkout instructions.
