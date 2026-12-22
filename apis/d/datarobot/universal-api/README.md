# <img src="https://images.mindcloud.co/apps/icons/datarobotcom_1775842144234.png" alt="Datarobot logo" width="28" height="28"> Datarobot: Universal API

DataRobot is an enterprise AI platform for building, deploying, and managing machine learning and generative AI workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/datarobot/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datarobot.com/
- **Vendor API docs:** https://docs.datarobot.com/en/docs/api/reference/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Deployments](actions/list-deployments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-deployments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (32)

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Use Case](actions/get-use-case.md) | read | Retrieves details for a use case from Datarobot. |
| [List Use Cases](actions/list-use-cases.md) | read | Retrieves a list of use cases from Datarobot. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves details for a dataset from Datarobot. |
| [Get Dataset Version](actions/get-dataset-version.md) | read | Retrieves details for a dataset version from Datarobot. |
| [Get Use Case Dataset](actions/get-use-case-dataset.md) | read | Retrieves dataset details for a use case from Datarobot. |
| [List Dataset Versions](actions/list-dataset-versions.md) | read | Retrieves versions for a dataset from Datarobot. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves a list of datasets from Datarobot. |
| [List Use Case Datasets](actions/list-use-case-datasets.md) | read | Retrieves datasets for a use case from Datarobot. |

### Deployments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves details for a deployment from Datarobot. |
| [Get Deployment Agent Card](actions/get-deployment-agent-card.md) | read | Retrieves the agent card for a deployment from Datarobot. |
| [List Deployment Capabilities](actions/list-deployment-capabilities.md) | read | Retrieves capabilities for a deployment from Datarobot. |
| [List Deployment Challengers](actions/list-deployment-challengers.md) | read | Retrieves challenger models for a deployment from Datarobot. |
| [List Deployment Custom Metrics](actions/list-deployment-custom-metrics.md) | read | Retrieves custom metrics for a deployment from Datarobot. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves a list of deployments from Datarobot. |
| [List Registered Model Deployments](actions/list-registered-model-deployments.md) | read | Retrieves deployments for a registered model from Datarobot. |
| [List Registered Model Version Deployments](actions/list-registered-model-version-deployments.md) | read | Retrieves deployments for a registered model version from Datarobot. |
| [List Use Case Deployments](actions/list-use-case-deployments.md) | read | Retrieves deployments for a use case from Datarobot. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Model](actions/get-custom-model.md) | read | Retrieves details for a custom model from Datarobot. |
| [Get Custom Model Version](actions/get-custom-model-version.md) | read | Retrieves details for a custom model version from Datarobot. |
| [Get Registered Model](actions/get-registered-model.md) | read | Retrieves details for a registered model from Datarobot. |
| [Get Registered Model Version](actions/get-registered-model-version.md) | read | Retrieves details for a registered model version from Datarobot. |
| [List Custom Model Versions](actions/list-custom-model-versions.md) | read | Retrieves versions for a custom model from Datarobot. |
| [List Custom Models](actions/list-custom-models.md) | read | Retrieves a list of custom models from Datarobot. |
| [List Project Models](actions/list-project-models.md) | read | Retrieves models for a project from Datarobot. |
| [List Registered Model Versions](actions/list-registered-model-versions.md) | read | Retrieves versions for a registered model from Datarobot. |
| [List Registered Models](actions/list-registered-models.md) | read | Retrieves a list of registered models from Datarobot. |
| [List Use Case Registered Models](actions/list-use-case-registered-models.md) | read | Retrieves registered models for a use case from Datarobot. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves details for a project from Datarobot. |
| [Get Project Status](actions/get-project-status.md) | read | Retrieves the status of a project from Datarobot. |
| [List Dataset Projects](actions/list-dataset-projects.md) | read | Retrieves projects for a dataset from Datarobot. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Datarobot. |
| [List Use Case Projects](actions/list-use-case-projects.md) | read | Retrieves projects for a use case from Datarobot. |

