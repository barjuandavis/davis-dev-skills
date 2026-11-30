---
name: release
description: >
  Production release and migration runbook. Use whenever shipping to production, applying
  database schema or data migrations, merging stacked or multi-repo PRs (e.g. app + design
  system), publishing CDN/package artifacts, or verifying post-deploy health and index
  parity (search indexes, caches, CMS live domains). Enforces DDL/data safety checks,
  emulator rehearsal, backup, strict "migrate before merge" ordering, explicit per-action
  human approval, live probes, and release changelog updates.
license: MIT
---

# release — production release & migration runbook

Merges, migrations, and deploys carry the highest blast radius. Never improvise release
order or assume a green PR merge means production is healthy. Read `project-adapter.md`
first for `default_branch`, `branch_model`, `companion_repos`, `parity_surfaces`,
`vcs_account`, and `outward_actions_need_yes`.

## 1. Pre-release safety checks (before asking to ship)

1. **Full gate green & Layer 1 review passed:** confirm `gate_full_command` passed
   serially on the release head and **`review`** Layer 1 checks are clean.
2. **Scope lock:** list the exact PR(s), commit SHA(s), repo(s), and migration file(s)
   belonging to *this* release. Explicitly exclude unrelated open PRs (e.g. Dependabot,
   other projects/waves).
3. **External-config preflight:** verify live integration settings that tests do not model
   (webhook vs socket mode, env vars present on host, auth/org target — confirm the right
   Vercel/Cloudflare/cloud org before touching deploy CLI).
4. **Migration scan (if any schema or data migration is included):**
   - **DDL safety scan:** check every migration file for locks, destructive drops,
     `NOT NULL` without defaults, missing indexes, or irreversible deletes. Call out any
     deletion explicitly — never let a deletion ride silently.
   - **Data migration rehearsal:** for non-trivial data migrations, rehearse on a local
     emulator or staging copy loaded with realistic data, verify counts and invariants,
     and confirm an explicit **freeze window** + **fresh backup/archive** + **rollback
     target** before touching production.

## 2. Explicit per-action approval ("migrate and merge")

Present a compact release plan before executing:
- Exact sequence (migrations → merges → deploys → probes),
- Target account/org/database name,
- Any destructive operation or brief downtime risk,
- What is **out of scope** (skipped PRs/branches).

Wait for an explicit go-ahead naming the step(s) (e.g. `"migrate and merge"` or `"merge
accordingly"`). **Approval for commit or PR creation never authorizes migration, merge, or
deploy.** If a new anomaly appears after approval (failed check, missing migration,
unexpected diff), **stop** — prior approval is invalidated until the human re-approves.

## 3. Strict execution order

### A. Hosted DB / data migrations FIRST (when merge auto-deploys)
When merging to `default_branch` triggers an automatic production deploy, **always apply
and verify migrations BEFORE merging** so the new app code never boots against an old
schema:
1. Take/confirm backup (for data migrations or destructive DDL).
2. Run dry-run / inspect pending migration list.
3. Apply migrations to the target database.
4. Verify all expected migrations are recorded as applied and schema/row counts match.

### B. Merge PRs in dependency order
1. **Verify CI green on every target PR** immediately before merging — never merge on
   pending or failed checks.
2. **Stacked PRs:** merge **bottom-up**; retarget child PRs to `default_branch` before
   deleting parent branches so GitHub/GitLab does not silently auto-close dependent PRs.
3. **Companion / multi-repo PRs** (e.g. design system + app): merge in declared
   dependency order (`companion_repos`), verifying version/mirror alignment.
4. **Post-merge git hygiene** (for `branch_model: rolling-staging`): fast-forward
   `staging` to `default_branch`, push `staging`, delete merged release branches, and
   confirm clean local trees across all touched repos.

### C. Package / CDN / CMS artifact publishing
- Rebuild production artifacts (`dist/`, bundles) from the exact release commit and
  verify checksums/version tags match git `HEAD`.
- **CDN cache trap:** wait for propagation (or use a cache-busting query string `?v=` /
  purge) before probing a CDN or unpublish URL — probing too early can permanently cache
  a stale or fallback build.

## 4. Post-deploy verification & parity checks (mandatory)

A green deploy log is not proof production works. Verify on the live target:

1. **Live smoke probes:** check public route health, auth rejection on protected routes,
   one authenticated read/action, and runtime error logs (zero new 500s).
2. **Parity across every `parity_surfaces` entry:**
   - Primary DB vs **every secondary index** (e.g. Algolia / Typesense / search index row
     counts — never assume DB parity implies search-index parity).
   - Companion repos / design-system mirrors / MCP docs & guides.
   - CMS live domain vs staging domain (confirm no unintended co-traveller edits went
     live, and cache-busted 404s for unpublished URLs).
3. **If any probe or parity check fails:** report immediately with concrete numbers and
   propose rollback vs forward-fix — never declare the release done.

## 5. Close the loop

1. Post the release changelog in the tracker Project Update via **`track`** (linking all
   PRs, commits, and issues with clickable URLs).
2. Keep issues with human-only checks in **In Review** (never self-close them); log final
   time via **`track`** if `time_tracking: true`.
3. Report to the human using **`review`**'s wrap format: **Why / What / Where / Next**,
   explicit **`What I did not prove`** (e.g. dark/light theme visual checks left for human),
   and **`Needs your action`** separated from `Done`.
4. Recommend a fresh session (`orient`) via **`handoff`** after a production wave lands.
