# <img src="https://images.mindcloud.co/apps/icons/ticket-source_1774381730670.png" alt="TicketSource logo" width="28" height="28"> TicketSource: Universal API

Manage events, bookings, customers, venues, and ticketing data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ticketSource/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ticketsource.co.uk
- **Vendor API docs:** https://reference.ticketsource.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketSource/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (21)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from the TicketSource account. |
| [List Customer Bookings](actions/list-customer-bookings.md) | read | Retrieves bookings for a customer from TicketSource. |
| [List Date Bookings](actions/list-date-bookings.md) | read | Retrieves bookings for a date from TicketSource. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in TicketSource. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from TicketSource. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from the TicketSource account. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from the TicketSource account. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in TicketSource. |

### Customer Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Note](actions/create-customer-note.md) | create | Creates a new customer note in TicketSource. |
| [Delete Customer Note](actions/delete-customer-note.md) | delete | Deletes an existing customer note from TicketSource. |
| [Get Customer Note](actions/get-customer-note.md) | read | Retrieves a customer note from TicketSource. |
| [List Customer Notes](actions/list-customer-notes.md) | read | Retrieves notes for a customer from TicketSource. |

### Date

| Action | Operation | Description |
| --- | --- | --- |
| [Get Date](actions/get-date.md) | read | Retrieves an event date from TicketSource. |
| [List Event Dates](actions/list-event-dates.md) | read | Retrieves dates for an event from TicketSource. |
| [List Venue Dates](actions/list-venue-dates.md) | read | Retrieves dates for a venue from TicketSource. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from the TicketSource account. |
| [List Events](actions/list-events.md) | read | Retrieves events from the TicketSource account. |

### Seat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Seat](actions/get-seat.md) | read | Retrieves a seat from the TicketSource account. |
| [List Booking Seats](actions/list-booking-seats.md) | read | Retrieves seats for a booking from TicketSource. |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Venue](actions/get-venue.md) | read | Retrieves a venue from the TicketSource account. |
| [List Event Venues](actions/list-event-venues.md) | read | Retrieves venues for an event from TicketSource. |

