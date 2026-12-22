# <img src="https://images.mindcloud.co/apps/icons/92824965_1776368710292.png" alt="Orq.ai logo" width="28" height="28"> Orq.ai: Universal API

Enterprise AI gateway and LLM collaboration platform for routing, observability, prompts, agents, knowledge, and model operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orqai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docs.orq.ai
- **Vendor API docs:** https://docs.orq.ai/docs/quick-start

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Orq.ai. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Orq.ai. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from Orq.ai. |
| [Retrieve Agent](actions/retrieve-agent.md) | read | Retrieves an agent from Orq.ai. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Orq.ai. |

### Agent Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent Response](actions/create-agent-response.md) | create | Creates an agent response in Orq.ai. |
| [Get Agent Response](actions/get-agent-response.md) | read | Retrieves an agent response from Orq.ai. |

### Agent Task

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Agent Task](actions/execute-agent-task.md) | create | Executes an agent task in Orq.ai. |
| [Run Agent With Configuration](actions/run-agent-with-configuration.md) | create | Runs an agent with custom configuration in Orq.ai. |
| [Run Agent With Streaming Response](actions/run-agent-with-streaming-response.md) | create | Runs an agent with streaming responses in Orq.ai. |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | read | Creates a chat completion in Orq.ai. |

### Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Completion](actions/create-completion.md) | read | Creates a text completion in Orq.ai. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embeddings](actions/create-embeddings.md) | read | Creates embeddings from input text in Orq.ai. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Uploads a file to Orq.ai. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Orq.ai. |
| [Download File Content](actions/download-file-content.md) | read | Retrieves a presigned file download URL from Orq.ai. |
| [List Files](actions/list-files.md) | read | Retrieves a list of files from Orq.ai. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from Orq.ai. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Orq.ai. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | read | Creates an image in Orq.ai. |
| [Create Image Edit](actions/create-image-edit.md) | read | Creates an image edit in Orq.ai. |
| [Create Image Variation](actions/create-image-variation.md) | read | Creates an image variation in Orq.ai. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves a list of available models from Orq.ai. |

### Moderation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Moderation](actions/create-moderation.md) | read | Creates a moderation result in Orq.ai. |

### Rerank

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rerank](actions/create-rerank.md) | read | Creates reranked search results in Orq.ai. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates a response in Orq.ai. |
| [Retrieve Response](actions/retrieve-response.md) | read | Retrieves a response from Orq.ai. |

### Speech

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speech](actions/create-speech.md) | read | Creates speech audio from text in Orq.ai. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | read | Creates an audio transcription in Orq.ai. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Translation](actions/create-translation.md) | read | Creates an English audio translation in Orq.ai. |

