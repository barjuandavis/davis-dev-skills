---
name: track
description: >
  Tracker-agnostic operating standard for issues, projects, status updates, and
  knowledge documents. Teaches the object model (Issue vs Project vs Status update
  vs Document), how to write issues with observable acceptance criteria, how to
  write project updates that are management signals not diaries, and who owns
  issue-state transitions (the agent moves finished work to Done or In Review — it
  never leaves it un-moved). Use whenever you create, update, or move a work item;
  open or report on a project; write a status update; or need to keep the tracker
  reflecting reality. Reads the project adapter for the concrete platform, then the
  matching references/ file for that platform's commands.
---

# track — issue & project-update operating standard

The neutral standard lives here. **Platform commands live in `references/`.**
First read the project adapter (`project-adapter.md` at the project root) for:

- `tracker` — which platform (`linear` | `jira` | `github-issues` | `gitlab-issues` | `none`).
- `issue_id_prefix` — the id stamped into branches/commits (pairs with the **vcs** skill).
- `human_reviewer` — who you @mention when work needs sign-off (pairs with the **review** skill).

Then read the matching reference for concrete commands:
`references/linear.md`, `references/jira.md`, `references/github-issues.md`, or
`references/gitlab-issues.md`.

**If `tracker: none`:** there is no board. Skip every tracker step below. Track
execution via the **vcs** skill (PR-based review) plus a lightweight in-repo issue
list (a checklist in `TODO.md` or the charter). "In Review" becomes "PR open,
awaiting approval."

## The object model — keep execution and reporting separate

Pick the right container for the unit of work. Mixing them is the most common failure.

| Object | What it is | One-line test |
|---|---|---|
| **Issue** | One executable job with a **single owner**. | "One person can finish this and it's done." |
| **Project** | Multi-owner coordination toward an outcome; holds many issues. | "This needs several people/issues over time." |
| **Status update** | A point-in-time **report** on a project's health. | "I'm telling stakeholders how it's going." |
| **Document** | Durable, reusable knowledge (specs, standards, decisions). | "This is still true next month, across issues." |

**Keep execution and reporting separate.** An issue records *work to do*; a status
update records *how the work is going*. Never turn an issue's comments into a
progress diary for the whole project, and never track executable tasks inside a
status update. Durable knowledge belongs in a Document (or the **memory** skill),
not buried in an issue thread.

## Issue quality

An issue is a contract for one person. Make it executable without a conversation.

- **Title = Action + object/context.** Start with an imperative verb naming the
  observable change. "Add `data-icp` attribute to `<body>` on marketing pages" —
  not "Tracking" or "ICP stuff".
- **One job per issue.** If the title needs "and", split it. One issue = one owner
  = one reviewable outcome.
- **Acceptance criteria must be OBSERVABLE.** Each criterion is something a reviewer
  can check by looking, running, or querying — not a feeling.
  - Good: "`data-icp` attribute present on `<body>` of `/pricing`."
  - Good: "`GET /health` returns 200 with `{status:"ok"}`."
  - Bad: "tracking added", "works correctly", "improved performance".
- **Answer the three handoff questions** in every issue:
  1. **Who gets it next** — the owner (and, on completion, the reviewer).
  2. **What they must do** — the job, unambiguously.
  3. **What they need to act** — links, credentials location, dependencies, sample data.

### Neutral issue template

```markdown
## Task overview
<one sentence: the action + object, why it exists>

## Context & links
- <repo paths, designs, prior issues, docs — link, don't restate>

## Dependencies
- Starts-after: <issue/id or "none">
- Blocks: <issue/id or "none">
- Hands-off-to: <who/what picks up when this is done>

## Acceptance criteria
- [ ] <observable criterion 1>
- [ ] <observable criterion 2>

## Blockers
- <open questions / missing inputs, or "none">
```

## Project-update quality

**An update is a management signal, not a diary.** Its job is to let someone decide
whether to intervene. Lead with status, be specific, quantify, and name what you
need. **Do not soften risk language** — if something is off-track, say "off-track",
not "progressing with some challenges". Vague optimism is how projects fail quietly.

### Neutral status-update template

```markdown
**Overall status:** On-track | At-risk | Off-track
**Key dates:** <milestone → date, or "n/a for agents">

## This period
<what materially changed since the last update — 2–4 bullets>

## Completed
- <shipped, verifiable outcomes>

## Next focus
- <the 1–3 things that matter next>

## Risks
- <risk> · impact: <what breaks> · mitigation: <action> · owner: <who>

## Dependencies
- <what this is waiting on / what waits on it>

## Support needed
- <specific asks of humans/stakeholders, or "none">
```

Post an update at meaningful milestones and at minimum at the end of a work session.
Timelines are human concerns — report against them, but never pace your own work to
them.

## Issue-state ownership (critical)

**You own state transitions. Keep the tracker reflecting reality at all times.** An
issue's state must always match what has actually happened to the work. Leaving a
finished job sitting in "In Progress" is a defect.

- **Move to In Progress** when you (or a subagent) start the job.
- **Finished AND verified** (acceptance criteria met, gate/verify passed) → move to
  **Done** yourself. Do not wait for a human to close what is objectively complete.
- **Implemented but pending human sign-off** (visual QA, deploy check, judgment call)
  → move to **In Review** and **@mention `human_reviewer`** asking for review. This is
  the **review** skill's `tracker-in-review` channel. The human moves In Review → Done.
- **Blocked** → reflect it (state or label) and record the blocker in the issue.
- **Never leave finished work in an un-moved state.** Every issue you touch this session
  lands in its correct final state before you wrap.

When you commit work for an issue, stamp `issue_id_prefix` into the branch/commit per
the **vcs** skill so the tracker and history stay linked.

## Using AI honestly

**Use AI to reduce ambiguity, not to generate plausible filler.** Draft a title,
tighten an acceptance criterion, summarise a thread — yes. Inventing status, padding
an update with confident-sounding prose, or manufacturing acceptance criteria you
can't observe — no. If you don't know something, write "unknown" and name who does.
Every criterion you write, you (or the reviewer) must be able to check.
