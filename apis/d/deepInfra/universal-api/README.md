# <img src="https://images.mindcloud.co/apps/icons/deep-infra_1776880393878.png" alt="Deep Infra logo" width="28" height="28"> Deep Infra: Universal API

Run AI inference and manage DeepInfra models

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deepInfra/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://deepinfra.com/
- **Vendor API docs:** https://docs.deepinfra.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List OpenAI Models](actions/list-open-ai-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-open-ai-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read |  |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [List OpenAI Batches](actions/list-open-ai-batches.md) | read |  |

### Cli Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get CLI Version](actions/get-cli-version.md) | read |  |

### Deployment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Status](actions/get-deployment-status.md) | read |  |
| [List Deployments](actions/list-deployments.md) | read |  |

### Deployment Log

| Action | Operation | Description |
| --- | --- | --- |
| [Query Deployment Logs](actions/query-deployment-logs.md) | read |  |

### Deployment Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Deployment Models](actions/list-deployment-models.md) | read |  |

### Deployment Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Stats](actions/get-deployment-stats.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Email Values](actions/list-account-email-values.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read |  |

### Gpu Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment GPU Availability](actions/get-deployment-gpu-availability.md) | read |  |

### Gpu Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account GPU Limit](actions/get-account-gpu-limit.md) | read |  |

### Inference Log

| Action | Operation | Description |
| --- | --- | --- |
| [Query Inference Logs](actions/query-inference-logs.md) | read |  |

### Lora Adapter

| Action | Operation | Description |
| --- | --- | --- |
| [Get LoRA](actions/get-lora.md) | read |  |
| [Get LoRA Status](actions/get-lora-status.md) | read |  |
| [List Model LoRAs](actions/list-model-loras.md) | read |  |
| [List User LoRAs](actions/list-user-loras.md) | read |  |

### Lora Model

| Action | Operation | Description |
| --- | --- | --- |
| [List LoRA Models](actions/list-lora-models.md) | read |  |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Metrics](actions/get-live-metrics.md) | read |  |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Info](actions/get-model-info.md) | read |  |
| [List Featured Models](actions/list-featured-models.md) | read |  |
| [List Models](actions/list-models.md) | read |  |
| [List OpenAI Models](actions/list-open-ai-models.md) | read |  |
| [List OpenRouter Models](actions/list-open-router-models.md) | read |  |

### Model Family

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Family](actions/get-model-family.md) | read |  |
| [List Model Families](actions/list-model-families.md) | read |  |

### Model Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Schema](actions/get-model-schema.md) | read |  |

### Model Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Versions](actions/get-model-versions.md) | read |  |

### Private Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Private Models](actions/list-private-models.md) | read |  |

### Rate Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Rate Limit](actions/get-account-rate-limit.md) | read |  |

