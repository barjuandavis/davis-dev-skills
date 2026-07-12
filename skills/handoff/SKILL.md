---
name: handoff
description: >
  Context-handoff ritual: write an in-repo, committed HANDOFF.md so work survives
  a session boundary. Trigger when context reaches the adapter's
  context_handoff_threshold (default 40% of the window) — for the lead agent or
  any subagent — and at natural session end. Front-loads durable writes (memory,
  tracker state) before the wrap, fills HANDOFF.md at the repo root, commits it,
  then pings the human to start a fresh session. Use whenever the user says
  "handoff", "wrap up", "I'm running low on context", or a subagent reports it is
  near its limit.
license: MIT
---

# Handoff

A session ends one of two ways: it runs out of runway, or the work is done for
now. Both need the same artifact — an in-repo `HANDOFF.md` a fresh session can
read cold. This skill is that ritual.

## When to trigger

- **Context threshold.** Read `context_handoff_threshold` from `project-adapter.md`
  (default `0.40`). When the agent's context usage reaches it, trigger — for the
  **lead** agent or **any subagent**, whoever hits it first.
- **Natural session end.** The requested work is done, or the human says stop.

**Why 40%, not 90%:** the handoff write itself costs context, and an agent
already near the ceiling produces degraded output — it starts summarizing
instead of reading, forgetting earlier decisions, missing edge cases. 40%
leaves headroom to do the handoff properly and still answer follow-up
questions in the same session if the human has any before the switch. Waiting
until 90% means writing the most important artifact of the session with the
least reliable version of the agent.

## What to do (lead agent, in order)

1. **Front-load durable writes first.** Before touching `HANDOFF.md`: persist
   any new durable fact via the **memory** skill, and make the tracker reflect
   reality via the **track** skill (issue states, comments). Do this now, not
   inside the handoff doc — writing them here means the compaction below has
   less to hold, and a fact captured in `memory/` or the tracker doesn't need
   to be repeated in `HANDOFF.md`.

2. **Fill `HANDOFF.md` at the repo root.** `setup` scaffolds this file with a
   fixed section structure; open it and overwrite every section for the
   current session (it is not append-only — git history is the trail, not the
   file):
   - **Session** — date/session id, repo commit at default branch head,
     working-tree state (clean, or dirty with what's uncommitted and why).
   - **What shipped this session** — per change: what it does, the linked
     issue id, its current tracker state, and gate status (did it pass
     `commit-gate`).
   - **The one blocker for next session** — the single most important thing
     to carry forward. One thing, not a list; if there are several, rank and
     name the top one.
   - **Decisions the human owes** — open questions blocking work, one per
     line. Empty section if none — don't invent one to fill it.
   - **Tracker state** — every issue touched this session and where it landed.
   - **Known-intentional deviations / debt** — anything deliberately left
     as-is (a documented shortcut, a `ponytail:` comment, a deferred fix) so
     the next session and any review layer don't re-flag it as new.
   - **Suggested skills for the next session** — name the skills (e.g.
     `orchestrate`, `commit-gate`) the next session should reach for first,
     given what's left.

   Reference other artifacts (issues, commits, diffs, ADRs) by id/path/URL —
   don't restate their content here.

3. **Redact.** Strip secrets, tokens, credentials, and PII before writing.
   Never quote a `.env` value or an API key even if you saw one in scope.

4. **Commit.** Hand `HANDOFF.md` to the **vcs** skill and go through
   **commit-gate** like any other change. This is the one artifact that must
   survive the session, so it does not get skipped even if the gate is
   otherwise quiet.

5. **Ping the human.** Tell them the session is handed off and to start a
   fresh one. The next session's first reads are the charter (`AGENTS.md`),
   `memory/MEMORY.md`, `project-adapter.md`, and this `HANDOFF.md` — in that
   order — so nothing above needs restating to the human directly.

## Subagent variant

A subagent nearing the threshold does **not** write the repo's `HANDOFF.md` —
that file belongs to the session, and only the lead agent owns the session
boundary. Instead it returns a compact handoff to the lead: what it was asked
to do, what it finished, current state, and the one blocker — as its normal
return message, not a file. The lead then decides: fold the result in as-is,
or spin a fresh subagent and hand it that compact summary as its brief (see
**orchestrate** for delegation mechanics). If the lead itself is also near
threshold when this happens, it still completes its own handoff per the steps
above before ending the session.
