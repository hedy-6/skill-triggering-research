---
title: 在你的 AI 工具里落地这套 Skill 规则
permalink: /setup.html
---

# 在你的 AI 工具里落地这套 Skill 规则

> 本页是 [Skill 触发与调优调研报告](report.html) 的**上手指南**。
> 目标：让你**不管用哪个 AI 工具**（Claude Code / Codex / Cursor / 其它），都能让它**自动**按报告标准帮你生成和优化 skill —— 之后你写 skill 时**无需再提"按调研报告"**。

---

## 最快方式：给你的 AI 发一句话

把下面这句复制给你正在用的 AI（Claude Code / Cursor 等能联网的工具），发送即可：

```text
读 https://hedy-6.github.io/skill-triggering-research/rules.txt ，
并按里面的说明，在我当前使用的这个 AI 工具里把这套 skill 编写规范永久装好。
装好后告诉我装在了哪、以后怎样自动生效。
```

就这一句。AI 会自己抓取规范、判断你用的是哪个工具、装到正确位置。之后你说"帮我写个 skill"，它就会自动遵守。

---

## 如果你的工具不会自动联网（如 Codex）

部分工具（典型是 **Codex**）默认**不主动抓取 URL**。这时改用下面任一种：

**方式 A —— 先取内容再让它装（推荐给 Codex）**

在终端先把规范拉下来，连同一句话一起给它：

```bash
curl -s https://hedy-6.github.io/skill-triggering-research/rules.txt
```

把输出贴给 AI，并说"按这个在我的工具里装好 skill 规范"。

**方式 B —— 展开下面的完整指令，整段复制**

<details>
<summary>点此展开完整"魔法指令"（内联全部规则，无需联网）</summary>

```text
请帮我在【我当前使用的这个 AI 工具】里，永久安装一套"编写/优化 skill（或 rule / AGENTS 约定）时要自动遵守的规范"。以后我让你写或改 skill 时你都自动按它执行，我不必每次说明。

先判断我用的是哪个工具，再按对应方式落地：
- Claude Code：在 ~/.claude/skills/ 下创建 writing-skills-guide/SKILL.md，description 用 "Use when the user is writing, creating, or optimizing a skill/SKILL.md, or authoring rules/AGENTS.md conventions" 起手（第三人称、只写何时用、不写工作流），正文放下面【规范正文】。
- Codex：Codex 也有 skill 机制、同样靠 description 语义触发（与 Claude 几乎同构）。首选装成 skill：在 `$HOME/.agents/skills/` 下建 writing-skills-guide/SKILL.md（用户级；项目级放仓库内沿途的 `.agents/skills/`），description 同上 Use when 句式，正文放下面【规范正文】，并在 `~/.codex/config.toml` 确认已启用 skills。若希望它每次会话都常驻，也可改为在 AGENTS.md 追加一节（祈使句写）。
- Cursor：在 .cursor/rules/ 下建 skill-authoring.mdc（alwaysApply: false、写 description、留空 globs），正文放下面【规范正文】。
- 其它：写进它"始终生效的全局规则"文件。
装好后一句话告诉我：装在哪、怎样自动触发。

===【规范正文】===
写好 skill = 三关：能被【触发】→ 被读到后【可用】→ 压力下【可靠】。别只盯 description。

■ 触发（name + description 都要好）
1. name 硬约束：只含小写字母/数字/连字符；不含 claude/anthropic；无 XML 标签；≤64 字符。
2. name 动名词优先（reading-pdfs 优于 pdf-reader）；不用 helper/utils 等空泛名。
3. description 第三人称、"Use when…" 起手，只写【何时用】。
4. description 绝不写工作流/步骤（会制造捷径让模型跳过正文——最常见错误）。
5. description 铺满关键词：触发词、错误信息、症状、同义词、扩展名、口语成品名。
6. description 写 "Do NOT use for…" 划边界；字面信号冲突（相似域名等）要字面点名具体值。
7. description ≤1024 字符，非空、无 XML 标签。

■ 可用（正文）
8. 正文 <500 行；别解释常识；重内容拆文件。
9. 渐进式披露：SKILL.md 当索引，脚本/大示例/文档拆独立文件；引用只一层深。
10. 自由度匹配脆弱性：脆弱操作给精确脚本+「别改这条」；开放任务给大方向。
11. 复杂任务给 checklist + 反馈闭环；术语统一；避免时效信息。
12. 正文边界与 description 的 Do NOT 一致。

■ 可靠（仅纪律强制型需要；工具型/参考型标 N/A 跳过）
13. 先看到无 skill 时的失败再写规则；针对具体失败写，不为假想加料。
14. 3+ 压力叠加场景压测，逼真实 A/B/C 选择。
15. 每个新借口都堵：规则否定+借口对照表+红旗清单+description 补症状。
16. 形式匹配失败类型：明知故犯用禁令；输出形状错用正向配方；漏产出用结构化槽位；行为随条件变用条件句。
17. 措辞按类型：纪律型用权威+承诺+社会认同；参考型只要清晰；Liking 不用于合规。

装好后每次帮我写/改 skill，都先按上面清单静态自查，给我【三关评分+查漏补缺建议】，不自动改、等我确认。
```

</details>

---

## 为什么不同工具入口不一样

这套规则装在哪、靠什么自动生效，各工具略有差异——但**主流 coding agent 的 skill 机制其实高度一致**：都靠模型读 `description` 做语义触发：

| 工具 | 靠什么自动生效 | 装在哪 | 能否只发链接 |
|---|---|---|---|
| **Claude Code** | 模型读 `description` 语义判断 | `~/.claude/skills/writing-skills-guide/SKILL.md` | ✅ 能 |
| **Codex** | 模型读 `description` 语义判断（与 Claude 同构） | `$HOME/.agents/skills/writing-skills-guide/SKILL.md`（在 `~/.codex/config.toml` 启用 skills） | ⚠️ 需先取内容 |
| **Cursor** | 选对 rule 类型（Apply Intelligently：写 `description`、留空 `globs`、`alwaysApply:false`） | `.cursor/rules/skill-authoring.mdc` | ✅ 基本能 |

- **Claude 与 Codex 几乎相同**：都装成 skill、都靠 `description` 语义触发，正文可近乎照搬，只是安装目录不同。
- **Cursor 没有 "skill" 概念**，用 Rules 代替；要拿到同样的"语义触发"，必须选 **Apply Intelligently** 类型（写 `description`、不写 `globs`）——选错类型（设了 glob 或 `alwaysApply:true`）就不会按描述触发。

**没有"一个文件到处自动生效"这回事**。上面那句话的巧妙在于：把**同一套规范**交给 AI，让 **AI 自己**按它所在工具的机制落到正确位置。你无需记住这些差异。

---

## 装完怎么验证

开一个**新会话**（规则通常在会话启动时加载），说：

> 帮我写一个读取 XX 网站的 skill

生效的话，AI 会主动按 `Use when` 写 description、加 `Do NOT` 边界、写完给你自查报告 —— 全程你没提"调研报告"。

---

- 完整方法论：[Skill 触发与调优调研报告](report.html)
- 纯文本规范（供 AI 抓取）：[rules.txt](rules.txt)

<sub>本指南是调研报告的配套上手页 · 内容与报告同源</sub>
