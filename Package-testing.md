**Package** `@lilcaddie/testing` · **Folder** `packages/testing`

Mechanical helpers shared by lilcaddie's test suites. **Private, and never
shipped.** It depends on [[@lilcaddie/shared|Package-shared]] only.

Source and full README:
[`packages/testing`](https://github.com/willcooley/lilcaddie/tree/develop/packages/testing).

| Helper              | Does                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------- |
| `writeFixture`      | Writes a file under a root, creating directories; JSON or text                            |
| `thrownBy`          | Returns what a function throws, for asserting on the cause                                |
| `clearLilCaddieEnv` | Clears every variable lilcaddie reads, for the current test                               |
| `exitWith`, …       | Shell commands that behave the same under `cmd.exe` and `sh`                              |
| `allowLongTests`    | Raises the time limit for a test file that runs commands, git or whole lilcaddie commands |
| `stubHome`          | Gives a test that installs for a person a home directory of its own                       |

## What belongs here, and what does not

**Belongs here:** helpers with no opinion about what is being tested.

**Does not:** a test's own fixtures and assertions. Those stay in the test,
where a reader can see them (`docs/ENGINEERING.md`, rule R5).

## Two rules for tests

- **Tests never launch `node` as a stand-in command.** They take shell
  commands from here instead; `src/shell.ts` explains why.
- **Tests never touch the real home directory.** `clearLilCaddieEnv()`
  points lilcaddie's idea of home somewhere nothing can be written.

[[@lilcaddie/shared|Package-shared]] cannot use this package, because this
package depends on it. Its tests keep their own copy of `thrownBy`.
