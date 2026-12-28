# <img src="assets/longmind-icon.svg" alt="Longmind logo" width="44" align="absmiddle" /> Longmind

> An open Markdown second brain: capture notes over time into a living wiki and permanent archive. Works with any AI agent, local model, GitHub, or Obsidian.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Template v1.1.0](https://img.shields.io/badge/Template-v1.1.0-blue.svg)](./CHANGELOG.md)

**[Use this template](https://github.com/raishey/longmind/generate)** to create your own Longmind repository on GitHub, or **[Install on Grok Bot Store](https://x.ai/bot/ot6fGrNnyAY5_R6iWWAo8)** to use Longmind from chat.

## Why Longmind (file-over-app)

- **Own your thinking.** Your notes are plain Markdown in a Git repository you control. They stay readable decades from now, with zero vendor lock-in, and work on GitHub, in Obsidian, or in any text editor.
- **Zero-effort gardening.** Drop messy notes, transcripts, or clips into `raw/`. Your AI runner merges them into topic pages, links related ideas, updates the index, and archives the originals.
- **Built for compounding over time.** Every original is kept verbatim in the immutable `archive/`, while `wiki/` and `projects/` grow into clean, linked knowledge written in your voice.

## Folder map

```text
raw/        -> Inbox: drop messy notes, transcripts, or clips here
wiki/       -> Living topic pages (one topic per kebab-case file) + flat wiki/index.md
projects/   -> Active work: projects/<slug>/README.md (Decisions & Open Questions)
               Optional: projects/<slug>/adr/ for Architecture Decision Records
archive/    -> Immutable originals (YYYY-MM-DD-<slug>.md), never edited or deleted
prompts/    -> Versioned Markdown instructions any AI agent can run
```

The full rules live in [`CONVENTIONS.md`](./CONVENTIONS.md). Every agent starts from [`AGENTS.md`](./AGENTS.md).

## 2-minute quickstart

1. **Create your repository.** Click **[Use this template](https://github.com/raishey/longmind/generate)** and create a **Private** repository, or run:
   ```bash
   gh repo create my-longmind --private --template raishey/longmind --clone
   cd my-longmind
   ```
2. **Pick your runner** from the section below and open your repository with it.
3. **Drop a note** into `raw/` as a Markdown file (for example `raw/2026-12-18-idea.md`), or ask your runner to "save this".
4. **Process it** by asking your runner to run [`prompts/process.md`](./prompts/process.md), then browse the result in [`wiki/index.md`](./wiki/index.md).

## Pick your runner

### Grok Bot (fastest)

The official **Longmind** bot is available on the Grok Bot Store. It handles first-run onboarding, captures notes and files from chat, merges them into your wiki automatically (or shows proposed changes first in suggest-and-confirm mode), and can optionally sweep `raw/` each evening.

**[Install Longmind on the Grok Bot Store](https://x.ai/bot/ot6fGrNnyAY5_R6iWWAo8)**

Your notes stay in your own private GitHub repository, so you can also use any of the runners below on the same files.

### Claude Code / Cowork / Cursor

1. Clone your private repository and open it:
   ```bash
   git clone https://github.com/<you>/my-longmind.git
   cd my-longmind
   ```
2. Start your agent in that folder. `CLAUDE.md` and `AGENTS.md` load automatically and point to the vault rules.
3. Copy and paste any of these starter prompts:

   - **Capture:** `Save this to raw/ following prompts/capture.md: <your note>`
   - **Process:** `Process raw/ by following prompts/process.md step by step, then commit the result.`
   - **Query:** `Using prompts/query.md, what does my wiki say about <topic>? Cite the files.`
   - **Lint:** `Run prompts/lint.md and report any problems. Don't change files.`

### Hermes and local models (Ollama, LM Studio, llama.cpp, and others)

Every prompt in `prompts/` is short, deterministic, and single-pass, and uses no proprietary tool calls. Any local agent that can read and write files and run Git can follow them.

1. Clone your repository and point your local agent at that folder.
2. Give it these files, in this order: [`AGENTS.md`](./AGENTS.md), [`CONVENTIONS.md`](./CONVENTIONS.md), and the prompt for the task, usually [`prompts/process.md`](./prompts/process.md).
3. A simple workflow:
   - Save notes as `raw/YYYY-MM-DD-<slug>.md` (yourself, or by asking the agent to follow `prompts/capture.md`).
   - Ask: `Read AGENTS.md, CONVENTIONS.md, and prompts/process.md, then process raw/.`
   - Review the changes with `git diff` and `git log`, and commit if the agent did not.
   - Ask questions with `prompts/query.md`.

Smaller models do best with one prompt at a time and a few notes per pass (`prompts/process.md` handles at most 5 notes per pass).

### Obsidian (optional visual layer)

Open the cloned folder as an Obsidian vault (**Open folder as vault**) to get Graph View, Backlinks, and instant local search. Longmind uses standard relative Markdown links, so two settings matter:

In **Settings → Files and links**:

1. Turn **off** "Use [[Wikilinks]]".
2. Set **New link format** to **Relative path to file**.

`.obsidian/` is already listed in `.gitignore`, so your personal Obsidian settings stay on your machine.

### Future hosted "Max" edition

A future hosted "Max" offering for non-technical users will run on this exact same open Markdown folder contract.
Starting here means zero lock-in and an easy move in either direction.

## The 5 safety invariants

1. **Move-only: never delete originals.** Processed notes are moved from `raw/` to `archive/`, never deleted.
2. **The archive is immutable.** Files in `archive/` are never edited, renamed, or deleted.
3. **Read, then merge, before creating.** The runner reads `wiki/index.md` and existing pages first, and merges into existing topics instead of creating duplicates.
4. **Cite every claim and commit after meaningful changes.** Every touched wiki or project page ends with a `## Sources` footer linking to the archived originals, and each processing pass ends in one clear commit you can review or revert.
5. **Preserve your voice and log uncertainty.** Distinctive phrasing is kept. Contradictions are never silently overwritten; they are recorded under `## Open Questions`.

## First 5 minutes: worked example

**Step 1. Drop a note into `raw/2026-12-18-onboarding-call.md`:**

```markdown
# Onboarding call with Maya
Captured: 2026-12-18

Talked with Maya about the Q1 self-serve onboarding rollout. She thinks we should
drop the 5-step wizard and let new users land directly in a pre-filled sample
workspace—her exact phrase: "show value in 30 seconds or they bounce."
We decided to cut the wizard for v1. Still unsure whether to keep the email
verification gate before or after the sample workspace.
```

**Step 2. Run [`prompts/process.md`](./prompts/process.md).** It makes 4 clean changes:

1. **Archived verbatim:** `raw/2026-12-18-onboarding-call.md` moves to `archive/2026-12-18-onboarding-call.md`, unchanged.

2. **Created `wiki/self-serve-onboarding.md`:**

   ```markdown
   # Self-Serve Onboarding

   New users should land directly in a pre-filled sample workspace rather than a multi-step setup wizard—goal is to "show value in 30 seconds or they bounce."

   ## Open Questions
   - Should email verification happen before or after entering the sample workspace? (2026-12-18)

   ## Sources
   - [2026-12-18-onboarding-call.md](../archive/2026-12-18-onboarding-call.md)
   ```

3. **Created `projects/q1-onboarding/README.md`:**

   ```markdown
   # Q1 Onboarding

   Rollout of the v1 self-serve onboarding experience. See [Self-Serve Onboarding](../../wiki/self-serve-onboarding.md).

   ## Decisions
   - 2026-12-18: Cut the 5-step setup wizard for v1 in favor of a pre-filled sample workspace.

   ## Open Questions
   - Placement of the email verification gate (before vs. after sample workspace).

   ## Sources
   - [2026-12-18-onboarding-call.md](../../archive/2026-12-18-onboarding-call.md)
   ```

4. **Updated `wiki/index.md`** between the `<!-- TOPICS_START -->` and `<!-- TOPICS_END -->` markers:

   ```markdown
   - [Self-Serve Onboarding](./self-serve-onboarding.md) — Landing new users in a pre-filled sample workspace instead of a setup wizard.
   ```

The commit message would be: `longmind: process 1 raw note -> created 1, updated 0 wiki page(s), updated 1 project(s)`.

## Prompts reference

| Prompt | Purpose |
| --- | --- |
| [`prompts/capture.md`](./prompts/capture.md) | Save a note, link, or file verbatim into `raw/`. |
| [`prompts/process.md`](./prompts/process.md) | Garden `raw/` into `wiki/` and `projects/`, then archive the originals. |
| [`prompts/query.md`](./prompts/query.md) | Answer questions from the vault with citations. |
| [`prompts/lint.md`](./prompts/lint.md) | Audit links, the index, sources, and the `raw/` backlog. |
| [`prompts/upgrade-check.md`](./prompts/upgrade-check.md) | Check for template updates and propose an opt-in upgrade. |
| [`prompts/adr.md`](./prompts/adr.md) | Record, publish, and consult optional per-project Architecture Decision Records. |

See [`prompts/README.md`](./prompts/README.md) for the shared prompt structure and global rules.

### Architecture Decision Records (optional)

Coding agents working on a software project can keep formal Architecture Decision Records in the vault. An agent writes a Nygard-style ADR capture to `raw/YYYY-MM-DD-adr-<project-slug>-<slug>.md`, and the next processing pass publishes it as `projects/<project-slug>/adr/YYYY-MM-DD-<slug>.md`, updates that project's ADR index and activity log, handles superseding, and archives the capture. At the start of a coding session, agents read the project's ADR index and any pending ADR captures in `raw/`. Projects that do not use ADRs need no changes. See [`prompts/adr.md`](./prompts/adr.md).

## Versioning and safe upgrades

- The template version is the single line in [`VERSION`](./VERSION) (currently `1.1.0`). Changes are listed in [`CHANGELOG.md`](./CHANGELOG.md).
- Versions follow Semantic Versioning:
  - **MAJOR**: a breaking change to the vault contract.
  - **MINOR**: a backward-compatible new prompt or convention.
  - **PATCH**: wording or reliability fixes with no contract change.
- **Template-managed files** (upgrades may change them): `VERSION`, `CHANGELOG.md`, `CONVENTIONS.md`, `AGENTS.md`, `CLAUDE.md`, `prompts/*`, `.gitignore`.
- **User-owned files** (upgrades never touch them): `raw/`, `wiki/`, `projects/`, `archive/`, `README.md`.
- Personal rules go between `<!-- user-custom-start -->` and `<!-- user-custom-end -->` at the bottom of `CONVENTIONS.md`. Upgrades copy this block over unchanged.
- Upgrades are opt-in. [`prompts/upgrade-check.md`](./prompts/upgrade-check.md) compares your `VERSION` with the latest release on `github.com/raishey/longmind`, summarizes what changed, and, only if you agree, opens a pull request on branch `longmind/upgrade-vX.Y.Z` for you to review and merge. Nothing is overwritten automatically.

## License

[MIT](./LICENSE) © 2026 Steve Hebert
