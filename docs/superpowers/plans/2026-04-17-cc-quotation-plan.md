# cc-quotation SKILL 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建一个名为 `cc-quotation` 的SKILL，用于从用户指定的JSON对话文件生成语录文件。

**Architecture:** 单一SKILL.md文件，包含文件读取、内容分析、预览编辑、文件写入和归档管理的完整指令流程。

**Tech Stack:** Markdown SKILL文件，存储于 `/Users/zero/Endless/cc-quotations/skills/SKILL.md`，通过软链接连接到 `~/.claude/skills/cc-quotations`

**调用方式:** `/cc-quotation /path/to/session.json` - 用户传递完整文件路径

---

## 文件结构

| 文件 | 负责内容 |
|------|----------|
| `/Users/zero/Endless/cc-quotations/skills/SKILL.md` | SKILL主文件（文件名必须大写），包含完整工作流程指令 |
| `/Users/zero/Endless/cc-quotations/skills/archives/` | SKILL归档目录（修改后自动归档为SKILL-V1.md等） |

---

## Task 1: 创建skill目录结构

**文件:**
- 确保目录存在: `/Users/zero/Endless/cc-quotations/skills/`

- [ ] **Step 1: 确认目录存在**

```bash
mkdir -p /Users/zero/Endless/cc-quotations/skills/archives
```

- [ ] **Step 2: 验证目录创建成功**

Run: `ls -la /Users/zero/Endless/cc-quotations/skills/`
Expected: 目录存在，包含archives子目录

---

### Task 2: 编写SKILL.md文件

**文件:**
- 创建: `/Users/zero/Endless/cc-quotations/skills/SKILL.md`（文件名必须大写）

- [ ] **Step 1: 编写SKILL.md完整内容**

