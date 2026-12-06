# Task 7. HTTP sync, upload, and health endpoints in `api/`

## Status
Completed.

## Goal
Define endpoint-first HTTP contracts and handler skeletons for sync, chunked uploads and downloads, and health checks.

## Description
Cross-device sync and binary data transfers are part of the original project. Both are more complex than basic CRUD operations, so they need a separate task with explicit DTOs for cursors, pending operations, upload sessions, and resuming transfers.

## Steps
1. Create the `api/sync_pull_v1_post`, `api/sync_push_v1_post`, `api/uploads_v1_post`, `api/uploads_by_id_chunks_v1_post`, `api/uploads_by_id_v1_get`, and `api/health_v1_get` packages.
2. Add `handler.go`, `handler_test.go`, and `mocks/` to each package.
3. Define DTOs for sync cursors, pending changes, conflict responses, upload sessions, chunk state, and download responses.
4. Document how uploads and downloads resume after an interruption.
5. Define error mappings for sync conflicts, incomplete uploads, and chunks received out of order.
6. Add unit tests for typical scenarios and errors.

## Acceptance criteria
- [x] Sync, uploads, and health checks have separate endpoint-first packages in `api/`.
- [x] The HTTP contracts cover chunked uploads and downloads and support resuming transfers.
- [x] The sync DTOs cover cursors, pending changes, and conflicts.
- [x] The endpoints handle errors for incomplete uploads and chunks received out of order.
- [x] Each endpoint has basic unit tests.
