---
name: Writing-Skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
---

> 来源：Superpowers 插件 `writing-skills` skill 主文档 `SKILL.md`
> 翻译日期：2026-07-07
> 说明：本文为英文原文的完整中文翻译。frontmatter 保留英文原样（它是实际生效的元数据）。关键术语（skill、TDD、RED-GREEN-REFACTOR、SDO 等）保留英文以便对照。原文见同目录 `writing-skills.SKILL.md`。

# 编写 Skill（Writing Skills）

## 概述

**编写 skill 就是把测试驱动开发（TDD）应用到流程文档上。**

**个人 skill 存放在你运行时的 skills 目录中。**

你编写测试用例（用 subagent 跑压力场景），看着它们失败（基线行为），写 skill（文档），看着测试通过（agent 合规），然后重构（封堵漏洞）。

**核心原则：** 如果你没在没有 skill 的情况下看着 agent 失败，你就不知道这个 skill 教的东西对不对。

**必备背景：** 使用本 skill 前你必须理解 superpowers:test-driven-development。那个 skill 定义了根本的 RED-GREEN-REFACTOR 循环。本 skill 把 TDD 改造应用于文档。

**官方指引：** Anthropic 关于 skill 编写的官方最佳实践，见 anthropic-best-practices.md。该文档提供了额外的模式和准则，补充本 skill 中以 TDD 为中心的方法。

## 什么是 Skill？

**skill** 是对已被验证的技术、模式或工具的参考指南。skill 帮助未来的 agent 找到并应用有效的方法。

**skill 是：** 可复用的技术、模式、工具、参考指南

**skill 不是：** 关于你某一次如何解决某问题的叙事

## Skill 的 TDD 映射

| TDD 概念 | Skill 创建 |
|-------------|----------------|
| **测试用例** | 用 subagent 的压力场景 |
| **生产代码** | skill 文档（SKILL.md） |
| **测试失败（RED）** | 没有 skill 时 agent 违反规则（基线） |
| **测试通过（GREEN）** | 有 skill 时 agent 合规 |
| **重构** | 在保持合规的同时封堵漏洞 |
| **先写测试** | 写 skill 之前先跑基线场景 |
| **看着它失败** | 记录 agent 使用的确切合理化说辞 |
| **最小代码** | 写针对这些具体违规的 skill |
| **看着它通过** | 验证 agent 现在合规 |
| **重构循环** | 找到新合理化 → 封堵 → 重新验证 |

整个 skill 创建流程都遵循 RED-GREEN-REFACTOR。

## 何时创建 Skill

**在以下情况创建：**
- 这个技术对你来说不是一眼就显而易见的
- 你会在多个项目中再次引用它
- 模式适用面广（不是项目专用）
- 别人也会受益

**不要为以下情况创建：**
- 一次性方案
- 别处已有充分文档的标准实践
- 项目专用约定（放进你的 instructions 文件）
- 机械性约束（如果能用正则/校验强制执行，就自动化它——文档留给需要判断的场合）

## Skill 类型

### 技术型（Technique）
带步骤的具体方法（condition-based-waiting、root-cause-tracing）

### 模式型（Pattern）
思考问题的方式（flatten-with-flags、test-invariants）

### 参考型（Reference）
API 文档、语法指南、工具文档（office docs）

## 目录结构

```
skills/
  skill-name/
    SKILL.md              # 主参考（必需）
    supporting-file.*     # 仅在需要时
```

**扁平命名空间**——所有 skill 在一个可搜索的命名空间里

**为以下内容单独建文件：**
1. **重量级参考**（100+ 行）——API 文档、完整语法
2. **可复用工具**——脚本、实用程序、模板

**内联保留：**
- 原则与概念
- 代码模式（< 50 行）
- 其他一切

## SKILL.md 结构

