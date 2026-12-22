# <img src="https://images.mindcloud.co/apps/icons/ae1b268c-2c18-4f5e-85b6-b166a89b5865-2_1777311309919.png" alt="Spike.sh logo" width="28" height="28"> Spike.sh: Universal API

Incident management and on-call platform for alerts, escalations, services, and status pages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spikesh/latest
- **Category:** IT Operations / Observability
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://spike.sh/
- **Vendor API docs:** https://docs.spike.sh/spike-api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Users](actions/get-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spikesh/actions/get-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [List Alert Rules](actions/list-alert-rules.md) | read | Retrieves alert rules for a team in Spike.sh. |

### Escalations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Escalation](actions/get-escalation.md) | read | Retrieves escalation policy details from Spike.sh. |
| [List Escalations](actions/list-escalations.md) | read | Retrieves all escalation policies from Spike.sh. |

### Incidents

| Action | Operation | Description |
| --- | --- | --- |
| [List Acknowledged Incidents](actions/list-acknowledged-incidents.md) | read | Retrieves acknowledged incidents for a team in Spike.sh. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves incidents for a team in Spike.sh. |
| [List Service Incidents](actions/list-service-incidents.md) | read | Retrieves incidents for a service in Spike.sh. |
| [List Triggered Incidents](actions/list-triggered-incidents.md) | read | Retrieves triggered incidents for a team in Spike.sh. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Integrations](actions/list-available-integrations.md) | read | Retrieves all integrations available in Spike.sh. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations for a team in Spike.sh. |
| [List Service Integrations](actions/list-service-integrations.md) | read | Retrieves integrations for a service in Spike.sh. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Info](actions/get-organization-info.md) | read | Retrieves details for your Spike.sh organization. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Active On-Call Shifts](actions/list-active-on-call-shifts.md) | read | Retrieves active on-call shifts from Spike.sh. |
| [List On-Calls](actions/list-on-calls.md) | read | Retrieves on-call schedules for a team in Spike.sh. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a new service in Spike.sh. |
| [Get Service](actions/get-service.md) | read | Retrieves service details and incidents from Spike.sh. |
| [List Services](actions/list-services.md) | read | Retrieves services for a team in Spike.sh. |
| [Update Service](actions/update-service.md) | update | Updates an existing service in Spike.sh. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List All Teams](actions/list-all-teams.md) | read | Retrieves all teams in your Spike.sh organization. |
| [List My Teams](actions/list-my-teams.md) | read | Retrieves teams you belong to in Spike.sh. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read | Retrieves all users in your Spike.sh organization. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a specific user from your Spike.sh organization. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves all members in your Spike.sh organization. |

