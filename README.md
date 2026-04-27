# Knowledge Graph Skill

An agent skill for managing structured knowledge graphs in `knowledge/` directories using Obsidian-flavored Markdown.

## Installation

Install via the [skills CLI](https://github.com/vercel-labs/skills):

```bash
# Install to current project (recommended)
npx skills add your-username/knowledge-graph-skill

# Install globally
npx skills add your-username/knowledge-graph-skill -g

# Install to specific agents
npx skills add your-username/knowledge-graph-skill -a claude-code -a opencode
```

## What It Does

This skill helps AI agents manage a project's knowledge graph — a structured, interconnected documentation system using **Obsidian-flavored Markdown** with wikilinks, callouts, frontmatter properties, tags, and Mermaid diagrams.

### Supported Project Types

| Type | Context | Structure |
|---|---|---|
| **Software** | `package.json`, code files | `01-system/02-modules/03-flows/04-api/05-deployment/06-issues/07-decisions/` |
| **Administrative** | `.docx`, `.pdf`, org docs | `01-overview/02-departments/03-processes/04-policies/05-contacts/06-issues/07-decisions/` |
| **Legal** | Contracts, case files | `01-overview/02-cases/03-clauses/04-contracts/05-regulations/06-issues/07-decisions/` |
| **Research** | Datasets, papers | `01-overview/02-topics/03-methods/04-data/05-findings/06-issues/07-decisions/` |
| **Personal** | Markdown notes, journals | `01-overview/02-projects/03-areas/04-resources/05-notes/06-issues/07-decisions/` |
| **General** | Mixed content | `01-overview/02-topics/03-processes/04-references/05-assets/06-issues/07-decisions/` |

### Core Operations

- **Init** — Initialize or rebuild the knowledge graph from scratch
- **Update** — Sync knowledge graph after code/docs changes
- **Query** — Research context from the knowledge graph
- **Validate** — Audit knowledge graph health (broken links, stale notes, etc.)

## Features

- **Auto-detects project type** from workspace context
- **Obsidian-compatible** — works with Obsidian, Logseq, and other tools
- **Cross-linked** — wikilinks connect related notes
- **Structured** — YAML frontmatter, Mermaid diagrams, callouts
- **Multi-domain** — adapts to software, legal, research, administrative, and personal projects

## Skill Structure

```
.
├── SKILL.md                          # Skill definition & instructions
└── references/
    ├── note-templates.md             # Note templates for all project types
    ├── project-types.md              # Project type detection & field mappings
    └── obsidian-syntax.md            # Obsidian Markdown reference
```

## Usage Examples

Once installed, your agent will automatically use this skill when you mention:

- "Initialize knowledge graph for this project"
- "Update docs after the API changes"
- "What does the auth module do?"
- "Check if any knowledge graph links are broken"

## References

- [Agent Skills Specification](https://github.com/vercel-labs/skills)
- [Obsidian Help](https://help.obsidian.md/)
- [Mermaid Diagrams](https://mermaid.js.org/)

## License

MIT
