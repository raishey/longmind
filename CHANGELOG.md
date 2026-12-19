# Changelog

All notable changes to the Longmind template are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
