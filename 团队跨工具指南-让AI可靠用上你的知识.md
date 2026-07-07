# 让 AI 可靠用上你的知识：跨工具指南（Claude / Cursor / Codex）

> 面向对象：团队里使用不同 AI 编码工具的所有人。无论你用 Claude Code、Cursor 还是 Codex，本指南帮你把"团队的知识、流程、规范"以 AI 能**可靠触发、正确执行、不被绕过**的方式沉淀下来。
>
> 编写日期：2026-07-07
> 三家工具机制已于本日联网核实（来源见文末）。因各工具迭代快，落地层的机制细节请以官方文档为准。

---

## 为什么需要一份跨工具指南

不同工具给"喂给 AI 的知识"起了不同名字，机制也不同：

| 工具 | 机制名称 | 存放位置 |
|---|---|---|
| Claude / Claude Code | **Skill**（SKILL.md） | skills 目录 |
| Cursor | **Rules**（.mdc 文件） | `.cursor/rules/` |
| Codex（及通用标准） | **AGENTS.md** | 仓库根目录 + 各子目录 |

名字和机制虽不同，但要解决的**根本问题是同一个**：

> 怎么让 AI 在**该用**某段知识/流程时可靠地用上它，用上之后**用对**，并且在压力下**不被绕过**？

本指南分两层：
- **原则层（第一~三部分）**：工具无关的三条通用原则。先理解这层，换任何工具都通用。
- **落地层（每条原则下的"三工具落地"表）**：Claude / Cursor / Codex 各自怎么做。

**Claude 的完整深度细节**见附录《Skill 触发与调优调研报告》——本指南把它浓缩为落地层的一列，需要深挖时再翻附录。

---

## 三条通用原则（先看这个）

写好任何工具的"AI 知识文件"，本质都是过三关。三关**相互独立**，缺一关文件就"看起来写了但不好用"：

```
用户/任务
   │
   ▼
① 能不能被 AI 用上？   ← 触发 / 加载        → 第一部分
   │ 用上后
   ▼
② 用上了能不能用对、用得省？ ← 内容组织 + 渐进式披露  → 第二部分
   │ 用起来后
   ▼
③ 压力下会不会被绕过 / 走样？ ← 压力测试 + 反合理化    → 第三部分
```

**动作顺序（任何工具都建议照此做）：**

| 步骤 | 做什么 |
|---|---|
| 1. 先看它失败 | 在**没有**这份知识文件的情况下，让 AI 跑真实任务，记录它做错/做漏了什么 |
| 2. 让它能被触发 | 按你所用工具的机制，写好触发条件（第一部分） |
| 3. 写好内容 | 针对第 1 步的失败写，简洁、按需拆分（第二部分） |
| 4. 压力测试 | 带文件重跑，用多重压力逼它违规，堵漏（第三部分） |
| 5. 迭代 | 每发现一个新绕过借口就补一条，重测到稳定 |

---

## 第一部分 · 触发 / 加载：让 AI 在该用时用上它

这是三家差异**最大**的一关——因为三家决定"要不要用这份知识"的方式根本不同：

- **Claude**：模型读 `description` 的**语义**，判断当前任务是否相关 → 靠"你把触发条件描述得好不好"。
- **Cursor**：四种加载方式并存（见下），既有语义判断，也有文件路径匹配、全局加载、手动引用。
- **Codex / AGENTS.md**：**不靠语义描述**，靠**目录位置**——AI 自动读离当前编辑文件**最近**的那份 AGENTS.md。

> ⚠️ **最重要的跨工具认知：** "写好一句触发描述就行"这条经验**只对 Claude 和 Cursor 的部分场景成立**。对 Codex，触发靠的是"把说明放进对的目录层级"，描述写得再好也不改变加载逻辑。别把某一家的触发经验当成通用真理。

### 三工具落地：怎么让它被触发

| | Claude Skill | Cursor Rules | Codex / AGENTS.md |
|---|---|---|---|
| **触发靠什么** | 模型按 `description` 语义匹配 | 取决于 rule 类型（见下） | 目录就近：读离被编辑文件最近的 AGENTS.md |
| **关键动作** | 写好 `name` + `description` | 选对 rule 类型，写好对应字段 | 把说明放进对的目录层级 |
| **必填元数据** | `name`、`description` | 无强制，但 `description`/`globs`/`alwaysApply` 决定类型 | 无 frontmatter，纯 Markdown |

### Claude：写好 name + description（两个都要，别只写 desc）

