# Hightouch Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Hightouch expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hightouch/actions/list-decision-engine-flows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Hightouch actions that support pagination

- [List Decision Engine Flows](actions/list-decision-engine-flows.md)
- [List Decision Engine Messages](actions/list-decision-engine-messages.md)
- [List Destinations](actions/list-destinations.md)
- [List Event Contracts](actions/list-event-contracts.md)
- [List IDR Runs](actions/list-idr-runs.md)
- [List Models](actions/list-models.md)
- [List Sources](actions/list-sources.md)
- [List Sync Runs](actions/list-sync-runs.md)
- [List Syncs](actions/list-syncs.md)
