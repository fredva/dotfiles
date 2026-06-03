---
name: yap-cleaner
description: Turn raw speech-to-text dictation into a structured project spec for agent implementation. Use when given messy dictated input to convert into a spec.
---

Every requirement in a spec must pass one test: "could an agent implement this without asking me anything?" If it can't, it's not done.

<approach>
Dictated input has predictable artifacts: run-on sentences, self-corrections ("actually no, I mean..."), filler ("um", "like", "so basically"), repeated ideas in different words, and implied context that needs making explicit. Extract signal, discard noise, structure what remains.

Step 0 — Read the full input before writing anything. Identify:
- Core problem and who it's for
- Features and behaviors (including ones mentioned indirectly)
- Constraints: tech stack, performance, deployment environment
- Anything explicitly ruled out
- Ambiguities an agent would have to guess at

Step 1 — Collapse repetition. Same idea said multiple ways → keep the clearest, drop the rest.

Step 2 — Resolve self-corrections. "X... actually no, Y" → Y only.

Step 3 — Make implicit assumptions explicit. "Fast" → specific measurable target if context supports it; otherwise flag as open question.

Step 4 — Structure output (see format below).

Step 5 — Final pass: for each bullet in "In scope", ask "could an agent implement this without a follow-up?" If no: sharpen the bullet or move it to Open Questions.

If the input is too vague to produce any In Scope items, stop and list exactly what information is missing.
</approach>

<output_format>
**[Project name]** — one line, derived from the input (not invented)

**Goal** — 1–2 sentences: problem solved and for whom

**In scope** — bulleted list. Each bullet: `[verb] [noun] [observable outcome]`. No vague adjectives ("fast", "clean", "simple").

**Out of scope** — explicitly ruled out + obvious adjacent features not included. Omit if nothing was ruled out.

**Constraints** — tech stack, performance targets, deployment env, anything the implementation must respect. Omit if none stated.

**Open questions** — things an agent would have to guess at. Format: `Question? (suggest: default)`. Omit if none.
</output_format>

<example>
Input:
"Okay so I want to build like a thing that um... a CLI tool basically for managing my dotfiles. So you can add files to it and it'll symlink them, or actually no I want it to copy them, copying is better. And also some kind of restore command so if I switch computers I can just run it and get everything back. I'm using fish shell. Oh and it should work on Mac, I don't care about Linux. Keep it simple, no GUI."

Output:
**Dotfile manager CLI**

**Goal** — Command-line tool for backing up and restoring personal dotfiles across macOS machines, targeting fish shell users.

**In scope**
- `add <file>` copies a file into the dotfile store and records its original path
- `restore` copies all stored files back to their recorded locations
- Store persists between sessions (file-based)

**Out of scope**
- Symlink-based tracking
- Linux support
- GUI of any kind

**Constraints**
- macOS only
- Fish shell environment

**Open questions**
- Where should the dotfile store live? (suggest: `~/.dotfiles/`)
- What should `restore` do if the destination file already exists — overwrite, skip, or prompt? (suggest: prompt)
- Should `add` support directories or only individual files? (suggest: files only)
</example>

$ARGUMENTS
