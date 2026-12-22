# <img src="https://images.mindcloud.co/apps/icons/r-fav_1776820655409.png" alt="Restoplace logo" width="28" height="28"> Restoplace: Universal API

Manage reservations, booking widgets, deposits, tickets, and guest communications in Restoplace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/restoplace/latest
- **Category:** Productivity / Scheduling
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://restoplace.cc/
- **Vendor API docs:** https://restoplace.cc/help/API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Address Info](actions/get-address-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/restoplace/actions/get-address-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reservation](actions/create-reservation.md) | create | Creates a new reservation in Restoplace. |
| [Get Reservation](actions/get-reservation.md) | read | Retrieves a reservation from Restoplace. |
| [List Reservations](actions/list-reservations.md) | read | Retrieves reservations from Restoplace. |
| [Update Reservation](actions/update-reservation.md) | update | Updates an existing reservation in Restoplace. |
| [Update Reservation Status](actions/update-reservation-status.md) | update | Updates a reservation status in Restoplace. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Types](actions/list-item-types.md) | read | Retrieves item types from Restoplace. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from Restoplace. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Item](actions/get-booking-item.md) | read | Retrieves a booking item from Restoplace. |
| [List Booking Items](actions/list-booking-items.md) | read | Retrieves booking items from Restoplace. |
| [Update Booking Item](actions/update-booking-item.md) | update | Updates an existing booking item in Restoplace. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Info](actions/get-address-info.md) | read | Retrieves address information from Restoplace. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hall](actions/get-hall.md) | read | Retrieves a hall from Restoplace. |
| [List Halls](actions/list-halls.md) | read | Retrieves halls from Restoplace. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Deposit](actions/calculate-deposit.md) | read | Calculates a deposit in Restoplace. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Times](actions/list-available-times.md) | read | Retrieves available booking times from Restoplace. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Reservation Cancel Reasons](actions/list-reservation-cancel-reasons.md) | read | Retrieves reservation cancel reasons from Restoplace. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Restoplace. |

