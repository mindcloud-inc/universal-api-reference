# Amazon Seller Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Amazon Seller expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shipmentId": "string",
    "pageType": "string",
    "labelType": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Amazon Seller actions that support pagination

- [Get Labels](actions/get-labels.md)
- [Get Marketplace Participations](actions/get-marketplace-participations.md)
- [Get Order Metrics](actions/get-order-metrics.md)
- [List Financial Events by Order ID](actions/list-financial-events-by-order-id.md)
- [List Inbound Plans](actions/list-inbound-plans.md)
- [List Settlement Report List](actions/list-settlement-report-list.md)
- [Search Listings Items](actions/search-listings-items.md)
- [Search Orders](actions/search-orders-v2026.md)
