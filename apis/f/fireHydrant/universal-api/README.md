# <img src="https://images.mindcloud.co/apps/icons/fire-hydrant_1776981308987.png" alt="FireHydrant logo" width="28" height="28"> FireHydrant: Universal API

FireHydrant is an alerting and incident management platform for declaring incidents, coordinating responders, automating response work, and reviewing reliability events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fireHydrant/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://firehydrant.com
- **Vendor API docs:** https://docs.firehydrant.com/reference/introduction-to-the-firehydrant-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Environments](actions/list-environments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment](actions/get-environment.md) | read | Retrieves an environment from FireHydrant. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from FireHydrant. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Events](actions/list-incident-events.md) | read | Retrieves incident events from FireHydrant. |

### Functionality

| Action | Operation | Description |
| --- | --- | --- |
| [List Functionalities](actions/list-functionalities.md) | read | Retrieves all functionality records from FireHydrant. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Incident](actions/archive-incident.md) | delete | Archives an existing incident in FireHydrant. |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in FireHydrant. |
| [Get Incident](actions/get-incident.md) | read | Retrieves an incident from FireHydrant. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves incidents from FireHydrant. |
| [Update Incident](actions/update-incident.md) | update | Updates an existing incident in FireHydrant. |

### Incident Impact

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Impacts](actions/list-incident-impacts.md) | read | Retrieves incident impacts by type from FireHydrant. |

### Incident Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident Note](actions/create-incident-note.md) | create | Creates a new incident note in FireHydrant. |

### Incident Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Roles](actions/list-incident-roles.md) | read | Retrieves incident roles from FireHydrant. |

### Incident Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident Task](actions/create-incident-task.md) | create | Creates a new incident task in FireHydrant. |
| [List Incident Tasks](actions/list-incident-tasks.md) | read | Retrieves incident tasks from FireHydrant. |
| [Update Incident Task](actions/update-incident-task.md) | update | Updates an existing incident task in FireHydrant. |

### Incident Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Types](actions/list-incident-types.md) | read | Retrieves incident types from FireHydrant. |

### Priority

| Action | Operation | Description |
| --- | --- | --- |
| [List Priorities](actions/list-priorities.md) | read | Retrieves incident priorities from FireHydrant. |

### Role Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Assignees](actions/list-incident-assignees.md) | read | Retrieves incident role assignments from FireHydrant. |

### Runbook

| Action | Operation | Description |
| --- | --- | --- |
| [List Runbooks](actions/list-runbooks.md) | read | Retrieves runbooks from FireHydrant. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read | Retrieves a service from FireHydrant. |
| [List Services](actions/list-services.md) | read | Retrieves services from FireHydrant. |

### Severity

| Action | Operation | Description |
| --- | --- | --- |
| [List Severities](actions/list-severities.md) | read | Retrieves incident severities from FireHydrant. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from FireHydrant. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from FireHydrant. |

