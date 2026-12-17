# Project Skills

A reusable, project-independent AI work system for web-based ChatGPT and GitHub collaboration.

Project Skills separates general work methods from project-specific expertise:

- **General Skill** defines how to understand projects, select work methods, coordinate execution, validate outcomes, and improve the system.
- **Domain Skills** provide specialized knowledge and workflows and live in their respective project repositories.
- **Project context** preserves project facts, decisions, constraints, and progress.
- **GitHub** provides durable storage, change management, automation, and publication.

## General Skill

The entry point is [skills/general/SKILL.md](skills/general/SKILL.md).

Detailed guidance is progressively loaded from:

- [Project context](skills/general/references/project-context.md)
- [Domain Skill management](skills/general/references/domain-skill.md)
- [Workflow selection](skills/general/references/workflow.md)
- [Task management](skills/general/references/task-management.md)
- [GitHub collaboration](skills/general/references/github-collaboration.md)
- [Quality and delivery](skills/general/references/quality-delivery.md)
- [Evolution](skills/general/references/evolution.md)

## Architecture

- [Architecture overview](docs/architecture.md)
- [Design principles](docs/design-principles.md)

## Project Adoption

A project using this system should keep its own project context, task records, and Domain Skills in its repository. The shared repository provides the General Skill; it does not centralize every project's professional knowledge.

The system is intentionally lightweight. Adopt only the files and mechanisms that add value to the project.
