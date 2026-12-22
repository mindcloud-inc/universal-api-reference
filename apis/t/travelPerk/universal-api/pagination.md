# TravelPerk Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model TravelPerk expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## TravelPerk actions that support pagination

- [List Bookings](actions/list-bookings.md)
- [List Cost Centers](actions/list-cost-centers.md)
- [List Invoice Lines](actions/list-invoice-lines.md)
- [List Invoice Profiles](actions/list-invoice-profiles.md)
- [List Invoices](actions/list-invoices.md)
- [List SCIM Users](actions/list-scim-users.md)
- [List Trips](actions/list-trips.md)
- [List Users](actions/list-users.md)
