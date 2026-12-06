# Recommended GophKeeper Project Structure

## Context
The proposed structure follows the current `plan.md`.
- The MVP consists of `server + cli`.
- The server provides equal support for two transports, `gRPC` and `HTTP REST`.
- The server encrypts data using the `master-key + periodic data keys` scheme.
- Binary attachments support resumable chunked uploads and downloads from the start.
- The client may store its cache in plaintext.
- The architecture accommodates `desktop` and `web`. Both are optional for the first release.

## Recommended directory structure

```text
gophkeeper/
├── rpc/                                   # gRPC transport contracts
│   └── proto/
│       └── v1/
│           ├── auth.proto                 # gRPC auth API
│           ├── data.proto                 # CRUD and metadata
│           ├── sync.proto                 # Synchronization
│           └── uploads.proto              # Chunk upload/download
│
├── cmd/
│   ├── server/
│   │   └── main.go                        # HTTP and gRPC server startup
│   └── client/
│       ├── cli/
│       │   └── main.go                    # Primary MVP client
│       ├── desktop/                       # Wails application skeleton, post-MVP
│       │   └── .gitkeep
│       └── web/                           # Web client skeleton, post-MVP
│           └── .gitkeep
│
├── configs/
│   ├── config.example.json
│   ├── config.example.yaml
│   └── tls/
│       ├── dev-cert.pem
│       └── dev-key.pem
│
├── internal/
│   ├── api/                                   # HTTP packages organized by endpoint
│   │   ├── auth_register_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── auth_login_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── auth_refresh_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── auth_logout_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── records_v1_get/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── records_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── records_by_id_v1_get/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── records_by_id_v1_put/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── records_by_id_v1_delete/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── sync_pull_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── sync_push_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── uploads_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── uploads_by_id_chunks_v1_post/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   ├── uploads_by_id_v1_get/
│   │   │   ├── handler.go
│   │   │   ├── handler_test.go
│   │   │   └── mocks/
│   │   └── health_v1_get/
│   │       ├── handler.go
│   │       ├── handler_test.go
│   │       └── mocks/
│   │
│   ├── app/
│   │   ├── server.go                      # Transport startup
│   │   ├── cli.go                         # CLI application startup
│   │   └── shutdown.go                    # Graceful shutdown
│   │
│   ├── config/
│   │   ├── config.go
│   │   ├── loader.go
│   │   └── validate.go
│   │
│   ├── models/
│   │   ├── user.go                        # User
│   │   ├── login_password.go              # Login/password data
│   │   ├── text_data.go                   # Free-form text
│   │   ├── binary_data.go                 # Binary data
│   │   ├── bank_card.go                   # Bank cards
│   │   ├── metadata.go                    # Arbitrary metadata
│   │   ├── sync.go                        # Revisions and conflicts
│   │   ├── session.go                     # device-aware sessions
│   │   ├── upload.go                      # Upload session/chunks
│   │   └── errors.go
│   │
│   ├── rpc/
│   │   ├── server.go
│   │   ├── auth_service.go
│   │   ├── data_service.go
│   │   ├── sync_service.go
│   │   └── uploads_service.go
│   │
│   ├── middlewares/
│   │   ├── auth.go                        # HTTP auth middleware
│   │   ├── logger.go                      # Request and response logging
│   │   ├── ratelimit.go
│   │   ├── compression.go
│   │   └── tls.go                         # Transport configuration validation
│   │
│   ├── repositories/
│   │   ├── repository.go
│   │   ├── database/
│   │   │   └── repository.go
│   │   ├── file/
│   │   │   └── repository.go
│   │   └── inmemory/
│   │       └── repository.go
│   │
│   ├── services/
│   │   ├── auth/
│   │   │   ├── service.go                 # Email/password auth
│   │   │   └── tokens.go                  # Access/refresh tokens
│   │   ├── records/
│   │   │   └── service.go
│   │   ├── sync/
│   │   │   └── service.go
│   │   ├── uploads/
│   │   │   └── service.go                 # Chunk upload/download + resume
│   │   ├── crypto/
│   │   │   ├── encryptor.go               # Data encryption
│   │   │   ├── key_manager.go             # Master-key + period keys
│   │   │   └── reencrypt.go               # Batch re-encryption
│   │   └── validation/
│   │       └── service.go
│   │
│   └── jobs/
│       └── reencrypt/
│           └── job.go                     # Background key rotation and re-encryption
│
├── pkg/
│   ├── clientcore/                        # Shared client core
│   │   ├── auth.go
│   │   ├── records.go
│   │   ├── sync.go
│   │   ├── cache.go
│   │   └── uploads.go
│   ├── apiclient/
│   │   ├── grpc/
│   │   │   └── client.go
│   │   └── http/
│   │       └── client.go
│   ├── cache/
│   │   ├── metadata.go
│   │   ├── records.go
│   │   ├── pending.go
│   │   └── uploads.go                     # Incomplete uploads and downloads
│   └── buildinfo/
│       └── info.go                        # Version and build date
│
├── migrations/
│   ├── 20260321000001_init_schema.sql      # goose: Up and Down in the same file
│   ├── 20260321000002_sessions.sql
│   ├── 20260321000003_uploads.sql
│   └── 20260321000004_key_versions.sql
│
├── tests/
│   ├── integration/
│   │   ├── grpc/
│   │   ├── http/
│   │   └── tls/
│   └── e2e/
│       ├── cli/
│       ├── sync/
│       ├── uploads/
│       └── reencrypt/
│
├── .github/
│   └── workflows/
│       ├── test.yml
│       └── lint.yml
│
├── .gitignore
├── .golangci.yml
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

## Design considerations

### 1. Keep models independent of the transport layer
`internal/models` and `internal/services` must be independent of HTTP and gRPC details.
Both transports use the same use-case layer.

### 2. Give HTTP and gRPC equal support
The approved plan calls for a full, independent HTTP API. A gateway wrapper alone is insufficient.
Use dedicated endpoint packages in `internal/api/`, a separate `internal/rpc/` directory, and separate integration tests for each transport.

### 3. Organize the HTTP layer by endpoint
Give each HTTP endpoint its own package following the pattern `internal/api/<path joined with underscores>_<version in vN format>_<http-method>`.
Each package must contain at least `handler.go`, `handler_test.go`, and a `mocks/` directory for the dependencies of that endpoint.

### 4. Support chunked uploads from the start
Binary attachments require a dedicated `upload session` model, chunk state tracking, and local recovery after a disconnect.
The domain, services, transport contracts, cache, and tests therefore each have a dedicated place for `uploads`.

### 5. Include key rotation in the core architecture
Implement `key_versions`, `jobs/reencrypt`, and the cryptography services without deferring them as technical debt.
They are required for the MVP.

### 6. Build the shared client core for the CLI and future reuse
`pkg/clientcore` must support the current CLI and remain reusable by the future desktop client.
Design `web` separately at a later stage and preserve this boundary.

## Recommendations for top-level files

### Makefile
Provide at least the following commands.
- `build-server`
- `build-cli`
- `test`
- `test-integration`
- `lint`
- `proto`
- `migrate-up`
- `migrate-down`

### .gitignore
Consider ignoring these additional files and directories.
```gitignore
bin/
dist/
coverage.out
*.db
*.sqlite
configs/config.local.json
configs/tls/*.pem
.env
```

### README.md
The README must describe the current scope.
- `server + cli` as the MVP
- Two transports, gRPC and HTTP REST
- TLS only
- Device-aware sessions
- Resumable chunked uploads for binary data
- No data import or export in the MVP

## Changes to the previous recommendation

### Remove or leave out of the MVP
1. Relying solely on gRPC as the primary transport.
2. Mandatory client-side encryption of the local cache.
3. A separate top-level `cmd/cli/` if the client hierarchy is already defined as `cmd/client/{cli,desktop,web}`.
4. A simplified binary storage model without upload sessions.

### Required additions
1. `rpc/proto/v1/` for gRPC contracts.
2. A package for each HTTP endpoint in `internal/api/`.
3. `internal/services/uploads/` and `internal/models/upload.go`.
4. `internal/services/crypto/key_manager.go`.
5. `internal/jobs/reencrypt/`.
6. `pkg/clientcore/` and `pkg/cache/uploads.go`.
7. `tests/integration/http`, `tests/integration/grpc`, `tests/e2e/uploads`, `tests/e2e/reencrypt`.

## Why this structure better fits the current plan
1. It reflects the actual MVP and updates the earlier assumption that the architecture would use a single transport.
2. It addresses critical decisions such as chunked uploads and key rotation from the start.
3. It leaves room to add `desktop` and `web` without placing extra requirements on the first release.
