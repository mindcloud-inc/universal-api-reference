# Agenthost.ai: List Available Plans

Retrieves available subscription plans from Agenthost.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/list-available-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agenthost.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/list-available-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agenthostai/actions/list-available-plans/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "plans": [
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
| `plans` | array<object> | Available plans returned by Agenthost. |

## Native endpoint

Through the native Agenthost.ai API, this operation is `GET /api/openai/available_plans` (base URL `https://api.agenthost.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-plans.md) for the provider-specific parameters and requirements.

