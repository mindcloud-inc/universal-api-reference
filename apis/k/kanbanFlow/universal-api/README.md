# <img src="https://images.mindcloud.co/apps/icons/2fd452a6-4925-4f42-8c9d-9948242eb9da-3_1777051709481.png" alt="KanbanFlow logo" width="28" height="28"> KanbanFlow: Universal API

Manage KanbanFlow boards, tasks, users, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kanbanFlow/latest
- **Category:** Productivity / Project Management
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kanbanflow.com
- **Vendor API docs:** https://kanbanflow.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get board](actions/get-board.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Get board](actions/get-board.md) | read | Retrieves the structure of a KanbanFlow board. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add comment](actions/add-comment.md) | create | Creates a new comment on a KanbanFlow task. |
| [Delete comment](actions/delete-comment.md) | delete | Deletes an existing comment from a KanbanFlow task. |
| [Get comments](actions/get-comments.md) | read | Retrieves all comments for a KanbanFlow task. |
| [Update comment](actions/update-comment.md) | update | Updates an existing comment on a KanbanFlow task. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create label](actions/create-label.md) | create | Creates a new label on a KanbanFlow task. |
| [Delete label](actions/delete-label.md) | delete | Deletes an existing label from a KanbanFlow task. |
| [Update label](actions/update-label.md) | update | Updates an existing label on a KanbanFlow task. |

### Subtasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create subtask](actions/create-subtask.md) | create | Creates a new subtask in KanbanFlow. |
| [Delete subtask](actions/delete-subtask.md) | delete | Deletes an existing subtask from KanbanFlow. |
| [Update subtask](actions/update-subtask.md) | update | Updates an existing subtask in KanbanFlow. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create task](actions/create-task.md) | create | Creates a new task in KanbanFlow. |
| [Delete task](actions/delete-task.md) | delete | Deletes an existing task from KanbanFlow. |
| [Get task by ID](actions/get-task-by-id.md) | read | Retrieves a task from KanbanFlow by ID. |
| [Get tasks by column](actions/get-tasks-by-column.md) | read | Retrieves tasks from a KanbanFlow column. |
| [Update task](actions/update-task.md) | update | Updates an existing task in KanbanFlow. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Add manual time entry](actions/add-manual-time-entry.md) | create | Creates a new manual time entry in KanbanFlow. |
| [Delete manual time entry](actions/delete-manual-time-entry.md) | delete | Deletes an existing manual time entry from KanbanFlow. |
| [Get board time entries](actions/get-board-time-entries.md) | read | Retrieves board time entries from KanbanFlow for a time period. |
| [Get manual time entries](actions/get-manual-time-entries.md) | read | Retrieves all manual time entries for a KanbanFlow task. |
| [Update manual time entry](actions/update-manual-time-entry.md) | update | Updates an existing manual time entry in KanbanFlow. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get users](actions/get-users.md) | read | Retrieves all users on a KanbanFlow board. |

