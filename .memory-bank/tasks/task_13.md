# Task 13. Use-case layer for uploads and binary attachments

## Status
Completed. The work passed revalidation. All review findings were resolved and all acceptance criteria were met.

## Goal
Implement a shared use-case layer for binary attachments that supports creating upload sessions, receiving chunks, completing uploads, downloading attachments, and resuming interrupted transfers.

## Description
Binary data is a required project feature. Uploads and downloads are more complex than basic CRUD operations, so this task keeps binary attachment handling separate from basic record operations and delivers it as a self-contained change.

## Steps
1. Implement the use-case layer for creating upload sessions and tracking chunk state.
2. Accept chunks, check their order, verify that each operation is allowed, and complete the upload.
3. Implement binary downloads and support resuming interrupted transfers.
4. Connect the upload use cases to the HTTP upload endpoints and the gRPC uploads service.
5. Align error mappings for an invalid chunk sequence, an incomplete upload, and a missing attachment.
6. Write unit and integration tests for successful uploads and downloads, resuming transfers, and error handling.

## Acceptance criteria
- [x] Binary attachments can be uploaded and downloaded in chunks.
- [x] Incomplete uploads and downloads can resume.
- [x] HTTP and gRPC share the same upload use-case layer.
- [x] The system handles out-of-order chunks and incomplete uploads predictably.
- [x] Tests verify the main upload and download scenarios.
