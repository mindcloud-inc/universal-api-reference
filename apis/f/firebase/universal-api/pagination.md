# Firebase Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Firebase expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebase/actions/list-android-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Firebase actions that support pagination

- [List Android Apps](actions/list-android-apps.md)
- [List Available Projects](actions/list-available-projects.md)
- [List Firebase Projects](actions/list-firebase-projects.md)
- [List iOS Apps](actions/list-ios-apps.md)
- [List Web Apps](actions/list-web-apps.md)
- [Search Project Apps](actions/search-project-apps.md)
