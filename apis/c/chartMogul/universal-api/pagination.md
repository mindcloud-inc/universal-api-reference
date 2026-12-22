# ChartMogul Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ChartMogul expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## ChartMogul actions that support pagination

- [List Activities](actions/list-activities.md)
- [List Contacts](actions/list-contacts.md)
- [List Customers](actions/list-customers.md)
- [List Invoices](actions/list-invoices.md)
- [List Notes and Call Logs](actions/list-notes-and-call-logs.md)
- [List Opportunities](actions/list-opportunities.md)
- [List Plan Groups](actions/list-plan-groups.md)
- [List Plans](actions/list-plans.md)
- [List Plans in a Plan Group](actions/list-plans-in-a-plan-group.md)
- [List Subscription Events](actions/list-subscription-events.md)
- [List Tasks](actions/list-tasks.md)
