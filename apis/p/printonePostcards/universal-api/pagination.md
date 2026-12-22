# Print.one Postcards Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Print.one Postcards expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/list-batch-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Print.one Postcards actions that support pagination

- [List Batch Orders](actions/list-batch-orders.md)
- [List Batches](actions/list-batches.md)
- [List Custom Files](actions/list-custom-files.md)
- [List Orders](actions/list-orders.md)
- [List Templates](actions/list-templates.md)
