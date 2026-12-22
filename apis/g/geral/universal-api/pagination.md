# Geral Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Geral expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/list-account-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Geral actions that support pagination

- [List Account Logs](actions/list-account-logs.md)
- [List Collected Data](actions/list-collected-data.md)
- [List Domains](actions/list-domains.md)
- [List Links](actions/list-links.md)
- [List Notification Handlers](actions/list-notification-handlers.md)
- [List Payments](actions/list-payments.md)
- [List Pixels](actions/list-pixels.md)
- [List QR Codes](actions/list-qr-codes.md)
- [List Splash Pages](actions/list-splash-pages.md)
- [List Statistics](actions/list-statistics.md)
