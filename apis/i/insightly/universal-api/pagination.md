# Insightly Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Insightly expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightly/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Insightly actions that support pagination

- [List Contacts](actions/list-contacts.md)
- [List Leads](actions/list-leads.md)
- [List Opportunities](actions/list-opportunities.md)
- [List Organisations](actions/list-organisations.md)
- [List Projects](actions/list-projects.md)
- [List Tasks](actions/list-tasks.md)
- [Search Contacts](actions/search-contacts.md)
- [Search Leads](actions/search-leads.md)
- [Search Opportunities](actions/search-opportunities.md)
- [Search Organisations](actions/search-organisations.md)
- [Search Projects](actions/search-projects.md)
- [Search Tasks](actions/search-tasks.md)
