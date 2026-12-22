# Whisky Hunter: Get API Schema

Retrieves the Whisky Hunter API schema.

```
POST https://connect.mindcloud.co/v2/universal/apps/whiskyHunter/actions/get-api-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whisky Hunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiskyHunter/actions/get-api-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whiskyHunter/actions/get-api-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "basePath": "string",
      "consumes": [
        "string"
      ],
      "definitions": {},
      "host": "string",
      "info": {},
      "paths": {},
      "produces": [
        "string"
      ],
      "schemes": [
        "string"
      ],
      "security": [
        {}
      ],
      "securityDefinitions": {},
      "swagger": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `basePath` | string | API base path. |
| `consumes` | array<string> | Accepted request content types. |
| `definitions` | object | Schema definitions declared by the API. |
| `host` | string | API host. |
| `info` | object | API title, description, and version metadata. |
| `paths` | object | Documented API endpoint paths and methods. |
| `produces` | array<string> | Response content types. |
| `schemes` | array<string> | Supported URL schemes. |
| `security` | array<object> | Global security metadata from the API schema. |
| `securityDefinitions` | object | Authentication scheme metadata from the API schema. |
| `swagger` | string | Swagger specification version. |

## Native endpoint

Through the native Whisky Hunter API, this operation is `GET /` (base URL `https://whiskyhunter.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-schema.md) for the provider-specific parameters and requirements.

