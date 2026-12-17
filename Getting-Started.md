# Getting started

The full version of this page is the guide's
[Setup](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#setup),
[Setting up a repository](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#setting-up-a-repository)
and
[Your first loop](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#your-first-loop).

## Requirements

- **Node 22.18 or newer on your `PATH`.** lilcaddie's launchers, hooks and
  MCP server start `node` from whichever repository you are working in.
- **No C++ toolchain.** The SQLite driver ships prebuilt binaries.

## Install

```sh
npm install -g lilcaddie
lilcaddie install
```

The first line puts two commands on your `PATH`: `lilcaddie`, for you, and
`lilcaddie-mcp`, the MCP server a harness starts.

The second line finds the harnesses on your machine. For each one it adds the
MCP server, the hooks and lilcaddie's own commands to that harness's **own**
settings, so every repository is served. Your other settings are kept.

- `lilcaddie install --dry-run` shows what it would change.
- `lilcaddie uninstall` takes out exactly what it put in.

`install` is a person's command: it is refused inside an agent's process.
The settings it writes in your home directory follow each harness's
documentation. They **have not yet been run in a real harness from there**;
the same settings written into a repository have run in Claude Code.

Check the install:

```sh
lilcaddie help
```

## See it run first

```sh
lilcaddie demo
```

This runs one small loop in a temporary folder and prints each step:

1. a run is started;
2. an attempt to finish too early is sent back with what is missing;
3. the work is done;
4. the run completes;
5. the record is checked.

It takes a few seconds, sets nothing up and touches nothing in the folder you
are in. `--keep` leaves the folder behind so you can look at it.

## Set up a repository

```sh
cd your-repository
lilcaddie setup      # writes .lilcaddie/ and connects your harnesses
lilcaddie trust      # you agree to what this repository's loops may run
lilcaddie doctor     # says what, if anything, still needs fixing
```

`setup` creates `.lilcaddie/` with an example loop and the `feature` and
`onboard` flows. It connects the MCP server and hooks, and builds the code
map of your source tree. It also adds a short block to `CLAUDE.md`,
`AGENTS.md` and `GEMINI.md` telling the agent to ask lilcaddie where things
stand. Only the text between lilcaddie's two markers is ever rewritten.

`trust` is **human-only**. lilcaddie runs nothing a repository defines until
a person has agreed to it at a terminal, and it asks again whenever those
definitions change. Until then the flows' slash commands are not written
into your harness.

To have an agent record what your application is for and how it is built,
run `/lilcaddie-onboard` in your harness, or `lilcaddie start onboard`. The
agent writes five notes, and you correct or approve them.

## Your first loop

```sh
lilcaddie start example --goal "Try lilcaddie"
lilcaddie advance
```

Nothing has been recorded yet, so the gate fails and `advance` exits with
code 2:

```
retry: Gates failed (attempt 1 of 4).
✗ evidence:done — Found 0 "done" evidence record(s) in this phase; 1 required. ...
```

Record the evidence and advance again:

```sh
lilcaddie evidence add done "Ran the example by hand"
lilcaddie advance
```

```
completed: All exit gates of the final phase passed.
```

The run renders a report at `.lilcaddie/reports/<run-id>.md`. Everything that
happened is in the ledger:

```sh
lilcaddie ledger query
lilcaddie ledger verify
```

That is the whole model. An agent does the same through MCP tools:
`loop_status`, then the phase's work, then `evidence_add`, then
`loop_advance`. lilcaddie, not the agent, decides whether the phase is
finished.

## Upgrading

1. Close your harness sessions and the viewer, which run the installed
   package.
2. Run `npm install -g lilcaddie@latest`.
3. Run `lilcaddie update` in each repository you set up.

`update` never replaces a file you have changed.

Next: [[Concepts]].
