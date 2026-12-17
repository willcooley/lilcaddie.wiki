**Package** `@lilcaddie/mcp` · **Folder** `apps/mcp`

lilcaddie's MCP server, published on npm as
[`@lilcaddie/mcp`](https://www.npmjs.com/package/@lilcaddie/mcp). It is the
part an agent talks to. The agent asks where the work stands, records what
it did, and asks to advance; lilcaddie runs the gates and answers. It works
over stdio with any MCP-capable harness.

Source and full README:
[`apps/mcp`](https://github.com/willcooley/lilcaddie/tree/develop/apps/mcp).

## Using it

**You also need the `lilcaddie` command line.** The server serves a
repository that `lilcaddie setup` has set up, and only once a person has
run `lilcaddie trust` there. The [[lilcaddie|Package-cli]] package already
includes this server as `lilcaddie-mcp`, and `lilcaddie install` adds it to
each harness for you.

Use this package on its own to point a harness at the server by package
name. In Claude Code:

```sh
claude mcp add lilcaddie -- npx -y @lilcaddie/mcp
```

In a harness that takes a JSON entry:

```json
{
  "mcpServers": {
    "lilcaddie": {"command": "npx", "args": ["-y", "@lilcaddie/mcp"]}
  }
}
```

The server serves the repository in the directory the harness starts it
in. In a repository with no `.lilcaddie/`, every tool says there is no
project and how to make one.

Only Claude Code has driven a loop through this server. The other harnesses'
entries follow their documentation and have not been tried (see
[[Harnesses]]).

## What an agent does with it

1. `loop_status` first, in every session: where the work stands and what to
   do now.
2. `app_context` before working on the code: what the application is, and
   how it is built and tested.
3. `map_search`, `map_file` and `map_affected` before reading source files:
   the code map.
4. `evidence_add`, `output_set` and `decision_record` while working.
5. `loop_advance` when the phase is done: lilcaddie runs the gates and
   decides what happens next.

**There is no tool for approving anything.** Approval is for a person only,
and an MCP server runs inside the agent's process tree.

## How a tool call flows

```
harness (Claude Code, Codex, ...)
  │  JSON-RPC over stdio: tools/call loop_advance {}
  ▼
observe.ts        notes the request and when it arrived
  ▼
MCP SDK           checks the arguments against the tool's schema;
  │               a bad call is answered here and never reaches a handler
  ▼
server.ts  run()  openProject(cwd)         definitions + store + engine, per call
  │               handler → engine method  (engine.advance(), ...)
  │               close                    on every path
  │               text result, or { isError: true, text: "what happened → what to do" }
  ▼
observe.ts        sees the reply; serve.ts records it in the activity record
  ▼
harness
```

| Module       | Holds                                                                      |
| ------------ | -------------------------------------------------------------------------- |
| `bin.ts`     | The executable: serves the project in the current directory                |
| `server.ts`  | `createMcpServer`: the thirty tools                                        |
| `build.ts`   | `watchBuild`: refuses once the code on disk is not what this server loaded |
| `observe.ts` | Watches the transport so every call is recorded, even rejected ones        |
| `serve.ts`   | `connectRecorded`: a server plus that recording                            |

Three rules are kept here:

- **The project is opened per call and never held.**
- **A tool never throws to the client.** It returns an error result
  instead, saying what happened and what to do.
- **Nothing but protocol messages is ever written to stdout.**

A running server refuses to answer once lilcaddie has been rebuilt or
upgraded under it (`E_STALE_SERVER`). That stops an old server from going on
judging gates by rules that have since been fixed.

**To add a tool:** register it in `server.ts`, reusing the engine's input
schema where one exists. A tool's description is a contract with the agent,
so change one deliberately.

## Building

`pnpm build` compiles `src/` to `dist/`. Then `scripts/bundle.mjs` bundles
the server into `dist/lilcaddie-mcp.js`, with the store's migrations and the
code map's grammars beside it. That bundle is what this package publishes.
From a clone, a harness can start `node apps/mcp/dist/bin.js`.
