# GitHub — `gh`

Concrete commands for `vcs: github`, `vcs_cli: gh`. Read `../SKILL.md` for the
neutral standard; this file is the command layer only. Assumes `gh auth status`
is already authenticated.

## Branch

```sh
git switch default_branch && git pull --ff-only     # sync base
git switch -c abc-123-short-slug                     # <issue_id_prefix>-<id>-<slug>
```

## Commit

Message per adapter `commit_convention`, imperative, one logical change, no
AI co-author trailer:

```sh
git commit -m "ABC-123: rebuild dead sort as Sanity-derived filter"
```

## Push + open PR

```sh
git push -u origin abc-123-short-slug

gh pr create \
  --base default_branch \
  --title "ABC-123: rebuild dead sort as Sanity-derived filter" \
  --body "$(cat <<'EOF'
## What changed
Rebuilt the inert sort control as a working filter driven by Sanity facets.

## How it was verified
Loaded /solutions, toggled each facet, confirmed the list re-queries and the URL
syncs. No console 404s.

## Uncertain
Facet order is alphabetical — confirm that matches the old visual intent.

Closes #123
EOF
)"
```

- **Link the issue**: put `Closes #<n>` (or `Fixes` / `Resolves`) in the body so
  merge auto-closes it. For a tracker like Linear/Jira, use its magic word or
  attach the branch per that tracker's GitHub integration instead of `#`.
- **Draft while in progress**: add `--draft`; mark ready with
  `gh pr ready <number>`.
- **Reviewer**: `gh pr create --reviewer <human_reviewer-github-handle>` (or add
  after: `gh pr edit <n> --add-reviewer <handle>`).

## Review, checks, merge

```sh
gh pr view                       # summary of the current branch's PR
gh pr view --web                 # open in browser
gh pr checks                     # CI status; wait for green before merge
gh pr diff                       # read the diff without leaving the terminal
```

- The **human** approves via `gh pr review --approve` (or the web UI). An agent
  never approves its own PR. To leave non-approving feedback:
  `gh pr review --comment -b "…"` / `--request-changes`.
- Address comments with new commits on the same branch and push — the PR updates.
- **Merge** once approved + checks green, per repo convention:

```sh
gh pr merge --squash --delete-branch     # or --merge / --rebase per project
```

Then move the issue via the **track** skill. Never `git push --force` to a branch
that already has review — append commits.
