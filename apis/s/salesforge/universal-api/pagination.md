# Salesforge Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Salesforge expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-sequence-contact-sending-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceID": "wks_989gtkhm1ir6z8hdv3gjn"
  },
  "limit": 25,
  "offset": 0
}'
```

## Salesforge actions that support pagination

- [Get Sequence Contact Sending Data](actions/get-sequence-contact-sending-data.md)
- [List Contacts](actions/list-contacts.md)
- [List Custom Variables](actions/list-custom-variables.md)
- [List Mailboxes](actions/list-mailboxes.md)
- [List Primebox Labels](actions/list-primebox-labels.md)
- [List Products](actions/list-products.md)
- [List Webhooks](actions/list-webhooks.md)
- [List Workspace Sequences](actions/list-workspace-sequences.md)
- [List Workspace Threads](actions/list-workspace-threads.md)