**Frontmatter（YAML）：**
- 两个必需字段：`name` 和 `description`（所有支持的字段见 [agentskills.io/specification](https://agentskills.io/specification)）
- 总计最多 1024 字符
- `name`：只用字母、数字、连字符（无括号、无特殊字符）
- `description`：第三人称，只描述**何时使用**（不是做什么）
  - 以 "Use when..." 开头，聚焦触发条件
  - 包含具体症状、情境、上下文
  - **绝不总结 skill 的流程或工作流**（原因见 SDO 一节）
  - 尽量控制在 500 字符以内

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [具体触发条件和症状]
---

# Skill Name

## Overview
这是什么？用 1-2 句话讲核心原则。

## When to Use
[如果决策不显而易见，放一个小的内联流程图]

带**症状**和用例的项目符号列表
何时**不**使用

## Core Pattern (技术型/模式型)
改前/改后代码对比

## Quick Reference
供快速扫读的表格或要点

## Implementation
简单模式内联代码
重量级参考或可复用工具链接到文件

## Common Mistakes
出什么错 + 修法

## Real-World Impact (可选)
具体成果
```

## Skill 发现优化（SDO, Skill Discovery Optimization）

**对发现至关重要：** 未来的 agent 需要能**找到**你的 skill

### 1. 丰富的 description 字段

**用途：** 你的 agent 读 description 来决定某个任务要加载哪些 skill。让它回答："我现在该读这个 skill 吗？"

**格式：** 以 "Use when..." 开头，聚焦触发条件

**关键：description = 何时使用，而非 skill 做什么**

description 应当**只**描述触发条件。不要在 description 里总结 skill 的流程或工作流。

**为什么重要：** 测试揭示，当 description 总结了 skill 的工作流时，agent 可能**照 description 行事，而不去读完整的 skill 内容**。一个写着 "code review between tasks" 的 description，导致 agent 只做了一次审查，尽管 skill 的流程图清楚地展示了两次审查（先规格合规、后代码质量）。

当 description 被改成只写 "Use when executing implementation plans with independent tasks"（无工作流总结）时，agent 就正确地读了流程图并遵循了两阶段审查流程。

**陷阱：** 总结工作流的 description 会制造一条 agent 会走的捷径。skill 正文就成了被跳过的文档。

```yaml
# ❌ 坏：总结了工作流——agent 可能照它行事而不读 skill
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ 坏：流程细节太多
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ 好：只有触发条件，无工作流总结
description: Use when executing implementation plans with independent tasks in the current session

# ✅ 好：只有触发条件
description: Use when implementing any feature or bugfix, before writing implementation code
```

**内容：**
- 用具体的触发条件、症状、情境来标示这个 skill 何时适用
- 描述**问题**（竞态、行为不一致）而非**语言特定症状**（setTimeout、sleep）
- 除非 skill 本身就是技术专用，否则触发条件保持技术无关
- 如果 skill 是技术专用的，在触发条件里把这一点写明
- 用第三人称书写（会注入系统提示词）
- **绝不总结 skill 的流程或工作流**

```yaml
# ❌ 坏：太抽象、含糊、没写何时用
description: For async testing

# ❌ 坏：第一人称
description: I can help you with async tests when they're flaky

# ❌ 坏：提到了技术但 skill 并非该技术专用
description: Use when tests use setTimeout/sleep and are flaky

# ✅ 好：以 "Use when" 开头，描述问题，无工作流
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ 好：技术专用 skill，触发条件写明技术
description: Use when using React Router and handling authentication redirects
```

### 2. 关键词覆盖

用 agent 会去搜的词：
- 错误信息："Hook timed out"、"ENOTEMPTY"、"race condition"
- 症状："flaky"、"hanging"、"zombie"、"pollution"
- 同义词："timeout/hang/freeze"、"cleanup/teardown/afterEach"
- 工具：真实的命令、库名、文件类型

### 3. 描述性命名

**用主动语态、动词优先：**
- ✅ `creating-skills` 而非 `skill-creation`
- ✅ `condition-based-waiting` 而非 `async-test-helpers`

### 4. Token 效率（关键）

**问题：** getting-started 和被频繁引用的 skill 会加载进**每一次**对话。每个 token 都算数。

**目标字数：**
- getting-started 工作流：每个 < 150 词
- 频繁加载的 skill：总计 < 200 词
- 其他 skill：< 500 词（仍要简洁）

**技巧：**

**把细节移到工具帮助里：**
```bash
# ❌ 坏：在 SKILL.md 里记录所有 flag
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ 好：引用 --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**使用交叉引用：**
```markdown
# ❌ 坏：重复工作流细节
When searching, dispatch subagent with template...
[20 行重复指令]

# ✅ 好：引用其他 skill
Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

**压缩示例：**
```markdown
# ❌ 坏：啰嗦示例（42 词）
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[Dispatch subagent with search query: "React Router authentication error handling 401"]

# ✅ 好：极简示例（20 词）
Partner: "How did we handle auth errors in React Router?"
You: Searching...
[Dispatch subagent → synthesis]
```

**消除冗余：**
- 别重复交叉引用的 skill 里已有的内容
- 别解释从命令就能看出的东西
- 别放同一模式的多个示例

**验证：**
```bash
wc -w skills/path/SKILL.md
# getting-started 工作流：目标每个 < 150
# 其他频繁加载的：目标总计 < 200
```

**按你**做什么**或核心洞见命名：**
- ✅ `condition-based-waiting` > `async-test-helpers`
- ✅ `using-skills` 而非 `skill-usage`
- ✅ `flatten-with-flags` > `data-structure-refactoring`
- ✅ `root-cause-tracing` > `debugging-techniques`

**动名词（-ing）很适合流程：**
- `creating-skills`、`testing-skills`、`debugging-with-logs`
- 主动，描述你正在采取的动作

### 5. 交叉引用其他 skill

**编写引用其他 skill 的文档时：**

只用 skill 名，配上显式的要求标记：
- ✅ 好：`**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
- ✅ 好：`**REQUIRED BACKGROUND:** You MUST understand superpowers:systematic-debugging`
- ❌ 坏：`See skills/testing/test-driven-development`（不清楚是否必需）
- ❌ 坏：`@skills/testing/test-driven-development/SKILL.md`（会强制加载、烧掉上下文）

**为什么不用 @ 链接：** `@` 语法会立即强制加载文件，在你需要之前就消耗 200k+ 上下文。

## 流程图的使用

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

**只在以下情况用流程图：**
- 非显而易见的决策点
- 你可能过早停止的流程循环
- "何时用 A vs B" 的决策

**绝不为以下用流程图：**
- 参考材料 → 用表格、列表
- 代码示例 → 用 markdown 代码块
- 线性指令 → 用编号列表
- 无语义的标签（step1、helper2）

graphviz 风格规则见本目录的 `graphviz-conventions.dot`。

**向你的搭档可视化：** 用本目录的 `render-graphs.js` 把 skill 的流程图渲染成 SVG：
```bash
./render-graphs.js ../some-skill           # 每个图单独渲染
./render-graphs.js ../some-skill --combine # 所有图合到一个 SVG
```

## 代码示例

**一个优秀示例胜过多个平庸示例**

选择最相关的语言：
- 测试技术 → TypeScript/JavaScript
- 系统调试 → Shell/Python
- 数据处理 → Python

**好示例：**
- 完整且可运行
- 注释良好，解释**为什么**
- 来自真实场景
- 清晰展示模式
- 可直接改用（不是通用模板）

**不要：**
- 用 5+ 种语言实现
- 造填空式模板
- 写生造的示例

你很擅长移植——一个好示例就够了。

## 文件组织

### 自包含 skill
```
defense-in-depth/
  SKILL.md    # 一切内联
```
何时：所有内容都装得下，不需要重量级参考

### 带可复用工具的 skill
```
condition-based-waiting/
  SKILL.md    # 总览 + 模式
  example.ts  # 可改用的工作辅助代码
```
何时：工具是可复用的代码，而非仅是叙事

### 带重量级参考的 skill
```
pptx/
  SKILL.md       # 总览 + 工作流
  pptxgenjs.md   # 600 行 API 参考
  ooxml.md       # 500 行 XML 结构
  scripts/       # 可执行工具
```
何时：参考材料太大，无法内联

## 铁律（与 TDD 相同）

```
没有先写失败的测试，就没有 skill
```

这适用于**新 skill** 也适用于对**已有 skill 的编辑**。

先写 skill 再测试？删掉它。重新开始。
不测试就编辑 skill？同样是违规。

**没有例外：**
- 不为"简单新增"破例
- 不为"只是加一节"破例
- 不为"文档更新"破例
- 别把未测试的改动留作"参考"
- 别在跑测试时"改造"它
- 删就是删

**必备背景：** superpowers:test-driven-development skill 解释了为什么这重要。同样的原则适用于文档。

## 测试所有类型的 Skill

不同类型的 skill 需要不同的测试方法：

### 纪律强制型 skill（规则/要求）

**例子：** TDD、verification-before-completion、designing-before-coding

**测试方式：**
- 学术性提问：他们理解规则吗？
- 压力场景：他们在压力下合规吗？
- 多重压力叠加：时间 + 沉没成本 + 疲惫
- 识别合理化说辞并加显式反驳

**成功判据：** agent 在最大压力下遵守规则

### 技术型 skill（how-to 指南）

**例子：** condition-based-waiting、root-cause-tracing、defensive-programming

**测试方式：**
- 应用场景：他们能正确应用技术吗？
- 变体场景：他们能处理边界情况吗？
- 缺信息测试：指令有没有缺口？

**成功判据：** agent 成功把技术应用到新场景

### 模式型 skill（心智模型）

**例子：** reducing-complexity、information-hiding 概念

**测试方式：**
- 识别场景：他们能认出模式何时适用吗？
- 应用场景：他们能用这个心智模型吗？
- 反例：他们知道何时**不**该应用吗？

**成功判据：** agent 正确识别何时/如何应用模式

### 参考型 skill（文档/API）

**例子：** API 文档、命令参考、库指南

**测试方式：**
- 检索场景：他们能找到正确信息吗？
- 应用场景：他们能正确使用找到的东西吗？
- 缺口测试：常见用例覆盖了吗？

**成功判据：** agent 找到并正确应用参考信息

## 跳过测试的常见合理化

| 借口 | 现实 |
|--------|---------|
| "skill 明显很清楚" | 对你清楚 ≠ 对其他 agent 清楚。测它。 |
| "它只是个参考" | 参考也会有缺口、有不清楚的地方。测检索。 |
| "测试是多此一举" | 未测试的 skill 有问题。总是如此。15 分钟测试省下数小时。 |
| "有问题我再测" | 有问题 = agent 用不了这个 skill。部署前就测。 |
| "测试太繁琐" | 测试比在生产中调试坏 skill 省事。 |
| "我确信它没问题" | 过度自信保证会出问题。照样测。 |
| "学术性审查就够了" | 读 ≠ 用。测应用场景。 |
| "没时间测" | 部署未测试的 skill 会浪费更多时间去修。 |

**所有这些都意味着：部署前先测。没有例外。**

## 让形式匹配失败类型

写指引之前，先给基线失败分类。能给某类失败"防弹"的形式，用到另一类失败上会明显起反效果。

| 基线失败 | 正确的形式 | 错误的形式 |
|---|---|---|
| 压力下跳过/违反规则（明知故犯） | 禁令 + 合理化对照表 + 红旗（见下方"防弹化"） | 软性指引（"prefer..."、"consider..."） |
| 遵守了，但输出形状错（prompt 臃肿、结论被埋、复述规格） | 正向配方或契约：说明输出**是什么**——它的组成部分、按什么顺序 | 禁令列表（"别复述"、"绝不叙述"） |
| 从他们本已产出的东西里漏掉某个必需元素 | 结构化：在他们要填的模板里设 REQUIRED 字段或槽位 | 模板旁的散文式提醒 |
| 行为应当依赖某个条件 | 挂在可观测谓词上的条件句（"如果 brief 存在，就引用它"） | 无条件规则 + 例外条款 |

**为什么禁令对"形状问题"起反效果：** 在竞争性激励下（"让 prompt 自包含"），agent 会和"别 X"讨价还价。在关于 dispatch-prompt 指引的正面对比措辞测试中，禁令组产出的不想要内容明显多于配方组（分布完全分离），甚至比无指引对照组还差——请对你自己的情况做微测而非假设，但绝不要默认伸手去用禁令。配方不给谈判空间：输出要么匹配规定形状，要么不匹配。

**无论你选哪种形式，都遵守这些规则：**
- **不加细微例外条款。** "Don't X unless it matters" 会重新打开谈判——在同样的措辞测试中，给一个成功的配方追加单个细微例外条款，就让它从稳定退化成噪声。把真正的例外表达成挂在可观测谓词上的独立条件句。
- **例外条款不会限定范围。** "This limit doesn't apply to code blocks"（此限制不适用于代码块）仍会抑制代码块。如果输出的一部分必须豁免，就重构使规则触及不到它。

## 让 Skill 抵抗合理化（防弹化）

强制纪律的 skill（如 TDD）需要抵抗合理化。agent 很聪明，会在压力下找漏洞。

**范围：** 这套工具针对**纪律失败**——一个明知规则却在压力下跳过的 agent。对于形状错误或元素遗漏的输出，基于禁令的防弹化会起反效果；请改用"让形式匹配失败类型"里的形式。

**心理学说明：** 理解说服技巧**为什么**有效，有助于你系统地应用它。研究基础见 persuasion-principles.md（Cialdini, 2021；Meincke 等人, 2025），涉及权威、承诺、稀缺、社会认同、Unity 原则。

### 显式封堵每个漏洞

不要只陈述规则——要禁止具体的绕过手段：

**坏：**
```markdown
Write code before test? Delete it.
```

**好：**
```markdown
Write code before test? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete
```

### 应对"精神 vs 字面"的争论

早早加上基础原则：

```markdown
**违反规则的字面就是违反规则的精神。**
```

这从根上切断了整整一类"我遵循的是精神"的合理化。

### 建立合理化对照表

从基线测试中捕获合理化说辞（见下方测试一节）。agent 说的每个借口都进表：

```markdown
| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
```

### 创建红旗清单

让 agent 在合理化时容易自查：

```markdown
## Red Flags - STOP and Start Over

- Code before test
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
```

### 用违规症状更新 SDO

在 description 里加：你**即将**违反规则时的症状：

```yaml
description: use when implementing any feature or bugfix, before writing implementation code
```

## Skill 版的 RED-GREEN-REFACTOR

遵循 TDD 循环：

### RED：写失败的测试（基线）

在**没有** skill 的情况下用 subagent 跑压力场景。记录确切行为：
- 他们做了什么选择？
- 用了什么合理化说辞（逐字）？
- 哪些压力触发了违规？

这就是"看着测试失败"——你必须先看到 agent 天然会怎么做，才能写 skill。

### GREEN：写最小 skill

写针对这些具体合理化说辞的 skill。别为假想情况加额外内容。

带 skill 跑同样场景。agent 现在应该合规。

### REFACTOR：封堵漏洞

agent 找到新合理化？加显式反驳。重测直到防弹。

### 在完整场景前先微测措辞

完整的压力场景运行是最终关卡，但每次迭代都慢且贵。先用微测验证措辞本身：

1. **每次调用一个全新上下文样本**——一次裸 API 调用，或一个单次 subagent（如果你没有 API 访问）。系统提示 = 该指引将来所处的真实上下文（完整的 skill 或 prompt 模板，而非孤立的指引）；用户消息 = 一个诱发失败的任务。
2. **一定要包含无指引对照组。** 如果对照组都不出现该失败，就没什么可修的——停手，别写这条指引。
3. **每个变体 5+ 次。** 单样本会骗人。
4. **人工阅读每一个被标记的命中。** 你可以用程序打分，但模板回声和被引用的反例会伪装成命中；仅靠自动计数会同时高估失败和成功。
5. **方差是一项指标。** 指引生效时，多次重复会收敛到同一形状。5 次给出 5 种不同解读，说明措辞没约束住——先收紧形式再加字。

微测验证的是措辞；对纪律型 skill，它不能替代压力场景。

**测试方法论：** 完整的测试方法论见 [testing-skills-with-subagents.md](testing-skills-with-subagents.md)：
- 如何写压力场景
- 压力类型（时间、沉没成本、权威、疲惫）
- 系统性封堵漏洞
- 元测试技巧

## 反模式

### ❌ 叙事式示例
"在 2025-10-03 的会话中，我们发现空的 projectDir 导致了……"
**为什么坏：** 太具体，不可复用

### ❌ 多语言稀释
example-js.js、example-py.py、example-go.go
**为什么坏：** 质量平庸、维护负担

### ❌ 流程图里放代码
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**为什么坏：** 无法复制粘贴、难读

### ❌ 通用标签
helper1、helper2、step3、pattern4
**为什么坏：** 标签应有语义

## 停：进入下一个 Skill 之前

**写完任何 skill 后，你必须停下来，完成部署流程。**

**不要：**
- 批量创建多个 skill 而不逐一测试
- 在当前 skill 验证完成前就去做下一个
- 因为"批处理更高效"而跳过测试

**下面的部署检查清单对每一个 skill 都是强制的。**

部署未测试的 skill = 部署未测试的代码。这是对质量标准的违反。

## Skill 创建检查清单（TDD 改造版）

**重要：为下面每个清单项创建一个 todo。**

**RED 阶段——写失败的测试：**
- [ ] 创建压力场景（纪律型 skill 用 3+ 种叠加压力）
- [ ] 在没有 skill 时跑场景——逐字记录基线行为
- [ ] 识别合理化/失败中的模式

**GREEN 阶段——写最小 skill：**
- [ ] name 只用字母、数字、连字符（无括号/特殊字符）
- [ ] YAML frontmatter 含必需的 `name` 和 `description` 字段（最多 1024 字符；见[规范](https://agentskills.io/specification)）
- [ ] description 以 "Use when..." 开头，含具体触发条件/症状
- [ ] description 用第三人称
- [ ] 全文有供搜索的关键词（错误、症状、工具）
- [ ] 清晰的总览，含核心原则
- [ ] 针对 RED 中识别出的具体基线失败
- [ ] 指引形式匹配失败类型（见"让形式匹配失败类型"）
- [ ] 对行为塑造型指引：措辞已对无指引对照组做过微测（5+ 次，人工读每个命中）——纯参考型 skill 不适用
- [ ] 代码内联或链接到独立文件
- [ ] 一个优秀示例（非多语言）
- [ ] 带 skill 跑场景——验证 agent 现在合规

**REFACTOR 阶段——封堵漏洞：**
- [ ] 从测试中识别出**新的**合理化说辞
- [ ] 加显式反驳（如果是纪律型 skill）
- [ ] 从所有测试迭代中建立合理化对照表
- [ ] 创建红旗清单
- [ ] 重测直到防弹

**质量检查：**
- [ ] 仅在决策非显而易见时才用小流程图
- [ ] 快速参考表
- [ ] 常见错误一节
- [ ] 无叙事式讲故事
- [ ] 附属文件仅用于工具或重量级参考

**部署：**
- [ ] 把 skill 提交到 git 并推送到你的 fork（如已配置）
- [ ] 考虑通过 PR 回馈（如果广泛有用）

## 发现工作流

未来的 agent 如何找到你的 skill：

1. **遇到问题**（"测试很 flaky"）
2. **搜索 skill**（grep description，浏览分类）
3. **找到 SKILL**（description 匹配）
4. **扫读总览**（这相关吗？）
5. **读模式**（快速参考表）
6. **加载示例**（仅在实现时）

**为这个流程优化**——把可搜索的术语尽早、多次地放上去。

## 底线

**创建 skill 就是给流程文档做 TDD。**

同一条铁律：没有先写失败的测试就没有 skill。
同一个循环：RED（基线）→ GREEN（写 skill）→ REFACTOR（封堵漏洞）。
同样的收益：更好的质量、更少的意外、防弹的结果。

如果你对代码遵循 TDD，那就对 skill 也遵循它。这是同一套纪律应用到文档上。
