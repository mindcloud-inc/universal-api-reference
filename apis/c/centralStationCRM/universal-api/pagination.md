# CentralStationCRM Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model CentralStationCRM expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## CentralStationCRM actions that support pagination

- [List Companies](actions/list-companies.md)
- [List Deals](actions/list-deals.md)
- [List People](actions/list-people.md)
- [List Projects](actions/list-projects.md)
- [List Protocols](actions/list-protocols.md)
- [List Tasks](actions/list-tasks.md)
- [List Users](actions/list-users.md)
- [Search Companies](actions/search-companies.md)
- [Search Deals](actions/search-deals.md)
- [Search People](actions/search-people.md)
- [Search Users](actions/search-users.md)
