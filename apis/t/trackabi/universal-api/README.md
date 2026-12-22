# <img src="https://images.mindcloud.co/apps/icons/trackabi_1775659962675.png" alt="Trackabi logo" width="28" height="28"> Trackabi: Universal API

Track time, manage projects, and log leave

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trackabi/latest
- **Category:** Productivity / Project Management
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trackabi.com
- **Vendor API docs:** https://trackabi.com/help/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Details](actions/get-company-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/get-company-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Trackabi. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Trackabi. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Trackabi. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Trackabi. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Trackabi. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Details](actions/get-company-details.md) | read | Retrieves company details from Trackabi. |

### Leave

| Action | Operation | Description |
| --- | --- | --- |
| [List Leaves](actions/list-leaves.md) | read | Retrieves company leave records from Trackabi. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves company members from Trackabi. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Project Members](actions/assign-project-members.md) | update | Assigns members to a project in Trackabi. |
| [Create Project](actions/create-project.md) | create | Creates a new project in Trackabi. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Trackabi. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Trackabi. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Trackabi. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Trackabi. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in a Trackabi project. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Trackabi. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Trackabi. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves tasks for a project from Trackabi. |
| [List Task Subtasks](actions/list-task-subtasks.md) | read | Retrieves subtasks for a task from Trackabi. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Trackabi. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Trackabi. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Trackabi. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Trackabi. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Trackabi. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Trackabi. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Trackabi. |

### Time Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Types](actions/list-time-types.md) | read | Retrieves time types from Trackabi. |

