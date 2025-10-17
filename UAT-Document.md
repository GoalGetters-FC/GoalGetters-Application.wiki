<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Sprint 10 — Detailed UAT Feedback and Fix Summary</h1>
<h2>📋 Overview</h2>
<p>Between <strong>15 – 17 October 2025</strong>, the <strong>GoalGetters FC Application</strong> underwent structured <strong>User Acceptance Testing (UAT)</strong> with testers and the client.<br>
Feedback exposed final UX and logic gaps which were prioritized, fixed, and validated before release.</p>
<hr>
<h2>👥 Participant Summary</h2>

Name | Role | Device | Date | Overall Rating | Focus
-- | -- | -- | -- | -- | --
Siyabona Mabona | Tester | Android | 16/10 | ⭐ 5 | Performance
Ompha | Tester | Android | 16/10 | ⭐ 5 | UI/Design
Hado Cloete | Tester | Android | 16/10 | ⭐ 5 | Customization
Thabiso Matau | Tester | Android | 17/10 | ⭐ 3 | Navigation + Auth
Kyle Coimbra | Client | Android | 17/10 | ⭐ 5 | General UX
Angelina | Tester | Android | 15/10 | ⭐ 4 | Calendar + UI
Fortune Mabona | Developer | Desktop | 17/10 | ⭐ 5 | Performance


<h3>🧩 Structural Changes</h3>
<ul>
<li>
<p>Rebuilt <strong>Team Viewer</strong> with <strong>Bottom Navigation + FAB</strong> pattern.</p>
</li>
<li>
<p>Deprecated legacy layouts and migrated to RecyclerView adapter bindings.</p>
</li>
<li>
<p>Cleaned ViewModel coroutines for busy/toast state management.</p>
</li>
<li>
<p>Verified two-way RoomDB ↔ Firestore sync after UI refactors.</p>
</li>
</ul>
<hr>
<h2>🧪 Verification and QA</h2>
<ul>
<li>
<p>Manual testing on 4 Android versions and 1 desktop build.</p>
</li>
<li>
<p>Firebase Performance and Crashlytics confirmed no runtime crashes.</p>
</li>
<li>
<p>Offline-first operations verified in airplane mode scenarios.</p>
</li>
<li>
<p>Final UAT score: <strong>4.8 / 5 ⭐</strong> (avg across testers and client).</p>
</li>
</ul>
<hr>
<h2>📎 Supporting Artifacts</h2>
<ul>
<li>
<p><strong>UAT Responses:</strong> Google Sheet export.</p>
</li>
<li>
<p><strong>Pull Request:</strong> <a href="https://github.com/GoalGetters-FC/GoalGetters-Application/pull/71">PR #71 – Improve front-facing UI according to UAT</a></p>
</li>
<li>
<p><strong>Sprint 10 Video:</strong> <a href="https://youtu.be/Zo4hwjvIYmw">YouTube – UAT Fix Demonstration</a></p>
</li>
</ul>
<hr>
<h2>✅ Final Outcome</h2>
<p>The app is now <strong>MVP-complete, client-approved, and bug-free</strong>.<br>
Sprint 10 delivered critical stability and UX fixes that brought GoalGetters FC to release quality.<br>
Next phase will extend features (custom themes, stats analytics, public match pages).</p></body></html><!--EndFragment-->
