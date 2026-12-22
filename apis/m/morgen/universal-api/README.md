# <img src="https://images.mindcloud.co/apps/icons/unnamed-1_1774029215781.png" alt="Morgen logo" width="28" height="28"> Morgen: Universal API

Create and manage Morgen calendar events and tasks through the public API-key surface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/morgen/latest
- **Category:** Productivity / Scheduling
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.morgen.so/
- **Vendor API docs:** https://docs.morgen.so/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Integration Accounts](actions/list-integration-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morgen/actions/list-integration-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from Morgen. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates an event in Morgen. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an event from Morgen. |
| [List Events](actions/list-events.md) | read | Retrieves events from Morgen. |
| [Update Event](actions/update-event.md) | update | Updates an event in Morgen. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read | Retrieves available integrations from Morgen. |

### Integration Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Integration Accounts](actions/list-integration-accounts.md) | read | Retrieves connected integration accounts from Morgen. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Close Task](actions/close-task.md) | update | Marks a task as completed in Morgen. |
| [Create Task](actions/create-task.md) | create | Creates a task in Morgen. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from Morgen. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Morgen. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Morgen. |
| [Reopen Task](actions/reopen-task.md) | update | Reopens a completed task in Morgen. |
| [Update Task](actions/update-task.md) | update | Updates a task in Morgen. |

