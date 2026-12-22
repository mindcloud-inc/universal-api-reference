# Zoho CRM Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoho CRM expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-notes-for-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Leads",
    "recordId": "7323083000000731821",
    "fields": "Owner,Parent_Id,Note_Title,Note_Content,Created_Time"
  },
  "limit": 25,
  "offset": 0
}'
```

## Zoho CRM actions that support pagination

- [Get Notes for Record](actions/get-notes-for-record.md)
- [Get Related Records](actions/get-related-records.md)
- [Get Users](actions/get-users.md)
- [List Contacts](actions/list-contacts.md)
- [List Deals](actions/list-deals.md)
- [List Leads](actions/list-leads.md)
- [Search Accounts](actions/search-accounts.md)
- [Search Contacts](actions/search-contacts.md)
- [Search Deals](actions/search-deals.md)
- [Search Leads](actions/search-leads.md)
- [Search Opportunity Groups](actions/search-opportunity-groups.md)
