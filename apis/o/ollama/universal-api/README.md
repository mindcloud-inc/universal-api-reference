# <img src="https://images.mindcloud.co/apps/icons/ollama_1775748591278.png" alt="Ollama logo" width="28" height="28"> Ollama: Universal API

Generate responses and inspect Ollama cloud models

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ollama/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ollama.com
- **Vendor API docs:** https://docs.ollama.com/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ollama/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates an OpenAI-compatible chat completion in Ollama. |

### Chat Message

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Chat Message](actions/generate-chat-message.md) | create | Generates the next chat message in Ollama. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Anthropic Message](actions/create-anthropic-message.md) | create | Creates an Anthropic-compatible message in Ollama. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model (OpenAI Compatible)](actions/get-model-open-ai.md) | read | Retrieves an OpenAI-compatible model from Ollama. |
| [List Models](actions/list-models.md) | read | Retrieves available models from Ollama. |
| [List Models (OpenAI Compatible)](actions/list-models-open-ai.md) | read | Retrieves OpenAI-compatible models from Ollama. |
| [Show Model Details](actions/show-model-details.md) | read | Retrieves model details from Ollama. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates an OpenAI-compatible response in Ollama. |
| [Generate Response](actions/generate-response.md) | create | Generates a response from an Ollama model. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Version](actions/get-version.md) | read | Retrieves version information from Ollama. |

