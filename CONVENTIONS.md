<!-- longmind-template: 1.1.0 -->
# Longmind Conventions

This file is the canonical vault contract for a Longmind second brain. Every prompt in `prompts/` follows these rules. If a prompt and this file ever disagree, this file wins.

## 1. The four-folder contract

| Folder | Purpose | Rules |
| --- | --- | --- |
| `raw/` | Inbox. Unprocessed captures land here. | Files are Markdown named `YYYY-MM-DD-<slug>.md`. Attachments go in `raw/assets/`. `raw/README.md` is never processed. |
| `wiki/` | Living knowledge. One topic per page. | Flat (no subfolders). Lowercase kebab-case filenames. Listed in `wiki/index.md`. |
| `projects/` | Active work with a goal and a history. | One folder per project: `projects/<project-slug>/README.md`. A project may also keep optional ADRs in `projects/<project-slug>/adr/` (section 6). |
| `archive/` | Permanent record of every processed original. | Files are moved here from `raw/`, never edited, never deleted. |

Flow: a capture is written to `raw/`, processed into `wiki/` and `projects/`, and the original is moved into `archive/`.

## 2. File names

- Use lowercase `kebab-case.md` only: ASCII letters, numbers, and hyphens. Example: `self-serve-onboarding.md`.
- One topic per wiki page. Use the most common name for the topic.
- Before creating a page, check `wiki/index.md` for synonyms, plurals, and abbreviations, and merge into the existing page instead of creating a near-duplicate.

## 3. Markdown and links

- Use standard GitHub-Flavored Markdown.
- Exactly one `# H1` title per page, on the first line.
- Use standard relative Markdown links that include the `.md` extension:
  - Inside `wiki/`: `[Topic](./topic.md)`
  - From `projects/<slug>/README.md`: `[Topic](../../wiki/topic.md)`
  - From `raw/README.md`: `[process](../prompts/process.md)`
- Do **not** use `[[wikilinks]]`, `![[embeds]]`, YAML frontmatter, or tag clouds. These break rendering on GitHub or tie the vault to one app.
- Keep captured images and attachments in `raw/assets/`. They stay there when the note is archived. Link them as `../raw/assets/<file>` from `raw/`, `archive/`, and `wiki/`, so the link still works after a note moves from `raw/` to `archive/`. From `projects/<slug>/`, use `../../raw/assets/<file>`.

## 4. `wiki/index.md`

- A single flat, alphabetical list of every topic page.
- Entries live between the markers `<!-- TOPICS_START -->` and `<!-- TOPICS_END -->`. Never edit outside these markers except to fix the title or description.
- Entry format: `- [Topic Name](./topic-name.md) — One-line factual summary.`
- Every `wiki/*.md` page except `index.md` must appear exactly once in the index.

## 5. Wiki pages

- `# Title`
- Body: terse, factual prose or bullets about the topic, written in the user's voice.
- Optional `## Open Questions` for unresolved questions, contradictions, or suggested page splits.
- Mandatory `## Sources` footer (see section 7).

Merge quality: synthesize new information into the existing text. Do not append dated diary entries. If a page grows beyond about 150 lines, add a split suggestion under `## Open Questions` rather than splitting silently and breaking links.

## 6. Projects

Each project lives at `projects/<project-slug>/README.md`:

- `# Project Name`
- A 1–2 line overview, linking to relevant `../../wiki/<topic>.md` pages.
- `## Decisions`: dated bullets, newest last, in the form `- YYYY-MM-DD: <decision>.`
- `## Open Questions`: unresolved questions (omit the section if there are none).
- Mandatory `## Sources` footer.

### Architecture Decision Records (optional)

A project that is maintained with coding agents may keep formal Architecture Decision Records (ADRs) in an optional `projects/<project-slug>/adr/` folder. The full protocol is in [`prompts/adr.md`](./prompts/adr.md).

