# CLAUDE.md

Guidance for Claude Code working in this repository. Fleet-wide conventions live in the global
`~/.claude/CLAUDE.md`; this file holds only what is specific to grimoire.

## What grimoire is

Raven's lorebook, ported to other LLM frontends: Claude Code, Open WebUI, pi and LM Studio. The plan, the
decisions behind it, and what is known about each frontend are in
[`briefs/ports-brief.md`](briefs/ports-brief.md). Raven's
[porting guide](https://github.com/Technologicat/raven/blob/main/raven/librarian/lorebook-porting.md) is the
reference for what a port takes and what its host supplies.

## The core is Raven's

**Raven's files in the `grimoire` package are copies, never edited here**: `lorebookcore.py`, the prompt in
`prompts/`, and in `tests/` the conformance cases `lorebook_conformance.json` and their runner
`test_lorebookcore.py`. So is the Claude Code plugin's copy of the core, `claude-code/scripts/grimoire/lorebookcore.py`.
A change to any of them is made in Raven, under `raven/librarian/`, whose layout the package mirrors, and then
synced with `python scripts/sync_core.py`, which records the Raven commit in `grimoire/RAVEN_COMMIT`. An edit made
here would be lost at the next sync, and CI fails on it: `scripts/sync_core.py --check` compares the copies against
Raven at the recorded commit.

The TypeScript translation is grimoire's own, and is checked against the same conformance cases. One part of it is
generated: its table of math symbols, `MATH_SYMBOLS` in `ts/core/src/lorebookcore.ts`, which the sync script
regenerates from the Python core's `_MATH_SYMBOLS`, and `--check` holds to it.

## grimoire's own Python is the `grimoire` package

**`grimoire/ledger.py` and `grimoire/expand.py` are grimoire's own**, importing the core relatively, and the
package is installed editable in the dev venv (`grimoire-expand` is `grimoire.expand:main`). Their tests are in
`grimoire/tests/`, and import `from grimoire import ...`.

**A port that is installed by copying its own folder carries a copy of the package**, written by the sync script:
the Claude Code plugin's `claude-code/scripts/grimoire/` holds the package's `__init__.py`, the core and `ledger`.
Edit the package, then run `python scripts/sync_core.py`; `--check` fails on a copy that differs from its source.
The plugin's tests run its scripts with `python -S`, so that the dev venv's own grimoire cannot stand in for the
copy. The same holds for the LM Studio plugin's `lmstudio/src/core/`: copies of `ts/core/src/`, since LM Studio
builds a plugin from its own folder alone.

## The Open WebUI plugins are generated

**`open-webui/grimoire_filter.py` and `grimoire_tool.py` are built, never edited**: Open WebUI keeps each plugin as
one file, so `python scripts/build_open_webui.py` inlines the core, `grimoire/ledger.py` and the port's sources in
`open-webui/src/` into each, dropping the imports between them. Edit the sources, build, and commit the result;
a test fails on a generated file that is not current. The build stops on a top-level name defined in two of the
inlined modules.

## Build and development

**Two toolchains, each with a committed lock.** Python, through PDM with `pdm-backend` as in the rest of the
fleet: 3.11+, the dev venv on 3.14. Node, for the TypeScript core, the pi extension and the LM Studio plugin:
22.19+, pi's floor. A dev checkout needs both, set up as CI does:

```bash
pdm venv create 3.14 && pdm install     # Python: the package, editable, and the dev tools
npm ci && npm ci --prefix lmstudio      # Node: the root's workspace (ts/core), and LM Studio's own lockfile
```

And the checks CI runs: `pdm run ruff check .` and `pdm run pytest`, then `npm run typecheck` and `npm test`.

- **`pdm install` installs grimoire itself, editable**, with the `dev` group. So the `grimoire-expand` entry
  point and `from grimoire import ...` work in the venv.
- **Re-run it after any edit to the version in `pyproject.toml`**: the editable install keeps the version it
  was installed with.
- **The ledger generator is published to PyPI as `grimoire-lorebook`**, "grimoire" being taken there; it imports
  as `grimoire`. A `v*` tag publishes it, through CI's `publish` job and trusted publishing. The ports are not in
  the package: each is installed into its own frontend.
- **The backend was hatchling until 2026-12-29**, chosen while the code lived in two folders.
  `briefs/done/build-backend.md` has why, and why it no longer applied.

## Versions

**The version is set in four places, and they agree**, the release's number and the post-release `.dev0` bump
alike:

- **`pyproject.toml`**: the PyPI package, `grimoire-lorebook`.
- **`scripts/build_open_webui.py`**: a literal in the frontmatter it writes, which Open WebUI shows. Run the
  script afterwards, since `open-webui/` is generated from it.
- **`lmstudio/package.json`**: the LM Studio plugin's manifest.
- **`ts/core/package.json`**: the TypeScript core. Private, so never published.

**Each spells it in its own ecosystem's form**: `0.1.1.dev0` in `pyproject.toml` and the Open WebUI frontmatter
(PEP 440), `0.1.1-dev.0` in the `package.json` files, npm requiring semver. Both sort before `0.1.1`.

**The lockfiles record the npm versions too**, so refresh them after editing: `npm install --package-lock-only`
at the root, whose lockfile holds `ts/core` as a workspace, and the same in `lmstudio/`, which has its own.

**Not versioned**: the Claude Code plugin, which its marketplace installs by commit; the pi extension, installed
from git; and the plugin's MCP server, whose `SERVER_INFO` says `"0"`.

## The docs are tested

**The test suite checks the docs** (`tests/test_docs.py`, with `spiritlevel`): every tracked Markdown file's links and tables of contents must resolve. So a push touching only Markdown can fail CI, and is worth watching.

## Status

All six steps of the brief are built: the sync script, the synced core, and CI running the
conformance cases and checking the copies; the Claude Code plugin, tested live from GitHub; the ledger generator,
`grimoire-expand`, installed with pipx; the Open WebUI filter and tool, tested live on the local AI server; the
TypeScript core and ledger reader, held to the same conformance cases; and the pi extension and the LM Studio
plugin, both tested live. The brief's order of work is done; what remains is in its open questions and project
hygiene.
