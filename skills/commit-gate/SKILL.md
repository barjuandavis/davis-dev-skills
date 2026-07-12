---
name: commit-gate
description: >
  Run before EVERY commit that touches source (code, config, assets, schema — not a
  docs-only or comment-only change). Enforces four gates in order: the mechanical git
  pre-commit hook (project gate_command — tests/lint/typecheck), a staged-diff review that
  every hunk is intended, a judged end-to-end verify of the actual change, and the final
  "safe to commit" verdict. Use whenever you or a subagent are about to stage and commit,
  and when wiring or debugging the commit hook. Pairs with the review skill (human layer)
  and the vcs skill (commit mechanics).
---

# commit-gate

No commit without a gate. Green tests are necessary, not sufficient. Before any commit that
touches source, run these four steps in order. Read `project-adapter.md` at the project root
first — you need `gate_command` and `human_reviewer` from it.

If the change touches **only** docs, comments, or other text with no runtime surface, the
mechanical gate + staged-diff review are enough; skip the end-to-end verify (nothing to drive).

## 1. Mechanical gate — run it yourself, don't wait for the hook

`setup` installs a git pre-commit hook at `core.hooksPath` that runs the adapter
`gate_command` (the project's tests/lint/typecheck). The hook fires on **every** commit —
any agent, any human, any tool — and a red gate **blocks the commit** with a non-zero exit.
The hook file is owned by the `setup` skill (`assets/hooks/pre-commit`); do not copy or
re-author it here — just rely on its behavior.

Do not discover failures at commit time. **Run `gate_command` yourself before you stage**,
fix what it finds, and only then proceed. Arriving at the commit with a gate you already know
is green is the whole point — the hook is a backstop, not your first signal.

`--no-verify` bypasses the hook. It is allowed **only** with explicit sign-off from
`human_reviewer`, recorded in the moment (they say so in-session, or in the issue/PR). An
agent never bypasses on its own judgment. If the gate is wrong, fix the gate, not the flag.

## 2. Staged-diff review — confirm every hunk is intended (hard step)

This step is non-negotiable. It exists because of a real incident: a subagent left unrelated
edits on the git stage, they got piggybacked into someone else's commit, and broken image
references shipped to production. The gate was green — the diff was not what anyone reviewed.

Before committing:

1. `git status --short` — see every staged and unstaged path.
2. `git diff --cached` — read every staged hunk.
3. For each hunk, confirm **this change** intended it. Anything you did not deliberately make
   — a stray file, a formatter reflow, a debug line, another task's edit — gets removed from
   the stage: `git restore --staged <path>` (or `git reset <path>`), and reverted in the tree
   if it should not exist at all.

Commit a stage you have read top to bottom and vouch for — nothing more. A green gate on the
wrong diff is exactly how the incident above happened. Never `git add -A` blind and commit.

## 3. Judged end-to-end verify — drive the real change

Tests and typecheck are structural: they prove the code is shaped right, not that the feature
*works*. They cannot catch a dead interaction, a wired-but-inert handler, a route that 404s, a
broken asset reference, or a behavioral regression the suite doesn't cover. So drive the change
end to end and **judge what you observe** (recipes in `references/verify-playbook.md`).

Pick the **smallest real exercise** of what you changed and run it against real behavior:

- **Route / page** → load it; confirm it renders and the changed element behaves. Check the
  network tab / server log for 404s and errors, not just a 200 on the document.
- **API / command** → call it with realistic input; inspect the actual output and side effects.
- **UI interaction** → perform the click/submit/sort you touched; watch it do the thing.
- **Data / query / schema** → run it against real data; confirm the shape and values returned.

Observe the real result and judge it against intent. "It compiled" and "the test is green" are
not observations of behavior. If you cannot drive it, say so explicitly rather than assuming.
Longer, stack-specific verify recipes live in `references/verify-playbook.md` — read it when the
change is nontrivial or the smallest exercise isn't obvious.

## 4. The verdict

Reach a **"safe to commit"** verdict only when all three hold:

- mechanical gate green (you ran `gate_command`),
- staged diff is exactly the intended change and nothing else,
- end-to-end exercise observed the change working (or the change has no runtime surface).

If any fails: **fix and re-gate from step 1** — don't commit around it. A "not safe" verdict is
a stop, not a warning.

On a safe verdict, hand off the two layers this skill deliberately does not own:

- **review** skill — the human layer. Route the finished work through the project's
  `review_channels` (tracker-in-review / pr-review / interactive-checkpoint) so `human_reviewer`
  signs off. The gate proves the change is sound; review gets a human's eyes on it.
- **vcs** skill — the commit mechanics. It owns branch choice, the `commit_convention` message
  format, and the actual `git commit` / push. commit-gate decides *whether* to commit; **vcs**
  performs it.

## Hook install & safe bypass (behavior, not the file)

- **Install**: `setup` runs `git config core.hooksPath <dir>` pointing at its vendored
  `pre-commit`, with `{{GATE_COMMAND}}` filled from the adapter. If a repo predates setup and
  has no hook, run the `setup` skill to install one — do not hand-place a copy here.
- **Empty gate**: if `gate_command` is empty the hook exits 0 (no mechanical gate). Steps 2–4
  still apply — the human layers don't lapse just because there's no test command yet.
- **Bypass**: `git commit --no-verify` skips the hook. Only with `human_reviewer` sign-off, and
  even then steps 2 and 3 are still on you — the bypass is of the *mechanical* gate alone.

If your context is near the adapter's `context_handoff_threshold` mid-gate, stop and invoke the
**handoff** skill before committing — a rushed gate is a skipped gate.
