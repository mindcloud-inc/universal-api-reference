# <img src="https://images.mindcloud.co/apps/icons/images-2_1773688651760.jpeg" alt="Grok logo" width="28" height="28"> Grok: Universal API

Grok: Generate text, images, audio, video, and search documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grok/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://grok.com
- **Vendor API docs:** https://docs.x.ai/developers/rest-api-reference/inference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Key](actions/get-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/get-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key](actions/get-api-key.md) | read | Retrieves the authenticated API key from Grok. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Processing on Batch](actions/cancel-processing-on-batch.md) | update | Cancels processing on an existing Grok batch. |
| [Create Batch](actions/create-batch.md) | create | Creates a new batch in Grok. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a specific batch from Grok. |
| [List Batches](actions/list-batches.md) | read | Retrieves a list of batches from Grok. |

### Batch Request

| Action | Operation | Description |
| --- | --- | --- |
| [Add Batch Requests to Batch](actions/add-batch-requests-to-batch.md) | create | Creates batch requests in a Grok batch. |
| [List Batch Requests](actions/list-batch-requests.md) | read | Retrieves a list of requests in a Grok batch. |

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Processing Results of Batch](actions/get-processing-results-of-batch.md) | read | Retrieves processing results for a Grok batch. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in Grok. |
| [Get Deferred Chat Completions](actions/get-deferred-chat-completions.md) | read | Retrieves deferred chat completion results from Grok. |

### Client Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Secret](actions/create-client-secret.md) | create | Creates a realtime client secret in Grok. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Search Content in Collection](actions/search-content-in-collection.md) | read | Finds content in a Grok collection by search query. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a specific file from Grok. |
| [Get File Content](actions/get-file-content.md) | read | Retrieves the content of a Grok file. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves metadata for a specific Grok file. |
| [List Files](actions/list-files.md) | read | Retrieves a list of files from Grok. |
| [Update File](actions/update-file.md) | update | Updates a Grok file's metadata or content. |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Grok. |

### File Chunk

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File in Chunks](actions/upload-file-in-chunks.md) | create | Uploads file chunks to an existing Grok upload. |

### File Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Initialize File Upload](actions/initialize-file-upload.md) | create | Creates a chunked file upload session in Grok. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Image](actions/edit-image.md) | update | Updates an image in Grok with prompt-based edits. |
| [Generate Image](actions/generate-image.md) | create | Creates images from prompts in Grok. |

### Image Generation Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image Generation Model](actions/get-image-generation-model.md) | read | Retrieves a specific image generation model from Grok. |
| [List Image Generation Models](actions/list-image-generation-models.md) | read | Retrieves a list of image generation models from Grok. |

### Language Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Language Model](actions/get-language-model.md) | read | Retrieves a specific language model from Grok. |
| [List Language Models](actions/list-language-models.md) | read | Retrieves a list of language models from Grok. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read | Retrieves a specific model from Grok. |
| [List Models](actions/list-models.md) | read | Retrieves a list of models from Grok. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Response](actions/create-new-response.md) | create | Creates a new response in Grok. |
| [Delete Previous Response](actions/delete-previous-response.md) | delete | Deletes a previous response from Grok. |
| [Retrieve Previous Response](actions/retrieve-previous-response.md) | read | Retrieves a previous response from Grok. |

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Text to Speech](actions/text-to-speech.md) | create | Creates speech audio from text in Grok. |

### Tokenization

| Action | Operation | Description |
| --- | --- | --- |
| [Tokenize Text](actions/tokenize-text.md) | create | Creates a tokenized representation of text in Grok. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Video](actions/edit-video.md) | update | Updates a video in Grok with prompt-based edits. |
| [Generate Video](actions/generate-video.md) | create | Creates a video generation request in Grok. |
| [Get Video Generation Results](actions/get-video-generation-results.md) | read | Retrieves results for a video generation request from Grok. |

### Video Generation Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Generation Model](actions/get-video-generation-model.md) | read | Retrieves a specific video generation model from Grok. |
| [List Video Generation Models](actions/list-video-generation-models.md) | read | Retrieves a list of video generation models from Grok. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice](actions/get-voice.md) | read | Retrieves a specific voice from Grok. |
| [List Voices](actions/list-voices.md) | read | Retrieves a list of voices from Grok. |

