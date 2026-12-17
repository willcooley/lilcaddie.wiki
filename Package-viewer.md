**Package** `@lilcaddie/viewer` · **Folder** `packages/viewer`

The live dashboard behind `lilcaddie view`. It is a local web page that
shows a project's work as it happens:

- which runs are going;
- where each run is;
- how its gates came out;
- what it recorded and called.

It depends on [[@lilcaddie/core|Package-core]] and
[[@lilcaddie/shared|Package-shared]], is private, and ships inside the
[[lilcaddie|Package-cli]] bundle.

Source and full README:
[`packages/viewer`](https://github.com/willcooley/lilcaddie/tree/develop/packages/viewer).

> **How far it has been used:** on lilcaddie's own repository, in Chrome on
> Windows only. Several pages have been seen only with demonstration data,
> and nothing has been opened from a phone. See [[Status]].

```sh
lilcaddie view            # opens http://127.0.0.1:4747/ in your browser
lilcaddie view --port 0   # any free port
lilcaddie view --no-open  # print the address only
```

## What it shows

The page is laid out as a workbench, with five areas down the left:

| Area      | Pages                                              | Shows                                                                 |
| --------- | -------------------------------------------------- | --------------------------------------------------------------------- |
| Now       | Now                                                | How things stand, tokens and limits used, what waits on you, what is working, how the latest runs ended |
| Work      | This repository, All applications, Who is working, Sandbox | Each checkout's branch and run; every repository on your list; sessions heard from in the last day; the sandbox's containers |
| Runs      | Runs, A run, Teaching, Agents                      | Every run, and one run told from start to finish; a `teach` run; what agents said to each other |
| Workflows | Workflows                                          | Every workflow the project defines, as written                        |
| Record    | Decisions, Prompts, Activity, Token use            | The questions agents raised, what was typed, every call, tokens used  |

The guide is in the page too, under **Docs**. A page with nothing on it yet
has no tab.

A run's page tells the whole story:

- what the run produced;
- its design, with Mermaid diagrams drawn;
- the documents it wrote, and its screenshots;
- each phase step by step;
- a network of what the agent reached for, which lights up as calls arrive
  and can be played back;
- the raw record, kept closed until you open it.

Every page leads with ordinary words, with lilcaddie's own terms a hover
away. Wherever a page asks a person to do something, it shows the command
with a Copy button. `Ctrl K` jumps to anything by name. The layout is built
for a phone first and adds columns as there is room.

## Buttons

A viewer started by a person at a terminal puts a button beside four
commands wherever a page shows one: `approve`, `reject`, `abort` and
`trust`. The button asks first, then calls the same engine operation the
command does, recorded as `viewer:<who started it>`. The Sandbox page also
has **Stop**, **Free memory** and **Clean up…**. Each lists what would go
before anything goes.

There are **no buttons**:

- inside an agent's process;
- in the sandbox;
- with `--read-only`;
- with `--host` or `--keep-key`, the options for opening it from another
  device.

**What a button does not prove:** a press shows that someone holding the
viewer's address pressed it, not that a person did. An agent that can read
the address, or drive the browser, can press it too. A signing key with a
passphrase is what makes a press yours.

## Why it is safe to leave running

- It listens on `127.0.0.1` only.
- It refuses a request whose `Host` is not its own. This stops a web page
  elsewhere from reading it by pointing a name at your machine.
- **The address it prints carries a key, made anew each time it starts.**
  Opening that address stores the key in a cookie the page's scripts cannot
  read. Everything under `/api/` is refused without it, because the record
  holds prompts, commands and their output.
- Reading is done with `GET`. The only other requests are a button's. Each
  of those needs the key, the viewer's own `Origin`, and one known JSON
  shape of at most 16 KB.
- It serves only its own files, plus a run's screenshots and documents. It
  sends those only when the run's record names them and they are inside the
  repository, with size limits.

`--host <name>` lets it answer to the name your own private network gives
the machine. `--keep-key` keeps the key between starts, so a saved address
goes on working. Neither is a way in by itself. Neither has been tried from
a phone.

## How it stays live

Everything that changes a project appends a ledger event. So the server
checks the newest event's number once a second while a page is watching,
and tells the page to read again when the number grows. Like the MCP server,
it opens the project for each answer and closes it again.

## Building and changing it

The pages are React, built from [shadcn/ui](https://ui.shadcn.com)
components (the Base UI edition, copied into `src/web/ui/` and ported to
this repository's rules) with [Lucide](https://lucide.dev) icons and
Tailwind CSS. The colours come from the theme in
[[@lilcaddie/shared|Package-shared]], which the command line uses too. A
page never uses a colour of its own.

`pnpm build` compiles `src/`, runs Tailwind, and bundles `src/web/` into
`web/` with esbuild. To work on the page, run
`node scripts/bundle_web.mjs --watch` in one terminal and `lilcaddie view`
in another, then reload.

The guide shown on the Docs page is data in `src/docs/`. The same data is
written out as the project's `site/docs.html`. After changing the guide, run
`pnpm --filter @lilcaddie/viewer docs:site`; a test fails until you do.
