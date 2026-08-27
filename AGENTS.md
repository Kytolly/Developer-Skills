# AGENTS.md

This repository is a collection of general developer skills, extracted from the DeepSeek Harness internal development standards and adapted to be project-agnostic. Each skill lives in `skills/<name>/SKILL.md` and is self-contained.

## Layout

- `skills/` — one directory per skill; each has a `SKILL.md` (required) plus optional `scripts/`, `references/`, `assets/`.
- `docs/` — repository-level documentation.
- `assets/` — repository-level assets.

## Conventions

- Skill names are kebab-case and match their directory name.
- Each `SKILL.md` frontmatter has `name` and `description`, plus optional `whenToUse`, `metadata`, `disable-model-invocation`, and `user-invocable`.
- Skills are model-invocable by default; set `disable-model-invocation: true` to make a skill explicit-only.

## Installing

Copy a skill directory into a DeepSeek Harness skills root: `~/.agents/skills` (cross-agent) or `~/.dsh/skills` (DSH-only). With the `skill-install-skill` skill:

```sh
install-skill-from-github.py --local <path/to/skill> [--name <rename>]
```
