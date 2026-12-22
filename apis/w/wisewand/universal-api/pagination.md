# Wisewand Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Wisewand expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-all-authors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Wisewand actions that support pagination

- [Get all authors](actions/get-all-authors.md)
- [Get all categories](actions/get-all-categories.md)
- [List articles](actions/list-articles.md)
- [List categorypages](actions/list-categorypages.md)
- [List connections](actions/list-connections.md)
- [List discoverarticles](actions/list-discoverarticles.md)
- [List feeds](actions/list-feeds.md)
- [List personas](actions/list-personas.md)
- [List productpages](actions/list-productpages.md)
- [List projects](actions/list-projects.md)
- [List transactions](actions/list-transactions.md)
- [List updateposts](actions/list-updateposts.md)