```markdown
---
name: cc-quotation
description: Use when user wants to generate a quotation document from a specified JSON conversation file, capturing methodologies and thought process insights
---

# cc-quotation

## 触发时机

用户调用 `/cc-quotation /path/to/session.json`，从指定的JSON对话文件生成语录文件，沉淀对话中的方法论和思路总结。

---

## 核心流程

```dot
digraph quotation_flow {
    "用户调用 /cc-quotation <文件路径>" [shape=doublecircle];
    "读取并解析JSON文件" [shape=box];
    "分析对话内容" [shape=box];
    "生成语录内容" [shape=box];
    "终端预览展示" [shape=box];
    "用户确认?" [shape=diamond];
    "接收修改意见" [shape=box];
    "执行文件写入" [shape=box];
    "完成" [shape=doublecircle];

    "用户调用 /cc-quotation <文件路径>" -> "读取并解析JSON文件";
    "读取并解析JSON文件" -> "分析对话内容";
    "分析对话内容" -> "生成语录内容";
    "生成语录内容" -> "终端预览展示";
    "终端预览展示" -> "用户确认?";
    "用户确认?" -> "接收修改意见" [label="修改"];
    "接收修改意见" -> "终端预览展示";
    "用户确认?" -> "执行文件写入" [label="确认"];
    "执行文件写入" -> "完成";
}
```

---

## 步骤一：读取并解析JSON文件

使用Read工具读取用户指定的JSON文件，解析对话内容：

### 1.1 JSONL 文件格式

期望的 JSONL 文件结构（每行一个 JSON 对象）：

**用户消息示例：**
```json
{
  "type": "user",
  "message": {
    "role": "user",
    "content": [
      {"type": "text", "text": "用户输入的文本"}
    ]
  },
  "uuid": "77db9a4a-e9eb-4f44-9889-48188c24a173",
  "timestamp": "2026-04-16T04:44:02.213Z",
  "sessionId": "16d8e137-3bfb-457b-9116-190bac630741",
  "cwd": "/Users/zero/Endless/demo-project/aibi-build-skill",
  "gitBranch": "master"
}
```

**助手消息示例：**
```json
{
  "type": "assistant",
  "message": {
    "role": "assistant",
    "content": [
      {"type": "thinking", "thinking": "内部思考过程...（忽略）"},
      {"type": "text", "text": "回复文本...（提取此内容）"},
      {"type": "tool_result", "tool_result": "工具调用结果...（忽略）"}
    ]
  },
  "uuid": "d432137a-7e71-42b2-8fbf-86ea6da54939",
  "timestamp": "2026-04-16T04:44:23.436Z"
}
```

**重要说明：** 生成语录时，仅提取 `content` 数组中 `type: "text"` 的内容，忽略 `type: "thinking"` 和 `type: "tool_result"`。

**其他类型：**
- `queue-operation`: 队列操作（入队/出队），忽略
- `file-history-snapshot`: 文件快照，忽略

### 1.2 字段说明

**用户消息 (type: "user")：**

| 字段 | 必填 | 说明 |
|------|------|------|
| `type` | **必填** | 值为 `"user"`，用于过滤用户消息 |
| `message.role` | **必填** | 值为 `"user"` |
| `message.content` | **必填** | 数组，包含消息内容对象 |
| `message.content[].type` | **必填** | 通常为 `"text"` |
| `message.content[].text` | **必填** | 实际文本内容 |
| `timestamp` | 否 | 消息时间戳 |
| `sessionId` | 否 | 会话标识 |
| `cwd` | 否 | 工作目录 |
| `gitBranch` | 否 | Git 分支 |

**助手消息 (type: "assistant")：**

| 字段 | 必填 | 说明 |
|------|------|------|
| `type` | **必填** | 值为 `"assistant"`，用于过滤助手消息 |
| `message.role` | **必填** | 值为 `"assistant"` |
| `message.content` | **必填** | 数组，包含内容对象 |
| `message.content[].type` | **必填** | 可为 `"thinking"`、`"text"`、`"tool_result"` 等，**仅提取 `"text"`** |
| `message.content[].text` | 对 `"text"` 必填 | 回复文本内容（**仅此字段用于语录生成**） |
| `message.content[].thinking` | 对 `"thinking"` 存在 | 内部思考过程（**忽略**） |
| `message.content[].tool_result` | 对 `"tool_result"` 存在 | 工具调用结果（**忽略**） |
| `timestamp` | 否 | 消息时间戳 |

**解析要点：**
- 按 `type` 字段过滤，仅处理 `"user"` 和 `"assistant"` 类型的行
- 按 `timestamp` 或行顺序排列对话轮次
- `content` 是数组，仅提取 `type: "text"` 的 `text` 字段内容
- 忽略 `type: "thinking"` 和 `type: "tool_result"` 的内容

### 1.3 异常处理

若 JSONL 文件格式不符或缺少必要字段：
- 输出错误提示：`无法解析JSONL文件，期望每行一个JSON对象，type字段为"user"或"assistant"，message.content数组包含type:"text"的对象。`
- 说明期望的 JSONL 格式结构
- 让用户修正后重新调用

---

## 步骤二：分析对话内容

### 2.1 主题提取

- 分析对话整体内容，识别核心议题
- 生成简短中文标题（3-8字），用于目录和文件命名
- 确保标题能概括对话主旨

### 2.2 对话轮次筛选

**保留的轮次：**
- 用户提出问题或需求
- 模型给出实质性回答或方案
- 有方法论总结或思路引导的轮次
- 有启发价值的信息交换

**排除的轮次：**
- 纯确认/应答（如"好的"、"明白了"、"收到"）
- 重复询问或澄清（如"能再说一遍吗"）
- 与主题无关的闲聊或偏离内容

**边界情况处理：**
- 若用户简短回复中包含关键决策信息 → 保留
- 若模型回复包含方法论或思路 → 保留，即使用户部分信息量低

### 2.3 方法论提炼

**识别来源：**
- **用户与模型交互过程中展现的方法** — 如"设置角色→明确主题→探讨阶段不输出方案→观点对齐后设计→按方案实施"
- **模型回复中总结/推导出的方法论** — 从回复中识别并提炼

**提炼格式：**
每个方法论独立成节，使用编号步骤列表：
```
N. **步骤名称** — 步骤描述
```

**示例：**
```
### 我与模型探讨问题的方式

