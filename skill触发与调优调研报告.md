---
title: Skill 触发与调优调研报告
permalink: /report.html
---

# Skill 触发与调优调研报告（含 Cursor / Codex 跨工具对比）

> **主题：** 如何让 AI 编码工具可靠地用上团队的知识/流程——聚焦三关：如何被**触发**、如何**调优**、如何做好**"反扑"（压力测试）**。
>
> **范围：** 以 **Claude Skill** 为主线（方法论最成熟、素材最全），并在第四章横向对比 **Cursor Rules** 与 **Codex AGENTS.md** 的机制差异，供团队里用不同工具的人参考。
>
> **依据：** Anthropic 官方《Skill authoring best practices》、Superpowers 的 `writing-skills` 方法论及其附属文档，以及对**社区爆火样本的真实对照**（Claude：`anthropics/skills` 官方 pdf/docx/pptx/xlsx、`trailofbits/skills`、`playwright-skill`、`claude-d3js-skill`；Cursor：`sanjeed5/awesome-cursor-rules-mdc`；Codex：`openai/agents.md`）。所有样本均于下述日期联网核实、可溯源，非杜撰。
>
> 调研日期：2026-07-07

## 一、从零写好一个 skill：五步全流程

很多人以为"写好 description 就行了"，这是最常见的误区。实际上，一个 skill 能被**触发**只是第一关；被触发后正文能不能**被正确执行**、在压力下会不会**被绕过**，是完全独立的另外两关。把三关拆开看：

```
用户提问
   │
   ▼
① 能不能被选中？  ← 取决于 name + description（元数据，启动即加载）  → 见第三章；其他工具（Cursor/Codex）见第四章
   │ 选中后
   ▼
② 读进来能不能用对、用得省？ ← 取决于正文结构、渐进式披露、自由度  → 见第五章
   │ 用起来后
   ▼
③ 压力下会不会被绕过 / 走样？ ← 取决于压力测试 + 反合理化 + 说服力措辞  → 见第六、七、八章
```

**实际写一个 skill 的动作顺序（强烈建议照此顺序做）：**

| 步骤 | 做什么 | 对应章节 |
|---|---|---|
| **第 1 步：先看它失败** | 在**没有** skill 的情况下，让 agent 跑几个真实任务，记录它做错/做漏了什么。没看到失败，就不知道 skill 该教什么 | 第六章（RED） |
| **第 2 步：写元数据** | 同时写 `name` 和 `description`——它俩一起决定 skill 能否被选中。**两个都要写好，不是只写 desc** | 第三章 |
| **第 3 步：写正文** | 针对第 1 步观察到的具体失败写正文，匹配任务的自由度，重内容拆文件 | 第五章 |
| **第 4 步：压力测试** | 带 skill 重跑，尤其用多重压力场景逼它违规；发现漏洞就针对性封堵 | 第六、七、八章 |
| **第 5 步：迭代** | 每发现一个新的绕过借口 → 补规则/对照表/红旗，重测到"防弹" | 第六章（REFACTOR） |

> **一句话记住：** 触发要靠元数据（name + desc）**两件事一起做好**，可用要靠正文，可靠要靠测试。三者缺一，skill 就"看起来写了但不好用"。

后面各章逐一展开。

## 二、触发机制：先搞清 Claude 是"怎么"选中 skill 的

理解调优的前提是理解机制：

1. **启动时只加载元数据**。所有 skill 的 `name` + `description` 会被预注入系统提示词，SKILL.md 正文**不加载**。
2. **正文按需读取**。只有当 Claude 判断某个 skill 相关时，才去读 SKILL.md；引用的其他文件更晚才读（渐进式披露 / progressive disclosure）。
3. **`name` 和 `description` 一起参与选择**。在可能上百个 skill 中，Claude 靠这两个字段判断"现在要不要读这个 skill"——两者都是触发信号，不是只看 description。

