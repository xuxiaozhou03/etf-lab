# Project Skills Architecture

## Purpose

Project Skills provides a reusable general work system for web-based ChatGPT and GitHub collaboration. It is designed to work across projects without imposing a domain-specific workflow or requiring a separate project-management platform.

## Conceptual Layers

### General Skill

The shared entry point and work coordinator. It understands project context, identifies task needs, selects work modes, manages Domain Skill use, and coordinates execution, validation, delivery, and evolution.

### Domain Skill

Project-owned professional methods. A Domain Skill contains the expertise, workflows, standards, and lessons required by a specific project or professional domain.

### Project Context

The durable facts needed to work correctly: project identity, product requirements, architecture, constraints, decisions, progress, and task records.

### GitHub Collaboration

The persistence and delivery mechanism:
- Repository: source of truth for project artifacts and history.
- Pull Request: bounded change and review record.
- Actions: deterministic automation for checks, tests, builds, and deployment.
- Pages: public presentation of selected deliverables.

## Work Cycle

User goal → project understanding → task assessment → Domain Skill assessment or creation → workflow selection → execution → verification → GitHub persistence and delivery → evidence-based evolution.

This is a conceptual loop, not a mandatory sequence. Simple work may bypass planning or task tracking. Complex work may repeat research, design, implementation, and validation.

## Responsibility Boundaries

ChatGPT is the primary reasoning and work actor. GitHub preserves project knowledge and changes. Actions perform repeatable machine operations; they are not a general AI execution engine. Pages displays selected public results and does not replace source records in the repository.

The user retains authority over consequential product, scope, architecture, security, data, permission, and cost decisions.

## Repository Layout

    README.md
    skills/
      general/
        SKILL.md
        references/
          project-context.md
          domain-skill.md
          workflow.md
          task-management.md
          github-collaboration.md
          quality-delivery.md
          evolution.md
    docs/
      architecture.md
      design-principles.md
    examples/

Each project repository owns its Domain Skill, project context, task records, source code, reports, and deliverables. The exact project layout is adapted to its needs.

## Progressive Loading

SKILL.md is the entry point and contains core rules plus a reference index. Detailed procedures live in separate reference files and are loaded only when relevant to the current task.

This keeps the general entry concise and avoids loading unrelated guidance into every task.
