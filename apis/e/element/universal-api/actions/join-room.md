# Element: Join Room

Joins a room in Element by ID or alias.

```
POST https://connect.mindcloud.co/v2/universal/apps/element/actions/join-room/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Element `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/element/actions/join-room/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomIdOrAlias": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/element/actions/join-room/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomIdOrAlias": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomIdOrAlias` | string | yes | Room ID or canonical alias to join. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "room_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `room_id` | string |  |

## Native endpoint

Through the native Element API, this operation is `POST /_matrix/client/v3/join/:roomIdOrAlias` (base URL `{{credentials.homeserverUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/join-room.md) for the provider-specific parameters and requirements.

