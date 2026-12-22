# <img src="https://images.mindcloud.co/apps/icons/insightful-icon-filled-256_1776796919580.png" alt="Insightful logo" width="28" height="28"> Insightful: Universal API

Insightful is a workforce intelligence and productivity platform for managing employees, teams, projects, tasks, time limits, and operational analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/insightful/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.insightful.io/
- **Vendor API docs:** https://developers.insightful.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightful/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Deactivate Employee](actions/deactivate-employee.md) | delete | Deactivates an employee in your Insightful account. |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from your Insightful account. |
| [Invite Employee](actions/invite-employee.md) | create | Invites a new employee to your Insightful account. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from your Insightful account. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in your Insightful account. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from your Insightful account. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your Insightful account. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Insightful account. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in your Insightful account. |

### Shared Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shared Setting](actions/create-shared-setting.md) | create | Creates a new shared setting in Insightful. |
| [Get Shared Setting](actions/get-shared-setting.md) | read | Retrieves a shared setting from your Insightful account. |
| [List Shared Settings](actions/list-shared-settings.md) | read | Retrieves shared settings from your Insightful account. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in your Insightful account. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from your Insightful account. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from your Insightful account. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Insightful account. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in your Insightful account. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in your Insightful account. |
| [Delete Team](actions/delete-team.md) | delete | Deletes a team from your Insightful account. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from your Insightful account. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from your Insightful account. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in your Insightful account. |

### Time Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Limit](actions/create-time-limit.md) | create | Creates a new time limit in Insightful. |
| [List Time Limits](actions/list-time-limits.md) | read | Finds time limits in Insightful by project or employee. |

