# Resco Cloud Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Resco Cloud expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/list-o-data-entity-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Resco Cloud actions that support pagination

- [List OData Entity Records](actions/list-o-data-entity-records.md)
- [List Questionnaire Results](actions/list-questionnaire-results.md)
- [Select Records](actions/select-records.md)
