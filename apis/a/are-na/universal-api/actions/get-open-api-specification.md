# Are.na: Get OpenAPI Specification

Retrieves the OpenAPI specification from Are.na.

```
POST https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-open-api-specification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Are.na `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-open-api-specification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-open-api-specification/run', {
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
      "components": {},
      "info": {},
      "openapi": "string",
      "paths": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `components` | object |  |
| `info` | object |  |
| `openapi` | string |  |
| `paths` | object |  |

## Native endpoint

Through the native Are.na API, this operation is `GET openapi.json` (base URL `https://api.are.na/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-open-api-specification.md) for the provider-specific parameters and requirements.

