# Android Phase Notes — Reusing iOS MVP Architecture in Expo / Flutter

**Status**: Draft warm-up note (non-binding input for a future Android-phase ADR; no Android/Expo/Flutter code approved or started)  
**Author**: Mobile Engineer  
**Date**: 2026-12-29  
**Sources read**: `docs/adr/0001-mvp-local-first-swiftui.md`, `docs/CODING_GUIDELINES.md` (ratified), `docs/MVP_FEATURES.md`, `docs/tasks/_TEMPLATE.md`, `README.md`

## 1. Goal and honest boundary

ADR 0001 decides native SwiftUI for the MVP and a **second codebase** (Expo/React Native or Flutter) for Android in the expansion phase. This note maps which parts of the iOS feature modules and repository layer can be reused on Android, and which cannot.

**Reality check**: Swift and SwiftUI source code cannot be imported into Expo (TypeScript) or Flutter (Dart). "Reuse" across these stacks means reusing **contracts, data shapes, business rules, prompts, and test fixtures**, not source files. Any attempt to share Swift code directly (via FFI/JNI bridging) would add build complexity and violate the MVP's zero-dependency, 4-week spirit — rejected for now.

## 2. What transfers vs. what does not

| Layer | Reusable on Android (Expo or Flutter)? | What is reused | What must be rewritten natively |
|---|---|---|---|
| Domain models & value types | **Yes (as spec + JSON schema)** | Field names, types, units (kg, seconds, reps), UUID string IDs, UTC timestamps, Codable JSON shape | Swift `struct`/`enum` syntax becomes TS interfaces/types or Dart classes |
| Repository layer | **Yes (as interface contract + migration rules)** | Method signatures, async semantics, error cases, versioned additive-only schema rules, local-first source-of-truth rule | SwiftData store becomes SQLite on Android; Swift protocol becomes TS `interface` or Dart `abstract class` |
| Feature modules (boundaries & state machines) | **Yes (as module map & state tables)** | Feature boundaries (no cross-feature reach-ins), logger state machine, empty/error state rules | SwiftUI views and `@Observable` stores become React Native hooks/components (Expo) or widgets/Riverpod-Bloc-style state (Flutter — choice deferred to ADR) |
| Pure business logic | **Yes (as rules + golden JSON test fixtures)** | Personal-record comparison rules, weekly volume formula, top-lifts ranking, rule-based trainer decision tables | Logic re-implemented in TS or Dart and verified against the same test fixtures |
| AI Trainer prompts & safety rules | **Yes (almost verbatim)** | Prompt templates, permitted context whitelist, budget-cap state machine ($10/month ceiling), cache-key rules, fallback trigger conditions | HTTP client & secure credential storage (or better: phase-2 backend proxy so no LLM key ships in any app) |
| HealthKit integration | **Interface semantics only** | Capability contract: request permission, write completed workout, write body weight, degrade gracefully on denial/unavailability | HealthKit does not exist on Android; Android uses **Health Connect** (verify official Android docs at implementation time — do not guess APIs) |
| UI, SwiftData `@Model`, concurrency | **No** | Visual design tokens/flows from UI/UX Designer (as design specs, not code) | All SwiftUI views, SwiftData models/predicates, `@MainActor`/actor isolation (Dart is single-isolate async; RN/Expo uses JS event loop + async state) |

## 3. Feature-by-feature reuse map (mapped to MVP_FEATURES.md)

