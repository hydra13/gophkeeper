# Task 14. Sync use case and conflict resolution

## Status
Completed. All 6 acceptance criteria passed validation on 2026-03-29.

## Goal
Build a mechanism to synchronize multiple clients belonging to the same user, with support for revisions, pending operations, soft deletes, and explicit conflict resolution.

## Description
Synchronization is a requirement of the original project concept. The plan rules out automatic merging. The server must report conflicts explicitly, and the user chooses which version to keep. This task covers server-side sync logic and transport integration.

## Steps
1. Define the server model for cursors, revisions, and record IDs, and the rules for updating `updated_at` and `revision`.
2. Implement the sync use case for fetching changes since the last cursor and sending local changes.
3. Connect the sync use case to the HTTP sync endpoints and the gRPC sync service.
4. Implement conflict detection and define a server response containing both the local and server versions of the record.
5. Prepare a use case that lets the user explicitly resolve a conflict without an automatic merge.
6. Write integration and E2E tests for concurrent edits to a record from two devices, soft deletes, and recovery after a network failure.

## Acceptance criteria
- [x] Synchronization is incremental.
- [x] Each record has an ID and a revision sufficient to detect conflicts.
- [x] The server reports conflicts explicitly and does not resolve them automatically.
- [x] HTTP and gRPC use the same sync use-case layer.
- [x] Tests cover multi-device scenarios.
- [x] Soft deletes synchronize correctly.
