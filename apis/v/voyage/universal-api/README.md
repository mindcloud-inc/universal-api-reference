# <img src="https://images.mindcloud.co/apps/icons/voyage-ai_1776804371129.png" alt="Voyage logo" width="28" height="28"> Voyage: Universal API

Generate embeddings, rerank results, and manage Voyage batch jobs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voyage/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.voyageai.com/
- **Vendor API docs:** https://docs.voyageai.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voyage/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update | Cancels an in-progress batch in Voyage. |
| [Create Batch](actions/create-batch.md) | create | Creates and executes a batch in Voyage. |
| [List Batches](actions/list-batches.md) | read | Retrieves batches for your Voyage organization. |
| [Retrieve Batch](actions/retrieve-batch.md) | read | Retrieves a batch from Voyage. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Contextualized Embeddings](actions/generate-contextualized-embeddings.md) | create | Generates contextualized chunk embeddings in Voyage. |
| [Generate Multimodal Embeddings](actions/generate-multimodal-embeddings.md) | create | Generates multimodal embeddings in Voyage. |
| [Generate Text Embeddings](actions/generate-text-embeddings.md) | create | Generates text vector embeddings in Voyage. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves files from Voyage. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from Voyage. |
| [Retrieve File Content](actions/retrieve-file-content.md) | read | Retrieves the contents of a file from Voyage. |
| [Upload File](actions/upload-file.md) | create | Uploads a file for Voyage batch processing. |

### Rerank Result

| Action | Operation | Description |
| --- | --- | --- |
| [Rerank Documents](actions/rerank-documents.md) | create | Reranks documents in Voyage for a query. |

