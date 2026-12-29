# Web Phase Notes — Next.js Dashboard Requirements from Local Data Model & ADR 0001

**Status**: Draft warm-up note (non-binding input for a future Web-phase ADR; no web app/dashboard code approved or started)  
**Author**: Web Engineer  
**Date**: 2026-12-29  
**Sources read**: `docs/adr/0001-mvp-local-first-swiftui.md` (PA-ratified, Lead acknowledgment noted in ADR header), `docs/CODING_GUIDELINES.md` (ratified), `docs/MVP_FEATURES.md` (user-approved scope 2026-12-29), `docs/SPRINT_0_PLAN.md` (proposed, Sprint 0 tentative 2027-01-04), `docs/AI_TRAINER_PROVIDER_DESIGN.md` (Backend Engineer draft, unratified), `docs/android-phase-notes.md` (Mobile Engineer warm-up draft), `docs/tasks/_TEMPLATE.md`, `README.md`

## 1. Goal and honest boundary

This note maps what a future Next.js admin/dashboard app needs from the MVP's local data model, repository boundary, AI Trainer layer, and ADR 0001 so Web can start fast **after the user explicitly approves the Web phase**.

**Anti-job guardrail**: the Web phase is **not approved**. `MVP_FEATURES.md` explicitly lists web, login, and cloud sync as out of scope for MVP. Nothing here authorizes building a Next.js app, a backend, auth, cloud sync, telemetry, or any data upload. Exact Next.js library APIs (App Router, caching, Server Actions/Route Handlers) must be checked against official Next.js docs at implementation time, not guessed now.

**Reality check — what "admin dashboard" can mean under ADR 0001:**

ADR 0001 is local-first SwiftData + HealthKit with **no login and no backend in MVP**, and `MVP_FEATURES.md` has **no analytics/telemetry leaving the device** (the only allowed off-device payload is the minimum LLM request). Therefore:

1. There is **no server database, no multi-user data, and no server-side billing truth** to query in MVP.
2. There are **no user accounts to administer** in MVP; an admin console with user management, cross-user analytics, or global support tooling requires phase-2 backend + auth + admin RBAC + a new user-approved scope and ADR.
3. "Dashboard" is ambiguous. Two very different products share that word; Lead + Analyst + user must pick one (or sequence them) before a Web-phase ADR is written.

