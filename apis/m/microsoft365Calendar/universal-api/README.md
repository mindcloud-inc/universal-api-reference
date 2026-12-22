# <img src="https://images.mindcloud.co/apps/icons/microsoft-icon_1776116380940.png" alt="Microsoft 365 Calendar logo" width="28" height="28"> Microsoft 365 Calendar: Universal API

Access Microsoft 365 calendar data through Microsoft Graph, including calendars, events, and calendar views for the signed-in user.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoft365Calendar/latest
- **Category:** Productivity / Scheduling
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://outlook.office.com/calendar/
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/resources/calendar?view=graph-rest-1.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calendars](actions/list-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from Microsoft 365 Calendar. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Event](actions/accept-event.md) | update | Accepts an event invitation in Microsoft 365 Calendar. |
| [Create Event](actions/create-event2.md) | create | Create a new event in Microsoft 365 Calendar. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Microsoft 365 Calendar. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Microsoft 365 Calendar. |
| [List Calendar View](actions/list-calendar-view.md) | read | Retrieves events from Microsoft 365 Calendar for a time range. |
| [List Events](actions/list-events.md) | read | Retrieves events from Microsoft 365 Calendar. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Microsoft 365 Calendar. |

