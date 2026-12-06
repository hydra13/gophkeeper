# GophKeeper

[![CI](https://github.com/hydra13/gophkeeper/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hydra13/gophkeeper/actions/workflows/ci.yml)
[![Tests: unit, integration and E2E](https://img.shields.io/badge/tests-unit%20%7C%20integration%20%7C%20E2E-blue)](#tests)
[![Backend coverage gate: at least 70%](https://img.shields.io/badge/backend%20coverage%20gate-%E2%89%A5%2070%25-blue)](docs/coverage-policy.md)
[![Go 1.25](https://img.shields.io/badge/Go-1.25-00ADD8)](go.mod)

GophKeeper is a Go backend and CLI for storing and syncing passwords, notes, payment cards, and files. The server exposes TLS-only gRPC and REST APIs, encrypts record payloads, and tracks revisions so clients can detect conflicting edits. The server and CLI are the reviewed MVP. Production readiness has yet to be established.

**Stack** · Go · gRPC / Protobuf · chi · PostgreSQL · S3 / MinIO · AES-256-GCM

```mermaid
flowchart LR
    CLI["Go CLI"] -->|"gRPC over TLS"| Server["Go server"]
    REST["REST clients"] -->|HTTPS| Server
    Server -->|"Records and revisions"| DB[(PostgreSQL)]
    Server -->|"File chunks"| S3[(S3 / MinIO)]
```

With the prerequisites installed, run these commands from the repository root. [Local setup](#local-setup)

```sh
make proto-check                       # Generate the Go bindings on a fresh checkout
make test-unit                         # Run Go tests with the race detector
make dev-up && go run ./cmd/server     # Start PostgreSQL, MinIO, then the server
```

## Why this project matters

Saving a note and saving a large file use the same record API but take different storage paths. PostgreSQL holds the note's encrypted payload and revision history. File bytes travel in chunks to S3-compatible storage, with MinIO for local development. Clients can push changes and pull revisions over TLS. The server wraps versioned data keys with a master key so operators can rotate the keys used to encrypt payloads.

## Release status

| Scope | Status |
| --- | --- |
| Reviewed MVP | The March 2026 review verified CLI metadata edits, TLS defaults, startup failure on database or migration errors, and the 70% backend coverage gate. |
| Production use | Use sample data for the walkthrough. The development configuration includes shared keys. Record names, metadata and conflict snapshots are readable in PostgreSQL. The native client's JSON cache contains decrypted payloads and session tokens. |
| Key rotation | The Go key manager exposes rotation and retirement methods. Operators must invoke them from code. The re-encryption worker requires dependencies that the default server startup does not supply. |
| Outside the MVP | TUI, Web, and Desktop are prototypes. The browser uses REST directly. The Go HTTP client adapter is a stub. OTP/TOTP and data import/export remain backlog items. |

See the [release-readiness review](docs/release-readiness.md) for the recorded checks and their scope.

## Local setup

Install Go 1.25 or newer, Make, the Protocol Buffers compiler (`protoc`), and Docker with the Compose plugin. The following commands install the two Go generators used in CI. If you have set `GOBIN`, add that directory to your path.

```sh
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.36.11
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.6.1
export PATH="$(go env GOPATH)/bin:$PATH"
```

Run the three commands at the top of this page. Compose creates the `gophkeeper-dev` bucket. On startup the server reads the [development configuration](configs/config.dev.json) and applies the embedded PostgreSQL migrations.

### Try the CLI

In a second terminal at the repository root, check HTTPS and build the CLI. The health endpoint returns `{"status":"ok"}`.

```sh
curl --cacert configs/certs/dev.crt https://localhost:8080/api/v1/health
make build-client-cli
./bin/client register demo@example.com
./bin/client login demo@example.com
./bin/client add text "Travel note" "Gate B4" --metadata "demo"
./bin/client list text
./bin/client get name "Travel note"
./bin/client sync
```

Registration and login prompt for a password. The CLI connects to `localhost:9090` over gRPC and trusts `configs/certs/dev.crt` when run from the repository root. Set `GK_GRPC_ADDRESS` and `GK_TLS_CERT_FILE` for another server or CA. The CLI requires a certificate.

To change only the metadata, keep the record name and omit the payload. Pass an empty string to clear the metadata.

```sh
./bin/client update name "Travel note" "Travel note" --metadata "boarding"
./bin/client update name "Travel note" "Travel note" --metadata ""
```

Use `./bin/client add binary <name> <file-path>` to upload a file and `./bin/client get name <name> <output-path>` to download it. Stop the server with Ctrl+C and stop the development services with `make dev-down`.

<details>
<summary>Server configuration and REST API reference</summary>

Set `GK_CONFIG` to use another JSON configuration file. Environment variables override the file, and command-line flags take precedence over both.

| Settings | Environment variables |
| --- | --- |
| HTTPS and gRPC listeners | `GK_SERVER_ADDRESS`, `GK_GRPC_ADDRESS` |
| TLS certificate and private key | `GK_TLS_CERT_FILE`, `GK_TLS_KEY_FILE` |
| PostgreSQL and server-side keys | `GK_DATABASE_DSN`, `GK_JWT_SECRET`, `GK_MASTER_KEY` |
| Blob storage | `GK_BLOB_PROVIDER=local` with `GK_BLOB_PATH`, or `GK_BLOB_PROVIDER=s3` with endpoint, bucket, region and credentials |

The local MinIO API listens on port 9000 and its console on port 9001. [Example storage configuration](configs/config.dev.json)

All REST routes use the prefix `/api/v1`. Record, sync and upload requests require an access token in the `Authorization: Bearer <token>` header.

| Operation | Routes |
| --- | --- |
| Health and authentication | `GET /health` and `POST /auth/{register,login,refresh,logout}` |
| Records | `GET` or `POST /records` and `GET`, `PUT` or `DELETE /records/{id}` |
| Sync | `POST /sync/push` and `POST /sync/pull` |
| File transfer | `POST /uploads`, `GET /uploads/{id}`, `POST /uploads/{id}/chunks`, `GET /uploads/{id}/chunks/{index}` and `GET /records/{id}/binary` |

</details>

## Clients in action

The CLI adds a note with metadata, reads it back by name, and syncs with the server.

![CLI showing the add, get and sync commands for a release note](docs/media/cli.png)

<details>
<summary>Explore the TUI, Web and Desktop prototypes</summary>

**TUI** · Select a record to see its payload and metadata alongside the list. Run `make build-client-tui`, then `./bin/client-tui`.

![Terminal UI with a travel note selected and its contents visible](docs/media/tui.png)

**Web** · The React client reads the selected note over REST. With the backend running, use `make dev-client-web` and open `http://localhost:34116`.

![Web workspace with two records and the contents of the selected note](docs/media/web-workspace.png)

**Desktop** · The Wails client adds a binary attachment by file path. This view was captured in the browser through the Wails development server with live Go bindings. On macOS, `make build-client-desktop` builds the frontend and native binary. [Desktop client source](cmd/client/desktop)

![Desktop Add record form with a sample file selected](docs/media/desktop-add.png)

</details>

## Tests

| Command | What it checks |
| --- | --- |
| `make test-unit` | Go tests across the repository with the race detector. |
| `make test-e2e` | Record metadata round trips through an in-process gRPC server. |
| `make test-integration` | PostgreSQL repository, sync, upload and re-encryption behavior, plus S3 storage when configured. |
| `make cover-check` | At least 70% statement coverage across `cmd/server` and `internal`, excluding mocks and generated bindings. Requires `bc`. |

For integration tests, use a **disposable PostgreSQL database**. The suite clears its tables. With the Compose services running, create a separate test database once, then run:

```sh
docker compose exec -T postgres createdb -U postgres gophkeeper_test
GK_TEST_DATABASE_DSN='postgres://postgres:postgres@localhost:5432/gophkeeper_test?sslmode=disable' \
GK_TEST_MINIO_ENDPOINT=http://localhost:9000 make test-integration
```

CI also checks formatting, lint, Protobuf generation and a CLI build. See the [CI workflow](.github/workflows/ci.yml) and [coverage policy](docs/coverage-policy.md).

## Explore the implementation

| Area | Entry points |
| --- | --- |
| API contracts | [gRPC service definitions](rpc/proto/v1) · [REST routes](internal/app/server.go) · [HTTP handlers](internal/api) |
| Record lifecycle | [Server services](internal/services) · [PostgreSQL repository](internal/repositories/database) · [Schema migrations](migrations) |
| Keys and files | [Key manager](internal/services/keys) · [Re-encryption worker](internal/jobs/reencrypt) · [Blob storage](internal/storage) |
| Client sync | [Shared Go client](pkg/clientcore) · [Local cache](pkg/cache) · [CLI commands](cmd/client/cli/commands) |
