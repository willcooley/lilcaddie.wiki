# Packages

lilcaddie is a pnpm monorepo of two apps and seven packages. Each has a
README beside its code saying what it holds and how to add to it. Those
READMEs are the authority; these pages are a way in.

| Package                        | Folder                       | Published                                                       | For                                                                                   |
| ------------------------------ | ---------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [lilcaddie](Package-cli)     | `apps/cli`                   | On npm as [`lilcaddie`](https://www.npmjs.com/package/lilcaddie) | The command line, including the commands only a person may run                        |
| [@lilcaddie/mcp](Package-mcp) | `apps/mcp`                   | On npm as [`@lilcaddie/mcp`](https://www.npmjs.com/package/@lilcaddie/mcp) | The MCP server an agent harness talks to, over stdio                          |
| [@lilcaddie/core](Package-core) | `packages/core`            | Private                                                         | The engine: store, ledger, loops, gates, policy, orchestrator, memory, code map, artifacts |
| [@lilcaddie/harness](Package-harness) | `packages/harness`   | Private                                                         | Hooks for each harness, install, setup, sync, the flows, the sandbox                  |
| [@lilcaddie/viewer](Package-viewer) | `packages/viewer`      | Private                                                         | The live dashboard behind `lilcaddie view`                                            |
| [@lilcaddie/shared](Package-shared) | `packages/shared`      | Private                                                         | Zero-dependency building blocks: errors, hashing, ids, environment, the theme         |
| [@lilcaddie/testing](Package-testing) | `packages/testing`   | Private, never shipped                                          | Helpers shared by the test suites                                                     |
| `@lilcaddie/typescript-config` | `packages/typescript-config` | Private                                                         | The one TypeScript configuration every package extends                                |
| `@lilcaddie/oxlint-config`     | `packages/oxlint-config`     | Private                                                         | The one Oxlint configuration every package extends                                    |

The private packages are not published separately: the command line and
the MCP server are each bundled into one file with what they import.

## Which way imports point

| Package             | Imports, from this repository           |
| ------------------- | --------------------------------------- |
| `apps/cli`          | `core`, `harness`, `viewer`, `shared`   |
| `apps/mcp`          | `core`, `shared`                        |
| `packages/harness`  | `core`, `shared`                        |
| `packages/viewer`   | `core`, `shared`                        |
| `packages/core`     | `shared`                                |
| `packages/testing`  | `shared` (used only by tests)           |
| `packages/shared`   | nothing                                 |

- Apps may import packages; packages never import apps.
- `core` imports only `shared`, and never the reverse.
- `shared` imports nothing from the repository and has no runtime
  dependencies.

This keeps the engine free of any opinion about how it is called. The
command line, the MCP server and the hooks are thin layers over one engine.

## The two configuration packages

**`@lilcaddie/typescript-config`** holds `base.json` and `build.json`, the
compiler options every package extends. A package's `tsconfig.json` is
usually one line. Strictness is policy: a flag is never relaxed to make an
error go away.

**`@lilcaddie/oxlint-config`** is the one [Oxlint](https://oxc.rs) setup.
Each rule enforces a numbered rule in
[`docs/ENGINEERING.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/ENGINEERING.md),
and its message carries that number (`[D1]`, `[G4]`). Lint fails on any
inline `oxlint-disable` or `eslint-disable` comment, so a check cannot be
switched off from inside a source file. A genuine exception goes in that
package's own config, with its reason, and is asked about first.

## Working on a package

```sh
pnpm --filter @lilcaddie/core test      # one package's tests
pnpm verify                             # everything, before calling a change done
```

A new package starts from three files copied from an existing one
(`tsconfig.json`, `tsconfig.build.json`, `oxlint.config.ts`) and a
`package.json` that declares every tool its scripts run. Shared versions are
taken from the `catalog` in `pnpm-workspace.yaml`. See [[Contributing]].
