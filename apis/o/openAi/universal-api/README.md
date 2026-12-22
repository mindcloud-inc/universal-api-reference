# <img src="https://images.mindcloud.co/apps/icons/openai_1773337005040.png" alt="Open AI logo" width="28" height="28"> Open AI: Universal API

Use OpenAI to generate text, images, audio, embeddings, videos, vector-store workflows, evals, and fine-tuning jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openAi/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openai.com/
- **Vendor API docs:** https://developers.openai.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | create | Transcribes audio in Open AI. |
| [Create Translation](actions/create-translation.md) | create | Translates audio into English in Open AI. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update | Cancels a batch in Open AI. |
| [Create Batch](actions/create-batch.md) | create | Creates a batch in Open AI. |
| [Retrieve Batch](actions/retrieve-batch.md) | read | Retrieves a batch from Open AI. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a model response for the given chat conversation. |

### Compacted Response

| Action | Operation | Description |
| --- | --- | --- |
| [Compact Response](actions/compact-response.md) | create | Compacts a response in Open AI. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a conversation in Open AI. |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes a conversation from Open AI. |
| [Delete Conversation Item](actions/delete-conversation-item.md) | delete | Deletes an item from a conversation in Open AI. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Open AI. |
| [Update Conversation](actions/update-conversation.md) | update | Updates a conversation in Open AI. |

### Conversation Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Item](actions/create-conversation-item.md) | create | Creates items in a conversation in Open AI. |
| [Get Conversation Item](actions/get-conversation-item.md) | read | Retrieves an item from a conversation in Open AI. |
| [List Conversation Items](actions/list-conversation-items.md) | read | Retrieves items from a conversation in Open AI. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embedding](actions/create-embedding.md) | create | Creates text embeddings in Open AI. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Open AI. |
| [Get File](actions/get-file.md) | read | Retrieves a file from Open AI. |
| [List Files](actions/list-files.md) | read | Retrieves files from Open AI. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Open AI. |

### File Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Content](actions/get-file-content.md) | read | Retrieves file contents from Open AI. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | create | Generates an image in Open AI. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves available models from Open AI. |
| [Retrieve Model](actions/retrieve-model.md) | read | Retrieves a model from Open AI. |

### Moderation

| Action | Operation | Description |
| --- | --- | --- |
| [Moderate Input](actions/moderate-input.md) | create | Moderates text or image inputs in Open AI. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Response](actions/cancel-response.md) | update | Cancels a model response in Open AI. |
| [Create Response](actions/create-response.md) | create | Creates a model response in Open AI. |
| [Delete Response](actions/delete-response.md) | delete | Deletes a model response from Open AI. |
| [Get Response](actions/get-response.md) | read | Retrieves a model response from Open AI. |

### Response Input Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Response Input Items](actions/list-response-input-items.md) | read | Retrieves input items from a response in Open AI. |

### Token Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Response Input Tokens](actions/count-response-input-tokens.md) | read | Counts response input tokens in Open AI. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Vector Store](actions/delete-vector-store.md) | delete | Deletes a vector store from Open AI. |
| [Delete Vector Store File](actions/delete-vector-store-file.md) | delete | Deletes a vector store file from Open AI. |
| [Get Vector Store](actions/get-vector-store.md) | read | Retrieves a vector store from Open AI. |
| [Get Vector Store File](actions/get-vector-store-file.md) | read | Retrieves a vector store file from Open AI. |
| [Get Vector Store File Content](actions/get-vector-store-file-content.md) | read | Retrieves vector store file contents from Open AI. |
| [List Vector Store Files](actions/list-vector-store-files.md) | read | Retrieves vector store files from Open AI. |
| [List Vector Stores](actions/list-vector-stores.md) | read | Retrieves vector stores from Open AI. |
| [Update Vector Store](actions/update-vector-store.md) | update | Updates a vector store in Open AI. |

### Vector Store

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vector Store](actions/create-vector-store.md) | create | Creates a vector store in Open AI. |
| [Search Vector Store](actions/search-vector-store.md) | read | Searches a vector store in Open AI. |

### Vector Store File

| Action | Operation | Description |
| --- | --- | --- |
| [Add File To Vector Store](actions/add-file-to-vector-store.md) | create | Adds a file to a vector store in Open AI. |

