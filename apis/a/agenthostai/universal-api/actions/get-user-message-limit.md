# Agenthost.ai: Get User Message Limit

Retrieves a user's message limit from Agenthost.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/get-user-message-limit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agenthost.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/get-user-message-limit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/get-user-message-limit/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | no | Optional email address to check a specific user's message limit. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "limit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `limit` | string | The number of messages the user can send. |

## Native endpoint

Through the native Agenthost.ai API, this operation is `POST /api/openai/user_message_limit/` (base URL `https://api.agenthost.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-message-limit.md) for the provider-specific parameters and requirements.

