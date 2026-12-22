# Sponsy Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Sponsy expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-publication-placements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Sponsy actions that support pagination

- [List Publication Placements](actions/list-publication-placements.md)
- [List Publication Slots](actions/list-publication-slots.md)
- [List Publication Statuses](actions/list-publication-statuses.md)
- [List Publications](actions/list-publications.md)
