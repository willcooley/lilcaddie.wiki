**Package** `@lilcaddie/shared` · **Folder** `packages/shared`

The building blocks every other lilcaddie package builds on. It has **no
runtime dependencies** and imports nothing else from the repository, which
is what lets everything else import it. It is private.

Source and full README:
[`packages/shared`](https://github.com/willcooley/lilcaddie/tree/develop/packages/shared).

| Module           | Holds                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| `errors.ts`      | `LilCaddieError`, with a `code` and a `hint`; `errorChain`; `assertNever`                       |
| `hash.ts`        | `sha256`, and `canonicalJson`: the stable bytes every ledger hash is made from                  |
| `ids.ts`         | Branded ids: `newId`, `parseId`                                                                 |
| `env.ts`         | The one list of environment variables lilcaddie reads, and the clock                            |
| `glob.ts`        | Globbing, file hashing, and `isInside`, the check that a path does not escape its folder        |
| `text.ts`        | `truncate`, `tailLines`, `firstLine`, `stripBom`                                                |
| `numbers.ts`     | Checked page sizes and positions                                                                |
| `harness_ids.ts` | The supported harnesses, the hook events lilcaddie understands, and name patterns               |
| `theme.ts`       | The theme the command line and the viewer share: each colour and what it means, as CSS and as ANSI |

## Rules this package keeps

- **Errors are prompts.** A `LilCaddieError` carries a `code` and a `hint`
  saying what to do next, and keeps its `cause`.
- **One clock, one source of ids.** `env.ts` and `ids.ts` are the only
  modules in the repository allowed to read the clock, randomness or
  `process.env`, and the lint config enforces it.
- **`canonicalJson` is pinned.** Its output is held by golden vectors in
  `vectors/canonical_json.json`: each input, the exact bytes it must give,
  and their SHA-256. A vector that stops passing means ledgers already
  written no longer verify. It refuses what JSON would silently turn into
  something else, such as `NaN`, `Infinity`, a `Map` or a `Set`.

## What belongs here

Add something here when two packages need it and it has no opinion about
loops, stores or harnesses. **Do not add a dependency.**

To support a new harness, its id goes in `HARNESS_IDS` here first. The
compiler then points at every place in [[@lilcaddie/harness|Package-harness]]
that needs a case.
