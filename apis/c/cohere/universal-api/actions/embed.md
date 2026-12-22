# Cohere: Embed

Generates embeddings for text or images in Cohere.

```
POST https://connect.mindcloud.co/v2/universal/apps/cohere/actions/embed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cohere `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cohere/actions/embed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cohere/actions/embed/run', {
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
      "embeddings": {},
      "id": "string",
      "images": [
        {}
      ],
      "meta": {},
      "responseType": "string",
      "texts": [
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
| `embeddings` | object |  |
| `id` | string |  |
| `images` | array<object> |  |
| `meta` | object |  |
| `responseType` | string |  |
| `texts` | array<object> |  |

## Native endpoint

Through the native Cohere API, this operation is `POST /v1/embed` (base URL `https://api.cohere.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/embed.md) for the provider-specific parameters and requirements.

