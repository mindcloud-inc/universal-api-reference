# <img src="https://images.mindcloud.co/apps/icons/neeto-invoice_1775485944066.png" alt="NeetoInvoice logo" width="28" height="28"> NeetoInvoice: Universal API

NeetoInvoice API integration for managing clients, recipients, projects, project users, team members, time entries, and invoice generation in NeetoInvoice workspaces.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/neetoInvoice/latest
- **Category:** Commerce / Accounting
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.neeto.com/neetoinvoice
- **Vendor API docs:** https://apidocs.neetoinvoice.com/getting-started/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Team Members](actions/list-team-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/list-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new recipient in NeetoInvoice. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an existing recipient from NeetoInvoice. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in NeetoInvoice. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in NeetoInvoice. |
| [Get Client](actions/get-client.md) | read | Retrieves details for a client from NeetoInvoice. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in NeetoInvoice. |
| [Update Client Status](actions/update-client-status.md) | update | Updates a client status in NeetoInvoice. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Invoice](actions/generate-invoice.md) | create | Generates an invoice for a client in NeetoInvoice. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project User](actions/add-project-user.md) | create | Adds a user to a project in NeetoInvoice. |
| [List Project Users](actions/list-project-users.md) | read | Retrieves all project users from NeetoInvoice. |
| [Remove Project User](actions/remove-project-user.md) | delete | Removes a user from a project in NeetoInvoice. |
| [Update Project User](actions/update-project-user.md) | update | Updates a project user in NeetoInvoice. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in NeetoInvoice. |
| [Get Project](actions/get-project.md) | read | Retrieves details for a project from NeetoInvoice. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in NeetoInvoice. |
| [Update Project Status](actions/update-project-status.md) | update | Updates a project status in NeetoInvoice. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in NeetoInvoice. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves unbilled time entries from NeetoInvoice. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Team Members](actions/add-team-members.md) | create | Adds new team members in NeetoInvoice. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves all team members from NeetoInvoice. |
| [Remove Team Members](actions/remove-team-members.md) | delete | Removes selected team members from NeetoInvoice. |
| [Update Team Member](actions/update-team-member.md) | update | Updates an existing team member in NeetoInvoice. |

