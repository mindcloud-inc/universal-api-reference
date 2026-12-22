# Svix: Get Attempt

Retrieves a specific delivery attempt from Svix.

```
POST https://connect.mindcloud.co/v2/universal/apps/svix/actions/get-attempt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Svix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/svix/actions/get-attempt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/svix/actions/get-attempt/run', {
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
      "endpointId": "string",
      "id": "string",
      "msg": {},
      "msgId": "string",
      "response": "string",
      "responseDurationMs": 1,
      "responseStatusCode": 1,
      "status": 1,
      "statusText": "string",
      "timestamp": "string",
      "triggerType": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endpointId` | string |  |
| `id` | string |  |
| `msg` | object |  |
| `msgId` | string |  |
| `response` | string |  |
| `responseDurationMs` | number |  |
| `responseStatusCode` | number |  |
| `status` | number |  |
| `statusText` | string |  |
| `timestamp` | string |  |
| `triggerType` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Svix API, this operation is `GET /api/v1/app/{app_id}/msg/{msg_id}/attempt/{attempt_id}` (base URL `https://api.us.svix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-attempt.md) for the provider-specific parameters and requirements.

