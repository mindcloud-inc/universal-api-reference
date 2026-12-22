# Teamgate Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Teamgate expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Teamgate actions that support pagination

- [List Activities](actions/list-activities.md)
- [List Companies](actions/list-companies.md)
- [List Custom Fields](actions/list-custom-fields.md)
- [List Deals](actions/list-deals.md)
- [List Lead Activities](actions/list-lead-activities.md)
- [List Lead Statuses](actions/list-lead-statuses.md)
- [List Leads](actions/list-leads.md)
- [List People](actions/list-people.md)
- [List Person Deals](actions/list-person-deals.md)
- [List Pipelines](actions/list-pipelines.md)
- [List Sources](actions/list-sources.md)
- [List Users](actions/list-users.md)
- [Search Companies](actions/search-companies.md)
- [Search Deals](actions/search-deals.md)
- [Search Leads](actions/search-leads.md)
- [Search People](actions/search-people.md)
