# Task 1. Repository structure and MVP scope

## Status
Completed.

## Goal
Align the repository with the target layout in `.memory-bank/structure-recommendations.md` and document the MVP scope. The first release includes only `server + cli`.

## Description
The current backlog should stay within the scope of the project described in `.memory-bank/project-idea.md` and `.memory-bank/plan.md`. Align the repository layout, create the directories the MVP needs, and add only structural placeholders for `desktop` and `web`. Business logic is outside the scope of this task.

## Steps
1. Compare the current repository structure with `.memory-bank/structure-recommendations.md` and list the differences.
2. Align the layout with the target structure, which includes `cmd/server`, `cmd/client/cli`, `internal/models`, `internal/services`, `internal/rpc`, `api`, `rpc/proto/v1`, `pkg/apiclient`, `pkg/clientcore`, `pkg/cache`, `migrations`, and `tests`.
3. Create structural placeholders for post-MVP work in `cmd/client/desktop`, `cmd/client/web`, `tests/integration`, and `tests/e2e`.
4. Check that the directory structure clearly shows that `desktop` and `web` are outside the MVP.
5. Update comments and README sections where needed to state that the MVP includes `server + cli` and that `desktop/web` belongs in the backlog.

## Acceptance criteria
- [x] The MVP directory structure matches `.memory-bank/structure-recommendations.md`.
- [x] `cmd/server` and `cmd/client/cli` have separate entry point directories.
- [x] `cmd/client/desktop` and `cmd/client/web` contain only structural placeholders, with no product logic.
- [x] The domain, transport, and application layers use separate packages.
- [x] The documentation states that the MVP includes only `server + cli`.
