# <img src="https://images.mindcloud.co/apps/icons/once-hub_1773245023842.png" alt="OnceHub logo" width="28" height="28"> OnceHub: Universal API

Manage bookings, scheduling resources, and webhooks in OnceHub

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onceHub/latest
- **Category:** Productivity / Scheduling
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.oncehub.com
- **Vendor API docs:** https://developers.oncehub.com/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking](actions/cancel-booking.md) | update |  |
| [Get Booking](actions/get-booking.md) | read |  |
| [List Bookings](actions/list-bookings.md) | read |  |
| [Request Booking Reschedule](actions/request-booking-reschedule.md) | update |  |
| [Set Booking No-Show](actions/set-booking-no-show.md) | update |  |

### Booking Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Calendar](actions/get-booking-calendar.md) | read |  |
| [List Booking Calendars](actions/list-booking-calendars.md) | read |  |

### Booking Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Pages](actions/list-booking-pages.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Types](actions/list-event-types.md) | read |  |

### Master Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Master Pages](actions/list-master-pages.md) | read |  |

### One-time Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking Calendar One-Time Link](actions/create-booking-calendar-one-time-link.md) | create |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read |  |
| [List Teams](actions/list-teams.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

