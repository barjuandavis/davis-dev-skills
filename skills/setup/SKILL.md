---
name: setup
description: >
  Call-once installer for the davis-dev-skills workflow. Run this ONE time in a target
  project — new or existing — to scaffold the agent operating loop: it detects the project
  (git repo, stack, VCS host, existing charter/memory/MCP), asks the human a minimal batched
  set of questions, then writes the platform seam (project-adapter.md), the AGENTS.md
  charter, an in-repo memory/ system, a HANDOFF.md template, and a portable git pre-commit
  gate — merging into (never clobbering) an existing project and showing a plan before it
  writes. Use when bootstrapping the workflow in a repo, or when a repo has the vendored
  skills but no project-adapter.md yet. Not for day-to-day work — the runtime skills
  (orchestrate, commit-gate, review, track, vcs, memory, handoff) handle that.
license: MIT
---

# setup — install the workflow into this project

You are installing the davis-dev-skills operating loop into the current project. Run this
**once**. The other eight skills (`orchestrate`, `commit-gate`, `review`, `track`, `vcs`,
`memory`, `handoff`, `ponytail`) are already vendored alongside this one by the installer —
setup does **not** install them; it detects the project, fills the **project-adapter.md**
seam, writes the charter + memory + hook, and points the charter at those skills.

Work through the five steps in order. Read `references/detect.md` and `references/merge.md`
when a step tells you to. Templates live in this skill's `assets/`.

---

## Step 0 — orient (ponytail)

If `project-adapter.md` already exists at the repo root, setup has likely already run. Stop
and tell the human; offer to re-run only the parts that are missing rather than redo it all.

## Step 1 — DETECT (mechanical, no questions yet)

Run the bundled probe (read-only, writes nothing):

```sh
sh skills/setup/scripts/detect.sh .
```

It emits `key=value` facts: `git_repo`, `vcs`, `vcs_cli`, `default_branch`,
`gh_available`/`glab_available`, `has_agents_md`/`has_claude_md`/`has_adapter`/`has_memory`/
`has_handoff`/`has_mcp`, `mcp_servers`, `stack`, `gate_command_guess`. If sh is unavailable,
gather the same facts by hand using the tables in `references/detect.md`.

From the facts decide **new vs existing**:
- **New** — no git history, no charter, no memory. Create everything fresh.
- **Existing** — any charter/memory/adapter/repo present → **MERGE mode** for step 4.

You cannot detect the **tracker** — that's a question. Everything else (VCS, stack →
`gate_command`, existing scaffold, existing MCP) comes from detection; read
`references/detect.md` to interpret anything ambiguous.

## Step 2 — ASK (one batched round)

Ask the human the *minimum* to fill the adapter. Pre-fill every answer with the detected
value so most replies are "yes". Keep it to a single batched round:

1. **Tracker** — linear | jira | github-issues | gitlab-issues | none. If not `none`, ask
   the **issue id prefix** (e.g. `ABC`) used in branches/commits.
2. **Human reviewer** — email/handle for sign-off (adapter `human_reviewer`).
3. **Review channels** — confirm the default subset for their setup, in priority order:
   `tracker-in-review` (needs a tracker), `pr-review` (needs a VCS with PRs),
   `interactive-checkpoint` (always available). Default: all that apply; always keep
   `interactive-checkpoint` as a fallback.
4. **Model tiers** — confirm the cheap tier (exploration/grunt) and capable tier
   (reasoning/design) they want mapped. Neutral names in prose; real model ids go only in
   the adapter.
5. **Gate command** — confirm or correct `gate_command_guess`. Must be fast + deterministic
   (unit tests + lint + typecheck). No deploys/e2e. Empty is allowed → hook self-skips.
6. **MCP** — do they want any MCP servers wired now? If yes, which names. (Names only —
   never ask for or store secrets.)

Do not proceed until these are answered. Derive `commit_convention` from the tracker:
with a prefix → `"<issue-id>: <imperative summary>"`; `none` → `"<imperative summary>"`.

## Step 3 — plan the writes

Assemble the values, then build the **plan** (the diff/plan you show before writing). For
each artifact classify it `CREATE` / `MERGE` / `SKIP` per `references/merge.md`. On a **new**
project this is almost all CREATE. On an **existing** project this is the gate that prevents
clobbering — you MUST show it and get one confirmation before any write in step 4.

Artifacts:
- `project-adapter.md` (root) ← `assets/project-adapter.md.tmpl`
- `AGENTS.md` (root) ← `assets/AGENTS.md.tmpl`; if target agent is Claude Code, also a
  one-line `CLAUDE.md` pointing to AGENTS.md
- `memory/MEMORY.md` (+ folder) ← `assets/memory/MEMORY.md.tmpl`
- `HANDOFF.md` (root) ← `assets/HANDOFF.md.tmpl`
- git hook ← `assets/hooks/pre-commit` into a hooks dir + `core.hooksPath`
- `.mcp.json` (root) — only if the human opted in

## Step 4 — WRITE (after confirmation)

On an existing project, **only proceed once the human approves the plan.** Follow the
merge rules in `references/merge.md` — preserve existing files, add only what's missing,
never overwrite human-set values.

**Stamp the templates**, substituting placeholders:

| placeholder | value |
|---|---|
| `{{VCS}}` / `{{VCS_CLI}}` | detected |
| `{{TRACKER}}` / `{{ISSUE_ID_PREFIX}}` | answered (prefix `""` if none) |
| `{{DEFAULT_BRANCH}}` | detected |
| `{{COMMIT_CONVENTION}}` | derived from tracker |
| `{{REVIEW_CHANNELS}}` | YAML list, one `  - channel` per line, priority order |
| `{{HUMAN_REVIEWER}}` | answered |
| `{{MODEL_TIER_CHEAP}}` / `{{MODEL_TIER_CAPABLE}}` | answered |
| `{{GATE_COMMAND}}` | confirmed (may be empty) |
| `{{CONTEXT_THRESHOLD}}` | `0.40` unless the human overrides |
| `{{MCP_SERVERS}}` | comma-separated names, or empty |
| `{{PROJECT_NAME}}` | repo/dir name |
| `{{PROJECT_NOTES}}` / `{{TRACKER}}` in AGENTS.md | fill notes; leave a short stub if none |

**Install the git hook** (`references/merge.md` for the full procedure):
copy `assets/hooks/pre-commit` into `.githooks/` (or the repo's existing `core.hooksPath`),
substitute `{{GATE_COMMAND}}`, `chmod +x` it, then `git config core.hooksPath .githooks`.
If a `pre-commit` already lives there, don't overwrite — show it and ask.

## Step 5 — WIRE MCP (opt-in only)

Only if the human opted in. Merge chosen servers into `.mcp.json` (create
`{"mcpServers":{}}` if absent). Add missing names/commands only; never edit existing
entries; **never write secrets** — reference env vars by name. Record the final names in the
adapter's `mcp_servers`. Full rules in `references/merge.md`.

---

## Done — hand back

Confirm to the human what was written (list the paths), and state plainly:
- the workflow is installed; from now on they invoke the **runtime** skills, not setup;
- the other eight skills are already vendored — the charter now points at them;
- the git hook enforces `gate_command` on every commit (mechanical, agent-agnostic);
- change platforms later by editing `project-adapter.md` — no skill needs rewriting.

If any non-obvious decision was made (unusual gate, non-default hooks dir), add a one-line
`memory/` entry via the **memory** convention so the next session inherits it.
