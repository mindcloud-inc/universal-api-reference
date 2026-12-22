# GitBook Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model GitBook expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-change-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## GitBook actions that support pagination

- [List Change Requests](actions/list-change-requests.md)
- [List Collections](actions/list-collections.md)
- [List Organization Members](actions/list-organization-members.md)
- [List Organizations](actions/list-organizations.md)
- [List Site Spaces](actions/list-site-spaces.md)
- [List Sites](actions/list-sites.md)
- [List Space Files](actions/list-space-files.md)
- [List Spaces](actions/list-spaces.md)
- [Search Site](actions/search-site.md)
