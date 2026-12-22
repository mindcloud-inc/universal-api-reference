# <img src="https://images.mindcloud.co/apps/icons/onfleet_1773935135302.png" alt="Onfleet logo" width="28" height="28"> Onfleet: Universal API

Manage drivers, teams, tasks, and deliveries with Onfleet

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onfleet/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://onfleet.com
- **Vendor API docs:** https://docs.onfleet.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Key](actions/test-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Key](actions/test-api-key.md) | read | Tests an Onfleet API key for validity. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [Create Destination](actions/create-destination.md) | create | Creates a new destination in Onfleet. |
| [Get Destination](actions/get-destination.md) | read | Retrieves a destination from Onfleet. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves your organization's details from Onfleet. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new recipient in Onfleet. |
| [Find Recipient](actions/find-recipient.md) | read | Finds a recipient in Onfleet by name or phone. |
| [Get Recipient](actions/get-recipient.md) | read | Retrieves a recipient from Onfleet. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in Onfleet. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Auto-Assign Tasks](actions/auto-assign-tasks.md) | update | Assigns tasks to workers automatically in Onfleet. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Onfleet. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Onfleet. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Onfleet. |
| [List Team Tasks](actions/list-team-tasks.md) | read | Retrieves unassigned tasks for a team in Onfleet. |
| [List Worker Tasks](actions/list-worker-tasks.md) | read | Retrieves tasks assigned to a worker in Onfleet. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Onfleet. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in Onfleet. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Onfleet. |
| [List Teams](actions/list-teams.md) | read | Retrieves a list of teams from Onfleet. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in Onfleet. |

### Worker

| Action | Operation | Description |
| --- | --- | --- |
| [Create Worker](actions/create-worker.md) | create | Creates a new worker in Onfleet. |
| [Get Worker](actions/get-worker.md) | read | Retrieves a worker from Onfleet. |
| [Get Workers By Location](actions/get-workers-by-location.md) | read | Finds workers in Onfleet near a location. |
| [List Workers](actions/list-workers.md) | read | Retrieves a list of workers from Onfleet. |
| [Update Worker](actions/update-worker.md) | update | Updates an existing worker in Onfleet. |

