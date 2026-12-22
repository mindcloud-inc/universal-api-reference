# <img src="https://images.mindcloud.co/apps/icons/outlign_1776096732775.png" alt="Outlign logo" width="28" height="28"> Outlign: Universal API

Manage projects, clients, tasks, and milestones

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/outlign/latest
- **Category:** Productivity / Project Management
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://outlign.co
- **Vendor API docs:** https://go.outlign.co/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Outlign. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Outlign. |
| [Get Client](actions/get-client.md) | read | Retrieves a specific client from Outlign. |
| [List Clients](actions/list-clients.md) | read | Retrieves accessible client records from Outlign. |
| [List Clients By Company](actions/list-clients-by-company.md) | read | Retrieves client records from Outlign by company. |
| [List Clients by Company (Alternate)](actions/list-clients-by-company-alternate.md) | read | Retrieves accessible client records from Outlign. |
| [Search Clients By Title](actions/search-clients-by-title.md) | read | Finds clients in Outlign by title. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Outlign. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves accessible company records from Outlign. |
| [List Companies (Alternate Schema)](actions/list-companies-alternate-schema.md) | read | Retrieves accessible company records from Outlign. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Milestones](actions/list-milestones.md) | read | Retrieves accessible milestone records from Outlign. |

### Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Internal Phase](actions/create-internal-phase.md) | create | Creates a new internal phase in Outlign. |
| [Create Phase](actions/create-phase.md) | create | Creates a new client-facing phase in Outlign. |
| [Get Phase](actions/get-phase.md) | read | Retrieves a specific phase from Outlign. |
| [List Client-Facing Phases](actions/list-client-facing-phases.md) | read | Retrieves client-facing phase records from Outlign. |
| [List Internal Phases](actions/list-internal-phases.md) | read | Retrieves internal phase records from Outlign. |
| [List Phases](actions/list-phases.md) | read | Retrieves project phase records from Outlign. |
| [List Phases By Client](actions/list-phases-by-client.md) | read | Retrieves project phase records from Outlign by client. |
| [List Phases By Company](actions/list-phases-by-company.md) | read | Retrieves project phase records from Outlign by company. |
| [List Phases By Project](actions/list-phases-by-project.md) | read | Retrieves project phase records from Outlign by project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a specific project from Outlign. |
| [List Projects](actions/list-projects.md) | read | Retrieves accessible project records from Outlign. |
| [List Projects By Client](actions/list-projects-by-client.md) | read | Retrieves project records from Outlign by client. |
| [List Projects by Client and Company](actions/list-projects-by-client-and-company.md) | read | Retrieves accessible project records from Outlign. |
| [List Projects By Company](actions/list-projects-by-company.md) | read | Retrieves project records from Outlign by company. |
| [Search Projects By Title](actions/search-projects-by-title.md) | read | Finds projects in Outlign by title. |

### Project Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Templates](actions/list-project-templates.md) | read | Retrieves available project templates from Outlign. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Outlign. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Outlign. |
| [Get Task](actions/get-task.md) | read | Retrieves a specific task from Outlign. |
| [List Completed Tasks](actions/list-completed-tasks.md) | read | Retrieves completed task records from Outlign. |
| [List Non-Template Tasks](actions/list-non-template-tasks.md) | read | Retrieves non-template task records from Outlign. |
| [List Open Tasks](actions/list-open-tasks.md) | read | Retrieves open task records from Outlign. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves accessible task records from Outlign. |
| [List Tasks With Due Dates](actions/list-tasks-with-due-dates.md) | read | Retrieves task records with due dates from Outlign. |
| [Mark Task Completed](actions/mark-task-completed.md) | update | Updates an existing task to completed in Outlign. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Outlign. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current authenticated user from Outlign. |

