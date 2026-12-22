# <img src="https://images.mindcloud.co/apps/icons/e-junkie_1774466233124.png" alt="E-junkie logo" width="28" height="28"> E-junkie: Universal API

Access the documented E-junkie Products API to read seller product catalog data from a connected account.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eJunkie/latest
- **Category:** Commerce
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.e-junkie.com
- **Vendor API docs:** https://www.e-junkie.com/wiki/help-products-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eJunkie/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves product details from an E-junkie catalog. |

