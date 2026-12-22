# <img src="https://images.mindcloud.co/apps/icons/braintrust_1778179767817.png" alt="Braintrust logo" width="28" height="28"> Braintrust: Universal API

Evaluate, monitor, and manage AI product data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/braintrust/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.braintrust.dev
- **Vendor API docs:** https://www.braintrust.dev/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/braintrust/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Cross Object Insert

| Action | Operation | Description |
| --- | --- | --- |
| [Cross Object Insert](actions/cross-object-insert.md) | create | Inserts events and feedback across Braintrust objects. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a new dataset in Braintrust. |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from Braintrust. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from Braintrust. |

### Dataset Event

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Dataset](actions/fetch-dataset.md) | read | Retrieves events from a dataset in Braintrust. |
| [Insert Dataset Events](actions/insert-dataset-events.md) | create | Creates dataset events in Braintrust. |

### Dataset Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Feedback For Dataset Events](actions/feedback-for-dataset-events.md) | create | Creates feedback for dataset events in Braintrust. |

### Dataset Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Dataset](actions/summarize-dataset.md) | read | Retrieves a summary of a dataset in Braintrust. |

### Eval

| Action | Operation | Description |
| --- | --- | --- |
| [Launch Eval](actions/launch-eval.md) | create | Launches an eval in Braintrust. |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Experiment](actions/create-experiment.md) | create | Creates a new experiment in Braintrust. |
| [Get Experiment](actions/get-experiment.md) | read | Retrieves an experiment from Braintrust. |
| [List Experiments](actions/list-experiments.md) | read | Retrieves experiments from Braintrust. |

### Experiment Event

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Experiment](actions/fetch-experiment.md) | read | Retrieves events from an experiment in Braintrust. |
| [Insert Experiment Events](actions/insert-experiment-events.md) | create | Creates experiment events in Braintrust. |

### Experiment Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Feedback For Experiment Events](actions/feedback-for-experiment-events.md) | create | Creates feedback for experiment events in Braintrust. |

### Experiment Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Experiment](actions/summarize-experiment.md) | read | Retrieves a summary of an experiment in Braintrust. |

### Function

| Action | Operation | Description |
| --- | --- | --- |
| [Create Function](actions/create-function.md) | create | Creates a new function in Braintrust. |
| [Get Function](actions/get-function.md) | read | Retrieves a function from Braintrust. |
| [List Functions](actions/list-functions.md) | read | Retrieves functions from Braintrust. |
| [Update Function](actions/update-function.md) | update | Updates an existing function in Braintrust. |

### Function Invocation

| Action | Operation | Description |
| --- | --- | --- |
| [Invoke Function](actions/invoke-function.md) | create | Invokes a function in Braintrust. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Braintrust. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Braintrust. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Braintrust. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Braintrust. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Braintrust. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Braintrust. |

### Project Log

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Project Logs](actions/fetch-project-logs.md) | read | Retrieves events from project logs in Braintrust. |

### Project Log Event

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Project Logs Events](actions/insert-project-logs-events.md) | create | Creates project log events in Braintrust. |

### Project Log Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Feedback For Project Logs](actions/feedback-for-project-logs.md) | create | Creates feedback for project log events in Braintrust. |

### Project Score

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Score](actions/create-project-score.md) | create | Creates a new project score in Braintrust. |
| [List Project Scores](actions/list-project-scores.md) | read | Retrieves project scores from Braintrust. |

### Project Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Tag](actions/create-project-tag.md) | create | Creates a new project tag in Braintrust. |
| [List Project Tags](actions/list-project-tags.md) | read | Retrieves project tags from Braintrust. |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create | Creates a new prompt in Braintrust. |
| [Get Prompt](actions/get-prompt.md) | read | Retrieves a prompt from Braintrust. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompts from Braintrust. |
| [Update Prompt](actions/update-prompt.md) | update | Updates an existing prompt in Braintrust. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Braintrust. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Retrieves views from Braintrust. |

