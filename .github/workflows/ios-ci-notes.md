# iOS CI scaffold notes (DevOps SRE)

- Workflow: `.github/workflows/ios-ci.yml`
- Runner: `macos-15` (GitHub-hosted macOS with current Xcode 16.x images; more predictable than `macos-latest`).
- Xcode: selects Xcode 16.2/16.1/16 if present, else falls back to runner default; logs `xcodebuild -version`.
- Project detection: auto-picks `*.xcworkspace` or `*.xcodeproj` so CI doesn't hard-fail on container type.
- Scheme/destination: `SCHEME=WorkoutAITrainer`, simulator `iPhone 16, OS=latest`. **Must be updated to the real scheme once the Xcode project exists.**
- Signing: `CODE_SIGNING_ALLOWED=NO` for PR CI (no signing certs in CI).
- Behavior: tries `test`; if tests fail or no test target exists, falls back to `build` so the scaffold doesn't block the very first PR. **After the first test target lands, tighten this to fail on test failure (remove the build-only fallback).**
- Artifacts: uploads `TestResults.xcresult` when present (14-day retention).

## Before first real green run
1. Confirm actual scheme name (`xcodebuild -list`) and update `SCHEME`.
2. Confirm simulator name/OS exists on the runner; adjust `DESTINATION` if needed.
3. Remove the build-only fallback once tests exist (so red tests fail CI).
4. Add a real test target (unit + at least one UI/smoke test) owned by iOS/QA.

## Not done / blocked (no guessing)
- No real CI run link: repo `github.com/fauziardha1/workout-ai-trainer-ios` is empty and GitHub push is blocked until user approves OpenBotGit permissions (Administration write + Contents write). Do not push until approved.
- No TestFlight upload configured (requires Apple Developer account, signing certs/profiles, and explicit user approval per run).
