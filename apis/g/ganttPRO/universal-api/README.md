# <img src="https://images.mindcloud.co/apps/icons/gantt-pro_1778086719797.png" alt="GanttPRO logo" width="28" height="28"> GanttPRO: Universal API

Connect GanttPRO to read and manage projects, tasks, resources, comments, attachments, links, roles, and time logs through the official GanttPRO REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ganttPRO/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ganttpro.com/
- **Vendor API docs:** https://developer.ganttpro.com/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | delete | Deletes an existing attachment from GanttPRO. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Comment](actions/create-task-comment.md) | create | Creates a new comment on a GanttPRO task. |
| [Delete Task Comment](actions/delete-task-comment.md) | delete | Deletes an existing task comment from GanttPRO. |
| [List Project Comments](actions/list-project-comments.md) | read | Retrieves comments for a specific GanttPRO project. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves comments for a specific GanttPRO task. |
| [Update Task Comment](actions/update-task-comment.md) | update | Updates an existing task comment in GanttPRO. |

### Custom Day

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Custom Day](actions/create-project-custom-day.md) | create | Creates a custom day in a GanttPRO project calendar. |
| [Delete Project Custom Day](actions/delete-project-custom-day.md) | delete | Deletes a custom day from a GanttPRO project calendar. |
| [Update Project Custom Day](actions/update-project-custom-day.md) | update | Updates a custom day in a GanttPRO project calendar. |

### Notification Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Notification Settings](actions/update-user-notification-settings.md) | update | Updates notification settings for a GanttPRO user. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your GanttPRO account. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your GanttPRO account. |

### Project Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Calendars](actions/list-project-calendars.md) | read | Retrieves project calendars from your GanttPRO account. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from your GanttPRO account. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in GanttPRO. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from GanttPRO. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from your GanttPRO account. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from a specific GanttPRO project. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in GanttPRO. |

### Task Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Task Fields](actions/list-project-task-fields.md) | read | Retrieves task fields for a specific GanttPRO project. |

### Task Resource Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Resource To Task](actions/assign-resource-to-task.md) | create | Assigns resources to an existing GanttPRO task. |
| [Remove Resource From Task](actions/remove-resource-from-task.md) | delete | Removes resources from an existing GanttPRO task. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Team](actions/get-current-team.md) | read | Retrieves the current team from GanttPRO. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from your GanttPRO account. |

