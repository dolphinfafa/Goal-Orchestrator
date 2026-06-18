# Product Plan

## Product Thesis

Goal Orchestrator is not a todo app. It is a coordination layer for humans and AI agents working toward explicit goals.

The product should answer:

- What goal are we trying to achieve?
- What steps are required?
- Which steps are ready now?
- Who owns each step?
- What is blocked, waiting for review, or waiting for human input?
- What changed, who changed it, and why?
- What artifacts prove progress?

## Primary User Problem

The user may have multiple agents running in different places, such as a remote Claude session on a server and a local Codex session on a laptop. During execution, those agents often need human intervention:

- approve a command,
- choose between options,
- provide missing information,
- review a diff,
- confirm a plan,
- inspect an artifact,
- resolve a conflict,
- complete a login or external action.

Without a coordination product, the human must keep switching between tools and terminals. Goal Orchestrator centralizes those intervention points in one frontend.

## Core Concepts

### Goal

A high-level outcome owned by a human or team.

Examples:

- Build the first MVP of Goal Orchestrator.
- Produce a market research report.
- Refactor a service safely.

### Task

A specific step under a goal.

Each task should have:

- title,
- description,
- status,
- assignee,
- dependency list,
- definition of done,
- review requirement,
- artifacts,
- event history.

### Assignee

An assignee can be:

- `human:<id>`
- `agent:<id>`

Agents may include local Codex, remote Claude, or future specialized agents.

### Human Action Request

A structured request from an agent to a human.

Examples:

- approval request,
- review request,
- choice request,
- missing input request,
- credential or external action request,
- conflict resolution request.

The frontend should show these in a single "waiting for me" inbox.

## Suggested Status Model

For goals:

- `draft`
- `planning`
- `active`
- `blocked`
- `completed`
- `cancelled`

For tasks:

- `planned`
- `ready`
- `in_progress`
- `blocked`
- `waiting_for_human`
- `needs_review`
- `changes_requested`
- `done`
- `cancelled`

For human action requests:

- `pending`
- `submitted`
- `cancelled`
- `expired`

## MVP Scope

### In Scope

- Create goals manually.
- Ask AI to propose a task breakdown.
- Edit and approve the task breakdown.
- Store goals, tasks, dependencies, events, artifacts, and human action requests.
- Expose MCP tools for agents to:
  - list assigned tasks,
  - claim work,
  - update task status,
  - add notes,
  - submit artifacts,
  - create human action requests,
  - poll for human action results.
- Frontend views:
  - goal list,
  - goal detail with task DAG/list,
  - "waiting for me" inbox,
  - task review page,
  - agent status page.

### Out Of Scope For MVP

- Fully autonomous execution of arbitrary tasks.
- Perfect terminal-output parsing for all third-party agents.
- Browser automation for closed official agent UIs.
- Complex org permissions.
- Multi-tenant SaaS hardening.

## Architecture Direction

Start with a small, explicit architecture:

- Backend API service.
- SQLite for local-first development, with a path to PostgreSQL.
- MCP server for agent integration.
- Frontend web app for human operations.
- Event log for traceability.

Avoid over-designing distributed scheduling early. The first reliable product loop is:

1. Human creates a goal.
2. AI proposes tasks.
3. Human approves or edits tasks.
4. Agent polls MCP for assigned ready tasks.
5. Agent works and updates state.
6. Agent creates human action request if it needs input or review.
7. Human responds in frontend.
8. Agent resumes and submits artifacts.

## Product Principles

- Human decisions should be explicit and traceable.
- Agents should not stall silently in terminals when they need human input.
- Every task should have a definition of done.
- Dependencies should determine readiness.
- Review should be a first-class state, not an afterthought.
- Natural-language terminal scraping is a fallback, not the primary protocol.
- The system should make partial progress visible.
- The product should help a new agent take over from existing state.

## Open Questions

- Should the first backend be Python/FastAPI or TypeScript/Node?
- Should the frontend live in the same repo as the backend or in an app subfolder?
- What is the first supported agent integration: Codex local, remote Claude wrapper, or generic MCP-only agents?
- How much of goal decomposition should be stored as structured plan data versus prompt transcripts?
- What artifact types are required first: files, diffs, screenshots, logs, links, or command output?
