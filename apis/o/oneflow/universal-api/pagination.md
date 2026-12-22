# Oneflow Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Oneflow expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Oneflow actions that support pagination

- [List Contacts](actions/list-contacts.md)
- [List Contract Data Fields](actions/list-contract-data-fields.md)
- [List Contract Files](actions/list-contract-files.md)
- [List Contracts](actions/list-contracts.md)
- [List Parties](actions/list-parties.md)
- [List Template Types](actions/list-template-types.md)
- [List Templates](actions/list-templates.md)
- [List Users](actions/list-users.md)
- [List Workspaces](actions/list-workspaces.md)
