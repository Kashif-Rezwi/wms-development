# Development guide

Reusable procedures for the public WMS coordination repository. Start with
[PROJECT.md](../PROJECT.md) for current status and task scope. Substantive stage
work belongs in dedicated documents as described below; the unchanged
[assignment](../Design_Round.md) remains authoritative.

## Repository ownership

- `wms-development` — coordination repository, currently public from Step 1.
  Owns assignment documents, development plans, internal AI guidance,
  progress and handoffs.
  It is excluded from the assessment submission.
- `wms-ui` — public frontend repository. Owns the application, build
  configuration, Playwright suite and root README.md, DESIGN.md and AI_USAGE.md.
- `wms-api` — public backend repository. Owns the application, migrations,
  reproducible data setup, backend tests, evaluator configuration and root
  setup/contract README.md.

Keep each application at its repository root. Track UI/API in the parent
as Git submodules using HTTPS URLs and pinned commits.

Both applications must install, build, test and run independently of the
parent. Their committed content must contain no links, imports, symlinks,
required files or filesystem dependencies pointing to the parent.

Keep public architecture and product decisions in UI DESIGN.md, and the
implemented API contract in the API README. Avoid competing copies in the
parent. Public links between UI and API are appropriate.

Within the parent, [PROJECT.md](../PROJECT.md) owns concise purpose and scope
summaries, key constraints, overall status, the single lifecycle tracker,
current task, blockers, next action and links. Substantive stage work,
including detailed requirements and acceptance criteria, belongs under `docs/stages/`,
starting with [Stage 1 framing](stages/stage-1-framing.md). This development
guide owns reusable procedures and historical setup evidence. Create later
stage documents when substantive work begins, never as empty placeholders.

## Seven-stage workflow

Follow Frame → Explore → Design → Plan → Execute → Verify and deliver →
Learn and sustain. Return to an earlier stage when new evidence changes a
decision; update its owning document and the current task in PROJECT.md. Defining this
workflow does not mean its stages have been completed.

Outputs belong in the files identified under Repository ownership. Keep
progress only in PROJECT.md; put substantive findings, assumptions, plans and
evidence in the relevant dedicated stage document. Create additional parent
documents only when they serve a distinct purpose, without a competing task
tracker. Do not create empty stage files or copy employer-facing design and
setup guidance into the parent. Record an output as pending if editing its
owning repository is outside the current authorization.

### 1. Frame

- **Purpose:** establish the required outcome, boundaries, constraints and
  acceptance criteria before choosing an implementation.
- **Expected output:** scope, constraints, delivery acceptance, material open
  questions and clearly labelled assumptions in the
  [Frame document](stages/stage-1-framing.md).
- **Complete when:** every mandatory assignment area is accounted for,
  exclusions do not remove required behavior, and uncertainties that could
  affect feasibility have an explicit next step. Check the effort budget.

Learning checkpoint: briefly explain the roles, the A1 pallet lifecycle and
what evidence will make the assignment deliverable.

### 2. Explore

- **Purpose:** resolve uncertainties that could change the design or prevent
  local evaluation and free, persistent hosting.
- **Expected output:** short findings with evidence, a proposed choice and its
  limitations in the stage document; link a separate investigation only when
  its substance warrants one. Research is not an implementation task.
- **Complete when:** high-impact unknowns have been checked or are explicit
  assumptions with consequences and a validation step. Timebox investigation
  to the current question; carry lower-impact uncertainty into the plan.

### 3. Design

- **Purpose:** make the data, permissions, API and user interactions consistent
  across normal, denied and failure outcomes.
- **Expected output:** architecture, data relationships, workflows, responsive
  UI behavior, validation and history semantics in UI DESIGN.md; the agreed
  contract in the API README, labelled proposed until implemented. Keep
  development-only planning in the parent stage document and link to the
  owning decisions.
- **Complete when:** the design covers required roles and workflows, state
  changes and conflicting operations, accessible loading/error states, and
  current versus historical counts. Assumptions and trade-offs are explicit,
  and UI/API expectations agree without silently narrowing the assignment.

Learning checkpoint: trace a Load request from the dialog through backend
permissions, validation and persistence to the refreshed grid. Explain one
rejected operation and why its failure leaves warehouse state consistent.

### 4. Plan

- **Purpose:** turn the design into small, ordered, verifiable feature slices
  that fit the remaining active-time budget.
- **Expected output:** an ordered slice list in the dedicated stage document.
  Give each slice a bounded outcome,
  dependencies, time allowance and observable acceptance checks. Keep live
  progress in PROJECT.md. Include tests, documentation and delivery in the budget.
- **Complete when:** the next slice can be started and checked without
  unresolved design blockers, required work has a feasible order, and optional
  work has a clear cut line. Authorization rules still apply to every action.

### 5. Execute

- **Purpose:** implement the planned slices and validate behavior as it changes.
- **Expected output:** application code and focused tests at their repository
  roots, matching application documentation and truthful AI disclosure; record
  check evidence in the stage document and the next task in PROJECT.md.
