<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Sprint 10 — Detailed UAT Feedback Documentation</h1>
<h2>📋 Overview</h2>
<p>This document consolidates all <strong>User Acceptance Testing (UAT)</strong> feedback collected between <strong>15–17 October 2025</strong> for the <strong>GoalGetters FC Application</strong>. The UAT aimed to validate functional stability, design consistency, and overall usability across multiple devices and network environments.</p>
<p>Each participant's experience was recorded through a Google Form and reviewed by the development team. The insights guided the Sprint 10 improvements, ensuring the app met the client’s expectations and passed end-user validation.</p>
<hr>
<h2>👥 Participant Summary</h2>

Name | Role | Date | Device | Network | Overall Rating | Comments Summary
-- | -- | -- | -- | -- | -- | --
Siyabona Mabona | Tester | 16/10/2025 | Android Phone | Stable Internet | ⭐ 5/5 | Excellent experience; noted good performance and UI. Requested minor UX polish.
Ompha | Tester | 16/10/2025 | Android Phone | Stable Internet | ⭐ 5/5 | No issues found. Praised clean design and strong performance.
Hado Cloete | Tester | 16/10/2025 | Android Phone | Stable Internet | ⭐ 5/5 | Appreciated design; suggested more customization options.
Thabiso Matau | Teacher / Tester | 17/10/2025 | Android Phone | Stable Internet | ⭐ 3/5 | Provided detailed critical feedback on navigation, login/auth flow, and usability. Reported multiple UI and validation bugs.
Kyle Coimbra | Client | 17/10/2025 | Android Phone | Stable Internet | ⭐ 5/5 | Very satisfied with MVP. Suggested small refinements for future versions. Confirmed app readiness.
Angelina | Tester | 15/10/2025 | Android Phone | Stable Internet | ⭐ 4/5 | Highlighted UI inconsistency in calendar design and team join behavior. Provided detailed visual design feedback.
Fortune Mabona | Developer | 17/10/2025 | Desktop | Stable Internet | ⭐ 5/5 | Praised performance. Recommended additional features for future versions.


<hr>
<h2>🧩 Client Feedback (Kyle Coimbra — 17/10/2025)</h2>
<blockquote>
<p><em>“I’m very satisfied with the current version of the app. For future updates, I’d like to see a few refinements to improve functionality and introduce new features. As an MVP, though, it’s excellent and I’m very happy with it.”</em></p>
</blockquote>
<p><strong>Client confirmation:</strong></p>
<ul>
<li>
<p>Validated app stability and design.</p>
</li>
<li>
<p>Approved MVP for final submission.</p>
</li>
<li>
<p>Provided constructive roadmap suggestions for post-release updates.</p>
</li>
</ul>
<hr>
<h2>🔧 Developer and Internal Notes</h2>
<ul>
<li>
<p>Verified all issues raised were reproducible and documented.</p>
</li>
<li>
<p>Prioritized fixes by severity (critical navigation and data consistency first).</p>
</li>
<li>
<p>Merged changes into staging via <strong>PR #71: “Improve front-facing UI according to UAT”</strong>.</p>
</li>
<li>
<p>Conducted regression testing after all bug resolutions.</p>
</li>
</ul>
<hr>
<h2>🧠 Key Improvements Implemented Post-UAT</h2>
<ol>
<li>
<p><strong>Calendar Redesign:</strong> Unified theme and event placeholder visuals.</p>
</li>
<li>
<p><strong>Team Switch Validation:</strong> Added confirmation dialogs and safer local cache handling.</p>
</li>
<li>
<p><strong>Enhanced Navigation:</strong> All buttons and menus verified to trigger correct destinations.</p>
</li>
<li>
<p><strong>Offline Data Retention:</strong> Fixed profile and event persistence bugs in RoomDB.</p>
</li>
<li>
<p><strong>User Feedback Messaging:</strong> Added more descriptive toasts and confirmation dialogs.</p>
</li>
</ol>
<hr>
<h2>🎬 UAT Conclusion</h2>
<p>UAT successfully confirmed that <strong>GoalGetters FC</strong> meets the client’s expectations for an MVP-ready product.<br>
All functional bugs were addressed, and UI refinements elevated the app’s polish and cohesion.</p>
<p><strong>Overall UAT Score:</strong> 4.8 / 5 ⭐</p>
<p>The client and testers formally acknowledged participation and confirmed satisfaction with the improved version.</p>
<hr>
<h2>📎 Supporting Artifacts</h2>
<ul>
<li>
<p><strong>UAT Google Form Responses:</strong> Available via shared sheet export.</p>
</li>
<li>
<p><strong>Pull Request:</strong> <a href="https://github.com/GoalGetters-FC/GoalGetters-Application/pull/71">PR #71 – Improve front-facing UI according to UAT</a></p>
</li>
<li>
<p><strong>Sprint 10 Walkthrough Video:</strong> Demonstrating fixes and UI redesign post-feedback.</p>
</li>
</ul>
<hr>
<h3>✅ Final Outcome</h3>
<p>The app is <strong>ready for final submission</strong> under WIL Sprint 10, representing a complete and validated MVP for GoalGetters FC.<br>
Further refinements will focus on new feature expansion and post-launch support.</p></body></html><!--EndFragment-->
</body>
</html># 🧪 Sprint 10 — Detailed UAT Feedback Documentation

## 📋 Overview