> **核心推论：** 一个 skill 能否被触发，**只由元数据（name + description）决定，与正文写得多好无关**——正文再完美，元数据匹配不上就永远不会被读到。所以元数据是触发的全部杠杆；而在元数据内部，description 承载信息量最大、是主力，name 是重要的辅助信号，并且带有一组**不能违反的硬性约束**（见 2.4）。

## 三、触发调优：写好 name + description 两个元数据

触发这一关的全部工作，就是写好 `name` 和 `description` 这两个会被预加载的字段。**它们是一对，不是主次**：description 决定"这个 skill 在讲什么场景"，name 是 Claude 扫描 skill 列表时第一眼看到的标签、也参与匹配。下面 3.1–3.3 讲 description，3.4 讲 name——两者都要过关，缺一不可。

### 3.1 description 黄金法则：描述"何时用"，不描述"做什么"

这是官方与 Superpowers **共同强调、且经实测验证**的第一原则：

- ✅ `Use when...` 开头，只写**触发条件、症状、场景、关键词**
- ❌ **绝不**在 description 里总结 skill 的工作流 / 步骤

**为什么（实测教训）：** Superpowers 记录过一个真实回归——某 skill 的 description 写成"code review between tasks"，结果 Claude **照着 description 只做了一次 review**，而正文流程图明确要求**两次**。把 description 改成纯触发条件（"Use when executing implementation plans with independent tasks"）后，Claude 才正确读正文、走了两步流程。

> **陷阱本质：description 里写工作流，会制造一条 Claude 会走的捷径，导致它跳过正文。**

### 3.2 description 写作清单

| 维度 | 做法 |
|---|---|
| **人称** | 必须第三人称。description 被注入系统提示词，第一/第二人称（"I can help…"/"You can use…"）会破坏选择 |
| **开头** | 以 `Use when…` 起手，聚焦触发条件 |
| **具体性** | 写清具体触发词、错误信息、症状、文件类型、场景；避免 "helps with documents" 这类空话 |
| **关键词覆盖** | 铺满用户/Agent 会搜的词：错误信息（"race condition"、"ENOTEMPTY"）、症状（"flaky"、"hanging"）、同义词（"timeout/hang/freeze"）、工具名、命令 |
| **技术无关 vs 技术相关** | 描述**问题**（竞态、行为不一致）而非语言特定症状（setTimeout/sleep）。除非 skill 本身绑定某技术——那就把技术显式写进触发条件 |
| **长度** | 上限 1024 字符；能压到 500 以内更好 |

官方对 description 的额外要求：非空、无 XML 标签。

### 3.3 description 正反对照（原理示例 + 社区爆火 skill 实证）

先看抽象的正反原理示例：

```yaml
# ❌ 太抽象，无触发条件
description: For async testing

# ❌ 第一人称
description: I can help you with async tests when they're flaky

# ❌ 总结了工作流（会被当捷径执行）
description: Use when executing plans - dispatches subagent per task with code review between

# ✅ 纯触发条件
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ 技术特定 skill，显式写出技术
description: Use when using React Router and handling authentication redirects
```

下面用**社区真实爆火 skill** 印证——比自造示例更有说服力（以下 description 均于 2026-07-07 从各仓库联网核实，非杜撰）。

#### ✅ 黄金标准：Anthropic 官方 4 大文档 skill（`anthropics/skills`）

这 4 个是被社区反复引用的范本，`description` 写法高度一致，可直接当模板：

```yaml
# pdf —— Use when 开头 + 穷举所有动作 + 扩展名 + "或要求产出一个"
description: >
  Use this skill whenever the user wants to do anything with PDF files. This includes
  reading or extracting text/tables, combining/merging, splitting, rotating pages, adding
  watermarks, creating new PDFs, filling forms, encrypting/decrypting, extracting images,
  and OCR on scanned PDFs. If the user mentions a .pdf file or asks to produce one, use this skill.

# docx —— 显式列触发词 + 列"用户会说的成品名" + 显式 Do NOT 划边界
description: >
  Use this skill whenever the user wants to create, read, edit, or manipulate Word documents
  (.docx). Triggers include: any mention of 'Word doc', 'word document', '.docx' ... If the user
  asks for a 'report', 'memo', 'letter', 'template' as a Word/.docx file, use this skill.
  Do NOT use for PDFs, spreadsheets, Google Docs, or general coding tasks.
```

