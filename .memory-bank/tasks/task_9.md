# Task 9. PostgreSQL, file storage, and migrations

## Status
Completed.

## Goal
Implement PostgreSQL persistence for users, records, sessions, revisions, sync state, upload state, and key versions, and provide file storage for binary payloads.

## Description
Under the MVP plan, the server stores metadata in PostgreSQL and binary attachments separately. This task defines the database schema, reversible migrations, repositories, and transaction boundaries that auth, records, uploads, and sync will use.

## Steps
1. Design the database schema for users, records, payload metadata, revisions, sessions, upload sessions, upload chunks, and key versions.
2. Create reversible SQL migrations in `migrations/` using the `goose` format. Include `-- +goose Up` and `-- +goose Down` sections in each file and add a way to apply the migrations.
3. Implement PostgreSQL repositories for users, records, sessions, sync state, uploads, and key versions.
4. Implement file-based blob storage for binary data and connect it to the upload session model.
5. Use transactions for operations that must update metadata and upload state together.
6. Write integration tests for migrations and repositories, including uniqueness constraints, soft deletion, and the state needed to resume transfers.

## Acceptance criteria
- [x] `migrations/` contains all SQL migrations for the MVP schema in `goose` format, with `Up` and `Down` sections in each file.
- [x] The repositories cover users, records, sessions, sync state, uploads, and key versions.
- [x] Binary payloads use separate file storage.
- [x] The persistence layer supports incomplete upload sessions and stores information about their chunks.
- [x] Integration tests verify the migrations and repositories.
- [x] The persistence layer keeps SQL details out of the domain layer.
