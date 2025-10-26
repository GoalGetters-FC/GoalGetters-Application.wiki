🔗 Sprint 6 — Integration, Testing, and Hardening

Submission: Aug 2025
Source: Sprint 6 Document (uploaded)

Outcomes

Frontend ↔ backend flows integrated and verified.

Unit, integration, and regression suites executed with pass rates recorded.

Offline‑first behavior validated; sync reliability improved.

Initial performance baselines captured; crash‑free stability recorded.

Release notes and known‑issues log compiled.

Test Scope

Sync correctness: RoomDB ⇄ Firestore for users, teams, events, attendance, lineups, match events.

Realtime listeners: addSnapshotListener reflects remote changes in UI without app restarts.

Offline mode: create/update/delete while offline; reconcile on reconnect; tombstones respected.

Auth & roles: route‑guarding by role; parent/guardian scoping; admin/team switching.

UI regressions: nav paths, dark mode, rotation, configuration changes.

Defects Fixed (high‑impact)

Event duplication on rapid reconnect → debounced enqueue and idempotent upsert check.

Attendance overwrite during merge → guarded merge on (playerId,eventId) with server timestamp arbitration.

Lineup board drag jitter on low FPS → pointer throttling and layout recalculation reduction.

Auth listener race after sign‑out → single‑source auth state with cancellation.

Remaining Risks

Conflict policy for simultaneous edits on the same event is still last‑writer wins for non‑critical fields; field‑level merges planned.

Push notifications rollout staged; parental comms still in verification for edge cases.

Performance & Stability

Crashlytics: crash‑free sessions baseline captured; no ANR spikes detected.

Perf Monitoring: traces for cold start, screen‑render, and sync job; thresholds documented.

WorkManager: backoff and constraints tuned; battery impact measured under 3G/Wi‑Fi.

Test Evidence

Unit tests: repositories, DAOs, ViewModels with coroutine control.

Integration tests: sync worker, auth flows, role‑guarded navigation.

Regression pack: smoke tests without Firestore dependency for CI; UI element presence and intent timing.

Release Notes (v0.1‑beta)

Added: Sessions/Matches v1, Attendance v1, Lineup v1, Match events (goals/cards), Team switching, Role guards.

Improved: Sync stability, offline queues, DI graph, navigation resilience.

Known issues: Partial notifications; analytics dashboards pending; conflict policy basic for non‑critical fields.

Evidence

Sprint 6 document.

Test run summaries and screenshots.

Crash‑free % and perf trace screenshots.

Bug log with statuses and links to fixes.