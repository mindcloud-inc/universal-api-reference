# WorkflowMax Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model WorkflowMax expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workflowMax/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## WorkflowMax actions that support pagination

- [List Clients](actions/list-clients.md)
- [List Invoices](actions/list-invoices.md)
- [List Job Costs](actions/list-job-costs.md)
- [List Job Tasks](actions/list-job-tasks.md)
- [List Jobs](actions/list-jobs.md)
- [List Payments](actions/list-payments.md)
- [List Purchase Order Bills](actions/list-purchase-order-bills.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Quotes](actions/list-quotes.md)
- [List Suppliers](actions/list-suppliers.md)
- [List Tasks](actions/list-tasks.md)
- [List Timesheets](actions/list-timesheets.md)
