---
title: Skill 编写最佳实践（中文译本）
permalink: /skill-authoring-best-practices.zh-CN.html
---

# Skill 编写最佳实践（官方文档中文翻译）

> 来源：Anthropic 官方文档《Skill authoring best practices》
> https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
> 抓取并翻译日期：2026-07-07
> 说明：本文为官方英文原文的完整中文翻译，术语（Skill、SKILL.md、description 等）保留英文以便对照。原文见同目录 `skill-authoring-best-practices.md`。

学习如何编写 Claude 能够发现并成功使用的高效 Skill。

---

好的 Skill 应当简洁、结构良好，并经过真实使用的测试。本指南提供切实可行的编写决策，帮助你写出 Claude 能够发现并有效使用的 Skill。

关于 Skill 工作原理的概念背景，参见 [Skills 概览](/docs/en/agents-and-tools/agent-skills/overview)。

## 核心原则

### 简洁至上

[上下文窗口](/docs/en/build-with-claude/context-windows)是一种公共资源。你的 Skill 与 Claude 需要知道的其他一切共享上下文窗口，包括：

* 系统提示词
* 对话历史
* 其他 Skill 的元数据
* 你的实际请求

并非 Skill 里的每个 token 都有即时成本。启动时，只有所有 Skill 的元数据（name 和 description）被预加载。Claude 只在某个 Skill 变得相关时才读取 SKILL.md，并且只在需要时才读取附加文件。不过，SKILL.md 保持简洁仍然重要：一旦 Claude 加载了它，每个 token 都要与对话历史和其他上下文竞争。

**默认假设：Claude 已经很聪明**

只补充 Claude 尚不具备的上下文。对每一条信息都要质问：

* "Claude 真的需要这段解释吗？"
* "我能假设 Claude 已经知道这个吗？"
* "这一段文字值得它消耗的 token 吗？"

**好例子：简洁**（约 50 tokens）：

````markdown
## Extract PDF text

Use pdfplumber for text extraction:

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

**坏例子：过于啰嗦**（约 150 tokens）：

```markdown
## Extract PDF text

PDF（可移植文档格式）是一种常见的文件格式，包含文本、图像和其他内容。
要从 PDF 中提取文本，你需要用一个库。有很多库可以处理 PDF，但推荐 pdfplumber
因为它易用且能处理大多数情况。首先，你需要用 pip 安装它。然后你可以用下面的代码……
```

简洁版本假设 Claude 已经知道 PDF 是什么、库是怎么用的。

### 设定合适的自由度

让指令的具体程度匹配任务的脆弱性与多变性。

**高自由度**（文字化指令）：

适用于：

* 存在多种有效解法
* 决策依赖于上下文
* 靠启发式方法引导

例子：

```markdown
## 代码审查流程

1. 分析代码结构与组织方式
2. 检查潜在 bug 或边界情况
3. 就可读性和可维护性提出改进建议
4. 核实是否遵循项目约定
```

**中自由度**（带参数的伪代码或脚本）：

适用于：

* 存在偏好的模式
* 允许一定变化
* 配置会影响行为

例子：

````markdown
## 生成报告

按需使用并定制此模板：

```python
def generate_report(data, format="markdown", include_charts=True):
    # 处理数据
    # 按指定格式生成输出
    # 可选：包含可视化图表
```
````

**低自由度**（具体脚本，很少或没有参数）：

适用于：

* 操作脆弱、易出错
* 一致性至关重要
* 必须遵循特定顺序

例子：

````markdown
## 数据库迁移

严格运行以下脚本：

```bash
python scripts/migrate.py --verify --backup
```

不要修改命令，也不要添加额外参数。
````

**类比：** 把 Claude 想象成一个在路径上探索的机器人：

* **两侧是悬崖的窄桥：** 只有一条安全的前进路线。提供具体的护栏和精确指令（低自由度）。例如：必须按精确顺序运行的数据库迁移。
* **没有危险的开阔平原：** 多条路都能通向成功。给出大方向，信任 Claude 找到最佳路线（高自由度）。例如：由上下文决定最佳方式的代码审查。

### 用你计划使用的所有模型来测试

Skill 是对模型能力的补充，所以其效果取决于底层模型。用你计划使用的所有模型来测试你的 Skill。

**按模型的测试考量：**

* **Claude Haiku**（快、经济）：Skill 提供的指引够不够？
* **Claude Sonnet**（均衡）：Skill 是否清晰高效？
* **Claude Opus**（强推理）：Skill 是否避免了过度解释？

对 Opus 完美的内容，对 Haiku 可能需要更多细节。如果你打算跨多个模型使用 Skill，目标是让指令在所有模型上都能良好工作。

## Skill 结构

