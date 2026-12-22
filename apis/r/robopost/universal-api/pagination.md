# Robopost Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Robopost expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/robopost/actions/list-aggregated-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Robopost actions that support pagination

- [List Aggregated Analytics](actions/list-aggregated-analytics.md)
- [List GMB Threads for One Channel](actions/list-gmb-threads-for-one-channel.md)
- [List Social Inbox Items](actions/list-social-inbox-items.md)
- [List Social Inbox Threads Grouped by Post](actions/list-social-inbox-threads-grouped-by-post.md)
- [List Video Tasks](actions/list-video-tasks.md)
