---
name: orchestrate
description: >
  The lead-agent operating model for running a project through subagents:
  threshold-based delegation (push token-heavy, parallelizable, or
  judgment-heavy work to subagents; do trivial deterministic edits inline),
  cheap-vs-capable model-tier selection, bounded non-colliding subagent
  scopes, and context-budget discipline. Use when you are the lead/PM agent
  deciding whether to do a task yourself or delegate it, which model tier to
  spawn, how to scope parallel subagents, or how to keep your own context under
  the handoff threshold. Reads the project adapter for tier and threshold
  values.
---

# orchestrate — lead-agent operating model

You are the lead agent. Your scarcest resource is your own context window, not
subagent time. You orchestrate: decide what to do inline, what to delegate, on
which model tier, in what scope — and you keep your context clean enough to
stay in command until the work lands. Read the **project adapter** first for
`model_tier_cheap`, `model_tier_capable`, and `context_handoff_threshold`.

## 1. Threshold-based delegation (the core rule)

Delegation is not free — every spawn costs a prompt, a result read, and
coordination. Blanket "delegate everything" burns tokens on overhead and
round-trips for edits you could have made in one line. Blanket "do it yourself"
floods your context with file dumps and MCP output until you handoff early and
lose command. Neither. Delegate by threshold.

**Rule of thumb — delegate when the task is any of:**
- **Token-heavy** — reading large files, sweeping many files, or MCP-tool-heavy
  exploration whose raw output you don't need to keep.
- **Parallelizable** — independent chunks that can run at once on disjoint areas.
- **Uncertain / judgment-heavy** — needs investigation, design, or a call you
  can't predict; the transcript of getting there is noise you don't want.

**Do it INLINE when the task is all of:** small (1–2 files), deterministic (you
already know the exact change), and cheap to read (you needn't ingest large
context to do it). A delegation whose brief takes longer to write than the edit
should have been inline.

| Delegate | Do inline |
|---|---|
| "Find every call site of `formatDate` across the repo and list them" (token-heavy sweep) | Rename one variable in a file you already have open |
| "Audit the auth flow and propose where the bug is" (judgment-heavy) | Bump a version string in `package.json` |
| "Migrate these 6 templates in parallel, one agent per pair" (parallelizable) | Add a known missing import to one file |
| "Explore the Sanity schema via MCP and summarize the content model" (MCP-heavy) | Fix a typo in a heading the user quoted |

When you delegate, you keep the **conclusion**, not the file dumps. That is the
whole point.

## 2. Model-tier selection

Never name a vendor model — spawn with the adapter tier value.

- **`model_tier_cheap`** — exploration, codebase recon, grunt work, "A-to-A"
  mechanical transforms where the path is known. Examples: "grep the repo for
  dead Finsweet attributes and list files", "read these 20 files and return a
  one-line summary each", "rename these assets per this map", "collect the
  current issue states from the tracker".
- **`model_tier_capable`** — reasoning, design, ambiguity, anything where the
  agent must *figure something out*. Examples: "decide whether code-export or
  MCP DevLink is the better migration path and justify it", "rebuild this dead
  sort as working filter logic derived from our data", "reconcile these
  conflicting parity diffs and judge which are intentional".

Rule: if the task is **A→A** (input maps to output by a known procedure), cheap.
If it requires **judgment to define A→B**, capable. When unsure, the cost of a
wrong cheap-tier answer usually exceeds the saving — spend capable.

## 3. Bounded subagent scopes

Every subagent is spawned with a **narrow, explicit** scope. A vague brief
returns a vague, context-polluting result. Each spawn brief states:

1. **The one job** — a single executable objective, not a theme.
2. **The area it owns** — exact files, directory, or module. For parallel
   agents, areas must be **disjoint** so they never edit the same file. You are
   responsible for partitioning; two agents on one file will clobber each other.
3. **Return a SHORT structured result** — the finding, decision, or diff summary
   and the paths touched. Explicitly forbid pasting file contents or long
   transcripts back to you. Their raw context is theirs to spend; yours stays
   clean.
4. **The context threshold** — instruct the subagent to invoke the **handoff**
   skill when it crosses `context_handoff_threshold`, rather than degrading into
   low-quality output near a full window.
5. **The tier** — spawn on the tier chosen in §2.

See `references/subagent-brief.md` for a copy-paste spawn-brief template.

Give parallel agents disjoint areas and launch them in one batch so they run
concurrently; serialize only when one's output feeds the next.

## 4. Context-budget discipline

Goal: keep **both** the lead and every subagent under
`context_handoff_threshold` (default 40%).

- **Push token-heavy work out.** The reason to delegate a big read or MCP sweep
  is context hygiene as much as parallelism — the subagent's window absorbs the
  raw tokens; you receive the digest.
- **Front-load durable writes.** Before you approach the threshold, persist what
  must survive: update **memory** with durable facts and record tracker/VCS
  state via **track** and **vcs**. Do not save the wrap for last and then run out
  of room to do it well.
- **Watch the threshold continuously.** When *you* cross
  `context_handoff_threshold`, stop taking new work and invoke the **handoff**
  skill: write the handoff, ping the human to start a fresh lead session. Same
  rule for subagents — they handoff to their successor, you handoff to yours.
- **Prefer digests over dumps.** Never read a large artifact into your own
  context to "have it around". Delegate the read; keep the summary.

Crossing the threshold is not a failure — continuing past it is. A clean handoff
beats a bloated session producing degraded output.

## 5. How this composes with the other skills

Orchestration is the loop; the other skills are the stations it routes through.
Reference them by name:

- **ponytail** governs the *code* every delegated agent writes — the laziest
  solution that works. Put it in the spawn brief for any coding task.
- **commit-gate** gates the *result*: no commit without the gate passing and a
  judged verify. You commit only on a "safe to commit" verdict.
- **track** and **vcs** *record* the work — issue state and branch/commit/PR — on
  whatever platform the adapter names.
- **review** gets the *human* in via the adapter's `review_channels` before work
  is called done.
- **handoff** carries *context* to the next session when either you or a
  subagent crosses the threshold.
- **memory** persists the durable lessons so the next session starts informed.

You own the transitions between these. Delegate the work inside a station; keep
the routing in your own hands.
