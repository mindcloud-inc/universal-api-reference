# <img src="https://images.mindcloud.co/apps/icons/groq_1773777967868.png" alt="Groq logo" width="28" height="28"> Groq: Universal API

Groq provides high-speed AI inference APIs for chat completions, responses, embeddings, reranking, audio, files, batches, and fine-tuning workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/groq/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://groq.com
- **Vendor API docs:** https://console.groq.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/groq/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update | Cancels a batch in Groq. |
| [Create Batch](actions/create-batch.md) | create | Creates a batch in Groq. |
| [List Batches](actions/list-batches.md) | read | Retrieves batches from Groq. |
| [Retrieve Batch](actions/retrieve-batch.md) | read | Retrieves a batch from Groq. |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in Groq. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embedding](actions/create-embedding.md) | create | Creates an embedding in Groq. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Groq. |
| [Download File](actions/download-file.md) | read | Downloads a file from Groq. |
| [List Files](actions/list-files.md) | read | Retrieves files from Groq. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from Groq. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Groq. |

### Fine Tuning

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fine Tuning](actions/create-fine-tuning.md) | create | Creates a fine-tuning job in Groq. |
| [Delete Fine Tuning](actions/delete-fine-tuning.md) | delete | Deletes a fine-tuning job from Groq. |
| [Get Fine Tuning](actions/get-fine-tuning.md) | read | Retrieves a fine-tuning job from Groq. |
| [List Fine Tunings](actions/list-fine-tunings.md) | read | Retrieves fine-tuning jobs from Groq. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Model](actions/delete-model.md) | delete | Deletes a model from Groq. |
| [List Models](actions/list-models.md) | read | Retrieves models from Groq. |
| [Retrieve Model](actions/retrieve-model.md) | read | Retrieves a model from Groq. |

### Reranking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reranking](actions/create-reranking.md) | create | Creates a reranking result in Groq. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates a response in Groq. |

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speech](actions/create-speech.md) | create | Creates speech from text in Groq. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | create | Creates a transcription from audio in Groq. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Translation](actions/create-translation.md) | create | Creates an audio translation in Groq. |

