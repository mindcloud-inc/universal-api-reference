# e-Boekhouden.nl Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model e-Boekhouden.nl expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e-boekhouden-nl/actions/list-administrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## e-Boekhouden.nl actions that support pagination

- [List Administrations](actions/list-administrations.md)
- [List Cost Centers](actions/list-cost-centers.md)
- [List Email Templates](actions/list-email-templates.md)
- [List Invoice Templates](actions/list-invoice-templates.md)
- [List Invoices](actions/list-invoices.md)
- [List Ledgers](actions/list-ledgers.md)
- [List Linked Administrations](actions/list-linked-administrations.md)
- [List Members](actions/list-members.md)
- [List Mutations](actions/list-mutations.md)
- [List Outstanding Invoices](actions/list-outstanding-invoices.md)
- [List Products](actions/list-products.md)
- [List Relations](actions/list-relations.md)
- [List Units](actions/list-units.md)
