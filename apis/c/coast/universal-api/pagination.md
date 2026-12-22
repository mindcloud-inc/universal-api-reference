# Coast Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Coast expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coast/actions/getcards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Coast actions that support pagination

- [Get All Cards](actions/getcards.md)
- [Get All Departments](actions/getdepartments.md)
- [Get All Locations](actions/getlocations.md)
- [Get All People](actions/getpeople.md)
- [Get All Policies](actions/getpolicies.md)
- [Get All Purchases](actions/getpurchases.md)
- [Get All Roles](actions/getroles.md)
- [Get All Vehicles](actions/getvehicles.md)
