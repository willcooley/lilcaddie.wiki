**Package** `lilcaddie` · **Folder** `apps/cli`

The command line, published on npm as
[`lilcaddie`](https://www.npmjs.com/package/lilcaddie). It starts and
inspects agent loops, and it holds the commands only a person may run:
approve, reject, abort, trust and the rest.

Source and full README:
[`apps/cli`](https://github.com/willcooley/lilcaddie/tree/develop/apps/cli).

## Using it

```sh
npm install -g lilcaddie   # puts `lilcaddie` and `lilcaddie-mcp` on your PATH
lilcaddie install          # adds the MCP server, hooks and commands to each harness you have
lilcaddie demo             # one small loop in a temporary folder
```

The package includes the MCP server as `lilcaddie-mcp`, so you do not also
need [[@lilcaddie/mcp|Package-mcp]]. Don't install both globally: npm
refuses the second, because both provide a command named `lilcaddie-mcp`.

The commands themselves are on the [[Commands]] page.

Exit codes are:

- `0`: success;
- `1`: error;
- `2`: "not yet", meaning gates are failing and the run did not advance.

## How it is laid out

```
src/
  bin.ts        the executable: wires stdin/stdout to runCli
  cli.ts        finds the command, runs it, records it in the activity record
  command.ts    what a command is; exit codes; helpers commands share
  theme.ts      colours a line on its way to a terminal
  banner.ts     the name in block letters, shown by help and install
  secret.ts     reads a passphrase at a terminal, with nothing echoed
  self.ts       how to start this program and the MCP server, for install and setup
  index.ts      the package's exports
  commands/     one file per group of commands
```

`runCli` takes its arguments, working directory and output as parameters
and returns an exit code. That way commands are tested in-process, without
starting a program.

**To add a command:** add an entry to its group in `commands/`. It is listed
in `help` and dispatched automatically. A new group is a new file plus one
line in `cli.ts`. `commands/README.md` walks through how a command line
runs.

## Two builds of the same program

`pnpm build` compiles `src/` to `dist/` with `tsc`. Then `scripts/bundle.mjs`
bundles `dist/bin.js`, and everything it imports, into one file:
`dist/lilcaddie.js`. That file is what `lilcaddie` runs. It starts in about
a quarter of the time, which matters because a harness starts it for every
hook.

| File                    | Is                                                                   |
| ----------------------- | -------------------------------------------------------------------- |
| `dist/bin.js`           | The unbundled program; imports the other packages                    |
| `dist/lilcaddie.js`     | The same program in one file                                         |
| `dist/lilcaddie-mcp.js` | The MCP server in one file; only the sandbox image runs it           |
| `dist/drizzle/`         | The store's migrations, copied beside the bundle                     |
| `dist/grammars/`        | The code map's tree-sitter grammars                                  |
| `dist/viewer/`          | The viewer's page, from `packages/viewer`                            |
| `dist/flows/`           | The built-in flows, from `packages/harness`                          |

`pnpm dev` keeps both builds up to date. Without the bundling half, a hook
would go on running the bundle from the last `pnpm build`.

`better-sqlite3` is a native addon and stays outside the bundle. Tests run
against `src/`, never the bundle, so after changing how the bundle is built,
run a command through `dist/lilcaddie.js` by hand.

In CI, `scripts/ci-trial.mjs` runs the bundle against a throwaway repository
and four pull requests, checking what `lilcaddie ci` prints and exits with.
