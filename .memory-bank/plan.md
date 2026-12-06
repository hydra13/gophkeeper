# Optimized GophKeeper Implementation Plan

## Planning principles
- The MVP consists of `server + cli`. The CLI is the required client for the first release.
- `desktop` is the next priority after the CLI if there is time to implement and stabilize it.
- `web` is outside the MVP. Plan it as a separate phase with its own security design.
- The server provides equal support for two transports, `gRPC` and `HTTP REST`.
- Data import and export are outside the MVP and remain a separate area of work after the MVP.
- All connections between client and server must use TLS.
- The server provides the main data protection in the MVP through encryption at rest, `master-key + periodic data keys`, controlled key rotation, and background re-encryption.
- The client may cache data in plaintext. The user is responsible for securing the client environment.

## Phase 1. Architecture and project conventions

### 1.1 Define the MVP scope
Confirm that the first release includes `server` and `cli`.
Mark `desktop` as priority 2 (post-MVP+) and `web` as a separate follow-up project.

### 1.2 Agree on the repository's module structure
Agree on the directory structure for `cmd`, `internal`, `pkg`, `api`, and `migrations`.
Design the shared layers so the future `desktop` client can reuse them while keeping the CLI MVP simple.

### 1.3 Set up development tools
Prepare the `Makefile`, linters, protobuf generation, configuration templates, and a consistent way to run tests.
Document the rules for test coverage, documentation, and building artifacts.

## Phase 2. Domain and data model

### 2.1 Design the domain entities
Describe the models for users, secret records, metadata, revisions, devices, and sync status.
Use a common storage entity for `login`, `text`, `binary`, and `card`. Sessions must support `device_id` from the start.

### 2.2 Define the storage and encryption model
Distinguish user data, internal fields, the server key version, and the storage format for binary payloads.
Include `key_version` and `payload_version` from the start. For binary objects, also include `upload_id`, `chunk_index`, upload state, and support for re-encryption.

### 2.3 Define the sync invariants
Specify record identifiers, revisions, soft deletes, the format of pending operations, and the conflict response.
Require users to choose how to resolve each conflict. Disable automatic merging.

## Phase 3. API contracts and transports

### 3.1 Design the gRPC and HTTP contracts
Define gRPC contracts and a separate HTTP REST API for authentication, records, sync, attachments, and internal operations.
Both transports must support the same business operations with identical behavior, including chunked uploads, downloads, and resuming transfers.

### 3.2 Define how to keep the transports in sync
Define common DTOs, error mappings, versioning rules, and a test matrix for gRPC and HTTP.
Every scenario supported by either transport must also work on the other.

### 3.3 Introduce versioning and a TLS strategy
Place the proto contracts in `rpc/proto/v1` and agree on compatibility rules.
Define how to issue certificates for development and production, and prohibit unencrypted connections.

## Phase 4. Server platform and storage

### 4.1 Implement server configuration and startup
Load configuration from flags, environment variables, and a file. Wire up dependencies for the database, file storage, cryptography, and transports.
Implement startup for both the gRPC server and the HTTP API, with a shared graceful shutdown procedure.

### 4.2 Implement the persistence layer
Create repositories for users, records, revisions, sessions, and server keys.
For the MVP, use PostgreSQL for metadata and file storage for binary attachments.

### 4.3 Prepare migrations and initial data
Create database schema migrations, indexes, uniqueness constraints, and tables for key rotation.
Make migrations reversible from the start. Include a key version table with `active/deprecated/retired` states and a way to initialize an empty system.

## Phase 5. Cryptography and key management

### 5.1 Implement server-side data encryption
Build a service that encrypts and decrypts data on the server and stores `key_version`.
Store user passwords only as secure, irreversible hashes.

### 5.2 Implement key management
Introduce a server `master-key` and versioned `data encryption keys` for successive periods.
Associate each record with a `key_version`. Create a key version table with the states `active`, `deprecated`, and `retired`.

### 5.3 Implement key rotation and re-encryption
Schedule rotation of the periodic keys, for example every `90 days`, and support unscheduled rotation in response to an incident.
Implement a background batch process that re-encrypts older data, is idempotent, can restart after a failure, and logs its progress.

## Phase 6. Authentication, authorization, and sessions

### 6.1 Implement registration with email and password
Add user registration with `email + password` and require email validation.
Define the user identity format, email uniqueness requirements, and address normalization rules from the start.

### 6.2 Implement login and session management
Implement secure login, issue access and refresh tokens, and store sessions by device.
Support `device-aware sessions` with `device_id`, device name, client type, `last_seen_at`, session revocation, and expiration.

### 6.3 Add middleware and authentication checks to both transports
Implement authentication, rate limiting, and consistent error mappings for gRPC and HTTP.
This work also provides basic protection against brute-force attacks and keeps behavior consistent across transports.

## Phase 7. Core record service

### 7.1 Implement CRUD for secrets
Build a transport-independent use-case layer for creating, reading, updating, and deleting records.
Validate each record according to its type and use a common storage model for all types.