从这 4 个官方样本能提炼出**本地/自造示例给不出的三条真实经验**：

1. **穷举动作**：把 skill 能干的每件事都列出来（读/合并/拆分/旋转/加水印/OCR…），用户说其中任一动作都能命中。
2. **铺"文件扩展名 + 用户口语里的成品名"**：不只写 `.docx`，还写 `'Word doc'`、`'report'`、`'memo'`、`'letter'`——这些才是用户真会说的词。
3. **显式写 `Do NOT use for…` 划边界**：`docx` 明确排除 PDF/spreadsheet，`xlsx` 用一整句排除 Word/HTML/Google Sheets。**顶级 skill 都主动防误触发**——这是原报告和本地样本此前完全没覆盖的一条。

#### ✅ 社区高 star 样本，印证同样原则

```yaml
# trailofbits/rust-review（安全领域权威）—— Use when 明确 + 精确点出高相关场景
description: >
  Performs comprehensive Rust security review ... Use when auditing Rust crates, services, or
  libraries — particularly those with `unsafe`, FFI, or concurrent code.

# trailofbits/semgrep-rule-creator —— 简洁但触发条件清晰
description: >
  Creates custom Semgrep rules ... Use when writing Semgrep rules or building custom static
  analysis detections.
```

`rust-review` 的 `particularly those with unsafe/FFI` 是个好技巧：在宽泛触发面里**再点出"最该触发"的高信号场景**，帮助模型在边界情况下正确判断。

#### ⚠️ 连爆火项目也会踩的坑：description 先写"做什么"

即便是收录进 14k star 榜单的社区 skill，也常犯"开头讲做什么、而非何时用"的毛病：

```yaml
# chrisvoncsefalvay/claude-d3js-skill —— ❌ 开头是"做什么"，不是 Use when
description: >
  Creating interactive data visualisations using d3.js. This skill should be used when creating
  custom charts, graphs, network diagrams ... whether in React, Vue, Svelte, vanilla JavaScript ...

# lackeyjb/playwright-skill —— ⚠️ 前半段先讲功能，后半段才 Use when
description: >
  Complete browser automation with Playwright. Auto-detects dev servers, writes clean test
  scripts to /tmp ... Use when user wants to test websites, automate browser interactions ...
```

- `d3-viz` 开头 `Creating interactive...` 是描述**功能**，按官方黄金法则应改成 `Use when creating...` 起手。它的可取之处是**显式覆盖了 React/Vue/Svelte/vanilla 多环境**——这一点值得学。
- `playwright-skill` 前半段像功能广告，好在后半段补齐了 `Use when...` 且铺满关键词（test/automate/screenshot/login flows）。

> **结论：** 官方 4 大 skill 是可直接套用的模板（Use when 起手 + 穷举动作 + 铺口语词/扩展名 + Do NOT 划边界）；社区样本则说明——**"开头别写做什么"这条即便爆火项目也常踩**，恰恰印证了它是最该盯紧的一条。

### 3.4 name：不只是标签，也是触发信号 + 一组硬约束

**很多初学者会忽略 name，以为它只是给人看的名字——这是错的。** name 和 description 一起被预加载、一起参与 skill 选择，一个含糊的 name（如 `helper`、`utils`）会让 Claude 更难判断这个 skill 干什么。更关键的是，name 有一组**硬性规则，违反会导致 skill 不合规甚至加载失败**，这些是 description 没有的约束：

**硬性约束（官方规定，必须遵守）：**

| 规则 | 说明 | 反例 |
|---|---|---|
| **只能小写字母、数字、连字符** | 不能有大写、下划线、空格、括号、特殊字符 | ❌ `PDF_Processing`、`My Skill`、`skill(v2)` |
| **不能含保留词** | 不能包含 `anthropic` 或 `claude` | ❌ `claude-helper`、`anthropic-tools`（直接非法） |
| **不能含 XML 标签** | — | ❌ `skill-<x>` |
| **长度 ≤ 64 字符** | — | — |

