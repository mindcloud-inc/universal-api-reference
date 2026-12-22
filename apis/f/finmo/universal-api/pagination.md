# Finmo Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Finmo expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Finmo actions that support pagination

- [List Customers](actions/list-customers.md)
- [List Payins](actions/list-payins.md)
- [List Payout Beneficiaries](actions/list-payout-beneficiaries.md)
- [List Payout Senders](actions/list-payout-senders.md)
- [List Payouts](actions/list-payouts.md)
- [List Refunds](actions/list-refunds.md)
- [List Virtual Accounts](actions/list-virtual-accounts.md)
- [List Wallets](actions/list-wallets.md)
