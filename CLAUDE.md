# Claude Instructions - Remesas Internas

## Project Overview

This repository contains the knowledge base and requirements documentation for the "Remesas Internas" project for BanReservas. The documentation is maintained in Spanish for client-facing materials.

## Commands

### `/pending`

When the user types `/pending`, read and display the contents of `PENDING.md` in the repository root. This file contains a checklist of pending tasks that can be marked as complete.

To mark an item as complete:
1. Change `- [ ]` to `- [x]`
2. Optionally move it to the "Completados" section at the bottom

### `/ba`

Use the Business Analyst agent for requirements analysis tasks.

### `/security`

Use the Security Reviewer agent to review requirements for security concerns.

### `/docs`

Use the Documentation Writer agent for documentation tasks.

### `/pm`

Use the Product Manager agent for prioritization and PRD creation.

## Documentation Standards

- **Language**: All client-facing documents (requirements, meeting notes) must be in Spanish
- **Author**: Current author for requirements is "Gabriella Bairan"
- **Security terminology**: Use "Riesgo de Uso Indebido" instead of "Corruption Risk"

## File Structure

```
meetings/
  raw/           # Original meeting notes
  processed/     # Analyzed meeting summaries
docs/
  requirements/
    business/    # BRQ-xxx files
    technical/   # TRQ-xxx files
    infrastructure/ # IRQ-xxx files
  user-stories/  # US-xxx files (Phase 2)
  decision-log/  # Decision records
templates/       # Document templates
```

## Requirement ID Conventions

- **BRQ-xxx**: Business Requirements (what/why)
- **TRQ-xxx**: Technical Requirements (how)
- **IRQ-xxx**: Infrastructure Requirements (with what)
- **US-xxx**: User Stories (Phase 2)
