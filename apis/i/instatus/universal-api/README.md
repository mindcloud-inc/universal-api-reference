# <img src="https://images.mindcloud.co/apps/icons/instatus-icon_1778103576030.png" alt="Instatus logo" width="28" height="28"> Instatus: Universal API

Instatus is an uptime monitoring, incident response, status page, and subscriber communication platform for managing service status, incidents, maintenances, components, subscribers, and monitoring workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instatus/latest
- **Category:** IT Operations / Observability
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://instatus.com
- **Vendor API docs:** https://instatus.com/help/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instatus/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Create Component](actions/create-component.md) | create |  |
| [Delete Component](actions/delete-component.md) | delete |  |
| [Get Component](actions/get-component.md) | read |  |
| [List Components](actions/list-components.md) | read |  |
| [Update Component](actions/update-component.md) | update |  |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create |  |
| [Delete Incident](actions/delete-incident.md) | delete |  |
| [Get Incident](actions/get-incident.md) | read |  |
| [List Incidents](actions/list-incidents.md) | read |  |
| [Update Incident](actions/update-incident.md) | update |  |

### Incident Update

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident Update](actions/create-incident-update.md) | create |  |
| [Get Incident Update](actions/get-incident-update.md) | read |  |
| [Update Incident Update](actions/update-incident-update.md) | update |  |

### Maintenance

| Action | Operation | Description |
| --- | --- | --- |
| [Create Maintenance](actions/create-maintenance.md) | create |  |
| [Delete Maintenance](actions/delete-maintenance.md) | delete |  |
| [Get Maintenance](actions/get-maintenance.md) | read |  |
| [List Maintenances](actions/list-maintenances.md) | read |  |
| [Update Maintenance](actions/update-maintenance.md) | update |  |

### Status Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Status Page](actions/create-status-page.md) | create |  |
| [Delete Status Page](actions/delete-status-page.md) | delete |  |
| [List Status Pages](actions/list-status-pages.md) | read |  |
| [Update Status Page](actions/update-status-page.md) | update |  |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribers](actions/list-subscribers.md) | read |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read |  |

