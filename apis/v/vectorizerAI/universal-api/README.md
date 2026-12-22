# <img src="https://images.mindcloud.co/apps/icons/images-19_1776186964077.png" alt="Vectorizer AI logo" width="28" height="28"> Vectorizer AI: Universal API

Bitmap vectorization API for tracing images into SVG and other vector formats.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vectorizerAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vectorizer.ai/
- **Vendor API docs:** https://vectorizer.ai/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Account Status](actions/account-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/account-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Account Status](actions/account-status.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete](actions/delete.md) | delete |  |
| [Download](actions/download.md) | read |  |
| [Vectorize](actions/vectorize.md) | create |  |