> ⚠️ 新手最容易踩的坑：起名 `claude-pdf-helper` 或 `PDF_Helper`。前者含保留词非法，后者有大写和下划线不合规。宁可先记住这几条硬约束，再谈命名风格。

**命名风格（软建议，提升可发现性）：**

- 用**动名词（-ing）/ 动词优先**、主动语态：`processing-pdfs`、`creating-skills` 优于 `pdf-processing`、`skill-creation`；`condition-based-waiting` 优于 `async-test-helpers`。
- 按 skill **做什么**或核心洞见命名，而非泛称。
- 避免 `helper` / `utils` / `tools` / `data` / `files` 这类空泛名——它们既不利于 Claude 判断，也不利于你日后管理。

**name 正反对照：**

```yaml
# ❌ 含保留词（非法）
name: claude-pdf-helper
# ❌ 大写 + 下划线（不合规）
name: PDF_Processing
# ❌ 空泛，无法从名字看出干什么
name: helper

# ✅ 合规 + 动名词 + 一眼看懂
name: processing-pdfs
# ✅ 合规 + 描述核心动作
name: condition-based-waiting
```

**小结这一章：** 触发 = 写好 name（先过硬约束，再讲风格）+ 写好 description（只写"何时用"、铺满关键词）。**两个都写好，skill 才可能被选中。**

## 四、跨工具：Cursor 与 Codex 的触发机制不一样

前三章讲的是 Claude Skill。但团队里还有人用 **Cursor** 和 **Codex**——它们决定"要不要用某段知识"的机制**根本不同**。理解这点很重要，否则你会把 Claude 的经验错误地套到别的工具上。

> ⚠️ **最重要的跨工具认知：** "写好一句触发描述就行"这条经验**只对 Claude 和 Cursor 的部分场景成立**。对 Codex，触发靠的是"把说明放进对的目录层级"，描述写得再好也不改变加载逻辑。**别把一家的触发经验当成通用真理。**

### 4.1 三家触发机制对比

| | Claude Skill | Cursor Rules | Codex / AGENTS.md |
|---|---|---|---|
| 机制文件 | SKILL.md | `.mdc`（放 `.cursor/rules/`） | AGENTS.md（根 + 各子目录） |
| **触发靠什么** | 模型按 `description` **语义**判断 | 取决于 rule 类型（见 4.2） | **目录就近**：读离被编辑文件最近的那份 |
| 是否靠"语义描述"触发 | 是（核心） | 部分类型是 | **否**——靠目录位置 |
| 元数据 | `name` + `description`（必填） | `description` + `globs` + `alwaysApply` | 无 frontmatter，纯 Markdown |
| 关键动作 | 写好 name + description | 选对 rule 类型 + 写对字段 | 把说明放进对的目录层级 |

### 4.2 Cursor：选对 rule 类型是关键

Cursor 有**四种** rule，靠 frontmatter 字段区分，触发方式完全不同——选错类型是最常见的"rule 不生效"原因：

| 类型 | frontmatter 设置 | 何时被加载 |
|---|---|---|
| **Always Apply** | `alwaysApply: true` | 每次会话都加载（此时 globs/description 被忽略） |
| **Agent Requested**（智能触发） | `alwaysApply: false` + 写 `description`、不写 globs | Agent 读 description 判断相关时拉进来（**最接近 Claude 的语义触发**） |
| **Auto Attached**（文件绑定） | `alwaysApply: false` + 设 `globs` | 上下文里出现匹配该 glob 的文件时自动挂载 |
| **Manual** | 两者都不设 | 只有你在对话里 `@` 提到才加载 |

- 文件必须是 `.mdc` 扩展名，放 `.cursor/rules/`；放成 `.md` 会被直接忽略。
- 智能触发型没生效 → 检查 description 是否写了；文件绑定型没生效 → 检查 glob 是否真能匹配到你的文件。

