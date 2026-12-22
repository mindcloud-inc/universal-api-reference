# <img src="https://images.mindcloud.co/apps/icons/fal-ai-icon-1_1781893709215.png" alt="fal.ai logo" width="28" height="28"> fal.ai: Universal API

fal.ai Platform APIs for model metadata, usage, serverless operations, compute instances, API key management, workflow metadata, account reporting, and platform metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/falai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fal.ai
- **Vendor API docs:** https://fal.ai/docs/api-reference/platform-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Platform Metadata](actions/get-platform-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-platform-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics](actions/get-analytics.md) | read | Retrieves model endpoint analytics from fal.ai. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates an API key in fal.ai. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an API key from fal.ai. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves workspace API keys from fal.ai. |

### Billing Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Events](actions/list-billing-events.md) | read | Retrieves billing event records from fal.ai. |

### Billing Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Billing](actions/get-account-billing.md) | read | Retrieves account billing details from fal.ai. |

### Compute Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Create Compute Instance](actions/create-compute-instance.md) | create | Creates a compute instance in fal.ai. |
| [Delete Compute Instance](actions/delete-compute-instance.md) | delete | Deletes a compute instance from fal.ai. |
| [Get Compute Instance](actions/get-compute-instance.md) | read | Retrieves compute instance details from fal.ai. |
| [List Compute Instances](actions/list-compute-instances.md) | read | Retrieves workspace compute instances from fal.ai. |

### Cost Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Cost](actions/estimate-cost.md) | create | Estimates costs for fal.ai model endpoints. |

### Focus Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get FOCUS Report](actions/get-focus-report.md) | read | Retrieves a FOCUS billing report from fal.ai. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Finds model endpoints available in fal.ai. |

### Model Access Controls Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Access Controls](actions/get-model-access-controls.md) | read | Retrieves a model access controls report from fal.ai. |

### Platform Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Platform Metadata](actions/get-platform-metadata.md) | read | Retrieves fal.ai platform metadata and webhook IP ranges. |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pricing](actions/get-pricing.md) | read | Retrieves model endpoint pricing from fal.ai. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Requests By Endpoint](actions/list-requests-by-endpoint.md) | read | Retrieves requests for fal.ai model endpoints. |
| [Search Requests](actions/search-requests.md) | read |  |

### Request Payload

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Request Payloads](actions/delete-request-payloads.md) | delete | Deletes fal.ai request payloads and output files. |

### Serverless File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Retrieves a file from fal.ai storage. |
| [List Directory Files](actions/list-directory-files.md) | read | Retrieves storage files from a fal.ai directory. |
| [List Root Files](actions/list-root-files.md) | read | Retrieves root storage files from fal.ai. |
| [Upload File From URL](actions/upload-file-from-url.md) | create | Creates a fal.ai storage file from a URL. |
| [Upload Local File](actions/upload-local-file.md) | create | Creates a fal.ai storage file from a local upload. |

### Serverless Log Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Logs History](actions/get-logs-history.md) | read | Retrieves historical serverless logs from fal.ai. |

### Serverless Log Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Logs](actions/stream-logs.md) | read | Streams live serverless logs from fal.ai. |

### Serverless Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Serverless Metrics](actions/get-serverless-metrics.md) | read | Retrieves Prometheus-compatible serverless metrics from fal.ai. |

### Serverless Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Flush Application Queue](actions/flush-application-queue.md) | delete | Deletes pending requests from a fal.ai application queue. |
| [Get Queue Size](actions/get-queue-size.md) | read | Retrieves queue size for a fal.ai application. |

### Serverless Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Serverless Requests By Endpoint](actions/list-serverless-requests-by-endpoint.md) | read | Retrieves requests for fal.ai serverless endpoints. |

### Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves workspace model usage records from fal.ai. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves detailed workflow information from fal.ai. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves authenticated user workflows from fal.ai. |

