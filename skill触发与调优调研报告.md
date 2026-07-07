# Skill 触发与调优调研报告

> 面向对象：Claude Code / Claude API 的 Agent Skills。本报告聚焦「如何让 skill 更好地被触发」与「如何系统性调优 / 反扑（压力测试）」，结论均来自 Anthropic 官方最佳实践、Superpowers 的 `writing-skills` 方法论，以及本地已有 skill 的对照分析。
>
> 调研日期：2026-07-07

## 一、触发机制：先搞清 Claude 是"怎么"选中 skill 的

理解调优的前提是理解机制：

1. **启动时只加载元数据**。所有 skill 的 `name` + `description` 会被预注入系统提示词，SKILL.md 正文**不加载**。
2. **正文按需读取**。只有当 Claude 判断某个 skill 相关时，才去读 SKILL.md；引用的其他文件更晚才读（渐进式披露 / progressive disclosure）。
3. **选择完全依赖 description**。在可能上百个 skill 中，Claude 靠 `description` 一句话决定"现在要不要读这个 skill"。

> **核心推论：触发好不好，90% 取决于 `description`，而不是正文写得多好。** 正文再完美，description 匹配不上就永远不会被读到。

## 二、触发调优：description 是唯一杠杆

### 2.1 黄金法则：描述"何时用"，不描述"做什么"

这是官方与 Superpowers **共同强调、且经实测验证**的第一原则：

- ✅ `Use when...` 开头，只写**触发条件、症状、场景、关键词**
- ❌ **绝不**在 description 里总结 skill 的工作流 / 步骤

**为什么（实测教训）：** Superpowers 记录过一个真实回归——某 skill 的 description 写成"code review between tasks"，结果 Claude **照着 description 只做了一次 review**，而正文流程图明确要求**两次**。把 description 改成纯触发条件（"Use when executing implementation plans with independent tasks"）后，Claude 才正确读正文、走了两步流程。

> **陷阱本质：description 里写工作流，会制造一条 Claude 会走的捷径，导致它跳过正文。**

### 2.2 description 写作清单

| 维度 | 做法 |
|---|---|
| **人称** | 必须第三人称。description 被注入系统提示词，第一/第二人称（"I can help…"/"You can use…"）会破坏选择 |
| **开头** | 以 `Use when…` 起手，聚焦触发条件 |
| **具体性** | 写清具体触发词、错误信息、症状、文件类型、场景；避免 "helps with documents" 这类空话 |
| **关键词覆盖** | 铺满用户/Agent 会搜的词：错误信息（"race condition"、"ENOTEMPTY"）、症状（"flaky"、"hanging"）、同义词（"timeout/hang/freeze"）、工具名、命令 |
| **技术无关 vs 技术相关** | 描述**问题**（竞态、行为不一致）而非语言特定症状（setTimeout/sleep）。除非 skill 本身绑定某技术——那就把技术显式写进触发条件 |
| **长度** | 上限 1024 字符；能压到 500 以内更好 |

### 2.3 正反对照（含本地 skill 点评）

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

**本地 skill 的实测点评：**

- `workload-score-summary` — ✅ **优秀范本**：场景描述具体 + 明确列出"触发词：工作量统计、积分统计、按人员汇总得分…"。这种把用户可能的原话直接列进去的做法，极大提升召回。
- `360-sso-login` — ⚠️ **偏弱**："当用户需要实现360内网登录时使用" 触发面太窄。用户很可能说"接入SSO""内网单点登录""统一认证"，都命中不了。建议补触发词：`触发词：SSO、单点登录、内网登录、统一认证、360登录、OAuth内网接入`。

### 2.4 命名（name）也影响可发现性

- 用**动名词（-ing）/ 动词优先**、主动语态：`creating-skills` 优于 `skill-creation`；`condition-based-waiting` 优于 `async-test-helpers`。
- 避免 `Helper`/`Utils`/`Tools`/`Data` 这类空泛名。
- 仅限字母、数字、连字符，无括号/特殊字符。

## 三、正文调优：被读到之后怎么写才有用

触发只是第一步，读进来后要"用得对、用得省"。

### 3.1 简洁至上——上下文是公共资源

