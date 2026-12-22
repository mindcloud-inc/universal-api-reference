# Orq.ai: Retrieve Agent

Retrieves an agent from Orq.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/orqai/actions/retrieve-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orq.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/retrieve-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentKey": "agent_test_key"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orqai/actions/retrieve-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentKey": "agent_test_key"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentKey` | string | yes | Agent Key from the Orq.ai path parameter. Example: `agent_test_key`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "description": "string",
      "instructions": "string",
      "key": "string",
      "model": {
        "id": "string"
      },
      "path": "string",
      "role": "string",
      "status": "string",
      "type": "string",
      "updated": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `description` | string |  |
| `instructions` | string |  |
| `key` | string |  |
| `model.id` | string |  |
| `path` | string |  |
| `role` | string |  |
| `status` | string |  |
| `type` | string |  |
| `updated` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Orq.ai API, this operation is `GET /v2/agents/[:agent_key]` (base URL `https://api.orq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-agent.md) for the provider-specific parameters and requirements.

