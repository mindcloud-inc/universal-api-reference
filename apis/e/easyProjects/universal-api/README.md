# <img src="https://images.mindcloud.co/apps/icons/easy-projects_1776198690332.png" alt="Easy Projects logo" width="28" height="28"> Easy Projects: Universal API

Birdview PSA / Easy Projects API wrapper

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyProjects/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://birdviewpsa.com/
- **Vendor API docs:** https://help.birdviewpsa.com/hc/en-us/articles/115001797351-Birdview-API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyProjects/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current Easy Projects account details. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customers](actions/get-customers.md) | read | Retrieves customers visible to the current Easy Projects user. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Priorities](actions/get-priorities.md) | read | Retrieves task priorities from Easy Projects. |
| [Get Task Types](actions/get-task-types.md) | read | Retrieves task types from Easy Projects. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Projects](actions/get-all-projects.md) | read | Retrieves projects visible to the current Easy Projects user. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Easy Projects by ID. |
| [Get Project Attachments](actions/get-project-attachments.md) | read | Retrieves attachments from a specific Easy Projects project. |
| [Get Project Kanban](actions/get-project-kanban.md) | read | Retrieves the kanban board for an Easy Projects project. |
| [Get Project Members](actions/get-project-members.md) | read | Retrieves members of a specific Easy Projects project. |
| [Get Project Messages](actions/get-project-messages.md) | read | Retrieves messages from a specific Easy Projects project. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Statuses](actions/get-project-statuses.md) | read | Retrieves project statuses from Easy Projects. |
| [Get Task Statuses](actions/get-task-statuses.md) | read | Retrieves task statuses from Easy Projects. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Message](actions/add-task-message.md) | create | Creates a new message on an Easy Projects task. |
| [Add Time Entry](actions/add-time-entry.md) | create | Creates a new time entry for an Easy Projects task. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Easy Projects. |
| [Get All Tasks](actions/get-all-tasks.md) | read | Retrieves tasks visible to the current Easy Projects user. |
| [Get My Active Tasks](actions/get-my-active-tasks.md) | read | Retrieves the current user's active Easy Projects tasks. |
| [Get My In Progress Tasks](actions/get-my-in-progress-tasks.md) | read | Retrieves the current user's in-progress Easy Projects tasks. |
| [Get My Tasks](actions/get-my-tasks.md) | read | Retrieves the current user's Easy Projects tasks. |
| [Get Project Tasks](actions/get-project-tasks.md) | read | Retrieves tasks from a specific Easy Projects project. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Easy Projects by ID. |
| [Get Task Attachments](actions/get-task-attachments.md) | read | Retrieves attachments from an Easy Projects task. |
| [Get Task Messages](actions/get-task-messages.md) | read | Retrieves messages from an Easy Projects task. |
| [Get Tasks By Projects](actions/get-tasks-by-projects.md) | read | Retrieves tasks grouped by project in Easy Projects. |
| [Set Task Assignees](actions/set-task-assignees.md) | update | Updates assignees for an Easy Projects task. |
| [Set Task Done](actions/set-task-done.md) | update | Marks an Easy Projects task as done. |
| [Set Task Status](actions/set-task-status.md) | update | Updates the status of an Easy Projects task. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Teams](actions/get-all-teams.md) | read | Retrieves teams visible to the current Easy Projects user. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Users](actions/get-all-users.md) | read | Retrieves users visible to the current Easy Projects user. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the currently signed-in Easy Projects user. |

