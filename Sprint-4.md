🧱 Sprint 4 — Repo Setup, CI/CD, First Components

Submission: 8 Aug 2025
Source: Sprint 4 PDF (uploaded)

Repositories and Organisation

Org: github.com/GoalGetters-FC

Primary app: GoalGetters-Application (Android)

Docs/FAQ site: GoalGetters-Confluence (static site routed via client DNS)

Why an organisation
Single ownership transfer at handover; centralised access control; clearer repo boundaries.

GitHub Actions (CI/CD)

Runs to date: 264 workflows, ~731 VM minutes.

Caching: Gradle caches to reduce build times.

Secrets: Sensitive files excluded from VCS. google-services.json stored Base64 in Secrets and restored at runtime.

Workflows

android-build.yml
Triggers on main, staging, topic/**, rollback/**, debug/** pushes and PRs.
Steps: checkout → JDK 17 → cache Gradle → chmod +x gradlew → restore google-services.json from secret → assembleDebug.

android-tests.yml
Same triggers.
Steps: checkout → JDK 17 → cache Gradle → restore google-services.json → ./gradlew test.

vcs-conventional-branches.yml
Enforces branch naming: main, staging, or topic/<lower>, rollback/<lower>, debug/<lower>. Fails on invalid names to keep CLI‑friendly history.

Contributions (Sprint 4)

Matt
Org and repos created. Android scaffold. CI/CD architected and fixed build failures with Secrets. Enabled Firebase Analytics + Crashlytics. Supported offline DB.

Dean
DTO models unified. DAO → Repository → ViewModel pipeline for core entities (team, user, broadcasts). Hilt DI setup. Configured client DNS for Confluence site.

Fortune
Built static FAQ site and initial help content.

Musa
Frontend prototype and skeleton UI to validate design.

Challenges → Resolutions

Pacing across large scope → Adopted Linear for realistic short‑term targets.

Aligning app to client vision → Frequent feedback loops, adjusted field management approach.

CI failures due to missing local secrets → Base64 secrets + restore step in workflows.

Sprint Retrospective

Went well

CI/CD functional within 48 hours of kick‑off.

Clear roles enabled parallel work.

CI surfaced blockers quickly.

RoomDB ↔ Firestore sync validated as feasible.

Initial UI path confirmed.

Improve next

Add unit tests to give CI real value.

Encourage steadier commits across team.

Tighter FE/BE coordination.

Feature Previews

Confluence site pages.

App scaffolding and initial screens.
(Add screenshots under Evidence.)

Evidence

Org and repos URLs.

Actions runs page and workflow YAMLs.

Screenshots of CI runs and feature previews.