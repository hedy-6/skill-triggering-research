---
name: authoring-skills
description: >
  Use when the user wants to create, write, generate, author, scaffold, review,
  audit, optimize, improve, or fix a skill / SKILL.md — including phrasings like
  "生成一个 XX skill", "帮我写个 skill", "优化这个 skill", "review 我的 SKILL.md",
  "我的 skill 触发不了 / 不生效", or authoring rules / AGENTS.md conventions.
  Triggers on mentions of: SKILL.md, skill description, frontmatter, name/description
  字段, "触发不了", "不被选中", "写 skill 规范". Do NOT use for writing the *feature
  code* a skill wraps, or for general prompt engineering unrelated to skills.
---

# 编写 / 优化 skill 的标准流程

> 一个能被稳定触发、读进来能用对、（纪律型）压力下不被绕过的 skill = 三关协同：
> **触发**（name + description）→ **可用**（正文）→ **可靠**（仅纪律型需要）。
> 本 skill 让你写/改 skill 时开箱即用、少踩坑、产出稳定。

## 第 0 步：先判断这是哪条路径、哪种类型

**两条路径（先认路）：**
- **生成新 skill** → 从下面「生成骨架」起步。
- **优化现有 skill** → 直接跳到「优化：按清单静态自查」，逐条对照打分。

**三种类型（决定要不要做「可靠」这一关）：**

| 类型 | 特征 | 需要压测吗 |
|---|---|---|
| **参考型** | API 文档、语法表、清单——无可违反的规则 | ❌ 跳过，只要清晰 |
| **工具型** | 教一套操作/脚本流程，照做即可 | ❌ 一般不需要 |
| **纪律强制型** | 要求「先测再写」「必须验证」等，模型会在压力下找借口绕过 | ✅ 必须（见「可靠」） |

> 先说清楚你的 skill 属于哪种——**别给参考型做压测，也别漏掉纪律型的压测。**

---

## 第一关 · 触发：写好 name + description（两个都要）

一个 skill 能否被选中，**只由 name + description 决定，与正文写得多好无关**。

### name（先过硬约束，再谈风格）

**硬约束（违反 = 不合规甚至加载失败）：**
- 只含小写字母 / 数字 / 连字符；**不含 `claude` 或 `anthropic`**；无 XML 标签；≤ 64 字符。
- ❌ `claude-pdf-helper`（含保留词）、`PDF_Processing`（大写+下划线）、`helper`（空泛）

**风格：** 动名词 / 动词优先、一眼看懂做什么。
- ✅ `processing-pdfs`、`condition-based-waiting`

### description（触发的主力杠杆）

**黄金法则：只写「何时用」，绝不写「做什么 / 工作流」。**
> 在 description 里总结步骤，会制造一条捷径，让模型照着 description 做、**跳过正文**——这是最常见、最该避免的错误。

**填空骨架（照此写）：**
```yaml
description: >
  Use when 【触发条件：用户想做的每件事都列出来（穷举动作）+ 文件扩展名
  + 用户口语里的成品名 + 错误信息 / 症状 / 同义词】。
  Do NOT use for 【划边界：明确排除的场景，防误触发；
  若涉及相似域名/文件名等字面冲突，点名具体值而非只给语义标签】。
```

**写作清单：**
- [ ] 第三人称、`Use when…` 起手
- [ ] 穷举动作（读/合并/拆分/转换/OCR…），任说其一都能命中
- [ ] 铺关键词：扩展名（`.pdf`）、口语成品名（"report"/"memo"）、错误信息、症状、同义词
- [ ] 加 `Do NOT use for…` 主动划边界
- [ ] 描述**问题**而非语言特定症状（除非 skill 本就绑定某技术，则显式写出该技术）
- [ ] ≤ 1024 字符（能压到 500 更好），非空、无 XML 标签

**可直接抄的范本（官方 pdf/docx 风格）：**
```yaml
description: >
  Use when the user wants to do anything with PDF files — reading/extracting
  text or tables, merging, splitting, rotating, watermarking, filling forms,
  encrypting, or OCR on scanned PDFs. Triggers on any mention of a .pdf file
  or a request to produce one. Do NOT use for spreadsheets, Word docs, or
  Google Docs.
```

---

## 第二关 · 可用：正文怎么写才有用

假设模型已经很聪明——正文的敌人是**上下文预算**和**结构**。

