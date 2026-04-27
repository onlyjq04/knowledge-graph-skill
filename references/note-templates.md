# Knowledge Graph Note Templates

This file provides note templates for all supported project types. The skill auto-selects the appropriate template based on detected project type (see `references/project-types.md` for detection rules).

---

## Universal Standard Note Template

Use this as the base for any project type. Field names are generic and adapt to context.

```markdown
---
title: Title
description: One-line description for search and indexing
date: YYYY-MM-DD
tags:
  - tag1
  - tag2
aliases:
  - alias-1
  - alias-2
---

# Title

> [!note] 一句话概括
> 这个笔记的核心内容是什么。解决什么问题。

---

## Purpose

为什么存在这个主题/模块/流程/概念。解决什么问题。

---

## References

- `path/to/file` — 这个文件/文档/数据源的职责
- `path/to/dir/` — 这个目录/库/集合的整体职责
- `another/file` — 具体功能说明

> **Software projects**: this section is called **References** and points to code files, configs, or design docs.
> **Administrative projects**: this section is called **Document Sources** and points to policy docs, forms, spreadsheets.
> **Legal projects**: this section is called **Case Sources** and points to case files, contracts, exhibits.
> **Research projects**: this section is called **Data Sources** and points to datasets, notebooks, papers.
> **Personal projects**: this section is called **References** and points to books, articles, notes.

---

## [Content Sections]

根据笔记类型填充内容。可用的内容组织方式：

### 架构图 / 流程图
用 Mermaid 绘制，不要用 ASCII art：

```mermaid
graph TD
  A["Start"] --> B{"Decision"}
  B -->|Yes| C["Do this"]
  B -->|No| D["Do that"]
```

### 类型定义 / 数据结构
```ts
type MyType = {
  field: string;
};
```

### 枚举 / 配置 / 清单
| Key | Value | Description |
|---|---|---|
| `KEY_A` | `value` | 说明 |

### 状态机 / 执行顺序 / 步骤
1. Step one
2. Step two
3. Step three

---

## Related Notes

- [[02-topics/related-topic]] — 关系说明（同级、依赖、引用）
- [[03-processes/related-process]] — 关系说明（在哪个流程中被使用）
- [[07-decisions/decision-xxx]] — 关系说明（受哪个决策约束）

---

## Key Facts

1. 关键事实 1：必须始终为真的事实、政策规定、判例要点、研究发现
2. 关键事实 2：架构约束、标准、原则
3. 关键事实 3：设计保证、重复模式

> **Software projects**: this section is called **Key Facts**.
> **Administrative projects**: this section is called **Policies**.
> **Legal projects**: this section is called **Precedents**.
> **Research projects**: this section is called **Findings**.
> **Personal projects**: this section is called **Key Facts**.

---

## Open Questions

- 问题 1：具体描述，以及当前状态
- 问题 2：具体描述，以及当前状态

> **Software projects**: this section is called **Open Questions**.
> **Administrative projects**: this section is called **Open Questions**.
> **Legal projects**: this section is called **Open Questions**.
> **Research projects**: this section is called **Limitations**.
> **Personal projects**: this section is called **Open Questions**.

> [!warning] 高亮重要问题
> 对于特别重要的问题，使用 callout 块突出显示。

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | 初始创建 | 全量 |
| YYYY-MM-DD | 更新了 XXX 部分以反映 YYY 变更 | Minor — 仅本笔记 |

---

## last_verified

YYYY-MM-DD
```

---

## Software Project Note Template

Same as the universal template, adapted for software projects with generic field names.

```markdown
---
title: Title
description: One-line description
date: YYYY-MM-DD
tags:
  - system
  - component
aliases:
  - alias
---

# Title

> [!note] 一句话概括
> 这个组件/流程/概念的核心内容。

---

## Purpose

为什么存在这个组件/流程/概念。解决什么问题。

---

## References

- `path/to/file.ts` — 这个文件的职责
- `path/to/dir/` — 这个目录的整体职责
- `another/file.ts` — 具体功能说明

---

## [Content Sections]

### 架构图 / 流程图
```mermaid
graph TD
  A["Start"] --> B{"Decision"}
  B -->|Yes| C["Do this"]
  B -->|No| D["Do that"]
