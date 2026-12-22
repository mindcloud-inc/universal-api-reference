# Orq.ai: List Agents

Retrieves a list of agents from Orq.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-agents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orq.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-agents/run', {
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
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].created` | string |  |
| `data[].description` | string |  |
| `data[].instructions` | string |  |
| `data[].key` | string |  |
| `data[].model.id` | string |  |
| `data[].path` | string |  |
| `data[].role` | string |  |
| `data[].status` | string |  |
| `data[].type` | string |  |
| `data[].updated` | string |  |
| `data[].version` | string |  |
| `object` | string |  |

## Native endpoint

Through the native Orq.ai API, this operation is `GET /v2/agents` (base URL `https://api.orq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agents.md) for the provider-specific parameters and requirements.

