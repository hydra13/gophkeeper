# Machine Map

```yaml
tasks:
  - id: task_1
    title: "Repository structure and MVP scope"
    file: ".memory-bank/tasks/task_1.md"
    status: "completed"
    phase: 1
    parallel_group: 1
    mvp: true
    depends_on: []
    blocks: [task_2, task_3]
    notes: "The first task establishes the repository layout and the post-MVP placeholders."

  - id: task_2
    title: "Development tools and basic project commands"
    file: ".memory-bank/tasks/task_2.md"
    status: "completed"
    phase: 1
    parallel_group: 2
    mvp: true
    depends_on: [task_1]
    blocks: [task_17, task_18]
    notes: "Provides a stable foundation for code generation, linting, testing, and builds."

  - id: task_3
    title: "Domain model and invariants for sync and uploads"
    file: ".memory-bank/tasks/task_3.md"
    status: "completed"
    phase: 2
    parallel_group: 3
    mvp: true
    depends_on: [task_1]
    blocks: [task_4, task_5, task_6, task_7, task_9, task_10, task_11, task_12, task_13, task_14, task_18]
    notes: "Provides the foundation for the API, persistence, cryptography, and client core."

  - id: task_4
    title: "gRPC contracts in rpc/proto/v1"
    file: ".memory-bank/tasks/task_4.md"
    status: "completed"
    phase: 3
    parallel_group: 4
    mvp: true
    depends_on: [task_2, task_3]
    blocks: [task_8, task_11, task_12, task_13, task_14, task_17]
    notes: "Establishes versioned contracts and protobuf code generation."

  - id: task_5
    title: "HTTP auth endpoints in api/"
    file: ".memory-bank/tasks/task_5.md"
    status: "completed"
    phase: 3
    parallel_group: 4
    mvp: true
    depends_on: [task_2, task_3]
    blocks: [task_8, task_11]
    notes: "Sets up the HTTP authentication transport layer in isolation."

  - id: task_6
    title: "HTTP record endpoints in api/"
    file: ".memory-bank/tasks/task_6.md"
    status: "completed"
    phase: 3
    parallel_group: 4
    mvp: true
    depends_on: [task_2, task_3]
    blocks: [task_8, task_12]
    notes: "Defines the CRUD transport contracts and sets up the test scaffolding."

  - id: task_7
    title: "HTTP sync, upload, and health endpoints in api/"
    file: ".memory-bank/tasks/task_7.md"
    status: "completed"
    phase: 3
    parallel_group: 4
    mvp: true
    depends_on: [task_2, task_3]
    blocks: [task_8, task_13, task_14]
    notes: "Sync and uploads are grouped separately because of their greater complexity."

  - id: task_8
    title: "Configuration, server startup, and TLS-only operation"
    file: ".memory-bank/tasks/task_8.md"
    status: "completed"
    phase: 4
    parallel_group: 5
    mvp: true
    depends_on: [task_4, task_5, task_6, task_7]
    blocks: [task_11, task_12, task_13, task_14, task_17]
    notes: "Bootstraps the infrastructure once the transport scaffolding is stable. Uses interfaces so the business and use-case layers need not be complete."

  - id: task_9
    title: "PostgreSQL, file storage, and migrations"
    file: ".memory-bank/tasks/task_9.md"
    status: "completed"
    phase: 4
    parallel_group: 5
    mvp: true
    depends_on: [task_3]
    blocks: [task_10, task_11, task_12, task_13, task_14, task_17]
    notes: "Provides the persistence foundation for authentication, records, sync, uploads, and key management."

  - id: task_10
    title: "Cryptography, key management, and re-encryption"
    file: ".memory-bank/tasks/task_10.md"
    status: "completed"
    phase: 5
    parallel_group: 6
    mvp: true
    depends_on: [task_3, task_9]
    blocks: [task_11, task_12, task_13, task_14, task_17, task_18]
    notes: "The core security features of the MVP must be in place before implementing application use cases."

  - id: task_11
    title: "Auth use cases, tokens, and device-aware sessions"
    file: ".memory-bank/tasks/task_11.md"
    status: "completed"
    phase: 6
    parallel_group: 7
    mvp: true
    depends_on: [task_4, task_5, task_8, task_9, task_10]
    blocks: [task_14, task_15, task_16, task_17]
    notes: "Implements the shared authentication use case on top of the established transport contracts, bootstrap, persistence, and cryptography."

  - id: task_12
    title: "Record use-case layer and gRPC/HTTP integration"
    file: ".memory-bank/tasks/task_12.md"
    status: "completed"
    phase: 6
    parallel_group: 8
    mvp: true
    depends_on: [task_4, task_6, task_8, task_9, task_10, task_11]
    blocks: [task_14, task_15, task_17]
    notes: "Revalidation passed. The record use case is connected to HTTP and gRPC. Error mapping and soft delete work correctly. The binary transport contract now uses metadata and an attachment reference via payload_version, with no raw `binary.data` in CRUD operations."

  - id: task_13
    title: "Use-case layer for uploads and binary attachments"
    file: ".memory-bank/tasks/task_13.md"
    status: "completed"
    phase: 6
    parallel_group: 8
    mvp: true
    depends_on: [task_4, task_7, task_8, task_9, task_10, task_11]
    blocks: [task_14, task_15, task_17]
    notes: "Revalidation passed. All findings were resolved and all acceptance criteria were met."

  - id: task_14
    title: "Sync use case and conflict resolution"
    file: ".memory-bank/tasks/task_14.md"
    status: "completed"
    phase: 7
    parallel_group: 9
    mvp: true
    depends_on: [task_4, task_7, task_8, task_9, task_11, task_12, task_13]
    blocks: [task_15, task_16, task_17]
    notes: "Revalidation passed on 2026-03-29. All 6 acceptance criteria were met. Fixes covered the BaseRevision check in pushDelete, persistence of conflict snapshots in the database, restoration of a soft-deleted record via update, and integration scenarios for stale delete, delete-vs-update, and delete-restore."

  - id: task_15
    title: "Shared client core and local cache"
    file: ".memory-bank/tasks/task_15.md"
    status: "completed"
    phase: 8
    parallel_group: 10
    mvp: true
    depends_on: [task_4, task_11, task_12, task_13, task_14]
    blocks: [task_16, task_17]
    notes: "Revalidation passed on 2026-03-29. The CLI uses clientcore. Resumable uploads and downloads were restored and covered by tests. The package boundaries for apiclient/clientcore/cache were documented."

  - id: task_16
    title: "CLI client in cmd/client/cli"
    file: ".memory-bank/tasks/task_16.md"
    status: "completed"
    phase: 9
    parallel_group: 11
    mvp: true
    depends_on: [task_15]
    blocks: [task_17, task_18]
    notes: "Revalidation passed on 2026-03-29. All findings were resolved and all 6 acceptance criteria were met. Entry point tests and checks that run the binary to verify version output and startup errors confirmed CLI smoke and e2e coverage."

  - id: task_17
    title: "Testing and CI"
    file: ".memory-bank/tasks/task_17.md"
    status: "completed"
    phase: 10
    parallel_group: 12
    mvp: true
    depends_on: [task_2, task_4, task_8, task_9, task_10, task_11, task_12, task_13, task_14, task_15, task_16]
    blocks: [task_18]
    notes: "Revalidation passed on 2026-03-30. All findings were resolved and all acceptance criteria were met. The test matrix, coverage, and automated checks were confirmed."

  - id: task_18
    title: "Documentation and MVP release"
    file: ".memory-bank/tasks/task_18.md"
    status: "completed"
    phase: 10
    parallel_group: 13
    mvp: true
    depends_on: [task_2, task_3, task_10, task_16, task_17]
    blocks: []
    notes: "Revalidation passed on 2026-03-30. All findings were resolved and all acceptance criteria were met. The README and backlog scope were updated, package documentation was added, the key rotation and re-encryption runbooks were clarified, and the release readiness review was recorded."

  - id: task_19
    title: "CLI metadata support for all record types"
    file: ".memory-bank/tasks/task_19.md"
    status: "completed"
    phase: 11
    parallel_group: 14
    mvp: true
    depends_on: [task_16, task_18]
    blocks: [task_22, task_23]
    notes: "Revalidation passed on 2026-03-30. All findings were resolved and all acceptance criteria were met. The add/update/get/list commands support metadata. The help text and README were updated. Tests confirmed CLI support and the e2e round trip through the server and sync."

  - id: task_20
    title: "Align the CLI with the TLS-only server and make the quick start reproducible"
    file: ".memory-bank/tasks/task_20.md"
    status: "completed"
    phase: 11
    parallel_group: 14
    mvp: true
    depends_on: [task_8, task_15, task_16, task_18]
    blocks: [task_22, task_23]
    notes: "Revalidation passed on 2026-03-30. All findings were resolved and all 7 acceptance criteria were met. The CLI fails fast if the required TLS certificate is missing. The quick start and default configuration both use configs/config.dev.json. Tests confirmed the documented TLS setup with configs/certs/dev.crt."

  - id: task_21
    title: "Fail-fast server bootstrap without stub mode"
    file: ".memory-bank/tasks/task_21.md"
    status: "completed"
    phase: 11
    parallel_group: 14
    mvp: true
    depends_on: [task_8, task_9, task_18]
    blocks: [task_22, task_23]
    notes: "Revalidation passed on 2026-03-30. All findings were resolved and all 7 acceptance criteria were met. Fail-fast bootstrap requires database.dsn and stops startup on connection or migration errors. The README was brought up to date, health and readiness behavior was documented, and the cmd/server and internal/config tests pass."

  - id: task_22
    title: "Verify and enforce at least 70% test coverage across the system"
    file: ".memory-bank/tasks/task_22.md"
    status: "pending"
    phase: 12
    parallel_group: 15
    mvp: true
    depends_on: [task_17, task_19, task_20, task_21]
    blocks: [task_23]
    notes: "Makes the coverage gate verifiable with a single metric, an accurate system-wide calculation, and a verified threshold of >= 70%."

  - id: task_23
    title: "Revalidate MVP compliance and release readiness"
    file: ".memory-bank/tasks/task_23.md"
    status: "pending"
    phase: 12
    parallel_group: 16
    mvp: true
    depends_on: [task_19, task_20, task_21, task_22]
    blocks: []
    notes: "Completes the remediation cycle by updating validation/release-readiness and verifying that the fixes have resolved the identified gaps."
```