```

### 类型定义
```ts
type MyType = {
  field: string;
};
```

### 枚举 / 配置
| Key | Value | Description |
|---|---|---|
| `KEY_A` | `value` | 说明 |

### 状态机 / 执行顺序
1. Step one
2. Step two
3. Step three

---

## Related Notes

- [[02-modules/related-module]] — 关系说明（调用方、被调用方、同级依赖）
- [[03-flows/related-flow]] — 关系说明（该组件在哪个流程中被使用）
- [[07-decisions/decision-xxx]] — 关系说明（受哪个决策约束）

---

## Key Facts

1. 关键事实 1：必须始终为真的事实、架构约束、设计保证
2. 关键事实 2：接口契约、数据不变式
3. 关键事实 3：性能基线、兼容性承诺

---

## Open Questions

- 问题 1：具体描述，以及当前状态
- 问题 2：具体描述，以及当前状态

> [!warning] 需要关注
> 对于特别重要的问题，使用 callout 块突出显示。

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | 初始创建 | 全量 |
| YYYY-MM-DD | 更新了 XXX 部分以反映 YYY 变更 | Minor — 仅本笔记 |

---

## last_verified

YYYY-MM-DD
```

---

## Administrative Note Template

```markdown
---
title: Title
description: One-line description
date: YYYY-MM-DD
tags:
  - policy
  - process
aliases:
  - alias
---

# Title

> [!note] 一句话概括
> 这个政策/流程/部门的核心内容。

---

## Purpose

为什么存在这个政策/流程/部门。解决什么问题。

---

## Document Sources

- `path/to/policy.docx` — 政策文件
- `path/to/form.pdf` — 表单模板
- `path/to/spreadsheet.xlsx` — 数据表格

---

## [Content Sections]

### 流程图
```mermaid
graph TD
  A["申请"] --> B{"审批"}
  B -->|通过| C["执行"]
  B -->|拒绝| D["退回"]
```

### 责任矩阵
| 角色 | 职责 | 审批权限 |
|---|---|---|
| 部门经理 | 初审 | ≤ 5000 元 |
| 总监 | 复审 | ≤ 50000 元 |

---

## Related Notes

- [[02-departments/related-dept]] — 关联部门
- [[03-processes/related-process]] — 上下游流程
- [[07-decisions/decision-xxx]] — 相关决策记录

---

## Policies

1. 政策规定 1：必须遵守的规则
2. 政策规定 2：合规要求
3. 政策规定 3：标准做法

---

## Open Questions

- 问题 1：未解决的流程缺口
- 问题 2：待审批的变更

> [!warning] 需要关注
> 对于特别重要的问题，使用 callout 块突出显示。

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | 初始创建 | 全量 |

---

## last_verified

YYYY-MM-DD
```

---

## Legal Note Template

```markdown
---
title: Title
description: One-line description
date: YYYY-MM-DD
tags:
  - case
  - contract
aliases:
  - alias
---

# Title

> [!note] 一句话概括
> 这个案件/条款/合同的核心内容。

---

## Purpose

为什么记录这个案件/条款/合同。涉及什么法律问题。

---

## Case Sources

- `path/to/complaint.pdf` — 起诉书/申请书
- `path/to/contract.pdf` — 相关合同
- `path/to/correspondence/` — 往来函件

---

## [Content Sections]

### 时间线
```mermaid
gantt
  title Case Timeline
  dateFormat YYYY-MM-DD
  section Phase 1
  Filing           :2026-01-15, 7d
  section Phase 2
  Discovery        :2026-02-01, 30d
```

### 当事人
| 角色 | 名称 | 代表律师 |
|---|---|---|
| 原告 | Smith | Alice Chen |
| 被告 | Jones | Bob Wang |

---

## Related Notes

- [[03-clauses/related-clause]] — 相关条款
- [[05-regulations/applicable-law]] — 适用法律
- [[07-decisions/decision-xxx]] — 策略决策

---

## Precedents

1. 判例要点 1：具有约束力的先例或原则
2. 判例要点 2：已确立的解释
3. 判例要点 3：事务所内部策略

---

## Open Questions

- 争议焦点 1：尚未解决的法律问题
- 争议焦点 2：策略不确定性

> [!warning] 高风险
> 对于特别重要的争议，使用 callout 块突出显示。

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | 初始创建 | 全量 |

---

## last_verified

YYYY-MM-DD
```

---

## Research Note Template

```markdown
---
title: Title
description: One-line description
date: YYYY-MM-DD
tags:
  - topic
  - method
aliases:
  - alias
---

# Title

> [!note] 一句话概括
> 这个课题/方法/数据集的核心内容。

---

## Purpose

研究什么问题。假设是什么。预期贡献。

---

## Data Sources

- `path/to/dataset.csv` — 数据集
- `path/to/notebook.ipynb` — 分析 notebook
- `path/to/paper.pdf` — 参考文献

---

## [Content Sections]

### 方法流程
```mermaid
graph TD
  A["数据收集"] --> B["清洗"]
  B --> C["分析"]
  C --> D["可视化"]
