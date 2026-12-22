# <img src="https://images.mindcloud.co/apps/icons/orufy-bookings_1774367487119.png" alt="Orufy Bookings logo" width="28" height="28"> Orufy Bookings: Universal API

Orufy Bookings is an online scheduling platform for creating booking pages, managing availability, sharing scheduling links, handling contacts, and coordinating meetings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orufyBookings/latest
- **Category:** Productivity / Scheduling
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://orufy.com/bookings
- **Vendor API docs:** https://orufy.com/support/bookings

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking](actions/cancel-booking.md) | update |  |
| [Create Booking](actions/create-booking.md) | create |  |
| [Reschedule Booking](actions/reschedule-booking.md) | update |  |
| [Validate Booking Slot](actions/validate-booking-slot.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read |  |
| [Get Public Event](actions/get-public-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |
| [List Public Events](actions/list-public-events.md) | read |  |

### Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Queue Status](actions/get-booking-queue-status.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Availability](actions/get-event-availability.md) | read |  |

