# Knowledge Graph Note Templates

This file provides note templates for all supported project types. The skill auto-selects the appropriate template based on detected project type (see `references/project-types.md` for detection rules).

## Contents

- Universal Standard Note Template
- Software Project Note Template
- Administrative Note Template
- Legal Note Template
- Research Note Template
- Personal Note Template
- General Note Template
- Decision Record Template
- Examples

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

> [!note] One-line summary
> State the core idea of this note and the problem it solves.

---

## Purpose

Explain why this topic, module, flow, or concept exists and what problem it solves.

---

## References

- `path/to/file` — Responsibility of this file, document, or data source
- `path/to/dir/` — Responsibility of this directory, library, or collection
- `another/file` — Specific functionality notes

> **Software projects**: this section is called **References** and points to code files, configs, or design docs.
> **Administrative projects**: this section is called **Document Sources** and points to policy docs, forms, spreadsheets.
> **Legal projects**: this section is called **Case Sources** and points to case files, contracts, exhibits.
> **Research projects**: this section is called **Data Sources** and points to datasets, notebooks, papers.
> **Personal projects**: this section is called **References** and points to books, articles, notes.

---

## [Content Sections]

Fill content based on the note type. Useful organization patterns:

### Architecture / Flow Diagram
Use Mermaid instead of ASCII art:

```mermaid
graph TD
  A["Start<br/>entry point"] --> B{"Decision"}
  B -->|Yes| C["Do this<br/>success path"]
  B -->|No| D["Do that<br/>fallback path"]
```

### Type Definitions / Data Structures
```ts
type MyType = {
  field: string;
};
```

### Enums / Configuration / Lists
| Key | Value | Description |
|---|---|---|
| `KEY_A` | `value` | Description |

### State Machine / Execution Order / Steps
1. Step one
2. Step two
3. Step three

---

## Related Notes

- [[02-topics/related-topic]] — Relationship description: peer, dependency, or reference
- [[03-processes/related-process]] — Relationship description: process where this is used
- [[07-decisions/decision-xxx]] — Relationship description: decision that constrains this note

---

## Key Facts

1. Key fact 1: facts, policies, precedents, or findings that must remain true
2. Key fact 2: architecture constraints, standards, or principles
3. Key fact 3: design guarantees or repeated patterns

> **Software projects**: this section is called **Key Facts**.
> **Administrative projects**: this section is called **Policies**.
> **Legal projects**: this section is called **Precedents**.
> **Research projects**: this section is called **Findings**.
> **Personal projects**: this section is called **Key Facts**.

---

## Open Questions

- Question 1: specific description and current status
- Question 2: specific description and current status

> **Software projects**: this section is called **Open Questions**.
> **Administrative projects**: this section is called **Open Questions**.
> **Legal projects**: this section is called **Open Questions**.
> **Research projects**: this section is called **Limitations**.
> **Personal projects**: this section is called **Open Questions**.

> [!warning] Important issue
> Use callouts to highlight especially important issues.

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | Initial creation | Full |
| YYYY-MM-DD | Updated section X to reflect change Y | Minor - this note only |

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

> [!note] One-line summary
> State the core idea of this component, flow, or concept.

---

## Purpose

Explain why this component, flow, or concept exists and what problem it solves.

---

## References

- `path/to/file.ts` — Responsibility of this file
- `path/to/dir/` — Responsibility of this directory
- `another/file.ts` — Specific functionality notes

---

## [Content Sections]

### Architecture / Flow Diagram
```mermaid
graph TD
  A["Start<br/>entry point"] --> B{"Decision"}
  B -->|Yes| C["Do this<br/>success path"]
  B -->|No| D["Do that<br/>fallback path"]
```

### Type Definitions
```ts
type MyType = {
  field: string;
};
```

### Enums / Configuration
| Key | Value | Description |
|---|---|---|
| `KEY_A` | `value` | Description |

### State Machine / Execution Order
1. Step one
2. Step two
3. Step three

---

## Related Notes

- [[02-modules/related-module]] — Relationship description: caller, callee, or peer dependency
- [[03-flows/related-flow]] — Relationship description: flow where this component is used
- [[07-decisions/decision-xxx]] — Relationship description: decision that constrains this note

---

## Key Facts

1. Key fact 1: facts, architecture constraints, or design guarantees that must remain true
2. Key fact 2: interface contracts or data invariants
3. Key fact 3: performance baselines or compatibility commitments

---

## Open Questions

- Question 1: specific description and current status
- Question 2: specific description and current status

> [!warning] Needs attention
> Use callouts to highlight especially important issues.

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | Initial creation | Full |
| YYYY-MM-DD | Updated section X to reflect change Y | Minor - this note only |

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

> [!note] One-line summary
> State the core idea of this policy, process, or department.

---

## Purpose

Explain why this policy, process, or department exists and what problem it solves.

---

## Document Sources

- `path/to/policy.docx` — Policy document
- `path/to/form.pdf` — Form template
- `path/to/spreadsheet.xlsx` — Spreadsheet data

---

## [Content Sections]

### Flow Diagram
```mermaid
graph TD
  A["Request"] --> B{"Approval"}
  B -->|Approved| C["Execute"]
  B -->|Rejected| D["Return"]
```

### Responsibility Matrix
| Role | Responsibility | Approval Authority |
|---|---|---|
| Department Manager | Initial review | <= 5000 |
| Director | Final review | <= 50000 |

---

## Related Notes

- [[02-departments/related-dept]] — Related department
- [[03-processes/related-process]] — Upstream or downstream process
- [[07-decisions/decision-xxx]] — Related decision record

---

## Policies