- **默认假设：Claude 已经很聪明。** 每段话都自问三连：它真需要这解释吗？能假设它已知吗？这段话值它的 token 吗？
- 别解释 PDF 是什么、库怎么装这类常识。
- 正文控制在 **500 行以内**；超了就拆分到独立文件。

### 3.2 渐进式披露（Progressive Disclosure）

- SKILL.md 当"目录 / 总览"，重内容（API 文档、大量示例、脚本）放独立文件，按需加载，**未读不耗 token**。
- **引用只允许一层深**。`SKILL.md → advanced.md → details.md` 是反模式：Claude 可能 `head -100` 预览深层文件导致信息残缺。所有引用文件都从 SKILL.md 直接链出。
- 超过 100 行的参考文件顶部放**目录**，保证部分预览时也能看到全貌。

### 3.3 匹配"自由度"到任务脆弱性

| 自由度 | 何时用 | 形式 |
|---|---|---|
| **高** | 多种解法都行、依赖上下文 | 文字化步骤指引 |
| **中** | 有偏好模式、允许变化 | 带参数的伪代码/脚本模板 |
| **低** | 操作脆弱、必须一致、顺序严格 | 精确脚本 + "不要改这条命令" |

类比：悬崖窄桥给精确护栏（低自由度），开阔平原给大方向（高自由度）。

### 3.4 工作流 + 反馈闭环

- 复杂任务拆成清晰有序步骤；给可勾选的 checklist 让 Claude 抄进回复里逐项打勾。
- **反馈闭环**（跑校验器 → 修错 → 重跑）显著提升质量；无脚本时，"校验器"可以是一份 STYLE_GUIDE.md，靠 Claude 读+比对完成。
- 避免时效信息（"2025年8月前用旧API"）；历史内容塞进 `<details>` 的 "Old patterns" 折叠区。术语全程统一。

## 四、"反扑" = 用 subagent 做压力测试（RED-GREEN-REFACTOR）

"反扑 skill 如何做好"，对应的正是 Superpowers 的**核心方法论：写 skill 就是给流程文档做 TDD**。铁律：

> **没有先看到 Agent 失败，就不要写 skill（NO SKILL WITHOUT A FAILING TEST FIRST）。** 新建和修改都适用。

### 4.1 三阶段循环

| 阶段 | 做什么 | 判据 |
|---|---|---|
| **RED（基线）** | 派 subagent 在**没有** skill 的情况下跑真实压力场景，逐字记录它的选择和"借口" | 看着它失败，拿到真实的合理化说辞 |
| **GREEN（最小实现）** | 只针对基线里观察到的**具体失败**写 skill，不为假想情况加料；带 skill 重跑 | Agent 现在遵守了 |
| **REFACTOR（堵漏）** | Agent 又找到新借口？加针对性反驳，更新合理化对照表/红旗清单，重测直到"防弹" | 无新借口出现 |

### 4.2 压力场景怎么写（反扑的关键）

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

### 4.3 堵漏四件套（每个新借口都要堵）

1. **规则里显式否定具体绕过**：不是"写代码前先测"，而是"写了就删，重来。**无例外**：不许留作参考、不许边写测试边'改造'、不许看它、删就是删。"
2. **加进合理化对照表**（Excuse → Reality）。
3. **加进红旗清单**（让 Claude 自查："我正打算违规了"）。
4. **更新 description**，加入"即将违规的症状"。

### 4.4 元测试（GREEN 老是不过时）

当 Agent 读了 skill 还选错，直接问它："这个 skill 该怎么改写，才能让 A 成为唯一可接受的答案？" 三类回答对应三种修法：
- "skill 本来就清楚，是我选择无视了" → 不是文档问题，补基础原则（"违反字面就是违反精神"）。
- "skill 应该写 X" → 文档问题，把它的建议原样加进去。
- "我没看到 Y 段" → 组织问题，把关键点前置、加粗。

### 4.5 措辞微测（在跑完整场景前先验证）

完整压力场景是最终关卡，但慢且贵。措辞本身先做微测：

