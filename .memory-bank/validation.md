# Project validation against the original concept

Review date: 2026-03-30

Sources and local checks used for the review
- `.memory-bank/project-idea.md`
- the current source code in the repository
- `README.md`, `docs/release-readiness.md`, and the `Makefile`
- local runs of `go test ./...`, `go vet ./...`, and `golangci-lint run`

## Summary

The project **partially conforms** to the original concept. Several significant gaps and issues remain.

## Requirements confirmed as met

- The system has a client-server architecture with a CLI client and a server.
- It supports registration, authentication, CRUD operations for secrets, synchronization, and handling of binary data and bank cards.
- The CLI provides its version and build date (`pkg/buildinfo/info.go`).
- The project has tests. Both `go test ./...` and `go vet ./...` pass locally.

## Gaps and issues

### 1. The CLI does not let users save record metadata

This directly conflicts with the specification, which requires support for storing arbitrary text metadata with any type of data (`.memory-bank/project-idea.md:35`).

Findings
- The record model has a `Metadata` field. The CLI displays it but neither prompts for it nor accepts it as user input: `cmd/client/cli/main.go:198-199`.
- The `add` and `update` commands accept only `type`, `name`, and `data`. They have no separate input or flag for metadata: `cmd/client/cli/main.go:55-72`, `cmd/client/cli/main.go:262-291`, `cmd/client/cli/main.go:465-520`.

Impact
- The server and data model support metadata, but users of the primary MVP client have no way to use it.

### 2. The CLI defaults conflict with the TLS-only server and the README quick start

This affects functionality and conflicts with the documented security design.

Findings
- The server runs gRPC exclusively over TLS: `internal/app/server.go:286-313`.
- When `TLSCertFile` is empty, the CLI's gRPC client uses `insecure.NewCredentials()`: `pkg/apiclient/grpc/client.go:33-36`, `pkg/apiclient/grpc/client.go:43-51`.
- The CLI does not pass `TLSCertFile` at all when creating the client: `cmd/client/cli/main.go:80-86`.
- The CLI connects to `localhost:4400` by default: `cmd/client/cli/main.go:135-139`.
- The README gives `:9090` as the server's gRPC address and instructs users to start the CLI without separately configuring TLS, the certificate path, or the address: `README.md:82-84`, `README.md:107-114`.

Impact
- The CLI and server defaults disagree on both the port and the TLS configuration.
- The current README quick start is ambiguous and most likely cannot be reproduced without additional manual configuration.

### 3. The server can start with stubs instead of reporting a startup failure

This behavior is dangerous for a system that stores private data.

Findings
- When the DSN is empty, the server starts with `app.NewStubDeps()` instead of failing: `cmd/server/main.go:53-56`.
- The same happens when the database is unavailable: `cmd/server/main.go:64-67`.
- The same happens when a migration fails: `cmd/server/main.go:69-71`.

Impact
- The application may appear to have started successfully even though its storage and synchronization functions do not work.
- For a password manager, this is too risky and can cause operational failures that are difficult to trace.

### 4. The specification's 70% coverage requirement for "the code across the entire system" is unverified

This puts compliance with `.memory-bank/project-idea.md:53-54` directly at risk.

Findings
- The `Makefile` checks the threshold after excluding some packages and files from the calculation: `Makefile:9-25`.
- `docs/release-readiness.md` claims "coverage >= 70%": `docs/release-readiness.md:11`.
- The coverage artifacts available in the repository contradict that claim:
  - `coverage.out` reports `61.8%`
  - `coverage_clean.out` reports `57.6%`
- Sandbox restrictions required a separate run of `make cover-check` during this review. The command did not return a final figure within the session, so I have no reliable confirmation of 70% coverage across the entire system.

Impact
- I consider the claim that "the coverage requirement has been met" **unverified** and, given the available coverage artifacts, probably **false**.

## Inaccuracies and questionable claims in the documentation

### 5. `docs/release-readiness.md` appears overly optimistic

Findings
- The document states "Ready for MVP release" and claims that all criteria have been met: `docs/release-readiness.md:5`, `docs/release-readiness.md:52-54`.
- The findings above confirm problems with CLI metadata, the CLI's TLS and port settings, and server startup in stub mode.
- My local `golangci-lint run` failed with the following error:
  - `Running error: context loading failed: no go files to analyze: running go mod tidy may solve the problem`

Impact
- The release readiness document needs further verification before it can serve as a reliable account of the project's actual state.

## Overall conclusion

Measured against the original idea, the basic password manager MVP in the repository is **largely in place**. At a minimum, the following work remains.
- Full metadata support in the CLI.
- Consistent, working TLS/gRPC defaults for the CLI.
- Server startup that fails fast instead of falling back to stubs.
- A transparent calculation confirming that test coverage meets the minimum of 70%.
