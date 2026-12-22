# WebinarGeek: Retrieve Broadcast



```
POST https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/retrieve-broadcast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebinarGeek `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/retrieve-broadcast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcastId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/retrieve-broadcast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcastId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcastId` | number | yes | ID of the broadcast to retrieve |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelled": true,
      "date": 1,
      "hasEnded": true,
      "id": 1,
      "publicReplayLink": "https://example.com",
      "replayAvailable": true,
      "startedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelled` | boolean |  |
| `date` | number |  |
| `hasEnded` | boolean |  |
| `id` | number |  |
| `publicReplayLink` | string |  |
| `replayAvailable` | boolean |  |
| `startedAt` | number |  |

## Native endpoint

Through the native WebinarGeek API, this operation is `GET /broadcasts/:broadcastId` (base URL `https://app.webinargeek.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-broadcast.md) for the provider-specific parameters and requirements.

