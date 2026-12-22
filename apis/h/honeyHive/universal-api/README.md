# <img src="https://images.mindcloud.co/apps/icons/honey-hive_1776177635296.png" alt="HoneyHive logo" width="28" height="28"> HoneyHive: Universal API

HoneyHive is an AI observability and evaluation platform for tracing sessions/events, managing datasets, metrics, tools, projects, experiment runs, and configurations through the HoneyHive API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/honeyHive/latest
- **Category:** IT Operations / Observability
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://honeyhive.ai
- **Vendor API docs:** https://docs.honeyhive.ai/sdk-reference/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Projects](actions/get-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Configuration](actions/create-configuration.md) | create | Creates a new configuration in HoneyHive. |
| [Delete Configuration](actions/delete-configuration.md) | delete | Deletes an existing configuration from HoneyHive. |
| [Get Configurations](actions/get-configurations.md) | read | Retrieves a list of configurations from HoneyHive. |
| [Update Configuration](actions/update-configuration.md) | update | Updates an existing configuration in HoneyHive. |

### Datapoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Datapoint](actions/create-datapoint.md) | create | Creates a new datapoint in HoneyHive. |
| [Delete Datapoint](actions/delete-datapoint.md) | delete | Deletes an existing datapoint from HoneyHive. |
| [Get Datapoint](actions/get-datapoint.md) | read | Retrieves a datapoint record from HoneyHive. |
| [Get Datapoints](actions/get-datapoints.md) | read | Retrieves a list of datapoints from HoneyHive. |
| [Update Datapoint](actions/update-datapoint.md) | update | Updates an existing datapoint in HoneyHive. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a new dataset in HoneyHive. |
| [Delete Dataset](actions/delete-dataset.md) | delete | Deletes an existing dataset from HoneyHive. |
| [Get Datasets](actions/get-datasets.md) | read | Retrieves a list of datasets from HoneyHive. |
| [Update Dataset](actions/update-dataset.md) | update | Updates an existing dataset in HoneyHive. |

### Dataset Datapoints

| Action | Operation | Description |
| --- | --- | --- |
| [Add Datapoints](actions/add-datapoints.md) | create | Adds datapoints to a dataset in HoneyHive. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in HoneyHive. |
| [Get Events](actions/get-events.md) | read | Finds events in HoneyHive by filter criteria. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in HoneyHive. |

### Event Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Batch](actions/create-event-batch.md) | create | Creates a batch of events in HoneyHive. |

### Experiment Comparison

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment Comparison](actions/get-experiment-comparison.md) | read | Retrieves an experiment comparison from HoneyHive. |

### Experiment Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment Result](actions/get-experiment-result.md) | read | Retrieves an experiment result from HoneyHive. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Create Metric](actions/create-metric.md) | create | Creates a new metric in HoneyHive. |
| [Delete Metric](actions/delete-metric.md) | delete | Deletes an existing metric from HoneyHive. |
| [Get Metrics](actions/get-metrics.md) | read | Retrieves a list of metrics from HoneyHive. |
| [Update Metric](actions/update-metric.md) | update | Updates an existing metric in HoneyHive. |

### Model Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model Event](actions/create-model-event.md) | create | Creates a new model event in HoneyHive. |

### Model Event Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model Event Batch](actions/create-model-event-batch.md) | create | Creates a batch of model events in HoneyHive. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in HoneyHive. |
| [Get Projects](actions/get-projects.md) | read | Retrieves a list of projects from HoneyHive. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in HoneyHive. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Run](actions/create-run.md) | create | Creates a new evaluation run in HoneyHive. |
| [Delete Run](actions/delete-run.md) | delete | Deletes an evaluation run from HoneyHive. |
| [Get Run](actions/get-run.md) | read | Retrieves an evaluation run from HoneyHive. |
| [Get Runs](actions/get-runs.md) | read | Retrieves a list of evaluation runs from HoneyHive. |
| [Update Run](actions/update-run.md) | update | Updates an evaluation run in HoneyHive. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read | Retrieves an existing session from HoneyHive. |
| [Start Session](actions/start-session.md) | create | Creates a new session in HoneyHive. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tool](actions/create-tool.md) | create | Creates a new tool in HoneyHive. |
| [Delete Tool](actions/delete-tool.md) | delete | Deletes an existing tool from HoneyHive. |
| [Get Tools](actions/get-tools.md) | read | Retrieves a list of tools from HoneyHive. |
| [Update Tool](actions/update-tool.md) | update | Updates an existing tool in HoneyHive. |

