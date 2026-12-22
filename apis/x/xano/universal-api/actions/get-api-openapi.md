# Xano: Get API OpenAPI

Retrieves an OpenAPI specification for a Xano API endpoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/xano/actions/get-api-openapi/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xano `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xano/actions/get-api-openapi/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "api_id": 1,
    "apigroup_id": 1,
    "workspace_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xano/actions/get-api-openapi/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "api_id": 1,
      "apigroup_id": 1,
      "workspace_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `api_id` | number | yes | The Xano API ID. |
| `apigroup_id` | number | yes | The Xano API group ID. |
| `workspace_id` | number | yes | The Xano workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "info": {
        "description": "string",
        "title": "string",
        "version": "string"
      },
      "openapi": "string",
      "servers": [
        {
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `info.description` | string |  |
| `info.title` | string |  |
| `info.version` | string |  |
| `openapi` | string |  |
| `servers[].url` | string |  |

## Native endpoint

Through the native Xano API, this operation is `GET /api%3Ameta/workspace/:workspace_id/apigroup/:apigroup_id/api/:api_id/openapi` (base URL `https://x8ki-letl-twmt.n7.xano.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-openapi.md) for the provider-specific parameters and requirements.

