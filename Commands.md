# Commands

Every command is in the guide's
[command reference](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#command-reference).
`lilcaddie <command> --help` shows a command's usage.

Exit codes are:

- `0`: ok;
- `1`: error;
- `2`: "not yet", meaning gates or a verification are failing.

## Everyday

| Command                                  | Does                                                      |
| ---------------------------------------- | --------------------------------------------------------- |
| `lilcaddie status`                       | Where the run stands and what to do now                   |
| `lilcaddie start <loop> --goal "<text>"` | Starts a run of a loop                                    |
| `lilcaddie check`                        | Evaluates the gates without moving the run                |
| `lilcaddie advance`                      | Runs the phase's gates; moves on, or says what is missing |
| `lilcaddie evidence add <kind> "<text>"` | Records something observed                                |
| `lilcaddie observe --kind <kind> -- <command>` | Runs a command and records what lilcaddie saw itself |
| `lilcaddie view`                         | Opens the live dashboard on `127.0.0.1`                   |
| `lilcaddie brief`                        | What needs you, what is running, what ended               |
| `lilcaddie report`                       | What happened over the last day, as one page              |
| `lilcaddie usage`                        | Tokens by run and by phase (read for Claude Code only)    |
| `lilcaddie ask "<question>"`             | Searches the guide. A search, not a model                 |
| `lilcaddie doctor`                       | Checks the installation and the project; changes nothing  |

## Setting up

| Command                          | Does                                                           |
| -------------------------------- | -------------------------------------------------------------- |
| `lilcaddie install`              | Installs lilcaddie in your own harness settings, for every repository |
| `lilcaddie setup`                | Sets a repository up for the harnesses in use                  |
| `lilcaddie update`               | After upgrading, refreshes what lilcaddie wrote                 |
| `lilcaddie demo`                 | Runs one small loop in a temporary folder                       |
| `lilcaddie validate`             | Checks every definition; changes nothing                        |
| `lilcaddie flow list` / `flow install <name>` | Lists the flows / installs one                     |
| `lilcaddie sync`                 | Writes skills and commands out for each harness                 |
| `lilcaddie index`                | Builds or refreshes the code map                                |

## Checking the record

| Command                     | Does                                                                  |
| --------------------------- | --------------------------------------------------------------------- |
| `lilcaddie ledger query`    | Reads the history                                                     |
| `lilcaddie ledger verify`   | Checks the hash chain, and optionally a head hash you kept            |
| `lilcaddie conformance`     | Ten numbered checks that the record backs what it claims              |
| `lilcaddie artifact verify` | Checks every rendered artifact is unedited and reproducible           |
| `lilcaddie activity`        | Every tool call and command, newest first                             |

Read commands such as `status`, `check`, `advance`, `doctor` and
`ledger query` take `--json`.

## Only a person may run these

These commands are refused inside an agent's process. lilcaddie gives the
agent no tool for any of them.

| Command                                 | Does                                                            |
| --------------------------------------- | --------------------------------------------------------------- |
| `lilcaddie trust`                       | Agrees to what this repository's loops and gates would run      |
| `lilcaddie approve` / `reject`          | A decision on a phase or a decision that waits for one          |
| `lilcaddie abort`                       | Ends a live run                                                 |
| `lilcaddie resume`                      | Releases a paused run                                           |
| `lilcaddie reset`                       | Begins a new piece of work after `$done` or a halt              |
| `lilcaddie repin`                       | Accepts, for one run, a change to the policy, invariants or a custom gate |
| `lilcaddie break-glass`                 | Allows a change to an invariant file, for one run and a limited time |
| `lilcaddie memory retire`               | Stops a memory being shown to later sessions                    |
| `lilcaddie work accept` / `drop` / `start` | Accepts proposed work, drops it, or starts it in a worktree |
| `lilcaddie key …`, `lilcaddie device …` | Signing keys and passkeys for approvals                         |
| `lilcaddie hooks install` / `uninstall` | Installs or removes the hooks                                   |
| `lilcaddie run`                         | Drives a harness unattended, in the sandbox                     |
| `lilcaddie land`                        | Combines finished branches and judges them together             |

An agent that needs one of these says what waits and stops. Approving from a
phone works through an SSH app, which gives you a real terminal, or for a
repository that keeps its record in the sandbox, through a passkey. Neither
has been tried with a real phone yet.

## In a harness

After `lilcaddie sync`, these work as slash commands:

- `/lilcaddie-status`, `/lilcaddie-next` and `/lilcaddie-audit` work with
  any run;
- `/lilcaddie-brief`, `/lilcaddie-report` and `/lilcaddie-doctor` have the
  agent run those commands and tell you what they say;
- each flow has its own, such as `/lilcaddie-feature` and `/lilcaddie-bug`.
