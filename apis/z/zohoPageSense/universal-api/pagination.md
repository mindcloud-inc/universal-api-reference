# Zoho PageSense Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoho PageSense expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/day-wise-stats-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "fullTrackingReports.startDate": "2026-05-07T12:00:00.000Z",
    "fullTrackingReports.endDate": "2026-05-07T12:00:00.000Z",
    "fullTrackingReports.primaryDimension": "string",
    "fullTrackingReports.metrics": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Zoho PageSense actions that support pagination

- [Day-Wise Stats Reports](actions/day-wise-stats-reports.md)
- [Individual Stats Report](actions/individual-stats-report.md)
- [Total Stats Report](actions/total-stats-report.md)
