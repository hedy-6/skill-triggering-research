# Skill 触发与调优 · 调研资料目录

本目录汇总了「如何让 AI 编码工具可靠地用上团队知识/流程」的指南、调研报告和权威原始资料（含中文翻译）。

调研日期：2026-07-07

> **从哪开始读：**
> - 想要**面向团队、覆盖 Claude / Cursor / Codex 三家**的实操指南 → 读 **`团队跨工具指南-让AI可靠用上你的知识.md`**（主产出）。
> - 想深挖 **Claude Skill** 的机制细节 → 读 `skill触发与调优调研报告.md`（Claude 深度附录）。

## 目录结构

```
skill-triggering-research/
├── README.md                                     ← 本文件（索引）
├── 团队跨工具指南-让AI可靠用上你的知识.md          ← ★ 主产出：跨工具团队指南（Claude/Cursor/Codex）
│
├── skill触发与调优调研报告.md                      ← Claude Skill 深度附录（触发/调优/压测全细节）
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

### 主产出：跨工具团队指南
- **团队跨工具指南-让AI可靠用上你的知识.md** — 面向团队的实操指南。双层结构：**原则层**（工具无关的三关——触发/可用/可靠）+ **落地层**（Claude Skill / Cursor Rules / Codex AGENTS.md 各自怎么做）。三家机制已联网核实。**团队成员先读这份。**

### Claude 深度附录
- **skill触发与调优调研报告.md** — Claude Skill 的完整深度细节：触发机制、name+description 调优、subagent 压力测试（反扑）、说服力原则、"形式匹配失败类型"，含落地检查清单。是上面指南"Claude 落地列"的展开。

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
