# Changelog

All notable changes to the Longmind template are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-27

### Added

- Optional per-project Architecture Decision Records (ADRs) for coding agents, routed through the existing `raw/` → processing → `archive/` pipeline.
- New prompt `prompts/adr.md`: optional `projects/<project-slug>/adr/` layout, `raw/YYYY-MM-DD-adr-<project-slug>-<slug>.md` capture format, Nygard-style template (zero YAML frontmatter), recording threshold litmus test, session-start retrieval (`adr/index.md` + pending `raw/` ADR captures), superseding and deprecation (`**Deprecates:**`) protocols, `// adr: see YYYY-MM-DD-slug` code-boundary pointers, index and activity log formats, and a copy-pasteable `AGENTS.md` snippet for code repositories.
- Longmind logo mark in `README.md`.

### Changed

- `CONVENTIONS.md` §6 documents the optional `projects/<project-slug>/adr/` folder (`YYYY-MM-DD-<slug>.md` ADRs, `index.md` with `<!-- ADRS_START -->` / `<!-- ADRS_END -->`, and append-only `log.md`).
- `prompts/process.md` promotes ADR captures to `projects/<project-slug>/adr/YYYY-MM-DD-<slug>.md` verbatim (preserving date/slug and Nygard sections), appends `## Sources`, updates `adr/index.md` and the project `README.md` link, handles superseding and deprecation, appends to `adr/log.md`, cross-links related `wiki/` pages, and archives the original byte-for-byte.
- `prompts/lint.md` adds ADR checks (index parity, project `README.md` link, superseding links) and exempts `adr/index.md` and `adr/log.md` from the `## Sources` requirement.
- `prompts/query.md` checks a project's ADR index, relevant `Accepted` ADRs, and pending `raw/` ADR captures when answering project or technical questions.
- `AGENTS.md`, `prompts/README.md`, `prompts/capture.md`, and `README.md` add ADR intent rows and guidance; `VERSION` and template/prompt headers bump to `1.1.0`.

### Fixed

- Picture and attachment links no longer break when a note moves from `raw/` to `archive/`. `prompts/capture.md` now links them as `../raw/assets/<file>`, `CONVENTIONS.md` documents that path, and `prompts/process.md` keeps files in `raw/assets/` in place. Notes archived earlier keep their old links; for notes still in `raw/`, change `./assets/` to `../raw/assets/` before processing.

### Compatibility

- Backward-compatible MINOR release. Existing vaults keep working unchanged; the `adr/` folder is created only when a project's first ADR capture is processed.
- The `user-custom` block in `CONVENTIONS.md` is preserved by upgrades as before.

## [1.0.0] - 2026-12-19

### Added

- Initial public release of the Longmind open Markdown second-brain template.
- The vault contract in `CONVENTIONS.md`: folder layout, file naming, link rules, page structure, and the five hard safety invariants.
- The four vault folders with starter guides: `raw/` (inbox), `wiki/` (living topic pages with a flat `wiki/index.md`), `projects/` (active work), and `archive/` (immutable originals).
- Five short, single-pass, agent-agnostic prompts in `prompts/`: `capture.md`, `process.md`, `query.md`, `lint.md`, and `upgrade-check.md`.
- `AGENTS.md` as the universal entry point for any AI agent or local model, plus a thin `CLAUDE.md` pointer.
- Versioning and upgrade conventions: a single-line `VERSION` file, version headers in `CONVENTIONS.md` and every prompt, Semantic Versioning rules, a template-managed vs. user-owned file boundary, and a preserved `user-custom` block in `CONVENTIONS.md`.
- MIT License.
- Public documentation in `README.md`: hero with badges and a **Use this template** link, file-over-app rationale, folder map, 2-minute quickstart, copy-pasteable quickstarts for Grok Bot, Claude Code/Cowork/Cursor, Hermes and local models, and Obsidian, a note on the future hosted "Max" edition, the five safety invariants, a "First 5 Minutes" worked example, the prompts reference, and versioning and upgrade guidance.
- Official Grok Bot Store template launch: [Longmind on the Grok Bot Store](https://x.ai/bot/ot6fGrNnyAY5_R6iWWAo8), linked from `README.md`.
