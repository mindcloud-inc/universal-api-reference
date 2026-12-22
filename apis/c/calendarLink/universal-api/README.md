# <img src="https://images.mindcloud.co/apps/icons/calendar-link_1774640686518.png" alt="CalendarLink logo" width="28" height="28"> CalendarLink: Universal API

Create and share calendar links, subscription calendars, and RSVPs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calendarLink/latest
- **Category:** Productivity / Scheduling
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://calendarlink.com
- **Vendor API docs:** https://api.swaggerhub.com/apis/Calendarlink/calendarlink/1.0.3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendarLink/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from a CalendarLink organization. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from a CalendarLink organization. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a CalendarLink organization. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in a CalendarLink organization. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from a CalendarLink organization. |
| [List Events](actions/list-events.md) | read | Retrieves events from a CalendarLink organization. |
| [List Past Events](actions/list-past-events.md) | read | Retrieves past events from a CalendarLink organization. |

### Event Registration

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Registrations](actions/list-event-registrations.md) | read | Retrieves event registrations from a CalendarLink event. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from CalendarLink. |

