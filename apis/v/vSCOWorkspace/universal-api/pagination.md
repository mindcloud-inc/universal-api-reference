# VSCO Workspace Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model VSCO Workspace expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vSCOWorkspace/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## VSCO Workspace actions that support pagination

- [List Contacts](actions/list-contacts.md)
- [List Events](actions/list-events.md)
- [List Files](actions/list-files.md)
- [List Galleries](actions/list-galleries.md)
- [List Jobs](actions/list-jobs.md)
- [List Orders](actions/list-orders.md)
- [List Orders for Job](actions/list-orders-for-job.md)
- [List Payments](actions/list-payments.md)
- [List Payments for Job](actions/list-payments-for-job.md)
