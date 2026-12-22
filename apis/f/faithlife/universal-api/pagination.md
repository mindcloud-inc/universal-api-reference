# Faithlife Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Faithlife expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faithlife/actions/get-group-newsfeed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Faithlife actions that support pagination

- [Get Group Newsfeed](actions/get-group-newsfeed.md)
- [List Group Invites](actions/list-group-invites.md)
- [List Groups For User](actions/list-groups-for-user.md)
- [List My Invites](actions/list-my-invites.md)
- [Search Groups](actions/search-groups.md)
- [Search Users](actions/search-users.md)
