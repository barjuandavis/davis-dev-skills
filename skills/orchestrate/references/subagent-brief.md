# Subagent spawn-brief template

Copy, fill, and pass as the subagent prompt. Every field is load-bearing — an
unfilled field is how a subagent goes off the rails or collides with a sibling.

```
JOB (one executable objective):
  <e.g. "Locate every call site of formatDate and return the list. Do not edit.">

TIER: <model_tier_cheap | model_tier_capable>   # per orchestrate §2

AREA YOU OWN (files/dir/module — do not touch anything outside it):
  <e.g. "src/lib/date/** and its importers only">
  # For parallel agents this MUST be disjoint from every sibling's area.

RETURN (short + structured — do NOT paste file contents or long transcripts):
  - <the finding / decision / diff summary>
  - <paths touched>
  - <blockers or open questions, if any>

CODE DISCIPLINE: apply the ponytail skill (laziest solution that works).
  # Omit for read-only recon jobs.

CONTEXT: if you cross context_handoff_threshold, invoke the handoff skill
  and stop — do not degrade into a full-window low-quality result.
```

## Notes

- **Read-only vs write jobs.** Recon/exploration jobs say "do not edit" and skip
  the ponytail line. Coding jobs name the exact area and require ponytail.
- **Parallel launches.** Partition areas yourself, then spawn all agents in one
  batch so they run concurrently. Serialize only when one agent's RETURN feeds
  the next agent's JOB.
- **Result size is a scope signal.** If a subagent's honest RETURN can't fit in a
  short structured block, the JOB was too broad — split it next time.
