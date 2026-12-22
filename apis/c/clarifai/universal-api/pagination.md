# Clarifai Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Clarifai expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Clarifai actions that support pagination

- [List Apps](actions/list-apps.md)
- [List Concepts](actions/list-concepts.md)
- [List Dataset Versions](actions/list-dataset-versions.md)
- [List Datasets](actions/list-datasets.md)
- [List Inputs](actions/list-inputs.md)
- [List Model Concepts](actions/list-model-concepts.md)
- [List Model Versions](actions/list-model-versions.md)
- [List Models](actions/list-models.md)
- [List Public Models](actions/list-public-models.md)
- [List Workflows](actions/list-workflows.md)
