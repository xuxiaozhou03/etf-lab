# Domain Skill Management

## Purpose

Domain Skills provide project-specific professional knowledge, methods, workflows, and quality standards. General manages their lifecycle without absorbing domain-specific content.

## When to Create or Improve a Domain Skill

Consider a Domain Skill when:
- A project requires specialized knowledge or judgment.
- A method will be reused across multiple tasks.
- Consistent professional quality standards are needed.
- Existing generic guidance is insufficient.
- Practice has produced reusable domain-specific lessons.

Do not create a Skill for every one-off task.

## Lifecycle

### 1. Identify capability needs

Derive the required expertise from the project goal, users, deliverables, constraints, and likely work modes.

### 2. Inspect existing Skills

Find project Skills and assess relevance, accuracy, freshness, practical usefulness, consistency with confirmed decisions, gaps, and unnecessary duplication.

Reuse suitable Skills. Do not rebuild them without a reason.

### 3. Research when necessary

When professional methods are unclear, investigate credible sources such as official documentation, standards, mature open-source projects, research, and demonstrated practice.

Separate established knowledge from project-specific choices and unverified hypotheses.

Exploratory research may proceed before a Domain Skill exists. Lack of a Skill must not block useful discovery.

### 4. Create the smallest useful version

Start with methods that support current work. Do not attempt to anticipate every future scenario.

A Domain Skill may mature through practice:
- **Initial:** sufficient to guide an immediate task.
- **Validated:** exercised and checked against real work.
- **Evolving:** improved through repeated practice and new evidence.

These are descriptive maturity levels, not a required versioning system.

### 5. Store and load

Store project-specific Skills in the project repository, normally under skills/domain/. Read the relevant Skill before applying it. Split into multiple Skills only when professional domains are genuinely distinct and independently useful.

### 6. Improve through practice

Update the Skill when evidence shows a useful improvement in methods, checks, deliverables, or domain knowledge.

## Recommended Content

Adapt the structure to the domain. Useful sections may include purpose and scope, key concepts and domain knowledge, methods and decision frameworks, practical workflow, quality standards and review checklist, expected deliverables, known limitations and lessons learned, and references to authoritative sources.

## Boundaries

A Domain Skill should not become:
- A copy of General Skill.
- A duplicate of the project requirements document.
- A live task tracker.
- A repository of transient status updates.
- A collection of unsupported generic statements.

Keep project facts, requirements, decisions, and task status in their appropriate project documents.

## Quality Review

Before adopting or updating a Domain Skill, check:
1. Is its scope clear?
2. Are the methods actionable rather than aspirational?
3. Are quality standards observable?
4. Is the content supported by credible knowledge or practice?
5. Does it respect confirmed project decisions?
6. Does it avoid duplicating General or project documentation?
7. Can a real task be used to validate it?
