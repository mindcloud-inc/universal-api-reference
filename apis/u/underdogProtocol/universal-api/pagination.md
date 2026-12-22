# Underdog Protocol Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Underdog Protocol expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/underdogProtocol/actions/get-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionAddress": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Underdog Protocol actions that support pagination

- [Get Collection](actions/get-collection.md)
- [Get Project](actions/get-project.md)
- [List Collections](actions/list-collections.md)
- [List Orgs](actions/list-orgs.md)
- [List Project NFTs](actions/list-project-nfts.md)
- [List Projects](actions/list-projects.md)
- [List Webhooks](actions/list-webhooks.md)
- [Search Project NFTs](actions/search-project-nfts.md)
