# Teletype App: List Messages

Retrieves all messages from Teletype App.

```
POST https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/list-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teletype App `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/list-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "createdAt": {},
      "dialogId": "string",
      "id": "string",
      "isItClient": true,
      "provider": 1,
      "seen": true,
      "sentAt": {},
      "sessionId": "string",
      "status": 1,
      "text": "string",
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | object |  |
| `dialogId` | string |  |
| `id` | string |  |
| `isItClient` | boolean |  |
| `provider` | number |  |
| `seen` | boolean |  |
| `sentAt` | object |  |
| `sessionId` | string |  |
| `status` | number |  |
| `text` | string |  |
| `type` | number |  |

## Native endpoint

Through the native Teletype App API, this operation is `GET /messages` (base URL `https://api.teletype.app/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-messages.md) for the provider-specific parameters and requirements.

