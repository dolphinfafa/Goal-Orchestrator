# Handoff Workflow

## Purpose

This workflow keeps the project easy to resume when a session gets long, context is compacted, or another agent takes over.

## When To Write A Milestone

Write a Markdown file under `milestones/` when:

- session context is getting large,
- implementation reaches a meaningful checkpoint,
- assumptions or decisions changed,
- a risky operation was performed,
- a new agent or human needs to continue the work,
- work is paused with unresolved risks.

## Filename Format

Use:

```text
YYYY-MM-DD-short-topic.md
```

Example:

```text
2026-06-18-initial-product-planning.md
```

## Milestone Template

```md
# Milestone: <title>

## Date

YYYY-MM-DD

## Current State

What exists now.

## Completed

- Concrete completed items.

## Decisions

- Durable decisions and why they were made.

## Validation

- Commands, checks, reviews, or reasoning already performed.

## Risks And Assumptions

- Known unknowns, risks, and assumptions.

## Next Steps

- Safest next actions in order.
```

## Update Rule

Do not use milestones as a replacement for updating durable docs. If a milestone records a durable decision, also update the relevant workflow, architecture, or product document.
