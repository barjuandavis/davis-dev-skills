---
name: review
description: >
  The human review layer. Gets a person to sign off on finished work through one of
  three channels (tracker In Review + @mention, a PR they approve, or an in-session
  checkpoint), selected per project by the adapter. Use whenever work is implemented
  and self-verified but a human must approve it, or BEFORE any irreversible / outward-
  facing step (commit to the default branch, push, deploy, destructive or ambiguous
  change). Defines what to surface to the human and what blocks on their sign-off.
license: MIT
---

# review — the human review layer

The agent's job ends at **implemented + self-verified**, not at "done". A human owns the
final sign-off. This skill routes finished-but-unapproved work to that human and blocks on
their answer. **The agent never self-signs-off work that a human must approve.**

This is the check *on top of* the machine check. **commit-gate** is the agent's own gate
(`gate_command` + staged-diff review + a judged `verify`) — it proves the change is
mechanically safe. `review` is the human's judgement on top: intent, taste, risk, "is this
the right change at all". A green gate is a precondition for review, never a substitute.

## First: read the adapter

Read `project-adapter.md` at the project root. It selects your channels and reviewer:

- `review_channels` — the enabled channels, in priority order. Use the first one that fits.
- `human_reviewer` — who to @mention / request review from / ask.
- `tracker`, `vcs`, `vcs_cli`, `default_branch` — decide which channels are even possible.

If a channel's dependency is missing (`tracker: none`, or no PR-capable VCS), skip it and
fall to the next enabled channel. **interactive-checkpoint always works** — it is the
universal fallback and needs no external tool.

## The core principle

Finished-but-unverified work is **surfaced through a channel, never silently marked done.**
Moving an issue to a terminal "Done" state, merging your own PR, or committing an
outward-facing change without a human is self-signing-off — don't. Hand it to the human and
wait. The one thing you may close yourself is work with no external effect that the gate
fully covers (e.g. an internal refactor on a branch already under PR review).

## What to surface (all channels)

Give the human a decision, not a diff. A tight summary:

1. **What changed** — 1–3 sentences on the change and why. Link the issue / branch / PR.
2. **What you verified** — the gate result and how you exercised it (what `verify` drove,
   what you observed). Concrete, not "tests pass".
3. **What's uncertain** — anything you guessed, a deviation from spec, a risk, a follow-up.
   Say it plainly; this is what the human is actually there to judge.

No file dumps, no pasted logs, no restating the diff line by line. If it's longer than a
short paragraph plus bullets, it's too long.

## The three channels

### 1. tracker-in-review — *needs a tracker*

Use after work is implemented and self-verified and a tracked issue exists. Move the issue
to its **In Review** state and @mention `human_reviewer` with the surface summary above. The
**human** moves In Review → Done after sign-off; you never make that final transition.

Delegate the actual tracker mechanics — state names, how to comment/@mention, per-platform
quirks — to the **track** skill (which reads `tracker` from the adapter). Your job here is
the *policy*: what lands in In Review, and that a human owns the last step.

If `tracker: none`, this channel is unavailable → fall to pr-review, else
interactive-checkpoint.

### 2. pr-review — *needs a PR-capable VCS; works with no tracker*

Use when the deliverable is a diff a human should approve, especially with `tracker: none`.
Land the work on a branch, open a PR against `default_branch`, and request
`human_reviewer`'s review with the surface summary as the PR description. The human approves
(and typically merges) the diff. **Don't self-approve or merge your own PR** unless the human
has explicitly delegated the merge.

Delegate branch/commit/PR mechanics — naming, `vcs_cli` commands, staged-diff hygiene — to
the **vcs** skill. Pair with tracker-in-review when both are enabled: PR for the diff, the
issue link for tracking.

### 3. interactive-checkpoint — *always available*

Pause in-session and ask `human_reviewer` **before** an irreversible or outward-facing step,
then wait for an explicit answer. This needs no external tool and is the fallback when the
others are unavailable.

**Checkpoint before:**

- committing to / pushing the `default_branch`;
- pushing to a shared remote, publishing, or deploying;
- any destructive or hard-to-undo op (history rewrite, data/file deletion, migrations);
- a change that is ambiguous, high-stakes, or departs from what was asked / from spec.

**Proceed without a checkpoint for** reversible, in-scope, self-contained work: edits on a
feature branch, local commits behind a gate, anything a later PR or In Review will still
catch. Don't checkpoint on trivia — a checkpoint on every edit trains the human to rubber-
stamp. Reserve it for the genuine forks.

When you checkpoint, present the surface summary and the specific decision, then stop. Do not
proceed on silence or assumed consent — only an explicit human go-ahead (or the permission
system) authorizes the step.

## How it composes with the loop

- **commit-gate** runs first and is mechanical: no green gate, nothing to review.
- Pick the **highest-priority enabled channel** that fits the work; combine
  tracker-in-review + pr-review when both apply (diff approved via PR, state tracked on the
  issue). interactive-checkpoint overlays them for the irreversible moments.
- Reference sibling skills by name — **track** for tracker mechanics, **vcs** for PR/branch
  mechanics, **commit-gate** for the self-check. This skill owns the *policy*; they own the
  *how*.
- If review surfaces changes the human wants, loop back through the gate before re-surfacing.
