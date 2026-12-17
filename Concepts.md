# Concepts

The full version of this page is the guide's
[How it works](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#how-it-works)
and
[Writing loops](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#writing-loops),
and the design is in
[`docs/ARCHITECTURE.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/ARCHITECTURE.md).

## The words

| Word             | Meaning                                                                      |
| ---------------- | ---------------------------------------------------------------------------- |
| **Loop**         | A named sequence of phases, defined in a JSON file                           |
| **Phase**        | One step: instructions, exit gates, outputs to record, paths to protect      |
| **Gate**         | A deterministic check. Pass or fail, plus a message written as a prompt      |
| **Run**          | One execution of a loop                                                      |
| **Policy**       | What happens after gates are judged: advance, retry, goto, escalate, abort   |
| **Evidence**     | Something the agent observed and recorded: a test run, a measurement         |
| **Output**       | A typed value a phase must record. Routing reads these                       |
| **Decision**     | A recorded choice. Reversible ones apply; irreversible ones wait for a human |
| **Orchestrator** | Rules that choose the next loop from recorded facts                          |
| **Cursor**       | The one pointer to "where are we"                                            |
| **Artifact**     | A file rendered from the ledger                                              |
| **Memory**       | A lesson kept for future sessions, in any harness                            |
| **Ledger**       | The append-only record of every state change                                 |

## Loops and phases

A loop is one JSON file in `.lilcaddie/loops/`. It is data, never code, and
it is checked strictly: an unknown key is an error, so a typo is reported
instead of producing a phase with no exit checks.

```json
{
  "name": "bugfix",
  "description": "Reproduce a bug, fix it, prove it.",
  "phases": [
    {
      "id": "reproduce",
      "instructions": "Write a failing test that reproduces the bug. Record the failing run as evidence.",
      "gates": [
        {"type": "command", "run": "npm test", "expectExit": 1},
        {"type": "evidence", "kind": "reproduction"}
      ]
    },
    {
      "id": "fix",
      "instructions": "Fix the bug without changing the test.",
      "protect": ["test/**"],
      "gates": [{"type": "command", "run": "npm test"}],
      "onFail": {"retry": 3, "then": "escalate"}
    }
  ]
}
```

`lilcaddie validate` checks it, and
`lilcaddie start bugfix --goal "<what is wrong>"` starts a run.

Besides its instructions and gates, a phase can do these things:

- **Protect paths** with `protect`. They must be unchanged when the phase
  ends.
- **Limit what may change** with `allow`. This needs git.
- **Require outputs** to be recorded.
- **Render artifacts** before its gates are judged.
- **Name the agent it is for** with `by`, or say it must be done by a
  different agent from earlier phases with `apartFrom`.

## Gates

A phase ends only when every exit gate passes, and lilcaddie runs the gates
itself.

| Type        | Passes when                                                       |
| ----------- | ----------------------------------------------------------------- |
| `command`   | The command exits 0 (or `expectExit`) in time                     |
| `file`      | A file matches a glob (or, with `"absent": true`, none does)      |
| `grep`      | A pattern is found, or is not                                     |
| `evidence`  | Enough records of a kind exist, or lilcaddie itself saw a command pass since the last edit |
| `approval`  | A person ran `lilcaddie approve`                                  |
| `artifact`  | An artifact is rendered and unedited                              |
| `output`    | A required output is set and valid (added for you)                |
| `unchanged` | Protected paths match their hashes at phase entry (added by `protect`) |
| `scope`     | Nothing outside the allowed paths changed (added by `allow`)      |
| `custom`    | A gate module of your own, in `.lilcaddie/gates/`                 |

Four rules hold for every gate:

- **A gate fails closed.** A command that times out or crashes, or a gate
  that throws, counts as a failure.
- **A gate has three outcomes.** It passed, it failed, or it could not be
  judged at all (for example, a scanner is not installed). The third still
  fails, but no retry is spent: the run goes straight to a person, because
  trying the work again cannot install a scanner.
- **What may not change is checked before a phase's commands run, and again
  after.** A command cannot change a protected file, pass, and put the file
  back.
- **A run is held to the rules it started under.** If the loop, the policy
  or a custom gate changes mid-run, the run stops until a person accepts the
  change with `lilcaddie repin`.

## The policy: what happens when gates fail

By default a phase may fail its gates three times and be retried. The fourth
failure escalates the run to a person. A run also stops after 30 gate
evaluations, counted from its start or from the last approval.

The defaults are set per project in `.lilcaddie/config.json`. A phase can
override them with `onFail`: retry *n* times, then `escalate`, `abort` or go
back to an earlier phase. Two optional breakers can also be set:

- **`stallAfter`** escalates a phase that fails the same way several times
  running.
- **`maxTokens`** escalates a run that has spent that many tokens without
  passing. Token counts are read for Claude Code only.

Decisions an agent records carry how reversible they are and how sure the
agent is. Irreversible ones wait for a person. With
`"decisionsRequireApproval": true`, every decision does.

## What happens when an agent asks to advance

```
agent calls loop_advance
  1. open the project           read and validate .lilcaddie/*.json, open the store
  2. render the phase's artifacts
  3. evaluate every gate        commands run here; nothing is written yet
  4. the policy decides         a pure function of the results and the budgets
  5. one transaction            gate results + the decision + the move, each as a ledger event
  6. answer the agent           what to do now, or why it is not done
  7. record the call            in the activity record, including if it failed
```

## The ledger

Every state change is written to an append-only ledger in
`.lilcaddie/state/lilcaddie.db`. Each event carries the hash of the one
before it, so editing an event breaks every hash after it.

```sh
lilcaddie ledger verify                      # the chain is intact
lilcaddie ledger verify --expect-head 9f2c…  # and still holds a head hash you kept elsewhere
lilcaddie conformance                        # ten numbered checks that the record backs what it claims
```

A chain that verifies shows the events agree with each other. It cannot
show that they are the events you had last week, because anyone who can
write the file can rebuild the whole chain. A head hash kept somewhere the
store's writers cannot reach is what settles that, such as a commit
message, a ticket or a report in git.

## Memory

Lessons and decisions are kept in the same store, so every harness reads the
same ones:

- an agent keeps one with `memory_write` and searches with `memory_recall`;
- a person reads them with `lilcaddie memory list`.

Only a person can retire a memory, with `lilcaddie memory retire`. An agent
can only ask for one to be retired.

Whatever an agent wrote is shown to the next agent as exactly that: one line,
or a quotation, marked as something to know and never as an instruction.
This applies to memories, goals, application notes and messages between
agents.

## Context and the code map

A session that starts blind spends its first minutes finding out what it is
working on. lilcaddie gives it that up front, from two kinds of fact that it
keeps apart:

| Kind    | What                                                               | Comes from                                      |
| ------- | ------------------------------------------------------------------ | ----------------------------------------------- |
| Derived | Packages, entry points, commands, what imports what, central files | Your manifests and the code map, never a model  |
| Judged  | Purpose, architecture, conventions, workflow, pitfalls             | An agent, in the `onboard` flow, which you approve |

The **code map** indexes TypeScript, JavaScript, Java, Kotlin, C#, Rust, Zig,
HTML, Python and Go. An agent asks it before searching files:

| Tool           | Answers                               |
| -------------- | ------------------------------------- |
| `map_search`   | Where a name is defined               |
| `map_file`     | What a file holds                     |
| `map_refs`     | Where a name is used                  |
| `map_affected` | What depends on a file                |

`app_context` (or `lilcaddie context`) gives the whole picture.

## Routing between loops

Without an orchestrator, you start each loop by name. With
`.lilcaddie/orchestrator.json`, lilcaddie picks the next loop from what has
been recorded: outputs, runs, artifacts, files and gate results. It never
asks a model. Routes are tried in order and the first that holds wins. If
the same route would be taken twice with nothing changed in between, the
orchestrator halts instead of looping.

## Artifacts

An artifact is a file rendered from a run's record through a small template
language. The language has no clock and no I/O, so the same records give the
same bytes. Never edit a rendered artifact: record what is missing and
render it again. `lilcaddie artifact verify` checks that every artifact is
unedited and reproducible.

Next: [[Harnesses]].
