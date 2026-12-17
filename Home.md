# lilcaddie

**Leave your coding agents working. Come back to work that passes its checks.**

lilcaddie is the control plane for coding agents. It is an MCP server, a set
of hooks and a command line that keep loop state, gates and memory in one
SQLite file **outside** the agent harness. The same piece of work can then
continue across Claude Code, Codex, Gemini CLI, OpenCode and GitHub Copilot
CLI. The harness still runs the model, and lilcaddie decides what has to be
true before the agent is allowed to stop.

It is on npm as [`lilcaddie`](https://www.npmjs.com/package/lilcaddie).

> **Status: early.** Claude Code is the only harness a model has driven a
> loop in. Codex, Gemini CLI, OpenCode and Copilot CLI are expected to work
> from the protocol but **have not been tried**. The [[Status]] page sums up
> what is built, tested and used, and the
> [status table in the guide](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#status)
> is the authority. Read it before relying on a feature.

## The problems it is aimed at

- **An agent says "done" when it is not.** lilcaddie runs the tests and
  checks itself, and sends the agent back with what is missing.
- **What an agent learned dies with the session.** Memory, context and the
  state of the work live in one SQLite file beside your repository. Stop in
  one tool and pick up in another.
- **You end up babysitting.** A run goes on phase by phase and stops only
  where a decision is yours: an approval, or a budget that has run out.

## What it keeps

| It keeps    | What that is                                                                                 |
| ----------- | -------------------------------------------------------------------------------------------- |
| **Loops**   | The phases of a piece of work, as JSON. A phase ends only when its gates pass                |
| **Gates**   | Deterministic checks lilcaddie runs itself: a command's exit code, a file, recorded evidence |
| **Memory**  | Lessons and decisions, readable from any harness                                             |
| **Context** | Where the work stands, what the application is, and where names are defined, given up front  |
| **Ledger**  | An append-only, hash-chained record of every state change, checked by `lilcaddie ledger verify` |

The agent does not decide when it is done. It asks to advance, and lilcaddie
runs the gates and answers.

## How it fits together

```
     you              an agent harness
      │ terminal              │ MCP                │ hooks
      ▼                       ▼                    ▼
┌───────────┐         ┌───────────────┐  ┌────────────────────┐
│ lilcaddie │         │ lilcaddie-mcp │  │ lilcaddie hook ... │
└─────┬─────┘         └───────┬───────┘  └─────────┬──────────┘
      └───────────────────────┼────────────────────┘
                              ▼
                   ┌─────────────────────┐   .lilcaddie/loops/*.json
                   │   @lilcaddie/core   │ ◄ .lilcaddie/config.json
                   └──────────┬──────────┘
                              ▼
                .lilcaddie/state/lilcaddie.db   one SQLite file
```

Three thin interfaces sit over one engine. None of them holds state: each
command, tool call or hook opens the project, does one thing and closes it.

## On this wiki

| Page                  | For                                                                    |
| --------------------- | ---------------------------------------------------------------------- |
| [[Getting Started]]   | Installing it, trying the demo, setting up a repository, a first loop |
| [[Concepts]]          | Loops, phases, gates, the policy, the ledger, memory and the code map |
| [[Harnesses]]         | How lilcaddie connects to each harness, and how far each has been tried |
| [[Flows]]             | The sixteen ready-made loops, and how far each has been run           |
| [[Commands]]          | The everyday commands, and the ones only a person may run             |
| [[Security]]          | Each measure, what it is aimed at, and its limits                     |
| [[Status]]            | What is built, what is tested, and what is not tried yet              |
| [Packages](Packages)  | The two apps and seven packages: what each is for and how they fit    |
| [[Contributing]]      | Building lilcaddie from a clone and making a change                   |

The wiki is a short introduction. The full manual is
[`docs/GUIDE.md`](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md),
and `lilcaddie ask "<question>"` searches it from the command line. Where the
wiki and the guide disagree, the guide is right.