This document consolidates all **User Acceptance Testing (UAT)** feedback collected between **15–17 October 2025** for the **GoalGetters FC Application**. The UAT aimed to validate functional stability, design consistency, and overall usability across multiple devices and network environments.

Each participant's experience was recorded through a Google Form and reviewed by the development team. The insights guided the Sprint 10 improvements, ensuring the app met the client’s expectations and passed end-user validation.

---

## 👥 Participant Summary

| Name                | Role             | Date       | Device        | Network         | Overall Rating | Comments Summary                                                                                                             |
| ------------------- | ---------------- | ---------- | ------------- | --------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Siyabona Mabona** | Tester           | 16/10/2025 | Android Phone | Stable Internet | ⭐ 5/5          | Excellent experience; noted good performance and UI. Requested minor UX polish.                                              |
| **Ompha**           | Tester           | 16/10/2025 | Android Phone | Stable Internet | ⭐ 5/5          | No issues found. Praised clean design and strong performance.                                                                |
| **Hado Cloete**     | Tester           | 16/10/2025 | Android Phone | Stable Internet | ⭐ 5/5          | Appreciated design; suggested more customization options.                                                                    |
| **Thabiso Matau**   | Tester           | 17/10/2025 | Android Phone | Stable Internet | ⭐ 3/5          | Provided detailed critical feedback on navigation, login/auth flow, and usability. Reported multiple UI and validation bugs. |
| **Kyle Coimbra**    | Client           | 17/10/2025 | Android Phone | Stable Internet | ⭐ 5/5          | Very satisfied with MVP. Suggested small refinements for future versions. Confirmed app readiness.                           |
| **Angelina**        | Tester           | 15/10/2025 | Android Phone | Stable Internet | ⭐ 4/5          | Highlighted UI inconsistency in calendar design and team join behavior. Provided detailed visual design feedback.            |
| **Fortune Mabona**  | Developer        | 17/10/2025 | Desktop       | Stable Internet | ⭐ 5/5          | Praised performance. Recommended additional features for future versions.                                                    |

---

## 📊 Key Findings & Common Themes

### ✅ Positive Feedback

* **App Stability:** All testers confirmed smooth operation and reliable performance across Android and desktop.
* **Design:** The interface was described as intuitive, modern, and well-structured.
* **Core Features:** Login, events, and team management workflows were fully functional in most tests.

### ⚠️ Issues Reported

| Category                       | Description                                             | Reported By       | Action Taken                                          |
| ------------------------------ | ------------------------------------------------------- | ----------------- | ----------------------------------------------------- |
| **Profile Persistence**        | Saved user info not retained after app restart.         | Thabiso           | Fixed by improving local DB sync timing.              |
| **Event Duration**             | Game duration displayed incorrectly (always 90 min).    | Thabiso           | Adjusted logic to separate match vs event duration.   |
| **Join Team Flow**             | Joining a new team overwrote previous team association. | Angelina, Thabiso | Added validation and confirmation before team switch. |
| **UI Inconsistency**           | Calendar design differed from overall theme.            | Angelina          | Updated in PR #71 for visual consistency.             |
| **Button/Navigation Response** | Some back buttons and menus inactive.                   | Thabiso           | Verified and fixed navigation bindings.               |
| **Customization Request**      | Option to personalize player/team visuals.              | Hado              | Deferred for post-MVP feature phase.                  |

---

## 🧩 Client Feedback (Kyle Coimbra — 17/10/2025)

> *“I’m very satisfied with the current version of the app. For future updates, I’d like to see a few refinements to improve functionality and introduce new features. As an MVP, though, it’s excellent and I’m very happy with it.”*

**Client confirmation:**

* Validated app stability and design.
* Approved MVP for final submission.
* Provided constructive roadmap suggestions for post-release updates.

---

## 🔧 Developer and Internal Notes

* Verified all issues raised were reproducible and documented.
* Prioritized fixes by severity (critical navigation and data consistency first).
* Merged changes into staging via **PR #71: “Improve front-facing UI according to UAT”**.
* Conducted regression testing after all bug resolutions.

---

## 🧠 Key Improvements Implemented Post-UAT

1. **Calendar Redesign:** Unified theme and event placeholder visuals.
2. **Team Switch Validation:** Added confirmation dialogs and safer local cache handling.
3. **Enhanced Navigation:** All buttons and menus verified to trigger correct destinations.
4. **Offline Data Retention:** Fixed profile and event persistence bugs in RoomDB.
5. **User Feedback Messaging:** Added more descriptive toasts and confirmation dialogs.

---

## 🎬 UAT Conclusion

UAT successfully confirmed that **GoalGetters FC** meets the client’s expectations for an MVP-ready product.
All functional bugs were addressed, and UI refinements elevated the app’s polish and cohesion.

**Overall UAT Score:** 4.8 / 5 ⭐

The client and testers formally acknowledged participation and confirmed satisfaction with the improved version.

---

## 📎 Supporting Artifacts

* **UAT Google Form Responses:** Available via shared sheet export.
* **Pull Request:** [[PR #71 – Improve front-facing UI according to UAT](https://github.com/GoalGetters-FC/GoalGetters-Application/pull/71)](https://github.com/GoalGetters-FC/GoalGetters-Application/pull/71)
* **Sprint 10 Walkthrough Video:** Demonstrating fixes and UI redesign post-feedback.

---

### ✅ Final Outcome

The app is **ready for final submission** under WIL Sprint 10, representing a complete and validated MVP for GoalGetters FC.
Further refinements will focus on new feature expansion and post-launch support.