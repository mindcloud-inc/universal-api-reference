# <img src="https://images.mindcloud.co/apps/icons/paymo-icon_1752688818818.png" alt="Paymo logo" width="28" height="28"> Paymo: Universal API

Paymo is an online work and project management platform for managing tasks, team schedules, time tracking, and client billing from one place.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paymo/latest
- **Category:** Productivity / Project Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paymoapp.com/
- **Vendor API docs:** https://github.com/paymo-org/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paymo/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Paymo. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Paymo. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Paymo. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Paymo. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Paymo. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Paymo. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Paymo. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Paymo. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Paymo. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Paymo. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Paymo. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Paymo. |

### Task List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task List](actions/create-task-list.md) | create | Creates a task list in Paymo. |
| [Get Task List](actions/get-task-list.md) | read | Retrieves a task list from Paymo. |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists from Paymo. |
| [Update Task List](actions/update-task-list.md) | update | Updates an existing task list in Paymo. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a time entry in Paymo. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Paymo. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Paymo. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Paymo. |

