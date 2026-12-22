# <img src="https://images.mindcloud.co/apps/icons/cerebras-icon-square_1776091600542.png" alt="Cerebras AI logo" width="28" height="28"> Cerebras AI: Universal API

Cerebras AI provides high-performance inference APIs for chat completions, text completions, model discovery, public model metadata, batch jobs, file management, metrics, and preview management operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cerebrasAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cerebras.ai/
- **Vendor API docs:** https://inference-docs.cerebras.ai/api-reference/versions

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | delete | Deletes a batch in Cerebras AI by cancelling it. |
| [Create Batch](actions/create-batch.md) | create | Creates a batch in Cerebras AI. |
| [List Batches](actions/list-batches.md) | read | Retrieves batches from Cerebras AI. |
| [Retrieve Batch](actions/retrieve-batch.md) | read | Retrieves a batch from Cerebras AI. |

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Batch Results](actions/retrieve-batch-results.md) | read | Retrieves batch results from Cerebras AI. |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in Cerebras AI. |

### Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Completion](actions/create-completion.md) | create | Creates a completion in Cerebras AI. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoints](actions/list-endpoints.md) | read | Retrieves endpoints from Cerebras AI. |
| [Retrieve Endpoint Status](actions/retrieve-endpoint-status.md) | read | Retrieves endpoint status from Cerebras AI. |

### Endpoint Deployment

| Action | Operation | Description |
| --- | --- | --- |
| [Deploy Model To Endpoint](actions/deploy-model-to-endpoint.md) | create | Creates a model deployment to an endpoint in Cerebras AI. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Cerebras AI. |
| [List Files](actions/list-files.md) | read | Retrieves files from Cerebras AI. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from Cerebras AI. |
| [Upload File](actions/upload-file.md) | create | Creates a file in Cerebras AI. |

### File Content

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve File Content](actions/retrieve-file-content.md) | read | Retrieves file content from Cerebras AI. |

### Huggingface Public Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Models (HuggingFace)](actions/list-public-models-hugging-face.md) | read | Retrieves HuggingFace-formatted public models from Cerebras AI. |
| [Retrieve Public Model (HuggingFace)](actions/retrieve-public-model-hugging-face.md) | read | Retrieves a HuggingFace-formatted public model from Cerebras AI. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Metrics](actions/retrieve-metrics.md) | read | Retrieves metrics from Cerebras AI. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves models from Cerebras AI. |
| [Retrieve Model](actions/retrieve-model.md) | read | Retrieves a model from Cerebras AI. |

### Model Architecture

| Action | Operation | Description |
| --- | --- | --- |
| [List Model Architectures](actions/list-model-architectures.md) | read | Retrieves model architectures from Cerebras AI. |

### Model Version

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Model Version](actions/delete-model-version.md) | delete | Deletes a model version from Cerebras AI. |
| [List Model Versions](actions/list-model-versions.md) | read | Retrieves model versions from Cerebras AI. |
| [Update Model Version Aliases](actions/update-model-version-aliases.md) | update | Updates model version aliases in Cerebras AI. |
| [Upload Model Version](actions/upload-model-version.md) | create | Creates a model version in Cerebras AI. |

### Model Version Status

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Model Version Status](actions/retrieve-model-version-status.md) | read | Retrieves model version status from Cerebras AI. |

### Openrouter Public Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Models (OpenRouter)](actions/list-public-models-open-router.md) | read | Retrieves OpenRouter-formatted public models from Cerebras AI. |
| [Retrieve Public Model (OpenRouter)](actions/retrieve-public-model-open-router.md) | read | Retrieves an OpenRouter-formatted public model from Cerebras AI. |

### Public Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Models](actions/list-public-models.md) | read | Retrieves public models from Cerebras AI. |
| [List Public Models (Generic Format)](actions/list-public-models-by-format.md) | read | Retrieves public models from Cerebras AI by format. |
| [Retrieve Public Model](actions/retrieve-public-model.md) | read | Retrieves a public model from Cerebras AI. |
| [Retrieve Public Model (Generic Format)](actions/retrieve-public-model-by-format.md) | read | Retrieves a public model from Cerebras AI by format. |

