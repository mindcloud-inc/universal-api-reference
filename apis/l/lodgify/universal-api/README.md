# <img src="https://images.mindcloud.co/apps/icons/lodgify_1773411423046.png" alt="Lodgify logo" width="28" height="28"> Lodgify: Universal API

Manage Lodgify properties, availability, reservations, rates, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lodgify/latest
- **Category:** Commerce
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lodgify.com
- **Vendor API docs:** https://docs.lodgify.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Properties](actions/list-properties.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/list-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [List Availability](actions/list-availability.md) | read | Retrieves availability calendar data from Lodgify. |
| [Update Room Availability](actions/update-room-availability.md) | update | Updates a room's availability in Lodgify. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves a list of countries from Lodgify. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves a list of currencies from Lodgify. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Get Property](actions/get-property.md) | read | Retrieves details for a property from Lodgify. |
| [List Properties](actions/list-properties.md) | read | Retrieves a list of properties from Lodgify. |

### Rate Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate Calendar](actions/get-rate-calendar.md) | read | Retrieves a nightly rate calendar from Lodgify. |

### Reservation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking](actions/get-booking.md) | read | Retrieves details for a booking from Lodgify. |
| [Get Thread Details](actions/get-thread-details.md) | read | Retrieves message thread details from Lodgify. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings and enquiries from Lodgify. |
| [Update Reservation Status](actions/update-reservation-status.md) | update | Updates a booking's status in Lodgify. |

### Room

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Rooms](actions/list-available-rooms.md) | read | Retrieves available room types from Lodgify. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Lodgify. |

