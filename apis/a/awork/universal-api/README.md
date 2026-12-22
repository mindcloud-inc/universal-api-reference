# <img src="https://images.mindcloud.co/apps/icons/awork_1774056293307.png" alt="Awork logo" width="28" height="28"> Awork: Universal API

Work management platform for projects, tasks, users, companies, documents, time tracking, and workload planning.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/awork/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.awork.com/
- **Vendor API docs:** https://developers.awork.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/awork/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Comment](actions/create-task-comment.md) | create | Creates a task comment in Awork. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves task comments from Awork. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Awork. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Awork. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Awork. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Awork. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Awork. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Awork. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Awork. |
| [Update Project](actions/update-project.md) | update | Updates a project in Awork. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Workspace](actions/search-workspace.md) | read | Finds workspace entities in Awork by search term. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Awork. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Awork. |
| [Get Task By Key](actions/get-task-by-key.md) | read | Retrieves a task from Awork by key. |
| [List Assigned Tasks](actions/list-assigned-tasks.md) | read | Retrieves assigned tasks from Awork. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves project tasks from Awork. |
| [Set Task Assignees](actions/set-task-assignees.md) | update | Updates task assignees in Awork. |
| [Update Task](actions/update-task.md) | update | Updates a task in Awork. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a time entry in Awork using UTC start values. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Awork. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Awork. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Awork. |
| [List Users](actions/list-users.md) | read | Retrieves users from Awork. |

### Workload

| Action | Operation | Description |
| --- | --- | --- |
| [List User Workloads](actions/list-user-workloads.md) | read | Retrieves user workloads from Awork. |