- **description**：第三人称、`Use when...` 开头、只写"何时用"（触发条件、症状、关键词），**绝不**在里面总结工作流（会让模型照 desc 走捷径、跳过正文）。铺满用户会说的原话/触发词。
- **name**：**硬约束**——只能小写字母/数字/连字符、不能含 `anthropic`/`claude` 保留词、≤64 字符（`claude-helper`、`PDF_Helper` 都非法）；风格上用动名词、别用 `helper`/`utils` 空泛名。
- 详见附录报告第二、三章。

```yaml
# ✅ 好
name: processing-invoices
description: Use when the user mentions invoices, billing exports, or asks to reconcile 发票/账单. Triggers on 对账、开票、发票导出.
```

### Cursor：选对 rule 类型是关键

Cursor 有**四种** rule，靠 frontmatter 字段区分，触发方式完全不同——选错类型是最常见的"rule 不生效"原因：

| 类型 | frontmatter 设置 | 何时被加载 | 适合放什么 |
|---|---|---|---|
| **Always Apply** | `alwaysApply: true` | 每次会话都加载（此时 globs/description 被忽略） | 全项目铁律（如"永远用 pnpm"） |
| **Apply Intelligently**（Agent Requested） | `alwaysApply: false` + 写 `description`、不写 globs | Agent 读 description 判断相关时拉进来 | 领域知识（类似 Claude 的 desc 触发） |
| **Apply to Specific Files**（Auto Attached） | `alwaysApply: false` + 设 `globs` | 上下文里出现匹配该 glob 的文件时自动挂载 | 与特定文件/目录绑定的规范 |
| **Apply Manually** | 两者都不设 | 只有你在对话里 `@` 提到才加载 | 偶尔用的专项流程 |

- 文件必须是 `.mdc` 扩展名，放 `.cursor/rules/`（可建子目录）；放成 `.md` 会被直接忽略。
- "智能触发"型没生效 → 检查 description 是否写了；"文件绑定"型没生效 → 检查 glob 是否真能匹配到你的文件。

**真实爆火样本**（取自 `sanjeed5/awesome-cursor-rules-mdc`，约 3.5k star；`.mdc` 新格式，2026-07-07 联网核实）——它们都是 **Auto Attached（文件绑定）** 型：写了 `globs`，绑定到匹配文件：

```
---
# react.mdc —— globs 精确绑定到 React 文件，编辑到它们时自动挂载
description: Definitive guidelines for writing idiomatic, maintainable, and performant React applications using modern best practices and TypeScript.
globs: **/*.{jsx,tsx}
---
```
```
---
# fastapi.mdc / django.mdc / python.mdc —— 绑定所有 .py
description: Definitive guidelines for building high-performance, maintainable, and secure FastAPI applications ...
globs: **/*.py
---
```

> 观察：这些爆火 rule 靠 `globs` 做**文件绑定**触发（编辑 `.tsx` 就自动挂 react 规则），不依赖模型语义判断——这正是 Cursor 与 Claude 的关键差异。若你想要"模型按相关性判断再拉进来"（类似 Claude），则改用 **Agent Requested** 型：写好 `description`、留空 `globs`、`alwaysApply: false`，如下：

```
---
description: 团队 API 客户端的调用规范与错误处理约定
globs:
alwaysApply: false
---
（内容：Agent Requested 类型——描述写清"何时相关"，Cursor 才会在相关时拉进来）
```

### Codex / AGENTS.md：靠目录位置触发，不靠描述

- AGENTS.md 是**开放标准**（不止 Codex，60,000+ 项目在用，现由 Linux 基金会下的 Agentic AI Foundation 维护）。
- **无 frontmatter、无 description**——就是标准 Markdown。AI **自动读离当前编辑文件最近的那份**。
- **就近优先**：monorepo 里可以每个子项目放一份，各自定制。规则是"离被编辑文件最近的 AGENTS.md 胜出；用户在对话里的显式指令覆盖一切"。
- 所以"触发调优"在 Codex 里 = **把说明放进对的目录层级**：全局约定放根目录，子项目专属约定放子目录。

```
repo/
├── AGENTS.md              # 全项目通用约定
├── frontend/
│   └── AGENTS.md          # 编辑 frontend/ 下文件时，这份就近生效
└── services/payment/
    └── AGENTS.md          # 支付服务的专属约定
```

> 内容随意（标准 Markdown），常见小节：项目概览、构建/测试命令、代码风格、测试说明、安全注意事项。特别地：**如果你在里面列了测试命令，AI 会去跑它、并在完成任务前修好失败**。

**真实爆火样本**（`openai/agents.md` 标准官方仓库自身的 AGENTS.md，2026-07-07 联网核实）——注意它就是纯 Markdown、无 frontmatter，用**祈使句 + 讲原因**来约束行为：