- **Complete when:** each required slice meets its acceptance checks, including
  relevant denied/failure paths, and its documentation matches the behavior.
  Record failures and uncertainty; unfinished slices return to the plan rather
  than being marked complete. Integrated delivery checks remain a later gate.

Learning checkpoint: after a consequential change, explain the request/ORM
path or UI state change and one assertion that checks its behavior. Inspect
the code together if the explanation reveals a gap.

### 6. Verify and deliver

- **Purpose:** establish reproducibility and assess the exact candidate that
  would be submitted, then complete the authorized delivery actions.
- **Expected output:** recorded setup and integrated-test commands/results,
  gaps and limitations in the application READMEs; accurate DESIGN.md and
  AI_USAGE.md; the delivery package required by the assignment. Keep candidate
  revisions and evidence links in the stage document, with delivery state
  in PROJECT.md.
- **Complete when:** [Frame delivery acceptance](stages/stage-1-framing.md#delivery-acceptance)
  is supported by actual checks
  of the exact candidate, and the separately authorized publication,
  deployment and submission actions have succeeded. A prepared package stays
  labelled ready for review until those actions and their checks are complete.
  Report failed, skipped or unavailable checks honestly.

Learning checkpoint: reproduce setup from the two application repositories
and explain what the passing Playwright checks prove and what remains untested.

### 7. Learn and sustain

- **Purpose:** retain technical ownership and keep the submitted demonstration
  available for the assignment's qualified availability period.
- **Expected output:** a brief lesson, correction or justified follow-up in the
  stage document when useful; update the owning application document if behavior or a known
  limitation changes. Record availability issues and recovery evidence.
- **Complete when:** the initial review demonstrates that the user can explain
  important decisions and navigate the code without AI. Sustainment remains
  open until the required 14-day period after the deadline is met, subject to
  the assignment's free-provider limits and outage-reporting requirements.

Keep learning checkpoints to roughly 1–3 minutes at important decisions or
completed slices, within the active-time budget. Explain what changed, why,
the trade-off and how it was checked; record only useful corrections or gaps.
Do not ask the user to repeat documented requirements. Ask only about genuine
ambiguity, missing context or decisions requiring their input; use quizzes
only when explicitly requested.
They do not require a separate document or an approval at every stage.

## Development expectations

- Whenever implementing or modifying UI, use `frontend-ui-engineering` for
  implementation and `web-design-guidelines` for a focused review of the
  affected UI. Apply both within the agreed stack, architecture and scope;
  skill examples do not justify extra dependencies or tooling. Keep this
  agent guidance in the parent; application repositories remain self-contained.
- Preserve existing work and applied migrations. Never reset an unspecified
  database or weaken assertions to obtain a passing result.
- Use develop for unfinished work. Publish child revisions before updating
  parent gitlinks. Main promotion requires review and authorization.
- Do not commit or push in any repository without separate, explicit user
  authorization for each action. Keep changes uncommitted for diff and
  verification review. Completing work or passing checks does not authorize
  either action.
- Deployment and form submission require separate explicit authorization.

## Verification

For parent instruction and documentation changes:

1. At start or resume, inspect `git status --short --branch`,
   `git rev-parse HEAD` and `git diff --cached` in the parent and affected
   submodules. Check actual state against the current task before trusting
   historical handoffs; preserve existing work.
2. From the parent, run `git diff --check` and `git diff --cached --check`;
   review both `git diff` and `git diff --cached`. Read new
   files listed by `git ls-files --others --exclude-standard` too; ordinary
   diffs omit them. Check local links/heading anchors, unresolved placeholders,
   duplicated guidance and consistency with the assignment and task scope.
3. Check `shasum -a 256 Design_Round.md` against the preserved original:
   `781567f428ff0c028353f9fd702194ef5e7c4eaf6e9098e66b53aa7bef2f2a5c`.
   Confirm out-of-scope files, application contents, Git HEADs and indexes
   match the starting state. Inspect final status and report exact checks,
   results and omissions in PROJECT.md, linking detailed stage evidence.

When application tooling exists, discover checks from each application's
actual configuration and README; inspect script dependencies and lifecycle
hooks before running them. Record working directory, relevant environment,
commands and results. Avoid repeating checks already covered by another
command, and retain the integrated
[Delivery acceptance](stages/stage-1-framing.md#delivery-acceptance) gate. Application
checks are required when relevant application code changes; documentation-only
checks do not establish runtime behavior. Confirm actual
agent instruction loading in a fresh session when available; static checks
alone do not establish that loading occurred.

## AI workflow and disclosure

Setup Step 3 applies ai-dev-workflow to the existing guidance. AGENTS.md is
the agent entry point; this document owns the detailed procedures, usable
without that skill installed. Future workflow audits should change only
confirmed gaps, without duplicate rules, empty templates, unsupported
commands or unnecessary tooling.

Document actual AI assistance, supplied planning material, substantial code
reuse, corrections, verification and uncertainty in UI AI_USAGE.md.

The assignment requires an accurate summary of actual AI assistance and
checks; full conversation exports, private prompts, token logs and
subscription details are not required. Do not fabricate a development
narrative or claim that one conversation contains all assistance unless true.
UI AI_USAGE.md owns the current disclosure; keep it aligned with actual
design, implementation, reuse, corrections and verification as work proceeds.

The [main assignment chat archive](ai-history/wms-development-chat.json) preserves
the native JSON from the owner's [shared conversation](https://chatgpt.com/s/cx_6b0fed2e05208191aa00a453731fb51c),
“Set up WMS repositories.” The owner confirms this is the assignment's sole main
chat. This snapshot runs from repository setup through the final Stage 7
walkthrough, before the wrap-up request. Turn/item order and narrative are
preserved; local home usernames are marked `[REDACTED_LOCAL_USERNAME]`.
The source's `<SECRET>` placeholders, image references and unavailable-image
markers remain as supplied; image bytes are not embedded in this JSON. No missing
content is reconstructed or additional AI activity inferred from this snapshot.

## Handoffs

At meaningful handoffs, refresh the current task, blockers and next action
in PROJECT.md. Put detailed changed-file, branch/commit, decision, check and
active-effort evidence in the relevant stage document, linked from that
record. Preserve substantial earlier evidence as history without another
active checklist.

On resume, follow the state checks under Verification. Notes alone do not
transfer uncommitted files to another checkout; transfer the actual changes
through a user-controlled patch or separately authorized Git action, then
confirm the files are available before continuing.

## Setup evidence (historical)

The records below describe the document locations and Git state at those
handoffs. Current ownership is defined above; current status is in PROJECT.md.

**Step 3 handoff (historical):** the starting checkouts were clean on `develop`,
at parent
`9cabbb22bb349082f50f383ed4b43016ad515d12`, UI
`20b97cdec8d16915a62525904fd7f4eb72cb6274` and API
`d502ca2461b754d3018055ac5674627c2198216b`. Only AGENTS.md and PROJECT.md
were changed, uncommitted and unstaged at that handoff. The entry point and
verification/resume guidance address missing instructions; status corrections reflect the user's
Step 2 publication.

**Step 3 checks:** `git diff --check` passed; `shasum -a 256 Design_Round.md`
matched the original. Inline `python3` checks passed for local links/anchors,
placeholders, whitespace, stage/budget/acceptance preservation and edit scope.
A before/after hash and Git-state comparison confirmed the assignment,
README, configuration, application files, HEADs and indexes were unchanged.
The diff and new entry point were reviewed manually; a repeated workflow
audit requires no additional files or adapters. Fresh-session instruction
loading was not performed; application checks are absent and not applicable.
Step 3 took approximately five minutes of elapsed reading/editing/checking
time on 1 December 2026, not a precise active-time measurement. No passive
dependency or network waits occurred.

**Step 2 review evidence (historical):** PROJECT.md defines the workflow and
remains the single tracker; README.md points to its rules. No extra stage documents were
created. Assignment integrity, unchanged Git HEADs/indexes and unchanged
application working trees passed comparison with this step's starting
snapshot. Documentation whitespace and local-link checks passed. The existing
UI AI_USAGE.md edit was from Step 1; the user has since committed and pushed
that edit and Step 2. Step 1 effort was unmeasured. Step 2 used approximately
four minutes for reading, workflow revision and checks on 1 December 2026; this is
an elapsed-session estimate, not a precise active-time measurement. No
passive dependency or network waits occurred.

### Repository setup handoff — 1 December 2026

- Public remotes:
  [parent](https://github.com/Kashif-Rezwi/wms-development),
  [UI](https://github.com/Kashif-Rezwi/wms-ui),
  [API](https://github.com/Kashif-Rezwi/wms-api).
- Initial published baseline commits (historical setup evidence):
  parent `d86a140b473a31cd15db01162cd00ce5eef3e8c6`,
  UI `d4443c924b8399369347acc8dfeca6322fa9b131`,
  API `d502ca2461b754d3018055ac5674627c2198216b`.
- Added repository READMEs and independent ignore rules; UI AI_USAGE.md
  records actual setup assistance. Deferred DESIGN.md until there are design
  decisions to document. No implementation, dependencies, CI or deployment.
- Checks passed: anonymous HTTPS access to all three repositories with Git
  credentials/configuration disabled; published branches; a fresh recursive
  parent clone; standalone UI/API clones; HTTPS submodule configuration;
  `160000` gitlink modes and exact published child SHAs; no application links,
  paths or symlinks to the parent; ignore rules and example-file exceptions.
- Design_Round.md matches its original SHA-256. New/edited setup files passed
  whitespace checks. The full initial check reported three pre-existing
  trailing-whitespace lines in the preserved assignment; they were not edited.
- Initial commits and pushes happened before the user introduced the explicit
  commit/push approval rule. At the Step 1 handoff, PROJECT.md and UI AI_USAGE.md
  updates remained uncommitted for review; the user later published them with
  Step 2. Current state is recorded above.
- Active effort was not precisely timed; repository review, setup and
  verification were performed. Passive network waits were not timed
  separately. No runtime testing has occurred. No repository setup blockers.
