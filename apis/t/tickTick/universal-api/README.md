# <img src="https://images.mindcloud.co/apps/icons/tick-tick_1772656796149.png" alt="TickTick logo" width="28" height="28"> TickTick: Universal API

Capture tasks, plan schedules, track habits, and manage lists.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tickTick/latest
- **Category:** Productivity / Project Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ticktick.com
- **Vendor API docs:** https://developer.ticktick.com/docs/index.html#/openapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List User Projects](actions/list-user-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/list-user-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in TickTick. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from TickTick. |
| [Get Project By ID](actions/get-project-by-id.md) | read | Retrieves a project from TickTick by ID. |
| [Get Project With Data](actions/get-project-with-data.md) | read | Retrieves a project with its tasks and columns from TickTick. |
| [List User Projects](actions/list-user-projects.md) | read | Retrieves the user's projects from TickTick. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in TickTick. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Task](actions/complete-task.md) | update | Marks a task as complete in TickTick. |
| [Create Task](actions/create-task.md) | create | Creates a new task in TickTick. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from TickTick. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from TickTick by project and task ID. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in TickTick. |

