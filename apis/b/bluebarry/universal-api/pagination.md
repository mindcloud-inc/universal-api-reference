# Bluebarry Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Bluebarry expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/list-advisors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Bluebarry actions that support pagination

- [List Advisors](actions/list-advisors.md)
- [List Answers](actions/list-answers.md)
- [List Landing Pages](actions/list-landing-pages.md)
- [List Live Product Feeds](actions/list-live-product-feeds.md)
- [List Products](actions/list-products.md)
- [List Questions](actions/list-questions.md)
- [List Settings](actions/list-settings.md)
- [List Webhook Subscriptions](actions/list-webhook-subscriptions.md)
