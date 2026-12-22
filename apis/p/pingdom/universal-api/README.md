# <img src="https://images.mindcloud.co/apps/icons/pingdom_1774471428511.png" alt="Pingdom logo" width="28" height="28"> Pingdom: Universal API

Monitor uptime, manage alerts, and run synthetic checks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pingdom/latest
- **Category:** IT Operations / Observability
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pingdom.com
- **Vendor API docs:** https://docs.pingdom.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [List Actions](actions/list-actions.md) | read |  |

### Check Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Check Results](actions/list-check-results.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read |  |

### Maintenance Window

| Action | Operation | Description |
| --- | --- | --- |
| [Create Maintenance Window](actions/create-maintenance-window.md) | create |  |
| [Delete Maintenance Window](actions/delete-maintenance-window.md) | delete |  |
| [Get Maintenance Window](actions/get-maintenance-window.md) | read |  |
| [List Maintenance Windows](actions/list-maintenance-windows.md) | read |  |
| [Update Maintenance Window](actions/update-maintenance-window.md) | update |  |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Check](actions/create-check.md) | create |  |
| [Delete Check](actions/delete-check.md) | delete |  |
| [Get Check](actions/get-check.md) | read |  |
| [List Checks](actions/list-checks.md) | read |  |
| [Update Check](actions/update-check.md) | update |  |
| [Update Checks](actions/update-checks.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create |  |
| [Delete Team](actions/delete-team.md) | delete |  |
| [Get Team](actions/get-team.md) | read |  |
| [List Teams](actions/list-teams.md) | read |  |
| [Update Team](actions/update-team.md) | update |  |

