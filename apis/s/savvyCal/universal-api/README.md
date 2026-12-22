# <img src="https://images.mindcloud.co/apps/icons/savvy-cal_1773841790020.png" alt="SavvyCal logo" width="28" height="28"> SavvyCal: Universal API

Schedule meetings, manage booking links, webhooks, and workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/savvyCal/latest
- **Category:** Productivity / Project Management
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://savvycal.com
- **Vendor API docs:** https://developers.savvycal.com/category/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/savvyCal/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Event](actions/cancel-event.md) | update |  |
| [Create Event](actions/create-event.md) | create |  |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Personal Scheduling Link](actions/create-personal-scheduling-link.md) | create |  |
| [Create Scope Scheduling Link](actions/create-scope-scheduling-link.md) | create |  |
| [Delete Scheduling Link](actions/delete-scheduling-link.md) | delete |  |
| [Duplicate Scheduling Link](actions/duplicate-scheduling-link.md) | create |  |
| [Get Scheduling Link](actions/get-scheduling-link.md) | read |  |
| [List Available Time Slots](actions/list-available-time-slots.md) | read |  |
| [List Scheduling Links](actions/list-scheduling-links.md) | read |  |
| [Toggle Scheduling Link](actions/toggle-scheduling-link.md) | update |  |
| [Update Scheduling Link](actions/update-scheduling-link.md) | update |  |

### Timezone Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Zone](actions/get-time-zone.md) | read |  |
| [List Time Zones](actions/list-time-zones.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Rules](actions/list-workflow-rules.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |

