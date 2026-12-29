# Sprint 0 Plan — Workout Tracking + AI Trainer

**Status**: Proposed; scope re-baseline approved by user  
**Proposed kickoff**: Monday, 2027-01-04 (the kickoff note said “tomorrow,” but 2026-12-29 is Tuesday)  
**Purpose**: Complete product, architecture, repository, and quality gates before feature coding.

## Sprint 0 work

| Work item | Owner(s) | Rough SP | Dependency / exit evidence |
|---|---|---:|---|
| Ratify `CODING_GUIDELINES.md` and ADR 0001 | Principal Architect | 3 | PA ratification recorded 2026-12-29; Product Lead acknowledgment recorded; unresolved decisions tracked |
| Break approved 36-SP core into task-sized backlog items without expanding scope | Product Lead + Product Analyst | 2 | Ordered backlog with owners, acceptance criteria, and rough points |
| Publish scaffold and verify repository/CI setup | DevOps SRE + Product Lead | 3 | Repo contains scaffold; CI result recorded. Blocked until GitHub app receives write permission |
| Prepare core-flow test matrix and evidence checklist | QA Engineer | 2 | Test cases linked to approved features; no “passed” claim without run evidence |
| Review logging and history user flows | UI/UX Designer + iOS Engineer | 2 | Reviewed flow notes/wireframes; accessibility and empty states identified |
| Confirm internal-only LLM risk controls and hard-limit plan | Backend Engineer + Principal Architect | 2 | Written plan for non-committed build config, internal-only distribution, privacy boundary, and provider-side hard limit; no credentials or spend |

**Planning estimate: 14 SP.** Revisit task points and capacity at Sprint 0 planning. These are estimates, not delivery commitments.

## Sprint 0 exit gates

- User-approved core scope is recorded in `MVP_FEATURES.md` (re-baselined 2026-12-29).
- Principal Architect has ratified the coding guidelines and ADR 0001; Product Lead acknowledgment is recorded.
- Repository scaffold, PR gate, task template, and CI are available and verified.
- Week 1 tasks have owners, acceptance criteria, and task docs.
- QA has a test matrix and evidence plan; about 20% capacity is reserved for quality each week.
- Internal-only LLM risk is documented. No credentials or spend until separately approved; no LLM use before provider-side hard-limit verification.

No feature coding starts until these gates are met. No spend, credential setup, push, or build upload is authorized by this plan.

## Week 1 delivery plan (after Sprint 0 gates)

| Focus | Owner(s) | Planned scope |
|---|---|---|
| Lock SwiftData schema on days 1–2; exercise library, workout logger, and persistence | iOS Engineer (lead), Principal Architect (review), Mobile Engineer (support) | Approved features 1–3; 16 SP rough |
| HealthKit workout permission and write path | iOS Engineer, QA Engineer | Approved feature 4; 3 SP rough; body-weight write excluded |
| CI and release-access spike | DevOps SRE | Approved feature 12; 3 SP rough. Dry-run CI and verify test failures cannot pass; check signing and Apple Developer/App Store Connect access in Week 1, not Week 4 |
| Core logging flow and empty/error states | UI/UX Designer, Product Analyst | Reviewed flow and acceptance criteria |
| Test execution and evidence | QA Engineer | Unit/flow tests for Week 1 work, with actual output in task docs; protect weekly QA reserve |
| Documentation and backlog tracking | Product Lead | Keep task docs and dashboard index aligned |

The Web Engineer may support test/documentation work if capacity is available; no web-app scope is added. Backend Engineer's work is limited to planning the internal-only LLM controls; no key, API use, or spend before separate approval.

## Documentation dashboard structure

Create the OpenBot dashboard page once the repository scaffold is published and Sprint 0 is officially active. The page is an index, not a second source of truth.

1. **Sprint summary**: sprint name/dates, goal, status, completed/planned points, blockers, approvals.
2. **Task index**: task ID, title, owner, story points, status (`todo` / `in progress` / `review` / `done`), task-doc link, PR/CI link, evidence link, reviewer approvals.
3. **Review and risk gates**: open PA/QA findings, LLM access decision and hard-limit evidence, GitHub permission status, Apple Developer access, user approvals needed.
4. **Sprint history**: short outcome, completed tasks, carry-over, and evidence-backed retrospective notes.

Refresh the page from `docs/tasks/` and repository links; do not mark a task done unless its task doc contains verifiable test/evidence.

## Current blockers and controls

- GitHub write permission for OpenBotGit is not confirmed, so do not push the scaffold yet.
- The CI workflow has a gate-integrity bug: test failures can fall through to a successful build. Do not treat CI green as test evidence until DevOps fixes and verifies this.
- The user has no Apple Developer membership yet; internal TestFlight upload depends on enrollment and the user uploading the build. No subscription spend is authorized by this plan.
- Provider hard-limit setup and any credential/spend require separate user approval.
- Sprint rituals remain paused until Sprint 0 officially starts.