| Track | Working name | Audience & data | Earliest possible prerequisite | Blockers to resolve first |
|---|---|---|---|---|
| **Track A** | Personal web dashboard (single user's own workout data) | The owner viewing their own workouts, history, PRs, stats, and AI mode/cost summary | Explicit user-initiated JSON export from iOS read locally in the browser, **or** phase-2 authenticated sync backend | Export/sync format ADR; HealthKit data policy check (§7); no automatic upload of device data |
| **Track B** | Product admin / ops dashboard | Team operators viewing cross-user aggregates, sync health, and LLM spend/cap | Phase-2 backend + auth + admin RBAC + server-side event/LLM metering | New user-approved scope, privacy/legal review, consent/telemetry policy, server-side metering (client estimates are not billing truth), ADR |

Default expectation to put to Lead/user at Web-phase kickoff: **Track A first** (it follows naturally from local-first and phase-2 sync), **Track B only as separately approved scope**. Neither is approved now.

## 2. How web data can reach Next.js (and how it must not)

```mermaid
flowchart LR
    subgraph Device["iOS device (local-first, ADR 0001)"]
        HK["HealthKit<br/>(optional mirror)"] --> SVC["HealthKitService protocol"]
        UI["SwiftUI features"] --> REPO["WorkoutRepository protocol<br/>(value snapshots, schemaVersion)"]
        DB[("SwiftData<br/>versioned, additive-only")] --> REPO
        AI["AITrainerStore"] --> PROV["TrainerAIProvider"]
        AI --> BUD["TrainerBudgetLedger"]
        BUD --> DB
    end

    REPO -->|"1. User-initiated JSON export<br/>(Track A, pre-backend)"| EXP["Export bundle + manifest"]
    REPO -->|"2. Phase-2 sync behind repository<br/>(requires sync ADR)"| SYNC["Phase-2 Sync API + Auth + DB"]
    AI -->|"Only allowlisted LLM payload<br/>(ADR 0001 Decision 4)"| LLM["Approved LLM provider<br/>or phase-2 authenticated proxy"]

    EXP --> BFF["Next.js server boundary<br/>(Route Handlers / Server Components)"]
    SYNC --> BFF
    BFF --> UIWEB["Next.js web UI"]
    PROXY["Server-side LLM/proxy metering<br/>(Track B only, if approved)"] --> BFF
```

**Hard rules carried from ADR 0001 and `CODING_GUIDELINES.md`:**

- **No direct SwiftData access from web code**: SwiftData stays on iOS behind `WorkoutRepository` (guidelines §2). Web consumes serialized value snapshots (export or API), never persistence objects.
- **Local device remains source of truth until sync ADR says otherwise**: phase 2 sync slots in *behind* the repository protocol (ADR 0001 Consequences; `android-phase-notes.md` §4.2). Web must not assume server-wins writes against an offline device.
- **LLM keys never reach the browser**: no provider secret in client JS, Next.js public env vars, or localStorage. If web ever calls LLM features, calls go through an authenticated server-side proxy holding credentials server-side (aligns with `AI_TRAINER_PROVIDER_DESIGN.md` §2 credential options and `android-phase-notes.md` §7 item 5). For MVP, LLM calls happen on device only; web does not need LLM call capability to display history/stats.
- **HealthKit is not a web export free-for-all**: HealthKit permission on device is separate from permission to copy HealthKit-derived data to a server or web browser. Before any HealthKit-derived field leaves the device for web/sync, PA + iOS Engineer + user must verify current Apple HealthKit/App Store privacy rules from official Apple documentation and decide inclusion in the export/sync schema (flagged as an open gate, not assumed allowed).
- **Graceful degradation applies to web views too**: workouts saved while HealthKit was denied/unavailable, and AI answers generated in `.fallback` or `.cache` mode, are first-class records. Web must render them completely and label AI mode honestly (`live` / `cache` / `fallback`, never presenting a rule-based or cached answer as a fresh LLM reply).

## 3. What the local data model must give web (contract requirements, not final Swift schema)

**Honest status of the schema**: as of 2026-12-29 there is **no SwiftData model code yet**. The schema lock is a Week 1 Day 1–2 item owned by iOS Engineer + PA. The entities below are **required shapes derived from approved `MVP_FEATURES.md` (#1–#10)** and team drafts. Fields marked *proposed* must be confirmed or adjusted by iOS Engineer + PA at schema lock; nothing here overrides them.

### 3.1 Core domain entities (derived from MVP features #1–#7)

| Entity | Required fields / shape for web consumption | Source feature | Open points for Week 1 schema lock |
|---|---|---|---|
| `Exercise` | `id` (UUID string, stable across installs), `name`, `muscleGroup` (or muscle-group labels per #1), `seedVersion` (or library version), optional display metadata needed by UI | #1 Exercise library (offline, reviewed starter set, no custom exercises in MVP) | Exact muscle-group taxonomy (single enum vs list); whether exercise names are localized (web must **filter/group by `exerciseID`**, never by display string) |
| `Workout` (session snapshot) | `id` (UUID string), `startedAt`, `finishedAt` (UTC, non-null for completed workouts in history), `status` or inclusion rule distinguishing completed vs discarded/empty, `schemaVersion`, *proposed* `timeZoneIdentifier` (IANA string recorded at workout time), *proposed* optional `healthKitWorkoutUUID` (external dedup link), *proposed* optional `deletedAt` (tombstone, see §4.3) | #2 Logger (incomplete/empty states handled), #3 Persistence, #5 History, #4 HealthKit | Whether partial/finished-with-incomplete-sets workouts appear in history and stats (MVP #2 requires handling incomplete/empty states, but exact counting rule is not yet specified); free-text notes: keep out of MVP or exclude from default export/LLM (see privacy note) |
| `WorkoutExercise` | `id` (UUID string, own identity — not just array index), `workoutID`, `exerciseID`, `orderIndex`, *proposed* rest duration config if persisted | #2 Logger (add exercises, rest timer) | Whether rest timer duration/config is persisted per workout/exercise or session-only (affects whether web can show rest analytics) |
| `SetEntry` (set record) | `id` (UUID string), `workoutExerciseID`, `setIndex` (display order only, not identity), `reps` (integer), `weight` value + explicit unit (recommend canonical storage in **kg**, display conversion kg/lb at UI edge), completion flag (e.g. `isCompleted`) so incomplete sets are not silently summed into volume/PRs | #2 Logger (sets/reps/weight, incomplete handled), #6 PR, #7 Stats | Weight unit canonicalization (store kg vs store entered unit + unit enum); whether bodyweight-only sets use `weight = 0`/null or explicit flag; decimal precision rules |
| Health linkage metadata | Local workout UUID, optional HealthKit sample/workout UUID, write status or source marker (local vs HealthKit-derived if ever imported) | #4 HealthKit write (permission denied/unavailable never blocks local tracking) | HealthKit workout UUID persistence is needed to prevent duplicate workouts after re-writes/re-imports. Note: `MVP_FEATURES.md` #4 still includes body-weight write; whether body weight is trimmed to fast-follow was raised in planning review — confirm with Lead/PA before modeling a body-weight field |

**Identity & format rules web depends on (align with `android-phase-notes.md` §4–§5 and §7):**

1. **UUID string primary keys on every entity**, generated locally. Never auto-increment integers or positional indices (deleting set #2 shifts indices and breaks cross-device sync).
2. **Plain `Codable & Sendable` value snapshots cross the repository boundary**, mapped inside the repository from SwiftData `@Model`. Web and Android both consume JSON/TS equivalents of those snapshots, not `@Model` objects.
3. **One canonical timestamp encoding**: recommend **ISO-8601 UTC strings** (e.g. `2026-12-29T07:12:09Z`) for JSON fixtures and API payloads — readable in diffs, native to `JSONDecoder` date strategies and TS `Date`. (`android-phase-notes.md` left ISO-8601 vs epoch-ms open; PA to lock one choice for the whole team so iOS, Android, and Web do not diverge.)
4. **Explicit JSON key convention**: default Swift property names are `camelCase`; if `Codable` uses custom `keyEncodingStrategy`, it must be documented once and applied identically to golden fixtures and API schemas. Recommend default `camelCase` with explicit `CodingKeys` only where needed.
5. **Versioned envelope**: every export bundle and sync payload carries `schemaVersion` (integer or semantic string, one team convention) and `exportedAt`/`cursor`. If web receives a `schemaVersion` newer than it supports, it must show an "upgrade required / unsupported data version" state rather than silently dropping unknown fields and showing wrong totals.

### 3.2 Derived business rules (PR, stats, history — MVP #5, #6, #7)

Web must **reuse the iOS rules, not invent parallel formulas** (otherwise a user sees different PRs or weekly volume on phone vs web):

| Rule area | What MVP_FEATURES requires | What web needs locked before coding |
|---|---|---|
| Workout history (#5) | Browse saved workouts; detail shows exercises, sets, reps, recorded weight | Sort order (newest first by `startedAt` vs `finishedAt`), pagination contract (cursor-based, e.g. `before` + `limit`, per `android-phase-notes.md` §4.1 `listWorkouts(limit:before:)`), inclusion of incomplete workouts |
| Personal-record detection (#6) | New best detected from local history and visibly identified; **comparison rules documented and tested** | Exact comparison rule (heaviest single set weight vs max `weight × reps` volume set vs estimated 1RM formula; bodyweight exercises handling; ties; incomplete sets excluded), plus **golden JSON fixtures** |
| Basic progress statistics (#7) | Weekly training volume and top lifts from local data; empty and partial histories handled | Exact volume formula (`sum(completedSet.weightKg × reps)` assumption — confirm), "top lifts" ranking rule, **week boundary** (Monday 00:00 assumed in `android-phase-notes.md` — confirm) and **timezone rule** (workout-time `timeZoneIdentifier` vs viewer's current browser timezone; travels across timezones expose this immediately) |

**Recommendation**: put PR, volume, and top-lift functions in pure Swift domain code with **JSON golden fixtures stored in the repo** (single canonical directory chosen by PA, per `android-phase-notes.md` §5). Future Next.js unit tests (Vitest/Jest — choice for web ADR) run the **exact same JSON files**, guaranteeing iOS and Web agree on PRs and totals.

### 3.3 AI Trainer data relevant to web (MVP #8, #9, #10)

References below come from `AI_TRAINER_PROVIDER_DESIGN.md` (**Backend Engineer draft, unratified**); treat names as draft until PA ratifies.

| Data | Draft source | What web can safely show | Caveat / boundary |
|---|---|---|---|
| Trainer mode per response | `TrainerResponse.mode`: `.live`, `.cache`, `.fallback`; UI shows visible mode label | Mode badge and honest explanation ("Rules mode" when fallback) | Chat history itself is not specified as persisted in `MVP_FEATURES.md` (#8 requires asking questions, caching, budget controls — not chat-log history storage). **Do not assume chat transcripts are stored locally** unless iOS/PA confirm a transcript model is added (scope/schema decision). |
| Budget ledger | `TrainerBudgetLedger` records attempted calls with `estimatedCostUSD`, timestamp, provider ID (§4); local calendar month reset; soft threshold assumption 90% ($9) | On Track A (own data): monthly estimated spend vs $10 cap, live vs cache vs fallback call counts | **Client-side estimate only**, per device. Reinstalls, multi-device, and pricing estimate drift make it non-authoritative. For Track B billing/cap reporting, only provider-console data or an authenticated phase-2 proxy's server-side metering is trustworthy. Never sum client estimates and label them "actual billed spend". |
| Answer cache | `TrainerAnswerCache`: normalized question + schema/context hash, TTL assumption 7 days, capped size (§5) | Nothing required for MVP web scope | Cache is a local performance optimization, not user-facing domain data. Do not sync or expose cache contents in admin views. |
| Next-workout suggestion (#10) | Requested by user based on local history, approved AI/fallback behavior | Show suggested session summary only if user saves/exports it | Generated suggestions are ephemeral unless explicitly saved; web must distinguish "suggested" from "completed workout" so stats never count a suggestion as training. |
| Privacy allowlist for LLM | `WorkoutContextSnapshot`: built-in exercise IDs, aggregate sets/reps/weight, relative time window (e.g. "last 7 days"), user's typed question. **Excluded**: name, email, account/device IDs, workout free-text notes, HealthKit IDs, precise dates or location (§7; CODING_GUIDELINES §5) | Explains why AI context fields are narrower than analytics fields | Web analytics may legitimately use full timestamps locally on device/export (with user action), but **LLM payloads** and any admin analytics events must follow their own stricter allowlists. Any off-device web telemetry payload must be listed in its task doc with exact fields, destination, and necessity (CODING_GUIDELINES §5 privacy rule). |

## 4. What web needs from phase-2 backend & sync (gaps that do not exist in MVP)

None of the items in this section exist in the MVP. Each requires phase-2 approval, an ADR signed by PA, and (where scope/spend changes) user approval.

### 4.1 Sync protocol behind `WorkoutRepository`

| Requirement | Why web / multi-device breaks without it | Notes for ADR |
|---|---|---|
| Delta sync with opaque server cursor | Web and iOS cannot re-download full history on every page load once data grows; client clocks drift so `updatedAt`-only polling misses rows | Sync endpoint keyed by server sequence/change token, returning `{ changes, nextCursor, hasMore }` |
| Tombstones for deletions (`deletedAt`) | Additive-only schema forbids removing fields, and hard deletes on device leave orphaned copies on web/server forever. Without tombstones, deleted workouts reappear after every sync | *Proposed*: optional `deletedAt` (nullable, additive) on synced entities decided at Week 1 schema lock so the column exists before sync, even if always `nil` during MVP |
| Conflict resolution rule | User logs/edits a workout on iOS while web edits or imports; last-write-wins on `updatedAt` silently drops sets | Choose entity-level or field/set-level merge strategy in a sync ADR. Keep MVP web **read-only** against synced data initially if possible — read-only Track A eliminates whole classes of write-conflict bugs |
| Idempotency keys on writes | Retried network requests must not duplicate workouts or sets | Server enforces unique `id` per user + idempotent upsert semantics |
| Schema-version negotiation | Older iOS build syncs to newer backend or vice versa | Reject or quarantine unsupported `schemaVersion` with typed error; never coerce unknown enums to defaults silently |
| Typed error taxonomy | UI needs to distinguish offline/retryable vs auth-expired vs validation vs version-mismatch | Extend repository error taxonomy from `android-phase-notes.md` §4.3 with transport/auth cases (`unauthenticated`, `forbidden`, `conflict`, `unsupportedSchemaVersion`, `rateLimited`, `offline`/`timeout`) |

### 4.2 Auth and RBAC (only if server-side data exists)

- **Track A with local file import (no backend sync)**: no login needed if the export file is opened locally in the browser and never uploaded to a server (pure client-side parsing). This is the lowest-privacy-risk web option and worth proposing first for Track A.
- **Track A with phase-2 sync API**: real user auth (session cookie `httpOnly` + `Secure` + `SameSite`, or short-lived access token with refresh rotation — exact choice in auth ADR). Users see only their own records (row-level authorization on every query by `userID` from verified session, never from a client-supplied query parameter).
- **Track B (product admin)**: separate admin role/permission claims enforced server-side (RBAC), audit logging of admin reads/exports of user data, and least-privilege scopes. An admin UI route hidden in React is **not** authorization; Next.js server routes must verify permissions on every request.

### 4.3 Illustrative API surface (target sketch for future ADR, not existing endpoints)

Kept resource-shaped and matching repository method semantics so iOS `WorkoutRepository` and Web server client stay aligned:

- `GET /v1/exercises` → built-in exercise seed snapshot + `seedVersion` (shared canonical JSON with iOS bundle, see §5).
- `GET /v1/workouts?limit=50&cursor=...` → paginated `WorkoutSnapshot` summaries (newest first).
- `GET /v1/workouts/{workoutID}` → full `WorkoutSnapshot` with nested `workoutExercises` and `sets` (or documented flat arrays with explicit IDs).
- `GET /v1/sync/changes?since=...` → delta feed including tombstones (for device ↔ server sync, web reads projections).
- `GET /v1/me/trainer-budget?month=YYYY-MM` → Track A summary only if budget ledger is synced or reported; must label values `estimated` unless backed by server metering.
- Track B admin endpoints (`/v1/admin/...`) are intentionally **not sketched in detail** until Track B scope, privacy basis, and user approval exist.

In Next.js, browser components should talk to the app's own server boundary (Server Components / Route Handlers) which holds backend credentials/tokens server-side, rather than calling internal backend URLs with privileged secrets from client components. Shared TypeScript types should be **derived from a single schema contract** (OpenAPI or JSON Schema shared with the `Codable` fixtures) so Swift, backend, and TS field names cannot silently drift. Web dependency additions (e.g., validation library, chart library) need per-dependency justification and PA approval in the Web-phase ADR, matching the spirit of guidelines §5.

## 5. Dashboard views & metrics mapping (non-binding proposal for future scope)

For **Track A (personal dashboard)** — direct mapping from approved MVP features, no new domain rules:

| View | MVP source | Data needed | Empty / degraded state to design (UI/UX input needed) |
|---|---|---|---|
| Overview / home | #5, #7 | Recent workouts count, this-week volume, top lifts summary | Brand-new user with 0 workouts; partial week; workouts logged with HealthKit denied |
| Workout history list + detail | #5, #2 | Paginated workouts; nested exercises, ordered sets (`reps`, `weight`, completion), rest info if persisted | Incomplete/discarded workout labeling; empty workout (0 completed sets); very long workouts pagination |
| Exercise history & PR timeline | #1, #6 | Filter by `exerciseID`; PR events with rule label (e.g., "Heaviest set" vs "Best set volume") | Exercises with <1 completed set; tied PRs; rule version note if PR formula ever changes via ADR |
| Progress stats | #7 | Weekly volume series (canonical kg, display kg/lb toggle), top lifts ranking | Partial histories (fewer than N weeks — show actual data, never fabricate baselines); timezone/week-boundary tooltip |
| AI Trainer usage summary | #8, #9, #10 (+ draft ledger) | Monthly estimated spend vs $10 cap, `.live`/`.cache`/`.fallback` counts | AI disabled by user ("Rules mode" is normal, not an error banner); budget cap reached (fallback active, cost capped); ledger only on device unless synced |
| Data import / sync status (Track A) | ADR 0001, phase-2 sync | `schemaVersion`, `seedVersion`, last export timestamp or last sync cursor, source device label (non-identifying user-given label) | Stale export warning (file exported 3 weeks ago is not live data); unsupported `schemaVersion` error with clear next step |

For **Track B (product admin)** — **only if separately approved with telemetry/privacy scope**: candidate aggregates would be active sync users, schema-version distribution, sync error rates, fallback rate (`.fallback` vs `.live` share), provider error buckets, and server-metered LLM spend vs budget. **None of these exist in MVP today** because MVP sends no analytics events off-device. Building Track B implies adding opt-in/approved telemetry or proxy metering and must be grilled for privacy before design.

UI/UX boundary: visual design, layout, and accessibility for any web view belong to **UI/UX Designer** (design system, empty/error states, keyboard/screen-reader support). This note defines data and contract needs only and invents no brand, colors, or final wireframes.

## 6. Cheap habits for iOS Week 1 (zero MVP scope creep, high Web payoff)

These require **no new MVP features and no new dependencies**, only schema/discipline choices while Week 1 Day 1–2 locks SwiftData:

1. **Value-type `Codable` snapshots + UUID string IDs on all four entities** (`Workout`, `WorkoutExercise`, `SetEntry`, `Exercise`) — already recommended in `android-phase-notes.md` §7. Web, Android, and sync all serialize the same structs.
2. **Persist `SetEntry` completion state and stable set UUIDs** — lets PR and volume rules exclude unchecked/incomplete sets deterministically on both Swift and TS, and prevents index-shift bugs when a user deletes a middle set.
3. **Canonical kg storage (or explicit weight-unit enum on each set)** — decide once at schema lock. Storing bare numbers without knowing whether they are kg or lb makes cross-device web stats silently wrong.
4. **Optional `timeZoneIdentifier` (IANA string) on `Workout` + one canonical UTC encoding** — additive optional field costs nothing now; makes weekly-volume grouping auditable later. Also record `schemaVersion` at the store/export boundary.
5. **Decide tombstone (`deletedAt` optional) and `healthKitWorkoutUUID` (optional) at Week 1 schema lock** — both are additive nullable columns; adding them now avoids a migration rush at phase-2 sync and prevents HealthKit/duplicate imports.
6. **Canonical exercise seed JSON + golden JSON fixtures for PR, volume, and top lifts in the repo** — iOS bundles the seed JSON (or tests fixture parity against SwiftData seed), Android and Web load the same JSON, and TS tests execute the same golden cases in CI.
7. **Keep free-text notes and HealthKit identifiers out of default export/LLM allowlists unless explicitly reviewed** — ADR 0001 Decision 4 and guidelines §5 privacy rule already forbid names/identifiers in LLM payloads; applying an explicit export allowlist field-by-field keeps web export honest and reviewable.

## 7. Open questions and decisions needed (before Web phase can start)

| # | Question / decision | Owner(s) | Needed by | Consequence of not deciding |
|---|---|---|---|---|
| 1 | Which dashboard is wanted: Track A (personal data viewer), Track B (product ops admin), or Track A then B? | User + Product Lead + Product Analyst | Web-phase approval (after MVP; user decision) | Team builds the wrong product (a local viewer vs multi-tenant admin backend) |
| 2 | First Track A transport: user-initiated JSON export opened locally in browser, or phase-2 authenticated sync API? | User + PA + Lead | Web-phase ADR | Determines whether web needs auth, backend infra, or sync conflict handling at all |
| 3 | HealthKit-derived fields in export/sync/web: which fields allowed, with what user consent, and do they comply with Apple HealthKit rules? | PA + iOS Engineer + user (verify official Apple docs) | Before any export/sync schema includes HealthKit data | Privacy/App Store policy violation or leaking health data off-device |
| 4 | Week 1 schema fields: canonical weight unit, set completion flag, `timeZoneIdentifier`, `deletedAt` tombstone, `healthKitWorkoutUUID`, canonical timestamp format | iOS Engineer + PA (input from Web & Mobile Engineers) | Week 1 Day 1–2 schema lock | Web/Android/sync contracts drift; costly breaking changes later (additive-only policy blocks renames) |
| 5 | PR comparison rule, volume formula, week start, timezone grouping rule + golden fixtures location | PA + iOS Engineer + Product Analyst | Week 2 (features #6, #7 implementation) | Web and iOS show different PRs and weekly totals |
| 6 | Chat transcript persistence: is AI chat history stored locally at all, or session-only? | PA + iOS Engineer + Lead | Before Web AI views are specified (Week 3 planning) | Web UI designed around a chat history screen the data model never stores |
| 7 | Safe LLM provider-access path (user key in Keychain vs authenticated proxy) and provider choice/pricing | PA + user (+ Backend Engineer recommendation) | Before LLM code (Week 3 gate, already open in `MVP_FEATURES.md`) | LLM feature blocked or forced to rule-based-only; web budget metrics unreliable |
| 8 | Any product telemetry/analytics leaving device (required for Track B): privacy basis, user consent, payload allowlist, retention | User + Lead + PA (+ QA privacy tests) | Track B approval only | Violates ADR 0001 / guidelines §5 local-first promise; Track B impossible on MVP data |
| 9 | Next.js architecture choices (version, rendering strategy, validation/schema sharing, chart library, test runner, monorepo vs separate web package) | Web Engineer + PA | Web-phase ADR (verify official Next.js docs then) | Unreviewed dependency bloat or type drift between Swift and TS |

## Warm-up task record (template fields)

### Apa (What)
- Task: Warm-up assigned via Dr. Eggbot (2026-12-29) after confirming channel `tim-product-it` had Product Lead's onboarding briefing and Sprint 0 scope update but no specific Web Engineer task (`SPRINT_0_PLAN.md` line 43 allows test/documentation support; no web app scope added). No kanban issue number exists yet (GitHub repo `fauziardha1/workout-ai-trainer-ios` is still empty and push access is gated).
- Deliverable: This document (`docs/web-phase-notes.md`). To be moved into a PR with a linked numbered `docs/tasks/<number>-web-phase-notes.md` once Lead assigns a task number and repo push access is confirmed open.

### Kenapa (Why)
- Problem being solved: Web phase is planned after phase-2 backend/sync, while MVP data stays on-device in SwiftData behind `WorkoutRepository` with no login or backend. If local schema, units, IDs, and business rules are locked without export/sync/web in mind, the future Next.js dashboard would need breaking schema changes (blocked by additive-only rule) or would silently disagree with iOS on PRs, units, and AI costs.
- Key decisions + reasons:
  - Split "dashboard" into Track A (personal web dashboard) vs Track B (product ops admin) instead of assuming a user-admin panel exists on a no-login, local-first product.
  - Treat local data requirements as **contract requirements** for Week 1 schema lock, not a finished schema (no SwiftData model code exists yet).
  - Align with `android-phase-notes.md` (value-type `Codable` snapshots, UUID string IDs, golden JSON fixtures) so iOS, Android, and Web share one contract instead of three competing proposals.

### Before / After
- **Before**: `repo-scaffold/docs/` had ratified guidelines, ratified ADR 0001, approved `MVP_FEATURES.md`, proposed `SPRINT_0_PLAN.md`, Backend's provider-layer draft, and Mobile's Android phase notes, but no mapping of what Next.js web needs from the local data model or ADR 0001. `docs/web-phase-notes.md` did not exist.
- **After**: `docs/web-phase-notes.md` defines Track A vs Track B boundaries, data-flow and privacy guards, entity-level data requirements mapped to MVP #1–#10, AI ledger/cache/privacy caveats, phase-2 sync/auth/API gaps, non-binding view-to-data mapping, 7 zero-scope-creep Week 1 schema habits, and 9 owner-assigned open decisions.

### Hasil Test (Test Results)
- Tests run: None — documentation-only warm-up note. No Swift, TypeScript, or Next.js code was written or executed, and no web app/dashboard was created (respecting anti-job and Web-phase approval gate).
- Results: N/A (doc-only). Reviewer check requested: **1 approval from Principal Architect or Product Lead** (docs change per `CODING_GUIDELINES.md` §4); PA review specifically for §3/§4 consistency with ADR 0001 and repository rules.
- Edge cases checked conceptually: HealthKit permission denied (local history still complete and viewable), AI disabled or budget-capped (`.fallback` mode labeled, $0 cost on cache/fallback), partial/empty workout histories and incomplete sets excluded from PR/volume assumptions until rule confirmed, unsupported newer `schemaVersion` rejected rather than misread, cross-timezone travel affecting weekly volume, kg/lb unit mix-ups, re-import/HealthKit duplicates without external UUID dedup, deletions resurrecting on sync without tombstones.

### Bukti (Evidence)
- [x] Source documents read and cited: `docs/adr/0001-mvp-local-first-swiftui.md` (full text including ratification record), `docs/CODING_GUIDELINES.md` (including review record and CI caveat), `docs/MVP_FEATURES.md` (status: user-approved scope 2026-12-29), `docs/SPRINT_0_PLAN.md`, `docs/AI_TRAINER_PROVIDER_DESIGN.md` (draft sections 1–10), `docs/android-phase-notes.md`, `docs/tasks/_TEMPLATE.md`, `README.md`.
- [x] Channel verification: read `tim-product-it` channel messages (seq 1 onboarding briefing from Product Lead; seq 2 scope-approval and Sprint 0 update from Product Lead, posted 2026-12-29 ~14:12–14:15 WIB). Neither assigns a specific task to Web Engineer.
- [x] Repo state verified: GitHub API (`get_file_contents` on `fauziardha1/workout-ai-trainer-ios`) returned `409 Git Repository is empty`; local `repo-scaffold/` is not a git repository and no branch/PR/push was created.
- [x] New file exists at `repo-scaffold/docs/web-phase-notes.md`.
- [ ] Screenshots: N/A (non-UI doc).
- [ ] Test output / CI link: N/A (no code; CI gate-integrity caveat already recorded by PA in guidelines review record and routed to DevOps SRE).

### Status & Tanggal
- Author: Web Engineer (`agent-e3a59310-5711-475f-bbfc-c33cb96a9112`)
- Reviewers (approvals): Needs **1 approval from Principal Architect or Product Lead** before merge (small docs change per `CODING_GUIDELINES.md` §4). Note: §3.3 relies on unratified Backend draft fields, and §4/§6 propose optional schema/sync conventions — none of those become binding until ratified by PA / future ADR.
- Date started / completed: 2026-12-29 / 2026-12-29 (draft complete; review and PR pending Lead review, task number, and GitHub push gate)
- Status: in-progress (local draft awaiting team review and GitHub push gate)
