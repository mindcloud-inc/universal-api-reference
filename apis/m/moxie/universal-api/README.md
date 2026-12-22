# <img src="https://images.mindcloud.co/apps/icons/moxie_1773435825019.png" alt="Moxie logo" width="28" height="28"> Moxie: Universal API

Manage clients, projects, invoices, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moxie/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.withmoxie.com
- **Vendor API docs:** https://help.withmoxie.com/en/collections/5482062-public-api-endpoints

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspace Users](actions/list-workspace-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-workspace-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Moxie. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Moxie. |
| [Search Clients](actions/search-clients.md) | read | Finds clients in Moxie. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Moxie. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Moxie. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from Moxie. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates a new expense in Moxie. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Names](actions/list-form-names.md) | read | Retrieves form names from Moxie. |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Submission](actions/create-form-submission.md) | create | Creates a new form submission in Moxie. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Moxie. |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Payment to Invoice](actions/apply-payment-to-invoice.md) | create | Applies a payment to an invoice in Moxie. |

### Invoice Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Templates](actions/list-invoice-templates.md) | read | Retrieves invoice templates from Moxie. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in Moxie. |

### Payable Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Search Payable Invoices](actions/search-payable-invoices.md) | read | Finds payable invoices in Moxie. |

### Pipeline Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Stages](actions/list-pipeline-stages.md) | read | Retrieves pipeline stages from Moxie. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Moxie. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in Moxie. |

### Project Task Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Task Stages](actions/list-project-task-stages.md) | read | Retrieves project task stages from Moxie. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Moxie. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Moxie. |

### Ticket Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment on Ticket](actions/create-comment-on-ticket.md) | create | Creates a comment on a ticket in Moxie. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Moxie. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Names](actions/list-vendor-names.md) | read | Retrieves vendor names from Moxie. |

### Workspace User

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Users](actions/list-workspace-users.md) | read | Retrieves workspace users from Moxie. |

