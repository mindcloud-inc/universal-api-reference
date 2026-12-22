# <img src="https://images.mindcloud.co/apps/icons/freshbooks-logo-png-seeklogo-431917_1773266675567.png" alt="FreshBooks logo" width="28" height="28"> FreshBooks: Universal API

Manage clients, invoices, expenses, projects, and time entries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freshBooks/latest
- **Category:** Commerce / Accounting
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.freshbooks.com
- **Vendor API docs:** https://www.freshbooks.com/api/start

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Profile](actions/get-current-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in FreshBooks for an account. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from FreshBooks for an account. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from FreshBooks for an account. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in FreshBooks for an account. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in FreshBooks for an account. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves an estimate from FreshBooks for an account. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from FreshBooks for an account. |
| [Update Estimate](actions/update-estimate.md) | update | Updates an existing estimate in FreshBooks for an account. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates a new expense in FreshBooks for an account. |
| [Get Expense](actions/get-expense.md) | read | Retrieves an expense from FreshBooks for an account. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from FreshBooks for an account. |
| [Update Expense](actions/update-expense.md) | update | Updates an existing expense in FreshBooks for an account. |

### Expense Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Categories](actions/list-expense-categories.md) | read | Retrieves expense categories from FreshBooks for an account. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in FreshBooks for an account. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from FreshBooks for an account. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from FreshBooks for an account. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in FreshBooks for an account. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in FreshBooks for a business. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from FreshBooks for a business. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from FreshBooks for a business. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in FreshBooks for a business. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in FreshBooks for a business. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from FreshBooks for a business. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from FreshBooks for a business. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Profile](actions/get-current-user-profile.md) | read | Retrieves the current user profile from FreshBooks. |

