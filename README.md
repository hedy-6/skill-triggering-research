# Skill 触发与调优 · 调研资料目录

本目录汇总了「如何让 AI 编码工具可靠地用上团队知识/流程」的指南、调研报告和权威原始资料（含中文翻译）。

调研日期：2026-07-07

> **从哪开始读：** 直接读 **`skill触发与调优调研报告.md`**——它是唯一主产出，以 Claude Skill 为主线，讲透"触发 / 可用 / 可靠"三关。其余文件是它引用的原始资料与翻译。

## 目录结构

```
skill-triggering-research/
├── README.md                                     ← 本文件（索引）
├── skill触发与调优调研报告.md                      ← ★ 主产出：Claude Skill 触发/可用/可靠三关
│
├── templates/                                    ← ★ 成品模板：给专业者的写前/写后指南 skill
│   ├── README.md                                 （怎么装、怎么用）
│   └── writing-skills-guide/SKILL.md             （复制进 skills 目录即用）
│
├── setup.md / rules.txt                          ← 落地：让 AI 自动装好这套规范
│
├── skill-authoring-best-practices.md             ← Anthropic 官方文档（英文原文）
├── skill-authoring-best-practices.zh-CN.md       ← 官方文档（中文翻译）
│
└── superpowers-writing-skills/                   ← Superpowers 的 writing-skills skill 及附属文档
    ├── writing-skills.SKILL.md                    （英文原文）
    ├── writing-skills.SKILL.zh-CN.md              （中文翻译）
    ├── testing-skills-with-subagents.md           （英文原文）
    ├── testing-skills-with-subagents.zh-CN.md     （中文翻译）
    ├── persuasion-principles.md                   （英文原文）
    ├── persuasion-principles.zh-CN.md             （中文翻译）
    └── anthropic-best-practices.md                （英文原文，内容同官方文档，未单独翻译）
```

## 各文件说明

### 主产出：调研报告
- **skill触发与调优调研报告.md** — 唯一主产出。以 Claude Skill 为主线，讲透"触发（第二、三章）/ 可用（第四章）/ 可靠（第五~七章）"三关，并补**评测驱动**（第八章）。全程用**社区爆火 skill 真实样本**佐证，含落地检查清单。**先读这份。**

### 成品模板：给专业者的写前/写后指南 skill
- **templates/writing-skills-guide/SKILL.md** — 可直接安装的 skill。装进 AI 工具后，说"生成 / 优化 / 调试一个 XX skill"即按**写前→写后**两阶段引导：写前（看失败/定类型/name/description/正文规划），写后（静态自查/带对照组评测/调试归因/纪律型迭代），并输出自查报告。安装与用法见 `templates/README.md`。

### Anthropic 官方文档
- **skill-authoring-best-practices** — 官方《Skill authoring best practices》。侧重简洁性、渐进式披露、自由度、工作流、评测驱动开发、可执行脚本等工程化最佳实践。
  - 来源：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

### Superpowers writing-skills（TDD 方法论）
- **writing-skills.SKILL** — 核心方法论：把 TDD 应用到 skill 编写（RED-GREEN-REFACTOR）。含 SDO（发现优化）、铁律、防弹化、反模式、创建检查清单。
- **testing-skills-with-subagents** — 用 subagent 做压力测试的完整方法论：如何写多重压力场景、如何逐个封堵合理化漏洞、元测试。
- **persuasion-principles** — 七条说服力原则（权威/承诺/稀缺/社会认同/Unity/互惠/喜好）在 skill 设计中的应用，附实证研究（Meincke 2025，合规率 33%→72%）。
- **anthropic-best-practices.md** — Superpowers 内置的官方文档副本，内容与上面的官方文档几乎一致，故未单独翻译；需要中文见 `skill-authoring-best-practices.zh-CN.md`。

## 翻译约定

- 中文翻译文件统一以 `.zh-CN.md` 结尾，与英文原件同目录并列存放。
- 关键术语（skill、SKILL.md、description、frontmatter、token、RED-GREEN-REFACTOR、SDO 等）保留英文，以便与原文对照、避免歧义。
- 代码块、YAML 示例、`description` 示例值等保留英文原样（它们是要写进文件的原始素材）。
- 各中文文件顶部标注了来源与翻译日期。

## 一句话总结

触发靠 `description` 只写"何时用"、铺满关键词；正文靠简洁 + 渐进式披露 + 匹配自由度；反扑靠"给流程文档做 TDD"——先看 subagent 在多重压力下失败，再针对性堵每一个具体借口，并用权威/承诺/社会认同等说服原则把规则做成防弹。
