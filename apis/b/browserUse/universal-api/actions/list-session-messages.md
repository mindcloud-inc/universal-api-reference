# Browser Use: List Session Messages

Retrieves session messages from Browser Use.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/list-session-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browser Use `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/list-session-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/list-session-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | string | no | Return messages after this message ID. |
| `before` | string | no | Return messages before this message ID. |
| `sessionId` | string | yes | Browser Use session ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of messages to return, maximum 100. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "messages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean |  |
| `messages` | array<object> |  |

## Native endpoint

Through the native Browser Use API, this operation is `GET /sessions/:session_id/messages` (base URL `https://api.browser-use.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-session-messages.md) for the provider-specific parameters and requirements.

