<!-- longmind-prompt: lint | version: 1.1.0 -->
# Lint

Audit the vault for drift and report findings. Lint does not change files unless the owner asks for fixes.

## Inputs

- The vault root.
- Optionally, the owner's request to fix specific findings.

## Ordered Steps

1. Update the local repository from its remote, if it has one.
2. **Broken links.** For every `.md` file outside `archive/`, find each relative Markdown link and check that its target exists. List broken links with the file and line. Also list any `[[wikilinks]]`, `![[embeds]]`, or YAML frontmatter found in `wiki/` or `projects/`. Relative links inside an unprocessed ADR capture in `raw/` are written for its published location, `projects/<project-slug>/adr/`; check those links as if the file were already there.
3. **File names.** List files in `wiki/`, `projects/`, and `archive/` whose names are not lowercase `kebab-case.md` (archive names must be `YYYY-MM-DD-<slug>.md`), and any subfolders inside `wiki/`.
4. **Index.** Compare `wiki/*.md` (except `index.md`) with the entries between `<!-- TOPICS_START -->` and `<!-- TOPICS_END -->` in `wiki/index.md`. List unindexed pages, index entries pointing to missing pages, duplicate entries, and entries out of alphabetical order.
5. **Orphan pages.** List wiki pages that no other wiki page and no project page links to. Links from `wiki/index.md` do not count, since the index lists every page.
6. **Sources.** List wiki and project pages that have no `## Sources` footer, or whose `## Sources` links point to missing archive files. `projects/<project-slug>/adr/index.md` and `projects/<project-slug>/adr/log.md` are exempt. Each published ADR, `projects/<project-slug>/adr/YYYY-MM-DD-*.md`, must have a `## Sources` footer whose links point to existing files in `archive/`.
7. **ADRs.** For each `projects/<project-slug>/adr/` folder that exists:
   - Check 1:1 parity: every `YYYY-MM-DD-*.md` ADR file appears exactly once between `<!-- ADRS_START -->` and `<!-- ADRS_END -->` in `adr/index.md`, and every index entry points to an existing ADR file. List duplicates and entries out of newest-first order.
   - Check that `adr/index.md` exists and that `projects/<project-slug>/README.md` links to `./adr/index.md`.
   - Check that every `Superseded by` link, and every link between ADRs, resolves to an existing file, and that an ADR marked superseded is also marked superseded in the index.
   - List ADR captures still waiting in `raw/` (`raw/*-adr-<project-slug>-*.md`) as pending, not as errors.
   - List unexpected files in `adr/` other than `index.md`, `log.md`, and `YYYY-MM-DD-*.md`.
8. **Backlog.** List `.md` files waiting in `raw/`, excluding `raw/README.md`, and give the count.
9. **Page size.** List wiki pages longer than about 150 lines as split candidates.
10. Report the findings, grouped by check, each with file paths. If nothing is wrong, say the vault is clean.

## Hard Invariants

- Read-only by default. Never modify files during an audit.
- Never edit, rename, move, or delete anything in `archive/`, even when fixing.
- Never delete notes from `raw/`.
- If the owner asks for fixes, fix only `wiki/`, `projects/`, and `wiki/index.md`, following `CONVENTIONS.md`, and commit the fixes.

## Output / Commit Format

- No commit for an audit.
- If fixes were requested and made: commit `longmind: lint fixes - <short summary>`.
- Report format: one heading per check, with findings as bullets, followed by a one-line summary of total issues.
