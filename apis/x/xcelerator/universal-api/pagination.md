# Xcelerator Universal API Pagination

Paginated list actions accept `limit` and `offset` as query parameters. MindCloud translates them into whatever pagination model Xcelerator expects, so the request shape stays the same even when the native API uses pages or cursors.

| Parameter | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `offset=0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-all-orders?connectionId=$CONNECTION_ID&limit=25&offset=0&fromDate=2026-05-07T12%3A00%3A00.000Z&toDate=2026-05-07T12%3A00%3A00.000Z" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Xcelerator actions that support pagination

- [Get All Orders](actions/get-all-orders.md)
- [Get Completed Orders](actions/get-completed-orders.md)
- [Get Invoices](actions/get-invoices.md)
- [Get Order](actions/get-order.md)
