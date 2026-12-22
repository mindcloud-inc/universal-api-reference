# AWeber Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model AWeber expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/find-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## AWeber actions that support pagination

- [Find Lists](actions/find-lists.md)
- [Find Subscribers For Account](actions/find-subscribers-for-account.md)
- [Find Subscribers For List](actions/find-subscribers-for-list.md)
- [List Accounts](actions/list-accounts.md)
- [List Broadcasts](actions/list-broadcasts.md)
- [List Integrations](actions/list-integrations.md)
- [List Lists](actions/list-lists.md)
- [List Subscribers](actions/list-subscribers.md)