**正文骨架（按需删减）：**
```markdown
# 【标题：做什么 / 核心洞见】

## 何时用 / 不适用      ← 与 description 的 Do NOT 保持一致

## 步骤 / 流程          ← 复杂任务拆成清晰有序步骤

## 检查清单            ← 给可勾选 checklist，让模型逐项打勾（可选）

## 参考 / 脚本          ← 大示例、API 文档、脚本拆到独立文件，本处只链接
```

**可用清单：**
- [ ] 正文 < 500 行；超了拆到独立文件
- [ ] 不解释常识（别讲「PDF 是什么」）；每句自问「值这些 token 吗」
- [ ] **渐进式披露**：SKILL.md 当索引，重内容拆独立文件按需加载；**引用只一层深**
- [ ] 超 100 行的参考文件顶部放目录
- [ ] **自由度匹配脆弱性**：脆弱/顺序严格 → 精确脚本 +「别改这条命令」；开放多解 → 大方向文字指引
- [ ] 术语统一；避免时效信息（「X 之前用旧 API」塞进折叠区）
- [ ] 一个优秀示例胜过多语言堆砌

---

## 第三关 · 可靠：仅「纪律强制型」需要（参考型/工具型跳过）

只有当 skill 含**会被压力绕过的规则**时才做这一关。

**核心铁律：没先看到 agent 在【无 skill】时失败，就不要写规则。**
> 不看基线，你写的是「你以为」要防的东西，而非「实际」要防的东西。

**流程（RED → GREEN → REFACTOR）：**
1. **RED**：派 subagent 在**没有** skill 时跑真实任务，逐字记录它的失败和「借口」。
2. **GREEN**：只针对观察到的**具体失败**写规则，不为假想加料；带 skill 重跑。
3. **REFACTOR**：又出新借口 → 针对性封堵，重测到「防弹」。

**压测怎么写：** 叠加 **3+ 种压力**逼真实 A/B/C 选择（时间/沉没成本/权威/疲惫/实用主义），不给逃避出口。单一压力扛得住，多重才暴露漏洞。

**每个新借口都堵（四件套）：**
- [ ] 规则里显式否定该绕过（"删就是删，无例外"）
- [ ] 加进「借口 → 现实」对照表
- [ ] 加进红旗自查清单（让模型自查「我正打算违规」）
- [ ] description 补上「即将违规的症状」

**形式要匹配失败类型（堵之前先分类）：**

| 基线失败 | 该用的形式 |
|---|---|
| 明知规则、压力下故意违反 | **禁令** + 借口对照表 + 红旗 |
| 遵守了但**输出形状错**（臃肿、结论被埋） | **正向配方**：直接规定输出是什么、分几部分、什么顺序 |
| **漏掉**该产出的元素 | **结构化模板**：设 REQUIRED 槽位 |
| 行为应随条件变化 | **条件句**挂在可观测谓词上（"若 brief 存在则引用它"） |

**措辞按类型选：** 纪律型用权威（YOU MUST / Never / Always / No exceptions）+ 承诺 + 社会认同；参考型只要清晰；**Liking 绝不用于合规**（会制造谄媚、破坏诚实反馈）。

---

## 优化：拿现有 skill 做静态自查

对一个现成 SKILL.md，逐条对照上面清单，输出下面的**三关评分报告**（不自动改，等确认）。

---

## 收尾：每次都输出「三关自查报告」

无论生成还是优化，**写完先按下面模板静态自查一遍**，交给用户确认后再动：

```
## Skill 三关自查报告

【类型判定】参考型 / 工具型 / 纪律强制型 → 是否需要「可靠」关

■ 触发（name + description）  评分：_/5
  - name 硬约束：✅/❌（问题：…）
  - name 风格：✅/⚠️
  - description 只写「何时用」、无工作流：✅/❌
  - 关键词/扩展名/口语词/Do NOT 边界：✅/⚠️（缺：…）

■ 可用（正文）  评分：_/5
  - <500 行、渐进式披露、引用一层深：✅/⚠️
  - 自由度匹配脆弱性：✅/⚠️
  - 术语统一 / 无时效信息：✅/⚠️

■ 可靠（仅纪律型）  评分：_/5 或 N/A
  - 是否先看失败：✅/❌
  - 3+ 压力压测、四件套封堵、形式匹配失败类型：✅/⚠️

【查漏补缺建议】
1. …（最该先改的）
2. …
```
