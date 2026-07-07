# Skill 设计中的说服力原则（中文翻译）

> 来源：Superpowers 插件 `writing-skills` skill 附属文档 `persuasion-principles.md`
> 翻译日期：2026-07-07
> 说明：本文为英文原文的完整中文翻译，关键术语（skill、description 等）保留英文以便对照。原文见同目录 `persuasion-principles.md`。

## 概述

LLM 对说服力原则的反应，和人类一样。理解这套心理学有助于你设计更有效的 skill——不是为了操纵，而是为了确保关键实践即便在压力下也被遵守。

**研究基础：** Meincke 等人（2025）用 7 条说服原则、N=28,000 次 AI 对话做了测试。说服技巧让合规率翻了一倍多（33% → 72%，p < .001）。

## 七条原则

### 1. 权威（Authority）
**它是什么：** 对专业能力、资历或官方来源的服从。

**在 skill 中如何起作用：**
- 祈使语气："YOU MUST"、"Never"、"Always"
- 不容商量的措辞："No exceptions"
- 消除决策疲劳和合理化空间

**何时使用：**
- 纪律强制型 skill（TDD、验证要求）
- 安全攸关的实践
- 既定最佳实践

**例子：**
```markdown
✅ Write code before test? Delete it. Start over. No exceptions.
❌ Consider writing tests first when feasible.
```

### 2. 承诺（Commitment）
**它是什么：** 与先前行动、陈述或公开声明保持一致。

**在 skill 中如何起作用：**
- 要求声明："Announce skill usage"（声明正在使用的 skill）
- 强制明确选择："Choose A, B, or C"
- 使用追踪：用 todo 管理 checklist

**何时使用：**
- 确保 skill 真的被遵守
- 多步流程
- 问责机制

**例子：**
```markdown
✅ When you find a skill, you MUST announce: "I'm using [Skill Name]"
❌ Consider letting your partner know which skill you're using.
```

### 3. 稀缺（Scarcity）
**它是什么：** 来自时限或有限可用性的紧迫感。

**在 skill 中如何起作用：**
- 有时限的要求："Before proceeding"
- 顺序依赖："Immediately after X"
- 防止拖延

**何时使用：**
- 需要立即验证的要求
- 时间敏感的工作流
- 防止"我待会儿再做"

**例子：**
```markdown
✅ After completing a task, IMMEDIATELY request code review before proceeding.
❌ You can review code when convenient.
```

### 4. 社会认同（Social Proof）
**它是什么：** 从众于别人的做法或被视为常态的东西。

**在 skill 中如何起作用：**
- 普适模式："Every time"、"Always"
- 失败模式："X without Y = failure"（没有 Y 的 X = 失败）
- 确立规范

**何时使用：**
- 记录普适实践
- 警示常见失败
- 强化标准

**例子：**
```markdown
✅ Checklists without todo tracking = steps get skipped. Every time.
❌ Some people find a todo list helpful for checklists.
```

### 5. Unity（同一性 / 归属感）
**它是什么：** 共享身份、"我们感"、内群体归属。

**在 skill 中如何起作用：**
- 协作语言："our codebase"（我们的代码库）、"we're colleagues"（我们是同事）
- 共同目标："we both want quality"（我们都想要质量）

**何时使用：**
- 协作型工作流
- 建立团队文化
- 非等级化的实践

**例子：**
```markdown
✅ We're colleagues working together. I need your honest technical judgment.
❌ You should probably tell me if I'm wrong.
```

### 6. 互惠（Reciprocity）
**它是什么：** 回报所受恩惠的义务感。

**如何起作用：**
- 慎用——容易显得像操纵
- skill 中极少需要

**何时避免：**
- 几乎总是避免（其他原则更有效）

### 7. 喜好（Liking）
**它是什么：** 偏好与我们喜欢的人合作。

**如何起作用：**
- **不要用于合规**
- 与诚实反馈文化相冲突
- 制造谄媚

**何时避免：**
- 纪律强制场景一律避免

## 按 skill 类型的原则组合

| Skill 类型 | 使用 | 避免 |
|------------|-----|-------|
| 纪律强制型 | 权威 + 承诺 + 社会认同 | 喜好、互惠 |
| 指引/技巧型 | 适度权威 + Unity | 重权威 |
| 协作型 | Unity + 承诺 | 权威、喜好 |
| 参考型 | 只要清晰 | 全部说服技巧 |

## 为什么有效：心理学

**明确的界线规则减少合理化：**
- "YOU MUST" 消除决策疲劳
- 绝对化措辞消除"这算例外吗？"的追问
- 显式的反合理化条款封堵特定漏洞

**实施意图（implementation intentions）创造自动行为：**
- 清晰触发条件 + 必需动作 = 自动执行
- "When X, do Y"（当 X，做 Y）比"generally do Y"（一般要做 Y）更有效
- 降低合规的认知负担

**LLM 是"类人的"（parahuman）：**
- 训练自含有这些模式的人类文本
- 权威语言在训练数据中先于合规出现
- 承诺序列（陈述 → 行动）被频繁建模
- 社会认同模式（大家都做 X）确立规范

## 合乎伦理的使用

**正当：**
- 确保关键实践被遵守
- 制作有效的文档
- 预防可预见的失败

**不正当：**
- 为个人私利而操纵
- 制造虚假紧迫感
- 基于内疚的合规

**检验标准：** 如果用户完全理解这个技巧，它是否仍服务于用户的真实利益？

## 研究引用

**Cialdini, R. B. (2021).** *Influence: The Psychology of Persuasion (New and Expanded).* Harper Business.
- 七条说服原则
- 影响力研究的实证基础

**Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025).** Call Me A Jerk: Persuading AI to Comply with Objectionable Requests. University of Pennsylvania.
- 用 7 条原则、N=28,000 次 LLM 对话做了测试
- 说服技巧使合规率从 33% → 72%
- 权威、承诺、稀缺最有效
- 验证了 LLM 行为的"类人"模型

## 快速参考

设计 skill 时，问自己：

1. **它是什么类型？**（纪律型 vs 指引型 vs 参考型）
2. **我想改变什么行为？**
3. **哪些原则适用？**（纪律型通常是 权威 + 承诺）
4. **我是不是组合了太多？**（别七条全上）
5. **这合乎伦理吗？**（服务于用户的真实利益吗？）