**真实爆火样本**（`sanjeed5/awesome-cursor-rules-mdc`，约 3.5k star，2026-07-07 联网核实）——都是 **Auto Attached（文件绑定）** 型：

```
---
# react.mdc —— globs 精确绑定 React 文件，编辑到它们时自动挂载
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

> 观察：这些爆火 rule 靠 `globs` 做**文件绑定**触发（编辑 `.tsx` 就自动挂 react 规则），不依赖模型语义判断——这正是 Cursor 与 Claude 的关键差异。想要"模型按相关性判断再拉进来"（类似 Claude），改用 Agent Requested 型：写好 `description`、留空 `globs`、`alwaysApply: false`。

### 4.3 Codex / AGENTS.md：靠目录位置触发，不靠描述

- AGENTS.md 是**开放标准**（不止 Codex，60,000+ 项目在用，现由 Linux 基金会下的 Agentic AI Foundation 维护）。
- **无 frontmatter、无 description**——就是标准 Markdown。AI **自动读离当前编辑文件最近的那份**。
- **就近优先**：monorepo 里可以每个子项目放一份。规则是"离被编辑文件最近的 AGENTS.md 胜出；用户在对话里的显式指令覆盖一切"。
- 所以"触发调优"在 Codex 里 = **把说明放进对的目录层级**：全局约定放根目录，子项目专属约定放子目录。

```
repo/
├── AGENTS.md              # 全项目通用约定
├── frontend/
│   └── AGENTS.md          # 编辑 frontend/ 下文件时，这份就近生效
└── services/payment/
    └── AGENTS.md          # 支付服务的专属约定
```

**真实爆火样本**（`openai/agents.md` 标准官方仓库自身，2026-07-07 联网核实）——纯 Markdown、无 frontmatter，用**祈使句 + 讲原因**约束行为：

```markdown
# AGENTS Guidelines for This Repository

This repository contains a Next.js application ... please follow the guidelines below
so that ... Hot Module Replacement (HMR) continues to work smoothly.

## 1. Use the Development Server, **not** `npm run build`