| MVP feature | iOS module (per guidelines §2) | Reusable contract for Expo / Flutter later | Platform-specific part on Android |
|---|---|---|---|
| 1. Exercise library | `ExerciseLibrary` | Bundled JSON/seed dataset of exercises + muscle-group labels (offline, versioned). If stored as a shared JSON asset in the repo, Android loads the exact same file. | Local asset bundling / seed migration into local DB |
| 2. Workout logger | `WorkoutLogger` | State transition table (`idle → active → finishing → saved`, plus discard/empty/incomplete rules) + rest-timer duration math | UI screens, background timer behavior, local notifications |
| 3. Local persistence | Repository layer over SwiftData | `WorkoutRepository` interface + SQLite-compatible table schema + additive migration policy | SQLite binding (`expo-sqlite` candidate for Expo, `sqflite`/`drift` candidates for Flutter — all candidates only, each needs official-docs check and ADR) |
| 4. Health write | `HealthKitService` (protocol) | `HealthStoreService` port semantics: write workout + body weight, permission denied never blocks local saving | **Health Connect** on Android instead of HealthKit; permission flows differ |
| 5. Workout history | `History` | Repository query contract: sort order (newest first), pagination cursor shape, detail aggregate shape | UI list/detail screens |
| 6. Personal records | PR logic in domain/store | Exact comparison rules (e.g., max weight × reps vs. estimated 1RM — rule must be written down by iOS team) + **golden JSON fixtures** | Re-implemented pure function in TS/Dart running the same fixtures |
| 7. Progress statistics | Stats logic in domain/store | Weekly volume formula (sets × reps × weight), week-start & timezone convention (e.g., Monday 00:00 user-local), top-lifts ranking rule + golden fixtures | Charts/UI widgets |
| 8. AI Trainer chat | `AITrainer` + `TrainerAIProvider` | Protocol method signature, prompt templates, context whitelist (privacy rule §5), budget ledger rules, cache TTL/key format | Network transport, secure storage (Android Keystore / Expo SecureStore), UI chat bubbles |
| 9. Rule-based fallback | `RuleBasedTrainer` | Decision tables / if-then rules over recent local history + fallback trigger conditions (HTTP failure, budget exhausted) + indicator label copy | Re-implemented pure functions in TS/Dart |
| 10. Next-workout suggestion | `AITrainer` | Input context shape (last N workouts, muscle-group recency) + fallback suggestion rules | UI card + scheduling |

## 4. Repository layer deep-dive: how to make it portable

### 4.1 Keep the repository boundary value-based (highest-leverage habit)

CODING_GUIDELINES §2 already mandates: views and `@Observable` stores never touch SwiftData directly; everything goes through a repository protocol.

To make that boundary portable to Expo/Flutter and phase-2 sync, the repository protocol should pass **plain value types** (`struct ...: Codable, Sendable`) across its boundary, not SwiftData `@Model` classes.

Example contract (language-neutral, mirroring Swift protocol style):

- `fetchExercises() async throws -> [Exercise]`
- `saveWorkout(_ workout: WorkoutSnapshot) async throws -> WorkoutSnapshot`
- `listWorkouts(limit: Int, before: Date?) async throws -> [WorkoutSnapshot]`
- `fetchWorkout(id: UUID) async throws -> WorkoutSnapshot?`
- `fetchExerciseHistory(exerciseID: UUID) async throws -> [ExerciseHistoryEntry]`

Why this matters:
1. **TS/Dart translation is 1:1**: an `async throws` Swift method becomes `Promise<T>` (TypeScript) or `Future<T>` (Dart). A `Codable` struct becomes a JSON object with identical keys.
2. **No SwiftData leakage**: if `@Model` objects cross the repository boundary, stores and tests couple to SwiftData's persistence lifecycle, and Android/phase-2 sync cannot reuse the JSON serialization of domain objects. Map `@Model` ↔ `struct` inside the repository implementation.
3. **Sync-ready**: phase-2 backend sync and Android both need serializable snapshots, not framework-bound persistence objects.

### 4.2 Schema and identity discipline that ports cleanly to SQLite

Android local persistence in both Expo and Flutter is almost certainly SQLite-based (confirm against official docs in the Android phase). To make local schemas and phase-2 cloud sync line up:

- **UUID string primary keys generated locally** (not auto-increment integers): integer PKs collide across devices/DBs during phase-2 sync; UUID strings merge cleanly.
- **UTC timestamps** (`createdAt`, `updatedAt`, `startedAt`, `finishedAt`) stored as ISO-8601 strings or epoch milliseconds — pick one canonical format and document it.
- **Explicit `schemaVersion`** mapped from SwiftData's versioned schema to SQLite's standard `PRAGMA user_version` on Android.
- **Additive-only changes during MVP** (already ratified in guidelines §2): on SQLite this maps to `ALTER TABLE ... ADD COLUMN` with nullable/defaulted columns only. Any rename/type change needs an ADR on iOS and a versioned migration script on Android.
- **Phase-2 sync slots behind the repository**: a sync coordinator decorates or wraps the local repository (local DB stays source of truth for reads/writes; backend sync happens behind it). Conflict-resolution policy (e.g., `updatedAt` last-write-wins vs. field merge) is a phase-2 ADR decision, not needed now — just avoid baking in assumptions that local IDs or auto-increment rows are global truth.

