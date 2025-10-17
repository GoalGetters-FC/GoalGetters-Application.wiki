<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏁 Sprint 10 — User Acceptance Testing (UAT) &amp; Final Refinement</h1>
<h2>🎯 Objective</h2>
<p>The goal of <strong>Sprint 10</strong> was to conduct comprehensive <strong>User Acceptance Testing (UAT)</strong> to validate the GoalGetters app's readiness for release. The sprint focused on obtaining real-world feedback from users, identifying and resolving final issues, and refining the user experience across all key modules.</p>
<p>This marked the transition from a Minimum Viable Product (MVP) to a stable, feature-complete version of the app suitable for client delivery and assessment.</p>
<hr>
<h2>🔊 UAT Execution Overview</h2>
<p>The testing process involved structured and unstructured feedback from both <strong>testers</strong> and <strong>client representatives</strong>. A Google Form was distributed to participants, covering functional and usability ratings across five main areas:</p>
<ul>
<li>
<p>Login and Authentication</p>
</li>
<li>
<p>Calendar and Events</p>
</li>
<li>
<p>Navigation</p>
</li>
<li>
<p>Team Management</p>
</li>
<li>
<p>Player Management</p>
</li>
</ul>
<h3>Participants</h3>

Name | Role | Device | Date | Network
-- | -- | -- | -- | --
Dean Gibson | Developer | Desktop | 16/10/2025 | Stable Internet
Siyabona Mabona | Tester | Android Phone | 16/10/2025 | Stable Internet
Ompha | Tester | Android Phone | 16/10/2025 | Stable Internet
Hado | Tester | Android Phone | 16/10/2025 | Stable Internet
Thabiso | Teacher | Android Phone | 17/10/2025 | Stable Internet
Kyle Coimbra | Client | Android Phone | 17/10/2025 | Stable Internet
Angelina | Tester | Android Phone | 15/10/2025 | Stable Internet
Fortune Mabona | Developer | Desktop | 17/10/2025 | Stable Internet