1. **设置角色** — 给模型设置一个角色定位，如"你是一位SKILL编写专家..."
2. **明确探讨主题** — 告诉模型想探讨的问题
3. **探讨阶段不输出方案** — 仅各自输出观点，梳理完善需求、补充业务场景
4. **观点对齐后设计方案** — 观点对齐、需求梳理清楚后，开始设计方案
5. **按方案实施** — 方案确认后按照方案实施任务

**解决的问题：** 与模型进行高质量探讨，避免过早进入方案设计阶段。
```

### 2.4 知识要点提炼

**提炼来源：**
- 模型输出的理论知识、概念定义
- 模型给出的最佳实践建议
- 对话中达成共识的关键结论

**格式：**
按主题分组，每组包含标题和要点列表。

### 2.5 思路总结

根据对话内容自主划分阶段，常见阶段类型：
- **问题识别阶段** — 理解问题背景、明确核心需求
- **观点对齐阶段** — 各方观点交换、需求梳理完善
- **方案探索阶段** — 提出可能的解决方案、讨论优劣
- **决策确认阶段** — 选定最终方案、确认实施细节
- **执行落地阶段** — 具体实施步骤、注意事项

**段落叙述要求：**
- 每阶段一段，控制在100-300字
- 描述关键转折点和引导过程
- 强调启发式价值，而非流水账

---

## 步骤三：生成语录内容

### 语录文件格式

```markdown
---
主题：[中文主题名称]
生成时间：yyyy-MM-dd HH:mm:ss
对话轮数：[保留的轮次数量]
关键词：[逗号分隔的关键词]
模型版本：[从JSON读取或默认值]
---

## 一、方法论提炼

### [方法论名称1]

1. **步骤名称** — 步骤描述
2. **步骤名称** — 步骤描述
...

**解决的问题：** [适用场景描述]

### [方法论名称2]

...

---

## 二、知识要点

### [主题1]

**[要点标题]：**
- 要点内容
- 要点内容

### [主题2]

...

---

## 三、对话记录

### 内容要求

**核心原则：尽可能保持原文，保证信息完整性**

1. **优先保留原文**
   - 用户query尽可能保持原文，不做简化或改写
   - 模型回复保留核心内容，包括关键观点、分析框架、决策过程
   - 保留原文中的表格、列表、代码块等格式化内容

2. **适当总结的边界**
   - 仅当单轮对话超过500字符时，考虑适当总结
   - 总结时必须保留：核心观点、关键结论、决策依据
   - 总结时必须保留：表格数据、对比分析、框架结构
   - 禁止删除关键信息，禁止改写核心语义

3. **格式要求**
   - 每轮对话使用分隔线 `---` 分隔
   - 用户和模型内容分别用 `**用户：**` 和 `**模型：**` 标识
   - 保留原文的Markdown格式（表格、列表、代码块）

### 示例格式

```markdown
### 第1轮：角色设定

**用户：**
[用户原文query]

**模型：**
[模型原文回复的核心内容，保留表格、列表等格式]

---

### 第2轮：探讨话题引入

**用户：**
[用户原文query]

**模型：**
[模型原文回复的核心内容]

---
```

### 禁止行为

| 禁止项 | 说明 |
|--------|------|
| 禁止过度简化 | 不能将完整对话简化为表格摘要 |
| 禁止改写语义 | 保持原文表达，不做语义转换 |
| 禁止删除关键信息 | 分析框架、对比表格、决策依据必须保留 |
| 禁止丢失上下文 | 每轮对话需保持完整上下文信息 |

---

## 四、思路总结

### [阶段名称]

[阶段描述段落]

### [阶段名称]

