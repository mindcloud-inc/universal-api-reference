# <img src="https://images.mindcloud.co/apps/icons/a7222963c3a5d48ad819450ccceb565b_1775165626147.png" alt="Zoho Calendar logo" width="28" height="28"> Zoho Calendar: Universal API

Manage calendars, schedule events, and coordinate team availability

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoCalendar/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/calendar/
- **Vendor API docs:** https://www.zoho.com/calendar/help/api/introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calendars](actions/list-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCalendar/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new personal calendar in Zoho Calendar. |
| [Delete Calendar](actions/delete-calendar.md) | delete | Deletes an existing calendar from Zoho Calendar. |
| [Get Calendar Details](actions/get-calendar-details.md) | read | Retrieves details for a calendar in Zoho Calendar. |
| [Get Shared Calendar Details](actions/get-shared-calendar-details.md) | read | Retrieves details for a shared calendar in Zoho Calendar. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves user calendars from Zoho Calendar. |
| [Share Calendar](actions/share-calendar.md) | update | Updates calendar sharing in Zoho Calendar. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in Zoho Calendar. |

### Calendar Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Settings](actions/get-calendar-settings.md) | read | Retrieves calendar settings from Zoho Calendar. |
| [Update Calendar Settings](actions/update-calendar-settings.md) | update | Updates calendar settings in Zoho Calendar. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Zoho Calendar. |
| [Create Event Using Smart Add](actions/create-event-using-smart-add.md) | create | Creates a new event in Zoho Calendar using Smart Add. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Zoho Calendar. |
| [Get Event By Instance](actions/get-event-by-instance.md) | read | Retrieves instances of a recurring event in Zoho Calendar. |
| [Get Event Details](actions/get-event-details.md) | read | Retrieves details for an event in Zoho Calendar. |
| [List Events](actions/list-events.md) | read | Retrieves events from a Zoho Calendar calendar. |
| [Move Event](actions/move-event.md) | update | Moves an event to another calendar in Zoho Calendar. |
| [Partial Update Event](actions/partial-update-event.md) | update | Updates specific event fields in Zoho Calendar. |
| [Search Events](actions/search-events.md) | read | Finds events in a Zoho Calendar calendar. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Zoho Calendar. |

### Free Busy

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Free Busy Details](actions/get-user-free-busy-details.md) | read | Retrieves user free/busy details from Zoho Calendar. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Attendees Details](actions/get-group-attendees-details.md) | read | Retrieves group attendee details for an event in Zoho Calendar. |
| [List Group Calendars](actions/list-group-calendars.md) | read | Retrieves group calendars from Zoho Calendar. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Details](actions/get-notification-details.md) | read | Retrieves notification details from Zoho Calendar. |
| [Update Notification Details](actions/update-notification-details.md) | update | Updates notification details in Zoho Calendar. |

