# MVP Feature Proposal — Workout Tracking + AI Trainer

**Status**: Re-baselined scope approved by user (2026-12-29); Sprint 0 gates still apply  
**Owners**: Product Lead, Product Analyst, Principal Architect  
**Target**: First internal TestFlight build within four weeks after Sprint 0  
**Estimation**: Rough Fibonacci story points; capacity has not yet been measured, so these points are not a delivery guarantee.

## Product boundaries

- Native iOS app built with SwiftUI; local-first workout data using SwiftData and HealthKit.
- No login, cloud sync, web app, Android app, social features, or subscription features in this MVP.
- AI Trainer uses an LLM provider plus a deterministic rule-based fallback. The internal/TestFlight-only client-key risk is accepted by the user for this phase, with the controls below.
- Do not hardcode or commit provider keys. Any approved internal build-time key must stay in ignored local build configuration, be restricted to internal builds, and be treated as extractable from the app package. It must not be used for external TestFlight or App Store builds.
- A provider-side hard spending limit must be configured and verified before any LLM use; a local counter is only a secondary user-experience guard. Credential setup and API spend still need separate user approval.
- LLM context is limited to workout information needed for the request. The trainer must not claim to diagnose medical conditions.
- If delivery slips, cut deferred features before reducing tests, privacy, or review quality.

## Approved core scope and acceptance criteria

| # | Feature | Rough SP | Acceptance criteria |
|---|---|---:|---|
| 1 | Built-in exercise library | 3 | About 50 reviewed exercises; searchable by name or muscle group; available offline; stable IDs; no images or custom exercise creation. |
| 2 | Workout logger | 8 | User can create, finish, or cancel a workout; add, remove, and reorder exercises; record sets × reps × weight (including zero/decimal weight for bodyweight sets); drafts autosave and survive app termination; an empty workout cannot be finished. Rest timer runs in the foreground; a completion notification is best-effort, and denial leaves the foreground timer usable. |
| 3 | Local workout persistence | 5 | Data remains intact across sessions and restarts; schema is designed for later migration/sync; deleting a workout deletes its child entries. |
| 4 | HealthKit workout write | 3 | Ask for permission in context; write completed workouts only; denial or unavailable HealthKit does not crash or block local tracking. The app remains fully usable without HealthKit permission. Body-weight write is deferred. |
| 5 | Simple workout history | 3 | Chronological list and read-only detail show date, duration, exercises, and volume; empty state is handled. |
| 8 | AI Trainer chat | 8 | Send only a structured workout summary and the user's typed question, with no names or identifiers; record exact payload/provider/purpose in the task doc. Offers a next-workout prompt/CTA based on the latest workout, or a generic beginner template when history is empty. Cache by question category, not full question text. A client-side counter triggers graceful fallback; the provider-side hard limit is the billing safety control and must be verified. Offline/provider errors/budget exhaustion switch clearly to feature 9; no medical diagnosis claims. |
| 9 | Deterministic trainer fallback | 3 | Remains usable offline or when the provider is unavailable/at its limit; gives rule-based progression and next-workout guidance with clear mode messaging. |
| 12 | CI build and internal TestFlight preparation | 3 | CI produces a verifiable iOS build artifact and QA evidence; a test failure must fail CI and cannot be masked by a build-only fallback. CI and signing/Apple Developer/App Store Connect access are checked in Week 1. User performs any TestFlight upload after explicit approval and account enrollment. |

**Core total: 36 story points**, excluding the QA capacity reserve below. Revisit at Sprint 0 planning against measured capacity.

## Deferred buffer, not committed to the four-week baseline

- **Personal records (3 SP)**: defer; if later selected, define a PR as a strictly higher positive weight for an exercise than any earlier workout. Ties are not new records.
- **Weekly volume statistics (3 SP)**: defer; if later selected, calculate volume as Σ(set × reps × weight), for completed workouts in the user's local calendar week. Top-lift charts are out of MVP.
- **Next-workout suggestion** is merged into the AI chat/fallback prompt and is not a separate feature or estimate.
- **HealthKit body-weight write** is a fast-follow; bodyweight sets may still be logged in the workout.
- Reserve about **20% of team capacity each week** for QA, evidence, and release polish; do not treat QA as a Week 4-only task.

If delivery slips, cut in this order: deferred stats → deferred PR → optional UI polish. Do not cut persistence, the fallback, or QA.

## Proposed sequence

| Period | Focus |
|---|---|
| Week 1 | Lock the SwiftData schema early; exercise library, workout logger, persistence, HealthKit workout write; CI/Apple access spike |
| Week 2 | Simple history; define and review the provider boundary and privacy behavior |
| Week 3 | AI chat, internal-only provider integration after separate credential/spend approval, hard-limit verification, fallback |
| Week 4 | Integration QA, evidence, polish, CI artifact, internal TestFlight handoff |

## Out of scope

- Login, accounts, backend, and cloud sync (future phase)
- Android, web, Apple Watch, social/sharing, subscriptions, custom exercises
- PR and statistics features in the committed baseline; body-weight write; top-lift charts
- External TestFlight/App Store distribution or team-uploaded builds

## Approval and implementation gates

The user approved this re-baselined core scope on 2026-12-29 after Analyst and Principal Architect review. Sprint 0 may refine task breakdown and points without expanding scope. The user accepted the residual key-extraction risk only for internal builds; do not use a client key for external distribution. No provider credentials or spend are authorized until separately approved, and no LLM use starts before a provider-side hard limit is configured and verified. Coding still waits for the Sprint 0 exit gates and Principal Architect ratification.
