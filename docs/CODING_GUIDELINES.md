# Coding Guidelines & Rules — RATIFIED

> **Owner: Principal Architect.** Ratified in Sprint 0 (see the review record at the bottom). Maintained as a living document; every change to it needs an ADR or a logged review note. Every code review uses this as the baseline.

## 1. Language & style (Swift / SwiftUI)

- Swift 6 mode, SwiftUI-first. UIKit only when SwiftUI genuinely cannot do it (justify in the task doc).
- Follow API Design Guidelines: clear, concise naming; no abbreviations that are not industry standard.
- No force unwrapping (`!`), no `try?` swallowing errors silently. Handle or propagate every error. No `try!`, no `as!`.
- Smallest sensible access level; mark `private` by default.
- Files under ~400 lines; types do one thing. If a file grows past that, split it (laziness protocol: subtract before you add).
- **Concurrency (added in ratification)**: Swift 6 strict concurrency is on — `@MainActor` for stores and UI-facing logic; UI state updates only on the main actor; types crossing boundaries must be `Sendable`. Do not silence the compiler with `nonisolated(unsafe)` or `@preconcurrency` without a justification note in the task doc. Reason: data-race safety is a Swift 6 compile-time guarantee; opting out silently turns it into a runtime crash lottery.

## 2. Architecture

- **Feature-module structure**: one folder per feature (`WorkoutLogger`, `History`, `AITrainer`, …), each with its own views, models, and store. No cross-feature reach-ins; go through a defined interface.
- **State**: `@Observable` stores per feature; views stay dumb; business logic testable without UI.
- **Data**: SwiftData as the local source of truth. Repository layer protocol in front of it so a sync backend (phase 2) can slot in without rewriting features (see ADR 0001).
  - Views and feature stores never call SwiftData directly; everything goes through the repository. Reason: one choke point to migrate, test, and later sync.
  - **Schema discipline (added in ratification)**: the SwiftData schema is versioned from day one; during the MVP, schema changes are additive-only (add fields/optional, never rename or repurpose). Any breaking change needs an ADR. Reason: ADR 0001 promises a cloud-sync migration path; that promise dies with the first careless schema edit.
- **HealthKit & LLM behind protocol layers** (`HealthKitService`, `TrainerAIProvider`) with mock implementations for tests and the rule-based fallback.
- No singletons or global mutable state; dependencies are passed in (constructor injection). Reason: singletons are untestable and hide coupling.
- Any change to these rules or to the architecture requires an ADR, signed by the Principal Architect.

## 3. Testing rules

- New feature code ships with unit tests for the logic; bug fixes ship with a failing test first that the fix turns green.
- UI smoke tests for the core flow (log a workout, see history) run before every release build.
- "Works on my machine" is not a result: paste real test output (or CI run link) into the task doc.

## 4. Git & PR rules

- Branches: `feat/<task>-<slug>`, `fix/<task>-<slug>`, `chore/<slug>`. Commit messages: imperative, one line, English.
- Every change goes through a PR, no direct pushes to `main` (CI + branch protection).
- **Approval gate**: big changes (features, architecture, shared modules) need **3 approvals including the Principal Architect**; small changes (typo, copy, config, docs, dependency bump) need **1 (PA or Lead)**.
- Every PR links its task doc (`docs/tasks/...`) with evidence; the PR template enforces the checklist.
- PRs stay small: if it cannot be reviewed in one sitting, split the task.

## 5. Hard rules (never)

- No secrets, API keys, or tokens in code, config, or chat. Keys go in the secure store; never logged.
- No invented facts, numbers, or "tested" claims without pasted output in the task doc.
- No force-mushing scope: surprises go to the Lead, not silently into a PR.
- No skipping the review gate, including for the Principal Architect's own PRs (then Lead + 2 engineers review, Lead signs the architecture lens).
- **Privacy rule (added in ratification)**: any data leaving the device (LLM calls) must list in the task doc exactly what is sent, to which provider, and why it is the minimum needed. No names or personal identifiers in payloads. The app must stay fully usable if the user disables AI features. Reason: "local-first, no account" is our promise; an unlisted LLM payload quietly breaks it.
- **Dependency rule (added in ratification)**: Swift Package Manager only; every third-party dependency needs one-line justification and Principal Architect approval in the PR. Start at zero dependencies for the MVP. Reason: every dependency is a review surface and a build-risk we do not control in a 4-week sprint.

## 6. Definition of Done

Feature is done when: code merged via the gate, tests green with evidence in the task doc, before/after documented, and the task doc status is `done` with reviewer names.

## Review record

### Sprint 0 ratification — Principal Architect, 2026-12-29

**Verdict: RATIFIED with amendments.** Draft basis was sound; changes below are marked with their reason.

| # | Change | Reason | Risk / edge case covered |
|---|--------|--------|--------------------------|
| 1 | §1: added Swift 6 concurrency rules; banned `try!`/`as!` explicitly | Swift 6 mode makes concurrency a compile-time contract; silent opt-outs create runtime races | Data races, main-actor violations |
| 2 | §2: SwiftData only via repository; versioned, additive-only schema in MVP | ADR 0001 promises a phase-2 sync path; it dies with an undisciplined schema edit | Broken migrations, unrecoverable user data |
| 3 | §2: no singletons/global mutable state | Testability and hidden coupling | Untestable features, review friction |
| 4 | §5: privacy rule for off-device payloads (LLM) | "Local-first, no account" is the product promise; unlisted payloads break it silently | PII leak via Trainer chat/suggestions |
| 5 | §5: dependency policy (SPM only, PA approval, zero at start) | Review surface and build risk in a 4-week sprint | Supply-chain and build breakage |

**Evidence of review**: read all scaffold docs (guidelines, ADR 0001, MVP_FEATURES, README, task template, PR template, CI workflow) in `repo-scaffold/` on 2026-12-29 before amending. No code existed to review at this point; this ratification covers the documents only.

**Open risk carried forward**: the CI workflow has a gate-integrity bug — `xcodebuild test || xcodebuild build` masks test failures (a red test suite still exits green via the build fallback), and `xcode-select ... || true` swallows toolchain errors. Until DevOps SRE fixes it, "CI green" in the PR gate is not trustworthy evidence; reviewers must still demand pasted test output. Also, no CI run has been executed yet — the first real run is the real test.