### 4.3 Error taxonomy

Guidelines forbid `try?` swallowing and force unwrapping. If repositories throw typed errors (e.g. `WorkoutRepositoryError.notFound`, `.validationFailed(reason)`, `.storageUnavailable`, `.healthPermissionDenied`), document the small error enum set in a shared doc. TS and Dart implementations can then mirror the exact same cases and user-facing fallback behavior.

## 5. Golden JSON test fixtures: the cheapest "shared code" across stacks

Swift cannot run inside TypeScript or Dart, but **JSON test fixtures can be read by all three**.

For pure business rules (PR detection, weekly volume, top lifts, rule-based trainer, workout logger state transitions):

1. Write rules as pure, deterministic functions on value types.
2. Write table-driven unit tests in Swift (XCTest / Swift Testing per iOS Engineer choice) with explicit input JSON → expected output JSON cases, including edge cases (empty history, tied PRs, week-boundary timestamps, partial workouts, budget cap = $0 remaining).
3. Store those cases as JSON fixtures in the repo (e.g. `Tests/Fixtures/` or `docs/shared-specs/fixtures/` — PA to pick one canonical location).
4. In the Android phase, the Expo (Jest/Vitest) or Flutter (`flutter_test`) suite loads the **same JSON files** and asserts its TS/Dart functions produce the same expected outputs.

Result: when a rule changes on iOS and its fixture updates, CI on Android immediately flags drift. That is real architecture sharing without premature cross-platform abstraction.

## 6. Expo vs. Flutter — input for the future Android ADR (no decision made here)

Our anti-job rule stands: **no Expo/Flutter app is started before the user approves the Android phase**. When that ADR is written, these are the trade-offs worth weighing:

| Factor | Expo / React Native (TypeScript) | Flutter (Dart) |
|---|---|---|
| Language overlap with team's other code | **High** — Web Engineer builds Next.js (React/TypeScript). Validation schemas, API types, DTO mappers, and pure domain logic (PR rules, volume stats, fallback rules) can be shared as TS packages between Android and Web. | Lower — Dart logic is separate from Next.js TypeScript; web reuse requires rewriting logic in TS or exposing shared rules via a backend API. |
| Local DB & SQLite ecosystem | Official `expo-sqlite` exists within the Expo ecosystem; verify current APIs in official docs at decision time. | Mature SQLite wrappers (`sqflite`, `drift`); verify official docs at decision time. |
| Health integration | Health Connect via a native module / Expo config plugin — must verify maturity and official support in Android phase. | Health Connect via Flutter plugins — must verify maturity and official support in Android phase. |
| UI consistency & native feel on iOS+Android | Close to native iOS conventions; shares React mental model with Next.js. | Highly consistent custom-rendered UI across platforms, strong animation control; Material-style defaults need tuning to match iOS design system. |
| Team skill ramp | TypeScript + React (same stack as future Web app). | Dart + Flutter widget tree (new language for the team). |

**Mobile Engineer bias note (transparent reasoning)**: given that this team explicitly plans a Next.js web app (per team roster and prompt master) and already has an LLM-provider abstraction, **Expo (TypeScript) has a structural advantage in sharing pure domain logic and API types with both Web and phase-2 backend**. Flutter remains a strong option if UI rendering consistency outweighs cross-team code reuse. Final choice belongs to an ADR signed by Principal Architect and approved by user at Android phase start.

## 7. Five cheap habits to adopt in iOS MVP now (zero new dependencies, no scope creep)

These do not expand MVP features; they protect future reuse while Sprint 0/1 code is written:

1. **Plain `Codable & Sendable` structs cross repository protocols**; keep SwiftData `@Model` types strictly inside the repository/persistence layer.
   - Reason: enables golden fixtures, phase-2 sync DTOs, and 1:1 TS/Dart interface translation.
2. **Local UUID string IDs + one documented UTC timestamp format** on workout/exercise domain entities.
   - Reason: avoids painful ID migration when phase-2 sync and Android arrive.
