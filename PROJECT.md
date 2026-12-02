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
The last verified Render deployments use the main runtime; application develop
adds only documentation corrections. Historical failures/skips and provider limits
remain disclosed. The optional indicator stays deferred.

**Assessment submission is closed after the missed deadline and was not
performed.** Technical completion is independent project completion, not
assessment delivery, an extension or acceptance. Implementation, technical
verification and reviewed learning documentation are complete; **active project
work is closed** at the owner's request. The sole main assignment chat snapshot
is archived with marked privacy redactions. Independent mastery and future
availability are not certified; optional maintenance remains owner-led follow-up.

## Lifecycle tracker

- [x] Frame — [completed framing](docs/stages/stage-1-framing.md).
- [x] Explore — [completed findings and decisions](docs/stages/stage-2-explore.md).
- [x] Design — [completed decisions and consistency review](docs/stages/stage-3-design.md).
- [x] Plan — [accepted slices and timing risks](docs/stages/stage-4-plan.md).
- [x] Execute — [required implementation and local checks complete](docs/stages/stage-5-execute.md#post-review-execute-gap-closure--2-december-2026); optional indicator deferred.
- [x] Verify and deliver — [technical verification and project handoff complete](docs/stages/stage-6-verify-deliver.md#technical-completion-and-publication-handoff); assessment submission closed, not performed.
- [x] Learn and sustain — [reviewed learning documentation finalized](docs/stages/stage-7-learn-sustain.md#project-closeout-and-chat-archive); active work closed, independent mastery and future availability not certified.

## Current status and active setup

**Current task:** none active. Project wrap-up records the reviewed Stage 7
notes and privacy-reviewed main-chat archive; implementation and technical
verification remain complete with disclosed failures/skips and limitations.

**Blockers:** none to active-work closure. Independent mastery, managed-data
restore capability and future uptime are not certified. Historical transport/
timing limits and dated quota/expiry observations remain disclosed in Stage 6.
Assessment submission is closed and not submitted. Total 8–12-hour compliance
cannot be confirmed because earlier active effort was unmeasured.

**Next action:** owner review of the uncommitted closeout diff. Any later demo
retention, manual checks, backups or isolated recovery rehearsal are optional
future follow-up under the Stage 7 plan, with separate authorization as needed.
No further agent work or assessment submission is planned; the indicator stays deferred.

**Review state:** parent/API/UI are on develop; published revisions and exact
main/deployment boundaries are recorded in the
[Stage 6 handoff](docs/stages/stage-6-verify-deliver.md#technical-completion-and-publication-handoff).
The parent began clean after the reviewed Stage 7 work was committed. Only
PROJECT.md, the Stage 7 document, the development guide's
[chat scope note](docs/development.md#ai-workflow-and-disclosure) and its linked
archive change here, unstaged. Application trees, gitlinks, all HEADs/indexes,
main refs and assignment remain unchanged. Export structure/chronology and marked
redactions are verified; documentation and preservation checks are recorded in
the closeout notes (137 local links/anchors and whitespace/assignment/scope
checks passed). No application tests, installs, WMS live checks, backups,
restores, staging, commits, pushes, deployment or submission occurred.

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
- [Stage 7 Learn and sustain](docs/stages/stage-7-learn-sustain.md) — three
  walkthroughs, evidence limitations, manual sustainment/recovery and review handoff.
- [README.md](README.md) — repository links and checkout instructions.
