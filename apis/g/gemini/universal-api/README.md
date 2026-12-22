# <img src="https://images.mindcloud.co/apps/icons/gemini_1772650690852.png" alt="Gemini logo" width="28" height="28"> Gemini: Universal API

Generate text, images, audio, video, and agent workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gemini/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ai.google.dev/
- **Vendor API docs:** https://ai.google.dev/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gemini/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (28)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update | Cancels a batch operation in Gemini. |
| [Delete Batch](actions/delete-batch.md) | delete | Deletes a batch operation from Gemini. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a batch operation from Gemini. |
| [List Batches](actions/list-batches.md) | read | Retrieves a list of batches from Gemini. |
| [Update Embed Content Batch](actions/update-embed-content-batch.md) | update | Updates an embed content batch in Gemini. |
| [Update Generate Content Batch](actions/update-generate-content-batch.md) | update | Updates a generate content batch in Gemini. |

### Cached Content

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cached Content](actions/create-cached-content.md) | create | Creates a cached content resource in Gemini. |
| [Delete Cached Content](actions/delete-cached-content.md) | delete | Deletes a cached content resource from Gemini. |
| [Get Cached Content](actions/get-cached-content.md) | read | Retrieves a cached content resource from Gemini. |
| [List Cached Contents](actions/list-cached-contents.md) | read | Retrieves a list of cached content resources from Gemini. |
| [Update Cached Content](actions/update-cached-content.md) | update | Updates a cached content resource in Gemini. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Gemini. |
| [Get File](actions/get-file.md) | read | Retrieves the metadata for a file from Gemini. |
| [List Files](actions/list-files.md) | read | Retrieves a list of files from Gemini. |
| [Register File](actions/register-file.md) | create | Registers a Cloud Storage file with Gemini. |
| [Upload File Media](actions/upload-file-media.md) | create | Uploads a file to Gemini. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Async Batch Embed Content](actions/async-batch-embed-content.md) | create | Enqueues a batch embed content job in Gemini. |
| [Batch Embed Contents](actions/batch-embed-contents.md) | create | Generates multiple content embeddings with Gemini. |
| [Batch Generate Content](actions/batch-generate-content.md) | create | Enqueues a batch generate content job in Gemini. |
| [Count Tokens](actions/count-tokens.md) | read | Counts tokens for content in Gemini. |
| [Embed Content](actions/embed-content.md) | create | Generates content embeddings with Gemini. |
| [Generate Content](actions/generate-content.md) | create | Generates content with a Gemini model. |
| [Get Model](actions/get-model.md) | read | Retrieves metadata for a model from Gemini. |
| [List Models](actions/list-models.md) | read | Retrieves a list of models from Gemini. |
| [Predict Long Running](actions/predict-long-running.md) | create | Starts a long-running prediction in Gemini. |
| [Stream Generate Content](actions/stream-generate-content.md) | create | Generates streamed content with a Gemini model. |

### Tuned Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Tuned Models](actions/list-tuned-models.md) | read | Retrieves created tuned models from Gemini. |

### Tuned Model Response

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Content (Tuned Model)](actions/generate-content-tuned-model.md) | create | Generates content with a tuned model in Gemini. |

