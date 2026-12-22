# ShareFile Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ShareFile expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## ShareFile actions that support pagination

- [Get Current Account](actions/get-current-account.md)
- [Get Current User](actions/get-current-user.md)
- [Get Home Folder for Current User](actions/get-home-folder-for-current-user.md)
- [List Groups](actions/list-groups.md)
- [List Item Children](actions/list-item-children.md)
- [List Shares](actions/list-shares.md)
- [List Zones](actions/list-zones.md)
