# <img src="https://images.mindcloud.co/apps/icons/cohere-icon_1775483772218.png" alt="Cohere logo" width="28" height="28"> Cohere: Universal API

Access Cohere's chat, embeddings, reranking, tokenization, dataset, connector, fine-tuning, and batch APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cohere/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cohere.com/
- **Vendor API docs:** https://docs.cohere.com/reference/about

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cohere/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Dataset](actions/delete-dataset.md) | delete | Deletes a dataset from Cohere. |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from Cohere. |
| [Get Dataset Usage](actions/get-dataset-usage.md) | read | Retrieves dataset usage details from Cohere. |
| [List Datasets](actions/list-datasets.md) | read | Lists available training datasets in Cohere. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Detokenize](actions/detokenize.md) | read | Converts Cohere token IDs back into text. |
| [Embed](actions/embed.md) | read | Generates embeddings for text or images in Cohere. |
| [Rerank](actions/rerank.md) | read | Reranks documents in Cohere for a search query. |
| [Tokenize](actions/tokenize.md) | read | Tokenizes text into Cohere token IDs. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Embed Job](actions/cancel-embed-job.md) | update | Cancels an embed job in Cohere. |
| [Create Embed Job](actions/create-embed-job.md) | create | Creates a new embed job in Cohere. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a batch from Cohere. |
| [Get Embed Job](actions/get-embed-job.md) | read | Retrieves an embed job from Cohere. |
| [List Batches](actions/list-batches.md) | read | Lists batch jobs in Cohere. |
| [List Embed Jobs](actions/list-embed-jobs.md) | read | Lists embed jobs in Cohere. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Chat](actions/chat.md) | read | Generates a chat response in Cohere. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Lists available AI models in Cohere. |

