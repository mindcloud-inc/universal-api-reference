# <img src="https://images.mindcloud.co/apps/icons/kazm-icon_1775070269677.png" alt="Kazm logo" width="28" height="28"> Kazm: Universal API

Kazm, now operating on the current Lightning Rod platform contract, lets teams generate datasets, manage files and file sets, run transform and training jobs, evaluate outputs, inspect organization balance, and call Lightning Rod's OpenAI-compatible endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kazm/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lightningrod.ai/
- **Vendor API docs:** https://docs.lightningrod.ai/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization Balance](actions/get-organization-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-organization-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Chat Completions](actions/chat-completions.md) | create | Creates a chat completion in Kazm. |

### Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Completion](actions/create-completion.md) | create | Creates a completion in Kazm. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a dataset in Kazm. |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from Kazm. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from Kazm. |

### Dataset Sample

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset Samples](actions/get-dataset-samples.md) | read | Retrieves dataset samples from Kazm. |

### Dataset Sample Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Samples](actions/upload-samples.md) | create | Uploads samples to a Kazm dataset. |

### Evaluation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Evaluation Job](actions/create-evaluation-job.md) | create | Creates an evaluation job in Kazm. |
| [Get Evaluation Job](actions/get-evaluation-job.md) | read | Retrieves an evaluation job from Kazm. |
| [List Evaluation Jobs](actions/list-evaluation-jobs.md) | read | Retrieves evaluation jobs from Kazm. |

### File Retry

| Action | Operation | Description |
| --- | --- | --- |
| [Retry Failed Files](actions/retry-failed-files.md) | create | Retries failed files in a Kazm file set. |

### File Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create File Set](actions/create-file-set.md) | create | Creates a file set in Kazm. |
| [Get File Set](actions/get-file-set.md) | read | Retrieves a file set from Kazm. |
| [List File Sets](actions/list-file-sets.md) | read | Retrieves file sets from Kazm. |

### File Set File

| Action | Operation | Description |
| --- | --- | --- |
| [Add File To Set](actions/add-file-to-set.md) | create | Adds a file to a Kazm file set. |
| [List Files In Set](actions/list-files-in-set.md) | read | Retrieves files from a Kazm file set. |

### File Set Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Set Status](actions/get-file-set-status.md) | read | Retrieves file set status from Kazm. |

### File Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create File Upload](actions/create-file-upload.md) | create | Creates a file upload in Kazm. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves models from Kazm. |

### Organization Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Balance](actions/get-organization-balance.md) | read | Retrieves the organization balance from Kazm. |

### Training Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Training Job](actions/create-training-job.md) | create | Creates a training job in Kazm. |
| [Get Training Job](actions/get-training-job.md) | read | Retrieves a training job from Kazm. |
| [List Training Jobs](actions/list-training-jobs.md) | read | Retrieves training jobs from Kazm. |

### Training Job Cost Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Training Cost](actions/estimate-training-cost.md) | read | Retrieves a training cost estimate from Kazm. |

### Transform Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Transform Job](actions/cancel-transform-job.md) | delete | Cancels a transform job in Kazm. |
| [Create Transform Job](actions/create-transform-job.md) | create | Creates a transform job in Kazm. |
| [Get Transform Job](actions/get-transform-job.md) | read | Retrieves a transform job from Kazm. |
| [List Transform Jobs](actions/list-transform-jobs.md) | read | Retrieves transform jobs from Kazm. |

### Transform Job Cost Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Transform Job Cost](actions/estimate-transform-job-cost.md) | read | Retrieves a transform job cost estimate from Kazm. |

### Transform Job Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transform Job Metrics](actions/get-transform-job-metrics.md) | read | Retrieves transform job metrics from Kazm. |

