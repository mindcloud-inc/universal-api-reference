# Orq.ai: List Models

Retrieves a list of available models from Orq.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orq.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orqai/actions/list-models/run', {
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
          "created": 1,
          "id": "string",
          "type": "string"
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
| `data[].created` | number |  |
| `data[].id` | string |  |
| `data[].type` | string |  |
| `object` | string |  |

## Native endpoint

Through the native Orq.ai API, this operation is `GET /v2/models` (base URL `https://api.orq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

