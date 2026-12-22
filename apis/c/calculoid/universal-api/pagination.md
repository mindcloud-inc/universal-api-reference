# Calculoid Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Calculoid expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/list-calculator-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calculatorId": "109359"
  },
  "limit": 25,
  "offset": 0
}'
```

## Calculoid actions that support pagination

- [List Calculator Results](actions/list-calculator-results.md)
- [List Calculator Templates](actions/list-calculator-templates.md)
- [List Calculators](actions/list-calculators.md)
- [List Submissions](actions/list-submissions.md)
