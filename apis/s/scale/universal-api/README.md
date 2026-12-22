# <img src="https://images.mindcloud.co/apps/icons/scale-icon_1775829831160.png" alt="Scale logo" width="28" height="28"> Scale: Universal API

Scale provides APIs for GenAI project management, task operations, dataset deliveries, model version configuration, and auto-evaluation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scale/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scale.com
- **Vendor API docs:** https://docs.genai.scale.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Multiple Projects](actions/get-multiple-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-multiple-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasets](actions/list-datasets.md) | read |  |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset Deliveries](actions/get-dataset-deliveries.md) | read |  |
| [Get Dataset Delivery](actions/get-dataset-delivery.md) | read |  |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Model Endpoints](actions/list-model-endpoints.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Response Attachment URL](actions/get-task-response-attachment-url.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Retry Autoeval Job](actions/retry-autoeval-job.md) | update |  |
| [Start Autoeval Job](actions/start-autoeval-job.md) | create |  |
| [Terminate Autoeval Job](actions/terminate-autoeval-job.md) | update |  |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model Version Config](actions/create-model-version-config.md) | create |  |
| [Get Model Version Config](actions/get-model-version-config.md) | read |  |
| [List Model Version Configs](actions/list-model-version-configs.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Multiple Projects](actions/get-multiple-projects.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Autoeval Results](actions/get-autoeval-results.md) | read |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Autoeval Job Status](actions/get-autoeval-job-status.md) | read |  |
| [Get Autoeval Model Version Config Statuses](actions/get-autoeval-model-version-config-statuses.md) | read |  |
| [List Autoeval Statuses](actions/list-autoeval-statuses.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Task](actions/create-chat-task.md) | create |  |
| [Get Dataset Task](actions/get-dataset-task.md) | read |  |
| [Get Task](actions/get-task.md) | read |  |
| [Get Task (Legacy)](actions/get-task-legacy.md) | read |  |
| [List Dataset Tasks](actions/list-dataset-tasks.md) | read |  |
| [List Delivery Tasks](actions/list-delivery-tasks.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Set Task Metadata](actions/set-task-metadata.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch](actions/cancel-batch.md) | update |  |
| [Create Batch](actions/create-batch.md) | create |  |
| [Finalize Batch](actions/finalize-batch.md) | update |  |
| [Get Annotation](actions/get-annotation.md) | read |  |
| [Get Batch](actions/get-batch.md) | read |  |
| [Get Delivery](actions/get-delivery.md) | read |  |
| [Get Schema](actions/get-schema.md) | read |  |
| [List Batches](actions/list-batches.md) | read |  |
| [List Deliveries](actions/list-deliveries.md) | read |  |
| [Pause Batch](actions/pause-batch.md) | update |  |
| [Resume Batch](actions/resume-batch.md) | update |  |
| [Set Batch Metadata](actions/set-batch-metadata.md) | update |  |

