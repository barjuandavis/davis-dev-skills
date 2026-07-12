# setup — detection reference

Detail for step 1 (DETECT). Run `scripts/detect.sh [dir]` first — it emits `key=value`
lines and does everything below mechanically. Read this only to interpret ambiguous output
or when the script can't run (no POSIX sh). The script is **read-only**; trust but verify.

## New vs existing project
- **New** = no `.git` (or empty repo) AND no `AGENTS.md`/`CLAUDE.md` AND no `memory/`.
  Create everything fresh, no diff/confirmation gauntlet needed (still show the plan).
- **Existing** = any of `git_repo=yes`, `has_agents_md=yes`, `has_claude_md=yes`,
  `has_memory=yes`, `has_adapter=yes`. Switch to MERGE mode — see `references/merge.md`.

## VCS
Map from `git remote get-url origin`:

| remote host | `vcs` | `vcs_cli` | note |
|---|---|---|---|
| github.com | github | gh | needs `gh_available=yes` for PR flow; else fall back to web PRs |
| gitlab.* | gitlab | glab | needs `glab_available=yes`; else web MRs |
| bitbucket.* | bitbucket | git | no first-class CLI; PRs via web |
| none / local only | plain-git | git | `review_channels` should include `interactive-checkpoint` |

`default_branch` = current `git symbolic-ref` (fallback `main`). If the CLI the host
implies isn't installed, keep the `vcs` value but tell the human the PR step needs the CLI
or a browser.

## Stack → `gate_command`
Infer the mechanical gate from the manifest. The script guesses; confirm with the human
because projects wire scripts idiosyncratically.

| manifest | stack | typical gate |
|---|---|---|
| `package.json` | node | chain of the present scripts: `npm test`, `npm run lint`, `npm run typecheck` |
| `pyproject.toml`/`setup.cfg`/`tox.ini` | python | `ruff check . && pytest -q` (or just `pytest -q`) |
| `go.mod` | go | `go vet ./... && go test ./...` |
| `Cargo.toml` | rust | `cargo clippy -- -D warnings && cargo test` |
| `Gemfile` | ruby | `bundle exec rspec` |
| `pom.xml` | java | `mvn -q verify` |
| `build.gradle` | java | `./gradlew check` |
| none detected | — | ask the human; leave `gate_command` empty → hook becomes a no-op |

Keep the gate **fast and deterministic** (unit tests + lint + typecheck). Never put deploys,
e2e suites, or anything network-flaky in the pre-commit gate — those belong in CI.

## Tracker — you must ASK
No reliable local signal. Prompt the human (linear | jira | github-issues | gitlab-issues
| none). Heuristic nudges only: an existing `.linear`/Linear refs, `github-issues` is the
zero-setup default when `vcs=github`. On `none`, drop `issue_id_prefix`, strip
`tracker-in-review` from `review_channels`, and set `commit_convention` without an id.

## Existing MCP
If `has_mcp=yes`, the script lists server **names** from `.mcp.json`. Never open `.env` or
any secrets file. Present the existing names; in step 5 only add missing entries.
