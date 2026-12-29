# iOS CI notes (DevOps SRE)

Notes for `.github/workflows/ios-ci.yml` (job `Build & Test (iOS Simulator)`). Synced with `main` on 2026-12-29 (HEAD `d67f7999`).

## Runner, toolchain, and inputs

- **Runner and timeout**: `macos-15`, `timeout-minutes: 30`. Concurrency group `ios-ci-${{ github.ref }}` with `cancel-in-progress: true` (a newer run on the same ref cancels older runs).
- **Xcode 16 required**: selects the first present of `/Applications/Xcode_16.2.app`, `Xcode_16.1.app`, or `Xcode_16.app` via `sudo xcode-select -s`, then verifies `xcodebuild -version` starts with `Xcode 16.`. **No fallback to runner default Xcode**: missing Xcode 16, failed `xcode-select`, or a non-16 `xcodebuild -version` fails the step with `exit 1` and `::error::Toolchain error`.
- **Project detection**: picks the first `*.xcworkspace`, else the first `*.xcodeproj`, using bash `nullglob` arrays (no `eval`, so paths with spaces stay intact). Missing both fails CI (`exit 1`); it does not skip to a green job.
- **Scheme and destination**: `SCHEME=WorkoutAITrainer` (assumed default; must be confirmed against the real project once it exists) and `DESTINATION=platform=iOS Simulator,name=iPhone 16,OS=latest`.
- **Signing**: `CODE_SIGNING_ALLOWED=NO` and `CODE_SIGNING_REQUIRED=NO` for CI builds (no signing certificates in CI).

## Fail-closed behavior (no build-only fallback)

1. **Preflight (`Preflight project and scheme`)**:
   - No `.xcworkspace` or `.xcodeproj` in the repository root: exits 1 with `::error::CI NOT READY (tests NOT VALIDATED)`. Missing project files never produce a green CI result.
   - Runs `xcodebuild ... -list -json`; a non-zero exit (for example toolchain, SDK, or Xcode license errors) is propagated with its original non-zero exit code and stderr printed. Errors are not swallowed.
   - Checks that `SCHEME` is in the container's scheme list; a missing scheme or unreadable metadata exits 1 with `CI NOT READY (tests NOT VALIDATED)`.
2. **Test execution (`Build and test`)**:
   - Removes any stale `TestResults.xcresult` first, then runs `xcodebuild ... test` only. **There is no build-only fallback**: a failing test run cannot be covered up by a successful build.
   - Uses `set -euo pipefail` (piped to `xcbeautify` only when installed); a non-zero exit from `xcodebuild` or the log formatter fails the step with a non-zero status.
3. **Result verification (runs only if `xcodebuild` exits 0)**:
   - Requires `TestResults.xcresult` to exist (a stale bundle was already removed, so a missing bundle fails).
   - Reads `xcrun xcresulttool get test-results summary` and requires `totalTestCount > 0`, `passedTests > 0`, `failedTests == 0`, and `result == "Passed"`.
   - Zero tests executed, all tests skipped, non-passing summary, missing bundle, or unreadable summary all fail CI as `TESTS NOT VALIDATED`. CI can only go green after real tests execute and pass.
4. **Artifacts**: `actions/upload-artifact@v4` uploads `TestResults.xcresult` with `if: always() && hashFiles('TestResults.xcresult/**') != ''` and 14-day retention. When tests never ran and produced no bundle (for example, preflight failure), this step is skipped.

## Repository and real CI status (verified 2026-12-29)

- **Repository is published and not empty**: `https://github.com/fauziardha1/workout-ai-trainer-ios` (public, default branch `main`) contains the scaffold committed up to `d67f7999`. The earlier note that the repo is empty and push is blocked is outdated for the published scaffold. All further changes must go through PRs (never direct pushes to `main`).
- **No app project or test target yet**: on `main`, the repository root contains only `.github/`, `README.md`, and `docs/`. There is **no `.xcodeproj`, no `.xcworkspace`, no test target, and no app source code** yet.
- **No valid app build or passing test run exists yet**: zero app tests have been run in CI. Do not cite the runs below as passing build or test evidence.
- **Real CI runs on `main` so far**:
  - Run #1 ([run 52472539065](https://github.com/fauziardha1/workout-ai-trainer-ios/actions/runs/52472539065), commit `642bed35`): `push` event, conclusion `cancelled`.
  - Run #2 ([run 52472540125](https://github.com/fauziardha1/workout-ai-trainer-ios/actions/runs/52472540125), job [Build & Test (iOS Simulator)](https://github.com/fauziardha1/workout-ai-trainer-ios/actions/runs/52472540125/job/162327425516), commit `d67f7999`): `push` event, conclusion `failure`. Steps per GitHub Jobs API: `Select Xcode 16` = `success`, `Preflight project and scheme` = `failure`, `Build and test` = `skipped`, `Upload test results` = `skipped`. Because `main` has no Xcode project/workspace, preflight exits 1 by design.
- **Branch protection is not enabled yet**: GitHub API reported branch `main` with `protected: false` on 2026-12-29. Do not assume GitHub blocks direct pushes to `main` until branch protection and required checks are configured and verified. The repository also has `0` GitHub issues (checked 2026-12-29), so tasks currently reference `docs/SPRINT_0_PLAN.md`.
- **Local validation of the fail-closed workflow script (shell/mocks, not app tests)**: the workflow script passed `actionlint` v1.7.12, `bash -n` (`/bin/bash` 3.2), and 14 mocked `xcodebuild`/`xcresulttool` scenarios (red test exit 65 never ran `build`; missing project/scheme and 0-test runs exited 1; toolchain exits 69 and 74 propagated). This proves gate logic locally; it is not app test evidence.

## Before first valid green run

1. Add the Xcode project (`*.xcodeproj` or `*.xcworkspace`) at the repository root and a real test target (unit tests plus at least one UI/smoke test per `docs/CODING_GUIDELINES.md` section 3), owned by iOS/QA.
2. Confirm the real scheme name with `xcodebuild -list` and update `SCHEME` if it is not `WorkoutAITrainer`.
3. Confirm simulator `iPhone 16, OS=latest` is available for the selected Xcode 16 on the runner; adjust `DESTINATION` if needed.
4. Run CI on a PR and paste the real CI run link and test summary (`totalTestCount > 0`, `result = Passed`) into the task doc. A failed preflight or an empty test run never counts as green.

## Still not configured (explicit non-goals of this workflow)

- **Branch protection and required status checks on `main`**: not enabled yet; must be configured and verified separately (infra change requiring coordination).
- **TestFlight**: no upload is configured. Internal TestFlight requires Apple Developer enrollment (`docs/SPRINT_0_PLAN.md` notes the user does not have Apple Developer membership yet), signing certificates/profiles, and explicit user approval for every upload; the user uploads builds.
- **Secrets**: none are stored in this workflow. Any future secret must live in GitHub Actions secrets / secure store, never in the repository, chat, or logs.
