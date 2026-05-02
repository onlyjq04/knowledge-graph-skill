# Project Types Reference

Knowledge-graph adapts its behavior based on the type of project it manages. This file defines how project type detection works and what structures are recommended for each type.

## Contents

- Type Detection
- Directory Structure by Type
- Field Name Mapping
- Field Descriptions by Type
- Decision Records
- Examples

---

## Type Detection

During **Init** and **Update**, the skill auto-detects the project type by scanning the workspace. Detection is heuristic — it looks for the strongest signal.

### Detection Signals (in priority order)

| Priority | Signal | Type |
|---|---|---|
| 1 | `package.json` OR `.git` with >20% `.ts/.js/.py/.go/.rs/.java` files | **Software** |
| 2 | `.docx` / `.pdf` / `.xlsx` / `.pptx` OR directories like `policies/`, `procedures/`, `hr/`, `finance/` | **Administrative** |
| 3 | Files with legal terms (contract, agreement, clause, litigation, court) OR `cases/`, `contracts/` directories | **Legal** |
| 4 | `.ipynb` / CSV / datasets OR `experiments/`, `papers/`, `datasets/` directories | **Research** |
| 5 | Only `.md` files with diary/journal patterns OR `journal/`, `daily/` directories | **Personal** |
| 6 | Mixed or ambiguous — no strong signal | **General** |

### Override

If the user explicitly states the project type (e.g., "this is a legal project" / "set up an administrative knowledge graph"), use the stated type regardless of auto-detection.

---

## Directory Structure by Type

### Software

```
knowledge/
├── 00-index.md
├── 01-system/          # System overview, architecture, tech stack
├── 02-modules/         # Major components, modules, services
├── 03-flows/           # End-to-end flows, pipelines, workflows
├── 04-api/             # API contracts, protocols, integrations
├── 05-deployment/      # Deployment, infrastructure, runbooks
├── 06-issues/          # Risks, technical debt, blockers
└── 07-decisions/       # Architecture Decision Records (ADRs)
```

### Administrative

```
knowledge/
├── 00-index.md
├── 01-overview/        # Org structure, mission, high-level docs
├── 02-departments/     # Department profiles, responsibilities
├── 03-processes/       # Standard operating procedures, workflows
├── 04-policies/        # Policies, guidelines, compliance docs
├── 05-contacts/        # Key contacts, vendor info, directories
├── 06-issues/          # Open problems, bottlenecks, complaints
└── 07-decisions/       # Decision Records (policy changes, approvals)
```

### Legal

```
knowledge/
├── 00-index.md
├── 01-overview/        # Practice area, jurisdiction, firm profile
├── 02-cases/           # Case files, case summaries, litigation status
├── 03-clauses/         # Standard clauses, templates, definitions
├── 04-contracts/       # Contract types, review checklists, precedents
├── 05-regulations/     # Applicable laws, regulations, compliance
├── 06-issues/          # Open questions, disputes, risks
└── 07-decisions/       # Decision Records (strategy, settlement, filing)
```

### Research

```
knowledge/
├── 00-index.md
├── 01-overview/        # Research domain, goals, team
├── 02-topics/          # Research topics, literature reviews
├── 03-methods/         # Methodologies, protocols, tools
├── 04-data/            # Datasets, data sources, collection notes
├── 05-findings/        # Results, analyses, publications
├── 06-issues/          # Limitations, reproducibility concerns, gaps
└── 07-decisions/       # Decision Records (method choice, publication)
```

### Personal

```
knowledge/
├── 00-index.md
├── 01-overview/        # Life areas, goals, principles
├── 02-projects/        # Active projects, side projects
├── 03-areas/           # Ongoing responsibilities (health, finance, learning)
├── 04-resources/       # Books, courses, tools, references
├── 05-notes/           # Fleeting notes, journaling, ideas
├── 06-issues/          # Problems, blockers, open loops
└── 07-decisions/       # Decision Records (major life/work choices)
```

### General

```
knowledge/
├── 00-index.md
├── 01-overview/        # Project summary, scope, stakeholders
├── 02-topics/          # Core topics, concepts, domains
├── 03-processes/       # Workflows, procedures, playbooks
├── 04-references/      # Source materials, external links, citations
├── 05-assets/          # Files, templates, media, tools
├── 06-issues/          # Open problems, risks, blockers
└── 07-decisions/       # Decision Records
```

---

## Field Name Mapping

Standard notes use a core set of sections. The **display name** of each section adapts to the project type.

| Core Section | Software | Administrative | Legal | Research | Personal |
|---|---|---|---|---|---|
| **Purpose** | Purpose | Purpose | Purpose | Purpose | Purpose |
| **References** | References | Document Sources | Case Sources | Data Sources | References |
| **Related Notes** | Related Notes | Related Notes | Related Notes | Related Notes | Related Notes |
| **Key Facts** | Key Facts | Policies | Precedents | Findings | Key Facts |
| **Open Questions** | Open Questions | Open Questions | Open Questions | Limitations | Open Questions |
| **Update Log** | Update Log | Update Log | Update Log | Update Log | Update Log |
| **last_verified** | last_verified | last_verified | last_verified | last_verified | last_verified |

