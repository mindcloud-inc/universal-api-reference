# <img src="https://images.mindcloud.co/apps/icons/todoist_1772453494370.png" alt="Todoist logo" width="28" height="28"> Todoist: Universal API

Create tasks, organize projects, and track work

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/todoist/latest
- **Category:** Productivity / Project Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://todoist.com
- **Vendor API docs:** https://developer.todoist.com/api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Todoist. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Todoist. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Todoist. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Todoist. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Todoist. |
| [Get Project](actions/get-project.md) | read | Retrieves project details from Todoist. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Todoist. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Todoist. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create Section](actions/create-section.md) | create | Creates a new section in Todoist. |
| [List Sections](actions/list-sections.md) | read | Retrieves sections from Todoist. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Todoist. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Close Task](actions/close-task.md) | update | Closes an existing task in Todoist. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Todoist. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Todoist. |
| [Get Task](actions/get-task.md) | read | Retrieves task details from Todoist. |
| [Move Task](actions/move-task.md) | update | Moves an existing task in Todoist. |
| [Quick Add](actions/quick-add.md) | create | Creates a task in Todoist from quick-add text. |
| [Reopen Task](actions/reopen-task.md) | update | Reopens an existing task in Todoist. |
| [Search Tasks By Filter](actions/search-tasks-by-filter.md) | read | Finds tasks in Todoist by filter query. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Todoist. |

