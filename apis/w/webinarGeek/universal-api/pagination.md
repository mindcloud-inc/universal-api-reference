# WebinarGeek Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model WebinarGeek expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-broadcasts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## WebinarGeek actions that support pagination

- [List Broadcasts](actions/list-broadcasts.md)
- [List Messages](actions/list-messages.md)
- [List Questions](actions/list-questions.md)
- [List Subscription Payments](actions/list-subscription-payments.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Webinars](actions/list-webinars.md)