[阶段描述段落]
```

### 格式细节

| 部分 | 格式要求 |
|------|----------|
| **元数据** | YAML frontmatter格式，放在文件开头 |
| **方法论提炼** | 步骤化结构：编号+标题+描述，每个方法论独立成节 |
| **知识要点** | 按主题分组，标题+要点列表 |
| **对话记录** | 分隔线格式：每轮用`---`分隔，用户/模型用标识符标注，**保持原文** |
| **思路总结** | 阶段标题 + 段落叙述，强制使用中文 |

---

## 步骤四：预览与编辑交互

### 预览展示

1. 在终端输出完整语录内容（Markdown格式渲染）
2. 输出提示：`语录已生成，请查看以上内容。确认无误可直接保存，或提出修改意见。`
3. 等待用户回复

### 编辑交互

用户可通过自然语言提出修改意见：
- **内容修改** — "方法论提炼部分简化一下"
- **内容增删** — "补充一个方法论"、"删除某个知识要点"
- **结构调整** — "思路总结增加一个阶段"

接收修改后重新输出语录内容。

### 确认保存

用户回复确认性表述（如"保存"、"可以了"）后，触发文件写入流程。

---

## 步骤五：衍生SKILL生成

### 识别可封装的方法论

保存语录后，检查方法论提炼部分是否存在可标准化、可复用的流程性方法。

### 询问用户

若检测到可封装的方法论：
```
检测到方法论"[方法论名称]"可封装为可复用的SKILL。
是否生成SKILL文件？确认后请指定SKILL名称（小写字母+数字+连字符），或回复"不生成"跳过。
```

### SKILL内容格式

```markdown
---
name: [skill-name]
description: [方法描述] Use when [触发条件]
---

# [方法名称]

## 概述

[方法的简要说明]

## 触发条件

- [触发场景1]
- [触发场景2]

## 执行流程

### 步骤1：[步骤名称]

[步骤描述]

### 步骤2：[步骤名称]

[步骤描述]

...
```

### 生成流程

1. 用户确认生成 → 输出SKILL内容预览
2. 用户指定SKILL名称 → 写入skill.md文件
3. 输出保存路径

### SKILL文件存储路径

生成的SKILL文件统一存储在固定目录：

```
/Users/zero/Endless/cc-quotations/skills/
  SKILL.md                      ← cc-quotation主SKILL
  [skill-name]-SKILL.md         ← 衍生SKILL（如 discuss-with-model-SKILL.md）
  archives/
    SKILL-V1.md                 ← cc-quotation归档版本
    SKILL-V2.md
    [skill-name]-SKILL-V1.md    ← 衍生SKILL归档版本
```

**部署机制：**
- cc-quotation主SKILL通过软链接连接到Claude Code
- 衍生SKILL不自动软链接，用户确认后手动配置

**命名规范：**
- cc-quotation主SKILL：`SKILL.md`（固定名称）
- 衍生SKILL：`[skill-name]-SKILL.md`（如 `discuss-with-model-SKILL.md`）
- 归档版本：`SKILL-V{N}.md` 或 `[skill-name]-SKILL-V{N}.md`
- 文件名中SKILL必须大写

**归档机制：**
- SKILL.md修改保存时，原版本归档为 `SKILL-V1.md`、`SKILL-V2.md` 等
- 版本号递增：扫描archives目录现有版本，取最大值+1

---

## 步骤六：文件写入与归档

### 存储结构

语录文件统一存储在固定目录：

```
/Users/zero/Endless/cc-quotations/quotations/
  yyyy-MM-dd/
    主题名称/
      yyyy-MM-dd-主题名称.md    ← 当前版本
      archives/
        V1-yyyy-MM-dd-主题名称.md  ← 归档版本
        V2-yyyy-MM-dd-主题名称.md
