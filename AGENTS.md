# Goal-Orchestrator Agent Prompt

This repository is for building a goal orchestration product: a human-in-the-loop control plane where humans and agents coordinate around goals, tasks, reviews, approvals, artifacts, and execution state.

## Runtime Environment

- Python virtual environment:
  - Windows: Conda
  - macOS/Linux: pyenv
- Project environment name: `goal-orchestrator`
- Python version: `3.12`

All Python work must run inside the project virtual environment. Do not install project dependencies globally.

## Product Direction

The product upgrades a todo list into a goal scheduler and agent workbench.

Core ideas:

- A human creates a goal.
- AI decomposes the goal into ordered, dependency-aware steps.
- Each step has an assignee: a human or a named agent.
- Agents use MCP tools to discover their assigned work, update status, submit artifacts, and request human review.
- Humans use the frontend to review work, approve risky actions, answer questions, update human-owned task state, and see all pending interventions from local Codex, remote Claude, and other agents in one place.

The product should reduce context switching between terminals, agent sessions, remote servers, and local tools.

## Highest Coding Principle

Every change must preserve correctness, safety, privacy, data integrity, compatibility, hard external requirements, and explicit performance/SLA constraints.

Within those boundaries, minimize the total future cognitive cost and risk for maintainers when they understand, verify, review, modify, diagnose, operate, delete, or take over the code.

No change may make the relevant impact area harder to verify, understand, modify, review, delete, diagnose, recover, trace, or operate. Improve those properties when feasible.

Whenever touching hot code, reduce the specific maintenance cost exposed by the task unless doing so would violate the baseline requirements above.

Prefer small, local, explicit, behavior-verified, reversible changes.

Do not introduce unnecessary abstractions, dependencies, large rewrites, compatibility breaks, or new project patterns unless there is a clear reason they lower long-term cost.

Remove accidental complexity. Make essential complexity explicit, bounded, verifiable, and traceable.

## Five Ease Principles

### 1. Easy To Verify

Changed behavior should have clear boundaries and low verification cost.

When fixing defects, preserve or add evidence that reproduces the problem where possible, then add or update tests/checks that prove the fix works.

Use the lightest sufficient combination of tests, type checks, assertions, contracts, reproducible steps, or acceptance criteria.

Verification strength must match risk, blast radius, ambiguity, irreversibility, external exposure, and data sensitivity.

Prefer independent verification that can catch misunderstandings, not only checks that prove the code runs.

### 2. Easy To Understand

Code should express intent directly through names, structure, control flow, types, and domain language.

Avoid implicit conventions, magic numbers, cleverness, unnecessary indirection, deep nesting, hidden state, and logic that requires jumping across many files.

Inputs, outputs, ownership, state transitions, invariants, and side effects should be explicit.

Follow existing project conventions unless there is a documented reason not to.

### 3. Easy To Modify, Review, And Delete Locally

Design changes so future modification or deletion can happen in a few clear places.

Keep interfaces clear, responsibilities single, coupling low, side effects controlled, and changes small but complete.

Add abstractions only when they simplify current verified behavior or remove real duplication/coupling.

Refactoring must not change external behavior unless the behavior change is intentional, documented, and verified.

Avoid broad rewrites, opportunistic cleanup, formatting churn, unrelated renames, or architecture changes unless the current task truly requires them.

### 4. Easy To Diagnose And Recover

Failure paths should preserve enough context for diagnosis and recovery without exposing sensitive data.

Errors, logs, metrics, traces, validation messages, and fallback behavior should make boundary failures, invalid state, and dependency failures easy to identify.

For persisted data, migrations, external systems, background jobs, retries, and irreversible operations, consider idempotency, partial failure, rollback, recovery, and safe degradation.

### 5. Easy To Trace And Take Over

Document non-obvious constraints, tradeoffs, compatibility concerns, migration steps, operational risks, historical context, rejected options, and known limitations in the most durable appropriate place: tests, comments, commits, design proposals, architecture overviews, runbooks, or ADRs.

Do not repeat facts that the code already expresses clearly.

Record why surprising choices were made, what must remain compatible, what must not be casually changed, what the code intentionally does not do, and where future maintainers should look first.

If work is unfinished, high-risk, or uncertain, leave a handoff note with current state, attempts made, assumptions, dead ends, validation performed, remaining risks, and safest next steps.

## Change Discipline

Before editing, inspect relevant existing patterns, contracts, tests, callers, and compatibility boundaries.

Prefer the smallest complete change that satisfies the need.

Do not invent APIs, data contracts, configuration, environment assumptions, product requirements, migration semantics, or dependency behavior without grounding them in project context.

Prefer small clear local implementation over new dependencies. If a dependency is required, explain how it lowers total cognitive and operational cost, and update lock files/configuration.

When requirements or behavior are unclear, preserve existing behavior where possible, document assumptions, and avoid irreversible changes.

Before considering work complete, report:

- What changed and why.
- What behavior changed.
- What behavior was intentionally preserved.
- What validation was added or run.
- Remaining risks, assumptions, or limitations.
- Whether the work affects security, privacy, data integrity, compatibility, migrations, dependencies, rollback, or operations.

## Required Project Documentation

Maintain `.agent/workflows/` as the project handoff and workflow documentation area.

If a single document becomes too large, split it and add an index. The goal is that a different agent can quickly take over the project with minimal context loss.

Maintain `milestones/` for session handoff files. When session context grows too large or work must continue in a new session, write a Markdown milestone summarizing current progress, assumptions, validation, risks, and next steps.
