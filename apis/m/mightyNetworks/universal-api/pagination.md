# Mighty Networks Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Mighty Networks expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}"
  },
  "limit": 25,
  "offset": 0
}'
```

## Mighty Networks actions that support pagination

- [List Events](actions/list-events.md)
- [List Network Members](actions/list-network-members.md)
- [List Plans](actions/list-plans.md)
- [List Post Comments](actions/list-post-comments.md)
- [List Posts](actions/list-posts.md)
- [List Space Members](actions/list-space-members.md)
- [List Spaces](actions/list-spaces.md)
