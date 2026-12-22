# Swagger Converter: Convert Definition by URL

Retrieves a converted OpenAPI document from Swagger Converter by source URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swagger Converter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://petstore.swagger.io/v2/swagger.json"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | A URL to the Swagger/OpenAPI 1.x or 2.x definition to convert. Example: `https://petstore.swagger.io/v2/swagger.json`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Swagger Converter API returns.

## Native endpoint

Through the native Swagger Converter API, this operation is `GET convert` (base URL `https://converter.swagger.io/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-definition-by-url.md) for the provider-specific parameters and requirements.

