# Seam Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Seam expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-connect-webviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Seam actions that support pagination

- [List Connect Webviews](actions/list-connect-webviews.md)
- [List Connected Accounts](actions/list-connected-accounts.md)
- [List Devices](actions/list-devices.md)
- [List Locks](actions/list-locks.md)
- [List Noise Sensors](actions/list-noise-sensors.md)
- [List Thermostats](actions/list-thermostats.md)
