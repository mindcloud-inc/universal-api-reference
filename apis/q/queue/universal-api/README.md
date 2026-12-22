# <img src="https://images.mindcloud.co/apps/icons/queue_1775852913464.png" alt="Queue logo" width="28" height="28"> Queue: Universal API

Manage projects, tasks, clients, invoices, and timesheets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/queue/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.usequeue.com
- **Vendor API docs:** https://docs.usequeue.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Projects](actions/get-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Client](actions/create-project-client.md) | create | Creates a new client for a Queue project. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Queue. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Queue. |
| [Get Project Clients](actions/get-project-clients.md) | read | Retrieves clients for a Queue project. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [Create Column](actions/create-column.md) | create | Creates a new column for a Queue project. |
| [Delete Column](actions/delete-column.md) | delete | Deletes an existing column from Queue. |
| [Get Column](actions/get-column.md) | read | Retrieves a column from Queue. |
| [Get Project Columns](actions/get-project-columns.md) | read | Retrieves columns for a Queue project. |
| [Update Column](actions/update-column.md) | update | Updates an existing column in Queue. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Queue. |
| [Get File](actions/get-file.md) | read | Retrieves a file from Queue. |
| [Get Project Files](actions/get-project-files.md) | read | Retrieves files for a Queue project. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Invoice](actions/create-project-invoice.md) | create | Creates a new invoice for a Queue project. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from Queue. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Queue. |
| [Get Project Invoices](actions/get-project-invoices.md) | read | Retrieves invoices for a Queue project. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Queue. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Queue. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Queue. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Queue. |
| [Get Projects](actions/get-projects.md) | read | Retrieves projects from Queue. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Queue. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read | Retrieves a service from Queue. |
| [Get Services](actions/get-services.md) | read | Retrieves services from Queue. |

### Service Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Service Checkout](actions/cancel-service-checkout.md) | update | Cancels a service checkout subscription in Queue. |
| [Delete Service Checkout](actions/delete-service-checkout.md) | delete | Deletes an existing service checkout from Queue. |
| [Get Project Service Checkouts](actions/get-project-service-checkouts.md) | read | Retrieves service checkouts for a Queue project. |
| [Get Service Checkout](actions/get-service-checkout.md) | read | Retrieves a service checkout from Queue. |
| [Pause Service Checkout](actions/pause-service-checkout.md) | update | Pauses a service checkout subscription in Queue. |
| [Unpause Service Checkout](actions/unpause-service-checkout.md) | update | Unpauses a service checkout subscription in Queue. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Column Task](actions/create-column-task.md) | create | Creates a new task for a Queue column. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Queue. |
| [Get Column Tasks](actions/get-column-tasks.md) | read | Retrieves tasks for a Queue column. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Queue. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Queue. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Timesheet](actions/create-project-timesheet.md) | create | Creates a new timesheet for a Queue project. |
| [Delete Timesheet](actions/delete-timesheet.md) | delete | Deletes an existing timesheet from Queue. |
| [Get Project Timesheets](actions/get-project-timesheets.md) | read | Retrieves timesheets for a Queue project. |
| [Get Timesheet](actions/get-timesheet.md) | read | Retrieves a timesheet from Queue. |
| [Update Timesheet](actions/update-timesheet.md) | update | Updates an existing timesheet in Queue. |

