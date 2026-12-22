# Metronome Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Metronome expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-usage-data-with-paginated-groupings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "billableMetricId": "string",
    "windowSize": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Metronome actions that support pagination

- [Get Usage Data With Paginated Groupings](actions/get-usage-data-with-paginated-groupings.md)
- [List Billable Metrics](actions/list-billable-metrics.md)
- [List Customer Balances](actions/list-customer-balances.md)
- [List Customers](actions/list-customers.md)
- [List Invoices](actions/list-invoices.md)
