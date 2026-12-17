**Package** `@lilcaddie/core` · **Folder** `packages/core`

The engine: everything lilcaddie does, with no opinion about how it is
called. The command line, the MCP server and the hook adapters are thin
layers over it. Of this repository's packages, it depends on
[[@lilcaddie/shared|Package-shared]] only. It is private, and reaches users
inside the [[lilcaddie|Package-cli]] and [[@lilcaddie/mcp|Package-mcp]]
bundles.

Source and full README:
[`packages/core`](https://github.com/willcooley/lilcaddie/tree/develop/packages/core).
Each folder of the engine has a README of its own, and
[`docs/README.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/README.md#where-the-code-is-explained)
lists them.

## Folders

```
src/
  project/       finds a project, loads its .lilcaddie files, assembles an engine
  engine/        runs a loop against the store
  orchestrator/  routing rules and the working-tree fingerprint
  loop/          loop definitions, gates, the bounded-autonomy policy, the command runner
  memory/        scoped memory with supersession and ranked recall
  codemap/       an index of the source tree: definitions, references, imports
  profile/       what a session is told about the application
  activity/      the record of every tool call and command
  agent/         messages between agents, as ledger events
  hub/           the process that publishes those messages to subscribers
  a2a/           the same agents over the Agent2Agent protocol
  artifact/      the template language and deterministic rendering
  store/         SQLite via Drizzle: schema, migrations, the hash-chained ledger
drizzle/         generated migrations, plus one hand-written
```

A folder imports only from folders below it. There are two exceptions:

- `codemap` and `profile` import each other, because refreshing the map
  refreshes the profile.
- `loop` and `orchestrator` import each other, because the working tree asks
  git through the command runner.

`project` is the only place that knows how to turn files on disk into a
running engine.

## The engine

`Engine` (in `engine/engine.ts`) is the public face. The work is in modules
of plain functions beside it, each taking an `EngineContext`:

| Module          | Does                                               |
| --------------- | -------------------------------------------------- |
| `context`       | Shared types, input schemas, lookups               |
| `signing`       | Signatures, keys, approvers                        |
| `cursor`        | The compare-and-swap pointer to "where are we"     |
| `invariants`    | Protected files, break-glass                       |
| `observe`       | Evidence lilcaddie runs itself                     |
| `runs`          | Start, pause, abort, end                           |
| `run_artifacts` | Render and verify a run's artifacts                |
| `records`       | Evidence, outputs, decisions, approval             |
| `advance`       | Evaluate gates, apply the policy                   |
| `routing`       | The orchestrator's move between runs               |
| `status`        | The read-only view                                 |
| `conformance`   | Checks the record backs its claims                 |
| `history`       | Runs and gate results, across runs                 |
| `describe`      | The status as text                                 |
| `learning`, `tuning`, `track_record` | Lessons drafted from gate results, and how phases came out across runs |

**To add an operation:** write a function in the module it belongs to, then
expose it on `Engine` with one line. A function's signature is stated once,
and `Engine` derives its method from it.

## Two rules that matter most here

- **Every state change is one transaction** that writes a ledger event and
  its table row together. Nothing ever runs `UPDATE` or `DELETE` on
  `events`.
- **The `events` table is never changed without asking.** It is the most
  expensive thing in the repository to change: every ledger already written
  has to go on verifying.

[`docs/ENGINEERING.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/ENGINEERING.md)
explains both; the first is its rule D8.

## Working here

```sh
pnpm --filter @lilcaddie/core test
pnpm --filter @lilcaddie/core db:generate   # after editing src/store/schema.ts
```

The concepts this package implements are on the [[Concepts]] page.
