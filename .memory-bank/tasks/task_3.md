# Task 3. Domain model and invariants for sync and uploads

## Status
Completed.

## Goal
Define a single domain model for secret records, sessions, revisions, conflicts, binary uploads, and key versions that is independent of transport and storage details.

## Description
The rest of the implementation depends on this model. According to `.memory-bank/project-idea.md`, the system must store `login`, `text`, `binary`, and `card` records, support metadata, and synchronize data across devices. The plan in `.memory-bank/plan.md` also requires `device_id`, `soft delete`, `revision`, `key_version`, `payload_version`, chunked uploads, and explicit conflict resolution. All subsequent layers must follow these invariants.

## Steps
1. Define the `User` and `Record` entities, typed payload models for `login`, `text`, `binary`, and `card`, and the `Session`, `RecordRevision`, `SyncConflict`, `UploadSession`, and `KeyVersion` entities.
2. Document the required fields and their meanings, including `id`, `user_id`, `type`, `metadata`, `revision`, `deleted_at`, `device_id`, `key_version`, `payload_version`, and timestamps.
3. Define the invariants for revision changes, soft deletion, and sync conflicts.
4. Define the domain model for chunked uploads and downloads, including `upload_id`, `chunk_index`, upload status, completion, and resumption.
5. Define domain errors and validation rules for an invalid record type, a revision conflict, an expired session, an unknown key version, and an incomplete upload.
6. Document exported types and add unit tests for the main invariants.

## Acceptance criteria
- [x] A single domain model covers all required secret types.
- [x] The domain defines revisions, soft deletion, conflicts, and `device-aware` sessions.
- [x] Binary data has a separate lifecycle for uploads and downloads that supports resuming interrupted transfers.
- [x] The domain is independent of HTTP, gRPC, PostgreSQL, file storage, and the CLI.
- [x] Exported types and errors are documented.
- [x] Unit tests cover the main domain model invariants.
