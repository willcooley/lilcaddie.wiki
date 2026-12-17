# Security

A coding agent runs as you, with a shell. The risk lilcaddie is built around
is not a stranger on the network. It is the agent itself, taking the
shortest way to "done". Each measure below is aimed at one such shortcut.

**lilcaddie takes measures around an agent's work. It does not make an agent
safe to run.** The measures are made with best effort and none is a
guarantee. On your own machine they are guardrails around a cooperative but
fallible agent, not a boundary against a process that sets out to defeat
them. The sandbox is what adds a boundary, and it has limits of its own.

The full version of this page, with the limits of each measure, is the
guide's
[Security at a glance](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#security-at-a-glance).

## Shortcuts and measures

| The shortcut                                          | The measure aimed at it                                                                 |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Saying the work is finished, or that a command passed | Gates lilcaddie runs itself, and evidence it saw itself                                 |
| Rewriting the tests, or files outside the task        | `protect`, `allow`, and invariants, which only a person's break-glass lifts             |
| Editing the gate, the policy or the loop mid-run      | Pinning: the run stops when what judges it changes                                      |
| Writing itself an easier loop between runs            | `lilcaddie trust`: a changed definition runs nothing until you agree again              |
| Approving its own work                                | Human-only commands, no agent tool for any of them, and signed approvals                |
| Calling a decision small and safe                     | `decisionsRequireApproval`, for the whole policy or one phase                           |
| Rewriting the history                                 | A hash-chained ledger, a head hash you keep, and `conformance`                          |
| Leaving a key or a password in the history            | Secrets are taken out before anything is written                                        |
| Editing the record file in passing                    | The record in the sandbox: a Docker volume, not a file in the repository                |
| Reading your keys, or changing what you run           | The harness in the sandbox: a copy of the repository, a home of its own, a read-only image |
| Sending your code or a key somewhere                  | `sandbox run --network allow`. **Not the default**; only Claude Code has been run through it |
| Running unattended on your machine                    | `lilcaddie run` drives only in the sandbox, on a copy, started only by a person, and approves nothing |

## Limits worth knowing

- **Hooks fail open.** A broken hook must not trap the agent, and a harness
  with no hooks is not held to its gates, except when the agent asks.
- **"Human only" is a refusal, not authentication.** lilcaddie refuses those
  commands inside an agent's process. `conformance` check `C04` catches an
  agent that got past the refusal, but it does not prove who the person was.
  Signed approvals, with a key or a passkey, are opt-in.
- **A verified chain is not proof of the past.** Someone who can write the
  store can rebuild the whole chain. A head hash kept where the store's
  writers cannot reach is what settles it.
- **Secrets are found by shape and by your environment's values only.** A
  secret of no known shape is kept.
- **The viewer** listens on `127.0.0.1` only, and shows the record only to a
  page opened from the address it prints, which carries a fresh key.
- **The sandbox's network is open by default.** `--network allow` restricts
  it to a list of hosts.

## Reporting a vulnerability

Report it privately, through GitHub. On the repository's **Security** tab,
choose **Report a vulnerability**. Please do not open a public issue for
something that can be used against people running lilcaddie.
[`SECURITY.md`](https://github.com/willcooley/lilcaddie/blob/develop/SECURITY.md)
says what to include.
