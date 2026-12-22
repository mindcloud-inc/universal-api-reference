# Leadfeeder Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Leadfeeder expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-custom-feed-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customFeedId": "all_leads",
    "startDate": "2026-04-01",
    "endDate": "2026-04-13"
  },
  "limit": 25,
  "offset": 0
}'
```

## Leadfeeder actions that support pagination

- [Get Leads For Custom Feed](actions/get-custom-feed-leads.md)
- [Get Lead Visits](actions/get-lead-visits.md)
- [Get Leads](actions/get-leads.md)
- [Get Visits](actions/get-visits.md)