### 7.2 Implement binary attachments
Add support for uploading, reading, and deleting binary payloads through a storage abstraction.
Implement multipart/chunked uploads with an `upload session`, support for resuming after a disconnect, and large-file handling as part of the core MVP.

### 7.3 Implement basic logging
Log at least incoming requests and outgoing responses.
Leave room to extend observability after the MVP.

## Phase 8. Synchronization and offline mode

### 8.1 Define the sync protocol
Specify the formats for `pull changes`, `push pending`, server conflict responses, and sync cursors.
Use on-demand sync for the MVP and let users resolve conflicts manually.

### 8.2 Implement the local client cache
Create a local metadata store, a payload cache, and a queue of pending operations.
The MVP may store the client cache in plaintext. The client must support resuming incomplete uploads and downloads of binary attachments.

### 8.3 Implement conflict handling
Detect conflicts, retain the local version, and prompt the user to choose how to resolve each conflict.
Do not merge changes automatically.

## Phase 9. Shared client library

### 9.1 Extract the shared client core
Combine the API client, authentication flow, sync engine, cache manager, and common use-case layer in one module.
Design the module for the CLI now and for reuse by the future `desktop` client.

### 9.2 Define a common use-case API
Describe the application-level commands `Login`, `ListRecords`, `GetRecord`, `SaveRecord`, and `SyncNow`.
UI layers must not access the transport or local storage directly.

### 9.3 Implement device-aware sessions
Include `device_id`, device name, client type, and `last_seen_at` in the shared model and server contracts.
This model supports per-device access revocation, auditing, and transparent sync across clients.

## Phase 10. CLI client

### 10.1 Implement user commands
Implement `register`, `login`, `list`, `get`, `add`, `update`, `delete`, `sync`, and `logout`.
Commands must use the shared client core without duplicating business logic.
Place the CLI client in `cmd/client/cli`. Do not create a separate top-level `cmd/cli`.

### 10.2 Make the CLI convenient and safe to use
Hide sensitive input as the user types, format command output, and ask for confirmation before dangerous operations.
Also display the binary's version and build date.

### 10.3 Test CLI scenarios
Test the happy path, offline mode, conflicts, network errors, session expiration, and resuming interrupted uploads of large binary files.
The CLI remains the primary reference client for debugging the entire system.

## Phase 11. Desktop client (if time permits)

### 11.1 Set up the desktop application
Set up a Wails application and adapters for the shared client core.
Start this phase only after the server API and CLI are stable.
Place the desktop client in `cmd/client/desktop`.

### 11.2 Implement the main user workflows
Add authentication, a record list, viewing and editing records, sync status, and attachment handling.
The desktop client is the second priority once the CLI MVP is ready.

### 11.3 Set up builds for the target operating systems
Set up reproducible builds, versioning, packaging, and basic smoke tests for macOS, Linux, and Windows.
Proceed with this phase only if enough time remains.

## Phase 12. Web client (post-MVP)

### 12.1 Refine the web security model
Work out the mixed authentication mode and how to store session data securely in the browser.
Keep the web client outside the main implementation scope until this design is ready.

### 12.2 Design browser-specific adapters
Define which logic is shared and which belongs in the web shell.
Separately document the limitations of IndexedDB and local storage and the XSS/CSRF threat model.

### 12.3 Implement the basic screens
Add authentication, a record list, viewing, editing, deletion, and a conflict resolution screen.
Start this work only once the web security policy is settled.
Place the web client in `cmd/client/web`.

## Phase 13. Testing and quality

### 13.1 Cover the domain and services with unit tests
Test the domain logic, sync engine, repositories, and use-case layer.
Build a stable foundation for 70%+ coverage without adding tests solely to reach a percentage.

### 13.2 Add integration tests
Test the gRPC API, HTTP API, migrations, TLS connections, file storage, and key rotation.
Run separate end-to-end scenarios for registration, CRUD, sync, re-encryption, `key_version` changes, and resumable chunked uploads and downloads.

### 13.3 Set up the CI pipeline
Add `fmt`, `lint`, `test`, and `cover` checks, proto generation, and a CLI smoke build.
Add checks for the desktop and web clients as they enter scope.

## Phase 14. Documentation and MVP release

### 14.1 Document the architecture and operations
Prepare the README, a module diagram, and descriptions of TLS, key rotation, sync, and the local cache.
Document the actual MVP scope of `server + cli`, the chosen `master-key + periodic data keys` scheme, and the explicit exclusion of import and export from the first release.

### 14.2 Prepare policy documents
Maintain operational documentation for key rotation, the key reissue schedule, and batch re-encryption.
Settle these policies in the main architecture documentation so they do not remain open questions.

### 14.3 Review release readiness
Check coverage, documentation, basic security, the CLI build, and outstanding risks.
Then finalize the MVP scope and move the remaining work to the backlog.

## Implementation priorities

### Required for the MVP
- Phases 1-10, 13, and 14.

### Desirable after the MVP
- Phase 11.

### Separate follow-up work
- Phase 12.
- Extended observability, OTP, TUI, S3-compatible binary storage, and data import and export.
