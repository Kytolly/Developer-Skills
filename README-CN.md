# Developer-Skills

通用软件工程技能合集：代码评审、行文与文档规范、决策记录维护、简化、push 前检查、堆叠 PR 合并、浏览器 GIF 录制、README 生成。

每个技能都是 `skills/` 下的自包含 `SKILL.md`，以 agent 技能形式打包，供 DeepSeek Harness（及兼容 harness）发现与运行。

## 技能

| 技能 | 用途 |
|------|------|
| [`skill-developer-code`](skills/skill-developer-code) | 路由：把编码任务导向对应技能 |
| [`skill-developer-code-review`](skills/skill-developer-code-review) | 只读、缺陷优先的代码评审 |
| [`skill-developer-code-prose`](skills/skill-developer-code-prose) | 注释、文档与行文规范 |
| [`skill-developer-doc-site`](skills/skill-developer-doc-site) | 以单一事实源投影文档站点 |
| [`skill-developer-decision-records`](skills/skill-developer-decision-records) | 决策记录生命周期 |
| [`skill-developer-simplification`](skills/skill-developer-simplification) | 寻找并证明简化候选 |
| [`skill-developer-pre-push-checks`](skills/skill-developer-pre-push-checks) | push 前跑最小相关检查 |
| [`skill-developer-merge-stacked-prs`](skills/skill-developer-merge-stacked-prs) | 用 GitHub 原生 stack 落地依赖 PR |
| [`skill-developer-record-browser-gif`](skills/skill-developer-record-browser-gif) | 录制真实的浏览器/UI 演示 GIF |
| [`skill-readme`](skills/skill-readme) | 双引擎生成与代码一致的 README |

## 安装

将技能目录复制到 DeepSeek Harness 技能根（跨 Agent 用 `~/.agents/skills`，DSH 专用用 `~/.dsh/skills`），或用 `skill-install-skill` 的 `--local` 模式。

## 许可证

[MIT](LICENSE)
