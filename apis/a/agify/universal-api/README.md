# <img src="https://images.mindcloud.co/apps/icons/agify_1785426332416.png" alt="Agify logo" width="28" height="28"> Agify: Universal API

Predict a statistical age estimate from a first or full name, optionally scoped to a country.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agify/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://agify.io/
- **Vendor API docs:** https://agify.io/documentation/api/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Predict Age](actions/predict-age.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agify/actions/predict-age/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

## Actions (2)

### Age Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [Predict Age](actions/predict-age.md) | read |  |

### Age Predictions

| Action | Operation | Description |
| --- | --- | --- |
| [Predict Ages](actions/predict-ages.md) | read |  |

