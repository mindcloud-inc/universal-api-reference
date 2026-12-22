# <img src="https://images.mindcloud.co/apps/icons/pager-duty_1773431117808.png" alt="PagerDuty logo" width="28" height="28"> PagerDuty: Universal API

Manage incidents, services, schedules, teams, and on-call operations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pagerDuty/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pagerduty.com
- **Vendor API docs:** https://developer.pagerduty.com/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Abilities](actions/list-abilities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagerDuty/actions/list-abilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Ability

| Action | Operation | Description |
| --- | --- | --- |
| [List Abilities](actions/list-abilities.md) | read |  |

### Escalation Policy

| Action | Operation | Description |
| --- | --- | --- |
| [List Escalation Policies](actions/list-escalation-policies.md) | read |  |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create |  |
| [List Incidents](actions/list-incidents.md) | read |  |
| [Update Incident](actions/update-incident.md) | update |  |

### On-call

| Action | Operation | Description |
| --- | --- | --- |
| [List On-Calls](actions/list-on-calls.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedules](actions/list-schedules.md) | read |  |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create |  |
| [Delete Service](actions/delete-service.md) | delete |  |
| [List Services](actions/list-services.md) | read |  |
| [Update Service](actions/update-service.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

