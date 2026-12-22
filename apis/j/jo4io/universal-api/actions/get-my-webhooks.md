# jo4.io: List My Webhooks



```
POST https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-my-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a jo4.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-my-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-my-webhooks/run', {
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
      "enabled": true,
      "events": "string",
      "failureCount": 1,
      "id": 1,
      "lastError": "string",
      "lastTriggeredAt": 1,
      "modifiedTime": 1,
      "name": "Ava Chen",
      "secret": "string",
      "slug": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | number |  |
| `enabled` | boolean |  |
| `events` | string |  |
| `failureCount` | number |  |
| `id` | number |  |
| `lastError` | string |  |
| `lastTriggeredAt` | number |  |
| `modifiedTime` | number |  |
| `name` | string |  |
| `secret` | string |  |
| `slug` | string |  |
| `url` | string |  |

## Native endpoint

Through the native jo4.io API, this operation is `GET /protected/webhooks` (base URL `https://jo4-api.jo4.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-webhooks.md) for the provider-specific parameters and requirements.