> **YAML Frontmatter：** SKILL.md 的 frontmatter 需要两个字段：
>
> `name`：
> * 最多 64 字符
> * 只能包含小写字母、数字和连字符
> * 不能包含 XML 标签
> * 不能包含保留词："anthropic"、"claude"
>
> `description`：
> * 不能为空
> * 最多 1024 字符
> * 不能包含 XML 标签
> * 应描述 Skill 做什么以及何时使用
>
> 完整的 Skill 结构细节，参见 [Skills 概览](/docs/en/agents-and-tools/agent-skills/overview#skill-structure)。

### 命名约定

使用一致的命名模式，让 Skill 更易引用和讨论。建议 Skill 名称采用**动名词形式**（动词 + -ing），因为它能清晰描述该 Skill 提供的活动或能力。

记住：`name` 字段必须只用小写字母、数字和连字符。

**好的命名例子（动名词形式）：**

* `processing-pdfs`
* `analyzing-spreadsheets`
* `managing-databases`
* `testing-code`
* `writing-documentation`

**可接受的替代形式：**

* 名词短语：`pdf-processing`、`spreadsheet-analysis`
* 动作导向：`process-pdfs`、`analyze-spreadsheets`

**应避免：**

* 含糊的名字：`helper`、`utils`、`tools`
* 过于宽泛：`documents`、`data`、`files`
* 保留词：`anthropic-helper`、`claude-tools`
* 你的 skill 集合内命名风格不一致

一致的命名让以下事情更容易：

* 在文档和对话中引用 Skill
* 一眼看懂 Skill 做什么
* 组织和搜索多个 Skill
* 维护一个专业、连贯的 skill 库

### 编写有效的 description

`description` 字段是 Skill 被发现的关键，应同时包含 Skill 做什么以及何时使用。

> **务必用第三人称书写**。description 会被注入系统提示词，人称不一致会导致发现问题。
>
> * **好：** "Processes Excel files and generates reports"（处理 Excel 文件并生成报告）
> * **避免：** "I can help you process Excel files"（我可以帮你处理 Excel 文件）
> * **避免：** "You can use this to process Excel files"（你可以用它来处理 Excel 文件）

**要具体，并包含关键术语**。同时写明 Skill 做什么，以及何时使用的具体触发条件/场景。

每个 Skill 恰好只有一个 description 字段。description 对 skill 选择至关重要：Claude 靠它从可能上百个可用 Skill 中选出正确的那个。你的 description 必须提供足够细节，让 Claude 知道何时该选这个 Skill，而 SKILL.md 的其余部分提供实现细节。

有效的例子：

**PDF 处理 skill：**

```yaml
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

**Excel 分析 skill：**

```yaml
description: Analyze Excel spreadsheets, create pivot tables, generate charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

**Git 提交助手 skill：**

```yaml
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

避免像这样含糊的 description：

```yaml
description: Helps with documents
```

```yaml
description: Processes data
```

```yaml
description: Does stuff with files
```

### 渐进式披露（Progressive disclosure）模式

SKILL.md 充当一份总览，按需把 Claude 指向更详细的材料，就像入门指南里的目录。关于渐进式披露如何运作，参见概览中的 [Skill 工作原理](/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

**实用指引：**

* SKILL.md 正文控制在 500 行以内以获得最佳性能
* 接近该上限时把内容拆分到独立文件
* 用下面的模式来有效组织指令、代码和资源

#### 可视化总览：从简单到复杂

一个基础的 Skill 起初只有一个 SKILL.md 文件，包含元数据和指令。

随着 Skill 增长，你可以捆绑附加内容，Claude 只在需要时才加载。

完整的 Skill 目录结构可能是这样：

```text
pdf/
├── SKILL.md              # 主指令（触发时加载）
├── FORMS.md              # 表单填写指南（按需加载）
├── reference.md          # API 参考（按需加载）
├── examples.md           # 用法示例（按需加载）
└── scripts/
    ├── analyze_form.py   # 工具脚本（执行，不加载）
    ├── fill_form.py      # 表单填写脚本
    └── validate.py       # 校验脚本
```

#### 模式 1：高层指南 + 引用

````markdown
---
name: pdf-processing
description: Extracts text and tables from PDF files, fills forms, and merges documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
---

# PDF Processing

## Quick start

Extract text with pdfplumber:
```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

## Advanced features

**Form filling**: See [FORMS.md](FORMS.md) for complete guide
**API reference**: See [REFERENCE.md](REFERENCE.md) for all methods
**Examples**: See [EXAMPLES.md](EXAMPLES.md) for common patterns
````

Claude 只在需要时才加载 FORMS.md、REFERENCE.md 或 EXAMPLES.md。

#### 模式 2：按领域组织

对于涉及多个领域的 Skill，按领域组织内容以避免加载无关上下文。当用户询问销售指标时，Claude 只需读取销售相关的 schema，而不必读财务或市场数据。这样能保持 token 用量低、上下文聚焦。

```text
bigquery-skill/
├── SKILL.md（总览与导航）
└── reference/
    ├── finance.md（营收、账单指标）
    ├── sales.md（商机、销售管道）
    ├── product.md（API 使用、功能）
    └── marketing.md（营销活动、归因）
```

````markdown SKILL.md
# BigQuery Data Analysis

## Available datasets

**Finance**: Revenue, ARR, billing → See [reference/finance.md](reference/finance.md)
**Sales**: Opportunities, pipeline, accounts → See [reference/sales.md](reference/sales.md)
**Product**: API usage, features, adoption → See [reference/product.md](reference/product.md)
**Marketing**: Campaigns, attribution, email → See [reference/marketing.md](reference/marketing.md)

## Quick search

Find specific metrics using grep:

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
grep -i "api usage" reference/product.md
```
````

#### 模式 3：条件式细节

展示基础内容，链接到进阶内容：

```markdown
# DOCX Processing

## Creating documents

Use docx-js for new documents. See [DOCX-JS.md](DOCX-JS.md).

## Editing documents

For simple edits, modify the XML directly.

**For tracked changes**: See [REDLINING.md](REDLINING.md)
**For OOXML details**: See [OOXML.md](OOXML.md)
```

Claude 只在用户需要那些功能时才读取 REDLINING.md 或 OOXML.md。

### 避免过深的嵌套引用

当文件是从其他被引用的文件里再引用时，Claude 可能只读取文件的一部分。遇到嵌套引用时，Claude 可能用类似 `head -100` 的命令预览内容而非读取整个文件，导致信息不完整。

**引用相对 SKILL.md 只保持一层深**。所有参考文件都应从 SKILL.md 直接链接，以确保 Claude 在需要时读取完整文件。

**坏例子：太深**：

```markdown
# SKILL.md
See [advanced.md](advanced.md)...

# advanced.md
See [details.md](details.md)...

# details.md
Here's the actual information...
```

**好例子：只一层深**：

```markdown
# SKILL.md

**Basic usage**: [instructions in SKILL.md]
**Advanced features**: See [advanced.md](advanced.md)
**API reference**: See [reference.md](reference.md)
**Examples**: See [examples.md](examples.md)
```

### 为较长的参考文件加目录

对于超过 100 行的参考文件，在顶部放一个目录。这样即使 Claude 用部分读取来预览，也能看到全部可用信息的范围。

**例子：**

```markdown
# API Reference

## Contents
- Authentication and setup
- Core methods (create, read, update, delete)
- Advanced features (batch operations, webhooks)
- Error handling patterns
- Code examples

## Authentication and setup
...

## Core methods
...
```

之后 Claude 可以读完整文件，也可以按需跳到特定章节。

关于这种基于文件系统的架构如何实现渐进式披露，参见下方进阶部分的 [运行时环境](#运行时环境)一节。

## 工作流与反馈闭环

### 对复杂任务使用工作流

把复杂操作拆成清晰、有序的步骤。对特别复杂的工作流，提供一个 checklist，让 Claude 可以复制到它的回复里，随进度逐项打勾。

**例 1：研究综述工作流**（无代码的 Skill）：

````markdown
## 研究综述工作流

复制此 checklist 并跟踪进度：

```
Research Progress:
- [ ] Step 1: Read all source documents
- [ ] Step 2: Identify key themes
- [ ] Step 3: Cross-reference claims
- [ ] Step 4: Create structured summary
- [ ] Step 5: Verify citations
```

**Step 1：读完所有源文档**

审阅 `sources/` 目录中的每份文档。记下主要论点与支撑证据。

**Step 2：识别关键主题**

寻找跨源的模式。哪些主题反复出现？各源在哪里一致、哪里分歧？

**Step 3：交叉核对论断**

对每个主要论断，核实它确实出现在源材料中。记下哪个源支持哪个观点。

**Step 4：形成结构化综述**

按主题组织发现，包含：
- 主要论断
- 来自各源的支撑证据
- 冲突观点（如有）

**Step 5：核实引用**

检查每条论断都引用了正确的源文档。若引用不完整，返回 Step 3。
````

这个例子展示了工作流如何应用于不需要代码的分析任务。checklist 模式适用于任何复杂的多步流程。

**例 2：PDF 表单填写工作流**（含代码的 Skill）：

````markdown
## PDF 表单填写工作流

复制此 checklist，完成一项勾一项：

```
Task Progress:
- [ ] Step 1: Analyze the form (run analyze_form.py)
- [ ] Step 2: Create field mapping (edit fields.json)
- [ ] Step 3: Validate mapping (run validate_fields.py)
- [ ] Step 4: Fill the form (run fill_form.py)
- [ ] Step 5: Verify output (run verify_output.py)
```

**Step 1：分析表单**

运行：`python scripts/analyze_form.py input.pdf`

这会提取表单字段及其位置，保存到 `fields.json`。

**Step 2：创建字段映射**

编辑 `fields.json`，为每个字段填值。

**Step 3：校验映射**

运行：`python scripts/validate_fields.py fields.json`

继续之前修复所有校验错误。

**Step 4：填写表单**

运行：`python scripts/fill_form.py input.pdf fields.json output.pdf`

**Step 5：核实输出**

运行：`python scripts/verify_output.py output.pdf`

若核实失败，返回 Step 2。
````

清晰的步骤能防止 Claude 跳过关键校验。checklist 帮助 Claude 和你共同跟踪多步工作流的进度。

### 实现反馈闭环

**常见模式：** 运行校验器 → 修复错误 → 重复

这个模式能极大提升输出质量。

**例 1：风格指南合规**（无代码的 Skill）：

```markdown
## 内容审查流程

1. 按 STYLE_GUIDE.md 的指引起草内容
2. 对照 checklist 审查：
   - 检查术语一致性
   - 核实示例遵循标准格式
   - 确认所有必需章节都在
3. 若发现问题：
   - 记下每个问题及其具体章节引用
   - 修订内容
   - 再次对照 checklist
4. 只有全部要求满足才继续
5. 定稿并保存文档
```

这展示了用参考文档（而非脚本）实现的校验闭环模式。"校验器"就是 STYLE_GUIDE.md，Claude 通过读取和比对来执行检查。

**例 2：文档编辑流程**（含代码的 Skill）：

```markdown
## 文档编辑流程

1. 编辑 `word/document.xml`
2. **立即校验**：`python ooxml/scripts/validate.py unpacked_dir/`
3. 若校验失败：
   - 仔细阅读错误信息
   - 修复 XML 中的问题
   - 再次运行校验
4. **只有校验通过才继续**
5. 重新打包：`python ooxml/scripts/pack.py unpacked_dir/ output.docx`
6. 测试输出文档
```

校验闭环能尽早捕获错误。

## 内容准则

### 避免时效性信息

不要包含会过时的信息：

**坏例子：时效性**（会变错）：

```markdown
如果你在 2025 年 8 月之前做这个，用旧 API。
2025 年 8 月之后，用新 API。
```

**好例子**（用"旧模式"章节）：

```markdown
## 当前方法

使用 v2 API 端点：`api.example.com/v2/messages`

## 旧模式

<details>
<summary>Legacy v1 API (deprecated 2025-08)</summary>

v1 API 使用：`api.example.com/v1/messages`

该端点已不再支持。
</details>
```

"旧模式"章节提供历史背景，又不干扰主内容。

### 使用一致的术语

选定一个术语，在整个 Skill 中始终如一：

**好——一致：**

* 始终用 "API endpoint"
* 始终用 "field"
* 始终用 "extract"

**坏——不一致：**

* 混用 "API endpoint"、"URL"、"API route"、"path"
* 混用 "field"、"box"、"element"、"control"
* 混用 "extract"、"pull"、"get"、"retrieve"

一致性帮助 Claude 理解并遵循指令。

## 常见模式

### 模板模式

为输出格式提供模板。让严格程度匹配你的需求。

**用于严格要求**（如 API 响应或数据格式）：

````markdown
## Report structure

ALWAYS use this exact template structure:

```markdown
# [Analysis Title]

## Executive summary
[One-paragraph overview of key findings]

## Key findings
- Finding 1 with supporting data
- Finding 2 with supporting data
- Finding 3 with supporting data

## Recommendations
1. Specific actionable recommendation
2. Specific actionable recommendation
```
````

**用于灵活指引**（当适配有价值时）：

````markdown
## Report structure

Here is a sensible default format, but use your best judgment based on the analysis:

```markdown
# [Analysis Title]

## Executive summary
[Overview]

## Key findings
[Adapt sections based on what you discover]

## Recommendations
[Tailor to the specific context]
```

Adjust sections as needed for the specific analysis type.
````

### 示例模式

对于输出质量依赖于"看过示例"的 Skill，就像常规提示那样提供输入/输出对：

````markdown
## Commit message format

Generate commit messages following these examples:

**Example 1:**
Input: Added user authentication with JWT tokens
Output:
```
feat(auth): implement JWT-based authentication

Add login endpoint and token validation middleware
```

**Example 2:**
Input: Fixed bug where dates displayed incorrectly in reports
Output:
```
fix(reports): correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation
```

**Example 3:**
Input: Updated dependencies and refactored error handling
Output:
```
chore: update dependencies and refactor error handling

- Upgrade lodash to 4.17.21
- Standardize error response format across endpoints
```

Follow this style: type(scope): brief description, then detailed explanation.
````

示例比单纯的描述更能让 Claude 清楚地理解期望的风格和详略程度。

### 条件式工作流模式

引导 Claude 走过决策点：

```markdown
## Document modification workflow

1. Determine the modification type:

   **Creating new content?** → Follow "Creation workflow" below
   **Editing existing content?** → Follow "Editing workflow" below

2. Creation workflow:
   - Use docx-js library
   - Build document from scratch
   - Export to .docx format

3. Editing workflow:
   - Unpack existing document
   - Modify XML directly
   - Validate after each change
   - Repack when complete
```

> **提示：** 如果工作流变得庞大或步骤繁多，考虑把它们推入独立文件，并告诉 Claude 根据手头任务读取相应文件。

## 评测与迭代

### 先建评测

**在写大量文档之前先建评测。** 这确保你的 Skill 解决的是真实问题，而不是记录臆想出来的问题。

**评测驱动开发：**

1. **识别缺口：** 在没有 Skill 的情况下让 Claude 跑代表性任务。记录具体的失败或缺失的上下文
2. **创建评测：** 针对这些缺口构建三个场景
3. **建立基线：** 测量没有 Skill 时 Claude 的表现
4. **写最小指令：** 只写恰好足以填补缺口、通过评测的内容
5. **迭代：** 执行评测，与基线对比，持续打磨

这个方法确保你在解决实际问题，而不是预判可能永远不会出现的需求。

**评测结构：**

```json
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "Successfully reads the PDF file using an appropriate PDF processing library or command-line tool",
    "Extracts text content from all pages in the document without missing any pages",
    "Saves the extracted text to a file named output.txt in a clear, readable format"
  ]
}
```

> 这个例子演示了带简单评分标准的数据驱动评测。目前没有内置的方式运行这些评测。用户可以自建评测系统。评测是你衡量 Skill 效果的真理来源。

### 与 Claude 一起迭代开发 Skill

最有效的 Skill 开发流程要让 Claude 自己参与。用一个 Claude 实例（"Claude A"）来创建一个供其他实例（"Claude B"）使用的 Skill。Claude A 帮你设计和打磨指令，而 Claude B 在真实任务中测试它们。这行得通，是因为 Claude 模型既懂如何编写有效的 agent 指令，也懂 agent 需要什么信息。

**创建新 Skill：**

1. **在没有 Skill 的情况下完成一个任务：** 用常规提示和 Claude A 走一遍问题。过程中你会自然地提供上下文、说明偏好、分享流程性知识。注意你反复提供了哪些信息。

2. **识别可复用的模式：** 完成任务后，找出你提供的、对未来类似任务有用的上下文。

   **例子：** 如果你做过一次 BigQuery 分析，你可能提供了表名、字段定义、过滤规则（如"始终排除测试账户"）和常见查询模式。

3. **让 Claude A 创建 Skill：**"创建一个 Skill，捕捉我们刚用的这套 BigQuery 分析模式。包含表 schema、命名约定，以及过滤测试账户那条规则。"

   > **提示：** Claude 模型原生理解 Skill 的格式和结构。你不需要特殊的系统提示或"写 skill 的 skill"就能让 Claude 帮你创建 Skill。直接让 Claude 创建，它就会生成结构正确、带合适 frontmatter 和正文的 SKILL.md 内容。

4. **审查简洁度：** 检查 Claude A 有没有加多余的解释。让它："去掉关于胜率是什么的解释——Claude 已经知道了。"

5. **改进信息架构：** 让 Claude A 更有效地组织内容。例如："把这个组织成表 schema 单独放一个参考文件。以后可能会加更多表。"

6. **在类似任务上测试：** 用 Claude B（加载了该 Skill 的全新实例）在相关用例上使用该 Skill。观察 Claude B 是否找到正确信息、正确应用规则、成功完成任务。

7. **基于观察迭代：** 若 Claude B 卡住或漏了什么，带着具体情况回到 Claude A："当 Claude 用这个 Skill 时，它忘了按 Q4 的日期过滤。我们该加一节关于日期过滤模式吗？"

**迭代已有 Skill：**

改进 Skill 时延续同样的分层模式。你在以下之间交替：

* **与 Claude A 协作**（帮你打磨 Skill 的专家）
* **用 Claude B 测试**（用该 Skill 做真实工作的 agent）
* **观察 Claude B 的行为**并把洞见带回 Claude A

1. **在真实工作流中使用 Skill：** 给 Claude B（已加载该 Skill）真实任务，而非测试场景

2. **观察 Claude B 的行为：** 记下它在哪里卡住、成功，或做出意外选择

   **观察示例：**"当我让 Claude B 出一份区域销售报告时，它写了查询，却忘了过滤测试账户，尽管 Skill 里提到了这条规则。"

3. **回到 Claude A 求改进：** 分享当前的 SKILL.md 并描述你观察到的现象。问："我注意到我要区域报告时 Claude B 忘了过滤测试账户。Skill 里提到了过滤，但也许不够显眼？"

4. **审查 Claude A 的建议：** Claude A 可能建议重新组织让规则更显眼、用更强的措辞（如把 "always filter" 改成 "MUST filter"），或重构工作流章节。

5. **应用并测试改动：** 用 Claude A 的改进更新 Skill，然后在类似请求上再用 Claude B 测试

6. **随使用重复：** 遇到新场景就持续这个"观察—打磨—测试"循环。每次迭代都基于真实的 agent 行为（而非假设）改进 Skill。

**收集团队反馈：**

1. 把 Skill 分享给同事并观察他们的使用
2. 问：Skill 是否在预期时机激活？指令是否清晰？缺了什么？
3. 吸纳反馈，弥补你自己使用模式中的盲点

**为什么这个方法有效：** Claude A 懂 agent 的需要，你提供领域专长，Claude B 通过真实使用暴露缺口，迭代打磨基于观察到的行为（而非假设）改进 Skill。

### 观察 Claude 如何浏览 Skill

在迭代 Skill 时，留意 Claude 实际是怎么用它们的。注意：

* **意外的探索路径：** Claude 是否以你没预料的顺序读文件？这可能说明你的结构没有你以为的那么直观
* **错失的连接：** Claude 是否没跟进对重要文件的引用？你的链接可能需要更显式、更突出
* **过度依赖某些章节：** 若 Claude 反复读同一个文件，考虑那部分内容是否应该放进主 SKILL.md
* **被忽略的内容：** 若 Claude 从不访问某个捆绑文件，它可能没必要，或在主指令里的信号太弱

基于这些观察（而非假设）来迭代。Skill 元数据里的 'name' 和 'description' 尤其关键。Claude 用它们来决定是否针对当前任务触发该 Skill。务必让它们清晰描述 Skill 做什么、何时该用。

## 应避免的反模式

### 避免 Windows 风格路径

文件路径始终用正斜杠，即使在 Windows 上：

* ✓ **好：** `scripts/helper.py`、`reference/guide.md`
* ✗ **避免：** `scripts\helper.py`、`reference\guide.md`

Unix 风格路径在所有平台都能用，而 Windows 风格路径在 Unix 系统上会报错。

### 避免提供过多选项

除非必要，不要摆出多种方案：

````markdown
**坏例子：选择太多**（令人困惑）：
"你可以用 pypdf，或 pdfplumber，或 PyMuPDF，或 pdf2image，或……"

**好例子：给一个默认**（留个逃生口）：
"用 pdfplumber 提取文本：
```python
import pdfplumber
```

对于需要 OCR 的扫描版 PDF，改用 pdf2image 配合 pytesseract。"
````

## 进阶：带可执行代码的 Skill

以下章节聚焦包含可执行脚本的 Skill。如果你的 Skill 只用 markdown 指令，可直接跳到 [有效 Skill 检查清单](#有效-skill-检查清单)。

### 解决问题，别甩锅

为 Skill 写脚本时，自己处理错误情况，而不是把问题甩给 Claude。

**好例子：显式处理错误：**

```python
def process_file(path):
    """处理文件，若不存在则创建它。"""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # 创建带默认内容的文件，而非直接失败
        print(f"File {path} not found, creating default")
        with open(path, "w") as f:
            f.write("")
        return ""
    except PermissionError:
        # 提供替代方案，而非直接失败
        print(f"Cannot access {path}, using default")
        return ""
