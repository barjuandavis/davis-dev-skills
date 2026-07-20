# davis-dev-skills

A set of **agent-agnostic** skills that give any AI coding agent the ergonomics to run a
software project well: tight token budgets, a complete workflow loop with dynamic subagents deployment, and a human review layer. Written in the open [agentskills.io](https://agentskills.io) `SKILL.md` format, so they work across Claude Code, Cursor, OpenCode, Cline, and other agents.

## What it does

Run one skill — **`setup`** — in any project (new or existing). It detects your stack, version control, and issue tracker, asks a few questions, and scaffolds:

- an `AGENTS.md` **charter** (short, cheap-per-session operating rules),
- a `project-adapter.md` **seam** that maps the workflow onto *your* platform
  (GitHub or GitLab; Linear, Jira, or GitHub/GitLab Issues — swap by editing one file),
- an in-repo `memory/` system, a `HANDOFF.md` template,
- a portable **git pre-commit hook** that runs your tests/lint before any commit,
- and vendors the runtime skills below into the project.

On an **existing** project it *merges and augments* — it never clobbers your files, and shows you a diff before writing.

## Install

```sh
npx skills@latest add barjuandavis/davis-dev-skills
```

Then, inside your project, invoke the `setup` skill (e.g. `/setup` in Claude Code, or ask your agent to "run the setup skill").

> Note: `npx skills` is a third-party installer (it fans one `SKILL.md` into each agent's
> directory). Several forks share the name — if a flag behaves unexpectedly, check which
> package `npx skills@latest` resolved to. The skills themselves are plain, portable
> `SKILL.md` files and can also be copied into any agent's skills directory by hand.

## The skills

| Skill | What it's for |
|---|---|
| **setup** | Call-once installer / project scaffolder (merge-safe). |
| **orchestrate** | Lead-agent operating model: when to delegate vs. edit inline, model-tier selection, context budgeting. |
| **commit-gate** | No commit without a gate: git pre-commit hook + staged-diff review + judged end-to-end verify. |
| **review** | Human review layer: tracker "In Review", PR review, and interactive checkpoints. |
| **track** | Tracker-agnostic issue & project-update standard (Linear / Jira / GitHub / GitLab Issues). |
| **vcs** | Version-control-agnostic branch / commit / PR standard (GitHub / GitLab / plain git). |
| **memory** | In-repo durable memory (facts that survive across sessions). |
| **handoff** | Context handoff before the token threshold. |
| **ponytail** | Laziness/quality discipline — the simplest solution that works. |

## How it's built

See [`DESIGN.md`](./DESIGN.md) for the contract all skills follow (the adapter schema, neutral vocabulary, token rules, and the closed workflow loop). Skills live under `skills/<name>/SKILL.md`.

## License

MIT. `ponytail` is vendored under its own MIT license.
