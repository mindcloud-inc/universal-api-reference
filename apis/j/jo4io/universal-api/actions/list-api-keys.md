# jo4.io: List API Keys



```
POST https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/list-api-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a jo4.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/list-api-keys/run', {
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
      "createdTime": 1,
      "description": "string",
      "enabled": true,
      "expired": true,
      "expiresAt": 1,
      "id": 1,
      "keyPrefix": "string",
      "lastUsedAt": 1,
      "lastUsedIp": "string",
      "modifiedTime": 1,
      "name": "Ava Chen",
      "scopes": [
        "string"
      ],
      "slug": "string",
      "useCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | number |  |
| `description` | string |  |
| `enabled` | boolean |  |
| `expired` | boolean |  |
| `expiresAt` | number |  |
| `id` | number |  |
| `keyPrefix` | string |  |
| `lastUsedAt` | number |  |
| `lastUsedIp` | string |  |
| `modifiedTime` | number |  |
| `name` | string |  |
| `scopes` | array<string> |  |
| `slug` | string |  |
| `useCount` | number |  |

## Native endpoint

Through the native jo4.io API, this operation is `GET /protected/api-keys` (base URL `https://jo4-api.jo4.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-api-keys.md) for the provider-specific parameters and requirements.

