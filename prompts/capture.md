<!-- longmind-prompt: capture | version: 1.1.0 -->
# Capture

Save new input into `raw/` exactly as given, so it can be processed later.

## Inputs

- The input to save: text, a pasted excerpt, a URL, a transcript, or an attached file (image, PDF, audio transcript).
- Today's date in the owner's local time zone, as `YYYY-MM-DD`.
- The vault root (the folder containing `CONVENTIONS.md`).

## Ordered Steps

1. Update the local repository from its remote, if it has one.
2. Choose a short slug: 2–5 lowercase words from the input, ASCII letters, numbers, and hyphens only.
3. Build the file name `raw/YYYY-MM-DD-<short-kebab-slug>.md`. If that name exists, append `-2`, `-3`, and so on, until it is free.
4. If the input includes an attachment, save it unchanged to `raw/assets/` with a kebab-case name (same collision rule) and link it from the note as `../raw/assets/<file>`. Do not use `./assets/<file>`, which breaks when the note moves to `archive/`.
5. Write the note in this format:

   ```markdown
   # <Short Title>
   Captured: YYYY-MM-DD
   Source: <url or original file name, only if applicable>

   <the input, verbatim>
   ```

6. Leave a blank line between the metadata lines and the body. Omit the `Source:` line when there is no source.
7. Commit with the message `longmind: capture <file name>` and push if a remote exists and pushing is allowed.

**ADR captures.** A coding agent recording an Architecture Decision Record writes a structured capture named `raw/YYYY-MM-DD-adr-<project-slug>-<slug>.md` instead of a verbatim note. Follow [`adr.md`](./adr.md) for its template, file name, and commit message. It is published later by [`process.md`](./process.md).

## Hard Invariants

- Never summarize, rewrite, correct, or reorder the input. Store it verbatim.
- Never write to, move, or edit anything in `wiki/`, `projects/`, or `archive/` during capture.
- Never overwrite an existing file in `raw/`.
- Never delete anything.

## Output / Commit Format

- Commit message: `longmind: capture YYYY-MM-DD-<short-kebab-slug>.md`
- Reply with one short line naming the saved file and, if available, a link to it.
