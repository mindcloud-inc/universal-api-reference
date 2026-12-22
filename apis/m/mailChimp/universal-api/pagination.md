# Mailchimp Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Mailchimp expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/list-audience-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Mailchimp actions that support pagination

- [List Audience Members](actions/list-audience-members.md)
- [List Audience Segments](actions/list-audience-segments.md)
- [List Audiences](actions/list-audiences.md)
- [List Campaigns](actions/list-campaigns.md)
- [List Customers](actions/list-customers.md)
- [List E-commerce Stores](actions/list-e-commerce-stores.md)
- [List Member Tags](actions/list-member-tags.md)
- [List Merge Fields](actions/list-merge-fields.md)
- [List Reports](actions/list-reports.md)
- [List Templates](actions/list-templates.md)
