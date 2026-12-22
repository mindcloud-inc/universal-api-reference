# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-sea-lion-ai-48x48_1776344521073.png" alt="SEA-LION AI Playground logo" width="28" height="28"> SEA-LION AI Playground: Universal API

Generate, rank, and analyze content with SEA-LION models

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sEALIONAIPlaygroundAPI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sea-lion.ai
- **Vendor API docs:** https://docs.sea-lion.ai/guides/inferencing/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEALIONAIPlaygroundAPI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create |  |
| [Create Embedding](actions/create-embedding.md) | create |  |
| [Create Response](actions/create-response.md) | create |  |
| [Create Text Completion](actions/create-text-completion.md) | create |  |
| [Rerank Documents](actions/rerank-documents.md) | read |  |

