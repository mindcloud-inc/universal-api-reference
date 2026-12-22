# Webflow Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Webflow expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-component-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string",
    "componentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Webflow actions that support pagination

- [Get Component Content](actions/get-component-content.md)
- [Get Component Properties](actions/get-component-properties.md)
- [Get Page Content](actions/get-page-content.md)
- [List Components](actions/list-components.md)
- [List Items](actions/list-items.md)
- [List Pages](actions/list-pages.md)
