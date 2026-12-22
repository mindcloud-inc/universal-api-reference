# <img src="https://images.mindcloud.co/apps/icons/free-agent_1773695176587.png" alt="FreeAgent logo" width="28" height="28"> FreeAgent: Universal API

Manage contacts, invoices, projects, and bills in FreeAgent

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freeAgent/latest
- **Category:** Commerce / Accounting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.freeagent.com
- **Vendor API docs:** https://dev.freeagent.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill](actions/create-bill.md) | create | Creates a new bill in FreeAgent. |
| [Get Bill](actions/get-bill.md) | read | Retrieves detailed bill information from FreeAgent. |
| [List Bills](actions/list-bills.md) | read | Retrieves a list of bills from FreeAgent. |
| [Update Bill](actions/update-bill.md) | update | Updates an existing bill in FreeAgent. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in FreeAgent. |
| [Get Contact](actions/get-contact.md) | read | Retrieves detailed contact information from FreeAgent. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from FreeAgent. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in FreeAgent. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in FreeAgent. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves detailed estimate information from FreeAgent. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves a list of estimates from FreeAgent. |
| [Update Estimate](actions/update-estimate.md) | update | Updates an existing estimate in FreeAgent. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates a new expense in FreeAgent. |
| [Get Expense](actions/get-expense.md) | read | Retrieves detailed expense information from FreeAgent. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves a list of expenses from FreeAgent. |
| [Update Expense](actions/update-expense.md) | update | Updates an existing expense in FreeAgent. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in FreeAgent. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves detailed invoice information from FreeAgent. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from FreeAgent. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in FreeAgent. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in FreeAgent. |
| [Get Project](actions/get-project.md) | read | Retrieves detailed project information from FreeAgent. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from FreeAgent. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in FreeAgent. |

