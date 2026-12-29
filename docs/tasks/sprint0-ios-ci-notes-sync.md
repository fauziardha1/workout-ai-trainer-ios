# Task: Sync iOS CI notes with fail-closed workflow and repo status

## Apa (What)
- Task: Sprint 0 work item "Publish scaffold and verify repository/CI setup" in `docs/SPRINT_0_PLAN.md` (no GitHub issue exists yet; verified `total_count: 0` via GitHub issue search on 2026-12-29). Requested by Product Lead on 2026-12-29.
- Deliverable: Docs-only PR from branch `chore/ci-notes-sync` into `main` (PR link recorded below once opened: https://github.com/fauziardha1/workout-ai-trainer-ios/pull/1).

## Kenapa (Why)
- Problem being solved: `.github/workflows/ios-ci-notes.md` on `main` still described the old scaffold behavior: fallback to `build` after `test` fails, fallback to runner default Xcode, an empty repository with push blocked, and an un-done TODO to remove the build fallback. That contradicts the fail-closed `ios-ci.yml` on `main` and misleads reviewers and gates.
- Key decisions + reasons (architecture decisions also go to an ADR):
  - Docs-only scope: update `.github/workflows/ios-ci-notes.md` and add this task doc required by `.github/PULL_REQUEST_TEMPLATE.md`. No workflow or infra behavior changes.
  - Record verified GitHub facts instead of assumptions: real CI runs (`52472539065` cancelled, `52472540125` failure at preflight), root tree on `main` has no Xcode project, `main` reports `protected: false`, and no GitHub issues exist.
  - State explicitly that no valid app build or test pass exists yet; zero app tests have run.
  - Out of scope (left for owners in separate PRs/changes): stale pre-push/fallback notes in `CODING_GUIDELINES.md` review record and `SPRINT_0_PLAN.md` blockers, branch protection setup, and GitHub issue creation.

## Before / After
- **Before**: `ios-ci-notes.md` said `test` failures fall back to `build`, Xcode falls back to runner default, the repo is empty and push is blocked until permissions are approved, and listed "Remove the build-only fallback" as a TODO.
- **After**: `ios-ci-notes.md` documents the fail-closed gates (strict Xcode 16 check, `xcodebuild -list -json` preflight, `xcodebuild test` only with no build fallback, non-empty `.xcresult` check via `xcresulttool`), links the two real `main` CI runs, and states explicitly that the app project/test target do not exist and no valid app test pass has occurred. Non-UI change (Markdown notes and task doc only; no screenshots applicable).

## Hasil Test (Test Results)
- Tests run: **No app tests run** (no `.xcodeproj`, `.xcworkspace`, or test target exists in the repository; none are claimed). Local docs/workflow consistency check script plus GitHub API verification run on 2026-12-29 (macOS).
- Results: Local consistency check = PASS (details in Bukti below). Real GitHub CI for this PR is **expected to be red (`failure`) at `Preflight project and scheme`** with `Build and test` skipped, because `main` has no Xcode project. That expected failure confirms fail-closed behavior and is **not** a test pass.
- Edge cases checked:
  - Missing `.xcodeproj` / `.xcworkspace` -> preflight fails (`CI NOT READY (tests NOT VALIDATED)`), never green via build-only.
  - Missing scheme / `xcodebuild -list` error -> non-zero exit propagated.
  - `xcodebuild` exit 0 with 0 tests or all skipped -> fails `TESTS NOT VALIDATED` via `xcresulttool` summary check.
  - Paths with spaces in container names -> `nullglob` array args without `eval`.
  - Docs-only diff verified via GitHub PR files API (only `.github/workflows/ios-ci-notes.md` and `docs/tasks/sprint0-ios-ci-notes-sync.md`).

## Bukti (Evidence)
- [ ] Screenshots (before/after for UI): N/A, docs-only change.
- [x] Logs / test output: local verification script output pasted in the PR body (`CONSISTENCY CHECK PASSED`); PR diff cross-checked against `ios-ci.yml` at `d67f7999` and GitHub REST API responses (Actions runs/jobs, root contents, branch protection flag, issue count).
- [x] Error messages (if any, and how resolved): previous note text was stale rather than a runtime error; real CI Run #2 fails at `Preflight project and scheme` by design because `main` has no app project (expected until iOS adds the project and test target).
- [x] Links: PR, CI run, build:
  - PR: https://github.com/fauziardha1/workout-ai-trainer-ios/pull/1
  - Latest PR CI checks (always tracks final HEAD): https://github.com/fauziardha1/workout-ai-trainer-ios/pull/1/checks (expected red at preflight until app project lands).
  - Existing `main` CI run #2 (proof of fail-closed preflight): https://github.com/fauziardha1/workout-ai-trainer-ios/actions/runs/52472540125 (not a test pass).
  - App build link: none (no app project yet).

## Status & Tanggal
- Author: DevOps SRE (OpenBot agent)
- Reviewers (approvals): Pending 1 approval from Principal Architect or Product Lead (small docs change per `CODING_GUIDELINES.md` section 4). Self-approval not claimed.
- Date started / completed: 2026-12-29 / 2026-12-29 (PR prepared; completion pending reviewer approval)
- Status: review