1. Policy rule 1: mandatory rule
2. Policy rule 2: compliance requirement
3. Policy rule 3: standard practice

---

## Open Questions

- Question 1: unresolved process gap
- Question 2: pending approval or change

> [!warning] Needs attention
> Use callouts to highlight especially important issues.

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | Initial creation | Full |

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

> [!note] One-line summary
> State the core idea of this case, clause, or contract.

---

## Purpose

Explain why this case, clause, or contract is recorded and which legal issue it involves.

---

## Case Sources

- `path/to/complaint.pdf` — Complaint or application
- `path/to/contract.pdf` — Related contract
- `path/to/correspondence/` — Correspondence

---

## [Content Sections]

### Timeline
```mermaid
gantt
  title Case Timeline
  dateFormat YYYY-MM-DD
  section Phase 1
  Filing           :2026-01-15, 7d
  section Phase 2
  Discovery        :2026-02-01, 30d
```

### Parties
| Role | Name | Counsel |
|---|---|---|
| Plaintiff | Smith | Alice Chen |
| Defendant | Jones | Bob Wang |

---

## Related Notes

- [[03-clauses/related-clause]] — Related clause
- [[05-regulations/applicable-law]] — Applicable law
- [[07-decisions/decision-xxx]] — Strategy decision

---

## Precedents

1. Precedent 1: binding precedent or principle
2. Precedent 2: established interpretation
3. Precedent 3: internal firm strategy

---

## Open Questions

- Issue 1: unresolved legal question
- Issue 2: strategic uncertainty

> [!warning] High risk
> Use callouts to highlight especially important disputes.

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | Initial creation | Full |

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

> [!note] One-line summary
> State the core idea of this topic, method, or dataset.

---

## Purpose

Explain the research question, hypothesis, and expected contribution.

---

## Data Sources

- `path/to/dataset.csv` — Dataset
- `path/to/notebook.ipynb` — Analysis notebook
- `path/to/paper.pdf` — Reference paper

---

## [Content Sections]

### Method Flow
```mermaid
graph TD
  A["Data collection"] --> B["Cleaning"]
  B --> C["Analysis"]
  C --> D["Visualization"]
```

### Variable Definitions
| Variable | Type | Description |
|---|---|---|
| `X` | continuous | Independent variable |
| `Y` | categorical | Dependent variable |

---

## Related Notes

- [[02-topics/related-topic]] — Related topic
- [[03-methods/related-method]] — Related method
- [[07-decisions/decision-xxx]] — Research decision

---

## Findings

1. Finding 1: validated conclusion
2. Finding 2: confirmed pattern
3. Finding 3: reproducible result

---

## Limitations

- Limitation 1: methodological constraint
- Limitation 2: unverified assumption
- Limitation 3: future work

> [!warning] Method limitation
> Use callouts for limitations that affect conclusion reliability.

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | Initial creation | Full |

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

> [!note] One-line summary
> State the core idea of this project, area, or resource.

---

## Purpose

Explain why this topic matters and what the goal is.

---

## References

- `path/to/book.pdf` — Book
- `path/to/article.md` — Article
- `path/to/course/` — Course materials

---

## [Content Sections]

### Mind Map / Flow
```mermaid
graph TD
  A["Goal"] --> B["Action 1"]
  A --> C["Action 2"]
```

### Checklist
- [x] Completed item
- [ ] Todo item

---

## Related Notes

- [[02-projects/related-project]] — Related project
- [[03-areas/related-area]] — Related area
- [[07-decisions/decision-xxx]] — Related decision

---

## Key Facts

1. Key fact 1: important truth or principle
2. Key fact 2: repeated pattern
3. Key fact 3: personal principle or belief

---

## Open Questions

- Question 1: item to resolve
- Question 2: topic to learn
- Question 3: decision to make

> [!warning] Needs attention
> Use callouts to highlight especially important issues.

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| YYYY-MM-DD | Initial creation | Full |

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
> Implemented and deployed to production.

---

## Context

Describe the problem, constraint, or requirement that triggered this decision.

---

## Decision

Describe the decision.

### Rationale

1. Primary rationale
2. Secondary rationale

---

## Alternatives Considered

### Option A

- Pros: ...
- Cons: ...

### Option B

- Pros: ...
- Cons: ...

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
> Confirmed and executed.

---

## Context

Describe the problem, constraint, or requirement that triggered this decision.

---

## Decision

Describe the decision.

### Rationale

1. Primary rationale
2. Secondary rationale

---

## Alternatives Considered

### Option A

- Pros: ...
- Cons: ...

### Option B

- Pros: ...
- Cons: ...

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

Use callouts when they improve note readability:

| Callout Type | Use Case | Example |
|---|---|---|
| `> [!note]` | Supplemental information, definitions, background | One-line summary |
| `> [!tip]` | Best practices, shortcuts, recommendations | Quick reference table |
| `> [!warning]` | Known risks, potential issues, items needing attention | Architecture risk, process gap |
| `> [!danger]` | Security concerns, high-risk operations, severe issues | Trust boundary, legal dispute |
| `> [!success]` | Fixed issues, verified improvements, positive outcomes | Mitigation, approved decision |
| `> [!info]` | Objective information, data, configuration notes | Environment variables, party list |
| `> [!important]` | Critical constraints and mandatory rules | Design principle, policy rule |
| `> [!example]` | Concrete examples and cases | Code example, contract clause |
| `> [!quote]` | Quotes and excerpts | Legal text, paper abstract |
| `> [!question]` | Questions to answer | Research hypothesis, disputed issue |
| `> [!abstract]` | Summaries and overviews | Literature review, case summary |
| `> [!todo]` | Action items | Follow-up work |
