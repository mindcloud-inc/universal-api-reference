# <img src="https://images.mindcloud.co/apps/icons/toggle_1773176573624.png" alt="Toggl Track logo" width="28" height="28"> Toggl Track: Universal API

Track time entries, projects, tasks, clients, tags, workspace data, and reports in Toggl Track.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/togglTrack/latest
- **Category:** Productivity / Project Management
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://toggl.com/track/
- **Vendor API docs:** https://engineering.toggl.com/docs/track/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Client](actions/archive-client.md) | update | Archives an existing client in Toggl Track. |
| [Create Client](actions/create-client.md) | create | Creates a new client in Toggl Track. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Toggl Track. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from a Toggl Track workspace. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Toggl Track. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Toggl Track. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Toggl Track. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Toggl Track. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Toggl Track workspace. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Toggl Track. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Search Detailed Report](actions/search-detailed-report.md) | read | Finds detailed report time entries in Toggl Track. |
| [Search Summary Report](actions/search-summary-report.md) | read | Finds summary report time entries in Toggl Track. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Toggl Track. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Toggl Track. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from a Toggl Track workspace. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Toggl Track. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Toggl Track. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Toggl Track. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Toggl Track. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves tasks for a Toggl Track project. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Toggl Track. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Toggl Track. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Toggl Track. |
| [Get Current Time Entry](actions/get-current-time-entry.md) | read | Retrieves the current time entry from Toggl Track. |
| [Get Time Entry By ID](actions/get-time-entry-by-id.md) | read | Retrieves a time entry by ID from Toggl Track. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Toggl Track. |
| [Stop Time Entry](actions/stop-time-entry.md) | update | Stops an existing time entry in Toggl Track. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Toggl Track. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Toggl Track. |
| [Get Workspace Users](actions/get-workspace-users.md) | read | Retrieves workspace users from Toggl Track. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Toggl Track. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Toggl Track. |

