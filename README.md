# Knowledge Graph Skill

Codex skill for creating, querying, updating, and validating source-grounded project knowledge graphs stored in `knowledge/`.

The skill writes Obsidian-flavored Markdown with YAML frontmatter, wikilinks, callouts, Mermaid diagrams, update logs, and source references. It is designed to help agents use existing project documentation before answering project-context questions or making substantial code and design changes.

## Repository Layout

```text
.
├── README.md
└── skills/
    └── knowledge-graph/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── note-templates.md
            ├── obsidian-syntax.md
            └── project-types.md
```

The installable skill is `skills/knowledge-graph/`. The root README is repository documentation only.

## What The Skill Does

- Initializes a `knowledge/` graph for software, administrative, legal, research, personal, or general projects.
- Searches an existing `knowledge/` graph before answering project-context questions.
- Updates affected notes after source files or documents change.
- Validates graph health, including broken wikilinks, stale notes, missing frontmatter, empty sections, and orphaned source references.
- Keeps generated notes concise, linked, and verifiable against source material.

## Install Locally

Copy or symlink the skill directory into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/knowledge-graph "${CODEX_HOME:-$HOME/.codex}/skills/knowledge-graph"
```

Then restart Codex or reload skills so `$knowledge-graph` is discoverable.

## Use

Example prompts:

```text
Use $knowledge-graph to initialize documentation for this project.
Use $knowledge-graph to check the knowledge graph for stale notes and broken links.
Use $knowledge-graph to explain how authentication works before changing it.
Use $knowledge-graph to update docs after these API changes.
```

## Development

Validate the skill after edits:

```bash
python3 /Users/jiaqi/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/knowledge-graph
```

The skill content should remain inside `skills/knowledge-graph/`. Keep root-level files focused on repository documentation and project metadata.
