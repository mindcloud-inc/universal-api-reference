# <img src="https://images.mindcloud.co/apps/icons/clientary_1774368943954.png" alt="Clientary logo" width="28" height="28"> Clientary: Universal API

Manage client projects, proposals, invoices, payments, and time tracking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clientary/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clientary.com/
- **Vendor API docs:** https://www.clientary.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-clients/run" \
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
| [Create Client](actions/create-client.md) | create | Creates a new client in Clientary. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Clientary by client ID. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from your Clientary account. |
| [Update Client](actions/update-client.md) | update | Updates a client in Clientary by client ID. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact for a client in Clientary. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Clientary by contact ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Clientary account. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Clientary by contact ID. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in Clientary. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves an estimate from Clientary by estimate ID. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from your Clientary account. |
| [Update Estimate](actions/update-estimate.md) | update | Updates an estimate in Clientary by estimate ID. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Clientary. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Clientary by invoice ID. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from your Clientary account. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an invoice in Clientary by invoice ID. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Clientary. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Clientary by project ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Clientary account. |
| [Update Project](actions/update-project.md) | update | Updates a project in Clientary by project ID. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Clientary. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Clientary by task ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Clientary account. |
| [Update Task](actions/update-task.md) | update | Updates a task in Clientary by task ID. |

