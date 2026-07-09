# authoring-skills · 写 skill 的生成器 skill

给**专业者**用的模板 skill：装进你的 AI 工具后，说一句「帮我生成 / 优化一个 XX skill」，
它就自动按[《Skill 触发与调优调研报告》](../skill触发与调优调研报告.md)的标准产出，
并给你一份**三关自查报告**（触发 / 可用 / 可靠），不自动改、等你确认。

> 目的：让你写 skill 时开箱即用、少踩坑、产出稳定 —— 最终受益的是用这些 skill 的小白用户。

## 装到哪（按你的工具选一个）

**Claude Code：**
```bash
cp -r templates/authoring-skills ~/.claude/skills/
```
开一个新会话，说「帮我写一个读取 XX 的 skill」即可自动触发。

**Codex：** Codex 也有 skill 机制、同样靠 description 语义触发。
```bash
mkdir -p ~/.agents/skills && cp -r templates/authoring-skills ~/.agents/skills/
```
在 `~/.codex/config.toml` 确认已启用 skills。

**Cursor：** Cursor 没有 skill 概念，用 Rules 代替。把 `SKILL.md` 正文放进
`.cursor/rules/skill-authoring.mdc`，设 `alwaysApply: false`、写好 `description`、
留空 `globs`（即 Apply Intelligently 型）。

## 怎么用

装好后，用你习惯的说法即可，例如：
- 「**生成**一个把网页存成 markdown 的 skill」
- 「**优化**我这个 SKILL.md，它总是触发不了」
- 「帮我 **review** 这个 skill 的 description」

它会：判断类型 → 按填空骨架产出 name/description/正文 →
（纪律型才）提示压测 → 给三关评分 + 查漏补缺建议。

## 覆盖范围

- **触发关**（name 硬约束 + description 只写「何时用」+ 铺关键词 + Do NOT 边界）—— 完整
- **可用关**（<500 行、渐进式披露、自由度匹配）—— 完整
- **可靠关**（压测 / 借口对照表 / 形式匹配失败类型）—— **仅纪律强制型**展开，参考型/工具型标 N/A 跳过

想吃透背后的方法论，读[完整报告](../skill触发与调优调研报告.md)。
