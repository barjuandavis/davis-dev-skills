# GitLab — `glab`

Concrete commands for `vcs: gitlab`, `vcs_cli: glab`. Read `../SKILL.md` for the
neutral standard; this file is the command layer only. Assumes `glab auth status`
is already authenticated. GitLab calls them **merge requests (MRs)**.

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

## Push + open MR

```sh
git push -u origin abc-123-short-slug

glab mr create \
  --target-branch default_branch \
  --title "ABC-123: rebuild dead sort as Sanity-derived filter" \
  --description "$(cat <<'EOF'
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

- Shortcut: `glab mr create --fill` derives title/description from commits.
- **Link the issue**: `Closes #<n>` (or `Fixes` / `Resolves`) in the description
  auto-closes the GitLab issue on merge. For an external tracker, use its keyword
  / integration instead of `#`.
- **Draft while in progress**: add `--draft` (title gets a `Draft:` prefix);
  clear it with `glab mr update <id> --ready`.
- **Reviewer**: `glab mr create --reviewer <human_reviewer-username>` (or
  `glab mr update <id> --reviewer <username>` after).

## Review, pipelines, merge

```sh
glab mr view                     # summary of the current branch's MR
glab mr view --web               # open in browser
glab ci status                   # pipeline status; wait for green before merge
glab mr diff                     # read the diff in the terminal
```

- The **human** approves: `glab mr approve <id>` (or the web UI). An agent never
  approves its own MR. Leave feedback with `glab mr note <id> -m "…"`.
- Address comments with new commits on the same branch and push — the MR updates.
- **Merge** once approved + pipeline green, per repo convention:

```sh
glab mr merge <id> --squash --remove-source-branch    # or per project convention
```

Then move the issue via the **track** skill. Never `git push --force` to a branch
that already has review — append commits.
