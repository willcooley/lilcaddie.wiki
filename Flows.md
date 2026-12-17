# Flows

A flow is a ready-made way of working. Each one is made of:

- a loop;
- the gates that judge each phase;
- one skill per phase, telling the agent exactly what to do;
- the commands that start it;
- a report template.

`lilcaddie setup` installs `feature` and `onboard`. Install the others when
you want them:

```sh
lilcaddie flow list
lilcaddie flow install bug --set test_command="pnpm test"
```

Start one from the terminal with `lilcaddie start bug --goal "<what is wrong>"`,
or from your harness with `/lilcaddie-bug`, `/lilcaddie-feature <idea>` and
so on.

The full version of this page is the guide's
[Flows](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#flows).

## The sixteen flows

The last column comes from the guide's
[status table](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#status).
"Stand-ins" means the flow's gates were driven end to end in tests, with
scripts or written documents in place of the real tools or models.

| Flow                 | For                                                                                    | How far it has been run |
| -------------------- | -------------------------------------------------------------------------------------- | ----------------------- |
| `feature`            | Building something new, from an idea to shipping approval                              | Tests with stand-ins    |
| `bug`                | Fixing something broken, starting from a failing test                                  | Tests with stand-ins    |
| `incident`           | An outage, or a failure nobody can explain yet, from triage to a postmortem            | Tests with stand-ins; no real incident |
| `migration`          | Moving to another library, framework or version, behaviour unchanged                   | Tests with stand-ins    |
| `tech-debt`          | Restructuring code, behaviour unchanged, with a measured "done"                        | Tests with stand-ins    |
| `product-idea`       | Deciding whether an idea is worth building, ending in a go or no-go                    | Tests with stand-ins    |
| `security`           | Assessing a codebase by OWASP standards, from threat model to sign-off                 | Tests with stand-ins    |
| `onboard`            | Recording what the application is, for every later session                             | **Run once in Claude Code**, approved by a person |
| `teach`              | Making a cheaper model follow an instruction file as well as a stronger one            | Tests with stand-in models; no real models yet |
| `tune`               | Improving a loop's instructions or a skill, one measured change at a time              | **Run once with a person**, on a throwaway repository; the size of the gain is not established |
| `perf`               | Making one algorithm faster, timed against the original in paired trials               | Not yet in the status table |
| `spike`              | Finding out whether new work can be done, and what it would cost, before building it   | Tests with stand-ins; not run by a model |
| `testing`            | A test suite that is flaky, slow, badly shaped or not trusted                          | Tests with a stand-in runner; not run by a model or on a real suite |
| `pr-sync`            | A pull request with review comments, conflicts, or both                                | Tests with a local remote; not run by a model or on a real pull request |
| `agent-instructions` | Writing or refining the instructions coding agents work from (`AGENTS.md` and so on)   | Tests with stand-ins; the flow as shipped has not been run by a model |
| `quick`              | A small change: at most ten files, and no dependency, migration, deployment or secret  | Tests with stand-ins; not run by a model |

## What every flow holds the agent to

Each run writes its documents into a folder of its own, such as
`docs/features/<slug>/`. Every phase ends at a gate that checks those
documents and the code, not the agent's word. Among those gates:

- **Documents are complete and agree.** Numbered items carry through:
  - every acceptance criterion (`AC-1`) must appear in the plan, the tests
    and the audit;
  - every research option must be chosen or rejected in the architecture;
  - every threat must be answered in the security findings.
- **Tests come first, and must fail first.** The test phase passes only when
  the new tests fail. The build phase cannot edit them, and the next phase
  requires the whole suite to pass.
- **Work is split by file.** The plan groups tasks into work units, each
  owning its own files, and a gate refuses a plan where two units share a
  file.
- **Migrations and refactors are guarded by mutation testing.** The score
  must be at least 80% before anything moves, and may not drop afterwards.
- **Security is a phase of every code flow.** The change is reviewed against
  all ten OWASP Top 10:2025 categories, and Semgrep, Trivy and Gitleaks must
  come back clean. In tests these scanners are stand-ins; the real three
  have been run by hand, on Windows only.
- **A person decides the end.** Every flow finishes with an approval only a
  person can give.

In `feature`, the code review and the final audit are made by a session that
did not build the work. That session works from instructions lilcaddie writes
itself, from the specification and the change alone.

## Your own

`lilcaddie flow new <name>` starts a flow of your own, and `/lilcaddie-create`
helps you design a loop. See the guide's
[Writing loops](https://github.com/willcooley/lilcaddie/blob/develop/docs/GUIDE.md#writing-loops)
and [[Concepts]].
