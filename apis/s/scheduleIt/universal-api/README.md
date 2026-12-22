# <img src="https://images.mindcloud.co/apps/icons/schedule-it_1774385899152.png" alt="Schedule It logo" width="28" height="28"> Schedule It: Universal API

Schedule resources, staff, rooms, and equipment

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scheduleIt/latest
- **Category:** Productivity / Scheduling
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scheduleit.com
- **Vendor API docs:** https://www.scheduleit.com/faq/10640/is-there-a-rest-api-or-webhooks

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scheduleIt/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Schedule It. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Schedule It. |
| [Get Event](actions/get-event.md) | read | Retrieves event details from Schedule It. |
| [List Events](actions/list-events.md) | read | Retrieves events from Schedule It. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Schedule It. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Schedule It. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Schedule It. |
| [Get Group](actions/get-group.md) | read | Retrieves group details from Schedule It. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Schedule It. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Schedule It. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | read | Retrieves label details from Schedule It. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Schedule It. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Schedule It. |
| [Delete Resource](actions/delete-resource.md) | delete | Deletes an existing resource from Schedule It. |
| [Get Resource](actions/get-resource.md) | read | Retrieves resource details from Schedule It. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from Schedule It. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Schedule It. |

