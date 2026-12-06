# Task 12. Record use-case layer and gRPC/HTTP integration

## Status
Completed and verified again.

## Goal
Implement a shared use-case layer for CRUD operations on secrets and connect it to the gRPC services and HTTP endpoint packages.

## Description
The system must store four data types and their metadata. This task covers creating, reading, updating, deleting, and validating records. To keep the work manageable, sync and the details of binary uploads are handled separately. For `binary` records, handle only the metadata and the attachment reference here. The chunk lifecycle and downloads belong to `task_13`.

## Steps
1. Implement use cases to list, get, create, update, and delete records, with access checks and record type validation.
2. Support all required data types (`login`, `text`, `binary`, and `card`) and their metadata.
3. For `binary` records, support references to attachment and upload metadata. Upload logic in the transport layer is outside this task.
4. Implement soft deletion and hide deleted records from lists by default.
5. Connect the record use cases to the HTTP record endpoints and the gRPC records service.
6. Align validation, error, and conflict mappings across the two transports.
7. Write unit and integration tests for CRUD operations and validation errors.

## Acceptance criteria
- [x] The system supports all required data types (`login`, `text`, `binary`, and `card`).
- [x] Any record can store arbitrary text metadata.
- [x] A `binary` record can reference an attachment without duplicating the chunked upload logic from `task_13`.
- [x] HTTP and gRPC share the same use-case layer and behave equivalently.
- [x] Deleting a record uses soft deletion, and read and list operations take this into account.
- [x] Tests verify the main CRUD scenarios.
