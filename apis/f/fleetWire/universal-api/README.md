# <img src="https://images.mindcloud.co/apps/icons/fleet-wire_1775134823301.png" alt="FleetWire logo" width="28" height="28"> FleetWire: Universal API

FleetWire gives rental operators API access to bookings, listings, pricing, extras, and tenant activity feeds using bearer API tokens.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fleetWire/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fleetwire.io
- **Vendor API docs:** https://documenter.getpostman.com/view/263138/Tz5p6dWS

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bookings](actions/list-bookings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Abandoned Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Abandoned Bookings](actions/list-abandoned-bookings.md) | read | Retrieves abandoned bookings from FleetWire. |

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Listing Availability](actions/get-listing-availability.md) | read | Retrieves listing availability from FleetWire. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from FleetWire. |
| [Update Booking Status](actions/update-booking-status.md) | update | Updates an existing booking status in FleetWire. |

### Booking Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zapier Booking](actions/get-zapier-booking.md) | read | Retrieves a Zapier booking from FleetWire. |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in FleetWire. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from FleetWire. |

### Extra

| Action | Operation | Description |
| --- | --- | --- |
| [List Extras](actions/list-extras.md) | read | Retrieves extras from FleetWire. |

### Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Listing](actions/get-listing.md) | read | Retrieves a listing from FleetWire. |
| [List Listings](actions/list-listings.md) | read | Retrieves listings from FleetWire. |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Listing Daily Pricing](actions/get-listing-daily-pricing.md) | read | Retrieves listing daily pricing from FleetWire. |

