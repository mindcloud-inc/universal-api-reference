# AI/ML API: List Models

Retrieves available model IDs from AI/ML API.

```
POST https://connect.mindcloud.co/v2/universal/apps/aIMLAPI/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AI/ML API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aIMLAPI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aIMLAPI/actions/list-models/run', {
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
      "endpoints": [
        "string"
      ],
      "features": [
        "string"
      ],
      "id": "string",
      "info": {
        "contextLength": 1,
        "description": "string",
        "developer": "string",
        "docsUrl": "https://example.com",
        "maxTokens": 1,
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endpoints[]` | string |  |
| `features[]` | string |  |
| `id` | string |  |
| `info.contextLength` | number |  |
| `info.description` | string |  |
| `info.developer` | string |  |
| `info.docsUrl` | string |  |
| `info.maxTokens` | number |  |
| `info.name` | string |  |
| `info.url` | string |  |
| `type` | string |  |

## Native endpoint

Through the native AI/ML API API, this operation is `GET /models` (base URL `https://api.aimlapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

