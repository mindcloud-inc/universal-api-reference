# Alliance HCM Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Alliance HCM expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allianceHCM/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Alliance HCM actions that support pagination

- [List Companies](actions/list-companies.md)
- [List Employee Changes](actions/list-employee-changes.md)
- [List Employee Employment Type Changes](actions/list-employee-employment-type-changes.md)
- [List Employee Job Changes](actions/list-employee-job-changes.md)
- [List Employee Pay History](actions/list-employee-pay-history.md)
- [List Employee Pay Rate Changes](actions/list-employee-pay-rate-changes.md)
- [List Employee Pay Rates](actions/list-employee-pay-rates.md)
- [List Employee Paycheck Line Items](actions/list-employee-paycheck-line-items.md)
- [List Employee Status Changes](actions/list-employee-status-changes.md)
- [List Employees](actions/list-employees.md)