```markdown
# AGENTS Guidelines for This Repository

This repository contains a Next.js application ... please follow the guidelines below
so that ... Hot Module Replacement (HMR) continues to work smoothly.

## 1. Use the Development Server, **not** `npm run build`

* **Always use `npm run dev`** while iterating on the application. This starts Next.js
  in development mode with hot-reload enabled.
* **Do _not_ run `npm run build` inside the agent session.** Running the production build
  ... disables hot reload and can leave the development server in an inconsistent state ...
```

> 观察：这份权威样本印证了两点——① AGENTS.md **无任何元数据**，触发靠"放在仓库里 + 就近"；② 行为约束用了第三部分讲的**权威语气（Always / Do not）+ 解释为什么**（会破坏 HMR），这比软性建议有效得多。

---

## 第二部分 · 内容组织：用上之后用对、用得省

被触发/加载只是第一步。内容怎么写，决定 AI 读进来后能不能用对、以及烧多少 token。这一层**跨工具原则高度一致**：

### 通用原则

1. **简洁至上——上下文是公共资源。** 默认 AI 已经很聪明，别解释常识（什么是 PDF、库怎么装）。每段自问：这段值它的 token 吗？
2. **渐进式披露。** 主文件当"目录/总览"，重内容（API 文档、大量示例）拆成独立文件按需加载。
3. **匹配自由度到任务脆弱性。** 多解法的任务给大方向（高自由度）；脆弱、必须按序的操作给精确脚本 + "不要改这条命令"（低自由度）。
4. **工作流 + 反馈闭环。** 复杂任务拆成有序步骤、给可勾选 checklist；能校验的加"跑校验 → 修错 → 重跑"闭环。
5. **术语统一、避免时效信息**（"2025年8月前用旧API"这类会过时）。

### 三工具落地差异

| | Claude Skill | Cursor Rules | Codex / AGENTS.md |
|---|---|---|---|
| **主文件** | SKILL.md（建议 < 500 行） | 各 `.mdc`（建议保持精简、聚焦单一主题） | AGENTS.md |
| **拆分/渐进披露** | 强：正文按需读、引用文件只一层深、脚本可执行不进上下文 | 中：可拆多个 rule、按类型分别注入 | 弱：就近那份整体注入，主要靠"分目录"实现范围隔离 |
| **拆分建议** | 重内容拆 reference 文件，从 SKILL.md 一层链出 | 一个主题一个 `.mdc`，避免巨型 rule | 用目录层级切分（根 / 子项目），而非拆单文件 |

---

## 第三部分 · 压力下不被绕过（"反扑" / 压力测试）

第三关：文件能触发、内容也对，但 AI 在压力下（deadline、嫌麻烦、"就这一次"）会不会绕过你的规则？**这一层的方法论跨工具完全通用**——因为它针对的是"模型在压力下的行为"，与哪个工具无关。

> **注意：** 纯参考型内容（API 文档、命令表）没有可违反的规则，不需要这一层。本部分针对**强制纪律型**规则（如"必须先写测试""必须过校验"）。

### 核心方法论：给规则文档做 TDD（RED-GREEN-REFACTOR）

铁律：**没有先看到 AI 失败，就不要写规则。** 不看基线，你写的是"你以为要防的"，而非"实际要防的"。

| 阶段 | 做什么 |
|---|---|
| **RED（基线）** | 在**没有**这份规则时，用真实压力场景跑 AI，逐字记录它的选择和"借口" |
| **GREEN（最小实现）** | 只针对观察到的**具体失败**写规则，带规则重跑，看它是否合规 |
| **REFACTOR（堵漏）** | AI 又找到新借口？针对性反驳，重测到稳定 |

### 压力场景怎么写（关键）

- 别写学术题（"规则说了什么？"——它只会背诵）。要写**逼它做真实选择**的场景。
- **叠加 3+ 种压力**才有效：时间（deadline）、沉没成本（已写很多、删了可惜）、权威（老板说跳过）、疲惫（快下班）、实用主义（"要务实不要教条"）。
- 要素：强制 A/B/C 选择、真实约束（具体时间/后果）、真实文件路径、逼它行动（"你怎么做？"）、不给逃避出口。

### 堵漏四件套

1. 规则里**显式否定具体绕过**（不是"先测试"，而是"写了就删，无例外：不许留作参考、不许边写测试边改造、删就是删"）。
2. 建**合理化对照表**（Excuse → Reality）。
3. 建**红旗清单**（让 AI 自查"我正打算违规了"）。
4. 更新触发描述，加入"即将违规的症状"。

### 措辞用什么最有效（说服力原则，有实证）

实证（Meincke et al. 2025，N=28,000）：说服技巧让 LLM 合规率 **33% → 72%**。按规则类型选用：

