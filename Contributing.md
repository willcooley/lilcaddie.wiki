# Contributing

This applies to people and to agents alike. The binding version is
[`CONTRIBUTING.md`](https://github.com/willcooley/lilcaddie/blob/develop/CONTRIBUTING.md)
in the repository.

## Building from a clone

With [mise](https://mise.jdx.dev) installed, one command builds everything:

```sh
git clone https://github.com/willcooley/lilcaddie.git
cd lilcaddie
mise run setup
```

It installs pnpm and a Node for the build, for this folder only. Then it
installs the dependencies, builds, and runs `lilcaddie demo` as a check.

Without mise, you need Node 22.18 or newer and pnpm 10:

```sh
pnpm install
pnpm build
```

Either way, Node 22.18 or newer has to be on your `PATH` afterwards.
lilcaddie's launchers, hooks and MCP server start `node` from whichever
repository they are used in.

To run your build by name, run:

```sh
node apps/cli/dist/lilcaddie.js install --add-to-path
```

This writes launchers to `~/.lilcaddie/bin` and puts that folder on your
own `PATH`.

## Commands

| Command                                     | Does                                        |
| ------------------------------------------- | ------------------------------------------- |
| `pnpm build`                                | Compile every package, in dependency order  |
| `pnpm dev`                                  | Compile in watch mode                       |
| `pnpm test`                                 | Run the test suites                         |
| `pnpm lint`                                 | Type-aware Oxlint                           |
| `pnpm format`                               | Format with Prettier                        |
| `pnpm verify`                               | Build, typecheck, lint, test, format check  |
| `pnpm --filter @lilcaddie/core test`        | One package's tests                         |
| `pnpm --filter @lilcaddie/core db:generate` | Regenerate migrations after a schema change |

**`pnpm verify` must exit 0 before a change is called done.**

## Where things go

```
apps/cli             the command line (`lilcaddie`)
apps/mcp             the MCP server (`lilcaddie-mcp`)
packages/shared      zero-dependency primitives: errors, hashing, ids, env
packages/core        the engine: store, loops, gates, orchestrator, memory, artifacts
packages/harness     hook adapters, setup, sync, the flows, the sandbox
packages/viewer      the dashboard behind `lilcaddie view`
packages/testing     helpers shared by the test suites
docs/                the guide, architecture, engineering rules, roadmap
site/                the project's web page
```

Each package has a page here:

- [[lilcaddie|Package-cli]] and [[@lilcaddie/mcp|Package-mcp]];
- [[@lilcaddie/core|Package-core]] and [[@lilcaddie/harness|Package-harness]];
- [[@lilcaddie/viewer|Package-viewer]], [[@lilcaddie/shared|Package-shared]]
  and [[@lilcaddie/testing|Package-testing]].

[[Packages]] has the overview.

Imports point one way. Apps may import packages, packages never import apps,
and `core` imports `shared`, never the reverse. Each package, and each folder
of the engine, has a README saying how to add to it.
[`docs/README.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/README.md)
lists them.

## Making a change

1. Read
   [`docs/ENGINEERING.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/ENGINEERING.md).
   It is binding: Google TypeScript style, how outside data and failure are
   handled, and one source of truth per fact. Checks cannot be switched off
   from inside a source file.
2. Find the package the change belongs to. Its README says how to add to it.
3. Write the test with the change. A bug fix comes with a test that fails
   without it.
4. Run `pnpm verify`.

Agents start from
[`AGENTS.md`](https://github.com/willcooley/lilcaddie/blob/develop/AGENTS.md).

## Branches

Work goes to `develop` by pull request, on a branch named
`<kind>/<short-name>`, for example `feature/…`, `fix/…` or `docs/…`. `main`
takes `develop` only, by a merge commit.

A commit subject is one plain sentence saying what is now true, with no type
prefix.

## Ask first

- Adding or upgrading a dependency.
- Changing the `events` table.
- Adding an exception to a lint rule.
- Committing, pushing or publishing.

## License

lilcaddie is released under the
[MIT License](https://github.com/willcooley/lilcaddie/blob/develop/LICENSE).
