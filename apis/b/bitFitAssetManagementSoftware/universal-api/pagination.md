# bitFit Asset Management Software Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model bitFit Asset Management Software expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitFitAssetManagementSoftware/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## bitFit Asset Management Software actions that support pagination

- [List Assets](actions/list-assets.md)
- [List Attachments](actions/list-attachments.md)
- [List Companies](actions/list-companies.md)
- [List Configs](actions/list-configs.md)
- [List Consumables](actions/list-consumables.md)
- [List Groups](actions/list-groups.md)
- [List Inventory Rules](actions/list-inventory-rules.md)
- [List Lists](actions/list-lists.md)
- [List Locations](actions/list-locations.md)
- [List Pages](actions/list-pages.md)
- [List Requests](actions/list-requests.md)
- [List Roles](actions/list-roles.md)
- [List Users](actions/list-users.md)
- [List Widget Configs](actions/list-widget-configs.md)
- [List Widgets](actions/list-widgets.md)
