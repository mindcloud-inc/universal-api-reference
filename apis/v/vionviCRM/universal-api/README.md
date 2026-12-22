# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-24-as-13_1777046635319.png" alt="vionvi CRM logo" width="28" height="28"> vionvi CRM: Universal API

vionvi CRM is a tenant-scoped CRM API for managing clients, leads, contracts, tasks, organizations, funnels, sources, payments, realty objects, catalogs, users, and related operational records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vionviCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://280-crm.vionvi.com
- **Vendor API docs:** https://280-crm-api.vionvi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Show Current User](actions/show-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/show-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalog Items](actions/list-catalog-items.md) | read | Retrieves catalog items from vionvi CRM. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from vionvi CRM. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from vionvi CRM. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from vionvi CRM. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from vionvi CRM. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from vionvi CRM. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from vionvi CRM. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Count Clients](actions/count-clients.md) | read | Retrieves the client count from vionvi CRM. |
| [Count Contracts](actions/count-contracts.md) | read | Retrieves the contract count from vionvi CRM. |
| [Count Leads](actions/count-leads.md) | read | Retrieves the lead count from vionvi CRM. |
| [Count Payments](actions/count-payments.md) | read | Retrieves the payment count from vionvi CRM. |
| [Count Tasks](actions/count-tasks.md) | read | Retrieves the task count from vionvi CRM. |
| [Count Users](actions/count-users.md) | read | Retrieves the user count from vionvi CRM. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from vionvi CRM. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from vionvi CRM. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Permissions](actions/list-permissions.md) | read | Retrieves permissions from vionvi CRM. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List Funnels](actions/list-funnels.md) | read | Retrieves funnels from vionvi CRM. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from vionvi CRM. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from vionvi CRM. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves services from vionvi CRM. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Statuses](actions/list-task-statuses.md) | read | Retrieves task statuses from vionvi CRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from vionvi CRM. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from vionvi CRM. |
| [Show Current User](actions/show-current-user.md) | read | Retrieves the current user from vionvi CRM. |

