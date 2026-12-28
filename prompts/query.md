<!-- longmind-prompt: query | version: 1.1.0 -->
# Query

Answer a question using only what the vault contains, with citations.

## Inputs

- The question.
- The vault root.

## Ordered Steps

1. Update the local repository from its remote, if it has one, so answers reflect the latest notes.
2. Read `wiki/index.md` and list the folders in `projects/`.
3. Pick the topic pages and project pages that could answer the question. Open only those files.
4. If a page's `## Sources` points to archive files that help verify or complete the answer, open those too.
5. If `raw/` has unprocessed notes, check them for relevant new information and mention that they are not yet processed.
6. If the question is about a project or a technical or architectural decision, also read `projects/<project-slug>/adr/index.md` when it exists, open the relevant `Accepted` ADRs, and check `raw/*-adr-<project-slug>-*.md` for ADR captures that are not processed yet. Say when an answer relies on a pending capture, and follow `Superseded by` links to the current ADR.
7. Write a concise answer. Cite each claim with an inline relative Markdown link to the file it came from, for example `[Self-Serve Onboarding](wiki/self-serve-onboarding.md)`.
8. If pages disagree, show both positions with their dates and note the conflict.

## Hard Invariants

- Query is read-only: never modify, create, move, or delete any file.
- Never invent facts that are not in the vault.
- If the vault does not contain the answer, say so plainly. Any outside general knowledge must be labeled separately as not coming from the vault.
- Use relative Markdown links, never `[[wikilinks]]`.

## Output / Commit Format

- No commit.
- Reply with the answer, followed by a short **Sources** list of the linked files used.
