# Notiz system architecture: Android and Parse Server

Source review: 2026-10-10. [Context](PROJECT_CONTEXT.md) · [Data model](DATA_MODEL.md) · [Sync protocol](SYNC.md)

This guide describes the implemented architecture, not a proposed redesign. Android and Cloud Code responsibilities are source-verified; the Pi host is maintainer-confirmed and deployment details are explicitly qualified.

## Contents

- [Architecture classification: MVVM](#architecture-classification)
- [System components and connection](#system-components-and-connection)
- [Android layer responsibilities](#android-layer-responsibilities)
- [Startup and composition](#android-startup-and-composition)
- [Frontend–backend contract](#frontendbackend-contract)
- [Backend internal architecture](#backend-internal-architecture)
- [End-to-end data flows](#end-to-end-data-flows)
- [Consistency and failure boundaries](#consistency-and-failure-boundaries)
- [Where changes belong](#where-an-architecture-change-must-be-implemented)

## Architecture classification

**Android follows MVVM (Model–View–ViewModel), with repositories, reactive state and offline-first persistence.** The complete system is a client–server application with asynchronous synchronization. The backend is a Parse Server application extended with JavaScript Cloud Functions, lifecycle hooks and background jobs.

These labels describe different levels of the system:

| Level | Pattern in this project | Evidence |
|---|---|---|
| Android presentation | MVVM with state flowing to the UI and events flowing to ViewModels | Compose screens collect `uiState`; ViewModels expose `StateFlow` and action methods |
| Android data access | Repository pattern | `NoteRepository` and `AuthRepository` separate callers from concrete persistence/authentication implementations |
| Android persistence/sync | Offline-first local database plus persistent outbox | Note editing saves to Room; SQLite triggers queue cloud-owned changes; workers transfer them later |
| Application organization | Layered packages in one Android Gradle module | `ui`, `domain`, `data`, `di`, `navigation`; `settings.gradle.kts` includes `:app` |
| Backend | Parse platform services plus custom functions/hooks/jobs | `Parse.Cloud.define`, object/file lifecycle hooks, `Parse.Cloud.job` |
| Whole system | Client–server with eventual synchronization between devices | Clients exchange data with Parse over HTTPS, then apply changes locally |

### Why MVVM rather than MVC?

In this implementation, a screen renders ViewModel state and calls ViewModel methods for user actions. The ViewModel combines repository data with selection, search, preferences and loading/error state. Data changes return through observable flows. The Activity mainly hosts UI and lifecycle integration; it is not the central controller managing all screen data.

Concrete example: [HomeScreen](../app/src/main/java/app/naz/notiz/ui/home/HomeScreen.kt) uses `viewModel.uiState.collectAsStateWithLifecycle()` and calls actions such as `setSection` and `selectLabel`. [HomeViewModel](../app/src/main/java/app/naz/notiz/ui/home/HomeViewModel.kt) combines notes, labels, preferences, session and sync status into `HomeUiState`.

| MVVM role | Notiz implementation | Responsibility |
|---|---|---|
| View | `HomeScreen`, `EditorScreen`, `AccountScreen`, Compose components | Render state, collect input, display messages and navigation effects |
| ViewModel | `HomeViewModel`, `EditorViewModel`, `AccountViewModel` | Prepare UI state, coordinate actions, launch coroutines and invoke repositories/services |
| Model | Domain models, repository implementations, Room data and remote services | Represent content and implement storage, authentication and synchronization rules |

The Model is more than `Note.kt`, and a Room entity is not itself a ViewModel. The `domain/` directory holds models and interfaces, but this is **not strict Clean Architecture**: there is no separate use-case layer or independently built domain module. ViewModels directly use concrete media/preferences/backup services, and `SyncManager` references a diagnostics type from `data`. Those are actual dependencies to account for when changing the design.

```mermaid
flowchart LR
    User[User] -->|tap or type| View[Compose View]
    View -->|action method| VM[ViewModel]
    VM -->|read or mutate| Repo[Repository and services]
    Repo -->|persist| Model[(Room and private files)]
    Model -->|observable data| Repo
    Repo -->|Flow of domain models| VM
    VM -->|StateFlow of UI state| View
```

This is runtime event/data flow. Compile-time dependencies are supplied through Hilt interfaces where available; not every arrow represents a direct class dependency.

## System components and connection

```mermaid
flowchart TB
    subgraph Android[Android device]
        Screens[Compose screens] -->|actions| VMs[ViewModels]
        VMs --> Notes[OfflineNoteRepository]
        Notes <-->|read and write| Room[(Room database)]
        Room -->|outbox observation| Coordinator[AutomaticSyncCoordinator]
        Coordinator --> Work[WorkManager and SyncWorker]
        Work --> Engine[ParseSyncEngine]
        Engine <-->|queue, revisions and cursors| Room
        Engine <-->|read and store media| LocalFiles[Private app files]
        VMs --> Auth[ParseAuthRepository]
        VMs --> Settings[DataStore and local services]
        Auth --> SDK[Parse Android SDK]
        Engine --> SDK
        Email[EmailVerificationService] --> HTTP[Direct HTTP request]
    end
    SDK -->|HTTPS requests with app identity and session| Endpoint[notiz.mrfirebase.dev/parse/]
    HTTP -->|HTTPS verification request| Endpoint
    Endpoint --> Ingress[Network ingress and TLS routing: details unverified]
    subgraph Pi[Local Pi-based server]
        Ingress --> Parse[Parse Server runtime]
        Parse --> Builtin[Built-in auth, queries and file APIs]
        Parse --> Cloud[Custom Cloud Functions and hooks]
        Builtin --> DB[(Database)]
        Cloud --> DB
        Builtin --> Adapter[File storage adapter]
        Adapter --> Blobs[(Attachment storage)]
        Scheduler[Deployment scheduler: configuration unverified] -->|invoke retryAccountDeletion| Cloud
    end
```

The Pi host is confirmed by the maintainer. Database and file storage boxes describe required responsibilities; they do not establish which processes or volumes run on the Pi. Schema tooling targets MongoDB, but its deployed topology, file adapter, ingress and scheduler still require [server inspection](PI_DEPLOYMENT.md). A domain name alone does not reveal a reverse proxy or tunnel product.

Two devices each have their own Room database, files and queue. They synchronize through Parse; they do not communicate directly with one another. No LiveQuery/WebSocket subscription is used in the inspected sync path: automatic work uses scheduled requests and incremental pulls.

## Android layer responsibilities

| Package/component | What it does | Depends on |
|---|---|---|
| `ui/` | Screens, state holders, input and presentation logic | ViewModels, domain interfaces and selected local services |
| `domain/model/` | Note/document/account/sync types and account policy | Kotlin types and model rules |
| `domain/repository/` | Contracts used by callers | Domain models and flow APIs; current diagnostics exception noted above |
| `data/repository/` | Account-aware note mutations and entity conversion | DAO, database, auth session, storage/sync helpers |
| `data/local/` | Room entities, relations, SQL queries, labels | SQLite through Room |
| `data/remote/` | Parse authentication/configuration and email verification | Parse SDK and HTTP |
| `data/sync/` | Scheduling, outbox transfer, revisions, media, remote application | Room, WorkManager, Parse and private storage |
| `data/storage/`, `data/backup/` | Media files and explicit ZIP backup/import | Android storage APIs and database |
| `data/settings/` | User preferences | DataStore |
| `di/` | Dependency bindings, database creation/migrations/triggers | Hilt and concrete implementations |
| `navigation/` | Home/editor/account/privacy routes | Compose Navigation and ViewModels |

The local database is the persistent source read by note screens. The editor also holds in-progress UI state before its debounced save. The server is authoritative for accepted cloud revisions and cross-device exchange. These are different responsibilities; a locally visible edit need not already exist on the server.

## Android startup and composition

[NotizApplication](../app/src/main/java/app/naz/notiz/NotizApplication.kt) validates resource configuration, initializes Parse and assigns the injected sync engine to `SyncRuntime`. [MainActivity](../app/src/main/java/app/naz/notiz/MainActivity.kt) hosts Compose and informs the sync manager about foreground visibility. [NotizNavHost](../app/src/main/java/app/naz/notiz/navigation/NotizNavHost.kt) defines home, editor, account and privacy routes; editor navigation carries `noteId`.

[AppModule](../app/src/main/java/app/naz/notiz/di/AppModule.kt) binds `NoteRepository` to `OfflineNoteRepository`, `AuthRepository` to `ParseAuthRepository`, and `SyncManager` to `WorkManagerSyncManager`. It creates `notiz.db`, installs explicit migrations and sync triggers, and provides the `notiz_settings` preferences store.

## Editing and persistence

Screens delegate editing to ViewModels. [EditorViewModel](../app/src/main/java/app/naz/notiz/ui/editor/EditorViewModel.kt) debounces ordinary saves by 500 ms, serializes persistence with a mutex and exposes explicit save/close paths. [OfflineNoteRepository](../app/src/main/java/app/naz/notiz/data/repository/OfflineNoteRepository.kt) converts domain document blocks to rows and checks accessibility against the current account. Room flows update the UI; network success is not required for local editing.

SQLite triggers queue cloud-owned note/label changes. Child-block mutation paths must also update their parent note so changes enter the queue. Adding a new editor feature therefore requires checking serialization, local persistence, parent update, cloud document encoding/decoding and backup import/export—not only the screen.

## Authentication and account boundaries

[ParseAuthRepository](../app/src/main/java/app/naz/notiz/data/remote/ParseAuthRepository.kt) manages email/password and Google authentication, session refresh, profile updates, password reset and deletion requests. Google ID tokens come from Credential Manager; the server must validate them. The client extracting token subject is not authorization.

Repository observation/mutation scopes are based on the signed-in account plus device-only content. Sign-out changes the session and cancels account work through the coordinator; it does not purge the entire local database. Account-owned cached records can remain on disk while hidden from another account. Account deletion should not be described as automatically wiping all local caches: the authentication repository invokes server deletion and signs out.

## Synchronization

[AutomaticSyncCoordinator](../app/src/main/java/app/naz/notiz/data/sync/AutomaticSyncCoordinator.kt) handles triggers; [WorkManagerSyncManager](../app/src/main/java/app/naz/notiz/data/sync/WorkManagerSyncManager.kt) owns persisted work and constraints; [SyncWorker](../app/src/main/java/app/naz/notiz/data/sync/SyncWorker.kt) checks the expected account and retry policy. [ParseSyncEngine](../app/src/main/java/app/naz/notiz/data/sync/ParseSyncEngine.kt) performs uploads/pulls behind an account execution gate. [RemoteNoteApplier](../app/src/main/java/app/naz/notiz/data/sync/RemoteNoteApplier.kt) prepares media before committing note data and its cursor atomically.

See [SYNC.md](SYNC.md) for sequencing, conflicts and lifecycle transitions.

## Backend responsibilities

[main.js](../backend/cloud/main.js) registers validation, owner restriction, revision-checked writes and key retrieval. [account-lifecycle.js](../backend/cloud/account-lifecycle.js) handles trusted upload provenance, deletion intent, file cleanup, late-write compensation, retries and operator reconciliation. These execute inside a separately configured Parse Server runtime.

The backend is a security boundary. Client filtering is not enough: CLPs, ACLs, Cloud Code checks and unique indexes jointly enforce the contract. See [backend configuration](../backend/README.md) and [SECURITY.md](../SECURITY.md).

## Files, backup and privacy

[ImageStorage](../app/src/main/java/app/naz/notiz/data/storage/ImageStorage.kt), [AudioRecorder](../app/src/main/java/app/naz/notiz/data/storage/AudioRecorder.kt) and [DrawingStorage](../app/src/main/java/app/naz/notiz/data/storage/DrawingStorage.kt) manage private media. Shared references matter when deleting files; use the existing managed-deletion path.

[BackupService](../app/src/main/java/app/naz/notiz/data/backup/BackupService.kt) exports account-accessible content into a ZIP manifest plus files. Imports create local content, protect account-owned ID collisions, validate archive boundaries/limits and clean up failed imports. They may replace matching device-local note IDs; import is not necessarily append-only. Exported ZIPs contain plaintext data.

Android [backup rules](../app/src/main/res/xml/backup_rules.xml) and [data extraction rules](../app/src/main/res/xml/data_extraction_rules.xml) exclude app data from OS cloud backup and device transfer. Manual ZIP export and server backup are distinct recovery mechanisms.

## Frontend–backend contract

The shared contract consists of Parse class/field names, Cloud Function names, document format, revision rules, deletion flags, attachment metadata and error markers. Kotlin and JavaScript are separate implementations; neither automatically regenerates the other. Compare [ParseContract.kt](../app/src/main/java/app/naz/notiz/data/remote/ParseContract.kt) with [main.js](../backend/cloud/main.js) whenever changing the wire format.

At startup, `NotizApplication` reads `parse_server_url`, `parse_app_id` and `parse_client_key`, validates them and initializes the SDK. Debug resources can override these values. The SDK handles Parse requests/session state; authentication produces the identity used by later requests. Public app/client identifiers identify the application, but the user's session plus server permission checks authorize access. Android never connects directly to the backend database or receives a master key.

| Operation | Android caller / API | Server responsibility / result |
|---|---|---|
| Email/password sign-in/up | `ParseAuthRepository` → Parse user API | Parse authenticates/creates user and manages session |
| Google sign-in | Credential Manager → `ParseAuthRepository` → Parse auth API | Server validates provider token and permitted audience |
| Read profile, labels and notes | Parse queries | Built-in query handling plus owner restrictions, CLPs and ACLs |
| Save note or label | `ParseSyncEngine` → `saveSyncedObject` | Owner-bound, locked revision comparison; returns `objectId`, `revision`, `updatedAt` |
| Retrieve attachment key | Engine → `getAttachmentKey` | Returns authenticated owner's key version/material after lifecycle checks |
| Upload/download media | Engine → Parse file/object APIs | File storage plus validation/provenance hooks |
| Delete account | Auth repository → `deleteAccount` | Creates deletion intent and attempts cleanup; success returns `deleted=true` |
| Retry account cleanup | Operator scheduler → `retryAccountDeletion` | Background Cloud Job; no Android scheduler invocation |
| Reconcile interrupted upload | Operator → `reconcilePendingUpload` | Master-only evidence-based reconciliation; not a client feature |
| Request verification email | `EmailVerificationService` → HTTP POST to `/verificationEmailRequest` under the configured base URL | Built-in endpoint; explicit application/client headers, timeouts and status handling |

An illustrative `saveSyncedObject` request uses `className`, `clientId`, `baseRevision`, `values` and `unset`. Only Note/Label classes and allowed mutable fields are accepted. A new object uses base revision 0. A successful update increments the server revision; `REVISION_CONFLICT` means the caller's view was stale. See [SYNC.md](SYNC.md) for precise retry/conflict behavior.

## Backend internal architecture

The backend is JavaScript loaded into the Parse Server runtime. It does not implement an Android-style MVVM presentation layer or a separate set of MVC view templates. Parse provides authentication, generic object/query/file APIs and the Cloud Code runtime. Application-specific functions and hooks add Notiz rules around those capabilities.

```mermaid
flowchart TD
    Request[Authenticated client request] --> Runtime[Parse runtime and permission processing]
    Runtime --> Kind{Operation}
    Kind -->|note or label mutation| Save[saveSyncedObject]
    Save --> Active[Check user and deletion intent]
    Active --> Lock[Acquire unique SyncLock]
    Lock --> Revision{Base revision matches?}
    Revision -->|no| Conflict[REVISION_CONFLICT response]
    Revision -->|yes| Allowed[Apply allowed fields and next revision]
    Allowed --> Hooks[Object validation and lifecycle hooks]
    Kind -->|query| Query[Owner-restricted query with CLPs and ACLs]
    Kind -->|file or profile operation| Hooks
    Hooks --> Store[(Database and file adapter)]
    Query --> Store
    Store --> Response[Result to client]
```

This is a conceptual responsibility diagram, not a claim about the exact order of all built-in Parse middleware checks. Authentication, CLPs, ACLs and hook validation must all be configured correctly.

| Backend file/service | Responsibility |
|---|---|
| `backend/cloud/main.js` | Constants/limits, ownership validation, query restrictions, note/label save function, revision locks, key retrieval and account-deletion entry point |
| `backend/cloud/account-lifecycle.js` | Save/delete protection, trusted file records, deletion intent, late-write cleanup, recurring retry job and master-only reconciliation |
| `backend/scripts/setup-schema.js` | Administrative class/permission/index provisioning; runs separately from the server, not on Android |
| Parse runtime configuration outside this repo | Database/file adapters, Google provider, mailer, URLs, file limits, secrets and server settings |
| Deployment configuration outside this repo | Pi service lifecycle, ingress/TLS, scheduler, monitoring and backup/restore |

There are two important kinds of callbacks: explicit Cloud Functions called by the client, and lifecycle hooks invoked as objects/files are saved, queried or deleted. A client cannot rely on calling a particular screen workflow to make a write safe; server hooks enforce rules at the storage boundary. Trusted internal operations use master privileges only after application logic derives and restricts the owner.

## End-to-end data flows

### A. Edit locally, then synchronize to another device

```mermaid
sequenceDiagram
    actor Person as User on device A
    participant UI as Compose screen
    participant VM as EditorViewModel
    participant DB as Room A and outbox
    participant Worker as Sync engine A
    participant Server as Parse and Cloud Code
    participant Other as Sync engine B
    participant RoomB as Room B
    Person->>UI: Edit cloud note
    UI->>VM: Update editor state
    VM-->>UI: New StateFlow value
    Note over VM: Debounced persistence, or explicit save
    VM->>DB: Repository writes document
    Note over DB: Trigger queues cloud-owned mutation
    DB-->>Worker: Coordinator detects new queue work
    Worker->>DB: Read pending operation and current document
    Worker->>Server: saveSyncedObject with base revision
    Server-->>Worker: Accepted remote identity and revision
    Worker->>DB: Acknowledge uploaded local revision
    Note over Other: Foreground, periodic or manual sync
    Other->>Server: Incremental pull after cursor
    Server-->>Other: Newer note document
    Other->>RoomB: Apply document and cursor transactionally
    Note over RoomB: Repository Flow updates device B ViewModel and UI
```

If the note is device-only, saving ends at Room and does not enqueue a cloud upload. If offline, the local save remains available while queued cloud work waits. There is no single transaction spanning both devices and the server; revisions, durable queues, retry rules and conflict copies manage that separation.

### B. Sign-in and account-scoped visibility

```mermaid
sequenceDiagram
    participant UI as AccountScreen
    participant VM as AccountViewModel
    participant Auth as ParseAuthRepository
    participant Parse as Parse Server
    participant Observers as Repository and sync observers
    UI->>VM: Submit credentials or Google token
    VM->>Auth: Sign in
    Auth->>Parse: Parse authentication request
    Parse-->>Auth: User and session, or error
    Auth-->>VM: Updated AuthSession
    Auth-->>Observers: Session StateFlow changes
    Observers->>Observers: Scope local queries to current owner
    Observers->>Observers: Schedule eligible account sync
    VM-->>UI: Signed-in state or user-facing error
```

Device-only notes remain separate until explicitly enabled for cloud/adopted. Signing out changes visibility and cancels the former account's work, but is not a secure wipe of all account cache bytes. These distinctions are essential when diagnosing “missing” notes after account switching.

### C. Attachment transfer

```mermaid
flowchart LR
    Source[Selected image, recording or drawing] --> Local[Private managed file]
    Local --> Inspect[Inspect role, size and plaintext hash]
    Inspect --> Key[Obtain owner key through getAttachmentKey]
    Key --> Encrypt[AES-GCM encryption]
    Encrypt --> Upload[ParseFile ciphertext upload]
    Upload --> Record[Attachment metadata and trusted file provenance]
    Record --> Manifest[Manifest in Note.document]
    Manifest --> Receiver[Receiving device fetches file]
    Receiver --> Verify[Check metadata, ciphertext, authentication and plaintext]
    Verify --> Store[Store verified private file]
    Store --> Apply[Apply complete note to Room]
```

The diagram shows the transfer path; valid account/hash cache hits can reuse existing attachments. Text and other note fields are stored as Parse object/document data; the attachment encryption mechanism does not encrypt the entire note document. HTTPS protects transport, and ACL/owner checks protect server access. The server stores the attachment key, so the operator can decrypt attachments. See [SYNC.md](SYNC.md) for limits, associated data and legacy-file handling.

### D. Note deletion and account deletion

These are different workflows. Trashing a note preserves its cloud document for restoration. Permanent deletion queues a tombstone and releases media references. Moving a note to device-only also needs a remote tombstone, but retains a local copy after acknowledgement. Account deletion instead invokes the backend's durable cleanup workflow.

```mermaid
flowchart TD
    Delete[Authenticated deleteAccount call] --> Intent[Persist AccountDeletion intent]
    Intent --> Block[Block new account writes]
    Block --> Evidence{File ownership and uploads reconciled?}
    Evidence -->|yes| Cleanup[Delete owned files and objects, then user]
    Evidence -->|no| Pending[Retain retry state and provenance]
    Cleanup --> Success{Cleanup completed?}
    Success -->|yes| Done[Mark complete and keep permanent intent]
    Success -->|no| Pending
    Pending --> Retry[Scheduled retryAccountDeletion]
    Retry --> Evidence
    Operator[Operator reconciles interrupted or legacy files] --> Evidence
```

The permanent intent and post-save compensation handle late writes and interrupted processes. Physical deletion must be verified; a successful UI transition alone is insufficient evidence. Details are in [ACCOUNT_DELETION.md](ACCOUNT_DELETION.md).

## Consistency and failure boundaries

| Boundary | Mechanism | Meaning for maintainers |
|---|---|---|
| UI state → local persistence | Debounced editor save, mutex and explicit save paths | In-progress editor state can precede durable storage |
| Local mutation → queued upload | SQLite triggers and persistent outbox | Parent updates/triggers must survive schema changes |
| Multiple local sync runs | Account execution gate and unique WorkManager scheduling | Work must stay associated with the expected account |
| Multiple device writes | Server unique lock plus revision comparison | Conflicts require recovery, not silent last-write replacement |
| Remote document → local note | Prepare media then transactional note/cursor update | Failed downloads must not commit incomplete content |
| Database records → physical blobs | File provenance and lifecycle cleanup | Deleting metadata alone is not complete deletion |
| Server process interruption | Durable deletion intent and scheduled retry | Scheduler operation is part of correctness |

The protocol provides eventual synchronization under successful connectivity and accepted operations, not instantaneous or universally automatic conflict merging. Retry limits, validation failures and interrupted deletion can require intervention; use [troubleshooting](TROUBLESHOOTING.md).

## Where an architecture change must be implemented

| Change | Components to inspect together |
|---|---|
| New editor block type | Domain model → editor UI/ViewModel → repository serialization → Room/migrations if needed → sync encoder/decoder → backend validation → backup format |
| New cloud field | Local model/DAO → `ParseContract` where applicable → sync payload → Cloud Code allowlist/validation → schema setup → conflict and migration tests |
| Authentication change | Account UI/ViewModel → auth repository → account policy → Parse provider/mail configuration → session/account-switch tests |
| New attachment type | Local storage → inspector/crypto/manifests → server MIME/size/provenance checks → rendering → backup and deletion |
| Deployment/storage change | Pi configuration → Parse adapters/URLs → file hooks → backups and restore → live two-device/deletion checks |

For exact commands use [DEVELOPMENT.md](https://github.com/nazmos-sakib/Notiz-Android-App-website/wiki/DEVELOPMENT). For server-specific service names, topology and recovery commands use [PI_DEPLOYMENT.md](https://github.com/nazmos-sakib/Notiz-Android-App-website/wiki/PI_DEPLOYMENT); its outstanding inventory must be completed from the Pi before those details can be claimed as verified architecture.
