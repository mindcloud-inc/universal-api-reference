# <img src="https://images.mindcloud.co/apps/icons/freedcamp-logo-png-seeklogo-363123_1774023989353.png" alt="Freedcamp logo" width="28" height="28"> Freedcamp: Universal API

Freedcamp project management integration with secured API key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freedcamp/latest
- **Category:** Productivity / Project Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://freedcamp.com
- **Vendor API docs:** https://freedcamp.com/help_/tutorials/wiki/wiki_public/view/DFaab

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freedcamp/actions/list-projects/run" \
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
| [Create Comment](actions/create-comment.md) | create | Creates a new task comment in Freedcamp. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Milestones](actions/list-milestones.md) | read | Retrieves a list of milestones from Freedcamp. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves unread notifications across projects from Freedcamp. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Freedcamp. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Freedcamp. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Freedcamp. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Freedcamp by task ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Freedcamp. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Freedcamp. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Records](actions/list-time-records.md) | read | Retrieves a list of time records from Freedcamp. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Freedcamp. |

