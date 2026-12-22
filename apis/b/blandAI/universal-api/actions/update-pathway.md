# Bland AI: Update Pathway

Updates an existing pathway in Bland AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/update-pathway/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bland AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/update-pathway/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/update-pathway/run', {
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
      "edges": [
        {}
      ],
      "nodes": [
        {}
      ],
      "pathway_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `edges` | array<object> |  |
| `nodes` | array<object> |  |
| `pathway_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Bland AI API, this operation is `POST /v1/pathway/{pathway_id}` (base URL `https://api.bland.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pathway.md) for the provider-specific parameters and requirements.

