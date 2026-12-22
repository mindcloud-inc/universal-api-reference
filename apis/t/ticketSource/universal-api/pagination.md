# TicketSource Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model TicketSource expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketSource/actions/list-booking-seats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookingId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## TicketSource actions that support pagination

- [List Booking Seats](actions/list-booking-seats.md)
- [List Customer Bookings](actions/list-customer-bookings.md)
- [List Customer Notes](actions/list-customer-notes.md)
- [List Customers](actions/list-customers.md)
- [List Date Bookings](actions/list-date-bookings.md)
- [List Event Dates](actions/list-event-dates.md)
- [List Event Venues](actions/list-event-venues.md)
- [List Events](actions/list-events.md)
- [List Venue Dates](actions/list-venue-dates.md)
