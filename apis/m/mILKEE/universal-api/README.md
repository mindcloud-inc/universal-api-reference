# <img src="https://images.mindcloud.co/apps/icons/m-ilkee_1774988650133.png" alt="MILKEE logo" width="28" height="28"> MILKEE: Universal API

REST API integration for MILKEE, a Swiss accounting platform for invoices, time tracking, projects, customers, proposals, and bookkeeping workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mILKEE/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://milkee.ch
- **Vendor API docs:** https://apidocs.milkee.ch/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "4640"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in MILKEE. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from MILKEE. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from MILKEE. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in MILKEE. |

### Customer Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Statistics](actions/get-customer-statistics.md) | read | Retrieves customer statistics from MILKEE. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in MILKEE. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from MILKEE. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from MILKEE. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in MILKEE. |

### Invoice Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Invoice Number](actions/get-next-invoice-number.md) | read | Retrieves the next invoice number from MILKEE. |

### Invoice Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Invoice Status](actions/update-invoice-status.md) | update | Updates an invoice status in MILKEE. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in MILKEE. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from MILKEE. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from MILKEE. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in MILKEE. |

### Proposal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Proposal](actions/create-proposal.md) | create | Creates a new proposal in MILKEE. |
| [Get Proposal](actions/get-proposal.md) | read | Retrieves a proposal from MILKEE. |
| [List Proposals](actions/list-proposals.md) | read | Retrieves proposals from MILKEE. |
| [Update Proposal](actions/update-proposal.md) | update | Updates an existing proposal in MILKEE. |

### Proposal Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Proposal Status](actions/update-proposal-status.md) | update | Updates a proposal status in MILKEE. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in MILKEE. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from MILKEE. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from MILKEE. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in MILKEE. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in MILKEE. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from MILKEE. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from MILKEE. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in MILKEE. |

### Timer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timer Status](actions/get-timer-status.md) | read | Retrieves the timer status from MILKEE. |
| [Start Or Stop Timer](actions/start-or-stop-timer.md) | update | Starts or stops a timer in MILKEE. |

