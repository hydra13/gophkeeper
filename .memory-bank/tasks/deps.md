# Task Dependencies

## How to read this document
- The `Summary` section explains the recommended task order and the reasoning behind the groups for human readers.
- For automated parsing by a model, use `.memory-bank/tasks/deps_ai.md`.
- The `depends_on` field lists direct dependencies.
- The `blocks` field lists tasks that are best started after the current task.
- The `parallel_group` field identifies the recommended batch of tasks to run in parallel.
- The `mvp` field indicates whether the task is required for the MVP.

## Summary

### Recommended order
1. `task_1`
2. `task_2`
3. `task_3`
4. `task_4`, `task_5`, `task_6`, `task_7`
5. `task_8`, `task_9`
6. `task_10`
7. `task_11`
8. `task_12`, `task_13`
9. `task_14`
10. `task_15`
11. `task_16`
12. `task_17`
13. `task_18`

### MVP critical path
`task_1 -> task_2 -> task_3 -> task_4 -> task_8 -> task_9 -> task_10 -> task_11 -> task_12 -> task_14 -> task_15 -> task_16 -> task_17 -> task_18`

### Dependency notes
- `task_8` deliberately covers only infrastructure bootstrap. Requiring complete persistence and use-case layers would conflict with the order in `plan.md`.
- `task_11` depends on both `task_5` and `task_4` because authentication must be connected to the HTTP and gRPC transport layers at the same time.
- `task_12` covers only the record metadata and attachment reference for `binary` records. The chunk lifecycle stays in `task_13`.

### Tasks that can run in parallel
- After `task_3`: `task_4`, `task_5`, `task_6`, `task_7`
- After `task_11`: `task_12` and `task_13`
- After `task_15`: some smoke and e2e scenarios can be prepared while `task_16` is being finalized

### Features outside the required MVP scope
- A fully implemented `desktop` client
- A fully implemented `web` client
- OTP, TUI, import/export

### Items deliberately excluded from the task backlog
- The plan places `cmd/client/desktop` and `cmd/client/web` after the MVP, so implementing them as product clients does not need a separate task here.
- Creating the empty directories and documenting the post-MVP boundaries belong in `task_1` and `task_18` and do not need a separate implementation task.
