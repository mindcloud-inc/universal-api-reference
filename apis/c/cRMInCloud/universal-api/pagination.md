# CRM in Cloud Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model CRM in Cloud expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/search-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## CRM in Cloud actions that support pagination

- [Search activities](actions/search-activities.md)
- [Search appointments](actions/search-appointments.md)
- [Search companies](actions/search-companies.md)
- [Search contacts](actions/search-contacts.md)
- [Search leads](actions/search-leads.md)
- [Search lists](actions/search-lists.md)
- [Search opportunities](actions/search-opportunities.md)
- [Search storage items](actions/search-storage-items.md)
