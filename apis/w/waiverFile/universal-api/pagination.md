# WaiverFile Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model WaiverFile expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waiver-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z",
    "includeCustomColumns": true,
    "consolidateParticipants": true,
    "pageIndex": 1,
    "pageSize": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## WaiverFile actions that support pagination

- [List Waiver Data](actions/list-waiver-data.md)
- [List Waivers by Date Range](actions/list-waivers-by-date-range.md)
