# <img src="https://images.mindcloud.co/apps/icons/add-event_1773432764545.png" alt="AddEvent logo" width="28" height="28"> AddEvent: Universal API

Create, manage, and search events, calendars, RSVPs, and subscribers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/addEvent/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.addevent.com
- **Vendor API docs:** https://docs.addevent.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search calendars](actions/search-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/search-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create calendar](actions/create-calendar.md) | create |  |
| [Delete calendar](actions/delete-calendar.md) | delete |  |
| [Retrieve calendar](actions/retrieve-calendar.md) | read |  |
| [Search calendars](actions/search-calendars.md) | read |  |
| [Update calendar](actions/update-calendar.md) | update |  |

### Calendar Template

| Action | Operation | Description |
| --- | --- | --- |
| [List calendar templates](actions/list-calendar-templates.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create event](actions/create-event.md) | create |  |
| [Delete event](actions/delete-event.md) | delete |  |
| [Retrieve event](actions/retrieve-event.md) | read |  |
| [Search events](actions/search-events.md) | read |  |
| [Update event](actions/update-event.md) | update |  |

### Event Template

| Action | Operation | Description |
| --- | --- | --- |
| [List event templates](actions/list-event-templates.md) | read |  |

### Rsvp Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [Create RSVP attendee](actions/create-rsvp-attendee.md) | create |  |
| [Delete RSVP attendee](actions/delete-rsvp-attendee.md) | delete |  |
| [Retrieve RSVP attendee](actions/retrieve-rsvp-attendee.md) | read |  |
| [Search RSVP attendees](actions/search-rsvp-attendees.md) | read |  |
| [Update RSVP attendee](actions/update-rsvp-attendee.md) | update |  |

### Rsvp Form

| Action | Operation | Description |
| --- | --- | --- |
| [List RSVP forms](actions/list-rsvp-forms.md) | read |  |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Delete calendar subscriber](actions/delete-calendar-subscriber.md) | delete |  |
| [Retrieve calendar subscriber](actions/retrieve-calendar-subscriber.md) | read |  |
| [Search calendar subscribers](actions/search-calendar-subscribers.md) | read |  |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List timezones](actions/list-timezones.md) | read |  |

