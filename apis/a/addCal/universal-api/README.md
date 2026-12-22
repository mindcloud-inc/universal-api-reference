# <img src="https://images.mindcloud.co/apps/icons/add-cal_1774550196819.png" alt="AddCal logo" width="28" height="28"> AddCal: Universal API

AddCal: Create and manage calendar events, calendars, and RSVPs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/addCal/latest
- **Category:** Productivity / Scheduling
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://addcal.co
- **Vendor API docs:** https://addcal.co/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addCal/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event RSVP](actions/create-event-rsvp.md) | create | Creates an RSVP for a specific AddCal event. |
| [Delete Event RSVP](actions/delete-event-rsvp.md) | delete | Deletes an RSVP from a specific AddCal event. |
| [Get Event RSVP](actions/get-event-rsvp.md) | read | Retrieves an RSVP from a specific AddCal event. |
| [List Event RSVPs](actions/list-event-rsvps.md) | read | Retrieves RSVPs for a specific AddCal event. |
| [Update Event RSVP](actions/update-event-rsvp.md) | update | Updates an RSVP for a specific AddCal event. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new calendar in AddCal. |
| [Delete Calendar](actions/delete-calendar.md) | delete | Deletes an existing calendar from AddCal. |
| [Get Calendar](actions/get-calendar.md) | read | Retrieves a calendar from AddCal. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from AddCal. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in AddCal. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Event](actions/create-calendar-event.md) | create | Creates an event in a specific AddCal calendar. |
| [Create Event](actions/create-event.md) | create | Creates an event in AddCal with smart calendar defaults. |
| [Delete Calendar Event](actions/delete-calendar-event.md) | delete | Deletes an event from a specific AddCal calendar. |
| [Get Calendar Event](actions/get-calendar-event.md) | read | Retrieves an event from a specific AddCal calendar. |
| [List Calendar Events](actions/list-calendar-events.md) | read | Retrieves events from a specific AddCal calendar. |
| [List Events](actions/list-events.md) | read | Retrieves events from AddCal. |
| [Update Calendar Event](actions/update-calendar-event.md) | update | Updates an event in a specific AddCal calendar. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from AddCal. |

