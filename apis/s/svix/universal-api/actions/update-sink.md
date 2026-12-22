# Svix: Update Sink

Updates a sink in Svix.

```
POST https://connect.mindcloud.co/v2/universal/apps/svix/actions/update-sink/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Svix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/svix/actions/update-sink/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/svix/actions/update-sink/run', {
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
      "batchSize": 1,
      "createdAt": "string",
      "currentIterator": "string",
      "eventTypes": [
        "string"
      ],
      "failureReason": "string",
      "id": "string",
      "maxWaitSecs": 1,
      "metadata": {},
      "nextRetryAt": "string",
      "status": "string",
      "type": "string",
      "uid": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchSize` | number |  |
| `createdAt` | string |  |
| `currentIterator` | string |  |
| `eventTypes` | array<string> |  |
| `failureReason` | string |  |
| `id` | string |  |
| `maxWaitSecs` | number |  |
| `metadata` | object |  |
| `nextRetryAt` | string |  |
| `status` | string |  |
| `type` | string |  |
| `uid` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Svix API, this operation is `PUT /api/v1/stream/{stream_id}/sink/{sink_id}` (base URL `https://api.us.svix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sink.md) for the provider-specific parameters and requirements.

