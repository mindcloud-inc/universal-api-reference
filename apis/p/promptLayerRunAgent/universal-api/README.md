# <img src="https://images.mindcloud.co/apps/icons/promplaye_1777309577755.png" alt="PromptLayer Run Agent logo" width="28" height="28"> PromptLayer Run Agent: Universal API

Run and manage PromptLayer agents, workflows, and evaluations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/promptLayerRunAgent/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.promptlayer.com/
- **Vendor API docs:** https://docs.promptlayer.com/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/list-agents/run" \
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

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new workflow in PromptLayer. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of workflows from PromptLayer. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing workflow in PromptLayer. |

### Agent Execution Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Execution Results](actions/get-agent-execution-results.md) | read | Retrieves execution results for a PromptLayer workflow. |

### Agent Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Agent](actions/run-agent.md) | create | Runs a PromptLayer workflow. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset Version From File](actions/create-dataset-version-from-file.md) | create | Creates a dataset version in PromptLayer from a file. |
| [Create Dataset Version From Request History](actions/create-dataset-version-from-request-history.md) | create | Creates a dataset version in PromptLayer from request history. |
| [Get Dataset Rows](actions/get-dataset-rows.md) | read | Retrieves rows from a PromptLayer dataset. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves a list of datasets from PromptLayer. |

### Dataset Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset Group](actions/create-dataset-group.md) | create | Creates a new dataset group in PromptLayer. |

### Evaluation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evaluation](actions/get-evaluation.md) | read | Retrieves a PromptLayer evaluation. |
| [Get Evaluation Rows](actions/get-evaluation-rows.md) | read | Retrieves rows from a PromptLayer evaluation. |
| [Get Evaluation Score](actions/get-evaluation-score.md) | read | Retrieves the score for a PromptLayer evaluation. |
| [List Evaluations](actions/list-evaluations.md) | read | Retrieves evaluations from PromptLayer. |
| [Run Full Evaluation](actions/run-full-evaluation.md) | create | Runs a full evaluation in PromptLayer. |

### Evaluation Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Add Column To Evaluation Pipeline](actions/add-column-to-evaluation-pipeline.md) | update | Adds a column to a PromptLayer evaluation pipeline. |
| [Configure Custom Scoring](actions/configure-custom-scoring.md) | update | Updates custom scoring for a PromptLayer evaluation. |
| [Create Evaluation Pipeline](actions/create-evaluation-pipeline.md) | create | Creates a new evaluation pipeline in PromptLayer. |
| [Delete Evaluation Pipeline](actions/delete-evaluation-pipeline.md) | delete | Deletes a PromptLayer evaluation pipeline. |
| [Edit Evaluation Pipeline Column](actions/edit-evaluation-pipeline-column.md) | update | Updates a column in a PromptLayer evaluation pipeline. |
| [Rename Evaluation Pipeline](actions/rename-evaluation-pipeline.md) | update | Renames a PromptLayer evaluation pipeline. |

### Prompt Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prompt Template](actions/get-prompt-template.md) | read | Retrieves a prompt template from PromptLayer. |
| [Get Prompt Template Raw](actions/get-prompt-template-raw.md) | read | Retrieves a raw prompt template from PromptLayer. |
| [List Prompt Templates](actions/list-prompt-templates.md) | read | Retrieves prompt templates from PromptLayer. |
| [Patch Prompt Template Version](actions/patch-prompt-template-version.md) | update | Updates an existing prompt template version in PromptLayer. |
| [Publish Prompt Template](actions/publish-prompt-template.md) | create | Publishes a prompt template in PromptLayer. |

### Prompt Template Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Track Prompt](actions/track-prompt.md) | update | Tracks prompts in PromptLayer. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Track Metadata](actions/track-metadata.md) | update | Tracks metadata in PromptLayer. |
| [Track Score](actions/track-score.md) | update | Tracks scores in PromptLayer. |

### Request Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request](actions/get-request.md) | read | Retrieves a request from PromptLayer. |
| [Log Request](actions/log-request.md) | create | Logs a request in PromptLayer. |
| [Search Request Logs](actions/search-request-logs.md) | read | Finds request logs in PromptLayer. |

### Skill Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Skill Collection](actions/create-skill-collection.md) | create | Creates a new skill collection in PromptLayer. |
| [Get Skill Collection](actions/get-skill-collection.md) | read | Retrieves a PromptLayer skill collection. |
| [List Skill Collections](actions/list-skill-collections.md) | read | Retrieves skill collections from PromptLayer. |
| [Update Skill Collection](actions/update-skill-collection.md) | update | Updates an existing skill collection in PromptLayer. |

### Skill Collection Version

| Action | Operation | Description |
| --- | --- | --- |
| [Save Skill Collection Version](actions/save-skill-collection-version.md) | create | Creates a new PromptLayer skill collection version. |

### Span

| Action | Operation | Description |
| --- | --- | --- |
| [Create Spans Bulk](actions/create-spans-bulk.md) | create | Creates spans in bulk in PromptLayer. |

### Trace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trace](actions/get-trace.md) | read | Retrieves a trace from PromptLayer. |
| [Ingest Traces (OTLP)](actions/ingest-traces-otlp.md) | create | Ingests trace data into PromptLayer using OTLP. |

