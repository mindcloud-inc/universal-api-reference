# WhautoChat: Get Broadcast Logs

Retrieves broadcast logs from WhautoChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/get-broadcast-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhautoChat `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/get-broadcast-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcastId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/get-broadcast-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcastId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcastId` | string | yes | Broadcast unique ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "broadcast": {
        "id": "string",
        "name": "Ava Chen"
      },
      "countryCode": "string",
      "createdAt": "string",
      "error": "string",
      "phone": "string",
      "recepientName": "Ava Chen",
      "reply": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `broadcast.id` | string |  |
| `broadcast.name` | string |  |
| `countryCode` | string |  |
| `createdAt` | string |  |
| `error` | string |  |
| `phone` | string |  |
| `recepientName` | string |  |
| `reply` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native WhautoChat API, this operation is `GET /v1/broadcasts/{broadcastId}/logs` (base URL `https://api.whauto.chat`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-broadcast-logs.md) for the provider-specific parameters and requirements.

