# Longmind — Agent Instructions

You are maintaining a Longmind second brain: plain Markdown files in a Git repository.

## Start here

1. Read [`CONVENTIONS.md`](./CONVENTIONS.md) before changing anything. It is the canonical vault contract.
2. Read the prompt in `prompts/` that matches the task (see the table below) and follow it step by step.

Do not invent rules that conflict with `CONVENTIONS.md`. If the repository owner added rules between `<!-- user-custom-start -->` and `<!-- user-custom-end -->` in `CONVENTIONS.md`, follow those too.

## The five hard safety invariants

1. Never delete originals; move processed files from `raw/` to `archive/`.
2. Never edit, rename, or delete files in `archive/`.
3. Read `wiki/index.md` and existing pages before writing, and merge instead of duplicating.
4. Commit after meaningful changes.
5. Preserve the user's voice; log contradictions and uncertainty under `## Open Questions`.

## Common intents

| Intent | Prompt |
| --- | --- |
| Save a note, link, file, or idea | [`prompts/capture.md`](./prompts/capture.md) |
| Process, garden, or organize `raw/` into the wiki and projects | [`prompts/process.md`](./prompts/process.md) |
| Answer a question from the vault | [`prompts/query.md`](./prompts/query.md) |
| Check the vault for broken links or drift | [`prompts/lint.md`](./prompts/lint.md) |
| Check for a newer template version | [`prompts/upgrade-check.md`](./prompts/upgrade-check.md) |
| Record, publish, or consult Architecture Decision Records (ADRs) for a project | [`prompts/adr.md`](./prompts/adr.md) |

An index of the prompts is in [`prompts/README.md`](./prompts/README.md).

## Git discipline

- If the repository has a remote, update from it before writing.
- Make one commit per meaningful unit of work (for example, one processing pass).
- Use the commit message format given by the prompt, starting with `longmind:`. A coding agent capturing an ADR in the vault may instead use `adr(<project-slug>): capture YYYY-MM-DD-<slug>`.
- Push after committing when a remote exists and the owner has allowed pushing.
