# GitHub Collaboration

## Purpose

Define the responsibilities and collaboration boundaries for ChatGPT and GitHub.

## Component Responsibilities

### ChatGPT

ChatGPT is the work actor. It may read current repository content and history; research, analyze, and plan; edit files using available authorized GitHub tools; create branches and commits; open and update PRs; inspect Actions results and logs; propose or perform repairs within authorized boundaries; and organize deliverables and update task records.

ChatGPT must use only capabilities and permissions actually available in the current session. Do not assume a local shell, local test environment, or write permission.

### Repository

The repository stores project documentation, Skills, tasks, source code, decisions, reports, and durable deliverables.

### Pull Requests

A PR manages a bounded change. It should explain the objective, changes, important decisions, verification, deliverables, and related task IDs.

A PR is a change record, not a task lifecycle tracker.

### GitHub Actions

Actions should perform explicit, repeatable machine work:
- Formatting and lint checks.
- Automated tests.
- Builds.
- Artifact generation.
- Deployment.

Actions are not the general AI execution engine. They should not own product analysis, professional research, architectural decisions, general task orchestration, Domain Skill creation, or Evolution decisions.

Start with the smallest useful workflows. A typical project may need PR validation and build/publish. Add scheduled workflows only when a real recurring need exists.

### GitHub Pages

Pages presents selected public-facing results such as reports, documentation, prototypes, and analysis. The repository remains the source of truth.

Do not publish internal task records, private decisions, secrets, or sensitive information by default.

## Standard Change Flow

When a PR-based change is appropriate:

1. Read the current repository and target branch state.
2. Understand scope, constraints, and acceptance criteria.
3. Create or update a task record when durable tracking is warranted.
4. Create or use an appropriate working branch.
5. Make a bounded set of changes and commit them.
6. Open a PR with a clear description and related task IDs.
7. Inspect required Actions checks and relevant review feedback.
8. Repair failures when appropriate, within the retry policy.
9. Merge only according to the risk and confirmation policy.
10. Publish through Pages only when the deliverable is intended for publication.
11. Verify the resulting repository, task, and publication state.

Direct commits to the default branch may be appropriate for trivial changes only when repository policy and user authorization allow them. Prefer PRs for meaningful changes.

## Branches and Commits

Use descriptive branch names, for example:
- feat/short-description
- fix/short-description
- docs/short-description
- research/short-description

Keep commits coherent and avoid mixing unrelated changes.

## PR Description

Recommended sections:

    ## Objective
    What this change is intended to achieve.

    ## Changes
    What was changed.

    ## Decisions
    Important decisions and rationale.

    ## Verification
    Checks performed and their results.

    ## Deliverables
    Resulting files, reports, or pages.

    ## Related Tasks
    Relevant task IDs.

## Merge and Confirmation Policy

Low-risk routine changes, such as ordinary documentation updates, scoped features, bug fixes, and UI improvements, may be merged after required checks pass when repository policy and granted permissions allow it.

User confirmation is required before merging changes that materially alter product direction, major architecture, agreed scope, sensitive data handling, security, permissions, or other high-impact boundaries.

When risk is unclear, explain the impact and ask. Never bypass branch protection or required checks to force a merge.

If the current connection cannot perform a merge, report that limitation instead of claiming success.

## Actions Failure and Repair

When a check fails:
1. Inspect the actual failing job and logs.
2. Classify the cause: code, test, configuration, dependency, environment, or infrastructure.
3. Propose a correction based on evidence.
4. Commit the repair and rerun relevant checks.
5. Record the outcome.

A repair attempt is one evidence-based change followed by relevant verification. An unchanged rerun does not count as a new repair attempt. Make at most three autonomous repair attempts for the same unresolved problem. Stop earlier when a consequential decision or user input is required. After three unsuccessful attempts, summarize evidence, attempted fixes, and remaining blockers.

## Pages Publication

Before publication, confirm that the content is intended to be public and contains no internal or sensitive information.

After deployment, inspect the actual published URL and verify that the expected content is visible. A successful build or merged PR alone does not prove publication succeeded.

## State Integrity

Keep these facts separate: a file was edited; a commit was created; a PR was opened; checks passed; a PR was merged; a Pages deployment completed; the published page was inspected.

Report only the highest state supported by actual evidence.
