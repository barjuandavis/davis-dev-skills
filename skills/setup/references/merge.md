# setup — merge & MCP reference

Detail for steps 4 (MERGE, never clobber) and 5 (WIRE MCP). The rule is absolute: on an
existing project, **preserve what's there, add only what's missing, and show the human a
plan before writing.**

## The plan you show before writing
For every artifact, classify and print one line, then wait for a single confirmation:

- `CREATE path` — doesn't exist → will stamp the template fresh.
- `MERGE path` — exists → will append/insert only the missing sections, shown as a diff.
- `SKIP path (already complete)` — exists and covers what setup would add → leave untouched.

Never print a `CLOBBER`. If a file exists and setup would materially change it, it's a
`MERGE` with an explicit diff, or a `SKIP`. Show real `diff`-style hunks for MERGE, not prose.

## Per-artifact merge rules
- **project-adapter.md** — the one file setup fully owns. If absent: CREATE. If present:
  treat existing values as authoritative defaults, only fill blank/placeholder keys, and
  diff any key you'd change. Never silently overwrite a human-set value.
- **AGENTS.md (charter)** — if absent: CREATE from template. If present: do NOT replace it.
  Append a short "## Agent operating charter (davis-dev-skills)" section only if no
  equivalent block exists, and fill `{{PROJECT_NOTES}}` from what you learned. Leave the
  human's existing prose alone.
- **CLAUDE.md** — only when the target agent is Claude Code. If absent: write a one-liner
  pointing at AGENTS.md (`See AGENTS.md for the operating charter.`). If it exists: ensure
  that pointer line is present; append it if missing, otherwise SKIP. Never rewrite it.
- **memory/MEMORY.md** — CREATE folder + index if absent. If present: SKIP (never touch a
  populated memory index; the memory skill owns edits).
- **HANDOFF.md** — CREATE from template if absent; if present, SKIP (it's session state).
- **git hook** — see below; merging means respecting an existing `core.hooksPath`.

## Installing the git hook (all projects)
1. Choose a hooks dir the repo can commit: `.githooks/` at repo root (preferred). If the
   repo already sets `core.hooksPath`, use that dir instead of fighting it.
2. Copy `assets/hooks/pre-commit` there, substituting `{{GATE_COMMAND}}` with the confirmed
   `gate_command`.
3. `chmod +x <dir>/pre-commit`, then `git config core.hooksPath <dir>`.
4. If a `pre-commit` already exists in that dir: don't overwrite. Show it, and either append
   the gate invocation or ask the human. On `gate_command` empty, still install — the hook
   self-skips (it's a no-op when `GATE` is blank), so the seam exists for later.

## Wiring MCP (step 5, opt-in only)
Only if the human opted in. Merge into `.mcp.json` at repo root:
- If absent: create `{ "mcpServers": { } }` and add the chosen servers by name/command.
- If present: add only servers not already keyed; never edit or reorder existing entries.
- **Names and launch commands only.** Never write credentials, tokens, or `.env` values —
  reference env vars by name (`${SOME_TOKEN}`) and tell the human to populate them.
- Record the final server-name list in the adapter's `mcp_servers: [...]` (informational).

## After writing
Record the outcome so the next session sees it: add a one-line memory entry if any
non-obvious decision was made (e.g. non-standard gate), and remind the human that the other
eight skills are already vendored alongside `setup` — setup only points the charter at them,
it does not re-install them.