- **Write flow:** coding agents write new or superseding ADR drafts to `raw/YYYY-MM-DD-adr-<project-slug>-<slug>.md` using the Nygard template (`**Date:**`, `**Status:**`, `**Project:**`, `**Recorded by:**`, optional `**Supersedes:**` and `**Consulted ADRs:**`, then `## Context`, `## Decision`, `## Consequences`, and optionally `## Code Pointers`). They do not write ADRs directly under `projects/<project-slug>/adr/`.
- **Published ADRs:** processing promotes each capture to `projects/<project-slug>/adr/YYYY-MM-DD-<slug>.md`, preserving the exact `YYYY-MM-DD-<slug>.md` filename and the Nygard sections so `// adr: see YYYY-MM-DD-slug` comments in source code never break. It adds the standard `## Sources` footer pointing to `../../../archive/YYYY-MM-DD-adr-<project-slug>-<slug>.md`, then moves the capture byte-for-byte to `archive/`.
- **Index:** `projects/<project-slug>/adr/index.md` lists every published ADR between `<!-- ADRS_START -->` and `<!-- ADRS_END -->`, newest first, as `- [YYYY-MM-DD-slug](./YYYY-MM-DD-slug.md) — **<Status>** — One-line summary.` `projects/<project-slug>/README.md` links `[ADRs](./adr/index.md)`.
- **Activity log:** `projects/<project-slug>/adr/log.md` is an append-only list of dated lines, `- YYYY-MM-DD HH:MM <TZ> | <agent> | <action> | <target> | <note>`.
- **Superseding:** the replacement capture names the older ADR with `**Supersedes:** YYYY-MM-DD-old-slug`. Processing changes the older ADR's `**Status:**` to `Superseded by [YYYY-MM-DD-new-slug](./YYYY-MM-DD-new-slug.md)` and updates its index entry. Superseded ADRs are never deleted.
- **Sources exemption:** `adr/index.md` and `adr/log.md` are maintained by processing rather than promoted from a capture, so they do not need a `## Sources` footer. Published `adr/YYYY-MM-DD-*.md` files do need one.
- **Links:** from `projects/<project-slug>/adr/`, use `../README.md` for the project, `./YYYY-MM-DD-slug.md` for sibling ADRs, and `../../../wiki/<topic>.md` for wiki pages.

## 7. Sources footer

Every wiki or project page that processing touches ends with:

```markdown
## Sources
- [YYYY-MM-DD-<slug>.md](<relative path to archive/YYYY-MM-DD-<slug>.md>)
```

Links point to the file in `archive/` where the original will live after processing. Keep the list deduplicated, oldest first.

## 8. Archive

- Processed originals move from `raw/` to `archive/YYYY-MM-DD-<slug>.md`, byte-for-byte unchanged.
- If the raw file name has no date prefix, prepend the capture date (or today's date).
- If the target name already exists, add a suffix: `-2`, `-3`, and so on. Never overwrite.
- Archive files are immutable: never edit, rename, or delete them.

## 9. The five hard safety invariants

1. **Never delete originals.** Processed files are moved from `raw/` to `archive/`, never deleted.
2. **The archive is immutable.** Files in `archive/` are never edited, renamed, or removed.
3. **Read, then merge, before creating.** Read `wiki/index.md` and existing pages first, and merge into existing topics instead of creating duplicates.
4. **Cite every claim via `## Sources` and commit after meaningful changes.** Every touched wiki or project page ends with a `## Sources` footer linking to the archived originals, and each processing pass ends in one clear commit so every change can be reviewed or reverted.
5. **Preserve the user's voice and log uncertainty.** Keep distinctive phrasing. When a new note contradicts an existing statement, do not silently erase the old one: record the dated update and log the conflict under `## Open Questions`.

## 10. Obsidian compatibility

A Longmind vault opens directly as an Obsidian vault:

- In **Settings → Files and links**, turn **off** "Use [[Wikilinks]]".
- Set **New link format** to **Relative path to file**.
- `.obsidian/` is ignored by Git, so personal Obsidian settings stay local.

## 11. Versioning

- The template version is the single line in `VERSION` (for example `1.0.0`). It is mirrored in the header of this file, in each prompt header, and in GitHub release tags (`v1.0.0`).
- Semantic Versioning:
  - **MAJOR**: a breaking change to the vault contract.
  - **MINOR**: a backward-compatible new prompt, folder rule, or convention.
  - **PATCH**: wording or reliability improvements with no contract change.

## 12. File ownership

| Owner | Files |
| --- | --- |
| Template-managed (upgrades may change) | `VERSION`, `CHANGELOG.md`, `CONVENTIONS.md`, `AGENTS.md`, `CLAUDE.md`, `prompts/*`, `.gitignore` |
| User-owned (upgrades never touch) | `raw/`, `wiki/`, `projects/`, `archive/`, `README.md` |

Upgrades are opt-in: they are proposed as a pull request for review, never applied automatically. Personal rules go in the block below, which upgrades preserve.

<!-- user-custom-start -->
<!-- Add personal rules here; template upgrades preserve this block. -->
<!-- user-custom-end -->
