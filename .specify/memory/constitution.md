<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- Modified principles: 5 added
- Added sections: Technical Stack, Quality Requirements
- Removed sections: None
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->
# Speckit Constitution

## Core Principles

### I. Write tests first (TDD approach)
TDD is mandatory. Tests must be written and approved by the user, and they must fail before implementation begins. The Red-Green-Refactor cycle is strictly enforced.

### II. Use Python 3.12+ with type hints everywhere
All Python code must be compatible with Python 3.12+ and include type hints for all function signatures and variables.

### III. Keep code clean and easy to read
Code should be well-structured, with comments where necessary, and must follow a consistent style guide (e.g., PEP 8).

### IV. Document important decisions with ADRs
All significant architectural decisions must be documented in Architecture Decision Records (ADRs).

### V. Follow essential OOP principles: SOLID, DRY, KISS
Code must adhere to SOLID, Don't Repeat Yourself (DRY), and Keep It Simple, Stupid (KISS) principles.

## Technical Stack

The following technical stack is mandated for this project:
- **Programming Language**: Python 3.12+
- **Package Manager**: UV
- **Testing Framework**: pytest
- **Version Control**: Git

## Quality Requirements

The following quality gates must be met:
- All tests must pass before merging code.
- A minimum of 80% code coverage must be maintained.
- Use dataclasses for data structures to ensure type safety and clarity.

## Governance

This constitution is the single source of truth for project standards and supersedes all other practices. Amendments require a documented proposal, team approval, and a clear migration plan. All pull requests and code reviews must verify compliance with this constitution.

**Version**: 1.0.0 | **Ratified**: 2025-11-22 | **Last Amended**: 2025-11-22