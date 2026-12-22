# Google Cloud Document AI Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Google Cloud Document AI expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudDocumentAI/actions/list-location-operations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Google Cloud Document AI actions that support pagination

- [List Location Operations](actions/list-location-operations.md)
- [List Locations](actions/list-locations.md)
- [List Processor Types](actions/list-processor-types.md)
- [List Processor Version Evaluations](actions/list-processor-version-evaluations.md)
- [List Processor Versions](actions/list-processor-versions.md)
- [List Processors](actions/list-processors.md)
- [List Schema Versions](actions/list-schema-versions.md)
- [List Schemas](actions/list-schemas.md)
