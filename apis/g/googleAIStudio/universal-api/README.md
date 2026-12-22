# <img src="https://images.mindcloud.co/apps/icons/google-aistudio_1774363352859.png" alt="Google AI Studio logo" width="28" height="28"> Google AI Studio: Universal API

Generate multimodal content, embeddings, files, and batch jobs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleAIStudio/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://aistudio.google.com/
- **Vendor API docs:** https://ai.google.dev/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAIStudio/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (18)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update | Cancels a batch operation in Google AI Studio. |
| [Delete Batch](actions/delete-batch.md) | delete | Deletes a batch operation from Google AI Studio. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a batch operation from Google AI Studio. |
| [List Batches](actions/list-batches.md) | read | Retrieves batch operations from Google AI Studio. |

### Cached Content

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cached Content](actions/create-cached-content.md) | create | Creates a cached content entry in Google AI Studio. |
| [Delete Cached Content](actions/delete-cached-content.md) | delete | Deletes a cached content entry from Google AI Studio. |
| [Get Cached Content](actions/get-cached-content.md) | read | Retrieves a cached content entry from Google AI Studio. |
| [List Cached Contents](actions/list-cached-contents.md) | read | Retrieves cached content entries from Google AI Studio. |
| [Update Cached Content](actions/update-cached-content.md) | update | Updates cached content expiration in Google AI Studio. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Google AI Studio. |
| [Get File](actions/get-file.md) | read | Retrieves file metadata from Google AI Studio. |
| [List Files](actions/list-files.md) | read | Retrieves file metadata for your Google AI Studio project. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Count Tokens](actions/count-tokens.md) | read | Counts prompt tokens for a Gemini model in Google AI Studio. |
| [Embed Content](actions/embed-content.md) | create | Generates text embeddings with a Gemini model in Google AI Studio. |
| [Generate Content](actions/generate-content.md) | create | Generates content with a Gemini model in Google AI Studio. |
| [Get Model](actions/get-model.md) | read | Retrieves a Gemini model from Google AI Studio. |
| [List Models](actions/list-models.md) | read | Retrieves available Gemini models from Google AI Studio. |
| [Stream Generate Content](actions/stream-generate-content.md) | create | Generates streamed content with a Gemini model in Google AI Studio. |