<h3>General Findings</h3>
<p>Average module ratings ranged between <strong>4.6 and 5/5</strong>, showing strong app stability and usability across devices. Most testers highlighted the intuitive interface and seamless navigation. A few minor UX adjustments and bug fixes were suggested, mainly related to layout spacing, consistency, and user prompts.</p>
<hr>
<h2>🔧 Actions Taken Based on Feedback</h2>
<h3>🔄 UI/UX Enhancements</h3>
<ul>
<li>
<p>Redesigned <strong>Calendar screen</strong> to introduce a unified visual hierarchy with lighter and darker theme options.</p>
</li>
<li>
<p>Implemented <strong>FAB-based event creation</strong> flow to align with Android design conventions.</p>
</li>
<li>
<p>Improved <strong>empty state messages</strong> for user clarity (e.g., <em>“Time to polish your boots”</em> message for days without events).</p>
</li>
<li>
<p>Adjusted typography, color palette, and spacing to ensure cohesive app styling.</p>
</li>
</ul>
<h3>🛠️ Structural &amp; Functional Fixes</h3>
<ul>
<li>
<p>Rebuilt <strong>Team Viewer</strong> screen with a <strong>bottom navigation bar</strong> and <strong>floating action button</strong>, improving accessibility and reducing clutter.</p>
</li>
<li>
<p>Added <strong>direct navigation</strong> from team list items to detailed team views.</p>
</li>
<li>
<p>Removed legacy screens for team creation and joining (now replaced with bottom sheets).</p>
</li>
<li>
<p>Fixed inconsistencies in the synchronization logic between RoomDB and Firestore.</p>
</li>
</ul>
<h3>🔍 Quality Assurance</h3>
<ul>
<li>
<p>Verified all UAT feedback fixes across multiple devices and screen sizes.</p>
</li>
<li>
<p>Confirmed offline-first functionality (RoomDB local persistence) remained stable after UI changes.</p>
</li>
<li>
<p>Conducted a final pass on <strong>Firebase performance metrics</strong> and trace logging.</p>
</li>
</ul>
<hr>
<h2>📊 Merge Summary &amp; GitHub Integration</h2>
<p>All feedback-driven improvements were merged via PR <strong>#71: <em>"Improve front-facing UI according to UAT"</em></strong>.</p>
<h3>Highlights from PR #71</h3>
<p><strong>New Features:</strong></p>
<ul>
<li>
<p>Added team item click listeners to open details.</p>
</li>
<li>
<p>Integrated redesigned calendar view.</p>
</li>
</ul>
<p><strong>Bug Fixes:</strong></p>
<ul>
<li>
<p>Corrected event spacing, colors, and placeholder messaging.</p>
</li>
<li>
<p>Stabilized navigation between activities.</p>
</li>
</ul>
<p><strong>Style Improvements:</strong></p>
<ul>
<li>
<p>Unified color theming and typography.</p>
</li>
<li>
<p>Refined date input placeholders.</p>
</li>
</ul>
<p><strong>Code Maintenance:</strong></p>
<ul>
<li>
<p>Removed redundant layouts and XML bindings.</p>
</li>
<li>
<p>Simplified data adapter interactions and lifecycle observers.</p>
</li>
</ul>
<hr>
<h2>🛡️ Outcomes</h2>
<p>By the end of Sprint 10, the GoalGetters application achieved:</p>
<ul>
<li>
<p><strong>Full UAT completion</strong> with positive feedback from testers and clients.</p>
</li>
<li>
<p><strong>Bug-free deployment</strong> verified across devices.</p>
</li>
<li>
<p><strong>Clean, cohesive design</strong> matching the club brand identity.</p>
</li>
<li>
<p><strong>Stable synchronization</strong> between offline (RoomDB) and online (Firestore) data layers.</p>
</li>
</ul>
<p>The MVP is now finalized and ready for submission.</p>
<hr>
<h2>💎 Deliverables</h2>
<ul>
<li>
<p><strong>GitHub Repository:</strong> <a href="https://github.com/Deano-Gibson/GoalGetters-Application">GoalGetters-Application</a></p>
</li>
<li>
<p><strong>UAT Feedback Sheet:</strong> Google Form responses compiled into Excel format.</p>
</li>
<li>
<p><strong>Sprint 10 Video:</strong> 10-minute walkthrough showing updates, design refinements, and bug fixes.</p>
</li>
</ul>
<hr>
<h2>👤 Final Notes for Submission Video</h2>
<p>When recording your Sprint 10 submission:</p>
<ol>
<li>
<p><strong>Start</strong> by showing the Google Form results and summarizing tester feedback.</p>
</li>
<li>
<p><strong>Demonstrate</strong> key improvements: calendar redesign, team viewer layout, and smoother navigation.</p>
</li>
<li>
<p><strong>Highlight</strong> commit/PR references (e.g., PR #71) to show traceability.</p>
</li>
<li>
<p><strong>Explain</strong> how feedback translated into tangible UI and stability enhancements.</p>
</li>
<li>
<p><strong>Conclude</strong> with a stable demo showing synchronization, event creation, and role-based views.</p>
</li>
</ol>
<hr>
<h2>🏆 Summary</h2>
<p>Sprint 10 successfully concluded the UAT phase, resolving the last feedback points and elevating the user experience to production-level quality. The app is now feature-complete, client-approved, and ready for final handover.</p></body></html><!--EndFragment-->
</body>
</html># 🏁 Sprint 10 — User Acceptance Testing (UAT) & Final Refinement

## 🎯 Objective

The goal of **Sprint 10** was to conduct comprehensive **User Acceptance Testing (UAT)** to validate the GoalGetters app's readiness for release. The sprint focused on obtaining real-world feedback from users, identifying and resolving final issues, and refining the user experience across all key modules.

This marked the transition from a Minimum Viable Product (MVP) to a stable, feature-complete version of the app suitable for client delivery and assessment.

---

## 🔊 UAT Execution Overview

The testing process involved structured and unstructured feedback from both **testers** and **client representatives**. A Google Form was distributed to participants, covering functional and usability ratings across five main areas:

* Login and Authentication
* Calendar and Events
* Navigation
* Team Management
* Player Management

### Participants

| Name            | Role      | Device        | Date       | Network         |
| --------------- | --------- | ------------- | ---------- | --------------- |
| Dean Gibson     | Developer | Desktop       | 16/10/2025 | Stable Internet |
| Siyabona Mabona | Tester    | Android Phone | 16/10/2025 | Stable Internet |
| Ompha           | Tester    | Android Phone | 16/10/2025 | Stable Internet |
| Hado            | Tester    | Android Phone | 16/10/2025 | Stable Internet |
| Thabiso         | Teacher   | Android Phone | 17/10/2025 | Stable Internet |
| Kyle Coimbra    | Client    | Android Phone | 17/10/2025 | Stable Internet |
| Angelina        | Tester    | Android Phone | 15/10/2025 | Stable Internet |
| Fortune Mabona  | Developer | Desktop       | 17/10/2025 | Stable Internet |

### General Findings

Average module ratings ranged between **4.6 and 5/5**, showing strong app stability and usability across devices. Most testers highlighted the intuitive interface and seamless navigation. A few minor UX adjustments and bug fixes were suggested, mainly related to layout spacing, consistency, and user prompts.

---

## 🔧 Actions Taken Based on Feedback

### 🔄 UI/UX Enhancements

* Redesigned **Calendar screen** to introduce a unified visual hierarchy with lighter and darker theme options.
* Implemented **FAB-based event creation** flow to align with Android design conventions.
* Improved **empty state messages** for user clarity (e.g., *“Time to polish your boots”* message for days without events).
* Adjusted typography, color palette, and spacing to ensure cohesive app styling.

### 🛠️ Structural & Functional Fixes

* Rebuilt **Team Viewer** screen with a **bottom navigation bar** and **floating action button**, improving accessibility and reducing clutter.
* Added **direct navigation** from team list items to detailed team views.
* Removed legacy screens for team creation and joining (now replaced with bottom sheets).
* Fixed inconsistencies in the synchronization logic between RoomDB and Firestore.

### 🔍 Quality Assurance

* Verified all UAT feedback fixes across multiple devices and screen sizes.
* Confirmed offline-first functionality (RoomDB local persistence) remained stable after UI changes.
* Conducted a final pass on **Firebase performance metrics** and trace logging.

---

## 📊 Merge Summary & GitHub Integration

All feedback-driven improvements were merged via PR **#71: *"Improve front-facing UI according to UAT"***.

### Highlights from PR #71

**New Features:**

* Added team item click listeners to open details.
* Integrated redesigned calendar view.

**Bug Fixes:**

* Corrected event spacing, colors, and placeholder messaging.
* Stabilized navigation between activities.

**Style Improvements:**

* Unified color theming and typography.
* Refined date input placeholders.

**Code Maintenance:**

* Removed redundant layouts and XML bindings.
* Simplified data adapter interactions and lifecycle observers.

---

## 🛡️ Outcomes

By the end of Sprint 10, the GoalGetters application achieved:

* **Full UAT completion** with positive feedback from testers and clients.
* **Bug-free deployment** verified across devices.
* **Clean, cohesive design** matching the club brand identity.
* **Stable synchronization** between offline (RoomDB) and online (Firestore) data layers.

The MVP is now finalized and ready for submission.

---

## 💎 Deliverables

* **GitHub Repository:** [[GoalGetters-Application](https://github.com/Deano-Gibson/GoalGetters-Application)](https://github.com/Deano-Gibson/GoalGetters-Application)
* **UAT Feedback Sheet:** Google Form responses compiled into Excel format.
* **Sprint 10 Video:** 10-minute walkthrough showing updates, design refinements, and bug fixes.

---

## 👤 Final Notes for Submission Video

When recording your Sprint 10 submission:

1. **Start** by showing the Google Form results and summarizing tester feedback.
2. **Demonstrate** key improvements: calendar redesign, team viewer layout, and smoother navigation.
3. **Highlight** commit/PR references (e.g., PR #71) to show traceability.
4. **Explain** how feedback translated into tangible UI and stability enhancements.
5. **Conclude** with a stable demo showing synchronization, event creation, and role-based views.

---

## 🏆 Summary

Sprint 10 successfully concluded the UAT phase, resolving the last feedback points and elevating the user experience to production-level quality. The app is now feature-complete, client-approved, and ready for final handover.