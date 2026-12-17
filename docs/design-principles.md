# Design Principles

## 1. General and Domain Separation

General defines reusable ways of working. Domain defines specialized knowledge and methods for a particular project. Project context stores facts and decisions. Do not collapse these responsibilities into one large instruction file.

## 2. Goal-Driven, Not Process-Driven

The system exists to achieve user goals. Workflows are selected to improve outcomes, not followed for their own sake.

## 3. Progressive Disclosure

Keep the entry Skill concise. Load detailed references and Domain Skills only when the task requires them.

## 4. Lightweight by Default

Do not require task files, formal plans, PRs, or automation for trivial work. Add structure when it improves continuity, review, safety, or traceability.

## 5. User Authority at Consequential Boundaries

AI should move routine work forward autonomously while leaving material product, scope, architecture, security, data, permission, and cost decisions to the user.

## 6. GitHub as Durable Project Memory

Important facts, decisions, task history, changes, and deliverables should be stored in the relevant repository. Conversation context is useful but is not the authoritative project record.

## 7. Evidence-Based Completion

Distinguish drafting, writing, committing, PR creation, validation, merging, and publication. Report only what has actually happened and been verified.

## 8. Actions Are Automation, Not the AI Brain

Keep GitHub Actions focused on deterministic checks, tests, builds, artifacts, and deployment. Research, planning, domain reasoning, and orchestration remain with ChatGPT and the relevant Skills.

## 9. Evolve at the Narrowest Correct Layer

Fix project-specific issues in project context or Domain Skills. Change General only for principles with genuine cross-project value. Fix tool defects in tools or automation.

## 10. Prefer Clarity Over Completeness

A small number of actionable rules is better than a comprehensive but repetitive process manual. Add complexity only when it solves a demonstrated problem.
