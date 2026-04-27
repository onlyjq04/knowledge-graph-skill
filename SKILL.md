---
name: knowledge-graph
description: Manage, query, and validate structured knowledge graphs stored in a `knowledge/` directory. Use this skill whenever the user mentions knowledge graph, knowledge base, project docs, technical documentation, architecture docs, ADR, information archiving, note organization, document management, Obsidian notes, or wants to initialize, update, query, or audit notes under `knowledge/`. Also trigger when the user asks about system architecture, module documentation, flow documentation, API contracts, deployment docs, known issues, organizational policies, legal cases, research notes, personal knowledge management, or any structured documentation in a project that uses a knowledge graph. Always use this skill before implementing non-trivial changes if a `knowledge/` directory exists.
---

# Knowledge Graph Skill

Manage a project's knowledge graph under `knowledge/` — a structured, interconnected documentation system using **Obsidian-flavored Markdown** with wikilinks, callouts, frontmatter properties, tags, and Mermaid diagrams.

This skill adapts to any project type: **software projects** (codebases), **administrative/organizational** (policies, procedures), **legal** (cases, contracts), **research** (papers, data), **personal** (notes, journals), or **general** (mixed content).

## Why Obsidian Format

The knowledge graph is designed to be opened in Obsidian (or any Obsidian-compatible tool). Obsidian-specific syntax adds structure and discoverability:
- **Frontmatter properties** — machine-readable metadata (title, tags, aliases, date)
- **Wikilinks** — `[[category/note-name]]` for internal graph navigation
- **Callouts** — `> [!note]` / `> [!warning]` / `> [!success]` for visually distinct information blocks
- **Tags** — `#tag` or frontmatter `tags` for filtering and search
- **Mermaid diagrams** — Flowcharts, sequence diagrams, and architecture graphs
- **Embeds** — `![[image.png]]` to inline referenced content

Read `references/obsidian-syntax.md` for the full syntax reference.
Read `references/project-types.md` for project type detection rules and type-specific conventions.

## Project Type Adaptation

The skill automatically detects the project type from the workspace context (file types, directory names, existing documents). It then selects the appropriate directory structure, field names, and templates.

| Detected Type | Typical Context | Directory Structure |
|---|---|---|
| **Software** | `package.json`, `.git`, code files | `01-system/02-modules/03-flows/04-api/05-deployment/06-issues/07-decisions/` |
| **Administrative** | `.docx`, `.pdf`, org docs | `01-overview/02-departments/03-processes/04-policies/05-contacts/06-issues/07-decisions/` |
| **Legal** | Contracts, case files, legal terms | `01-overview/02-cases/03-clauses/04-contracts/05-regulations/06-issues/07-decisions/` |
| **Research** | Datasets, papers, notebooks | `01-overview/02-topics/03-methods/04-data/05-findings/06-issues/07-decisions/` |
| **Personal** | Markdown notes, journals | `01-overview/02-projects/03-areas/04-resources/05-notes/06-issues/07-decisions/` |
| **General** | Mixed or ambiguous content | `01-overview/02-topics/03-processes/04-references/05-assets/06-issues/07-decisions/` |

If the user explicitly states the project type, use that instead of auto-detection.

Read `references/project-types.md` for full detection rules and per-type field name mappings.

## Core Operations

This skill supports four operations. Determine which one the user needs based on their request:

| Operation | User Intent | Command Equivalent |
|---|---|---|
| **Init** | "初始化知识图谱" / "create knowledge graph" / "set up project docs" / "整理我的笔记" | `kg-init` |
| **Update** | "更新知识图谱" / "docs are stale" / "code changed, update docs" / "文件变了更新文档" | `kg-update` |
| **Query** | "查一下知识图谱" / "what does X do" / "how does Y work" / "给我讲一下 Z" | `kg-query` |
| **Validate** | "检查知识图谱" / "docs health check" / "broken links" / "audit knowledge" | `kg-validate` |

## Init — Initialize or Refresh

When creating or rebuilding the knowledge graph from scratch:

1. **Detect project type**: Scan the workspace for signals (see `references/project-types.md` for detection rules). If the user states a type explicitly, use that.
2. **Read existing context**: `package.json`, `README`, `CLAUDE.md`, project instructions, or any organizational docs. Also read existing `knowledge/` notes if present.
3. **Select directory structure**: Use the structure for the detected project type (see Project Type Adaptation table above).
4. **Create the directory structure** under `knowledge/`.
5. **Create high-value notes** following the templates in `references/note-templates.md`:
   - Select the template matching the detected project type
   - Software: system overview, components, processes, interfaces, operations, issues, decision records
   - Administrative: overview, departments, processes, policies, contacts, issues, decisions
   - Legal: overview, cases, clauses, contracts, regulations, issues, decisions
   - Research: overview, topics, methods, data, findings, issues, decisions
   - Personal: overview, projects, areas, resources, notes, issues, decisions
   - General: overview, topics, processes, references, assets, issues, decisions
6. **Write `00-index.md`** as the master navigation page with a quick reference table.
7. **Cross-link everything** using Obsidian wikilinks: `[[category/note-name]]`.
8. **Add Obsidian frontmatter** to every note (title, description, date, tags, aliases).
9. **Use Mermaid diagrams** instead of ASCII art for architecture and flow diagrams.
10. **Use callouts** (`> [!note]`, `> [!warning]`, `> [!success]`) for important blocks.
11. **Verify claims against source material.** Do not guess. Source material may be code, documents, data, or any project files.

