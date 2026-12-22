# Dreamstudio: List Available Engines

Retrieves available generation engines from Dreamstudio.

```
POST https://connect.mindcloud.co/v2/universal/apps/dreamstudio/actions/list-available-engines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dreamstudio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dreamstudio/actions/list-available-engines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dreamstudio/actions/list-available-engines/run', {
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
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Engine description. |
| `id` | string | Engine identifier. |
| `name` | string | Human-readable engine name. |
| `type` | string | Engine output type. |

## Native endpoint

Through the native Dreamstudio API, this operation is `GET /v1/engines/list` (base URL `https://api.stability.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-engines.md) for the provider-specific parameters and requirements.

