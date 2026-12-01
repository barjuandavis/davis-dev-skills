# davis-dev-skills — repo operating charter

This repository is the source of the twelve agent-agnostic skills in `skills/`.
Before editing any skill, template, or reference, read `DESIGN.md` — it is the
non-negotiable contract for frontmatter, token budgets, neutral vocabulary, and
one-level-deep references.

## Precedence
Human instruction in this session > `DESIGN.md` > this charter.

## Editing rules
1. Every `skills/<name>/SKILL.md` must stay ≤ ~500 lines, match its folder name in
   `name:`, include `description:` (≤ 1024 chars), and omit `allowed-tools`.
2. Keep skill prose vendor-neutral: no hardcoded agent directories (`.claude/`, `.cursor/`)
   and no concrete model IDs outside `project-adapter.md` examples.
3. No cross-skill relative paths (`../other-skill/…`). Reference sibling skills by bold
   name in prose (`**orient**`, `**release**`).
4. Push deep platform specifics into one-level-deep `references/*.md` files.
5. Keep shell scripts (`skills/setup/scripts/`, `skills/setup/assets/hooks/`) POSIX `sh`,
   non-interactive, and LF line-ended (`.gitattributes` enforces LF).
6. Never add AI co-author trailers to commits. Ask before pushing or tagging releases.
