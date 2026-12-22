# <img src="https://images.mindcloud.co/apps/icons/images-4_1775073619651.png" alt="Arize AX logo" width="28" height="28"> Arize AX: Universal API

Arize AX is a unified AI engineering platform for prompts, tracing, evaluation, experimentation, and production monitoring across LLM and agent applications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/arizeAX/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://arize.com
- **Vendor API docs:** https://arize.com/docs/ax/rest-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Spaces](actions/list-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Examples To A Dataset](actions/add-new-examples-to-a-dataset.md) | update | Adds new examples to an existing dataset in Arize AX. |
| [Create a Dataset](actions/create-a-dataset.md) | create | Creates a new dataset in Arize AX. |
| [Get a Dataset](actions/get-a-dataset.md) | read | Retrieves a dataset from Arize AX. |
| [List Dataset Examples](actions/list-dataset-examples.md) | read | Retrieves examples for a dataset in Arize AX. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from Arize AX. |
| [Update Existing Examples In A Dataset](actions/update-existing-examples-in-a-dataset.md) | update | Updates existing examples in a dataset in Arize AX. |

### Experiments

| Action | Operation | Description |
| --- | --- | --- |
| [Create an Experiment](actions/create-an-experiment.md) | create | Creates a new experiment in Arize AX. |
| [Get an Experiment](actions/get-an-experiment.md) | read | Retrieves an experiment from Arize AX. |
| [List Experiment Runs](actions/list-experiment-runs.md) | read | Retrieves runs for an experiment in Arize AX. |
| [List Experiments](actions/list-experiments.md) | read | Retrieves experiments from Arize AX. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Project](actions/create-a-project.md) | create | Creates a new project in Arize AX. |
| [Get a Project](actions/get-a-project.md) | read | Retrieves a project from Arize AX. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Arize AX. |

### Scorecards

| Action | Operation | Description |
| --- | --- | --- |
| [Create Evaluator](actions/create-evaluator.md) | create | Creates a new evaluator in Arize AX. |
| [Create Evaluator Version](actions/create-evaluator-version.md) | create | Creates a new evaluator version in Arize AX. |
| [Get Evaluator](actions/get-evaluator.md) | read | Retrieves an evaluator from Arize AX. |
| [Get Evaluator Version](actions/get-evaluator-version.md) | read | Retrieves an evaluator version from Arize AX. |
| [List Evaluator Versions](actions/list-evaluator-versions.md) | read | Retrieves versions for an evaluator in Arize AX. |
| [List Evaluators](actions/list-evaluators.md) | read | Retrieves evaluators from Arize AX. |
| [Update Evaluator](actions/update-evaluator.md) | update | Updates an evaluator in Arize AX. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Prompt](actions/create-a-prompt.md) | create | Creates a new prompt in Arize AX. |
| [Create a Prompt Version](actions/create-a-prompt-version.md) | create | Creates a new prompt version in Arize AX. |
| [Get a Prompt](actions/get-a-prompt.md) | read | Retrieves a prompt from Arize AX. |
| [Get a Prompt Version](actions/get-a-prompt-version.md) | read | Retrieves a prompt version from Arize AX. |
| [List Prompt Versions](actions/list-prompt-versions.md) | read | Retrieves versions for a prompt in Arize AX. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompts from Arize AX. |
| [Update a Prompt](actions/update-a-prompt.md) | update | Updates a prompt in Arize AX. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Spans](actions/list-spans.md) | read | Retrieves spans from Arize AX. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Space](actions/get-a-space.md) | read | Retrieves a space from Arize AX. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from Arize AX. |

