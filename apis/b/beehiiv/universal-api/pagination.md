# Beehiiv Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Beehiiv expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beehiiv/actions/list-bulk-subscription-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Beehiiv actions that support pagination

- [List Bulk Subscription Updates](actions/list-bulk-subscription-updates.md)
- [List Publication Email Blasts](actions/list-publication-email-blasts.md)
- [List Publication Posts](actions/list-publication-posts.md)
- [List Publications](actions/list-publications.md)
- [List Subscriptions](actions/list-subscriptions.md)
