**Package** `@lilcaddie/harness` · **Folder** `packages/harness`

Translates one hook lifecycle for each agent harness: Claude Code, Codex,
Gemini CLI, OpenCode and Copilot CLI. It also holds what connects
lilcaddie to them: install, setup, `sync`, commands from `agents.toml`, the
sixteen built-in flows, and the sandbox's files and driver. It depends on
[[@lilcaddie/core|Package-core]] and [[@lilcaddie/shared|Package-shared]],
and is private.

Source and full README:
[`packages/harness`](https://github.com/willcooley/lilcaddie/tree/develop/packages/harness).

> **How far it has been tried:** every hook has run inside Claude Code. No
> hook has run in any other harness, Copilot CLI included. Their settings
> and reply shapes follow each harness's documentation. See [[Harnesses]].

## What is in it

| Module                                      | Holds                                                                     |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| `hooks.ts`                                  | `handleHook`: session-start, prompt, stop, pre-tool, pre-search, post-tool, post-tool-failure |
| `config.ts`, `install.ts`, `install_mcp.ts` | The settings each harness needs, and merging them into its files          |
| `user_install.ts`, `scope.ts`               | What lilcaddie keeps in `~/.lilcaddie`; home folder versus one repository |
| `detect.ts`                                 | Which harnesses a repository and machine use                              |
| `sync.ts`                                   | Skills and commands written out in each harness's layout                  |
| `agents_toml.ts`, `commands.ts`             | Reading `agents.toml` (shared with dotagents) and fetching the commands it declares |
| `context_file.ts`                           | lilcaddie's block in `CLAUDE.md`, `AGENTS.md` and `GEMINI.md`             |
| `flows.ts`                                  | Listing, installing and scaffolding flows                                 |
| `git_claim.ts`                              | lilcaddie's step in git's `prepare-commit-msg` hook                       |
| `tokens.ts`                                 | Tokens used, read from the harness's transcript                           |
| `shell_guard.ts`                            | Refuses a git command that would throw away another session's changes     |
| `sandbox*.ts`, `hook_server.ts`             | The sandbox image's files and `docker` arguments, its disk use, runs kept on a record of their own |
| `driver.ts`, `acp.ts`                       | How each harness is started with nobody there, in the sandbox only, and over the Agent Client Protocol |
| `trial.ts`, `trial_checks.ts`               | `lilcaddie harness try`: one real session in a throwaway repository, and what it is judged on |

## How a hook flows

A harness runs `lilcaddie hook <harness> <event>` with its payload as JSON
on stdin. The command line calls `handleHook`:

```
handleHook
  │  parse the payload (anything unreadable is an empty payload)
  │  openProject(payload.cwd)
  ├─ session-start → the status text, as context for the agent
  ├─ prompt        → record what was typed and the tokens used so far; add where
  │                  names in it are defined (no model asked, the prompt unchanged)
  ├─ stop          → engine.advance()
  │                    gates failing → "block": the reason becomes the next prompt
  │                    phase passed  → "block": go on to the next phase
  │                    escalated     → nothing: the agent may stop
  ├─ pre-tool      → deny an edit to a protected or invariant file; send a command
  │                  a gate wants observed through `lilcaddie observe` instead
  ├─ pre-search    → a search for a name the code map knows: add where it is defined
  └─ post-tool     → record the call
  ▼
reply shaped for that harness, printed as one JSON document; exit code always 0
```

**Hooks fail open.** A hook must never trap or break the agent, so any
failure gives an empty reply. Gates still fail closed: the stop hook sends
the agent back only when a gate has positively failed.

Four of the hooks also hand the session messages other agents sent it since
it last looked: session-start, prompt, post-tool and stop. There are at most
twenty at a time, each framed as coming from a peer and not from the person.
A session that is idle is not reached. **None of this has been run inside a
harness.**

## Two places to install

Every installer takes a base directory: a repository's root, or a person's
home directory, which covers every repository. For example, Claude Code's
MCP entry goes in `.mcp.json` in a repository, or `~/.claude.json` for a
person. **No home-directory shape has yet been run in its harness.**

## The flows are generated

`flows/` holds the sixteen built-in flows, and `flows/shared/` the gates and
commands they share. Everything under `flows/`, except
`flows/shared/gates/`, is written by `scripts/flows/`, because the flows
share most of their wording. **Never edit a generated file.** Change the
scripts, then run:

```sh
pnpm --filter @lilcaddie/harness flows:generate   # write the flows
pnpm --filter @lilcaddie/harness flows:check      # fail if any file has drifted
```

A test runs the same check, so a hand edit fails `pnpm verify`. Every
shipped skill and command is named `lilcaddie-<name>`, so none takes a name
someone else's tool already uses.

`fixtures/false-blocks/` holds correct work that a shared gate wrongly
refused once. Each case stays there for good, and the tests run them all.
A gate that blocks correct work is worse than one that misses a fault.

## sync

`sync` reads `.lilcaddie/skills/` and `.lilcaddie/commands/` and plans every
file to write for each harness. It compares each file with the disk and with
`.lilcaddie/sync.lock.json`. A file sync wrote and nobody touched may be
replaced; a file someone else edited stops the sync unless you pass
`--force`. Commands fetched from `agents.toml` are never executed.

## To support another harness

1. Add it to `HARNESS_IDS` in `@lilcaddie/shared`.
2. Fill in each case the compiler then asks for: the reply shapes in
   `hooks.ts`, the settings in `config.ts` and the layout in `sync.ts`.
3. Mark a settings shape verified only for the place (repository or home
   directory) it has been run in.
