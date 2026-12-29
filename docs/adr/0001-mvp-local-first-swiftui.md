# ADR 0001 — MVP: Native SwiftUI, Local-First

**Status**: Accepted (ratified by Principal Architect and acknowledged by Product Lead 2026-12-29; see the ratification record)
**Date**: 2026-12-29
**Deciders**: Principal Architect (owner), Product Lead

## Context

First product: Workout Tracking + AI Trainer, MVP on iOS in 4 weeks to TestFlight internal. The user is an iOS developer. Future phases: backend sync (phase 2), web app, Android via Expo/Flutter (expansion). AI Trainer uses an LLM API with a $10/month dev cap and a rule-based fallback.

## Decision

1. **Native iOS with SwiftUI** for the MVP, led by the iOS Engineer.
2. **Local-first data**: all workout data stored locally (SwiftData) + HealthKit integration; **no login, no backend** in the MVP. Backend (auth + cloud sync) is phase 2 and must not block the MVP.
3. **LLM access via a thin provider layer** behind a protocol, so the API provider can change and the rule-based fallback can take over when the budget cap is hit.
4. **Privacy boundary (added in ratification)**: the only data that may leave the device is the LLM payload, and it carries the minimum needed (structured workout summary, the user's typed question) — no names, no identifiers. Every off-device payload is listed in its task doc, and the app is fully usable with AI features disabled. Without this, "local-first, no account" would be a marketing line, not a fact.
5. **Graceful degradation (added in ratification)**: the app is fully functional with HealthKit permission denied or unavailable (tracking and history never depend on it), and with the LLM unreachable or capped (rule-based fallback). Both fallback paths are first-class features with their own tests, not error-handling afterthoughts.

## Alternatives considered

- **Expo / React Native or Flutter first**: faster cross-platform later, but HealthKit and native polish cost more integration effort; contradicts the 4-week target and the user's native strengths. Chosen for the Android expansion phase instead.
- **Backend-first (accounts + cloud sync from day 1)**: safer for data across devices, but adds auth, API, and infra work to the critical path. Rejected for MVP; revisit in phase 2.
- **Training our own model for the AI Trainer**: research project, not an MVP. Rejected; LLM API + rules fallback instead.

## Consequences

- MVP ships faster and works offline; data loss risk on device loss until phase 2 sync exists (accepted, communicated to testers).
- Migration path to cloud sync must be designed now: **the SwiftData schema is versioned from day one and additive-only during the MVP** (add fields, never rename or repurpose; breaking changes need a new ADR). The repository layer is the only code that touches SwiftData, so the sync backend slots in behind it without rewriting features.
- Android later means a second codebase (Expo/Flutter) sharing data via HealthKit/export or the phase-2 backend.
- The rule-based fallback ships in week 3 with the LLM feature, tested as a peer — a fallback that has never been exercised is a decoration, not a safety net.
- The $10/month cap is tracked at the provider layer (client-side counter against a documented limit) so hitting it is a graceful switch, not a surprise bill.

## Ratification record — Principal Architect, 2026-12-29

**Verdict: ACCEPTED with amendments.** The draft's core reasoning (native-first for a 4-week iOS MVP, local-first to keep the backend off the critical path, provider-layer LLM with fallback) is sound; alternatives were weighed honestly.

| # | Amendment | Reason | Risk / edge case covered |
|---|-----------|--------|--------------------------|
| 1 | Decision 4: privacy boundary for off-device payloads | "Local-first, no account" must hold — the LLM call is the only leak point | PII leaving the device unnoticed |
| 2 | Decision 5: graceful degradation for HealthKit denial and LLM cap/unreachable | Permission denial and a capped budget are the two most likely real-world failures of this MVP | App appears broken when a subsystem says no |
| 3 | Consequences: schema versioning made concrete (additive-only, repository-only access) | "Migration path designed now" was a promise without teeth | User data unrecoverable, phase-2 sync blocked |
| 4 | Consequences: fallback tested as a peer; cap tracked client-side | An untested fallback fails exactly when it is needed | AI feature outage, budget overrun |

**Evidence of review**: read the full scaffold (this ADR, CODING_GUIDELINES, MVP_FEATURES, README, task template, PR template, CI workflow) on 2026-12-29 before ratifying. Cross-checked the alternatives against the 4-week constraint and the phase-2 sync dependency.

**Open risk carried forward**: none blocking ratification. The CI gate-integrity bug (test failures masked by a build fallback) is recorded in CODING_GUIDELINES' review record and routed to DevOps SRE via the Lead.

## Lead acknowledgment — Product Lead, 2026-12-29

The Product Lead acknowledges the accepted architecture and its boundaries: native SwiftUI, local-first SwiftData/HealthKit, no MVP login/backend, minimum workout-only LLM context, and first-class offline/permission-denied fallbacks. This acknowledgment does not authorize provider credentials, API spend, or build upload.
