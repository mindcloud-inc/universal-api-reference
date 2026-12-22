# <img src="https://images.mindcloud.co/apps/icons/images-6_1775150456343.png" alt="Keywords AI logo" width="28" height="28"> Keywords AI: Universal API

Respan provides an AI gateway plus prompts, datasets, evaluations, traces, and model management APIs for LLM applications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/keywordsAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://respan.ai
- **Vendor API docs:** https://www.respan.ai/docs/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Health Check](actions/health-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a dataset in Keywords AI. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasets](actions/list-datasets.md) | read | Retrieves dataset records from Keywords AI. |

### Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in Keywords AI. |
| [Create Response](actions/create-response.md) | create | Creates a response in Keywords AI. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves the current API health status from Keywords AI. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Model](actions/create-custom-model.md) | create | Creates or updates a custom model in Keywords AI. |
| [List Custom Models](actions/list-custom-models.md) | read | Retrieves custom models from Keywords AI. |
| [List Models](actions/list-models.md) | read | Retrieves public model catalog entries from Keywords AI. |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create | Creates a prompt in Keywords AI. |
| [Get Prompts Summary](actions/get-prompts-summary.md) | read | Retrieves prompt summary statistics from Keywords AI. |
| [Get Prompts Summary With Filters](actions/get-prompts-summary-with-filters.md) | read | Retrieves filtered prompt summary statistics from Keywords AI. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompt records from Keywords AI. |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Provider](actions/create-custom-provider.md) | create | Creates a custom provider in Keywords AI. |
| [List Custom Providers](actions/list-custom-providers.md) | read | Retrieves custom providers from Keywords AI. |

### Testset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Testset](actions/create-testset.md) | create | Creates a testset in Keywords AI. |
| [List Testsets](actions/list-testsets.md) | read | Retrieves testset records from Keywords AI. |

### Trace

| Action | Operation | Description |
| --- | --- | --- |
| [List Traces](actions/list-traces.md) | read | Retrieves trace records from Keywords AI. |

