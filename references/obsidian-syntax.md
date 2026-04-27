# Obsidian Flavored Markdown Reference

知识图谱使用 Obsidian Flavored Markdown（OFM）编写。OFM 扩展了 CommonMark 和 GFM，增加了 frontmatter、wikilinks、embeds、callouts、tags、Mermaid 图表等语法。

---

## Frontmatter (Properties)

每个知识图谱笔记的顶部必须有 YAML frontmatter：

```yaml
---
title: Note Title
description: One-line description for search and indexing
date: 2026-04-24
tags:
  - system
  - architecture
aliases:
  - Alternative Name
---
```

常用属性：
- `title` — 笔记标题，用于索引和搜索
- `description` — 一句话描述，用于快速了解笔记内容
- `date` — 创建或最后更新日期（ISO 8601）
- `tags` — 标签数组，用于分类和过滤
- `aliases` — 别名数组，wikilink 建议时会匹配
- `status` — ADR 专用（Accepted / Proposed / Deprecated）

---

## Wikilinks

用于知识图谱笔记之间的内部链接。Obsidian 自动追踪重命名。

```markdown
[[Note Name]]                          链接到笔记
[[Note Name|Display Text]]             自定义显示文本
[[Note Name#Heading]]                  链接到标题
[[Note Name#^block-id]]                链接到段落块
[[#Heading in same note]]              同笔记内标题链接
```

定义段落块 ID：

```markdown
This paragraph can be linked to. ^my-block-id
```

> 知识图谱约定：使用 `[[category/note-name]]` 格式，如 `[[02-modules/llm-provider]]`。

---

## Embeds

前缀 `!` 可将引用内容内联嵌入：

```markdown
![[Note Name]]                         嵌入完整笔记
![[Note Name#Heading]]                 嵌入章节
![[image.png]]                         嵌入图片
![[image.png|300]]                     嵌入图片并指定宽度
```

---

## Callouts

用于高亮重要信息，支持多种类型和自定义标题。

```markdown
> [!note]
> 基本 callout。

> [!warning] 自定义标题
> 带自定义标题的 callout。

> [!faq]- 默认折叠
> 可折叠 callout（- 折叠，+ 展开）。
```

常用类型：
- `note` — 补充说明
- `tip` — 提示、最佳实践
- `warning` — 警告、风险
- `danger` — 危险、严重问题
- `success` — 成功、已解决
- `info` — 客观信息
- `important` — 重要约束
- `example` — 示例
- `quote` — 引用
- `bug` — Bug 描述
- `question` — 问题
- `abstract` — 摘要
- `todo` — 待办

---

## Tags

行内标签：

```markdown
#tag                    行内标签
#nested/tag             层级标签
```

标签规则：可包含字母、数字（不能为首字符）、下划线、连字符、斜杠。也可在 frontmatter 的 `tags` 属性中定义。

---

## Mermaid 图表

用 Mermaid.js 语法绘制图表，替代 ASCII art：

```markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Do this]
    B -->|No| D[Do that]
```
```

支持的图表类型：
- `graph` / `flowchart` — 流程图
- `sequenceDiagram` — 时序图
- `stateDiagram` — 状态图
- `gantt` — 甘特图

链接 Mermaid 节点到 Obsidian 笔记：
```mermaid
graph TD
    A["[[Note A]]"] --> B["[[Note B]]"]
    class A internal-link;
```

---

## Comments

```markdown
This is visible %%but this is hidden%% text.

%%
This entire block is hidden in reading view.
%%
```

---

## 高亮

```markdown
==Highlighted text==                   高亮语法
```

---

## 数学公式 (LaTeX)

```markdown
Inline: $e^{i\pi} + 1 = 0$

Block:
$$
\frac{a}{b} = c
$$
```

---

## 脚注

```markdown
Text with a footnote[^1].

[^1]: Footnote content.

Inline footnote.^[This is inline.]
```

---

## 完整示例

```markdown
---
title: Project Alpha
date: 2024-01-15
tags:
  - project
  - active
status: in-progress
---

# Project Alpha

> [!important] 关键截止日期
> 第一个里程碑截止日期是 ==1月30日==。

## 任务

- [x] 初始规划
- [ ] 开发阶段
  - [ ] 后端实现
  - [ ] 前端设计

## 笔记

该算法使用 $O(n \log n)$ 排序。详见 [[Algorithm Notes#Sorting]]。

```mermaid
graph TD
  A["需求分析"] --> B["设计"]
  B --> C["实现"]
  C --> D["测试"]
```

已在 [[Meeting Notes 2024-01-10#Decisions]] 中评审。
```

---

## 参考

- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown)
- [Internal links](https://help.obsidian.md/links)
- [Embed files](https://help.obsidian.md/embeds)
- [Callouts](https://help.obsidian.md/callouts)
- [Properties](https://help.obsidian.md/properties)
