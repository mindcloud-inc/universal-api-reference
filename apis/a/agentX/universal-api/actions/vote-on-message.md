# AgentX: Vote On Message

Updates a message vote in AgentX.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentX/actions/vote-on-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AgentX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentX/actions/vote-on-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentX/actions/vote-on-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | Message Id |
| `conversationId` | string | no | Unique identifier for the conversation |
| `messageIdBody` | string | no | Unique identifier for the message within the conversation |
| `agentId` | string | no | Unique identifier for the agent handling the conversation |
| `traceId` | string | no | Trace identifier for tracking the conversation flow |
| `vote` | number | no | Vote value, for example 1 positive, 0 neutral, -1 negative |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AgentX API returns.

## Native endpoint

Through the native AgentX API, this operation is `PUT /vote/message/:id` (base URL `https://api.agentx.so/api/v1/access`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/vote-on-message.md) for the provider-specific parameters and requirements.

