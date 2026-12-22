# <img src="https://images.mindcloud.co/apps/icons/workflow-max_1774900595145.png" alt="WorkflowMax logo" width="28" height="28"> WorkflowMax: Universal API

Manage jobs, clients, timesheets, quotes, and invoices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workflowMax/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workflowmax.com/
- **Vendor API docs:** https://api-docs.workflowmax.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workflowMax/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order Bill](actions/create-purchase-order-bill.md) | create |  |
| [List Purchase Order Bills](actions/list-purchase-order-bills.md) | read |  |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Get Client](actions/get-client.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Job Cost

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Cost](actions/create-job-cost.md) | create |  |
| [List Job Costs](actions/list-job-costs.md) | read |  |
| [Update Job Cost](actions/update-job-cost.md) | update |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Delete Job](actions/delete-job.md) | delete |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create |  |
| [Get Purchase Order](actions/get-purchase-order.md) | read |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | read |  |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Quote](actions/create-job-quote.md) | create |  |
| [Get Quote](actions/get-quote.md) | read |  |
| [List Quotes](actions/list-quotes.md) | read |  |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create |  |
| [Get Supplier](actions/get-supplier.md) | read |  |
| [List Suppliers](actions/list-suppliers.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Task](actions/create-job-task.md) | create |  |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Job Task](actions/delete-job-task.md) | delete |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Job Tasks](actions/list-job-tasks.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Job Task](actions/update-job-task.md) | update |  |
| [Update Task](actions/update-task.md) | update |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet](actions/create-timesheet.md) | create |  |
| [Delete Timesheet](actions/delete-timesheet.md) | delete |  |
| [Get Timesheet](actions/get-timesheet.md) | read |  |
| [List Timesheets](actions/list-timesheets.md) | read |  |
| [Update Timesheet](actions/update-timesheet.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

