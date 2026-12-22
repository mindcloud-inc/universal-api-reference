# <img src="https://images.mindcloud.co/apps/icons/clarifai_1775156826866.png" alt="Clarifai logo" width="28" height="28"> Clarifai: Universal API

Build, deploy, and manage AI models, workflows, and data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clarifai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clarifai.com
- **Vendor API docs:** https://docs.clarifai.com/resources/api-overview/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Public Models](actions/list-public-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-public-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (41)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create App](actions/create-app.md) | create | Creates a new app in Clarifai. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from Clarifai. |

### Concept

| Action | Operation | Description |
| --- | --- | --- |
| [Create Concepts](actions/create-concepts.md) | create | Creates concepts in Clarifai. |
| [List Concepts](actions/list-concepts.md) | read | Retrieves concepts from Clarifai. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a new dataset in Clarifai. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from Clarifai. |

### Dataset Input

| Action | Operation | Description |
| --- | --- | --- |
| [Add Inputs To Dataset](actions/add-inputs-to-dataset.md) | update | Adds inputs to a dataset in Clarifai. |

### Dataset Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset Version](actions/create-dataset-version.md) | create | Creates a dataset version in Clarifai. |
| [List Dataset Versions](actions/list-dataset-versions.md) | read | Retrieves dataset versions from Clarifai. |

### Input

| Action | Operation | Description |
| --- | --- | --- |
| [Get Input By ID](actions/get-input-by-id.md) | read | Retrieves an input from Clarifai. |
| [List Inputs](actions/list-inputs.md) | read | Retrieves inputs from Clarifai. |
| [Upload Inputs](actions/upload-inputs.md) | create | Uploads inputs to an app in Clarifai. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Visual Classifier Model](actions/create-visual-classifier-model.md) | create | Creates a visual classifier model in Clarifai. |
| [List Public Models](actions/list-public-models.md) | read | Retrieves public models from Clarifai. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Model Concepts](actions/list-model-concepts.md) | read | Retrieves model concepts from Clarifai. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotations](actions/create-annotations.md) | create | Creates annotations in Clarifai. |
| [Create Concept Relations](actions/create-concept-relations.md) | create | Creates concept relations in Clarifai. |
| [Create Concepts by User App ID](actions/create-concepts-by-user-app-id.md) | create | Creates concepts in Clarifai. |
| [Create Custom Model](actions/create-custom-model.md) | create | Creates a custom model in Clarifai. |
| [Create Labeling Task](actions/create-labeling-task.md) | create | Creates a labeling task in Clarifai. |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Clarifai. |
| [Delete Annotations](actions/delete-annotations.md) | delete | Deletes existing annotations from Clarifai. |
| [Delete Dataset](actions/delete-dataset.md) | delete | Deletes an existing dataset from Clarifai. |
| [Delete Inputs](actions/delete-inputs.md) | delete | Deletes existing inputs from Clarifai. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes an existing workflow from Clarifai. |
| [Get Labeling Task](actions/get-labeling-task.md) | read | Retrieves a labeling task from Clarifai. |
| [Get Workflow By ID](actions/get-workflow-by-id.md) | read | Retrieves a workflow from Clarifai. |
| [List Annotations](actions/list-annotations.md) | read | Retrieves annotations from Clarifai. |
| [List Concept Relations](actions/list-concept-relations.md) | read | Retrieves concept relations from Clarifai. |
| [List Labeling Tasks](actions/list-labeling-tasks.md) | read | Retrieves labeling tasks from Clarifai. |
| [List Model Versions](actions/list-model-versions.md) | read | Retrieves model versions from Clarifai. |
| [List Models](actions/list-models.md) | read | Retrieves models from Clarifai. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Clarifai. |
| [Search Models](actions/search-models.md) | read | Finds models in Clarifai by model ID or name. |
| [Update Annotations](actions/update-annotations.md) | update | Updates existing annotations in Clarifai. |
| [Update Concept](actions/update-concept.md) | update | Updates an existing concept in Clarifai. |
| [Update Dataset](actions/update-dataset.md) | update | Updates an existing dataset in Clarifai. |
| [Update Dataset Version](actions/update-dataset-version.md) | update | Updates an existing dataset version in Clarifai. |
| [Update Labeling Task](actions/update-labeling-task.md) | update | Updates an existing labeling task in Clarifai. |
| [Update Model Metadata](actions/update-model-metadata.md) | update | Updates existing model metadata in Clarifai. |
| [Update Workflow](actions/update-workflow.md) | update | Updates an existing workflow in Clarifai. |

