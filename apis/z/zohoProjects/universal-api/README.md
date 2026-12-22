# <img src="https://images.mindcloud.co/apps/icons/zoho-projects_1773685111884.png" alt="Zoho Projects logo" width="28" height="28"> Zoho Projects: Universal API

Manage Zoho Projects portals, projects, task lists, tasks, issues, and users through the Zoho Projects V3 API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoProjects/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/projects/
- **Vendor API docs:** https://projectsapi.zoho.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Portals](actions/list-portals.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoProjects/actions/list-portals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Checklists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task List](actions/create-task-list.md) | create | Creates a new task list in Zoho Projects. |
| [Delete Task List](actions/delete-task-list.md) | delete | Deletes an existing task list from Zoho Projects. |
| [Get Task List Details](actions/get-task-list-details.md) | read | Retrieves task list details from Zoho Projects. |
| [List Project Task Lists](actions/list-project-task-lists.md) | read | Retrieves task lists from a Zoho Projects project. |
| [Update Task List](actions/update-task-list.md) | update | Updates an existing task list in Zoho Projects. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Zoho Projects. |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Zoho Projects. |
| [Get Issue Details](actions/get-issue-details.md) | read | Retrieves issue details from Zoho Projects. |
| [List Project Issues](actions/list-project-issues.md) | read | Retrieves issues from a Zoho Projects project. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Zoho Projects. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Zoho Projects. |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves project details from Zoho Projects. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Zoho Projects portal. |
| [Trash Project](actions/trash-project.md) | delete | Trashes an existing project in Zoho Projects. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Zoho Projects. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Zoho Projects. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Zoho Projects. |
| [Get Task Details](actions/get-task-details.md) | read | Retrieves task details from Zoho Projects. |
| [List Tasks By Project](actions/list-tasks-by-project.md) | read | Retrieves tasks from a Zoho Projects project. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Zoho Projects. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves user details from Zoho Projects. |
| [List Portal Users, Client Users, And Contacts](actions/list-portal-users-client-users-and-contacts.md) | read | Retrieves portal users, client users, and contacts from Zoho Projects. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal Details](actions/get-portal-details.md) | read | Retrieves portal details from Zoho Projects. |
| [List Portals](actions/list-portals.md) | read | Retrieves portals from Zoho Projects. |

