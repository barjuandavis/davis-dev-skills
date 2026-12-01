# davis-dev-skills — design contract

This is the **single source of truth** every skill in this repo is authored against.
If you are writing or editing a skill here, follow this document exactly so the twelve
skills stay consistent and composable. It is a contract, not a tutorial.

## What this repo is

A set of **agent-agnostic** skills (agentskills.io `SKILL.md` format) that, when
installed into a project, give any AI coding agent the ergonomics needed to run that
project with (a) tight token consumption, (b) a complete, closed workflow loop, and
(c) a two-layer review model (pre-human agent review + human review layer). Installed
via `npx skills add barjuandavis/davis-dev-skills`.

The entry point for installation is **`setup`** (call-once + re-run/migrate). At runtime,
every session starts with **`orient`** and runs through the closed loop below.

## Non-negotiable authoring rules (agentskills.io spec)

1. Every skill lives at `skills/<name>/SKILL.md`. `name` in frontmatter **must equal the
   folder name** (lowercase, hyphens, no `--`, 1–64 chars).
2. Frontmatter: `name` + `description` are required. `description` states **what it does
   AND when to use it**, ≤1024 chars. Optional: `license`, `compatibility`, `metadata`,
   `argument-hint`. Do **not** use `allowed-tools` (experimental, unevenly supported).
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
root**. Every skill that touches a tracker, VCS, model routing, gate, or release **reads
it first** and uses its values — never hardcodes a platform or model ID in charters or
skills. Schema (YAML frontmatter):

```yaml
profile: code               # code | cms | non-git
vcs: github                 # github | gitlab | plain-git | bitbucket | none
vcs_cli: gh                 # gh | glab | git | none
vcs_account: ""             # expected CLI login/org (checked by orient & vcs)
git_user_email: ""          # expected commit author email (checked by orient & commit-gate)
default_branch: main
branch_model: feature-pr    # feature-pr | rolling-staging | direct-main
companion_repos: []         # sibling repos synced/mirrored in lockstep (paths or names)
tracker: linear             # linear | jira | github-issues | gitlab-issues | custom-mcp | none
tracker_projects: []        # all project names/IDs checked during orient & track
issue_id_prefix: ABC        # used in commit messages + branch names ("" if none)
commit_convention: "<issue-id>: <imperative summary>"
time_tracking: false        # true | false (rule: 1 agent = 1 count; 3 parallel agents = 3x)
review_channels:            # any subset, in priority order
  - tracker-in-review       #   move issue to In Review + @mention human reviewer
  - pr-review               #   open a PR, human approves the diff
  - interactive-checkpoint  #   agent pauses in-session and asks the human
human_reviewer: name@example.com
roles:                      # single source of truth for model routing (never in charters)
  lead: <model>             #   PM / orchestrator / synthesis
  recon: [<model>]          #   read-only exploration, doc reading (free tiers allowed here only)
  builder: [<model>]        #   implementation fallback chain (first healthy model wins)
  reviewer_code: <model>    #   independent adversarial code/guard review + 2-strikes escalation
  reviewer_ux: <model>      #   design, accessibility, and UX copy review
gate_fast_command: ""       # fast mechanical check run per commit (typecheck/lint/unit)
gate_full_command: ""       # full suite run once per wave/PR, serially (e2e/db/build)
gate_command: ""            # legacy alias if only one gate exists (treated as gate_fast)
prototype_storage: scratch  # scratch | committed (e.g. docs/specs/)
parity_surfaces: []         # companion surfaces to check (e.g. design-system, mcp-docs, search-index)
outward_actions_need_yes:   # each requires explicit per-action approval
  - push
  - merge
  - deploy
  - publish
  - migrate
  - bulk-tracker-write
mcp_servers: []             # names of wired MCP servers, informational
```

Skills refer to these as *adapter values* (e.g. "use `roles.builder`", "run
`gate_fast_command`"). When a value is `none`/empty, degrade gracefully (e.g.
`tracker: none` → skip issue-state steps, use `HANDOFF.md` + PR/interactive-checkpoint;
`profile: non-git` → skip git/PR ceremony and apply deliverable QA gates).

## Neutral vocabulary (use these terms, not vendor names)

- **Role tiers** — never name a specific vendor model in skill prose or charters; map
  concrete model IDs (and optional effort settings) only in `project-adapter.md`:
  - *lead* = PM / orchestrator / final synthesis.
  - *recon* = read-only exploration, enumeration, doc extraction (free tiers permitted
    here only, never for writes).
  - *builder* = implementation and mechanical/feature edits (ordered fallback chain).
  - *reviewer_code* = independent read-only adversarial code/security/guard review, plus
    escalated building after 2 strikes.
  - *reviewer_ux* = design, accessibility, and two-way UX copy review.
- **Charter** = the project's operating rules, stored in **one canonical file**:
  `AGENTS.md` at the repo root, paired with a thin pointer file `CLAUDE.md` that directs
  Claude-family harnesses to read `AGENTS.md`. Edit `AGENTS.md` only — `CLAUDE.md` never
  duplicates rules, eliminating charter drift.
- **Precedence** = `human now > live tracker > charter (AGENTS.md) > adapter (project-adapter.md) > memory`.
  When the human changes a standing rule, update the affected canonical file(s) in the
  same turn; mark session-only overrides explicitly so they do not become permanent rules.
- **The human / the reviewer** = adapter `human_reviewer`.

## The twelve skills (fixed names + cross-reference convention)

