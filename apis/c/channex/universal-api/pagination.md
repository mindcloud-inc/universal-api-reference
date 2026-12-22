# Channex Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Channex expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-booking-revisions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Channex actions that support pagination

- [List Booking Revisions](actions/list-booking-revisions.md)
- [List Bookings](actions/list-bookings.md)
- [List Channel Availability Rules](actions/list-channel-availability-rules.md)
- [List Properties](actions/list-properties.md)
- [List Rate Plans](actions/list-rate-plans.md)
- [List Room Types](actions/list-room-types.md)
