# <img src="https://images.mindcloud.co/apps/icons/image-router-icon_1775855699007.png" alt="ImageRouter logo" width="28" height="28"> ImageRouter: Universal API

Generate images and videos with ImageRouter models

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/imageRouter/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://imagerouter.io
- **Vendor API docs:** https://docs.imagerouter.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read |  |

### Credit Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Usage By API Key](actions/get-credit-usage-by-api-key.md) | read |  |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read |  |
| [List Models](actions/list-models.md) | read |  |

