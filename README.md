# Longmind

> An open Markdown second brain: capture notes over time into a living wiki and permanent archive. Works with any AI agent, local model, GitHub, or Obsidian.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Template v1.0.0](https://img.shields.io/badge/Template-v1.0.0-blue.svg)](./CHANGELOG.md)

Longmind is a **template repository**. Click **Use this template** to create your own copy, kept **private** if your notes are personal.

## Why Longmind

- **Own your thinking.** Your notes are plain Markdown in Git: readable decades from now, with no vendor lock-in.
- **Zero-effort gardening.** Drop messy notes into `raw/`; your AI runner merges, links, indexes, and archives them.
- **Built to compound.** Originals are kept verbatim in `archive/`, while `wiki/` and `projects/` grow into clean, linked knowledge in your voice.

## Folder map

```text
raw/        -> Inbox: drop messy notes, transcripts, or clips here
wiki/       -> Living topic pages (one topic per kebab-case file) + flat wiki/index.md
projects/   -> Active work: projects/<slug>/README.md (Decisions & Open Questions)
archive/    -> Immutable originals (YYYY-MM-DD-<slug>.md), never edited or deleted
prompts/    -> Versioned Markdown instructions any AI agent can run
```

The rules live in [`CONVENTIONS.md`](./CONVENTIONS.md). Any agent starts from [`AGENTS.md`](./AGENTS.md).

## 2-minute quickstart

1. Click **Use this template** and create your own repository (choose **Private** for personal notes).
2. Clone it and point your preferred runner at it (see below).
3. Drop a note into `raw/`, or ask your runner to "save this".
4. Ask your runner to process `raw/` using [`prompts/process.md`](./prompts/process.md).
5. Browse the result in [`wiki/index.md`](./wiki/index.md).

## Pick your runner

- **Grok Bot:** Use a bot that works in your repository, capture notes by chatting or uploading files, and let it process `raw/` with the prompts in this repo.
- **Claude Code / Cowork / Cursor:** Clone the repository. `CLAUDE.md` and `AGENTS.md` load automatically; ask the agent to process `raw/` or answer questions from your wiki.
- **Hermes and local models (Ollama, LM Studio, and others):** Point any file-capable local agent at the repository and give it `AGENTS.md` plus the relevant file in `prompts/`. No proprietary APIs or scripts are required.
- **Obsidian (optional visual layer):** Open the cloned folder as a vault. In **Settings → Files and links**, turn off "Use [[Wikilinks]]" and set "New link format" to "Relative path to file".

## The five safety invariants

1. **Never delete originals.** Processed notes move from `raw/` to `archive/`.
2. **The archive is immutable.** Archived files are never edited, renamed, or deleted.
3. **Read, then merge, before creating.** Existing topics are reused instead of duplicated.
4. **Commit after meaningful changes.** Every processing pass is one reviewable commit.
5. **Preserve your voice and log uncertainty.** Contradictions are recorded under `## Open Questions`, never silently overwritten.

## Prompts

| Prompt | Purpose |
| --- | --- |
| [`prompts/capture.md`](./prompts/capture.md) | Save a note verbatim into `raw/`. |
| [`prompts/process.md`](./prompts/process.md) | Garden `raw/` into `wiki/` and `projects/`, then archive originals. |
| [`prompts/query.md`](./prompts/query.md) | Answer questions from the vault with citations. |
| [`prompts/lint.md`](./prompts/lint.md) | Audit links, the index, sources, and backlog. |
| [`prompts/upgrade-check.md`](./prompts/upgrade-check.md) | Check for template updates and propose an opt-in upgrade. |

## Upgrades

The template version is in [`VERSION`](./VERSION), and changes are listed in [`CHANGELOG.md`](./CHANGELOG.md). Upgrades are always opt-in: [`prompts/upgrade-check.md`](./prompts/upgrade-check.md) compares your version with the latest release and proposes a pull request that touches only template-managed files. Your `raw/`, `wiki/`, `projects/`, `archive/`, and this `README.md` are never changed by an upgrade, and personal rules in the `user-custom` block of `CONVENTIONS.md` are preserved.

## License

[MIT](./LICENSE) © 2026 Steve Hebert
