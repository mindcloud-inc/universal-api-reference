# <img src="https://images.mindcloud.co/apps/icons/swagger-converter_1777645241694.png" alt="Swagger Converter logo" width="28" height="28"> Swagger Converter: Universal API

Convert Swagger definitions to OpenAPI 3.0

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/swaggerConverter/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://converter.swagger.io/
- **Vendor API docs:** https://converter.swagger.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Convert Definition by URL](actions/convert-definition-by-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://petstore.swagger.io/v2/swagger.json"
  }
}'
```

## Actions (2)

### Openapi Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Definition by Content](actions/convert-definition-by-content.md) | create | Creates a converted OpenAPI document in Swagger Converter from input content. |
| [Convert Definition by URL](actions/convert-definition-by-url.md) | read | Retrieves a converted OpenAPI document from Swagger Converter by source URL. |

