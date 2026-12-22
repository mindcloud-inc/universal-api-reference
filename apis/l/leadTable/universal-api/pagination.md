# LeadTable Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model LeadTable expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/list-campaign-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignID": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## LeadTable actions that support pagination

- [List campaign leads](actions/list-campaign-leads.md)
- [List customer campaigns](actions/list-customer-campaigns.md)
- [List customers](actions/list-customers.md)
- [Search leads by email](actions/search-leads-by-email.md)