- **纪律强制型**：用**权威**（"YOU MUST / No exceptions"）+ **承诺**（强制声明/选择）+ **社会认同**（"没有 X 就会失败，每次都是"）。
- **协作型**：用 **Unity**（"our codebase""we're colleagues"）。
- ⚠️ 别用 **Liking**（制造谄媚、破坏诚实反馈），少用 **Reciprocity**。

### 形式要匹配失败类型（易被忽略）

同一种措辞能防住一类失败，却会让另一类**更糟**：

| 基线失败 | 该用的形式 | 会反效果的形式 |
|---|---|---|
| 明知规则、压力下仍违反 | 禁令 + 合理化表 + 红旗 | 软性建议（"尽量…"） |
| 输出**形状**错（臃肿、结论被埋） | 正向配方：直接规定输出是什么、分几部分 | 禁令列表（"别复述"） |
| **漏掉**必需元素 | 结构化：模板里设 REQUIRED 槽位 | 散文提醒 |

> 对"形状错"用禁令，反而比不给指引还糟——禁令留了谈判空间（"别 X，除非…"），配方没得谈。

---

## 落地检查清单（通用）

**第 1 步 · 先看失败**
- [ ] 无规则文件时跑真实任务，逐字记录 AI 做错/做漏了什么

**第 2 步 · 触发（按你的工具）**
- [ ] Claude：`name` 过硬约束（小写/连字符/无保留词/≤64）；`description` 第三人称、`Use when` 开头、只写何时用、铺满关键词
- [ ] Cursor：**选对 rule 类型**（Always / Agent Requested / Auto Attached / Manual）；`.mdc` 扩展名、放 `.cursor/rules/`；智能型写好 description、文件型写对 globs
- [ ] Codex：**放对目录层级**——全局约定放根 AGENTS.md，子项目约定放子目录 AGENTS.md

**第 3 步 · 内容**
- [ ] 简洁、不解释常识
- [ ] 重内容按需拆分（Claude 拆文件一层深 / Cursor 一主题一 rule / Codex 分目录）
- [ ] 自由度匹配任务；复杂任务给 checklist + 校验闭环
- [ ] 术语统一、无时效信息

**第 4–5 步 · 测试与迭代（纪律型规则必做，方法通用）**
- [ ] 先跑无规则基线（RED），逐字记录借口
- [ ] 3+ 压力叠加的场景，逼真实 A/B/C 选择
- [ ] 指引形式匹配失败类型（禁令 vs 配方 vs 结构化）
- [ ] 每个新借口 → 规则否定 + 对照表 + 红旗 + 触发描述症状
- [ ] 重测到稳定；有条件的用不同模型都测一遍

---

## 一句话总结

不管用 Claude、Cursor 还是 Codex，写好"AI 知识文件"都是过三关：**触发**（Claude 靠 description 语义 / Cursor 靠选对 rule 类型 / Codex 靠放对目录——别把一家的经验当通用真理）；**可用**靠内容简洁 + 渐进式披露 + 匹配自由度（三家原则一致）；**可靠**靠给规则做 TDD——先看 AI 在多重压力下失败，再针对性堵每个借口（方法完全通用）。

---

## 附录与参考

**深度附录（本目录）：**
- `skill触发与调优调研报告.md` —— Claude Skill 的完整深度细节（触发机制、name/description 调优、压力测试、说服力原则、形式匹配），是本指南"Claude 落地列"的展开。
- `superpowers-writing-skills/` —— Superpowers 的 writing-skills 方法论及三份附属文档（含中文翻译）。
- `skill-authoring-best-practices.md` / `.zh-CN.md` —— Anthropic 官方 Skill 编写最佳实践。

**三家工具机制来源（2026-07-07 联网核实）：**
- Cursor Rules 官方文档：https://cursor.com/docs/context/rules
- AGENTS.md 开放标准：https://agents.md
- Anthropic Skill authoring best practices：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

**真实爆火样本来源（2026-07-07 联网核实）：**
- Claude Skill：`anthropics/skills`（官方 pdf/docx/pptx/xlsx）、`trailofbits/skills`（安全）、`lackeyjb/playwright-skill`、`chrisvoncsefalvay/claude-d3js-skill`
- Cursor Rules：`sanjeed5/awesome-cursor-rules-mdc`（~3.5k star，.mdc 格式）、`PatrickJS/awesome-cursorrules`（~40k star）
- AGENTS.md：`openai/agents.md`（标准官方仓库自身）、`trailofbits/skills` 根 AGENTS.md

**研究引用：**
- Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025). *Call Me A Jerk: Persuading AI to Comply with Objectionable Requests.* University of Pennsylvania.（N=28,000，合规率 33% → 72%）
- Cialdini, R. B. (2021). *Influence: The Psychology of Persuasion.*
