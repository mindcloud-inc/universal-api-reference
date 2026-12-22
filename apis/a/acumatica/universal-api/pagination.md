# Acumatica Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Acumatica expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-purchase-orders-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Acumatica actions that support pagination

- [List Purchase Orders](actions/get-purchase-orders-list.md)
- [List Bills](actions/list-bills.md)
- [List Cases](actions/list-cases.md)
- [List Contacts](actions/list-contacts.md)
- [List Customers](actions/list-customers.md)
- [List Employees](actions/list-employees.md)
- [List Invoices](actions/list-invoices.md)
- [List Leads](actions/list-leads.md)
- [List Opportunities](actions/list-opportunities.md)
- [List Payments](actions/list-payments.md)
- [List Project Budgets](actions/list-project-budgets.md)
- [List Project Tasks](actions/list-project-tasks.md)
- [List Projects](actions/list-projects.md)
- [List Purchase Receipts](actions/list-purchase-receipts.md)
- [List Sales Orders](actions/list-sales-orders.md)
- [List Shipments](actions/list-shipments.md)
- [List Vendors](actions/list-vendors.md)
- [List Stock Items](actions/retrieve-stock-item.md)
- [Search By Entity](actions/search-by-entity.md)
- [Search By Generic Inquiry](actions/search-by-generic-inquiry.md)
