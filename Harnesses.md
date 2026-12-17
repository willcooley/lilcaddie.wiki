# Harnesses

lilcaddie does not run a model. It plugs into the harness you already use,
in four ways:

- **MCP**: tools the agent calls;
- **hooks**: harness events that call lilcaddie whether the agent asks or
  not;
- **skills**;
- **slash commands**.

The full version of this page is the guide's
[Connecting an agent](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#connecting-an-agent).

## How far each harness has been tried

| Harness     | MCP tools                          | Hooks                                                    | Skills and commands written out |
| ----------- | ---------------------------------- | -------------------------------------------------------- | ------------------------------- |
| Claude Code | **Driven by a model**, in a repository | **Every hook run**, in two short headless sessions on Windows | Used                            |
| Codex CLI   | Not tried                          | Not run                                                  | Layout not tried                |
| Gemini CLI  | Not tried                          | Not run                                                  | Layout not tried                |
| OpenCode    | Not tried                          | A plugin lilcaddie prints for you to save; not run       | Layout not tried                |
| Copilot CLI | Not tried                          | A hooks file in the documented shape; not run            | Layout not tried                |

The four untried harnesses are expected to work from the protocol and from
each harness's documentation. That is an expectation, not a result.
`lilcaddie harness try <harness>` (a person's command) starts one real
session in a throwaway repository and reports which hooks and tools it
honoured. **No trial has been run with a real harness yet.**

## MCP

`lilcaddie install` (for every repository) and `lilcaddie setup` (for one)
write the MCP entry for you. `lilcaddie mcp config <harness>` prints it in
the format each harness reads:

| Harness     | In your own settings                                | In a repository (`--project`)                     |
| ----------- | --------------------------------------------------- | ------------------------------------------------- |
| Claude Code | `mcpServers` in `~/.claude.json`                    | `.mcp.json`                                       |
| Codex CLI   | `[mcp_servers.lilcaddie]` in `~/.codex/config.toml` | `[mcp_servers.lilcaddie]` in `.codex/config.toml` |
| Gemini CLI  | `mcpServers` in `~/.gemini/settings.json`           | `mcpServers` in `.gemini/settings.json`           |
| OpenCode    | `mcp` in `~/.config/opencode/opencode.json`         | `mcp` in `opencode.json`                          |
| Copilot CLI | `mcpServers` in `~/.copilot/mcp-config.json`        | `mcpServers` in `.github/mcp.json`                |

The server gives the agent thirty tools. The main ones:

| Tool                                  | Does                                                            |
| ------------------------------------- | --------------------------------------------------------------- |
| `loop_status`                         | Where the work stands and what to do now. Called first, every session |
| `loop_advance`                        | Declares the phase finished; lilcaddie judges and decides       |
| `gate_check`                          | Evaluates the gates without moving the run                      |
| `evidence_add` / `evidence_observe`   | Records something observed / has lilcaddie run a command and record what it saw |
| `output_set`, `decision_record`       | Records an output, or a choice with its reversibility and confidence |
| `memory_write` / `memory_recall`      | Keeps a lesson / searches what earlier sessions learned         |
| `map_search`, `map_file`, `map_refs`, `map_affected` | The code map                                     |
| `app_context`                         | What the application is                                         |
| `work_list`, `work_propose`, `work_claim` | The work queue                                              |
| `agent_send`                          | A message to another agent, in any harness                      |

**There is deliberately no tool for approving anything.**

## Hooks

MCP tools rely on the agent choosing to call them. Hooks make the harness
call lilcaddie:

- the status is injected when a session starts;
- the agent is sent back once if it tries to stop while gates fail;
- an edit to a protected file is refused before it happens;
- a command a gate wants observed is run through `lilcaddie observe`.

```sh
lilcaddie hooks install claude             # your own settings: every repository
lilcaddie hooks install claude --project   # this repository's settings only
```

Installing hooks is a person's command and is refused inside an agent's
process. Install them in one place only, because with two sets lilcaddie
runs twice for every event.

Hooks always exit 0 and **fail open**: a broken hook never traps the agent.
That also means a harness with no hooks is not held to its gates, except
when the agent asks.

## Skills and commands

lilcaddie writes each flow's skills and commands out in each harness's own
layout (`lilcaddie sync`), so the same phase instructions reach every
harness. Everything it ships is named `lilcaddie-<name>`, for example
`/lilcaddie-feature`, `/lilcaddie-status`, `/lilcaddie-next` and
`/lilcaddie-brief`. A command only a person may run has no slash command.

## Several harnesses on one goal

The shared record, the work queue, file reservations and messages between
agents are built and tested. A phase can be given to one agent (`by`), or
kept apart from another's (`apartFrom`). **No two harnesses have yet worked
one goal together through them.**

## The sandbox and the driver

`lilcaddie sandbox` runs lilcaddie's record, or a whole harness, in a Docker
container on a copy of the repository. `lilcaddie run` drives a harness
round after round in that sandbox, with nobody there, and judges the gates
after each round. **Claude Code is the only harness that has worked inside
the sandbox or been driven by `lilcaddie run`.** Both are described in the
guide's
[The sandbox](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#the-sandbox)
and
[Driving a run with nobody there](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#driving-a-run-with-nobody-there).
