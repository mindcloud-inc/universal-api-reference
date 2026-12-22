# Website Toolbox Community Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Website Toolbox Community expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/websiteToolboxCommunity/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Website Toolbox Community actions that support pagination

- [List Categories](actions/list-categories.md)
- [List Conversations](actions/list-conversations.md)
- [List Messages](actions/list-messages.md)
- [List Moderators](actions/list-moderators.md)
- [List Page Views](actions/list-page-views.md)
- [List Posts](actions/list-posts.md)
- [List Tags](actions/list-tags.md)
- [List Topics](actions/list-topics.md)
- [List User Groups](actions/list-user-groups.md)
