# Glam AI: Get Filters

Retrieves available filters from Glam AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/glamAI/actions/get-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Glam AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/glamAI/actions/get-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/glamAI/actions/get-filters/run', {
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
      "example_image": "string",
      "example_video": "string",
      "filter_id": "string",
      "generation_price": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `example_image` | string | Example image URL or token. |
| `example_video` | string | Example video URL or token. |
| `filter_id` | string | Unique filter identifier. |
| `generation_price` | number | Generation credit cost. |
| `name` | string | Filter name to pass to Create Generation. |

## Native endpoint

Through the native Glam AI API, this operation is `GET /filters` (base URL `https://api.glam.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-filters.md) for the provider-specific parameters and requirements.

