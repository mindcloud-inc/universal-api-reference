# HubSpot Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model HubSpot expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-associations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromObject": "string",
    "objectId": "string",
    "toObjectType": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## HubSpot actions that support pagination

- [List Associations](actions/list-associations.md)
- [List Companies](actions/list-companies.md)
- [List Contacts](actions/list-contacts.md)
- [List Custom Object Records](actions/list-custom-object-records.md)
- [List Deals](actions/list-deals.md)
- [List Emails](actions/list-emails.md)
- [List Owners](actions/list-owners.md)
- [List Projects](actions/list-projects.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Tasks](actions/list-tasks.md)
- [List Tickets](actions/list-tickets.md)
- [List Users](actions/list-users.md)
- [Search Companies](actions/search-companies.md)
- [Search Contacts](actions/search-contacts.md)
- [Search Deals](actions/search-deals.md)
- [Search Engagements](actions/search-engagements.md)
- [Search Subscriptions](actions/search-subscriptions.md)
- [Search Tickets](actions/search-tickets.md)
