# Changelog

All notable changes to the Longmind template are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-26

### Added

- Optional per-project Architecture Decision Records (ADRs) for coding agents, using the existing `raw/` → processing → `archive/` flow.
- New prompt `prompts/adr.md`: vault layout for `projects/<project-slug>/adr/`, the ADR capture format `raw/YYYY-MM-DD-adr-<project-slug>-<slug>.md`, the Nygard-style template, the threshold for when to record an ADR, session-start retrieval, the superseding protocol, the index and activity log formats, and a copy-pasteable `AGENTS.md` block for code repositories.
- `CONVENTIONS.md` §6 documents the optional `projects/<project-slug>/adr/` folder: published `YYYY-MM-DD-<slug>.md` ADRs, `index.md` (`<!-- ADRS_START -->` / `<!-- ADRS_END -->`), and the append-only `log.md`.
- `prompts/process.md` publishes ADR captures to `projects/<project-slug>/adr/YYYY-MM-DD-<slug>.md`, keeping the exact filename and Nygard sections, adding the `## Sources` footer, updating the ADR index and project `README.md` link, updating superseded ADRs, appending to `adr/log.md`, cross-linking related wiki pages, and archiving the capture.
- `prompts/lint.md` adds an ADR check (index parity, project `README.md` link, superseding links) and exempts `adr/index.md` and `adr/log.md` from the `## Sources` requirement.
- `prompts/query.md` checks a project's ADR index, relevant `Accepted` ADRs, and pending ADR captures when answering project or technical questions.
- ADR intent rows in `AGENTS.md` and `prompts/README.md`, a short note on ADR captures in `prompts/capture.md`, and a short description in `README.md`.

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
