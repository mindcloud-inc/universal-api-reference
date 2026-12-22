# ADP Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ADP expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/get-workers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## ADP actions that support pagination

- [List Workers](actions/get-workers.md)
- [List Associate Work Locations](actions/list-associate-work-locations.md)
- [List Business Units](actions/list-business-units.md)
- [List Payroll Allocation Earnings](actions/list-payroll-allocation-earnings.md)
- [List Payroll Summary Earnings](actions/list-payroll-summary-earnings.md)