```

**说明：** 语录固定存储在 `/Users/zero/Endless/cc-quotations/quotations/` 目录下。

### 写入流程

1. **确定文件路径**
   - 日期目录：当前日期 `yyyy-MM-dd`
   - 主题目录：从对话提取的中文主题名称
   - 文件名：`yyyy-MM-dd-主题名称.md`

2. **检查归档需求**
   - 若目标文件已存在 → 执行归档流程
   - 若不存在 → 直接写入新文件

3. **归档流程**
   - 检查 `archives/` 目录是否存在，不存在则创建
   - 扫描现有归档文件，确定下一个版本号（最高版本+1）
   - 将原文件移动到 `archives/`，重命名为 `V{N}-原文件名`
   - 写入新文件作为当前版本

### 保存后反馈

输出：`语录已保存至：yyyy-MM-dd/主题名称/yyyy-MM-dd-主题名称.md`
若触发归档：`原版本已归档至：archives/V{N}-...`

---

## 异常处理

| 异常情况 | 处理方式 |
|----------|----------|
| JSONL文件格式不符 | 输出错误提示，说明期望的JSONL格式 |
| 文件路径无效 | 输出错误提示，说明文件不存在或无法访问 |
| 文件写入权限不足 | 报告错误，输出语录内容让用户手动保存 |
| 目录创建失败 | 报告错误，输出语录内容让用户手动保存 |
| 主题提取失败 | 使用默认主题"未命名对话" |

---

## 语言规范

- **对话记录**：保持原始语言（中文/英文混合则保持混合）
- **方法论名称和描述**：强制使用中文
- **思路总结**：强制使用中文
- **元数据**：字段名英文，值使用中文
```

- [ ] **Step 2: 验证文件创建成功**

Run: `cat /Users/zero/Endless/cc-quotations/skills/SKILL.md | head -20`
Expected: 显示SKILL.md文件开头内容，包含YAML frontmatter

- [ ] **Step 3: 创建软链接（仅cc-quotation主SKILL）**

```bash
mkdir -p ~/.claude/skills/cc-quotation
ln -s /Users/zero/Endless/cc-quotations/skills/SKILL.md ~/.claude/skills/cc-quotation/SKILL.md
```

**说明：** 衍生SKILL不自动软链接，用户确认后手动配置。

- [ ] **Step 4: 提交到git**

```bash
git add /Users/zero/Endless/cc-quotations/skills/SKILL.md
git commit -m "feat: add cc-quotation SKILL for generating quotation documents from JSON files"
```

---

### Task 3: 功能验证测试

**目的:** 验证SKILL文件是否正确加载和执行

**文件:**
- 无新文件创建

- [ ] **Step 1: 验证SKILL被Claude Code识别**

通过system-reminder消息确认 `cc-quotation` 出现在可用技能列表中。

- [ ] **Step 2: 模拟调用测试**

准备一个测试JSON文件，调用 `/cc-quotation /path/to/test.json`，验证：
1. SKILL指令是否被正确加载
2. 是否能正确读取并解析JSON文件
3. 是否能生成格式正确的语录内容

---

## 规范覆盖检查

| 设计规范章节 | 对应任务 |
|--------------|----------|
| 一、整体架构 | Task 1, Task 2 |
| 二、输入文件格式规范 | Task 2 (SKILL.md步骤一) |
| 三、语录文件格式规范 | Task 2 (SKILL.md步骤三) |
| 四、衍生SKILL生成功能 | Task 2 (SKILL.md步骤五) |
| 五、存储结构与归档机制 | Task 2 (SKILL.md步骤六) |
| 六、内容分析与智能筛选 | Task 2 (SKILL.md步骤二) |
| 七、用户交互与预览编辑 | Task 2 (SKILL.md步骤四) |
| 八、技术依赖与风险评估 | Task 2 (SKILL.md异常处理) |
| 九、需求决策汇总 | Task 2 (SKILL.md整体) |

---

## 自查清单

- [x] 无TBD/TODO占位符
- [x] 所有步骤包含具体内容
- [x] 文件路径精确指定
- [x] 命令和预期输出明确
- [x] 类型/方法名一致
- [x] 设计规范全覆盖