3. **Pure functions + JSON golden fixtures for PR rules, volume stats, logger transitions, and rule-based trainer.**
   - Reason: rules get written down once (also required by MVP_FEATURES #6: "comparison rules are documented and tested") and become executable specs for Android.
4. **Canonical exercise seed JSON + versioned AI prompt/context-whitelist file** instead of scattering strings inside SwiftUI views.
   - Reason: exercise seed data, prompts, and the LLM privacy payload whitelist (required by CODING_GUIDELINES §5) are directly reusable by Android and auditable by PA.
5. **Prefer a phase-2 backend LLM proxy (or short-lived user-approved token flow) over embedding long-lived LLM keys in any mobile app.**
   - Reason: `MVP_FEATURES.md` forbids embedding provider secrets in the app; if both iOS and later Android call a thin backend endpoint for LLM access, budget enforcement ($10/month cap) is enforced server-side in one place rather than trusted to each client. Flagged early because backend LLM proxy belongs to phase 2 — PA, Backend Engineer, and user should explicitly decide how MVP's LLM calls stay secret-free before Week 3 (already noted as an open gate in `MVP_FEATURES.md` line 13 and line 53).

## Warm-up task record (template fields)

### Apa (What)
- Task: Warm-up assigned via Dr. Eggbot (2026-12-29) while waiting for Product Lead task assignment in channel `tim-product-it`. No kanban issue number exists yet (GitHub repo `fauziardha1/workout-ai-trainer-ios` is still empty and push access is gated).
- Deliverable: This document (`docs/android-phase-notes.md`). To be moved into a PR with a linked numbered `docs/tasks/<number>-...md` once Lead assigns a task number and repo push access is confirmed open.

### Kenapa (Why)
- Problem being solved: Android (Expo/Flutter) is planned as a second codebase in the expansion phase. Without intentional boundaries in the iOS MVP, domain rules and schema assumptions get trapped inside SwiftData `@Model` and SwiftUI stores, forcing Android to be designed from scratch.
- Key decisions + reasons:
  - Reuse contracts, rules, prompts, and JSON fixtures — not Swift code or cross-language FFI bridges (FFI adds build risk against a 4-week MVP).
  - Keep Expo vs. Flutter undecided here; both belong to a future ADR with official-docs verification.

### Before / After
- **Before**: `repo-scaffold/docs/` had ADR 0001, ratified coding guidelines, and MVP feature list, but no mapping of what is portable to Android. `docs/android-phase-notes.md` did not exist.
- **After**: `docs/android-phase-notes.md` maps every MVP feature (#1–#10) to reusable contracts vs. platform-specific code, specifies repository/schema conventions that port to SQLite and phase-2 sync, proposes golden JSON fixtures as cross-stack test sharing, and lists 5 zero-dependency habits for the iOS MVP.

### Hasil Test (Test Results)
- Tests run: None — documentation-only warm-up note. No Swift, TypeScript, or Dart code was written or executed, and no Android/Expo/Flutter project was created (respecting anti-job and kickoff gates).
- Results: N/A (doc-only). Reviewer check requested: Principal Architect verifies consistency with ADR 0001 and ratified CODING_GUIDELINES §2.
- Edge cases checked conceptually: HealthKit unavailability on Android (maps to Health Connect behind same port), offline-only behavior without Health permission, budget-cap exhaustion falling back to rule-based mode, empty workout history for PR/volume fixtures, cross-device integer PK collision avoided by UUID strings.

### Bukti (Evidence)
- [x] Source documents read and cited: `docs/adr/0001-mvp-local-first-swiftui.md`, `docs/CODING_GUIDELINES.md` (including Sprint 0 ratification amendments), `docs/MVP_FEATURES.md`, `docs/tasks/_TEMPLATE.md`, `README.md`.
- [x] New file exists at `repo-scaffold/docs/android-phase-notes.md`.
- [ ] Screenshots: N/A (non-UI doc).
- [ ] Test output / CI link: N/A (no code; CI gate-integrity caveat already recorded by PA in guidelines review record).

### Status & Tanggal
- Author: Mobile Engineer (`agent-f1b3a8e4-2f22-4d9f-ae9a-a8e182d4bd4f`)
- Reviewers (approvals): Needs **1 approval from Principal Architect or Product Lead** before merge (docs change per CODING_GUIDELINES §4). Note: §7 item 5 (LLM proxy idea) is an architectural suggestion — if adopted later it requires PA sign-off / ADR, not this doc alone.
- Date started / completed: 2026-12-29 / 2026-12-29 (draft complete; review & PR pending repo access)
- Status: in-progress (local draft awaiting team review and GitHub push gate)
