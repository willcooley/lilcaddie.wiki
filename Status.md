# Status

lilcaddie is **early**. It is on npm as
[`lilcaddie`](https://www.npmjs.com/package/lilcaddie) (the command line,
from 0.1.0) and [`@lilcaddie/mcp`](https://www.npmjs.com/package/@lilcaddie/mcp)
(the MCP server on its own, from 0.1.1). It is tested on Windows 11 on the
machine it is written on, and CI runs the test suite on Linux and Windows
for every push.

This page is a summary. The
[status table in the guide](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#status)
is the authority, row by row. Read it before relying on a feature.

## Built, tested and used

The following have been used on lilcaddie's own repository or driven by a
model:

- **The core.** The store and its hash-chained ledger, loops, the ten gate
  types and the policy, runs, evidence, outputs, decisions, human approval,
  the orchestrator, memory, rendered artifacts, and the activity record of
  every call.
- **The `lilcaddie` command line**, used on lilcaddie's own repository.
- **The code map** (TypeScript, JavaScript, Java, Kotlin, C#, Rust, Zig,
  HTML, Python, Go) and the application profile behind `app_context`, used
  on lilcaddie's own repository.
- **The MCP server's thirty tools**, driven by a model in Claude Code.
- **Hooks in Claude Code.** Every hook has run, in two short headless
  sessions on Windows.
- **The `onboard` flow**, run once in Claude Code and approved by a person.
- **The `tune` flow**, run once with a person on a throwaway repository.
- **The viewer (`lilcaddie view`)**, used on lilcaddie's own repository, in
  Chrome on Windows only.
- **The Docker sandbox and the unattended driver (`lilcaddie run`).** Claude
  Code has worked inside the sandbox, and been driven through two small
  loops in a real container, on Windows.
- **Driven from a phone, once.** One Claude Code session, steered through
  Remote Control, took lilcaddie's own runs to completion.

## Built and tested, not yet used for real

These pass their tests, often with stand-ins for the real tools, but have
not been used in earnest:

- **Most flows**: `feature`, `bug`, `incident`, `migration`, `tech-debt`,
  `product-idea`, `security`, `teach`, `spike`, `testing`, `pr-sync`,
  `agent-instructions` and `quick` (see [[Flows]]).
- **Teams of agents**: the work queue, file reservations, messages between
  agents, the hub, and the A2A server.
- **Records that travel**: run bundles, and records carried with commits.
  No bundle has crossed machines.
- **`lilcaddie ci` and `lilcaddie land`.** `ci` has never run in a CI job.
- **Working away from the machine**: notices to a push service,
  `lilcaddie away`, the viewer reached from a phone, and approval by
  passkey.
- **`lilcaddie install` in your home directory**, which has not been run in
  a real harness from there.

## Not tried

- **Codex, Gemini CLI, OpenCode and GitHub Copilot CLI.** Their MCP
  entries, hooks and skill layouts follow each harness's documentation. None
  has been run.
- **Two real harnesses on one goal**, whether sharing a run or a driven run.
- **The sandbox's restricted network** with any harness but Claude Code.

## Designed, not built

Agreed work that is not built yet is listed, in order, in
[`docs/ROADMAP.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/ROADMAP.md).
The design and its reasons are in
[`docs/ARCHITECTURE.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/ARCHITECTURE.md).