Cross-reference another skill by name in prose: "invoke the **handoff** skill". Never by
file path.

| Skill | Purpose (one line) |
|---|---|
| `setup` | Installer and migrator: detect project, ask minimal questions, write canonical `AGENTS.md` + thin `CLAUDE.md` pointer, `project-adapter.md`, `memory/`, optional `HANDOFF.md`, and git hook. Supports re-run/migrate for tracker swaps, scope expansion, and provider switches. |
| `orient` | Mandatory read-only session-start preflight (`[handoff] [afk]`): probes any folder (with or without git/charter/tracker), syncs primary + companion repos, verifies VCS/git/hooks/MCP identity, reads live tracker across all `tracker_projects` and `memory/`, audits handoff staleness and inherited rules, maps capabilities/browser/harness tools (optional `references/t3-code.md`), outputs one concise brief + one batched question dialog, and stops until confirmed (unless `afk`). |
| `orchestrate` | Lead-agent operating model: threshold delegation, 4-role model routing with fallback chains and 2-strikes escalation, shared-resource & process hygiene (DB/browser/PID safety), worktree-aware git rules, enumerate-then-fan-out, typed specs (MD/HTML/CLI), lead verification of subagent claims. |
| `commit-gate` | No mutation without a gate: two-tier mechanical gate (`gate_fast` per commit, serialized `gate_full` per wave), expanded staged-diff hygiene (secrets, size, CRLF, author email), two-lane judged verify extended to CMS publishes and client deliverables. |
| `review` | Two-layer review model: Layer 1 pre-human independent agent review (code + design/copy, bounded 2–3 rounds) + Layer 2 human sign-off channels, strict per-action consent for outward actions, draft-first mutations, and honest wrap-up reporting. |
| `release` | Production release and migration runbook: DDL/data migration safety, emulator rehearsal, backup, explicit `"migrate and merge"` order, bottom-up stacked/multi-repo merges, post-deploy probes, CDN/search-index parity, and release changelog. |
| `track` | Tracker-agnostic issue, project-update, and time-tracking standard (1 agent = 1 count across parallel agents), clickable issue links + Project column, draft-first transcript intake, strict adapter-tracker lock. Platform detail in `references/{linear,jira,github-issues,gitlab-issues,custom-mcp}.md`. |
| `vcs` | Version-control-agnostic branch/commit/PR standard ("one concern per PR" supporting feature-PR, rolling-staging waves, stacked PRs, companion repos, and direct-main ops repos), identity preflight, and no-AI-trailer override. Detail in `references/{github,gitlab,plain-git}.md`. |
| `memory` | Durable memory convention across three scopes (user-level cross-project preferences, in-repo `memory/` technical facts, machine-local quirks) — never work state. Same-turn writes on `"record this"`, durable vs session-only tagging, recall verification. |
| `handoff` | Wave-boundary / session-end handoff: tracker-first when a tracker exists (issue states + hours + Project Update + optional successor thread launch), `HANDOFF.md` only when `tracker: none` or moving uncommitted work across machines; never written on feature branches. |
| `ponytail` | Laziness/quality discipline (MIT, vendored): the laziest solution that actually works, scoped to builder code, deliverables, and verification calibration — with user-facing UX design explicitly protected from shortcuts. |
| `impeccable` | Frontend & native UI design vocabulary, craft floor, and critique/audit playbooks (Apache-2.0, curated excerpt of `pbakaus/impeccable` `skill-v4.12.1`): visitor modes, anti-slop bans, steering/refinement moves, and scored UX/technical reviews (`roles.reviewer_ux`). |

## The closed loop (why the set is complete — goal b)

`setup` scaffolds/migrates → **`orient`** opens every session read-only → `orchestrate`
runs the lead ↔ subagent loop → builders code under `ponytail` discipline (and UI work
under `impeccable` craft floor) → `commit-gate`
blocks bad diffs and unverified mutations → `review` runs Layer 1 agent review (`reviewer_code`
+ `reviewer_ux` with `impeccable` critique/audit) then Layer 2
human sign-off with per-action consent → `vcs` + `track` record branches, PRs, issue state,
and agent time → **`release`** safely sequences migrations, merges, deploys, and parity
checks → `memory` persists durable lessons across user/repo/machine tiers → `handoff`
closes the session cleanly (tracker-first or `HANDOFF.md`) for the next `orient`.

## Human review layer (goal c) — two layers, three human channels

Defined in `review`:
- **Layer 1 (Agent review):** read-only `reviewer_code` + `reviewer_ux` run before human
  eyes, capped at 2–3 rounds (scaled down for prototypes).
- **Layer 2 (Human review):** selected per project via `review_channels`:
  1. **tracker-in-review** — move issue to In Review + @mention reviewer; human moves to Done.
  2. **pr-review** — open PR (or deploy preview / CMS staging release); human approves.
  3. **interactive-checkpoint** — pause in-session with strict per-action consent before any
     item in `outward_actions_need_yes`. Always available.

## Enforcement layers (agent-agnostic first, harness-specific optional)

- **Portable / mechanical**: a **git hook** (`core.hooksPath`) runs `gate_fast_command`
  (or `gate_command`). Fires regardless of which agent drives the commit.
- **Prose / intent**: canonical `AGENTS.md` (with `CLAUDE.md` pointer) + skills tell the
  agent *why* and *when*. Baseline.
- **Optional, harness-specific**: `setup` MAY additionally configure harness hooks, clearly
  labeled as optional and never a dependency.
