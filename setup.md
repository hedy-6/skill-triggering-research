---
title: 在你的 AI 工具里落地这套 Skill 规则
permalink: /setup.html
---

# 在你的 AI 工具里落地这套 Skill 规则

> 本页是 [Skill 触发与调优调研报告](report.html) 的**上手指南**。
> 目标：让你**不管用哪个 AI 工具**（Claude Code / Codex / Cursor / 其它），都能让它**自动**按报告的标准帮你生成和优化 skill —— 之后你写 skill 时，**无需再提"按调研报告"**，工具会自己遵守。

---

## 一分钟上手：把下面这段话发给你的 AI

复制下面**整段**，粘贴给你正在用的 AI 工具（Claude Code / Codex CLI / Cursor 的 chat 等），发送即可。它会自己判断你用的是哪个工具，并在**对应的配置位置**装好规则。

> ⚠️ 之所以要"发这一段"而不是"发一个链接让它自己读"，是因为部分工具（如 Codex）默认不会主动联网抓取 URL。这段话里已内联了落地所需的全部规则，AI 无需联网即可执行。

```text
请帮我在【我当前使用的这个 AI 工具】里，永久安装一套"编写/优化 skill（或 rule / AGENTS 约定）时要自动遵守的规范"。要求：以后我让你写或改 skill 时，你都自动按这套规范执行，我不需要每次特别说明。

请先判断我用的是哪个工具，然后按对应方式落地：

- 如果是 Claude Code：在 ~/.claude/skills/ 下创建一个名为 authoring-skills 的 skill（authoring-skills/SKILL.md）。它的 description 用 "Use when the user is writing, creating, or optimizing a skill/SKILL.md, or authoring rules/AGENTS.md conventions" 起手（第三人称、只写何时用、不写工作流），正文放下面【规范正文】。
- 如果是 Codex：在项目根目录（或 ~/.codex/ 全局位置）的 AGENTS.md 里，追加一节 "## 编写 skill / 约定文件时的规范"，内容为下面【规范正文】，用祈使句写。
- 如果是 Cursor：在 .cursor/rules/ 下创建 skill-authoring.mdc，设 alwaysApply: false、写好 description（同上 Use when 句式）、留空 globs（Agent-Requested 型），正文放下面【规范正文】。
- 如果是其它工具：找到它"始终生效的项目指令 / 全局规则"文件，把【规范正文】写进去。

装好后，请用一句话告诉我：装在了哪个文件、以后怎样会自动触发。

===【规范正文】编写/优化 skill 时必须遵守 ===

写一个好 skill = 三关协同：能被【触发】→ 被读到后【可用】→ 压力下【可靠】。别只盯着 description。

■ 第一关 · 触发（元数据 name + description，两个都要写好）
1. name 硬约束（违反=不合规，最高优先）：只含小写字母/数字/连字符；不含 claude 或 anthropic 保留词；无 XML 标签；≤64 字符。
2. name 风格：动名词/动词优先（reading-pdfs 优于 pdf-reader）；一眼看懂做什么；不用 helper/utils/tools 等空泛名。
3. description 用第三人称，以 "Use when…" 起手，只写【何时用】（触发条件、症状、关键词、文件类型、场景）。
4. description 绝不总结工作流/步骤 —— 那会制造一条捷径，让模型跳过正文（这是最常见、最该避免的错误）。
5. description 铺满关键词：触发词、错误信息、症状、同义词、文件扩展名、用户口语里的成品名（学官方 pdf/docx：穷举动作 + 铺口语词/扩展名）。
6. description 显式划边界：写 "Do NOT use for…" 主动防误触发。若边界涉及字面信号冲突（如相似域名/相似文件名），排除项要【字面点名】具体值，而非只给语义标签。
7. description ≤1024 字符（能压到 500 更好），非空、无 XML 标签。

■ 第二关 · 可用（正文）
8. 正文 < 500 行；假设模型已很聪明，别解释常识；重内容拆到独立文件。
9. 渐进式披露：SKILL.md 当索引/总览，脚本、大示例、API 文档放独立文件按需加载；引用只允许一层深；超 100 行的参考文件顶部放目录。
10. 自由度匹配任务脆弱性：脆弱/顺序严格的操作给精确脚本 +「不要改这条命令」；开阔、多解法的任务给大方向文字指引。
11. 复杂任务给可勾选 checklist + 反馈闭环（跑校验器→修错→重跑）；术语统一；避免时效信息（"X 之前用旧 API" 塞进折叠区）。
12. 正文里的适用范围/边界要与 description 的 Do NOT 一致。

■ 第三关 · 可靠（仅"纪律强制型"skill 需要；纯工具型/参考型标 N/A，跳过本关）
13. 先看失败：没先看到 agent 在【无 skill】时失败，就不要写规则（给流程文档做 TDD）。针对观察到的【具体】失败写，不为假想加料。
14. 用 3+ 种压力叠加的场景压测（时间/沉没成本/权威/疲惫/实用主义…），逼它做真实 A/B/C 选择，不给逃避出口。
15. 每发现一个新借口就堵：规则里显式否定该绕过 + 加进"借口→现实"对照表 + 加进红旗自查清单 + 在 description 补"即将违规的症状"。
16. 措辞形式要匹配失败类型：明知故犯用【禁令】；输出形状错用【正向配方】（直接规定输出是什么、分几部分、什么顺序）；漏产出元素用【结构化模板槽位】；行为随条件变用【挂在可观测谓词上的条件句】。
17. 按 skill 类型选说服措辞：纪律型用权威(YOU MUST/Never/Always/No exceptions)+承诺+社会认同；参考型只要清晰；Liking 绝不用于合规。

装好后，以后每次你帮我创建或修改 skill，都要：写完先按上面清单静态自查一遍，给我一份【三关评分 + 查漏补缺建议】，不自动改、等我确认。
```

---

## 为什么是"发一段话"而不是"一个文件到处用"

这套规则**能不能自动触发，三个工具的机制根本不同**（详见报告[第四章](report.html)）：

| 工具 | 靠什么自动生效 | 装在哪 |
|---|---|---|
| **Claude Code** | 模型读 `description` 语义判断 | `~/.claude/skills/authoring-skills/SKILL.md` |
| **Codex** | **目录就近**读最近的 `AGENTS.md`（不看描述） | 项目根 / `~/.codex/` 的 `AGENTS.md` |
| **Cursor** | 选对 rule 类型（Agent-Requested） | `.cursor/rules/skill-authoring.mdc` |

所以**没有"一个文件到处自动生效"这回事**。上面那段"魔法指令"的巧妙之处在于：把**同一套规则正文**交给 AI，让 **AI 自己**按它所在工具的机制，落到**正确的文件和位置**。你无需懂三家差异，AI 替你适配。

---

## 落地后怎么验证有没有生效

装完后，开一个**新会话**（元数据/规则通常在会话启动时加载），直接说一句：

> 帮我写一个读取 XX 网站的 skill

如果规则生效，AI 会**主动**按 `Use when` 句式写 description、加 `Do NOT` 边界、并在写完后给你一份自查报告 —— 全程你没提过"调研报告"。没生效的话，回到上一步检查文件是否装在了正确位置。

---

## 想更深入？

- 完整方法论：[Skill 触发与调优调研报告](report.html)
- 官方最佳实践：[英文原文](skill-authoring-best-practices.html) · [中文译本](skill-authoring-best-practices.zh-CN.html)

<sub>本指南是调研报告的配套上手页 · 内容与报告同源</sub>
