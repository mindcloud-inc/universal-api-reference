# OpenSanctions Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model OpenSanctions expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/list-adjacent-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity_id": "Q7747"
  },
  "limit": 25,
  "offset": 0
}'
```

## OpenSanctions actions that support pagination

- [List Adjacent Entities](actions/list-adjacent-entities.md)
- [List Adjacent Entities By Property](actions/list-adjacent-entities-by-property.md)
- [List Entity Statements](actions/list-entity-statements.md)
- [Search Entities](actions/search-entities.md)
