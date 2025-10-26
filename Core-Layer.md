# ⚙️ Core Layer — Sync, Use Cases, and Access Control

The **core** package provides app-wide utilities and background logic that powers synchronization, access control, and reusable operations across modules.

---

## 🔄 Sync System

### Files
| File | Description |
|-------|--------------|
| `SyncWorker` | Executes background sync tasks through WorkManager. Handles retries and logs via `Clogger`. |
| `SyncScheduler` | Registers both periodic (15 min) and one-time sync jobs. Ensures immediate and recurring updates. |
| `SyncManager` | Central orchestrator that triggers sync operations across repositories (user, team, event, etc.). Uses parallel coroutines for performance. |
| `SyncHelper` | UI-facing helper used by ViewModels for manual syncs (e.g., pull-to-refresh actions). |

**Flow Summary:**  
`SyncScheduler` → schedules → `SyncWorker` → calls → `SyncManager` → runs all repository syncs → UI can also call `SyncHelper.refresh()` manually.

---

## 🧩 Use Cases

| File | Description |
|-------|--------------|
| `ResetAndRehydrate` | Handles full state resets, often used when signing out or switching teams. It clears cached Room data, reinitializes repositories, and rehydrates essential configs. |

**Purpose:** Provides high-level reusable logic that spans multiple repositories and modules, ensuring data integrity during resets.

---

## 👥 Role-Based Access Control (RBAC)

Because the application follows a coach-first design, certain features and actions are restricted to users with coach-level privileges. Non-coach users (e.g., players or general members) have read-only access throughout the application, except for the ability to update their own personal profiles.

This behavior is implemented through data binding and an authorization-aware adapter that works with the `AuthorizationService`. The adapter continuously observes changes in the underlying user data collection and the currently authenticated user through an intermediary view model. When a change occurs, such as switching teams or updating user roles, the adapter evaluates whether the authenticated user has coach-level privileges within the active team context. Based on this evaluation, UI elements that trigger create, update, or delete (CRUD) actions are automatically shown or hidden.

In other words, the interface dynamically adapts to the user’s role:

- Coaches see full functionality (e.g., add, edit, delete buttons).
- Non-coaches see only view-only screens, with restricted actions removed from the interface.

This approach ensures both security, by enforcing access control at the UI layer, and usability, by preventing users from seeing actions they cannot perform.

<img width="1289" height="720" alt="image" src="https://github.com/user-attachments/assets/c34e4399-e328-4e27-b4a3-12a4b942bcaf" />

| File | Description |
|-------|--------------|
| `AuthorizedAccessUtil` | Defines permission checks for UI and data-level restrictions. Coaches can **edit**, all others are **view-only**. |
| `AuthorizationService` | Context-aware service that compositely pulls data from the user repository and authentication service to query the role of the currently authenticated user linked to the currently active user in the current team. |

**Example:**

``` kt
// AuthorizedAccessUtil (manual)
if (AuthorizedAccessUtil.canEdit(user.role)) {
    Button { Text("Edit") }
} else {
    Text("View Only")
}

// AuthorizationService (dynamic)
if (authorizationService.isCurrentUserElevated()) {
    Button { Text("Edit") }
} else {
    Text("View Only")
}
```

Used across UI and logic layers to conditionally enable editing or management features.

---

## Firebase Crashlytics and Android Logcat synchronisation

Clogger serves as a unified, fault-tolerant logging utility responsible for synchronizing diagnostic data between the local Android Logcat and Firebase Crashlytics services. Its design ensures application logs are consistently captured across environments, even when remote telemetry initialization fails.

<img width="1280" height="720" alt="mermaid-diagram-2025-10-26-152221" src="https://github.com/user-attachments/assets/c76b67bc-74bb-4abd-9374-a017661b9e57" />


---

## 🧰 DevClass Utility

| File | Description |
|-------|--------------|
| `DevClass` | Provides developer-centric toggles, flags, or build-time utilities for internal testing. Commonly used for debug configurations, mock toggles, and log overrides. |

**Purpose:** Keeps development helpers isolated from production logic while ensuring clean builds.

---

## ✅ Summary
- **Sync:** Manages online/offline data consistency automatically and manually.
- **Use Cases:** Encapsulate complex, reusable app workflows.
- **RoleAccess:** Centralized role-based visibility and permission logic.
- **DevClass:** Developer utilities for testing and debugging.

Together, these ensure stable background operations, clear access control, and maintainable development practices.

