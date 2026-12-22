# Letta: Update Agent

Updates an existing agent in Letta.

```
POST https://connect.mindcloud.co/v2/universal/apps/letta/actions/update-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Letta `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/letta/actions/update-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/letta/actions/update-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes | The Letta agent ID. |
| `name` | string | no | Optional updated display name for the agent. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent_type": "string",
      "id": "string",
      "model": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent_type` | string |  |
| `id` | string |  |
| `model` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Letta API, this operation is `PATCH /v1/agents/:agent_id` (base URL `https://api.letta.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-agent.md) for the provider-specific parameters and requirements.

