# PromptLayer Run Agent Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model PromptLayer Run Agent expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-dataset-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "32101"
  },
  "limit": 25,
  "offset": 0
}'
```

## PromptLayer Run Agent actions that support pagination

- [Get Dataset Rows](actions/get-dataset-rows.md)
- [Get Evaluation Rows](actions/get-evaluation-rows.md)
- [List Agents](actions/list-agents.md)
- [List Datasets](actions/list-datasets.md)
- [List Evaluations](actions/list-evaluations.md)
- [List Prompt Templates](actions/list-prompt-templates.md)
