# davis-dev-skills — design contract

This is the **single source of truth** every skill in this repo is authored against.
If you are writing or editing a skill here, follow this document exactly so the nine
skills stay consistent and composable. It is a contract, not a tutorial.

## What this repo is

A set of **agent-agnostic** skills (agentskills.io `SKILL.md` format) that, when
installed into a project, give any AI coding agent the ergonomics needed to run that
project with (a) tight token consumption, (b) a complete, closed workflow loop, and
(c) a human review layer. Installed via `npx skills add barjuandavis/davis-dev-skills`.

The entry point is the **`setup`** skill — the "call once" installer. It detects the
project, asks the human a few questions, and scaffolds the rest (charter, adapter,
memory, git hook), then relies on the other eight skills at runtime.

## Non-negotiable authoring rules (agentskills.io spec)

1. Every skill lives at `skills/<name>/SKILL.md`. `name` in frontmatter **must equal the
   folder name** (lowercase, hyphens, no `--`, 1–64 chars).
2. Frontmatter: `name` + `description` are required. `description` states **what it does
   AND when to use it**, ≤1024 chars. Optional: `license`, `compatibility`, `metadata`.
   Do **not** use `allowed-tools` (experimental, unevenly supported).
3. `SKILL.md` body ≤ ~500 lines / ~5000 tokens. This is a hard token-budget rule — it is
   *why* goal (a) holds. Push depth into `references/*.md` and say explicitly when to read
   them ("read `references/jira.md` when the tracker is Jira").
4. **Never hardcode an agent's directory** (`.claude/…`, `.cursor/…`) in skill content.
   The installer maps skills into agent dirs; skills must be portable.
5. Bundled scripts go in `scripts/`, run **non-interactively** (no prompts — agents run
   non-interactive shells), emit structured stdout + diagnostics to stderr, use exit codes,
   and support `--dry-run` for anything destructive. Prefer POSIX `sh` for portability.
6. Reference files are one level deep, relative to the skill root. No cross-skill file
   references (skills get installed/symlinked independently — a `../other-skill/x` path
   breaks). If two skills need the same asset, each carries its own or `setup` owns it.

## The platform seam: `project-adapter.md`

The one file that makes everything platform-agnostic. `setup` writes it to the **project
root**. Every skill that touches a tracker, VCS, model tier, or gate **reads it first** and
uses its values — never hardcodes a platform. Schema (YAML frontmatter):

```yaml
vcs: github                 # github | gitlab | plain-git | bitbucket | ...
vcs_cli: gh                 # gh | glab | git   (the CLI the vcs skill drives)
tracker: linear             # linear | jira | github-issues | gitlab-issues | none
issue_id_prefix: ABC        # used in commit messages + branch names ("" if none)
default_branch: main
commit_convention: "<issue-id>: <imperative summary>"
review_channels:            # any subset, in priority order
  - tracker-in-review       #   move issue to In Review + @mention human reviewer
  - pr-review               #   open a PR, human approves the diff
  - interactive-checkpoint  #   agent pauses in-session and asks the human
human_reviewer: name@example.com
model_tier_cheap: <model>   # exploration / grunt / A-to-A work
model_tier_capable: <model> # reasoning / design / ambiguity
gate_command: "npm test && npm run lint"   # the mechanical commit gate
context_handoff_threshold: 0.40            # fraction of context window
mcp_servers: []             # names of wired MCP servers, informational
```

Skills refer to these as *adapter values* (e.g. "use `model_tier_capable`", "run
`gate_command`"). When a value is `none`/empty, degrade gracefully (e.g. `tracker: none`
→ skip issue-state steps, use PR + interactive-checkpoint for review).

## Neutral vocabulary (use these terms, not vendor names)

- **cheap tier / capable tier** — the two model classes. Definitions:
  - *cheap tier* = exploration, codebase recon, "A-to-A" grunt work, mechanical edits.
  - *capable tier* = complex reasoning, design, ambiguity, anything requiring judgment.
  Adapter maps them to real models. Never name a specific model in skill prose.
- **charter** = the project's `AGENTS.md` operating rules (not "CLAUDE.md" — that is one
  agent's alias for the same idea; `setup` writes `AGENTS.md` and may add a `CLAUDE.md`
  pointer only when the target agent is Claude Code).
- **the human / the reviewer** = adapter `human_reviewer`.
- **context threshold** = adapter `context_handoff_threshold` (default 40%).

## The nine skills (fixed names + cross-reference convention)

Cross-reference another skill by name in prose: "invoke the **handoff** skill". Never by
file path.

| Skill | Purpose (one line) |
|---|---|
| `setup` | Call-once installer: detect project (new/existing, stack, VCS, tracker, MCP), ask minimal questions, MERGE (never clobber) the charter + adapter + memory + git hook + vendored skills. Shows a diff before writing. |
| `orchestrate` | The operating model: threshold-based delegation (delegate token-heavy/parallel/uncertain work; do trivial deterministic edits inline), cheap-vs-capable model-tier selection, bounded subagent scopes, context-budget discipline. |
| `commit-gate` | No commit without a gate: the portable git pre-commit hook (`gate_command` + staged-diff review) plus a judged end-to-end `verify` of the change. Defines "safe to commit". |
| `review` | The human review layer (goal c): the three `review_channels`, when to use each, how to surface work for human input, and what blocks on human sign-off. |
| `track` | Tracker-agnostic issue/project-update operating standard (the good practices: issue = action+object, acceptance criteria observable, updates are management signals not diaries). Per-platform detail in `references/{linear,jira,github-issues,gitlab-issues}.md`. |
| `vcs` | Version-control-agnostic branch/commit/PR standard + staged-diff hygiene. Per-platform detail in `references/{github,gitlab,plain-git}.md`. |
| `memory` | The in-repo durable-memory convention: `memory/MEMORY.md` index + one-fact files (frontmatter → statement → Why → How to apply → `[[links]]`). When to persist, when not to. |
| `handoff` | Context-handoff ritual at the context threshold: write an in-repo `HANDOFF.md`, commit it, ping the human to start a fresh session. |
| `ponytail` | Laziness/quality discipline (MIT, vendored): the laziest solution that actually works. Applied to all code the agents write. |

## The closed loop (why the set is complete — goal b)

`setup` scaffolds → `orchestrate` runs the PM ↔ subagent loop → work is written under
`ponytail` discipline → `commit-gate` blocks bad commits → `review` gets the human in →
`track` + `vcs` record state on whatever platform → `memory` persists lessons → `handoff`
carries context to the next session before the threshold. Nothing in the loop assumes a
specific vendor; the adapter supplies every platform detail.

## Human review layer (goal c) — the three channels

Defined in `review`, selected per project via `review_channels`:
1. **tracker-in-review** — agent moves the issue to In Review and @mentions the reviewer;
   the reviewer moves it to Done. (Needs a tracker.)
2. **pr-review** — work lands on a branch → PR; reviewer approves the diff. (Needs a VCS
   with PRs; works even with `tracker: none`.)
3. **interactive-checkpoint** — agent pauses in-session and asks the human before a
   commit/push/irreversible step. (Needs nothing; always available.)

## Enforcement layers (agent-agnostic first, Claude-specific optional)

- **Portable / mechanical**: a **git hook** (`core.hooksPath`) runs `gate_command`. Fires
  regardless of which agent drives the commit. This is the baseline `setup` installs.
- **Prose / intent**: the charter + skills tell the agent *why* and *when*. Baseline.
- **Optional, Claude Code only**: `setup` MAY additionally write `.claude/settings.json`
  hooks. It must clearly label these as agent-specific and never make them a dependency.
