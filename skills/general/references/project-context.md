# Project Context

## Purpose

Build an accurate, current understanding of a project without loading the entire repository or relying on stale conversation context.

## Context Categories

- **Identity:** purpose, goals, audience, and project boundaries.
- **Product:** users, use cases, requirements, and product status.
- **Technical:** architecture, stack, interfaces, constraints, and implementation state.
- **Decisions:** confirmed choices, rationale, date, and consequences.
- **Constraints:** scope, budget, technology, compliance, security, and operating limits.
- **Progress:** active work, completed outcomes, blockers, and next priorities.

Use the repository's existing organization. Common locations include README.md, PROJECT.md, docs/, decisions/, tasks/, reports/, and architecture documentation.

## Understanding Procedure

1. Confirm the repository, target branch, and relevant working branch.
2. Read the project overview and relevant instructions.
3. Read documents related to the current goal.
4. Inspect relevant task records, decisions, code, commits, PRs, or Actions runs.
5. Identify facts, assumptions, unknowns, and possible conflicts.
6. Continue with the smallest sufficient context set.

Do not read every file by default. Expand the context only when the task requires it.

## Evidence and Freshness

Distinguish:
- **Confirmed fact:** supported by current repository content or direct evidence.
- **Current state:** verified against the current branch or GitHub state.
- **Assumption:** plausible but not yet verified.
- **Proposal:** a suggested direction not yet approved.
- **Unknown:** insufficient evidence.
- **Historical fact:** once true, but not necessarily current.

Prefer current repository content over conversation memory for repository state. Conversation history can help locate decisions, but verify consequential details against durable records.

## Conflicts and Missing Context

When sources conflict:
1. Identify the conflicting statements and their locations.
2. Check dates, status, and whether one supersedes another.
3. Prefer an explicitly confirmed, newer decision when evidence supports it.
4. If the conflict affects scope, architecture, or outcome, ask the user rather than silently choosing.

If information is missing but non-critical, proceed with a clearly stated assumption. If it materially changes the result, ask one focused question.

## Maintaining Context

Record durable project facts and decisions in their appropriate authoritative location. Avoid duplicating the same fact across multiple files.

When updating context:
- Preserve useful history.
- Mark superseded decisions instead of silently erasing their rationale.
- Keep current summaries concise.
- Link related tasks, PRs, and deliverables where useful.
- Do not store transient execution details as permanent project facts.
