# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-14-at-12_1773500839522.png" alt="Harvest logo" width="28" height="28"> Harvest: Universal API

Track time, manage projects, and handle invoices in Harvest

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/harvest/latest
- **Category:** Productivity / Project Management
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getharvest.com/
- **Vendor API docs:** https://help.getharvest.com/api-v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Current User](actions/retrieve-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvest/actions/retrieve-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Categories](actions/list-expense-categories.md) | read | Retrieves expense categories from Harvest. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Harvest. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Harvest. |
| [Retrieve Client](actions/retrieve-client.md) | read | Retrieves a client from Harvest. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Harvest. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves company details from Harvest. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Harvest. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Harvest. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Harvest. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Harvest. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Delete client](actions/delete-client.md) | delete | Deletes an existing client from Harvest. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from Harvest. |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates a new expense in Harvest. |
| [Update Expense](actions/update-expense.md) | update | Updates an existing expense in Harvest. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Harvest. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves an invoice from Harvest. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Harvest. |
| [Delete invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from Harvest. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Harvest. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Harvest. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Harvest. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a project from Harvest. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Harvest. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete project](actions/delete-project.md) | delete | Deletes an existing project from Harvest. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Harvest. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Harvest. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from Harvest. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Harvest. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Task Assignment](actions/create-project-task-assignment.md) | create | Creates a task assignment for a project in Harvest. |
| [Delete task](actions/delete-task.md) | delete | Deletes an existing task from Harvest. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Harvest. |
| [Retrieve Time Entry](actions/retrieve-time-entry.md) | read | Retrieves a time entry from Harvest. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Harvest. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Harvest. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Harvest. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Current User](actions/retrieve-current-user.md) | read | Retrieves the current user from Harvest. |

