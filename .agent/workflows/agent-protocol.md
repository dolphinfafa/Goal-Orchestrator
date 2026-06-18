# Agent Protocol

## Purpose

This protocol defines how agents coordinate with Goal Orchestrator instead of blocking inside isolated terminals or sessions.

## Rule For Agents

When an agent needs human input, approval, review, or external action, it should create a structured human action request and then enter a waiting state. It should not rely on the human noticing a terminal prompt.

## Agent Identity

Every agent must have a stable identifier:

- `agent:local-codex`
- `agent:remote-claude-main`
- `agent:researcher`
- `agent:coder`
- `agent:reviewer`

The exact IDs should be configured, not inferred from display names.

## MCP Tool Surface

Initial MCP tools should include:

- `create_goal`
- `propose_goal_plan`
- `list_goals`
- `get_goal`
- `create_task`
- `update_task`
- `list_my_tasks`
- `claim_task`
- `add_task_note`
- `submit_task_artifact`
- `request_human_action`
- `get_human_action_result`
- `mark_task_needs_review`
- `approve_task`
- `request_task_changes`

## Task Polling Flow

1. Agent calls `list_my_tasks(agent_id, status=["ready"])`.
2. Agent claims one task with `claim_task`.
3. Agent performs work.
4. Agent records notes and artifacts as it goes.
5. If blocked by a human decision, agent calls `request_human_action`.
6. Agent waits and polls `get_human_action_result`.
7. Agent resumes after the human responds.
8. Agent marks the task `needs_review` or `done`, depending on review rules.

## Human Action Request Shape

```json
{
  "agent_id": "agent:remote-claude-main",
  "session_id": "claude-session-20260618-a",
  "goal_id": "goal_123",
  "task_id": "task_456",
  "type": "approve",
  "title": "Approve database migration command",
  "description": "The agent wants approval before running a migration in staging.",
  "proposed_action": "npm run db:migrate",
  "options": ["approve", "reject", "request_changes"],
  "artifacts": [
    {
      "type": "diff",
      "uri": "file:///path/to/diff.patch",
      "summary": "Migration and schema update"
    }
  ],
  "risk_level": "medium"
}
```

## Human Action Types

- `approve`: approve or reject a proposed action.
- `choose`: select one option from a list.
- `input`: provide missing information.
- `review`: review an artifact or completed work.
- `credential`: complete login or provide a credential through a safe channel.
- `external_action`: perform something outside the agent runtime.
- `resolve_conflict`: choose how to resolve conflicting requirements or files.

## Safety Notes

- Do not store raw secrets in human action request descriptions, notes, or logs.
- Approval requests for destructive or externally visible actions must include risk level and rollback notes when applicable.
- Agent-submitted artifacts should be references, not unbounded blobs, unless the backend explicitly supports that artifact type.
- State transitions must be validated server-side.
