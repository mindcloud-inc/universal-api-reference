# <img src="https://images.mindcloud.co/apps/icons/blue_1775253730172.png" alt="Blue logo" width="28" height="28"> Blue: Universal API

Manage workspaces, records, lists, comments, documents, and automations in Blue.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blue/latest
- **Category:** Productivity / Project Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://blue.cc/
- **Vendor API docs:** https://blue.cc/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blue/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Blue by ID. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from your Blue account. |

### Company Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Invoices](actions/list-company-invoices.md) | read | Retrieves invoices for a Blue company. |

### Company User

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Users](actions/list-company-users.md) | read | Retrieves users for a Blue company. |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from a Blue company. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Folders](actions/list-project-folders.md) | read | Retrieves project folders from a Blue company. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [List My Invitations](actions/list-my-invitations.md) | read | Retrieves your pending invitations from Blue. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [List Links](actions/list-links.md) | read | Retrieves links from a Blue company. |

### Notification Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Notification Options](actions/list-notification-options.md) | read | Retrieves available notification options from Blue. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Blue. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Blue. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects for a Blue company. |
| [List Recent Projects](actions/list-recent-projects.md) | read | Retrieves recent projects from Blue. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Blue. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from a Blue company. |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats](actions/get-stats.md) | read | Retrieves account summary stats from Blue. |

### Subscription Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Subscription Plans](actions/list-available-subscription-plans.md) | read | Retrieves available subscription plans from Blue. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Blue. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Blue by ID. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhooks from Blue. |