### Field Descriptions by Type

#### References
- **Software**: Paths to source code files, config files, build artifacts, or design docs
- **Administrative**: Paths to policy documents, forms, spreadsheets, or shared drives
- **Legal**: Paths to case files, contracts, exhibits, or legal databases
- **Research**: Paths to datasets, notebooks, papers, or raw data files
- **Personal**: Paths to books, articles, notes, or any referenced material

#### Key Facts
- **Software**: Key Facts — architectural constraints, design guarantees, or invariant rules that must always hold
- **Administrative**: Policies — rules, standards, or compliance requirements
- **Legal**: Precedents — key rulings, established interpretations, or binding principles
- **Research**: Findings — confirmed results, proven hypotheses, or established facts
- **Personal**: Key Facts — important truths, principles, or recurring patterns

#### Open Questions
- **Software**: Open Questions — technical debt, failure modes, security concerns, unresolved design choices
- **Administrative**: Open Questions — unresolved issues, process gaps, pending approvals
- **Legal**: Open Questions — disputed points, unsettled law, strategic uncertainties
- **Research**: Limitations — methodological constraints, unverified assumptions, future work
- **Personal**: Open Questions — unresolved decisions, problems to solve, things to learn

#### Decision Records
- **Software**: Decision Record (architecture, technology, design)
- **Administrative**: Decision Record (policy, org, budget)
- **Legal**: Decision Record (strategy, settlement, filing)
- **Research**: Decision Record (method, publication, collaboration)
- **Personal**: Decision Record (major choices, life decisions)

---

## Examples

### Software Note Example

```markdown
---
title: Authentication Module
description: JWT-based auth with cookie sessions
date: 2026-04-24
tags:
  - auth
  - module
---

# Authentication Module

> [!note] One-line summary
> JWT cookie-based authentication for the web application.

---

## Purpose

Provide secure, stateless authentication for all API routes and pages.

---

## References

- `lib/auth/jwt.ts` — Token creation and verification
- `lib/auth/guard.ts` — Route protection middleware
- `app/api/auth/route.ts` — Login/logout endpoints

---

## Related Notes

- [[04-api/api-contracts]] — Error responses for auth failures
- [[06-issues/known-issues]] — JWT refresh mechanism gap

---

## Key Facts

1. All auth cookies are httpOnly, sameSite=lax, 7-day expiry
2. Password hashes use scrypt with random 16-byte salt
3. Admin users have userId prefixed with `admin-`

---

## Open Questions

- No refresh token mechanism; users must re-login after 7 days
- JWT secret rotation requires coordinated deploy

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| 2026-04-24 | Initial creation | Full |

---

## last_verified

2026-04-24
```

### Administrative Note Example

```markdown
---
title: Employee Onboarding Process
description: Step-by-step onboarding for new hires
date: 2026-04-24
tags:
  - hr
  - process
---

# Employee Onboarding Process

> [!note] One-line summary
> Standard procedure for integrating new employees into the organization.

---

## Purpose

Ensure every new hire receives consistent orientation, access provisioning, and training within their first 30 days.

---

## Document Sources

- `HR/Onboarding_Checklist_v3.docx` — Master checklist
- `IT/Access_Request_Form.pdf` — System access form
- `Shared/Training_Schedule.xlsx` — Training calendar

---

## Related Notes

- [[02-departments/it-department]] — IT access provisioning details
- [[04-policies/remote-work-policy]] — Remote onboarding variations

---

## Policies

1. New hires must complete background check before first day
2. All equipment requests must be submitted 5 business days in advance
3. Buddy assignment is mandatory for the first 90 days

---

## Open Questions

- Onboarding timeline differs by region; APAC process is undocumented
- Contractor onboarding lacks a dedicated checklist

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| 2026-04-24 | Initial creation | Full |

---

## last_verified

2026-04-24
```

### Legal Note Example

```markdown
---
title: Smith v. Jones Contract Dispute
description: Breach of contract litigation, filed 2026-Q1
date: 2026-04-24
tags:
  - litigation
  - contract
---

# Smith v. Jones Contract Dispute

> [!note] One-line summary
> Breach of contract claim regarding the software development agreement dated 2025-08-15.

---

## Purpose

Track the litigation strategy, deadlines, and key documents for the Smith v. Jones matter.

---

## Case Sources

- `Cases/2026/Smith_v_Jones/Complaint.pdf` — Initial filing
- `Cases/2026/Smith_v_Jones/Contract_Agreement.pdf` — Underlying contract
- `Cases/2026/Smith_v_Jones/Correspondence/` — Email exchanges

---

## Related Notes

- [[03-clauses/termination-clause]] — Relevant contract termination language
- [[05-regulations/ucita]] — Applicable commercial code provisions

---

## Precedents

1. *Acme Corp v. Beta Ltd* (2024) — Similar SaaS contract breach, ruled for defendant
2. Firm policy: always attempt mediation before trial for contracts under $500K

---

## Open Questions

- Whether the force majeure clause applies to the server outage defense
- Client has not yet approved the settlement range

---

## Update Log

| Date | Change | Scope |
|---|---|---|
| 2026-04-24 | Initial creation | Full |

---

## last_verified

2026-04-24
```
