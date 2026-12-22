# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-13-as-14_1776106008698.png" alt="SurveyCTO logo" width="28" height="28"> SurveyCTO: Universal API

Collect, manage, and export survey and field data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/surveyCTO/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.surveycto.com
- **Vendor API docs:** https://developer.surveycto.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Datasets](actions/list-datasets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveyCTO/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (1)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasets](actions/list-datasets.md) | read | Retrieves all available datasets from SurveyCTO. |

