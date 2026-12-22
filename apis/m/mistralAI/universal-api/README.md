# <img src="https://images.mindcloud.co/apps/icons/mistral-ai_1773918760750.png" alt="Mistral AI logo" width="28" height="28"> Mistral AI: Universal API

Generate, classify, transcribe, and extract content with Mistral AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mistralAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mistral.ai
- **Vendor API docs:** https://docs.mistral.ai/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Agent Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Agents Completion](actions/agents-completion.md) | create | Creates an agent completion in Mistral AI. |

### Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch Job](actions/cancel-batch-job.md) | update | Cancels an existing batch job in Mistral AI. |
| [Create Batch Job](actions/create-batch-job.md) | create | Creates a new batch job in Mistral AI. |
| [Get Batch Job](actions/get-batch-job.md) | read | Retrieves batch job details from Mistral AI. |
| [List Batch Jobs](actions/list-batch-jobs.md) | read | Retrieves batch jobs from Mistral AI. |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Chat Completion](actions/chat-completion.md) | create | Creates a chat completion in Mistral AI. |

### Chat Moderation

| Action | Operation | Description |
| --- | --- | --- |
| [Chat Moderations](actions/chat-moderations.md) | create | Creates chat moderation results in Mistral AI. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Embeddings](actions/embeddings.md) | create | Creates text embeddings in Mistral AI. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Mistral AI. |
| [Download File](actions/download-file.md) | read | Retrieves file content from Mistral AI. |
| [Get Signed URL](actions/get-signed-url.md) | read | Retrieves a signed file URL from Mistral AI. |
| [List Files](actions/list-files.md) | read | Retrieves available files from Mistral AI. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves file details from Mistral AI. |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Mistral AI. |

### Fim Completion

| Action | Operation | Description |
| --- | --- | --- |
| [FIM Completion](actions/fim-completion.md) | create | Creates a fill-in-the-middle completion in Mistral AI. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Fine Tuned Model](actions/delete-fine-tuned-model.md) | delete | Deletes an existing fine-tuned model from Mistral AI. |
| [List Models](actions/list-models.md) | read | Retrieves available models from Mistral AI. |
| [Retrieve Model](actions/retrieve-model.md) | read | Retrieves model details from Mistral AI. |
| [Update Fine Tuned Model](actions/update-fine-tuned-model.md) | update | Updates an existing fine-tuned model in Mistral AI. |

### Moderation

| Action | Operation | Description |
| --- | --- | --- |
| [Moderations](actions/moderations.md) | create | Creates text moderation results in Mistral AI. |

### Ocr Result

| Action | Operation | Description |
| --- | --- | --- |
| [OCR](actions/ocr.md) | create | Creates OCR results for a document in Mistral AI. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | create | Creates an audio transcription in Mistral AI. |

