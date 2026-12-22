# <img src="https://images.mindcloud.co/apps/icons/nozbe-teams-symbol-only-square_1775741003469.png" alt="Nozbe Teams logo" width="28" height="28"> Nozbe Teams: Universal API

Manage Nozbe Teams teams, projects, tasks, comments, reminders, tags, and related collaboration resources through the official Nozbe API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nozbeTeams/latest
- **Category:** Productivity / Project Management
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nozbe.com/teams/
- **Vendor API docs:** https://api4.nozbe.com/v1/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nozbeTeams/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Event](actions/get-task-event.md) | read | Retrieves a task event from Nozbe Teams. |
| [List Task Events](actions/list-task-events.md) | read | Retrieves accessible task events from Nozbe Teams. |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reminder](actions/create-reminder.md) | create | Creates a new reminder in Nozbe Teams. |
| [Delete Reminder](actions/delete-reminder.md) | delete | Deletes an existing reminder from Nozbe Teams. |
| [Get Reminder](actions/get-reminder.md) | read | Retrieves a reminder from Nozbe Teams. |
| [List Reminders](actions/list-reminders.md) | read | Retrieves accessible reminders from Nozbe Teams. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Section](actions/create-project-section.md) | create | Creates a new project section in Nozbe Teams. |
| [Delete Project Section](actions/delete-project-section.md) | delete | Deletes an existing project section from Nozbe Teams. |
| [Get Project Section](actions/get-project-section.md) | read | Retrieves a project section from Nozbe Teams. |
| [List Project Sections](actions/list-project-sections.md) | read | Retrieves accessible project sections from Nozbe Teams. |
| [Update Project Section](actions/update-project-section.md) | update | Updates an existing project section in Nozbe Teams. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Nozbe Teams. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Nozbe Teams. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Nozbe Teams. |
| [List Comments](actions/list-comments.md) | read | Retrieves accessible comments from Nozbe Teams. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Nozbe Teams. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Nozbe Teams. |
| [Create Project From Template](actions/create-project-from-template.md) | create | Creates a new project from a template in Nozbe Teams. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Nozbe Teams. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Nozbe Teams. |
| [List Projects](actions/list-projects.md) | read | Retrieves accessible projects from Nozbe Teams. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Nozbe Teams. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Nozbe Teams. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Nozbe Teams. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Nozbe Teams. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves accessible tasks from Nozbe Teams. |
| [Poll New Tasks](actions/poll-new-tasks.md) | read | Retrieves new tasks since the last call in Nozbe Teams. |
| [Poll Updated Tasks](actions/poll-updated-tasks.md) | read | Retrieves updated tasks since the last call in Nozbe Teams. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Nozbe Teams. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Nozbe Teams. |
| [List Teams](actions/list-teams.md) | read | Retrieves accessible teams from Nozbe Teams. |

