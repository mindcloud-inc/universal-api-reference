# <img src="https://images.mindcloud.co/apps/icons/images_1775833649424.jpeg" alt="Langfuse logo" width="28" height="28"> Langfuse: Universal API

Observe LLM traces, manage prompts, run evaluations, and analyze metrics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/langfuse/latest
- **Category:** IT Operations / Observability
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://langfuse.com
- **Vendor API docs:** https://langfuse.com/docs/api-and-data-platform/features/public-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project](actions/get-project.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Annotation Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation Queue](actions/create-annotation-queue.md) | create | Creates an annotation queue in Langfuse. |
| [Get Annotation Queue](actions/get-annotation-queue.md) | read | Retrieves an annotation queue from Langfuse. |
| [List Annotation Queues](actions/list-annotation-queues.md) | read | Retrieves annotation queues from Langfuse. |

### Annotation Queue Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation Queue Item](actions/create-annotation-queue-item.md) | create | Adds an item to a Langfuse annotation queue. |
| [Get Annotation Queue Item](actions/get-annotation-queue-item.md) | read | Retrieves an item from a Langfuse annotation queue. |
| [List Annotation Queue Items](actions/list-annotation-queue-items.md) | read | Retrieves items from a Langfuse annotation queue. |
| [Update Annotation Queue Item](actions/update-annotation-queue-item.md) | update | Updates an item in a Langfuse annotation queue. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment in Langfuse. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Langfuse. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a dataset in Langfuse. |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from Langfuse. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from Langfuse. |

### Dataset Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset Item](actions/create-dataset-item.md) | create | Creates a dataset item in Langfuse. |
| [Get Dataset Item](actions/get-dataset-item.md) | read | Retrieves a dataset item from Langfuse. |
| [List Dataset Items](actions/list-dataset-items.md) | read | Retrieves dataset items from Langfuse. |

### Dataset Run

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataset Runs](actions/list-dataset-runs.md) | read | Retrieves dataset runs from Langfuse. |

### Dataset Run Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset Run Item](actions/create-dataset-run-item.md) | create | Creates a dataset run item in Langfuse. |
| [List Dataset Run Items](actions/list-dataset-run-items.md) | read | Retrieves dataset run items from Langfuse. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Query Metrics](actions/query-metrics.md) | read | Retrieves project metrics from Langfuse. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read | Retrieves a model from Langfuse. |
| [List Models](actions/list-models.md) | read | Retrieves models from Langfuse. |

### Observation

| Action | Operation | Description |
| --- | --- | --- |
| [List Observations](actions/list-observations.md) | read | Retrieves observations from Langfuse. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves the project associated with your Langfuse API key. |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create | Creates a new prompt version in Langfuse. |
| [Delete Prompt](actions/delete-prompt.md) | delete | Deletes prompt versions from Langfuse. |
| [Get Prompt](actions/get-prompt.md) | read | Retrieves a prompt from Langfuse. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompts from Langfuse. |

### Prompt Version

| Action | Operation | Description |
| --- | --- | --- |
| [Update Prompt Version](actions/update-prompt-version.md) | update | Updates labels for a Langfuse prompt version. |

### Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get Score](actions/get-score.md) | read | Retrieves a score from Langfuse. |
| [List Scores](actions/list-scores.md) | read | Retrieves scores from Langfuse. |

### Score Config

| Action | Operation | Description |
| --- | --- | --- |
| [Create Score Config](actions/create-score-config.md) | create | Creates a score config in Langfuse. |
| [Get Score Config](actions/get-score-config.md) | read | Retrieves a score config from Langfuse. |
| [List Score Configs](actions/list-score-configs.md) | read | Retrieves score configs from Langfuse. |
| [Update Score Config](actions/update-score-config.md) | update | Updates an existing score config in Langfuse. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read | Retrieves a session from Langfuse. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from Langfuse. |

### Trace

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Trace](actions/delete-trace.md) | delete | Deletes a trace from Langfuse. |
| [Delete Traces](actions/delete-traces.md) | delete | Deletes multiple traces from Langfuse. |
| [Get Trace](actions/get-trace.md) | read | Retrieves a trace from Langfuse. |
| [List Traces](actions/list-traces.md) | read | Retrieves traces from Langfuse. |

