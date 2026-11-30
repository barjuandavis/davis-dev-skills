---
name: orient
description: >
  Mandatory read-only session-start preflight. Run at the start of EVERY session (or when
  the user says "orient", "understand this project", or "orient from handoff") BEFORE any
  edit, branch, commit, or tracker mutation. Reads the charter, adapter, and memory; syncs
  primary and companion repos (checking behind counts and dirty state); verifies VCS, git
  email, and MCP identity; reads live tracker state across all configured projects; checks
  handoff staleness against live state; checks available capabilities/MCPs; and outputs one
  concise orientation brief plus one batched question dialog via the question tool — then
  STOPS until the human confirms.
license: MIT
---

# orient — read-only session-start preflight

Every session opens here. **This skill is strictly read-only.** Do not edit files, create
branches, touch the tracker, run heavy gates, or start builds until the human sees your
brief and tells you to proceed.

## 1. Load project context (in precedence order)

Read these files first (skip gracefully if absent and note what's missing):
1. `AGENTS.md` (canonical charter — `CLAUDE.md` is only a pointer).
2. `project-adapter.md` (profile, VCS/identity, `tracker_projects`, `companion_repos`,
   `roles`, `time_tracking`, `branch_model`).
3. Durable memory: user-level preferences (if present in harness), repo `memory/MEMORY.md`
   (and relevant linked files), and machine-local memory (local mounts, account quirks).
4. `HANDOFF.md` (if present — treat as a hypothesis to verify in Step 4, never blind truth).

Remember the precedence rule:
**Human now > live tracker > `AGENTS.md` > `project-adapter.md` > `memory/`.**
If two files disagree (e.g. stale model routing in `memory/` vs `project-adapter.md`),
flag the contradiction in your brief so it gets fixed cleanly.

If `project-adapter.md` does not exist on a project that should use this workflow, note it
and ask whether to run **`setup`** — do not silently scaffold without asking.

## 2. Verify identity & sync version control (when `profile != non-git`)

Run lightweight, read-only checks (delegate to a `recon` subagent if there are multiple
companion repos):

1. **Identity preflight:**
   - Check `git config user.email` against adapter `git_user_email`.
   - For `vcs: github` / `gitlab`, run full `gh auth status` / `glab auth status` (never
     truncated) and compare active login against `vcs_account`. If mismatched, note the
     exact switch command (`gh auth switch -u <account>`) — do not push or mutate under
     the wrong account.
   - Check `git remote -v` and confirm whether pushing to the active branch triggers a
     production deploy.
   - Check `git config core.hooksPath` to verify the pre-commit gate hook is actually wired.
2. **Sync primary + every `companion_repos` entry:**
   - `git fetch --prune` (read-only against working tree).
   - Check active branch, working-tree cleanliness (`git status --short`), open PRs, and
     how many commits local branches are behind/ahead of origin.
   - **Never silently build on top of a dirty tree or stale branch.** Report uncommitted
     changes, behind counts, and open PRs plainly. (Fast-forwarding a clean default branch
     is fine when clean; stop and report if dirty or diverged.)

## 3. Read live tracker & capability preflight

- **Tracker:** if `tracker != none`, query **every** project listed in `tracker_projects`
  (never only the first one): open/in-progress/in-review issues, active cycle, unread
  notifications/comments, and the latest Project Update.
  - **Strict tracker lock:** call *only* the tracker configured in `project-adapter.md`.
    Never query a different tracker MCP that happens to be connected in the harness.
- **Capabilities:** confirm the tools this session needs (tracker MCP, CMS MCP, browser
  tools, subagent provider/models from `roles`) are actually available in the current
  harness. If a required MCP or provider is missing or degraded, report it immediately
  instead of discovering it mid-build.

## 4. Reconcile handoff & stale state

If `HANDOFF.md` exists (or a successor prompt was passed in):
- Cross-check its claims against live git and live tracker state.
- **Live tracker and git always beat a stale handoff.** Flag any contradiction explicitly
  (e.g. *"HANDOFF.md lists X as in-progress, but PR #42 merged it 3 days ago"*).

## 5. Output the Orientation Brief — then STOP

Present one tight brief (use `Why / What / Where / Next` framing; plain language, no
unexplained jargon):

1. **Repo & identity status:** primary + companion repos (branch, clean/dirty, behind
   count, open PRs, `gh`/email identity match, hook status).
2. **Live work state:** issue table with **clickable tracker links** and a **Project**
   column (grouped by In Review / In Progress / Ready / Blocked) + latest Project Update
   highlight.
3. **Contradictions & risks:** config drift, stale handoff, missing MCPs, dirty files,
   pending migrations.
4. **Proposed first move:** concrete next step (and whether `time_tracking` timer should
   start once approved).
5. **Open questions (if any):** ask **all** open decisions in **one batched call** using
   the harness's structured question tool — never scatter questions across prose or wait
   until mid-implementation.

**STOP and wait for the human.** Even if the next issue looks obvious, `"orient"` means
understand and align first — never start editing or mutating external state until the
human gives the go-ahead.
