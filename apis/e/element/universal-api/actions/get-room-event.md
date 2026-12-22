# Element: Get Room Event

Retrieves a room event from Element.

```
POST https://connect.mindcloud.co/v2/universal/apps/element/actions/get-room-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Element `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/element/actions/get-room-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "string",
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/element/actions/get-room-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "string",
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | string | yes | Room ID to inspect. |
| `eventId` | string | yes | Event ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "age": 1,
      "content": {},
      "event_id": "string",
      "origin_server_ts": 1,
      "room_id": "string",
      "sender": "string",
      "type": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | number |  |
| `content` | object |  |
| `event_id` | string |  |
| `origin_server_ts` | number |  |
| `room_id` | string |  |
| `sender` | string |  |
| `type` | string |  |
| `user_id` | string |  |

## Native endpoint

Through the native Element API, this operation is `GET /_matrix/client/v3/rooms/:roomId/event/:eventId` (base URL `{{credentials.homeserverUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-room-event.md) for the provider-specific parameters and requirements.

