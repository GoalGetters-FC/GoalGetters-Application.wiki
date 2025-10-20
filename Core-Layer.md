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

## 👥 Role-Based Access (RBA)

| File | Description |
|-------|--------------|
| `RoleAccess` | Defines permission checks for UI and data-level restrictions. Coaches can **edit**, all others are **view-only**. |

**Example:**
```kotlin
if (RoleAccess.canEdit(user.role)) {
    Button { Text("Edit") }
} else {
    Text("View Only")
}
```

Used across UI and logic layers to conditionally enable editing or management features.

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

