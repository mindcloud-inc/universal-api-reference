# Dealfront Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Dealfront expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/list-custom-feed-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "customFeedId": "string",
    "startDate": "string",
    "endDate": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Dealfront actions that support pagination

- [List Custom Feed Leads](actions/list-custom-feed-leads.md)
- [List Lead Visits](actions/list-lead-visits.md)
- [List Leads](actions/list-leads.md)
- [List Visits](actions/list-visits.md)
