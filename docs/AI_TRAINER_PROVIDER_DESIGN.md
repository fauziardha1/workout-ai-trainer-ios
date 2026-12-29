# Design Draft — AI Trainer Provider Layer (iOS MVP)

**Status**: Draft for review. Not ratified, no implementation yet, no code in repo.  
**Owner**: Backend Engineer  
**Date**: 2026-12-29  
**Related**: [ADR 0001](adr/0001-mvp-local-first-swiftui.md) (local-first, privacy boundary, graceful degradation), [Coding Guidelines](CODING_GUIDELINES.md) (§2 protocols, §5 privacy & dependencies), [MVP Features](MVP_FEATURES.md) (#8 AI chat, #9 fallback, #10 next-workout suggestion)

## 1. Goal and boundaries

Give the iOS AI Trainer one small protocol boundary so the LLM provider can change, common answers are cached, the $10/month development ceiling is enforced before a request is sent, and the app stays useful in rule-based mode when the provider is unavailable or capped.

**In scope (design only)**: protocol and value types, provider implementations map, cache, client-side budget ledger, rule-based fallback, mode selection, privacy rules, test strategy.

**Out of scope**: backend/auth/cloud sync (phase 2), model training, streaming responses, third-party SDKs, any secret embedded in the app, spending money or creating provider credentials.

**Approval gates before any code**:
1. User approves the MVP feature list and the $10/month ceiling.
2. Principal Architect and user approve the safe provider-access approach and its data/privacy boundary (per `MVP_FEATURES.md`).
3. Exact provider API fields, limits, and pricing are verified from official docs before `HTTPTrainerProvider` is written. No guessed API behavior.
4. Architecture-level changes land in a new ADR signed by the Principal Architect; implementation PR goes through the 3-approval gate with a linked `docs/tasks/` doc and real test output.

## 2. Shape of the layer

All types are Swift 6 `Sendable` value types. `AITrainerStore` is `@MainActor`; feature views never touch a provider directly. Dependencies are injected in the initializer (no singletons, per guidelines §2).

```
AITrainerView -> AITrainerStore (@MainActor)
                    |-- WorkoutRepository (protocol, SwiftData behind it)
                    |-- TrainerBudgetLedger (protocol, local store)
                    |-- TrainerAnswerCache (protocol, local store)
                    |-- TrainerAIProvider (protocol)
                          |-- HTTPTrainerProvider   (LLM, gated on approval)
                          |-- RuleBasedTrainerProvider (always available)
                          |-- MockTrainerProvider   (tests and previews)
```

### Protocol (sketch, not final Swift API)

```swift
protocol TrainerAIProvider: Sendable {
    var mode: TrainerMode { get } // .live, .cache, .fallback
    func answer(_ request: TrainerRequest) async throws -> TrainerResponse
}
```

- `TrainerRequest`: `question: String`, `context: WorkoutContextSnapshot?`, `maxEstimatedCostUSD: Double?`.
- `TrainerResponse`: `text: String`, `mode: TrainerMode`, `estimatedCostUSD: Double`, `cacheHit: Bool`.
- `TrainerMode`: `.live` (LLM), `.cache` (local cached answer), `.fallback` (rules).
- `TrainerError`: `.offline`, `.timeout`, `.unauthorized`, `.rateLimited`, `.budgetExhausted`, `.invalidResponse`, `.providerUnavailable`.
- `WorkoutContextSnapshot`: built **only** through `WorkoutRepository`, from an explicit allowlist (see §5). Never a SwiftData object handed to the provider.

`HTTPTrainerProvider` is the only implementation that can reach the network. `RuleBasedTrainerProvider` and `MockTrainerProvider` are offline and deterministic.

### Credential boundary (open decision)

No API key in source, config, chat, or logs. `HTTPTrainerProvider` asks an injected `TrainerCredentialSource` for a credential at call time, backed by the secure store (Keychain) once the user-approved access approach is chosen. Options to decide with PA + user:

| Option | How it works | MVP fit | Open risk |
|---|---|---|---|
| User-supplied key in Keychain | User enters own key; stored in Keychain, never logged | Simple, no backend | Key exposure on device; user must set billing limits at the provider |
| User-approved authenticated proxy | App calls an authenticated endpoint owned by the user; key stays off device | Better secret hygiene, needs infra | Backend work touches phase-2 scope; **no unauthenticated endpoint** |

Default recommendation: start with rule-based mode plus `MockTrainerProvider` for the MVP build, and wire `HTTPTrainerProvider` only after the user and PA pick one option above. If no safe connection lands in the MVP window, ship the rule-based trainer and report the trade-off to the user rather than quietly expanding scope.

## 3. Mode selection flow

```mermaid
flowchart TD
    A[User asks a question] --> B[AI Trainer Store builds allowlisted context via WorkoutRepository]
    B --> C{AI enabled by user?}
    C -- No --> F[Rule-based fallback, labeled fallback]
    C -- Yes --> D{Cache hit for normalized key?}
    D -- Yes --> E[Return cached answer, mode cache, cost 0]
    D -- No --> G{Approved HTTP provider + budget left for estimated next call?}
    G -- No --> F
    G -- Yes --> H[Call HTTPTrainerProvider with minimum payload]
    H -- Success --> I[Store response in cache, record estimated cost, mode live]
    H -- Error or timeout --> F
    F --> J[Show answer with visible mode label]
    E --> J
    I --> J
```

Failure paths are normal paths: offline, timeout, unauthorized, rate limit, malformed response, and exhausted budget all end in `.fallback` with a clear UI label ("Rules mode" / reason), never a dead spinner.

## 4. Budget control ($10/month dev ceiling)

**Assumption**: the cap applies to development and TestFlight usage, measured per local calendar month, reset at local midnight on the 1st. This is a client-side guardrail, not a billing guarantee from the provider.

1. `TrainerBudgetLedger` records every attempted provider call with `estimatedCostUSD`, timestamp, and provider ID. Stored through the repository layer (SwiftData, additive-only schema per ADR 0001) so reinstall and phase-2 sync do not redesign it.
2. Before each call, `AITrainerStore` computes `usedThisMonth + estimatedNextCall`. If the result exceeds the cap, switch to `.fallback` **before** sending anything. A soft threshold (assumption: 90%, i.e. $9) can switch early to leave room for pricing estimate error.
3. Cost estimate uses documented provider input/output token prices and the maximum allowed response tokens, verified from official docs. Until those numbers are verified, `HTTPTrainerProvider` stays disabled.
4. Cache hits and rule-based answers cost $0 and never touch the ledger.
5. **Backstop**: user configures a hard monthly spend limit in the provider account (where the provider supports it). Client-side accounting can drift across devices or reinstalls; the provider-side limit is the real protection against a surprise bill. Any spend or credential setup requires explicit user approval.
6. Ledger writes are safe to retry and never block the user from getting a fallback answer.

## 5. Cache of common answers

- **Key**: normalized question (lowercase, trimmed, collapsed whitespace) + schema version + optional hash of the allowlisted context. Generic questions share one key; context-dependent answers stay keyed to their context hash.
- **Storage**: on-device only, through `TrainerAnswerCache`; capped size and TTL (assumption: 7 days for generic training Q&A, to be tuned in review). Eviction is oldest-first.
- **Content**: only short, general training answers. No personal identifiers, no free-text user notes in cache keys or cached text derived from them.
- **Labeling**: cached answers report `mode: .cache` so the UI can show that no live call was made.
- **Invalidation**: bump key namespace when exercise library or context schema changes, so stale advice does not survive an update.

## 6. Rule-based fallback

`RuleBasedTrainerProvider` is a first-class feature, tested as a peer (ADR 0001 decision 5), not an error handler.

- **Inputs**: built-in exercise library + local workout history via `WorkoutRepository`, plus the user's question.
- **Capabilities (MVP assumption)**: general warm-up/cooldown and rest guidance, progressive-overload hints based on recorded sets/reps/weight, weekly volume and top-lift summaries, simple next-session suggestion from recent history, and a clear "ask a general question" help message when no rule matches.
- **Safety**: no medical diagnosis, no injury treatment, no guarantee of results; suggest professional advice for pain or medical conditions.
- **Availability**: works offline, with AI disabled, with budget exhausted, and with provider errors. UI always shows the mode so the user is never misled into thinking a rule answer came from an LLM.

## 7. Privacy and security contract

Per ADR 0001 decision 4 and guidelines §5:

- **Only off-device payload**: `TrainerRequest` to the approved LLM provider, over HTTPS.
- **Allowlist in `WorkoutContextSnapshot`**: exercise IDs from the built-in library, aggregate numbers (sets, reps, weight), and relative time window (e.g. "last 7 days"), plus the user's typed question. **Excluded**: user name, email, account IDs, device identifiers, workout free-text notes, HealthKit identifiers, precise dates or location.
- Question text is typed by the user; the UI states that the question is sent to the provider when live mode is on, and gives a toggle to disable AI entirely.
- **Never log** request bodies, responses, credentials, or headers. Log only non-sensitive mode, latency bucket, and estimated cost bucket.
- No third-party SDKs; Swift Package Manager only, starting at zero dependencies.
- When phase 2 adds an authenticated proxy, it must enforce auth, data minimization, and server-side metering before any client uses it.

## 8. Phase-2 readiness (no rewrite of features)

- `WorkoutRepository` is the only path to SwiftData; the context snapshot is derived from its protocol, so cloud sync slots in behind it.
- `TrainerBudgetLedger` and `TrainerAnswerCache` are protocols; in phase 2, budget accounting can become server-authoritative behind auth without changing `AITrainerStore` or views.
- SwiftData schema stays versioned and additive-only during the MVP. Any breaking change needs a new ADR.
- Cache keys include a schema/version namespace so synced data from a newer schema cannot be misread.

## 9. Test strategy (evidence required in task doc)

Unit tests, no network calls:

| Area | Cases |
|---|---|
| Mode selection | AI disabled, cache hit, budget exhausted, provider error, success |
| Budget ledger | exact cap boundary, soft threshold, month rollover, concurrent calls, failed call accounting |
| Cache | hit/miss, normalization, TTL expiry, eviction, version invalidation |
| Fallback | every rule branch, empty history, partial history, unknown question, offline |
| Privacy | assert serialized payload contains only allowlisted keys and no forbidden fields |
| Credential | no credential in request logs, response text, or error messages |
| Concurrency | Swift 6 strict concurrency, `@MainActor` isolation, `Sendable` boundary checks |

Integration/QA: simulator run with provider mocked, then (only after approval) one bounded live smoke test within the cap, with pasted output in `docs/tasks/`.

## 10. Assumptions and open questions

| # | Assumption / open item | Owner to resolve | When |
|---|---|---|---|
| 1 | Concrete LLM provider, official request/response schema, limits, and pricing are not yet chosen or verified | Backend Engineer + PA, from official docs | Before `HTTPTrainerProvider` |
| 2 | Safe provider-access approach (user key in Keychain vs authenticated proxy) | PA + user | Before any provider code |
| 3 | $10/month is a client-side estimate; user sets a hard provider-side limit as backstop | User + Lead | Before any spend |
| 4 | Month window = local calendar month; soft cap at 90% | Backend Engineer, confirm in review | Review round 1 |
| 5 | Generic cache TTL = 7 days, bounded cache size | Backend Engineer, confirm in review | Review round 1 |
| 6 | No streaming in MVP; single response per question | Backend Engineer + iOS Engineer | Review round 2 |
| 7 | App UI copy language and mode-label wording | iOS Engineer + UI/UX Designer | Implementation task |
| 8 | Fallback rule set scope above is a starting proposal, not committed product scope | Lead + Product Analyst | Review round 3 |

## 11. Review path

1. **Round 1 (QA + engineers)**: correctness, edge cases, privacy and budget failures.
2. **Round 2 (Principal Architect)**: fit with ADR 0001, guidelines §2/§5, Swift 6 concurrency, phase-2 path; decide whether credential approach needs a new ADR.
3. **Round 3 (Lead + Product Analyst)**: user value, MVP scope, $10 ceiling and fallback clarity.
4. Only after the 3 rounds: implementation task doc in `docs/tasks/`, then PR with 3 approvals including PA and pasted test evidence.
