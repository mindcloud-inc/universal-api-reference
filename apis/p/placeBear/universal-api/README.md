# <img src="https://images.mindcloud.co/apps/icons/place-bear_1785362102781.png" alt="PlaceBear logo" width="28" height="28"> PlaceBear: Universal API

Generate public color or grayscale bear placeholder images at requested dimensions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/placeBear/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://placebear.com/
- **Vendor API docs:** https://placebear.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bear Image](actions/get-bear-image.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placeBear/actions/get-bear-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "width": 1,
    "height": 1
  }
}'
```

## Actions (2)

### Bear Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bear Image](actions/get-bear-image.md) | read |  |
| [Get Grayscale Bear Image](actions/get-grayscale-bear-image.md) | read |  |

