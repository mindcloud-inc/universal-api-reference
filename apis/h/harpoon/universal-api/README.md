# <img src="https://images.mindcloud.co/apps/icons/harpoon_1775685408655.png" alt="Harpoon logo" width="28" height="28"> Harpoon: Universal API

Plan finances, track time, send invoices, and manage projects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/harpoon/latest
- **Category:** Commerce / Accounting
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://harpoonapp.com/
- **Vendor API docs:** https://app.harpoonapp.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Harpoon. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Harpoon. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Harpoon. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in Harpoon. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from Harpoon. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates a new expense in Harpoon. |
| [Get Expense](actions/get-expense.md) | read | Retrieves an expense from Harpoon. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from Harpoon. |
| [Update Expense](actions/update-expense.md) | update | Updates an existing expense in Harpoon. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Harpoon. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Harpoon. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Harpoon. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Harpoon. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Harpoon. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Harpoon. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Harpoon. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Time Entry](actions/clone-time-entry.md) | create | Clones a time entry in Harpoon with zero hours. |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Harpoon. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Harpoon. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Harpoon. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Harpoon. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Harpoon. |

