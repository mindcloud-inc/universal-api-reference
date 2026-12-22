# openpm: Get Package OpenAPI Spec



```
POST https://connect.mindcloud.co/v2/universal/apps/openpm/actions/get-package-openapi-spec/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a openpm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openpm/actions/get-package-openapi-spec/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openpm/actions/get-package-openapi-spec/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | string | yes | Package ID. |
| `format` | list | no | OpenAPI spec format. Supported values are json and yaml. One of: `0`, `1`. Default: `json`. |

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
| `components` | object | OpenAPI components object. |
| `info` | object | OpenAPI info object. |
| `openapi` | string | OpenAPI version string. |
| `paths` | object | OpenAPI paths object. |

## Native endpoint

Through the native openpm API, this operation is `GET /packages/:packageId/openapi` (base URL `https://openpm.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package-openapi-spec.md) for the provider-specific parameters and requirements.

