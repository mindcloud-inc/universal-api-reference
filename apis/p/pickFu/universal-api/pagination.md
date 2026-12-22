# PickFu Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model PickFu expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## PickFu actions that support pagination

- [Get Survey Responses](actions/get-survey-responses.md)
- [List Playbooks](actions/list-playbooks.md)
- [List Projects](actions/list-projects.md)
- [List Surveys](actions/list-surveys.md)
- [List Tags](actions/list-tags.md)
