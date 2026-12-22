# <img src="https://images.mindcloud.co/apps/icons/big-ml_1775066468875.png" alt="BigML logo" width="28" height="28"> BigML: Universal API

BigML is a machine learning platform for creating datasets, models, and predictions through a REST API and dashboard.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bigML/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bigml.com/
- **Vendor API docs:** https://bigml.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sources](actions/list-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigML/actions/list-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Anomaly

| Action | Operation | Description |
| --- | --- | --- |
| [Get Anomaly](actions/get-anomaly.md) | read | Retrieves an anomaly detector from BigML. |
| [List Anomalies](actions/list-anomalies.md) | read | Retrieves anomaly detectors from BigML. |

### Cluster

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cluster](actions/get-cluster.md) | read | Retrieves a cluster from BigML. |
| [List Clusters](actions/list-clusters.md) | read | Retrieves clusters from BigML. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a dataset in BigML. |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from BigML. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from BigML. |

### Ensemble

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ensemble](actions/get-ensemble.md) | read | Retrieves an ensemble from BigML. |
| [List Ensembles](actions/list-ensembles.md) | read | Retrieves ensembles from BigML. |

### Evaluation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evaluation](actions/get-evaluation.md) | read | Retrieves an evaluation from BigML. |
| [List Evaluations](actions/list-evaluations.md) | read | Retrieves evaluations from BigML. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a model in BigML. |
| [Get Model](actions/get-model.md) | read | Retrieves a model from BigML. |
| [List Models](actions/list-models.md) | read | Retrieves models from BigML. |

### Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prediction](actions/create-prediction.md) | create | Creates a prediction in BigML. |
| [Get Batch Prediction](actions/get-batch-prediction.md) | read | Retrieves a batch prediction from BigML. |
| [Get Prediction](actions/get-prediction.md) | read | Retrieves a prediction from BigML. |
| [List Batch Predictions](actions/list-batch-predictions.md) | read | Retrieves batch predictions from BigML. |
| [List Predictions](actions/list-predictions.md) | read | Retrieves predictions from BigML. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from BigML. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from BigML. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a source in BigML. |
| [Get Source](actions/get-source.md) | read | Retrieves a source from BigML. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from BigML. |

