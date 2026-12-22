# <img src="https://images.mindcloud.co/apps/icons/5ac2f2b3-e035-4b88-98d5-724c8e04b21f_1773852684242.png" alt="ActiveCollab logo" width="28" height="28"> ActiveCollab: Universal API

Manage ActiveCollab projects, tasks, discussions, and time records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/activeCollab/latest
- **Category:** Productivity / Project Management
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://activecollab.com
- **Vendor API docs:** https://developers.activecollab.com/api-documentation/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeCollab/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from your ActiveCollab workspace. |
| [List Companies](actions/list-companies.md) | read | Retrieves all companies from your ActiveCollab workspace. |

### Discussion

| Action | Operation | Description |
| --- | --- | --- |
| [List Discussions](actions/list-discussions.md) | read | Retrieves discussions for a project in ActiveCollab. |

### Job Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Job Type](actions/get-default-job-type.md) | read | Retrieves the default job type from ActiveCollab. |
| [List Job Types](actions/list-job-types.md) | read | Retrieves job types from your ActiveCollab workspace. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves predefined labels from your ActiveCollab workspace. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read | Retrieves notes for a project in ActiveCollab. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in ActiveCollab. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from ActiveCollab. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your ActiveCollab workspace. |
| [List Projects](actions/list-projects.md) | read | Retrieves all projects from your ActiveCollab workspace. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in ActiveCollab. |

### Project Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Labels](actions/list-project-labels.md) | read | Retrieves project labels from your ActiveCollab workspace. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks for a project in ActiveCollab. |

### Task List

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists for a project in ActiveCollab. |

### Time Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Time Records](actions/list-project-time-records.md) | read | Retrieves time records for a project in ActiveCollab. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from your ActiveCollab workspace. |
| [List Users](actions/list-users.md) | read | Retrieves all users from your ActiveCollab workspace. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Info](actions/get-workspace-info.md) | read | Retrieves application details from your ActiveCollab workspace. |

