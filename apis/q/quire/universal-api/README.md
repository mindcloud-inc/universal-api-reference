# <img src="https://images.mindcloud.co/apps/icons/quire_1774303458650.png" alt="Quire logo" width="28" height="28"> Quire: Universal API

Manage projects, tasks, comments, statuses, and tags in Quire

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quire/latest
- **Category:** Productivity / Project Management
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quire.io/
- **Vendor API docs:** https://quire.io/dev/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quire/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Quire. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Quire. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Status](actions/create-status.md) | create | Creates a new status in Quire. |
| [Delete Status](actions/delete-status.md) | delete | Deletes an existing status from Quire. |
| [Get Status](actions/get-status.md) | read | Retrieves a status from a Quire project. |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from a Quire project. |
| [Update Status](actions/update-status.md) | update | Updates an existing status in Quire. |

### Subtasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Subtasks](actions/list-subtasks.md) | read | Retrieves subtasks from a Quire task. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Quire. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Quire. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Quire. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from a Quire project. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Quire. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Quire. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Quire. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Quire. |
| [List Root Tasks](actions/list-root-tasks.md) | read | Retrieves root tasks from a Quire project. |
| [Search Tasks](actions/search-tasks.md) | read | Finds tasks in a Quire project by search text. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Quire. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Quire. |
| [List Users](actions/list-users.md) | read | Retrieves users from Quire. |

