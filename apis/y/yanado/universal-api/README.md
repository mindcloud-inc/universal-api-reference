# <img src="https://images.mindcloud.co/apps/icons/yanado_1774977720990.png" alt="Yanado logo" width="28" height="28"> Yanado: Universal API

Yanado helps teams manage tasks, email workflows, statuses, users, comments, and notifications directly from Gmail. This MindCloud wrapper covers Yanado's documented public API with API-key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yanado/latest
- **Category:** Productivity / Project Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://yanado.com
- **Vendor API docs:** https://api.yanado.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users From Team](actions/list-users-from-team.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-users-from-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Yanado. |

### Email Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks With Emails Attached](actions/list-tasks-with-emails-attached.md) | read | Retrieves tasks with attached emails from Yanado. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Yanado. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Yanado by type. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses From List](actions/list-statuses-from-list.md) | read | Retrieves statuses from a Yanado list. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Yanado. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Yanado. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Yanado. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Yanado. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users From List](actions/list-users-from-list.md) | read | Retrieves users from a Yanado list. |
| [List Users From Team](actions/list-users-from-team.md) | read | Retrieves users from a Yanado team. |