```

**坏例子：甩锅给 Claude：**

```python
def process_file(path):
    # 直接失败，让 Claude 自己想办法
    return open(path).read()
```

配置参数也应有理有据并记录清楚，避免"巫毒常量"（Ousterhout 定律）。如果你都不知道正确的值，Claude 又怎么定得出来？

**好例子：自解释：**

```python
# HTTP 请求通常在 30 秒内完成
# 更长的超时是为了照顾慢连接
REQUEST_TIMEOUT = 30

# 三次重试在可靠性与速度间取得平衡
# 大多数间歇性失败在第二次重试时就恢复了
MAX_RETRIES = 3
```

**坏例子：魔法数字：**

```python
TIMEOUT = 47  # 为什么是 47？
RETRIES = 5   # 为什么是 5？
```

### 提供工具脚本

即使 Claude 能自己写脚本，预制脚本仍有优势：

**工具脚本的好处：**

* 比生成的代码更可靠
* 省 token（无需把代码放进上下文）
* 省时间（无需生成代码）
* 保证各次使用的一致性

指令文件（forms.md）引用脚本，Claude 可以执行它而无需把其内容加载进上下文。

**重要区分：** 在指令里说清楚 Claude 应该：

* **执行脚本**（最常见）："运行 `analyze_form.py` 来提取字段"
* **当作参考读取**（针对复杂逻辑）："见 `analyze_form.py` 了解字段提取算法"

对大多数工具脚本，优先执行，因为更可靠、更高效。脚本执行的细节参见下方 [运行时环境](#运行时环境)一节。

**例子：**

````markdown
## Utility scripts

**analyze_form.py**: Extract all form fields from PDF

```bash
python scripts/analyze_form.py input.pdf > fields.json
```

Output format:
```json
{
  "field_name": {"type": "text", "x": 100, "y": 200},
  "signature": {"type": "sig", "x": 150, "y": 500}
}
```

**validate_boxes.py**: Check for overlapping bounding boxes

```bash
python scripts/validate_boxes.py fields.json
# Returns: "OK" or lists conflicts
```

**fill_form.py**: Apply field values to PDF

```bash
python scripts/fill_form.py input.pdf fields.json output.pdf
```
````

### 使用视觉分析

当输入可以渲染成图像时，让 Claude 去分析它们：

````markdown
## Form layout analysis

1. Convert PDF to images:
   ```bash
   python scripts/pdf_to_images.py form.pdf
   ```

2. Analyze each page image to identify form fields
3. Claude can see field locations and types visually
````

> 在这个例子里，你需要自己写 `pdf_to_images.py` 脚本。

Claude 的视觉能力有助于理解布局和结构。

### 创建可校验的中间产物

当 Claude 执行复杂、开放式任务时会犯错。"计划—校验—执行"模式通过让 Claude 先以结构化格式创建计划、再用脚本校验该计划、然后才执行，从而尽早捕获错误。

**例子：** 设想让 Claude 根据一张电子表格更新 PDF 里的 50 个表单字段。没有校验，Claude 可能引用不存在的字段、产生冲突的值、漏掉必填字段，或错误地应用更新。

**方案：** 用上面展示的工作流模式（PDF 表单填写），但加一个中间的 `changes.json` 文件，在应用改动前先校验它。工作流变成：分析 → **创建计划文件** → **校验计划** → 执行 → 核实。

**这个模式为什么有效：**

* **尽早捕获错误：** 校验在改动被应用之前就发现问题
* **机器可验证：** 脚本提供客观验证
* **计划可回退：** Claude 可以迭代计划而不碰原件
* **调试清晰：** 错误信息指向具体问题

**何时使用：** 批量操作、破坏性改动、复杂校验规则、高风险操作。

**实现提示：** 让校验脚本输出详尽、带具体错误信息，例如"未找到字段 'signature_date'。可用字段：customer_name、order_total、signature_date_signed"，以帮助 Claude 修复问题。

### 包依赖

Skill 运行在代码执行环境中，存在平台相关的限制：

* **claude.ai：** 可从 npm 和 PyPI 安装包，并可从 GitHub 仓库拉取
* **Claude API：** 没有网络访问，也没有运行时包安装

在你的 SKILL.md 中列出所需的包，并在 [代码执行工具文档](/docs/en/agents-and-tools/tool-use/code-execution-tool) 中核实它们可用。

### 运行时环境

Skill 运行在具备文件系统访问、bash 命令和代码执行能力的代码执行环境中。关于该架构的概念性解释，参见概览中的 [Skill 架构](/docs/en/agents-and-tools/agent-skills/overview#the-skills-architecture)。

**这对你的编写有何影响：**

**Claude 如何访问 Skill：**

1. **元数据预加载：** 启动时，所有 Skill 的 YAML frontmatter 中的 name 和 description 被加载进系统提示词
2. **文件按需读取：** Claude 用 bash Read 工具在需要时从文件系统访问 SKILL.md 和其他文件
3. **脚本高效执行：** 工具脚本可通过 bash 执行而无需把其完整内容加载进上下文。只有脚本的输出消耗 token
4. **大文件无上下文代价：** 参考文件、数据或文档在被真正读取前不消耗上下文 token

* **文件路径很重要：** Claude 像浏览文件系统一样浏览你的 skill 目录。用正斜杠（`reference/guide.md`），不要用反斜杠

* **文件命名要有描述性：** 用能指示内容的名字：`form_validation_rules.md`，而不是 `doc2.md`

* **为可发现性而组织：** 按领域或功能组织目录
  * 好：`reference/finance.md`、`reference/sales.md`
  * 坏：`docs/file1.md`、`docs/file2.md`

* **捆绑完整资源：** 包含完整的 API 文档、大量示例、大型数据集；在被访问前无上下文代价

* **确定性操作优先用脚本：** 写 `validate_form.py`，而不是让 Claude 生成校验代码

* **明确执行意图：**
  * "运行 `analyze_form.py` 来提取字段"（执行）
  * "见 `analyze_form.py` 了解提取算法"（当参考读）

* **测试文件访问模式：** 用真实请求验证 Claude 能在你的目录结构中导航

**例子：**

```text
bigquery-skill/
├── SKILL.md（总览，指向参考文件）
└── reference/
    ├── finance.md（营收指标）
    ├── sales.md（销售管道数据）
    └── product.md（使用分析）
```

当用户询问营收时，Claude 读 SKILL.md，看到对 `reference/finance.md` 的引用，然后调用 bash 只读那个文件。sales.md 和 product.md 留在文件系统中，在被需要前消耗零上下文 token。正是这种基于文件系统的模型实现了渐进式披露。Claude 可以导航并精确地按每个任务所需选择性加载。

关于技术架构的完整细节，参见 Skills 概览中的 [Skill 工作原理](/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

### MCP 工具引用

如果你的 Skill 使用 MCP（Model Context Protocol）工具，务必使用完全限定的工具名，以避免"tool not found"错误。

**格式：** `ServerName:tool_name`

**例子：**

```markdown
Use the BigQuery:bigquery_schema tool to retrieve table schemas.
Use the GitHub:create_issue tool to create issues.
```

其中：

* `BigQuery` 和 `GitHub` 是 MCP 服务器名
* `bigquery_schema` 和 `create_issue` 是这些服务器内的工具名

没有服务器前缀，Claude 可能定位不到工具，尤其在有多个 MCP 服务器可用时。

### 不要假设工具已安装

不要假设包是可用的：

````markdown
**坏例子：假设已安装**：
"用 pdf 库来处理这个文件。"

**好例子：显式说明依赖**：
"安装所需的包：`pip install pypdf`

然后使用它：
```python
from pypdf import PdfReader
reader = PdfReader("file.pdf")
```"
````

## 技术说明

### YAML frontmatter 要求

SKILL.md 的 frontmatter 需要 `name` 和 `description` 字段，并有特定的校验规则：

* `name`：最多 64 字符，只能小写字母/数字/连字符，无 XML 标签，无保留词
* `description`：最多 1024 字符，非空，无 XML 标签

完整的结构细节参见 [Skills 概览](/docs/en/agents-and-tools/agent-skills/overview#skill-structure)。

### Token 预算

SKILL.md 正文控制在 500 行以内以获得最佳性能。若内容超出，用前面描述的渐进式披露模式把它拆分到独立文件。架构细节参见 [Skills 概览](/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

## 有效 Skill 检查清单

分享 Skill 之前，核实：

### 核心质量

* [ ] description 具体，且包含关键术语
* [ ] description 同时写明 Skill 做什么以及何时使用
* [ ] SKILL.md 正文在 500 行以内
* [ ] 附加细节放在独立文件中（如需要）
* [ ] 无时效性信息（或放在"旧模式"章节）
* [ ] 全程术语一致
* [ ] 示例具体，非抽象
* [ ] 文件引用只一层深
* [ ] 适当运用渐进式披露
* [ ] 工作流有清晰步骤

### 代码与脚本

* [ ] 脚本解决问题，而非甩锅给 Claude
* [ ] 错误处理显式且有帮助
* [ ] 没有"巫毒常量"（所有值都有依据）
* [ ] 所需包已在指令中列出并核实可用
* [ ] 脚本有清晰的文档
* [ ] 没有 Windows 风格路径（全部正斜杠）
* [ ] 关键操作有校验/核实步骤
* [ ] 质量攸关的任务包含反馈闭环

### 测试

* [ ] 至少创建了三个评测
* [ ] 用 Haiku、Sonnet、Opus 都测过
* [ ] 用真实使用场景测过
* [ ] 已吸纳团队反馈（如适用）

## 下一步

* [Agent Skills 入门](/docs/en/agents-and-tools/agent-skills/quickstart) —— 创建你的第一个 Skill
* [在 Claude Code 中使用 Skill](https://code.claude.com/docs/en/skills) —— 在 Claude Code 中创建和管理 Skill
* [通过 API 使用 Skill](/docs/en/build-with-claude/skills-guide) —— 以编程方式上传和使用 Skill
