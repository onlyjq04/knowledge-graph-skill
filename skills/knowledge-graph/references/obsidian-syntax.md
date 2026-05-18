# Obsidian Flavored Markdown Reference

The knowledge graph uses Obsidian Flavored Markdown (OFM). OFM extends CommonMark and GFM with frontmatter, wikilinks, embeds, callouts, tags, Mermaid diagrams, and related syntax.

## Contents

- Frontmatter (Properties)
- Wikilinks
- Embeds
- Callouts
- Tags
- Mermaid diagrams
- Comments
- Highlighting
- Math
- Footnotes
- Full example

---

## Frontmatter (Properties)

Every knowledge graph note must start with YAML frontmatter:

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

Common properties:

- `title`: note title used for indexing and search.
- `description`: one-line summary for quick scanning.
- `date`: creation or last update date in ISO 8601 format.
- `tags`: tag array used for categorization and filtering.
- `aliases`: alternate names that should resolve during wikilink suggestions.
- `status`: decision-record status such as Accepted, Proposed, or Deprecated.

---

## Wikilinks

Use wikilinks for internal links between knowledge graph notes. Obsidian can track renamed linked notes.

```markdown
[[Note Name]]                          Link to a note
[[Note Name|Display Text]]             Link with custom display text
[[Note Name#Heading]]                  Link to a heading
[[Note Name#^block-id]]                Link to a paragraph block
[[#Heading in same note]]              Link to a heading in the same note
```

Define paragraph block IDs:

```markdown
This paragraph can be linked to. ^my-block-id
```

Knowledge graph convention: use `[[category/note-name]]`, for example `[[02-modules/llm-provider]]`.

---

## Embeds

Prefix a reference with `!` to embed content inline:

```markdown
![[Note Name]]                         Embed a full note
![[Note Name#Heading]]                 Embed a section
![[image.png]]                         Embed an image
![[image.png|300]]                     Embed an image with width
```

---

## Callouts

Use callouts to highlight important information. Callouts support types, custom titles, and collapsed state.

```markdown
> [!note]
> Basic callout.

> [!warning] Custom title
> Callout with a custom title.

> [!faq]- Collapsed by default
> Collapsible callout (`-` collapsed, `+` expanded).
```

Common types:

- `note`: supplemental information.
- `tip`: tips, best practices, and shortcuts.
- `warning`: warnings and risks.
- `danger`: severe risks or high-impact issues.
- `success`: resolved issues and positive outcomes.
- `info`: objective information.
- `important`: critical constraints.
- `example`: examples.
- `quote`: quotes or excerpts.
- `bug`: bug descriptions.
- `question`: open questions.
- `abstract`: summaries and overviews.
- `todo`: action items.

---

## Tags

Inline tags:

```markdown
#tag                    Inline tag
#nested/tag             Nested tag
```

Tag rules: tags may contain letters, numbers (not as the first character), underscores, hyphens, and slashes. Tags may also be declared in frontmatter under `tags`.

---

## Mermaid Diagrams

Use Mermaid.js diagrams instead of ASCII art:

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Do this]
    B -->|No| D[Do that]
```
````

For manual line breaks in flowchart node text, use `<br/>` inside a quoted label. Do not use literal `\n` in node labels, because Obsidian can render it as text instead of a line break.

````markdown
```mermaid
graph TD
    A["Long label<br/>Second line"] --> B["Next label"]
```
````

For longer labels that should wrap naturally, use Mermaid markdown strings with real line breaks and `htmlLabels: false`:

````markdown
```mermaid
---
config:
  htmlLabels: false
---
graph TD
    A["`Long label
    Second line`"] --> B["Next label"]
```
````

Supported diagram types:

- `graph` / `flowchart`: flowcharts.
- `sequenceDiagram`: sequence diagrams.
- `stateDiagram`: state diagrams.
- `gantt`: Gantt charts.

Link Mermaid nodes to Obsidian notes:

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

## Highlighting

```markdown
==Highlighted text==                   Highlight syntax
```

---

## Math (LaTeX)

```markdown
Inline: $e^{i\pi} + 1 = 0$

Block:
$$
\frac{a}{b} = c
$$
```

---

## Footnotes

```markdown
Text with a footnote[^1].

[^1]: Footnote content.

Inline footnote.^[This is inline.]
```

---

## Full Example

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

> [!important] Key deadline
> The first milestone deadline is ==January 30==.

## Tasks

- [x] Initial planning
- [ ] Development phase
  - [ ] Backend implementation
  - [ ] Frontend design

## Notes

The algorithm uses $O(n \log n)$ sorting. See [[Algorithm Notes#Sorting]].

```mermaid
graph TD
  A["Requirements analysis"] --> B["Design"]
  B --> C["Implementation"]
  C --> D["Testing"]
```

Reviewed in [[Meeting Notes 2024-01-10#Decisions]].
```

---

## References

- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown)
- [Internal links](https://help.obsidian.md/links)
- [Embed files](https://help.obsidian.md/embeds)
- [Callouts](https://help.obsidian.md/callouts)
- [Properties](https://help.obsidian.md/properties)
