# Recreation.gov Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Recreation.gov expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-facility-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Recreation.gov actions that support pagination

- [List Facility Activities](actions/list-facility-activities.md)
- [List Facility Addresses](actions/list-facility-addresses.md)
- [List Public Activities](actions/list-public-activities.md)
- [List Public Assets](actions/list-public-assets.md)
- [List Rec Area Activities](actions/list-rec-area-activities.md)
- [List Rec Area Addresses](actions/list-rec-area-addresses.md)
- [List Rec Area Events](actions/list-rec-area-events.md)
