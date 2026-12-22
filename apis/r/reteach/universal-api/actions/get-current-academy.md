# Reteach: Get Current Academy



```
POST https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-current-academy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reteach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-current-academy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-current-academy/run', {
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
      "baseUrl": "https://example.com",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseUrl` | string | The base URL for the authenticated academy. |
| `id` | string | The authenticated academy identifier. |
| `name` | string | The authenticated academy name. |

## Native endpoint

Through the native Reteach API, this operation is `GET /me` (base URL `https://api.reteach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-academy.md) for the provider-specific parameters and requirements.

