# Google Dialogflow Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Google Dialogflow expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parent": "projects/my-project/locations/global"
  },
  "limit": 25,
  "offset": 0
}'
```

## Google Dialogflow actions that support pagination

- [List Agents](actions/list-agents.md)
- [List Entity Types](actions/list-entity-types.md)
- [List Flows](actions/list-flows.md)
- [List Intents](actions/list-intents.md)
- [List Locations](actions/list-locations.md)
- [List Pages](actions/list-pages.md)
- [List Webhooks](actions/list-webhooks.md)
