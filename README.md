# Remesas Internas - BA Knowledge Base

Documentation repository for Sanba Development's Business Analyst engagement with BanReservas (via Wepsys) on the **remesas-internas** government stimulus check management system.

## Project Context

- **Client**: BanReservas (Dominican Republic)
- **Partner**: Wepsys (development partner)
- **Consultant**: Sanba Development (BA services)
- **Team**: Erick, Gabriella
- **Phase**: Phase 2 Requirements

## Repository Structure

```
remesas-internas/
├── .claude/commands/     # AI agent slash commands
├── docs/
│   ├── context/          # Background on existing system
│   ├── requirements/     # Formal requirements (REQ-xxx)
│   ├── prd/              # Product Requirements Documents
│   ├── user-stories/     # User stories with Gherkin (US-xxx)
│   ├── decision-log/     # Decision records (DL-xxx)
│   └── test-cases/       # Test cases (TC-xxx)
├── meetings/
│   ├── raw/              # Unprocessed notes, transcripts
│   └── processed/        # Refined notes, extracted items
├── assets/
│   ├── diagrams/         # Mermaid diagrams, architecture
│   └── mockups/          # UI mockups, screenshots
├── templates/            # Document templates
├── sensitive/            # PII files (gitignored)
├── data/                 # CSV data files
├── SECURITY.md           # Security guidelines
└── README.md             # This file
```

## AI Agent Commands

This repository is designed for use with Claude Code. Available slash commands:

| Command | Purpose |
|---------|---------|
| `/ba` | Business Analyst - process notes, create requirements & user stories |
| `/pm` | Product Manager - PRDs, prioritization, scoping |
| `/security` | Security Reviewer - flag risks, corruption loopholes, PII |
| `/qa` | QA Analyst - test cases, acceptance criteria validation |
| `/docs` | Documentation Writer - formatting, cross-references |
| `/process-meeting` | Workflow: raw notes → processed + action items |

## Workflow

```mermaid
flowchart LR
    A[Meeting] --> B[Raw Notes]
    B --> C[Process /ba]
    C --> D[Requirements]
    D --> E[Security Review /security]
    E --> F[User Stories]
    F --> G[PRD /pm]
    G --> H[Test Cases /qa]
```

1. **Meeting** → Raw notes captured in `/meetings/raw/`
2. **Process** → BA agent extracts requirements, decisions, action items
3. **Requirements** → Formal docs in `/docs/requirements/`
4. **Security Review** → Flag concerns, complete checklists
5. **User Stories** → Stories with Gherkin in `/docs/user-stories/`
6. **PRD** → Product docs in `/docs/prd/`
7. **Test Cases** → Test specs in `/docs/test-cases/`

## Document Metadata

All documents use YAML frontmatter for tracking:

```yaml
---
id: REQ-001
title: "Example Requirement"
status: draft | review | approved | deprecated
shareable: true | false
sensitivity: public | internal | confidential
author: erick | gabriella
created: 2026-02-01
updated: 2026-02-01
security_review: pending | passed | flagged
related: [REQ-002, US-001]
tags: [batch-processing, validation]
---
```

## Naming Conventions

- **Documents**: ID-based (`REQ-001`, `US-001`, `TC-001`)
- **Meetings**: Date-based (`2026-02-01-kickoff.md`)
- **Diagrams**: Mermaid in Markdown (AI-readable, version controlled)
- **Data**: CSV format for AI processing

## Security

See [SECURITY.md](SECURITY.md) for:
- Security principles and guidelines
- PII handling procedures
- Corruption risk awareness
- Security checklist for features

**Important**: Files with PII go in `/sensitive/` (gitignored).

## Getting Started

1. Clone the repository
2. Review existing context in `/docs/context/`
3. Use templates from `/templates/` for new documents
4. Apply appropriate slash command for your task
5. Always run `/security` review before finalizing features
