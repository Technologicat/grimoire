# Changelog

All notable user-visible changes to **grimoire** are documented here.

This project adheres to [semantic versioning](https://semver.org/). Dates are ISO 8601 (YYYY-MM-DD).

---

## 0.1.1 (in progress)

*No user-visible changes yet.*

## 0.1.0 — Words of power — 2026-12-29

The first release: Raven's lorebook for four other LLM frontends, reading the same folder of Markdown definitions.

### Added

- **Claude Code**: a plugin, installed from this repository as a marketplace.
- **Open WebUI**: a filter function, which gives the model the definitions of the terms that come up, and a tool,
  which lets it look a term up.
- **pi**: an extension, installed with `pi install`.
- **LM Studio**: a plugin, installed from a checkout with `lms dev --install`.
- **`grimoire-expand`, the ledger generator**: the inflected forms of the terms, asked of any OpenAI-compatible
  LLM server, in Raven's format, so that a term matches however it is inflected.
  - Installed with `pipx install grimoire-lorebook`.
  - `--language` asks for forms, or also stems, per language.
  - A run asks only the terms without forms yet, so an interrupted one is resumed by running it again.
