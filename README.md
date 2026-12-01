# davis-dev-skills

A set of **agent-agnostic** skills that give any AI coding agent the ergonomics to run a
software, CMS, or client project well: tight token budgets, a complete workflow loop with
role-based subagent orchestration, pre-human agent review, human sign-off with per-action
consent, and safe production releases. Written in the open
[agentskills.io](https://agentskills.io) `SKILL.md` format, so they work across Claude
Code, Cursor, OpenCode, Cline, Antigravity, and other agents.

## What it does

Run **`setup`** once in any project (new or existing — or re-run to migrate trackers/scope).
It detects your stack, version control, identity, and hooks, asks one batched round of
questions, and scaffolds:

- a canonical `AGENTS.md` **charter** (short, cheap-per-session operating rules + interaction
  protocol + precedence rule) and a thin `CLAUDE.md` pointer (zero drift),
- a `project-adapter.md` **seam** that maps the workflow onto *your* platform, profile
  (`code | cms | non-git`), role-based model routing, two-tier gates, and companion repos,
- an in-repo `memory/` system (paired with user-level and machine-local memory tiers),
- a portable **git pre-commit hook** running your fast gate before any commit,
- an optional `HANDOFF.md` template (for `tracker: none` repos).

On an **existing** project it *merges and augments* — it never clobbers your files, and shows you a diff before writing.

## Install

```sh
npx skills@latest add barjuandavis/davis-dev-skills
```

Then, inside your project, invoke **`setup`** once to scaffold the project, and start
every future session with **`orient`**.

> Note: `npx skills` is a third-party installer (it fans one `SKILL.md` into each agent's
> directory). Several forks share the name — if a flag behaves unexpectedly, check which
> package `npx skills@latest` resolved to. The skills themselves are plain, portable
> `SKILL.md` files and can also be copied into any agent's skills directory by hand.

## The twelve skills

| Skill | What it's for |
|---|---|
| **setup** | Installer & migrator: detects project, scaffolds canonical `AGENTS.md` + `CLAUDE.md` pointer, `project-adapter.md`, `memory/`, and git hook (merge-safe). |
| **orient** | Mandatory read-only session-start preflight (`[handoff] [afk]`): probes any folder, syncs repos, verifies VCS/git/hooks/MCP identity, reads tracker + memory, audits handoffs/inherited rules, maps capabilities, asks open questions in one batch. |
| **orchestrate** | Lead-agent operating model: role-based routing (`recon`/`builder`/`reviewer`/`lead`) with fallback chains, 2-strikes escalation, resource & process hygiene, worktree-aware git rules, typed specs. |
| **commit-gate** | No mutation without a gate: two-tier mechanical gate (`gate_fast` + serialized `gate_full`), staged-diff hygiene (secrets/size/CRLF/author), and two-lane verify for code, CMS, and deliverables. |
| **review** | Two-layer review: Layer 1 pre-human independent agent review (code + design/copy) + Layer 2 human sign-off channels with strict per-action consent and honest wrap-up reports. |
| **release** | Production release & migration runbook: DDL/data migration safety, emulator rehearsal, `"migrate and merge"` sequencing, stacked/multi-repo merges, post-deploy probes, and index parity. |
| **track** | Tracker-agnostic issues, project updates, and time tracking (`1 agent = 1 count`), clickable links + Project column, draft-first transcript intake (Linear / Jira / GitHub / GitLab / custom MCP). |
| **vcs** | Version-control-agnostic branch/commit/PR standard (`one concern per PR`, rolling-staging waves, companion repos, direct-main ops repos), identity preflight, no AI trailers. |
| **memory** | Three-tier durable memory (user-level cross-project, in-repo `memory/`, machine-local) — never work state. |
| **handoff** | Wave-boundary / session-end handoff: tracker-first when a tracker exists (with optional successor thread launch); `HANDOFF.md` only when `tracker: none` or moving uncommitted work. |
| **ponytail** | Laziness/quality discipline — the simplest solution that works, calibrated across code, deliverables, and verification (never skipping UX craft). |
| **impeccable** | Frontend & native UI design vocabulary, craft floor, anti-slop bans, steering/polish moves, and scored `critique`/`audit` playbooks (curated excerpt of [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) `skill-v4.12.1`). |

## How it's built

See [`DESIGN.md`](./DESIGN.md) for the contract all twelve skills follow (adapter schema,
neutral vocabulary, token rules, and the closed workflow loop). Skills live under
`skills/<name>/SKILL.md`.

## License

MIT. `ponytail` is vendored under its own MIT license. `impeccable` is a curated,
agent-agnostic excerpt derived from [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable)
(`skill-v4.12.1`) under the Apache License 2.0 (see [`skills/impeccable/LICENSE`](./skills/impeccable/LICENSE)
and [`skills/impeccable/NOTICE.md`](./skills/impeccable/NOTICE.md)).
