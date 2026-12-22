# Wasi: List Client Types

Retrieves client types from Wasi.

```
POST https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-client-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wasi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-client-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-client-types/run', {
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
      "id_client_type": 1,
      "name": "Ava Chen",
      "nombre": "string",
      "public": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id_client_type` | number | Wasi client type identifier. |
| `name` | string | Client type name. |
| `nombre` | string | Localized client type label from Wasi. |
| `public` | boolean | Whether the client type is public in Wasi. |

## Native endpoint

Through the native Wasi API, this operation is `GET /client-type/all` (base URL `https://api.wasi.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-client-types.md) for the provider-specific parameters and requirements.

