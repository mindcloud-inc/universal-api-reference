# <img src="https://images.mindcloud.co/apps/icons/open-router_1773751178027.png" alt="OpenRouter logo" width="28" height="28"> OpenRouter: Universal API

Route AI requests across providers, discover models, and manage OpenRouter usage.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openRouter/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openrouter.ai/
- **Vendor API docs:** https://openrouter.ai/docs/api/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current API Key](actions/get-current-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRouter/actions/get-current-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves user activity by endpoint from OpenRouter. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current API Key](actions/get-current-api-key.md) | read | Retrieves the current API key from OpenRouter. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in OpenRouter. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an existing API key from OpenRouter. |
| [Get API Key](actions/get-api-key.md) | read | Retrieves a specific API key from OpenRouter. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves all API keys from OpenRouter. |
| [Update API Key](actions/update-api-key.md) | update | Updates an existing API key in OpenRouter. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in OpenRouter. |

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves remaining account credits from OpenRouter. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embedding](actions/create-embedding.md) | create | Creates a new embedding in OpenRouter. |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Model Endpoints](actions/list-model-endpoints.md) | read | Retrieves endpoints for a specific model in OpenRouter. |
| [Preview ZDR Endpoints](actions/preview-zdr-endpoints.md) | read | Previews ZDR-compatible model endpoints in OpenRouter. |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation](actions/get-generation.md) | read | Retrieves request and usage metadata for an OpenRouter generation. |

### Guardrail

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guardrail](actions/create-guardrail.md) | create | Creates a new guardrail in OpenRouter. |
| [Delete Guardrail](actions/delete-guardrail.md) | delete | Deletes an existing guardrail from OpenRouter. |
| [Get Guardrail](actions/get-guardrail.md) | read | Retrieves a specific guardrail from OpenRouter. |
| [List Guardrails](actions/list-guardrails.md) | read | Retrieves all configured guardrails from OpenRouter. |
| [Update Guardrail](actions/update-guardrail.md) | update | Updates an existing guardrail in OpenRouter. |

### Guardrail Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Keys To Guardrail](actions/assign-keys-to-guardrail.md) | create | Assigns API keys to a guardrail in OpenRouter. |
| [Assign Members To Guardrail](actions/assign-members-to-guardrail.md) | create | Assigns members to a guardrail in OpenRouter. |
| [List Guardrail Key Assignments](actions/list-guardrail-key-assignments.md) | read | Retrieves all guardrail-to-key assignments from OpenRouter. |
| [List Guardrail Key Assignments By Guardrail](actions/list-guardrail-key-assignments-by-guardrail.md) | read | Retrieves key assignments for a specific guardrail in OpenRouter. |
| [List Guardrail Member Assignments](actions/list-guardrail-member-assignments.md) | read | Retrieves all guardrail-to-member assignments from OpenRouter. |
| [List Guardrail Member Assignments By Guardrail](actions/list-guardrail-member-assignments-by-guardrail.md) | read | Retrieves member assignments for a specific guardrail in OpenRouter. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a message response in OpenRouter. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves available models and their properties from OpenRouter. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Embedding Models](actions/list-embedding-models.md) | read | Retrieves available embedding models from OpenRouter. |
| [List User Models](actions/list-user-models.md) | read | Retrieves models filtered by user settings from OpenRouter. |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Providers](actions/list-providers.md) | read | Retrieves available model providers from OpenRouter. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates a model response in OpenRouter. |