1. **每次一个全新上下文样本**（裸 API 调用或单次 subagent）。系统提示 = 指引将来所处的真实上下文（完整 skill / prompt 模板，不是孤立的指引）；用户消息 = 一个诱发失败的任务。
2. **一定要含无指引对照组**。对照组都不出现该失败，就没什么可修的——停手，别写指引。
3. **每变体 5+ 次**。单样本会骗人。
4. **人工读每一个命中**。模板回声、被引用的反例会伪装成命中，纯自动计数会同时高估失败和成功。
5. **方差是指标**。指引生效时，多次重复会收敛到同一形状；5 次给 5 种解读 = 措辞没约束住。

## 五、说服力原则：让"防弹"有心理学依据

实证（Meincke et al. 2025，N=28,000）：说服技巧让 LLM 合规率从 **33% → 72%**（p < .001）。按 skill 类型选用，别七个全上：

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

## 六、一个常被忽略的原则："形式要匹配失败类型"

写规则前先给基线失败**分类**——同一种措辞能防住一类失败，却会让另一类**更糟**：

| 基线失败 | 该用的形式 | 会反效果的形式 |
|---|---|---|
| 明知规则、压力下仍违反 | 禁令 + 合理化表 + 红旗 | 软性建议（"尽量…""考虑…"） |
| 遵守了但**输出形状错**（prompt 臃肿、结论被埋、复述需求） | 正向配方/契约：直接规定输出**是什么**、分几部分、什么顺序 | 禁令列表（"别复述""绝不叙述"） |
| **漏掉**本应产出的元素 | 结构化：模板里设 REQUIRED 字段/槽位 | 模板旁的散文提醒 |
| 行为应随条件变化 | 挂在可观测谓词上的条件句（"若 brief 存在则引用它"） | 无条件规则 + 一堆例外条款 |

> 实测：对"输出形状错"的问题用禁令，反而比不给指引还糟。**禁令留了谈判空间（"别 X，除非…"）；配方没得谈——要么符合规定形状，要么不符合。** 且"除非…"的细微例外会重新打开谈判，把稳定的配方变回噪声。

## 七、落地检查清单

**触发（最优先）：**
- [ ] description 第三人称、`Use when…` 开头
- [ ] 只写触发条件，**不写工作流**
- [ ] 铺满关键词/触发词/症状/错误信息（本地 `workload-score-summary` 是好榜样）
- [ ] name 用动名词、主动语态、无空泛词

**正文：**
- [ ] < 500 行；重内容拆文件，引用只一层深
- [ ] 术语统一、无时效信息、一个优秀示例胜过多语言堆砌
- [ ] 复杂任务给 checklist + 反馈闭环
- [ ] 自由度匹配任务脆弱性

**反扑/测试（纪律型 skill 必做）：**
- [ ] 先跑无 skill 基线（RED），逐字记录借口
- [ ] 措辞先做微测：含无指引对照组、每变体 5+ 次、人工读每个命中
- [ ] 3+ 压力叠加的场景，逼真实 A/B/C 选择
- [ ] 每个新借口 → 规则否定 + 对照表 + 红旗 + description 症状
- [ ] 重测到"防弹"：最大压力下仍合规、且能引用 skill 章节
- [ ] 用 Haiku / Sonnet / Opus 都测一遍（不同模型对指引详略需求不同）

---

**一句话总结：** 触发靠 `description` 只写"何时用"、铺满关键词；正文靠简洁 + 渐进式披露 + 匹配自由度；反扑靠"给流程文档做 TDD"——先看 subagent 在多重压力下失败，再针对性堵每一个具体借口，并用权威/承诺/社会认同等说服原则把规则做成防弹。

---

## 参考来源

- Anthropic 官方《Skill authoring best practices》（platform.claude.com/docs — Agent Skills）
- Superpowers `writing-skills` skill 及其附属文档：
  - `anthropic-best-practices.md`
  - `testing-skills-with-subagents.md`
  - `persuasion-principles.md`
- Cialdini, R. B. (2021). *Influence: The Psychology of Persuasion (New and Expanded).*
- Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025). *Call Me A Jerk: Persuading AI to Comply with Objectionable Requests.* University of Pennsylvania.（N=28,000，合规率 33% → 72%）
- 本地 skill 对照样本：`workload-score-summary`、`360-sso-login`、`antd`
