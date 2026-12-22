# <img src="https://images.mindcloud.co/apps/icons/next-brain_1775493651734.png" alt="NextBrain logo" width="28" height="28"> NextBrain: Universal API

Connect NextBrain so you can validate your workspace token and work with the provider's documented app and integration surfaces from MindCloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nextBrain/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nextbrain.ai/
- **Vendor API docs:** https://api.nextbrain.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextBrain/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Import Matrix Data](actions/import-matrix-data.md) | create | Imports matrix data into a NextBrain dataset. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Model](actions/delete-model.md) | delete | Deletes an existing model from NextBrain. |
| [Get Model Accuracy](actions/get-model-accuracy.md) | read | Retrieves model accuracy metrics from NextBrain. |
| [Get Model Status](actions/get-model-status.md) | read | Retrieves a model status from NextBrain. |
| [Get Predict Columns](actions/get-predict-columns.md) | read | Retrieves prediction columns for a NextBrain model. |
| [List Models](actions/list-models.md) | read | Retrieves available model IDs from NextBrain. |
| [Train Model](actions/train-model.md) | update | Starts training a model in NextBrain. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from NextBrain. |

