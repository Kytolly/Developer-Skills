# Developer-Skills

A collection of general software-engineering skills: code review, prose and documentation standards, decision-record hygiene, simplification, pre-push checks, stacked-PR merging, browser GIF recording, and README generation.

Each skill is a self-contained `SKILL.md` under [`skills/`](skills/). They are packaged as agent skills for DeepSeek Harness (and compatible harnesses).

## Skills

| Skill | Purpose |
|-------|---------|
| [`skill-developer-code`](skills/skill-developer-code) | Router: route a coding task to the matching skill |
| [`skill-developer-code-review`](skills/skill-developer-code-review) | Read-only, defect-first review of a code change |
| [`skill-developer-code-prose`](skills/skill-developer-code-prose) | Writing, commenting, and documentation standards |
| [`skill-developer-doc-site`](skills/skill-developer-doc-site) | Documentation site as a projection of one source of truth |
| [`skill-developer-decision-records`](skills/skill-developer-decision-records) | Decision-record lifecycle (audit/archive/delete by value) |
| [`skill-developer-simplification`](skills/skill-developer-simplification) | Find and prove simplification candidates |
| [`skill-developer-pre-push-checks`](skills/skill-developer-pre-push-checks) | Minimal relevant checks before pushing |
| [`skill-developer-merge-stacked-prs`](skills/skill-developer-merge-stacked-prs) | Land dependent PRs via GitHub's native stack |
| [`skill-developer-record-browser-gif`](skills/skill-developer-record-browser-gif) | Record a truthful browser/UI demo GIF |
| [`skill-readme`](skills/skill-readme) | Generate a code-accurate README (dual-engine) |

## Install

Copy a skill directory into a DeepSeek Harness skills root (`~/.agents/skills` for cross-agent, or `~/.dsh/skills` for DSH-only), or use the `skill-install-skill` skill's `--local` mode.

## License

[MIT](LICENSE)
