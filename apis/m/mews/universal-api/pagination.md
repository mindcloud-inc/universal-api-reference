# Mews Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Mews expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-accounting-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Mews actions that support pagination

- [Get All Accounting Categories](actions/get-all-accounting-categories.md)
- [Get All Age Categories](actions/get-all-age-categories.md)
- [Get All Business Segments](actions/get-all-business-segments.md)
- [Get All Cashiers](actions/get-all-cashiers.md)
- [Get All Companies](actions/get-all-companies.md)
- [Get All Counters](actions/get-all-counters.md)
- [Get All Departments](actions/get-all-departments.md)
- [Get All Outlets](actions/get-all-outlets.md)
- [Get All Resource Categories](actions/get-all-resource-categories.md)
- [Get All Resource Features](actions/get-all-resource-features.md)
- [Get All Resources](actions/get-all-resources.md)
- [Get All Services](actions/get-all-services.md)
- [Get All Sources](actions/get-all-sources.md)
- [Get All Tasks](actions/get-all-tasks.md)
