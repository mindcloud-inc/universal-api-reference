# <img src="https://images.mindcloud.co/apps/icons/tinqai_1775253930515.png" alt="Tinq.ai logo" width="28" height="28"> Tinq.ai: Universal API

Connect knowledge sources and power context-aware AI assistants

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tinqai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tinq.ai/
- **Vendor API docs:** https://docs.tinq.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspace](actions/get-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tinqai/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read |  |

### Datasource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Datasource](actions/get-datasource.md) | read |  |
| [List Datasources](actions/list-datasources.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Documents](actions/delete-documents.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Datasource Documents](actions/list-datasource-documents.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Sync Datasource Documents](actions/sync-datasource-documents.md) | update |  |

### Enhanced Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Enhance Prompt](actions/enhance-prompt.md) | create |  |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read |  |

### Rewrite Result

| Action | Operation | Description |
| --- | --- | --- |
| [Rewrite Text](actions/rewrite-text.md) | create |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Workspace](actions/search-workspace.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Status](actions/get-task-status.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read |  |

