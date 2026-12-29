# grimoire's build backend: from hatchling to pdm-backend

*Investigation and change, 2026-12-29. Archived on writing: the change is made, and this records why, so that the
question is not investigated again.*

## The question

Every other pure-Python project in the fleet builds with `pdm-backend`; grimoire built with hatchling, under PDM as
the frontend. Nothing in the repository said why. The answer was found in the Claude Code session logs of the
work machine, where grimoire was developed, under `~/.claude/projects/<project>/`.

## What the history says

- **`cdabe81`, 2026-11-24, making grimoire pipx-installable.** grimoire's Python then lived in two folders,
  `lib/` (`expand.py`, `ledger.py`) and `core/` (Raven's `lorebookcore.py` and the prompt). The wheel had to map
  both to top-level modules, with the prompt in `prompts/` beside the core, and an editable install had to put both
  folders on the path.
  - **hatchling does that in configuration**: `force-include` (later `sources`) for the mapping, `dev-mode-dirs`
    for the editable install.
  - **pdm-backend takes one `package-dir`**, so the mapping would have needed a build hook, and its docs did not
    cover an editable install spanning two folders. Both were checked against pdm-backend's documentation at
    the time.
  - **The reason was written into `pyproject.toml`** as a comment, ending "PDM drives either alike".
- **`99123c1`, the same day.** `force-include` turned out to be honoured by an editable install too: it copied
  the modules into site-packages, ahead of the folders on the path, so the dev venv's `grimoire-expand` ran stale
  copies. The tests did not see it, pytest putting the folders first. `sources` replaced it.
- **`e7749fa`, 2026-11-27.** `lib/` and `core/` became one package, `grimoire/`, mirroring Raven's
  `raven/librarian/`. The wheel config became `packages = ["grimoire"]` plus a test exclude, and the comment went
  with the mapping it explained. From then on, nothing in the packaging needed hatchling, and nothing said so.

## The change

`[build-system]` is `pdm-backend`, and the wheel config is `[tool.pdm.build]`, `includes = ["grimoire/"]`,
`excludes = ["grimoire/tests"]`. Checked before committing:

- **The wheel holds the same files**: the 11 entries of the hatchling wheel, the package contents identical. The
  entry point is the same, with an empty `[gui_scripts]` section added; `METADATA` differs only in its version
  (2.4 against 2.5) and the order of fields.
- **The installed wheel works**: in a clean venv, run from outside the repository, `grimoire-expand` starts and
  finds its prompt in site-packages.
- **The editable install works**: `pdm install` points `grimoire` at the source tree, and the 186 tests pass.
- **The lock did not change.**
- **The sdist did change, and nothing uses it**: hatchling's held the whole repository, 80 files with every port;
  pdm-backend's holds the package, the top-level docs and `tests/`, 12 files. grimoire is not published: each port
  is installed into its frontend in that frontend's own way, and a user rarely has all four frontends, so there is
  no one thing to install (Juha, 2026-12-29). The ledger generator installs with `pipx install git+…`, which builds
  a wheel from the checkout.

## Two things worth knowing next time

- **A design reason can outlive its design without anything failing.** The comment was right when written and was
  deleted with the code it described, correctly. What was missing was a line saying the choice it justified was
  now free.
- **The absence of a `[tool.pdm]` table says nothing about whether a project uses PDM.** grimoire had none, its dev
  tools being in the standard `[dependency-groups]`, and a scan of the fleet by that test counted it out. `pdm.lock`
  is the test.

*Later the same day*, the ledger generator was set up for PyPI, as `grimoire-lorebook` ("grimoire" being taken
there). The ports are still installed each into its own frontend, so the point about publishing above holds for
them.
