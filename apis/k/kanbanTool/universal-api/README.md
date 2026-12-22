# <img src="https://images.mindcloud.co/apps/icons/kanban-tool_1774444601012.png" alt="Kanban Tool logo" width="28" height="28"> Kanban Tool: Universal API

Manage boards, tasks, subtasks, comments, attachments, and time tracking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kanbanTool/latest
- **Category:** Productivity / Project Management
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kanbantool.com
- **Vendor API docs:** https://kanbantool.com/developer/api-v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment](actions/create-attachment.md) | create |  |
| [Detach Attachment](actions/detach-attachment.md) | delete |  |
| [Set Attachment Mode](actions/set-attachment-mode.md) | update |  |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board](actions/get-board.md) | read |  |
| [Get Board Details](actions/get-board-details.md) | read |  |

### Changelog

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Changelogs](actions/list-board-changelogs.md) | read |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [Delete Comment](actions/delete-comment.md) | delete |  |

### Subtask

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subtask](actions/create-subtask.md) | create |  |
| [Delete Subtask](actions/delete-subtask.md) | delete |  |
| [Reorder Subtasks](actions/reorder-subtasks.md) | update |  |
| [Update Subtask](actions/update-subtask.md) | update |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Task](actions/archive-task.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | update |  |
| [Get Task](actions/get-task.md) | read |  |
| [Get Task Details](actions/get-task-details.md) | read |  |
| [Restore Task](actions/restore-task.md) | update |  |
| [Search Tasks](actions/search-tasks.md) | read |  |
| [Unarchive Task](actions/unarchive-task.md) | update |  |
| [Update Task](actions/update-task.md) | update |  |

### Time Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Tracker](actions/create-time-tracker.md) | create |  |
| [Delete Time Tracker](actions/delete-time-tracker.md) | delete |  |
| [Update Time Tracker](actions/update-time-tracker.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |

