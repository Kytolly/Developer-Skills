# Developer-Skills

A collection of general software-engineering skills: code review, prose and documentation standards, decision-record hygiene, simplification, pre-push checks, stacked-PR merging, browser GIF recording, and README generation.

Each skill is a self-contained `SKILL.md` under [`skills/`](skills/). The standards they encode apply to any codebase; they are packaged as agent skills so DeepSeek Harness (and compatible harnesses) can discover and run them.

## Skills

| Skill | Purpose |
|-------|---------|
| [`code-review`](skills/code-review) | Read-only, defect-first review of a code change |
| [`code-prose`](skills/code-prose) | Writing, commenting, and documentation standards |
| [`doc-site`](skills/doc-site) | Documentation site as a projection of one source of truth |
| [`decision-records`](skills/decision-records) | Decision-record lifecycle (audit/archive/delete by value) |
| [`simplification`](skills/simplification) | Find and prove simplification candidates |
| [`pre-push-checks`](skills/pre-push-checks) | Minimal relevant checks before pushing |
| [`merge-stacked-prs`](skills/merge-stacked-prs) | Land dependent PRs via GitHub's native stack |
| [`record-browser-gif`](skills/record-browser-gif) | Record a truthful browser/UI demo GIF |
| [`readme`](skills/readme) | Generate a code-accurate README (dual-engine) |

## Install

Copy a skill into a DeepSeek Harness skills root (`~/.agents/skills` for cross-agent, or `~/.dsh/skills` for DSH-only), or use the `skill-install-skill` skill's `--local` mode.

## License

[MIT](LICENSE)
