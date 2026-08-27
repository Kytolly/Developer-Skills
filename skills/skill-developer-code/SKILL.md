---
name: skill-developer-code
description: Entry point to the developer code standards. Routes coding, reviewing, documenting, simplifying, and pushing tasks to the matching developer skill. Use whenever writing or changing code, comments, or docs, or preparing a push or pull request.
whenToUse: Use for any coding task - writing, reviewing, documenting, simplifying, or pushing code - to route to the right standard and skill.
---

# Developer Code Standards Router

This is the entry point to the developer skills. It does not restate the standards; it routes each task to the skill that owns it.

## Route by task

| Task | Skill |
|------|-------|
| Review a diff, PR, or commit | skill-developer-code-review |
| Write or trim comments, docs, or prose | skill-developer-code-prose |
| Maintain a documentation site or translations | skill-developer-doc-site |
| Maintain decision records (audit/archive/delete) | skill-developer-decision-records |
| Find simplifications or dead code | skill-developer-simplification |
| Run minimal checks before pushing | skill-developer-pre-push-checks |
| Merge a stack of PRs | skill-developer-merge-stacked-prs |
| Record a UI demo GIF | skill-developer-record-browser-gif |
| Generate a README | skill-readme |

## How to route

1. Identify the task.
2. Invoke the matching skill (for example `/skill-developer-code-review` or `/skill-developer-code-prose`).
3. Follow that skill's instructions for the detailed workflow.

Load this router first when a coding task starts, then delegate to the specific skill. Do not duplicate the specific skill's content here.