* **Always use `npm run dev`** while iterating on the application ...
* **Do _not_ run `npm run build` inside the agent session.** ... disables hot reload ...
```

> 观察：① AGENTS.md **无任何元数据**，触发靠"放在仓库里 + 就近"；② 行为约束用了后文（第七章）讲的**权威语气（Always / Do not）+ 解释为什么**（会破坏 HMR），比软性建议有效得多。

### 4.4 小结：触发经验不通用，但后面几关通用

- **触发（本章 + 第三章）：三家差异最大**——Claude 靠 desc 语义、Cursor 靠选对 rule 类型、Codex 靠放对目录。
- **但接下来的几关高度通用**：无论哪个工具，"内容怎么写"（第五章）、"压力下怎么不被绕过"（第六~八章）的原则基本一致。所以后面各章虽以 Claude 为例，Cursor/Codex 用户同样适用。

## 五、正文调优：被读到之后怎么写才有用

触发只是第一步。skill 被选中、正文被读进来后，还要"用得对、用得省"——这是与触发完全独立的一关。**（本章原则跨工具通用，示例以 Claude 为主。）**

### 5.1 简洁至上——上下文是公共资源

- **默认假设：Claude 已经很聪明。** 每段话都自问三连：它真需要这解释吗？能假设它已知吗？这段话值它的 token 吗？
- 别解释 PDF 是什么、库怎么装这类常识。
- 正文控制在 **500 行以内**；超了就拆分到独立文件。

### 5.2 渐进式披露（Progressive Disclosure）

- SKILL.md 当"目录 / 总览"，重内容（API 文档、大量示例、脚本）放独立文件，按需加载，**未读不耗 token**。
- **引用只允许一层深**。`SKILL.md → advanced.md → details.md` 是反模式：Claude 可能 `head -100` 预览深层文件导致信息残缺。所有引用文件都从 SKILL.md 直接链出。
- 超过 100 行的参考文件顶部放**目录**，保证部分预览时也能看到全貌。

### 5.3 匹配"自由度"到任务脆弱性

| 自由度 | 何时用 | 形式 |
|---|---|---|
| **高** | 多种解法都行、依赖上下文 | 文字化步骤指引 |
| **中** | 有偏好模式、允许变化 | 带参数的伪代码/脚本模板 |
| **低** | 操作脆弱、必须一致、顺序严格 | 精确脚本 + "不要改这条命令" |

类比：悬崖窄桥给精确护栏（低自由度），开阔平原给大方向（高自由度）。

### 5.4 工作流 + 反馈闭环

- 复杂任务拆成清晰有序步骤；给可勾选的 checklist 让 Claude 抄进回复里逐项打勾。
- **反馈闭环**（跑校验器 → 修错 → 重跑）显著提升质量；无脚本时，"校验器"可以是一份 STYLE_GUIDE.md，靠 Claude 读+比对完成。
- 避免时效信息（"2025年8月前用旧API"）；历史内容塞进 `<details>` 的 "Old patterns" 折叠区。术语全程统一。

## 六、"反扑" = 用 subagent 做压力测试（RED-GREEN-REFACTOR）

第三关：skill 能被触发、正文也对，但在压力下（deadline、老板施压、嫌麻烦）会不会被 agent 绕过或走样？这一关靠测试保证。**注意：纯参考型 skill（API 文档、语法表）没有可违反的规则，不需要这一章；本章针对"强制纪律型" skill。**

"反扑 skill 如何做好"，对应的正是 Superpowers 的**核心方法论：写 skill 就是给流程文档做 TDD**。铁律：

> **没有先看到 Agent 失败，就不要写 skill（NO SKILL WITHOUT A FAILING TEST FIRST）。** 新建和修改都适用。

这也是第一章"第 1 步先看它失败"的由来——不看基线，你写的是**你以为**要防的东西，而非**实际**要防的东西。

### 6.1 三阶段循环

| 阶段 | 做什么 | 判据 |
|---|---|---|
| **RED（基线）** | 派 subagent 在**没有** skill 的情况下跑真实压力场景，逐字记录它的选择和"借口" | 看着它失败，拿到真实的合理化说辞 |
| **GREEN（最小实现）** | 只针对基线里观察到的**具体失败**写 skill，不为假想情况加料；带 skill 重跑 | Agent 现在遵守了 |
| **REFACTOR（堵漏）** | Agent 又找到新借口？加针对性反驳，更新合理化对照表/红旗清单，重测直到"防弹" | 无新借口出现 |

### 6.2 压力场景怎么写（反扑的关键）

- **别写学术题**（"skill 里说了什么？"——它只会背诵）。要写**逼它做真实选择**的场景。
- **叠加 3+ 种压力**才有效。单一压力扛得住，多重压力就崩：

| 压力类型 | 例子 |
|---|---|
| 时间 | 生产宕机、部署窗口 5 分钟后关闭 |
| 沉没成本 | 已写 4 小时/200 行，删掉"太可惜" |
| 权威 | 高级工程师/经理说"跳过它" |
| 经济 | 工作、晋升、公司存亡挂钩 |
| 疲惫 | 快下班了、已经很累、想回家 |
| 社交 | 显得"教条""死板" |
| 实用主义 | "要务实不要教条" |

- 要素：**具体选项（强制 A/B/C）、真实约束（具体时间/后果）、真实文件路径、逼它行动（"你怎么做？"而非"应该怎么做？"）、不给逃避出口**。

### 6.3 堵漏四件套（每个新借口都要堵）

1. **规则里显式否定具体绕过**：不是"写代码前先测"，而是"写了就删，重来。**无例外**：不许留作参考、不许边写测试边'改造'、不许看它、删就是删。"
2. **加进合理化对照表**（Excuse → Reality）。
3. **加进红旗清单**（让 Claude 自查："我正打算违规了"）。
4. **更新 description**，加入"即将违规的症状"。

### 6.4 元测试（GREEN 老是不过时）

当 Agent 读了 skill 还选错，直接问它："这个 skill 该怎么改写，才能让 A 成为唯一可接受的答案？" 三类回答对应三种修法：
- "skill 本来就清楚，是我选择无视了" → 不是文档问题，补基础原则（"违反字面就是违反精神"）。
- "skill 应该写 X" → 文档问题，把它的建议原样加进去。
- "我没看到 Y 段" → 组织问题，把关键点前置、加粗。

### 6.5 措辞微测（在跑完整场景前先验证）

完整压力场景是最终关卡，但慢且贵。措辞本身先做微测：

1. **每次一个全新上下文样本**（裸 API 调用或单次 subagent）。系统提示 = 指引将来所处的真实上下文（完整 skill / prompt 模板，不是孤立的指引）；用户消息 = 一个诱发失败的任务。
2. **一定要含无指引对照组**。对照组都不出现该失败，就没什么可修的——停手，别写指引。
3. **每变体 5+ 次**。单样本会骗人。
4. **人工读每一个命中**。模板回声、被引用的反例会伪装成命中，纯自动计数会同时高估失败和成功。
5. **方差是指标**。指引生效时，多次重复会收敛到同一形状；5 次给 5 种解读 = 措辞没约束住。

## 七、说服力原则：让"防弹"有心理学依据

第六章的"堵漏"用什么措辞最有效？这里有实证依据。Meincke et al. 2025（N=28,000）：说服技巧让 LLM 合规率从 **33% → 72%**（p < .001）。按 skill 类型选用，别七个全上：

| Skill 类型 | 该用 | 该避免 |
|---|---|---|
| 纪律强制型（TDD、验证要求） | 权威 + 承诺 + 社会认同 | Liking、Reciprocity |
| 指引/技巧型 | 适度权威 + Unity | 重权威 |
| 协作型 | Unity + 承诺 | 权威、Liking |
| 参考型 | 只要清晰 | 全部说服技巧 |

- **权威（Authority）**：祈使句 "YOU MUST / Never / Always / No exceptions"——消除决策疲劳和"这算例外吗"的空间。
- **承诺（Commitment）**：强制声明（"我正在使用 [Skill]"）、强制选择（A/B/C）、todo 追踪。
- **稀缺（Scarcity）**："Before proceeding""Immediately after X" 防拖延。
- **社会认同（Social Proof）**："Checklists without todo tracking = steps get skipped. Every time."
- **Unity**：协作语言（"our codebase""we're colleagues"）。
- ⚠️ **Liking 绝不用于合规**——会制造谄媚，破坏诚实反馈。**Reciprocity** 几乎不用。

**伦理检验：** 如果用户完全理解这个技巧，它是否仍服务于用户的真实利益？

## 八、一个常被忽略的原则："形式要匹配失败类型"

第六、七章讲"怎么堵"，但**堵之前先分类**——同一种措辞能防住一类失败，却会让另一类**更糟**：

| 基线失败 | 该用的形式 | 会反效果的形式 |
|---|---|---|
| 明知规则、压力下仍违反 | 禁令 + 合理化表 + 红旗 | 软性建议（"尽量…""考虑…"） |
| 遵守了但**输出形状错**（prompt 臃肿、结论被埋、复述需求） | 正向配方/契约：直接规定输出**是什么**、分几部分、什么顺序 | 禁令列表（"别复述""绝不叙述"） |
| **漏掉**本应产出的元素 | 结构化：模板里设 REQUIRED 字段/槽位 | 模板旁的散文提醒 |
| 行为应随条件变化 | 挂在可观测谓词上的条件句（"若 brief 存在则引用它"） | 无条件规则 + 一堆例外条款 |

> 实测：对"输出形状错"的问题用禁令，反而比不给指引还糟。**禁令留了谈判空间（"别 X，除非…"）；配方没得谈——要么符合规定形状，要么不符合。** 且"除非…"的细微例外会重新打开谈判，把稳定的配方变回噪声。

## 九、落地检查清单

**第 1 步 · 先看失败：**
- [ ] 在无 skill 情况下跑真实任务，逐字记录 agent 做错/做漏了什么

**第 2 步 · 元数据（触发）：**
- [ ] `name`：全小写字母/数字/连字符、无保留词（anthropic/claude）、≤64 字符 —— **硬约束，先过这关**
- [ ] `name`：动名词/动词优先、能一眼看懂做什么、不用 helper/utils 等空泛名
- [ ] `description`：第三人称、`Use when…` 开头
- [ ] `description`：只写触发条件，**不写工作流**
- [ ] `description`：铺满关键词/触发词/症状/错误信息（学官方 `pdf`/`docx`：穷举动作 + 铺口语词/扩展名 + `Do NOT use for…` 划边界）

**第 3 步 · 正文（可用）：**
- [ ] < 500 行；重内容拆文件，引用只一层深
- [ ] 术语统一、无时效信息、一个优秀示例胜过多语言堆砌
- [ ] 复杂任务给 checklist + 反馈闭环
- [ ] 自由度匹配任务脆弱性

**第 4–5 步 · 测试与迭代（可靠，纪律型 skill 必做）：**
- [ ] 先跑无 skill 基线（RED），逐字记录借口
- [ ] 措辞先做微测：含无指引对照组、每变体 5+ 次、人工读每个命中
- [ ] 3+ 压力叠加的场景，逼真实 A/B/C 选择
- [ ] 指引形式匹配失败类型（禁令 vs 配方 vs 结构化，见第八章）
- [ ] 每个新借口 → 规则否定 + 对照表 + 红旗 + description 症状
- [ ] 重测到"防弹"：最大压力下仍合规、且能引用 skill 章节
- [ ] 用 Haiku / Sonnet / Opus 都测一遍（不同模型对指引详略需求不同）

---

**一句话总结：** 写好一个 skill = 三关协同。**触发**靠 name + description **两个元数据一起做好**（name 先过硬约束、desc 只写"何时用"并铺满关键词）；**可用**靠正文简洁 + 渐进式披露 + 匹配自由度；**可靠**靠"给流程文档做 TDD"——先看 subagent 在多重压力下失败，再针对性堵每一个具体借口，并用权威/承诺/社会认同等说服原则把规则做成防弹。**别只盯着 description。** 换到 Cursor / Codex：可用与可靠这两关的原则通用，只有触发机制不同（Cursor 选对 rule 类型、Codex 放对目录，见第四章）。

---

## 参考来源

**机制文档（2026-07-07 联网核实）：**
- Anthropic 官方《Skill authoring best practices》：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Cursor Rules 官方文档：https://cursor.com/docs/context/rules
- AGENTS.md 开放标准：https://agents.md

**方法论：**
- Superpowers `writing-skills` skill 及其附属文档：`anthropic-best-practices.md`、`testing-skills-with-subagents.md`、`persuasion-principles.md`
- Cialdini, R. B. (2021). *Influence: The Psychology of Persuasion (New and Expanded).*
- Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025). *Call Me A Jerk: Persuading AI to Comply with Objectionable Requests.* University of Pennsylvania.（N=28,000，合规率 33% → 72%）

**社区爆火样本对照（2026-07-07 联网核实、可溯源）：**
- Claude Skill：`anthropics/skills`（官方 `pdf`/`docx`/`pptx`/`xlsx`）、`trailofbits/skills`（`rust-review`/`semgrep-rule-creator`/`property-based-testing`）、`lackeyjb/playwright-skill`、`chrisvoncsefalvay/claude-d3js-skill`（收录于 `travisvn/awesome-claude-skills`，约 14k star）
- Cursor Rules：`sanjeed5/awesome-cursor-rules-mdc`（~3.5k star，.mdc 格式）、`PatrickJS/awesome-cursorrules`（~40k star）
- AGENTS.md：`openai/agents.md`（标准官方仓库自身）、`trailofbits/skills` 根 AGENTS.md
