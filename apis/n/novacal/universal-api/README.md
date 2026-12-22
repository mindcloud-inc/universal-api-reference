# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-novacal-io-48x48_1778172727466.png" alt="Novacal logo" width="28" height="28"> Novacal: Universal API

Novacal is a scheduling and booking platform for managing event types, availability, bookings, teams, booking forms, and user profile settings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/novacal/latest
- **Category:** Productivity / Scheduling
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.novacal.io/
- **Vendor API docs:** https://docs.novacal.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Availability](actions/get-availability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novacal/actions/get-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Book Event](actions/book-event.md) | create | Creates a new event booking in Novacal. |
| [Cancel Event](actions/cancel-event.md) | update | Cancels an existing event in Novacal. |
| [Get Event](actions/get-event.md) | read | Retrieves event details from Novacal. |
| [List Events](actions/list-events.md) | read | Retrieves events from Novacal. |
| [Reschedule Event](actions/reschedule-event.md) | update | Updates an existing event in Novacal. |

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability](actions/get-availability.md) | read | Retrieves availability from Novacal. |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Type](actions/create-event-type.md) | create | Creates a new event type in Novacal. |
| [Delete Event Type](actions/delete-event-type.md) | delete | Deletes an existing event type from Novacal. |
| [Get Event Type](actions/get-event-type.md) | read | Retrieves event type details from Novacal. |
| [List Event Types](actions/list-event-types.md) | read | Retrieves event types from Novacal. |
| [Update Event Type](actions/update-event-type.md) | update | Updates an existing event type in Novacal. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking Form Field](actions/create-booking-form-field.md) | create | Creates a new booking form field in Novacal. |
| [Delete Booking Form Field](actions/delete-booking-form-field.md) | delete | Deletes an existing booking form field from Novacal. |
| [List Booking Form Fields](actions/list-booking-form-fields.md) | read | Retrieves booking form fields from Novacal. |
| [Update Booking Form Field](actions/update-booking-form-field.md) | update | Updates an existing booking form field in Novacal. |
| [Update Booking Form Field Order](actions/update-booking-form-field-order.md) | update | Updates booking form field order in Novacal. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves team details from Novacal. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Novacal. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Novacal. |
| [Update Current User](actions/update-current-user.md) | update | Updates the current user in Novacal. |

