# writing-skills-guide · 写 skill 的写前 / 写后指南

给**专业者**用的指南 skill：装进 AI 工具后，说一句「生成 / 优化 / 调试一个 XX skill」，
它就自动按[《Skill 触发与调优调研报告》](../skill触发与调优调研报告.md)的标准，按
**写前 → 写后**两阶段引导你，并给出一份**自查报告**（触发 / 可用 / 可靠 + 评测），
不自动改、等你确认。

> **写前**：看失败 → 定类型 → 写 name → 写 description → 规划正文。
> **写后**：静态自查 → 评测（带对照组量化三个率）→ 调试归因 → 纪律型迭代到防弹。
>
> 目的：让你写 skill 时开箱即用、少踩坑、产出稳定 —— 最终受益的是用这些 skill 的小白用户。

## 装到哪（按你的工具选一个）

**Claude Code：**
```bash
cp -r templates/writing-skills-guide ~/.claude/skills/
```
开一个新会话，说「帮我写一个读取 XX 的 skill」即可自动触发。

**Codex：** Codex 也有 skill 机制、同样靠 description 语义触发。
```bash
mkdir -p ~/.agents/skills && cp -r templates/writing-skills-guide ~/.agents/skills/
```
在 `~/.codex/config.toml` 确认已启用 skills。

**Cursor：** Cursor 没有 skill 概念，用 Rules 代替。把 `SKILL.md` 正文放进
`.cursor/rules/writing-skills-guide.mdc`，设 `alwaysApply: false`、写好 `description`、
留空 `globs`（即 Apply Intelligently 型）。

## 怎么用

装好后，用你习惯的说法即可，例如：
- 「**生成**一个把网页存成 markdown 的 skill」
- 「**优化**我这个 SKILL.md，它总是触发不了」
- 「**调试**这个 skill，流程老是走不完」
- 「帮我 **review** 这个 skill 的 description」

它会：判断路径与类型 →（写前）按填空骨架产出 name/description/正文 →
（写后）静态自查 + 给评测/调试归因建议 → 输出自查报告。

## 覆盖范围

- **写前**：看失败铁律 · 类型判定 · name 硬约束+风格 · description 只写「何时用」+ 铺关键词 + Do NOT 边界 · 正文结构与自由度
- **写后**：静态自查报告 · 带对照组的评测（触发率/完成率/遵守率）· 断点归因（分清 skill 问题 vs 模型问题）· description 优化循环 · 纪律型 RED-GREEN-REFACTOR 防弹迭代

想吃透背后的方法论，读[完整报告](../skill触发与调优调研报告.md)。
