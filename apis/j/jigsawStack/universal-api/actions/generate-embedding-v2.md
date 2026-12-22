# JigsawStack: Generate Embedding v2



```
POST https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/generate-embedding-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JigsawStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/generate-embedding-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/generate-embedding-v2/run', {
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
      "_usage": {},
      "chunks": [
        "string"
      ],
      "embeddings": [
        [
          "string"
        ]
      ],
      "log_id": "string",
      "speaker_embeddings": [
        [
          "string"
        ]
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_usage` | object |  |
| `chunks` | array<string> |  |
| `embeddings` | array<array> |  |
| `log_id` | string |  |
| `speaker_embeddings` | array<array> |  |
| `success` | boolean |  |

## Native endpoint

Through the native JigsawStack API, this operation is `POST /v2/embedding` (base URL `https://api.jigsawstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-embedding-v2.md) for the provider-specific parameters and requirements.

