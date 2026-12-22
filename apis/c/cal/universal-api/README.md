# <img src="https://images.mindcloud.co/apps/icons/calcom_1773090900010.png" alt="Cal.com logo" width="28" height="28"> Cal.com: Universal API

Manage bookings, event types, schedules, and availability

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cal/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cal.com
- **Vendor API docs:** https://cal.com/docs/api-reference/v2/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bookings](actions/list-bookings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cal/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Booking Attendee](actions/add-booking-attendee.md) | update | Updates a booking in Cal.com by adding an attendee. |
| [Add Booking Guests](actions/add-booking-guests.md) | update | Updates a booking in Cal.com by adding guests. |
| [Cancel Booking](actions/cancel-booking.md) | update | Updates a booking in Cal.com by canceling it. |
| [Confirm Booking](actions/confirm-booking.md) | update | Updates a booking in Cal.com by confirming it. |
| [Create Booking](actions/create-booking.md) | create | Creates a booking in Cal.com. |
| [Decline Booking](actions/decline-booking.md) | update | Updates a booking in Cal.com by declining it. |
| [Delete Reserved Slot](actions/delete-reserved-slot.md) | delete | Deletes a reserved slot from Cal.com. |
| [Get Available Slots](actions/get-available-slots.md) | read | Retrieves available slots from Cal.com. |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from Cal.com. |
| [Get Reserved Slot](actions/get-reserved-slot.md) | read | Retrieves a reserved slot from Cal.com. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Cal.com. |
| [Reschedule Booking](actions/reschedule-booking.md) | update | Updates a booking in Cal.com by rescheduling it. |
| [Reserve Slot](actions/reserve-slot.md) | create | Creates a slot reservation in Cal.com. |
| [Update Booking Location](actions/update-booking-location.md) | update | Updates a booking location in Cal.com. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Type](actions/create-event-type.md) | create | Creates an event type in Cal.com. |
| [Delete Event Type](actions/delete-event-type.md) | delete | Deletes an event type from Cal.com. |
| [Get Event Type](actions/get-event-type.md) | read | Retrieves an event type from Cal.com. |
| [List Event Types](actions/list-event-types.md) | read | Retrieves event types from Cal.com. |
| [Update Event Type](actions/update-event-type.md) | update | Updates an event type in Cal.com. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a schedule in Cal.com. |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes a schedule from Cal.com. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves a schedule from Cal.com. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves schedules from Cal.com. |
| [Update Schedule](actions/update-schedule.md) | update | Updates a schedule in Cal.com. |

