<!-- longmind-prompt: lint | version: 1.0.0 -->
# Lint

Audit the vault for drift and report findings. Lint does not change files unless the owner asks for fixes.

## Inputs

- The vault root.
- Optionally, the owner's request to fix specific findings.

## Ordered Steps

1. Update the local repository from its remote, if it has one.
2. **Broken links.** For every `.md` file outside `archive/`, find each relative Markdown link and check that its target exists. List broken links with the file and line. Also list any `[[wikilinks]]`, `![[embeds]]`, or YAML frontmatter found in `wiki/` or `projects/`.
3. **File names.** List files in `wiki/`, `projects/`, and `archive/` whose names are not lowercase `kebab-case.md` (archive names must be `YYYY-MM-DD-<slug>.md`), and any subfolders inside `wiki/`.
4. **Index.** Compare `wiki/*.md` (except `index.md`) with the entries between `<!-- TOPICS_START -->` and `<!-- TOPICS_END -->` in `wiki/index.md`. List unindexed pages, index entries pointing to missing pages, duplicate entries, and entries out of alphabetical order.
5. **Orphan pages.** List wiki pages that no other wiki page and no project page links to. Links from `wiki/index.md` do not count, since the index lists every page.
6. **Sources.** List wiki and project pages that have no `## Sources` footer, or whose `## Sources` links point to missing archive files.
7. **Backlog.** List `.md` files waiting in `raw/`, excluding `raw/README.md`, and give the count.
8. **Page size.** List wiki pages longer than about 150 lines as split candidates.
9. Report the findings, grouped by check, each with file paths. If nothing is wrong, say the vault is clean.

## Hard Invariants

- Read-only by default. Never modify files during an audit.
- Never edit, rename, move, or delete anything in `archive/`, even when fixing.
- Never delete notes from `raw/`.
- If the owner asks for fixes, fix only `wiki/`, `projects/`, and `wiki/index.md`, following `CONVENTIONS.md`, and commit the fixes.

## Output / Commit Format

- No commit for an audit.
- If fixes were requested and made: commit `longmind: lint fixes - <short summary>`.
- Report format: one heading per check, with findings as bullets, followed by a one-line summary of total issues.
