# TikTok Shop Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model TikTok Shop expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-order-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shopCipher": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## TikTok Shop actions that support pagination

- [Get Order List](actions/get-order-list.md)
- [Get Transactions by Statement](actions/get-transactions-by-statement.md)
- [Search Aftersales Requests](actions/search-aftersales-requests.md)
- [Search Cancellations](actions/search-cancellations.md)
- [Search Products](actions/search-products.md)
- [Search Return Merchandise Authorizations](actions/search-return-merchandise-authorizations.md)
- [Search Returns](actions/search-returns.md)
