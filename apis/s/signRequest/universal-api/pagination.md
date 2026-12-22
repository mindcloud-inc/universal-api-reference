# SignRequest Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model SignRequest expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/list-document-attachments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## SignRequest actions that support pagination

- [List Document Attachments](actions/list-document-attachments.md)
- [List Documents](actions/list-documents.md)
- [List Events](actions/list-events.md)
- [List SignRequests](actions/list-sign-requests.md)
- [List Templates](actions/list-templates.md)
- [List Webhooks](actions/list-webhooks.md)
- [Search Documents](actions/search-documents.md)
