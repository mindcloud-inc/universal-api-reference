# Alltius: Delete User Chat Sessions

Deletes chat sessions for an Alltius user.

```
POST https://connect.mindcloud.co/v2/universal/apps/alltius/actions/delete-user-chat-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alltius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alltius/actions/delete-user-chat-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "customer-123",
    "sessionIds": "session-1,session-2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alltius/actions/delete-user-chat-sessions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "customer-123",
      "sessionIds": "session-1,session-2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Example: `customer-123`. |
| `sessionIds` | object | yes | Provide a JSON array of session IDs. Example: `session-1,session-2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the requested sessions were deleted. |

## Native endpoint

Through the native Alltius API, this operation is `POST /v1/chat/delete_chat_sessions_for_uid` (base URL `https://app.alltius.ai/api/platform`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-user-chat-sessions.md) for the provider-specific parameters and requirements.

