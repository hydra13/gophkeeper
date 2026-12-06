# Task 6. HTTP record endpoints in `api/`

## Status
Completed.

## Goal
Define endpoint-first HTTP contracts and handler skeletons for CRUD operations on secret records.

## Description
Storing secrets is a core feature of the original project. The HTTP layer needs a separate endpoint package for each operation (list, create, get, update, and delete), without a shared handler layer. The contracts must cover all required record types and their metadata.

## Steps
1. Create the `api/records_v1_get`, `api/records_v1_post`, `api/records_by_id_v1_get`, `api/records_by_id_v1_put`, and `api/records_by_id_v1_delete` packages.
2. Add `handler.go`, `handler_test.go`, and `mocks/` to each package.
3. Define DTOs for `login`, `text`, `binary`, and `card`, including metadata and system fields.
4. Document how to serialize revisions, soft deletions, and conflict responses.
5. Align HTTP errors and status codes with the data model and gRPC contracts.
6. Add unit tests for validation, access denial, missing records, and revision conflicts.

## Acceptance criteria
- [x] Each record CRUD operation has its own endpoint-first package in `api/`.
- [x] The DTOs cover all required data types and their metadata.
- [x] The HTTP contracts cover revisions, soft deletion, and conflict responses.
- [x] Errors and status codes are consistent across endpoint packages.
- [x] Each endpoint has a basic set of unit tests.
