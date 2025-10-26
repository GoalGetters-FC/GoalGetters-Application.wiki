🧩 Sprint 3 — Domain Analysis & Architecture

Submission window: June 2025
Sources: DDD Document, Client Presentation, Functional Requirements (uploaded)

Outcomes

Domain model completed using DDD terms familiar to client.

Architecture defined: MVVM → Repository → RoomDB/Firestore with offline‑first sync.

Functional requirements prioritised for MVP vs later phases.

Domain‑Driven Design (DDD) scope

Ubiquitous language: Coach, Player, Parent/Guardian, Squad/Team, TrainingSession, Match, Lineup, Attendance, Notification.

Aggregates: Team (root for Players, Sessions, Matches), User (root for auth/roles), Event (Session/Match), Lineup, Attendance.

Invariants: Player belongs to one active Team; lineup slots unique per position; attendance state one of {present, late, excused, absent}; minors require guardian consent.

Core entities

User: auth identity, role membership.

Role: admin, coach, player, parent, supporter.

Team: name, season, branding.

Player: bio, guardian link, jersey, position.

Event (TrainingSession/Match): datetime, venue, notes.

Lineup: formation, starters, bench.

Attendance: per‑event status per player.

Stat: goals, cards, minutes, substitutions.

Notification: role‑targeted alerts.

Relationships

User 1‑to‑many Teams via roles; Admin oversees many Teams.

Team 1‑to‑many Players, Events, Lineups.

Player 1‑to‑many Attendance and Stats.

Match 1‑to‑many PlayerStats; Session 1‑to‑many Attendance.

Parent ↔ Player link (consent, view only).

Data model mappings

Firestore (remote, NoSQL)
Collections by team with sub‑collections:

teams/{teamId}
  players/{playerId}
  events/{eventId}  // type: session|match
  lineups/{lineupId}
  attendance/{attendanceId}
  stats/{statId}

Common fields: createdAt, updatedAt, createdBy, dirty (for server‑side processing).

RoomDB (local, SQLite)
Tables mirror aggregates with FKs to team_id and event_id.
Sync fields: remote_id, updated_at, is_dirty, deleted (tombstone).
Conflict strategy: compare updated_at; merge non‑critical; guarded merges for attendance and results.

Architecture overview

UI: Compose/XML screens (Calendar, Event Detail, Attendance, Lineup).

ViewModel: state, intents, validation, coroutine scopes.

Repository: abstracts Room + Firestore, exposes Flows.

Sync: WorkManager jobs for push/pull; addSnapshotListener for realtime.

Auth/Security: Firebase Auth; Firestore Rules enforce role + team scope; consent gating for minors.

Notifications: FCM topics per team/role; results and schedule updates.

Functional requirements snapshot (from FR doc)

FR‑01 Training Session Management

FR‑02 Attendance Tracking

FR‑03 Team Selection / Formation Tool

FR‑04 Match Stats & Recordkeeping

FR‑05 Notifications & Alerts

FR‑06 Role‑Based Access Control

FR‑07 Player Profiles & Performance Stats

FR‑08 Calendar View

FR‑09 Offline Data Support & Sync

FR‑10 Authentication & SSO

FR‑11 Coach‑level content access

FR‑12 Public team pages

FR‑13 Administrative management
MVP (Phase 1): FR‑01–06, FR‑08–10.
Phase 2+: FR‑07, FR‑11–12, FR‑13, calendar sync, payments.

Non‑functional alignment

Offline‑first: Room first, Firestore sync.

Performance: local reads; indexed queries; background jobs.

Reliability: retries + backoff; idempotent upserts.

Security: rules per role; parent‑child scoping; minimal PII.

Maintainability: MVVM, modular packages, DI via Hilt.

Evidence

DDD document (uploaded).

Client presentation slides (uploaded).

Functional Requirements document (uploaded).

ERD/class diagram and C4 sketches to be added here when exported from Figma.