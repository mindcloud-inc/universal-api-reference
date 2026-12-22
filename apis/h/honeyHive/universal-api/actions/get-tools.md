# HoneyHive: Get Tools

Retrieves a list of tools from HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-tools/run', {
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
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "parameters": {},
      "task": "string",
      "toolType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `parameters` | object |  |
| `task` | string |  |
| `toolType` | string |  |

## Native endpoint

Through the native HoneyHive API, this operation is `GET /tools` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tools.md) for the provider-specific parameters and requirements.

