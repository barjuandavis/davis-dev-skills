---
name: memory
description: >
  The in-repo durable-memory convention: a git-versioned `memory/` folder at the project
  root holding a `MEMORY.md` index plus one file per durable fact (frontmatter, statement,
  Why, How to apply, `[[links]]`). Use at the start of every session to read `memory/MEMORY.md`
  before acting, and any time you learn something durable — a user/team preference, a
  correction or piece of feedback (with its why), a project goal or constraint not derivable
  from code, or a pointer to an external resource. Also use before persisting anything, to
  check whether an existing memory file already covers it. Do not use for facts the repo
  already records (code structure, past fixes, git history) or for anything scoped to only
  the current conversation.
license: MIT
---

# memory — in-repo durable memory

One memory system: an in-repo `memory/` folder, git-versioned, travels with the repo, visible
to the whole team (human or agent). This is distinct from any agent-harness memory feature —
never rely on one instead of the other; this folder is the durable source of truth.

**Read `memory/MEMORY.md` at the start of every session**, before you start acting. It is the
index — one line per fact, each linking a detail file in the same folder.

## Structure

```
memory/
  MEMORY.md          # index: one line per fact, links below
  <slug>.md           # one file per durable fact
  <slug>.md
  ...
```

`MEMORY.md` holds nothing but the index line format:

```markdown
- [Title](slug.md) — one-line hook
```

Add a pointer line here **every time** you write a new memory file — an orphaned fact file
that isn't indexed is as good as lost. Keep the index in file-creation or logical order; don't
reorder existing lines just to tidy.

## File format (one fact per file)

Each `memory/<slug>.md` is:

```markdown
---
name: <kebab-slug>
description: <one line — what this fact is, used for recall>
metadata:
  type: user | feedback | project | reference
---

<The fact, stated plainly, one or two sentences.>

Why: <dated origin — who decided, when, in what context. Convert relative dates
("yesterday", "last week") to absolute dates at write time.>

How to apply: <what to actually do differently because this fact is true.>
```

- `name` — kebab-case, matches the filename minus `.md`.
- `description` — the line a future session scans to decide if this file is relevant; write it
  for recall, not for decoration.
- `metadata.type` — pick one:
  - `user` — a standing preference of a specific person (how they like things done).
  - `feedback` — a correction the team gave on past agent/human work.
  - `project` — a goal, constraint, or decision about the project itself.
  - `reference` — a pointer to an external resource (doc, dashboard, API, repo).
- **`feedback` and `project` entries require Why and How to apply.** `user` and `reference`
  entries may drop them if the statement is already self-contained (a preference or a link
  doesn't always need a justification) — but include them when there's a real "why" worth
  keeping.
- Link related memories inline with `[[slug]]` (slug only, no `.md`, no path). This is how a
  reader — human or agent — follows a decision to what it depended on or what it later changed.

See `assets/memory-entry.md.tmpl` for a blank file to copy when creating a new fact.

## What to persist

Durable, non-obvious things that a fresh session or a new team member would otherwise have to
be told again:

- A user or team **preference** that shapes how work gets done (naming style, tone, workflow
  quirk) and isn't written down anywhere else.
- **Feedback or a correction** — something was done, the human pushed back, here's why and
  what changes going forward.
- A **project goal or constraint** that doesn't fall out of reading the code (a business
  reason for an odd decision, a deadline-driven tradeoff, a "we deliberately don't do X
  because Y").
- A **pointer** to an external resource worth remembering (a dashboard URL, an API's quirks, a
  doc that answers a recurring question) — capture the pointer, not a copy of its contents.

## What NOT to persist

- Anything the repo **already records**: code structure, function behavior, past bug fixes,
  commit history. If you can `grep` or `git log` your way to it, it doesn't belong in `memory/`.
- Anything scoped to **only the current conversation** — a one-off clarification that has no
  bearing on future sessions.
- If asked to remember something the repo already shows plainly, don't restate it — capture
  only what was **non-obvious** about it (the reasoning, the exception, the part code can't
  say).

## Hygiene

- **Before adding, check for an existing file that already covers it.** Scan `MEMORY.md`, and
  grep `memory/*.md` for the topic. Update the existing file (and its `description` if the fact
  changed) rather than creating a near-duplicate.
- **Delete memories that turn out wrong.** A stale preference or an overturned decision is
  worse than no memory at all — remove the file and its `MEMORY.md` line together; don't leave
  a dangling link.
- **Keep the index in sync.** Every file add, rename, or delete gets a matching change to
  `MEMORY.md` in the same pass — never let the index drift from the folder contents.

## Recall caution

A memory reflects what was true **when it was written**. If a fact names a specific file,
flag, function, or config value, **verify it still exists / still holds** before acting on it —
don't act on a stale pointer as if it were current fact. If it no longer holds, update or
delete the memory file per Hygiene above.

## Composition with other skills

- **handoff** — a context handoff often surfaces durable facts worth keeping; write them into
  `memory/` (not just the one-off `HANDOFF.md`) before ending the session.
- **setup** — scaffolds the initial `memory/MEMORY.md` (see its `assets/memory/MEMORY.md.tmpl`)
  when installing this skill set into a project for the first time.
