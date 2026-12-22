# Orq.ai: Create Moderation

Creates a moderation result in Orq.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/orqai/actions/create-moderation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orq.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/create-moderation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orqai/actions/create-moderation/run', {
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
      "id": "string",
      "model": "string",
      "results": [
        {
          "categories": {
            "harassment": true,
            "hate": true,
            "illicit": true,
            "sexual": true,
            "violence": true
          },
          "flagged": true
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `model` | string |  |
| `results[].categories.harassment` | boolean |  |
| `results[].categories.hate` | boolean |  |
| `results[].categories.illicit` | boolean |  |
| `results[].categories.sexual` | boolean |  |
| `results[].categories.violence` | boolean |  |
| `results[].flagged` | boolean |  |

## Native endpoint

Through the native Orq.ai API, this operation is `POST /v2/router/moderations` (base URL `https://api.orq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-moderation.md) for the provider-specific parameters and requirements.

