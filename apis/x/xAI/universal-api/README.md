# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-x-ai-48x48_1778074376704.png" alt="xAI logo" width="28" height="28"> xAI: Universal API

Use xAI Grok models and related inference APIs for responses, chat completions, model discovery, image generation, video generation, batches, files, and voice utilities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xAI/latest
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://x.ai
- **Vendor API docs:** https://docs.x.ai/developers/rest-api-reference/inference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xAI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text To Speech](actions/create-text-to-speech.md) | create | Creates text-to-speech audio in the xAI API. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update | Cancels a batch in the xAI API. |
| [Create Batch](actions/create-batch.md) | create | Creates a batch in the xAI API. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a batch from the xAI API. |
| [List Batches](actions/list-batches.md) | read | Retrieves batches from the xAI API. |

### Batch Request

| Action | Operation | Description |
| --- | --- | --- |
| [Add Batch Requests](actions/add-batch-requests.md) | create | Adds batch requests in the xAI API. |
| [List Batch Requests](actions/list-batch-requests.md) | read | Retrieves batch requests from the xAI API. |

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Batch Results](actions/list-batch-results.md) | read | Retrieves batch results from the xAI API. |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in the xAI API. |
| [Get Deferred Chat Completion](actions/get-deferred-chat-completion.md) | read | Retrieves deferred chat completions from the xAI API. |

### Document Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Documents](actions/search-documents.md) | read | Finds documents in the xAI API. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from the xAI API. |
| [List Files](actions/list-files.md) | read | Retrieves files from the xAI API. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from the xAI API. |

### File Content

| Action | Operation | Description |
| --- | --- | --- |
| [Download File Content](actions/download-file-content.md) | read | Downloads file content from the xAI API. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Image](actions/edit-image.md) | update | Edits an image in the xAI API. |
| [Generate Image](actions/generate-image.md) | create | Creates an image in the xAI API. |

### Image Generation Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image Generation Model](actions/get-image-generation-model.md) | read | Retrieves an image generation model from the xAI API. |
| [List Image Generation Models](actions/list-image-generation-models.md) | read | Retrieves image generation models from the xAI API. |

### Language Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Language Model](actions/get-language-model.md) | read | Retrieves a language model from the xAI API. |
| [List Language Models](actions/list-language-models.md) | read | Retrieves language models from the xAI API. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Anthropic Message](actions/create-anthropic-message.md) | create | Creates an Anthropic-style message in the xAI API. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read | Retrieves a model from the xAI API. |
| [List Models](actions/list-models.md) | read | Retrieves models from the xAI API. |

### Realtime Client Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Create Realtime Client Secret](actions/create-realtime-client-secret.md) | create | Creates a realtime client secret in the xAI API. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates a response in the xAI API. |
| [Delete Response](actions/delete-response.md) | delete | Deletes a response from the xAI API. |
| [Retrieve Response](actions/retrieve-response.md) | read | Retrieves a response from the xAI API. |

### Text Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Legacy Text Completion](actions/create-legacy-text-completion.md) | create | Creates a legacy text completion in the xAI API. |

### Tts Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Get TTS Voice](actions/get-tts-voice.md) | read | Retrieves a text-to-speech voice from the xAI API. |
| [List TTS Voices](actions/list-tts-voices.md) | read | Retrieves text-to-speech voices from the xAI API. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Video](actions/edit-video.md) | update | Edits a video in the xAI API. |
| [Extend Video](actions/extend-video.md) | update | Extends a video in the xAI API. |
| [Generate Video](actions/generate-video.md) | create | Creates a video in the xAI API. |
| [Get Video Result](actions/get-video-result.md) | read | Retrieves a video result from the xAI API. |

### Video Generation Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Generation Model](actions/get-video-generation-model.md) | read | Retrieves a video generation model from the xAI API. |
| [List Video Generation Models](actions/list-video-generation-models.md) | read | Retrieves video generation models from the xAI API. |

