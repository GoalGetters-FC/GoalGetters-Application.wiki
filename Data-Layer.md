<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📦 Data Layer — System Architecture Overview</h1>
<p>The <strong>data</strong> package in the GoalGetters app forms the backbone of persistence, synchronization, and repository abstraction. It bridges local RoomDB storage with Firebase Firestore, ensuring an offline-first experience.</p>
<hr>
<h2>🗂 Folder Structure</h2>

Directory | Purpose
-- | --
di/ | Dependency injection modules that bind repositories, DAOs, and Firestore sources via Hilt.
local/ | Handles RoomDB entities, DAOs, converters, migrations, and database setup.
model/ | Defines all domain models (entities) and their shared base classes.
remote/ | Contains Firestore data sources and utilities for online operations.
repository/ | Combines local and remote sources into unified CRUD repositories with sync logic.
mappers/ | Maps database and network models (e.g., roster merging, status conversions).


<hr>
<h2>🧱 Local Layer (RoomDB)</h2>
<p><strong>Components:</strong></p>
<ul>
<li>
<p><code inline="">dao/</code> → Defines data access interfaces for entities (e.g., <code inline="">UserDao</code>, <code inline="">TeamDao</code>).</p>
</li>
<li>
<p><code inline="">entity/</code> → Local tables and relationships.</p>
</li>
<li>
<p><code inline="">converters/</code> → Type converters for Room (UUIDs, enums, dates, lineup spots).</p>
</li>
<li>
<p><code inline="">AppDatabase</code> → Central database class including all DAOs.</p>
</li>
<li>
<p><code inline="">migrations/</code> → Handles schema evolution and backward compatibility.</p>
</li>
</ul>
<p><strong>Purpose:</strong> Allows full offline operation. All CRUD writes go to RoomDB first.</p>
<hr>
<h2>☁️ Remote Layer (Firestore)</h2>
<p><strong>Components:</strong></p>
<ul>
<li>
<p><code inline="">firestore/</code> → Individual collections (<code inline="">UserFirestore</code>, <code inline="">TeamFirestore</code>, etc.) handle online reads/writes.</p>
</li>
<li>
<p><code inline="">FirestorePathProvider</code> → Centralized collection/document path management.</p>
</li>
</ul>
<p><strong>Purpose:</strong> Provides the remote data source for synchronization and real-time updates.</p>
<hr>
<h2>🔄 Repository Layer</h2>
<p>Each entity type (User, Team, Event, etc.) has:</p>
<ul>
<li>
<p><strong>OfflineRepository</strong> → Handles RoomDB operations.</p>
</li>
<li>
<p><strong>OnlineRepository</strong> → Handles Firestore operations.</p>
</li>
<li>
<p><strong>CombinedRepository</strong> → Merges both; manages sync direction and conflict resolution.</p>
</li>
</ul>
<p><strong>Example:</strong><br>
<code inline="">CombinedUserRepository</code> merges local and online data, syncing via <code inline="">SyncManager</code>.</p>
<hr>
<h2>🧩 Dependency Injection (DI)</h2>
<p>Each repository, DAO, and Firestore source is provided through modules in <code inline="">/data/di</code>.</p>
<ul>
<li>
<p>Ensures clean separation between layers.</p>
</li>
<li>
<p>Simplifies testability and reuse.</p>
</li>
</ul>
<hr>
<h2>🔁 Mappers</h2>
<p><code inline="">mappers/</code> includes helper classes like <code inline="">RosterMapper</code> to transform or merge complex data structures.<br>
These are used when combining entities from multiple sources (e.g., users + attendance).</p>
<hr>
<h2>✅ Summary</h2>
<ul>
<li>
<p><strong>Offline-first:</strong> Local RoomDB is primary, Firestore syncs changes.</p>
</li>
<li>
<p><strong>Layered design:</strong> Data layer separates persistence, mapping, and DI cleanly.</p>
</li>
<li>
<p><strong>Extensible:</strong> New entities can be added by defining model → DAO → Firestore → Repository.</p>
</li>
</ul>
<p>This structure enables reliable sync, modularity, and maintainability across the app’s architecture.</p></body></html><!--EndFragment-->
</body>
</html>