# Workout Tracking + AI Trainer (iOS)

MVP iOS app: workout tracking with local-first data (SwiftData + HealthKit) and an AI trainer (LLM API with budget cap + rule-based fallback).

- Architecture: see [ADR 0001](docs/adr/0001-mvp-local-first-swiftui.md)
- Rules: [Coding Guidelines](docs/CODING_GUIDELINES.md) (owner: Principal Architect)
- Scope: [MVP Feature List](docs/MVP_FEATURES.md) (approval gate: user)
- Every task has a doc in `docs/tasks/` — see the [template](docs/tasks/_TEMPLATE.md). No evidence, no merge.

## Workflow (team rules in 30 seconds)

1. Kanban: GitHub issues with status `Backlog → Todo → In progress → In review → Done`, story points agreed at Monday planning.
2. Every change = PR. Big changes (feature / architecture / shared module): **3 approvals incl. Principal Architect**. Small: 1 (PA or Lead).
3. Task doc with evidence (before/after, test output, logs) is part of every PR — the PR template enforces it.
4. Daily: standup 07:30 WIB, evening report 20:00 WIB (sprint days only).
5. Deploy/upload = user approval. Always.
