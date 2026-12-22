# Checkout Page Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Checkout Page expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Checkout Page actions that support pagination

- [List Bookings](actions/list-bookings.md)
- [List Checkout Pages](actions/list-checkout-pages.md)
- [List Coupons](actions/list-coupons.md)
- [List Customers](actions/list-customers.md)
- [List Events](actions/list-events.md)
- [List Forms](actions/list-forms.md)
- [List Payments](actions/list-payments.md)
- [List Subscriptions](actions/list-subscriptions.md)
