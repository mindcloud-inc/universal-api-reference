# <img src="https://images.mindcloud.co/apps/icons/download_1774026116869.png" alt="Everhour logo" width="28" height="28"> Everhour: Universal API

Track time, manage projects, budgets, and invoices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/everhour/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://everhour.com
- **Vendor API docs:** https://everhour.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everhour/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Archive or Unarchive Project](actions/archive-or-unarchive-project.md) | update | Archives or unarchives a project in Everhour. |
| [Create Project](actions/create-project.md) | create | Creates a new project in Everhour. |
| [Get Project](actions/get-project.md) | read | Retrieves a specific project from Everhour. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Everhour. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Everhour. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Everhour. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Everhour. |
| [Get Task](actions/get-task.md) | read | Retrieves a specific task from Everhour. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves tasks for a project from Everhour. |
| [Search Project Tasks](actions/search-project-tasks.md) | read | Finds project tasks in Everhour by search query. |
| [Search Tasks](actions/search-tasks.md) | read | Finds tasks in Everhour by search query. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Everhour. |

### Time Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Time](actions/add-time.md) | create | Creates a new time record in Everhour. |
| [Delete Time Record](actions/delete-time-record.md) | delete | Deletes an existing time record from Everhour. |
| [List Project Time Records](actions/list-project-time-records.md) | read | Retrieves time records for a project from Everhour. |
| [List Task Time Records](actions/list-task-time-records.md) | read | Retrieves time records for a task from Everhour. |
| [List Time Records](actions/list-time-records.md) | read | Retrieves time records from Everhour. |
| [List User Time Records](actions/list-user-time-records.md) | read | Retrieves time records for a user from Everhour. |
| [Update Time Record](actions/update-time-record.md) | update | Updates an existing time record in Everhour. |

### Timer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Running Timer](actions/get-running-timer.md) | read | Retrieves the running timer from Everhour. |
| [Start Timer](actions/start-timer.md) | create | Starts a timer in Everhour. |
| [Stop Timer](actions/stop-timer.md) | delete | Stops the running timer in Everhour. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Everhour. |
| [List Users](actions/list-users.md) | read | Retrieves users from Everhour. |

