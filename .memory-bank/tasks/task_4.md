# Task 4. gRPC contracts in `rpc/proto/v1`

## Status
Completed.

## Goal
Design and document versioned gRPC contracts for auth, records, sync, uploads, and service operations in `rpc/proto/v1`.

## Description
The plan treats `gRPC` and `HTTP REST` as equal transport layers. This task covers gRPC contracts, versioning rules, shared DTOs, and protobuf code generation. Server logic and HTTP handlers are outside its scope.

## Steps
1. Create the `rpc/proto/v1` directory structure and split the contracts across `auth.proto`, `data.proto`, `sync.proto`, and `uploads.proto`.
2. Define messages and RPCs for registration, login, token refresh, logout, record CRUD operations, sync, uploads, downloads, and health checks.
3. Include `device_id`, revisions, soft deletion, conflicts, `key_version`, chunked uploads and downloads, and support for resuming transfers in the contracts.
4. Move shared messages and enums into common definitions where this removes duplication.
5. Set up protobuf code generation through the project's standard development command.
6. Add a smoke test to verify that the proto contracts compile and fit the project layout.

## Acceptance criteria
- [x] All gRPC contracts are in `rpc/proto/v1`.
- [x] The contracts cover auth, records, sync, uploads, and service methods.
- [x] The contracts include the fields and scenarios required by the MVP plan.
- [x] Protobuf code generation is integrated into the project's development tools.
- [x] The contracts are documented and ready for the server and client implementations.
