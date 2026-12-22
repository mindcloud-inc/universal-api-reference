# Element: Set Typing Indicator

Updates a room's typing indicator in Element.

```
POST https://connect.mindcloud.co/v2/universal/apps/element/actions/set-typing-indicator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Element `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/element/actions/set-typing-indicator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "string",
    "userId": "string",
    "typing": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/element/actions/set-typing-indicator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "string",
      "userId": "string",
      "typing": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | string | yes | Room ID to update. |
| `userId` | string | yes | Matrix user ID whose typing state should be updated. |
| `typing` | boolean | yes | Whether the user is currently typing. |
| `timeout` | number | no | Optional timeout in milliseconds for the typing notice. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Element API returns.

## Native endpoint

Through the native Element API, this operation is `PUT /_matrix/client/v3/rooms/:roomId/typing/:userId` (base URL `{{credentials.homeserverUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-typing-indicator.md) for the provider-specific parameters and requirements.

