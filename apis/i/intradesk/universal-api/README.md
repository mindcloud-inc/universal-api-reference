# <img src="https://images.mindcloud.co/apps/icons/intradesk_1776708761509.png" alt="Intradesk logo" width="28" height="28"> Intradesk: Universal API

Intradesk is an IT service management platform for service desk tickets, workflows, users, clients, assets, knowledge base content, and operational reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/intradesk/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://intradesk.ru
- **Vendor API docs:** https://intradesk.ru/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from Intradesk. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from Intradesk. |
| [Search Assets](actions/search-assets.md) | read | Finds assets in Intradesk by search text. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task History Comment](actions/get-task-history-comment.md) | read | Retrieves a task history comment from Intradesk. |
| [List Task History](actions/list-task-history.md) | read | Retrieves task history entries from Intradesk. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Intradesk. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Intradesk. |
| [Search Clients](actions/search-clients.md) | read | Finds clients in Intradesk by email or phone. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from Intradesk. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from Intradesk. |
| [Search Employees](actions/search-employees.md) | read | Finds employees in Intradesk by search text. |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Expenses](actions/list-task-expenses.md) | read | Retrieves task expenses from Intradesk. |
| [Log Task Expense](actions/log-task-expense.md) | create | Logs a task expense in Intradesk. |

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Inventory](actions/list-task-inventory.md) | read | Retrieves task inventory from Intradesk. |
| [Log Task Inventory](actions/log-task-inventory.md) | create | Logs task inventory usage in Intradesk. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Base Article](actions/get-knowledge-base-article.md) | read | Retrieves a knowledge base article from Intradesk. |
| [List Knowledge Base Articles](actions/list-knowledge-base-articles.md) | read | Retrieves knowledge base articles from Intradesk. |
| [Search Knowledge Base Articles](actions/search-knowledge-base-articles.md) | read | Finds knowledge base articles in Intradesk by search text. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Accessible Services](actions/list-accessible-services.md) | read | Retrieves accessible services from Intradesk. |
| [List Asset Services](actions/list-asset-services.md) | read | Retrieves services with assets from Intradesk. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Statuses](actions/list-task-statuses.md) | read | Retrieves task statuses from Intradesk. |
| [List Workflow Statuses](actions/list-workflow-statuses.md) | read | Retrieves workflow statuses from Intradesk. |
| [List Workflow Transition Statuses](actions/list-workflow-transition-statuses.md) | read | Retrieves workflow transition statuses from Intradesk. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Intradesk. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Intradesk. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Task](actions/archive-task.md) | delete | Archives an existing task in Intradesk. |
| [Copy Task](actions/copy-task.md) | create | Copies an existing task in Intradesk. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Intradesk. |
| [Create Task Relation](actions/create-task-relation.md) | create | Creates a task relation in Intradesk. |
| [Evaluate Task](actions/evaluate-task.md) | read | Submits an evaluation for a task in Intradesk. |
| [List Dashboard Tickets](actions/list-dashboard-tickets.md) | read | Retrieves dashboard tickets from Intradesk. |
| [List Task Relations](actions/list-task-relations.md) | read | Retrieves task relations from Intradesk. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Intradesk. |
| [Set Task Active State](actions/set-task-active-state.md) | update | Sets a task's active state in Intradesk. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Intradesk. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Type Fields](actions/get-task-type-fields.md) | read | Retrieves task type fields from Intradesk. |
| [List Priorities](actions/list-priorities.md) | read | Retrieves priorities from Intradesk. |
| [List Task Types](actions/list-task-types.md) | read | Retrieves task types from Intradesk. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Settings](actions/get-user-settings.md) | read | Retrieves user settings from Intradesk. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Intradesk. |