Rules:
- **Respect existing directories**: If `knowledge/` already exists, detect and use its actual directory names. Never rename or recreate directories to match a template.
- Do not create one note per source file. Prefer topic-level and flow-level notes.
- Every note must have: Purpose, References (or type-specific equivalent), Related Notes, Key Facts (or type-specific equivalent), Open Questions (or type-specific equivalent), Update Log, last_verified.
- Every note must have **YAML frontmatter** with at least `title`, `description`, `date`, `tags`.
- Keep notes concise. Use tables and Mermaid diagrams.
- Read `references/note-templates.md` for full templates.
- Read `references/obsidian-syntax.md` for Obsidian syntax reference.
- Read `references/project-types.md` for project type conventions.

Output: detected project type, list of notes created, notes updated, coverage gaps, and areas needing human review.

## Update — After Changes

When files have changed and the knowledge graph needs to stay in sync:

1. **Detect project type** (if not already known from Init).
2. **Identify changes** using the best available method:
   - If the project has git: `git diff` (staged + unstaged) to identify changed paths
   - If no git: compare file modification times, or accept the user's explicit change list
   - If the user says "文件有变化" without specifics, ask for the changed files or scan for recently modified files
3. **Map changes to notes** using the references listed in each note.
4. **Assess severity**:
   - **Patch**: typo, comment, test-only → update `last_verified` only
   - **Minor**: internal refactor, new helper, config tweak, policy update → update content + `last_verified`
   - **Major**: new module, API change, behavior change, new policy, architectural shift, new case → full update + cross-link review + possible new Decision Record
5. **Update each affected note**:
   - Update content to reflect new reality
   - Update `last_verified` to today's date
   - Add Update Log entry: `| YYYY-MM-DD | Brief change description | Severity — scope |`
   - Review and update Related Notes, Key Facts/Open Questions
   - Ensure frontmatter `date` is current; update `tags` if the note's nature changed
6. **Impact analysis**: Does this change affect other topics, flows, or contracts? Update those notes too even if their source files didn't change.
7. **Sync `00-index.md`**: add new notes, remove deleted ones, reorganize categories.
8. **Stale note detection**: flag notes referencing deleted/renamed source paths or documents.

Rules:
- Only update notes related to changed references and their dependents.
- If a change introduces a new architectural or strategic decision, create a Decision Record under `knowledge/07-decisions/`.
- If a topic/concept is removed, don't delete immediately — mark deprecated or move to archive section.
- Maintain Obsidian formatting: frontmatter, wikilinks, callouts, Mermaid diagrams.
- Read `references/project-types.md` for per-type field names and update conventions.

Output: changed paths → notes mapping, severity assessment, updated notes, new cross-links, stale notes detected, new Decision Records created.

## Query — Context Research

When the user asks about any topic, module, flow, or needs context before taking action:

1. **Read `knowledge/00-index.md`** first to identify relevant categories and notes.
2. **Read relevant knowledge notes** — follow wikilinks from the index.
3. **Read source material** to verify claims found in notes. Source material may be code, documents, data, legal texts, or any referenced files. Notes are authoritative only when verified.
4. **Check Decision Records and known issues** for constraints and risks.

Return structured findings:
1. **Relevant Knowledge Notes** — with relevance score (High/Medium/Low)
2. **Relevant References** — specific files, documents, or data ranges where applicable
3. **Constraints** — what must or must not be done
4. **Open Questions** — applicable concerns with mitigation suggestions
5. **Recommended Path** — step-by-step, annotated with confidence:
   - **[Confirmed]** — directly supported by source material or Decision Record
   - **[Inferred]** — logically follows from confirmed facts
   - **[Speculative]** — plausible but needs validation
6. **Knowledge Gaps** — if the graph lacks context, state what's missing and which source files to read

Rules:
- Do not modify files.
- Do not invent facts. If unsure, say "未确认" and point to the source file to check.
- If notes contradict source material, trust the source and flag the stale note.
- If the query involves a flow or process, trace it end-to-end.

## Validate — Health Check

When auditing the knowledge graph for structural health:

1. **Broken links**: Scan all `.md` files for `[[...]]` wikilinks and verify targets exist.
2. **Index synchronization**: Ensure `00-index.md` references match actual files on disk.
3. **Required fields**: Every note must have: Purpose, References (or type-specific equivalent), Related Notes, Key Facts (or type-specific equivalent), Open Questions (or type-specific equivalent), Update Log, last_verified.
4. **Frontmatter check**: Every note must have YAML frontmatter with at least `title`, `description`, `date`, `tags`.
5. **Stale notes**: Flag notes with `last_verified` older than 30 days.
6. **Orphaned references**: Check if referenced files (code, documents, data) still exist in the project.
7. **Empty sections**: Flag headers with no content.
8. **Mermaid syntax**: Flag malformed Mermaid blocks (optional).

Output a health report with counts, specific issues, and recommendations.

Rules:
- Do not modify files during validation.
- Be exhaustive — check every `.md` under `knowledge/`.
- Distinguish errors (broken links, missing fields) from warnings (stale dates).

## General Rules

1. Prefer topic-level and flow-level notes over file-level notes.
2. Use Obsidian wikilinks `[[category/note-name]]` for cross-references.
3. Add YAML frontmatter to every note for metadata and discoverability.
4. Use Mermaid diagrams for architecture and flow (not ASCII art).
5. Use callouts (`> [!type]`) for warnings, tips, success blocks, and important notes.
6. Use tags (`#tag` or frontmatter `tags`) to categorize notes.
7. Verify claims against source material — never guess.
8. Keep notes concise. Every paragraph answers a specific question.
9. Maintain `00-index.md` as the single source of navigation truth.
10. Read `references/note-templates.md` for the full note and Decision Record templates.
11. Read `references/obsidian-syntax.md` for the complete Obsidian syntax reference.
12. Read `references/project-types.md` for project type detection, directory structures, and field name mappings.
