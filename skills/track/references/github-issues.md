# GitHub Issues (via `gh issue` / `gh project`)

Concrete commands. Neutral standard is in `SKILL.md`. GitHub Issues has **no native
"In Review" state** — model board state with a **Project** and/or labels (see below).
`gh` auth is ambient (`gh auth status`); never pass a token on the command line.

## Create an issue
```
gh issue create \
  --title "Add data-icp attribute to <body> on marketing pages" \
  --body-file body.md \        # body = neutral issue template from SKILL.md
  --assignee <login> --label tracking
```
`--body-file -` reads stdin. Returns the issue URL/number.

## Labels & assignment
```
gh issue edit <n> --add-label "in-review" --remove-label "in-progress"
gh issue edit <n> --add-assignee <login>
```
Create missing labels once: `gh label create in-review --color FBCA04`.

## Comment + @mention the reviewer
```
gh issue comment <n> --body "@<login> ready for review — criteria met, commit <sha>."
```
`@login` in the body notifies. Use `human_reviewer`'s GitHub login.

## Close / reopen (Done)
```
gh issue close <n> --reason completed
gh issue reopen <n>
```

## Board state — the "In Review" convention
GitHub has no built-in In-Review status, so pick ONE convention and stay consistent:
- **Label convention:** a `status:*` label set — `status:in-progress`,
  `status:in-review`, done = issue **closed**. Simplest; works without Projects.
- **Projects (v2):** a real board with a Status field.
  ```
  gh project item-add <project-number> --owner <org> --url <issue-url>
  gh project item-edit --id <item-id> --field-id <status-field-id> \
      --project-id <project-id> --single-select-option-id <in-review-option-id>
  ```
  Get field/option ids: `gh project field-list <number> --owner <org>`.
- **PR linkage (recommended for review):** open a PR whose body says `Closes #<n>`.
  "In Review" = PR open; merge auto-closes the issue = Done. This dovetails with the
  **review** skill's `pr-review` channel and the **vcs** skill.

## Dependencies
No native blocks/depends. State them in the body's Dependencies section and
cross-link with `#<number>` (GitHub renders task lists and references).

## Wrap-up checklist
Every touched issue in its true state: closed (Done) or labelled/board-moved to
in-review with a reviewer @mention (or an open linked PR).
