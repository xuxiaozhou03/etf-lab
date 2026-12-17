# Task Management

## Purpose

Use lightweight repository files to track work that needs continuity, traceability, or staged delivery.

GitHub Issues are not the task management system. Task records live in the project repository.

## When to Create a Task Record

Create a task record when work spans multiple sessions or stages, has independent acceptance criteria, needs explicit dependencies or blocker tracking, requires durable status history, or produces a significant deliverable or coordinated changes.

Do not create a task file for every small edit or one-off answer.

## Suggested Layout

    tasks/
    ├── index.md
    ├── TASK-001.md
    └── archive/

Adapt the layout to project size. Keep a stable unique task ID.

## Required Task Information

A tracked task should include:
- ID and title.
- Background and objective.
- Acceptance criteria.
- Current status.
- Append-only status history.
- Key execution notes.
- Verification evidence.
- Deliverables.
- Related PRs, commits, Actions runs, reports, and dependencies where relevant.

## Status Vocabulary

Recommended states:

- pending: recorded, not yet started.
- analyzing: understanding, researching, or planning.
- awaiting_confirmation: waiting for a consequential user decision.
- in_progress: actively being executed.
- verifying: checking the result against acceptance criteria.
- blocked: unable to proceed because of a dependency, permission, missing information, or other blocker.
- completed: acceptance criteria met and required delivery completed.
- cancelled: explicitly cancelled with a reason.

Projects may extend the vocabulary while preserving clear meanings.

## Append-Only Status History

Every status transition must append an event. Never update the current status while discarding its history.

Each event must record a timestamp with an explicit timezone, previous and new status, and reason or triggering event. Record the actor or relevant evidence when useful.

Use actual timestamps and actual reasons. Never fabricate historical events.

Transitions need not follow one rigid path. A task may move to blocked, resume, return to implementation, or be reopened. Preserve all prior events.

## Task and PR Lifecycle

A task may have multiple PRs; a PR may relate to multiple tasks. Record the relationship explicitly.

Do not equate task status with PR status, PR creation with completion, passing Actions with user acceptance, or PR merge with successful publication.

A PR may contain task-file updates. If the task is not complete until merge or publication, do not mark it completed prematurely. After the required event, update the task record and append the corresponding status event in a follow-up commit or appropriate repository change.

If a PR is the final deliverable and merge is not required, completion may be based on its explicit acceptance criteria. State the completion condition in the task.

## Completion

Mark a task completed only when:
1. Acceptance criteria are met.
2. Required verification has actually been performed.
3. Necessary delivery is complete.
4. Durable records and links are updated.

When reopening a completed task, preserve the original completion history and append a new transition with its reason.

## Index and Archiving

Use tasks/index.md for a concise current overview and links to task files. Archive old records only when useful; never delete history merely to simplify the index.
