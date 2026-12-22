# <img src="https://images.mindcloud.co/apps/icons/galileo-ai-logo_1776944302770.jpeg" alt="Galileo logo" width="28" height="28"> Galileo: Universal API

Galileo is an AI evaluation, observability, and protection platform for logging traces, managing projects and log streams, querying metrics, datasets, experiments, feedback, and related AI application quality signals.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/galileo/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://galileo.ai
- **Vendor API docs:** https://docs.galileo.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Alert](actions/get-project-alert.md) | read | Retrieves an alert from a Galileo project by ID. |
| [List Project Alerts](actions/list-project-alerts.md) | read | Finds alerts for a Galileo project. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from Galileo by ID. |
| [Get Dataset Content](actions/get-dataset-content.md) | read | Retrieves content for a Galileo dataset. |
| [List Datasets](actions/list-datasets.md) | read | Finds datasets in Galileo. |
| [Query Dataset Content](actions/query-dataset-content.md) | read | Finds content in a Galileo dataset by query. |
| [Query Dataset Versions](actions/query-dataset-versions.md) | read | Finds versions for a Galileo dataset by query. |
| [Query Datasets](actions/query-datasets.md) | read | Finds datasets in Galileo by query. |

### Experiments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment](actions/get-experiment.md) | read | Retrieves an experiment from Galileo by ID. |
| [List Experiments](actions/list-experiments.md) | read | Finds experiments for a Galileo project. |
| [List Experiments Paginated](actions/list-experiments-paginated.md) | read | Finds experiments for a Galileo project with pagination. |
| [Search Experiments](actions/search-experiments.md) | read | Finds experiments in a Galileo project by filters. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Groups](actions/list-current-user-groups.md) | read | Retrieves groups for the current Galileo user. |
| [List Project Groups](actions/list-project-groups.md) | read | Finds group collaborators for a Galileo project. |

### Healthcheck

| Action | Operation | Description |
| --- | --- | --- |
| [Healthcheck](actions/healthcheck.md) | read | Retrieves API health status from Galileo. |

### Integration Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Status](actions/get-integration-status.md) | read | Retrieves status for a Galileo integration. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from Galileo by name. |
| [List Available Integrations](actions/list-available-integrations.md) | read | Finds available integration types in Galileo. |

### Log Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Get Log Stream](actions/get-log-stream.md) | read | Retrieves a log stream from Galileo by ID. |
| [List Log Streams](actions/list-log-streams.md) | read | Finds log streams for a Galileo project. |
| [List Log Streams Paginated](actions/list-log-streams-paginated.md) | read | Finds log streams for a Galileo project with pagination. |
| [Search Log Streams](actions/search-log-streams.md) | read | Finds log streams in a Galileo project by filters. |

### Metric Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment Metric Settings](actions/get-experiment-metric-settings.md) | read | Retrieves metric settings for a Galileo experiment. |
| [Get Log Stream Metric Settings](actions/get-log-stream-metric-settings.md) | read | Retrieves metric settings for a Galileo log stream. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment Metrics](actions/get-experiment-metrics.md) | read | Retrieves metrics for a Galileo experiment. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Galileo by ID. |
| [List Projects](actions/list-projects.md) | read | Finds projects in Galileo with pagination. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collaborator Roles](actions/get-collaborator-roles.md) | read | Retrieves project collaborator roles from Galileo. |

### Span

| Action | Operation | Description |
| --- | --- | --- |
| [Get Span](actions/get-span.md) | read | Retrieves a span from Galileo by ID. |
| [Query Spans](actions/query-spans.md) | read | Finds spans in a Galileo project by filters. |

### Trace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trace](actions/get-trace.md) | read | Retrieves a trace from Galileo by ID. |
| [Query Traces](actions/query-traces.md) | read | Finds traces in a Galileo project by filters. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Galileo. |
| [List Project Users](actions/list-project-users.md) | read | Finds user collaborators for a Galileo project. |

