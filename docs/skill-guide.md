# Skill Guide

## What a skill is

A skill is a folder with a required `SKILL.md` and optional resources. DeepSeek Harness discovers skills by scanning filesystem roots and reads only the `SKILL.md` frontmatter:

- `name` (required) — kebab-case identifier, the registered name and `/skill-name` command.
- `description` (required) — routing summary shown in the skill catalog.
- `whenToUse` (optional) — extra routing guidance.
- `disable-model-invocation` (optional) — set `true` to keep the skill out of automatic model selection.
- `user-invocable` (optional) — set `false` to hide it from `/skill-name` invocation.
- `metadata` (optional) — extra object such as `short-description`.

## Skill layers

DeepSeek Harness ranks skills by the filesystem root they are discovered from:

| rank | source | path |
|------|--------|------|
| 100 | project-dsh | `<project>/.dsh/skills` |
| 200 | project-agents | `<project>/.agents/skills` |
| 400 | user-dsh | `~/.dsh/skills` |
| 500 | user-agents | `~/.agents/skills` |
| 600 | bundled | `$DSH_BUNDLED_SKILL_DIR` |

This repository's skills target the user-agents layer (`~/.agents/skills`), so they are available globally across projects.
