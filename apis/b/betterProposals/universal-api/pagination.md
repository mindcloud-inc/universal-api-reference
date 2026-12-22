# Better Proposals Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Better Proposals expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-custom-merge-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Better Proposals actions that support pagination

- [Get Custom Merge Tags](actions/get-custom-merge-tags.md)
- [List Companies](actions/list-companies.md)
- [List Currencies](actions/list-currencies.md)
- [List Document Types](actions/list-document-types.md)
- [List New Proposals](actions/list-new-proposals.md)
- [List Opened Proposals](actions/list-opened-proposals.md)
- [List Proposals](actions/list-proposals.md)
- [List Quotes](actions/list-quotes.md)
- [List Sent Proposals](actions/list-sent-proposals.md)
- [List Signed Proposals](actions/list-signed-proposals.md)
- [List Templates](actions/list-templates.md)