```

### 变量定义
| 变量 | 类型 | 说明 |
|---|---|---|
| `X` | continuous | 自变量 |
| `Y` | categorical | 因变量 |

---

## Related Notes

- [[02-topics/related-topic]] — 相关课题
- [[03-methods/related-method]] — 方法论关联
- [[07-decisions/decision-xxx]] — 研究决策

---

## Findings

1. 研究发现 1：已验证的结论
2. 研究发现 2：确认的模式
3. 研究发现 3：可复现的结果

---

## Limitations

- 局限 1：方法约束
- 局限 2：未验证的假设
- 局限 3：未来工作方向

> [!warning] 方法局限
> 对于影响结论可靠性的局限，使用 callout 块突出显示。

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | 初始创建 | 全量 |

---

## last_verified

YYYY-MM-DD
```

---

## Personal Note Template

```markdown
---
title: Title
description: One-line description
date: YYYY-MM-DD
tags:
  - project
  - area
aliases:
  - alias
---

# Title

> [!note] 一句话概括
> 这个项目/领域/资源的核心内容。

---

## Purpose

为什么关注这个主题。目标是什么。

---

## References

- `path/to/book.pdf` — 书籍
- `path/to/article.md` — 文章
- `path/to/course/` — 课程资料

---

## [Content Sections]

### 思维导图 / 流程
```mermaid
graph TD
  A["目标"] --> B["行动 1"]
  A --> C["行动 2"]
```

### 清单
- [x] 已完成项
- [ ] 待办项

---

## Related Notes

- [[02-projects/related-project]] — 关联项目
- [[03-areas/related-area]] — 关联领域
- [[07-decisions/decision-xxx]] — 相关决策

---

## Key Facts

1. 关键事实 1：重要的真相或原则
2. 关键事实 2：重复出现的模式
3. 关键事实 3：个人原则或信念

---

## Open Questions

- 问题 1：待解决的事情
- 问题 2：想学习的内容
- 问题 3：待做的决定

> [!warning] 需要注意
> 对于特别重要的问题，使用 callout 块突出显示。

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | 初始创建 | 全量 |

---

## last_verified

YYYY-MM-DD
```

---

## Decision Record Template

The decision record template adapts to project type:

### Software — ADR

```markdown
---
title: "ADR-NNN: Short Title"
status: Accepted
date: YYYY-MM-DD
tags:
  - adr
  - decision
aliases:
  - ADR-NNN
---

# ADR-NNN: Short Title

## Status

> [!success] Accepted
> 已实施并投入生产。

---

## Context

什么问题/约束/需求触发了这个决策。

---

## Decision

具体决策内容。

### 理由

1. 主要理由
2. 次要理由

---

## Alternatives Considered

### 方案 A

- 优点：...
- 缺点：...

### 方案 B

- 优点：...
- 缺点：...

---

## Consequences

### Positive

- ...

### Negative

- ...

---

## References

- `path/to/implementation.ts`

---

## Related Notes

- [[01-system/system-overview]]
- [[07-decisions/decision-xxx]]

---

## last_verified

YYYY-MM-DD
```

### General — Decision Record

```markdown
---
title: "Decision: Short Title"
status: Accepted
date: YYYY-MM-DD
tags:
  - decision
aliases:
  - alias
---

# Decision: Short Title

## Status

> [!success] Accepted
> 已确认并执行。

---

## Context

什么问题/约束/需求触发了这个决策。

---

## Decision

具体决策内容。

### 理由

1. 主要理由
2. 次要理由

---

## Alternatives Considered

### 方案 A

- 优点：...
- 缺点：...

### 方案 B

- 优点：...
- 缺点：...

---

## Consequences

### Positive

- ...

### Negative

- ...

---

## References

- `path/to/relevant/document`

---

## Related Notes

- [[01-overview/overview]]
- [[07-decisions/decision-xxx]]

---

## last_verified

YYYY-MM-DD
```

---

## Callout Usage Guide

在笔记中恰当使用 callout 增强可读性：

| Callout 类型 | 使用场景 | 示例 |
|---|---|---|
| `> [!note]` | 补充说明、定义、背景信息 | 一句话概括 |
| `> [!tip]` | 最佳实践、快捷方式、推荐做法 | 快速参考表格 |
| `> [!warning]` | 已知风险、潜在问题、需要注意的事项 | 架构风险、流程缺口 |
| `> [!danger]` | 安全顾虑、高风险操作、严重问题 | 信任边界、法律争议 |
| `> [!success]` | 已修复的问题、已验证的优化、正面结果 | 缓解措施、决策通过 |
| `> [!info]` | 客观信息、数据、配置说明 | 环境变量、当事人列表 |
| `> [!important]` | 关键约束、必须遵守的规则 | 设计原则、政策规定 |
| `> [!example]` | 具体示例、案例 | 代码示例、合同条款 |
| `> [!quote]` | 引用、摘录 | 法律条文、论文摘要 |
| `> [!question]` | 待解答的问题 | 研究假设、争议焦点 |
| `> [!abstract]` | 摘要、概述 | 文献综述、案件摘要 |
| `> [!todo]` | 待办事项 | 行动项、后续工作 |
