# AMcards.com Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model AMcards.com expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## AMcards.com actions that support pagination

- [List Campaigns](actions/list-campaigns.md)
- [List Card Template Categories](actions/list-card-template-categories.md)
- [List Cards](actions/list-cards.md)
- [List Contacts](actions/list-contacts.md)
- [List Groups](actions/list-groups.md)
- [List Mailings](actions/list-mailings.md)
- [List Public Templates](actions/list-public-templates.md)
- [List Quicksend Templates](actions/list-quicksend-templates.md)
- [List Templates](actions/list-templates.md)
- [List Users](actions/list-users.md)
