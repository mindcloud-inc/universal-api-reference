# Segmind: Download Fine-Tuned Model File



```
POST https://connect.mindcloud.co/v2/universal/apps/segmind/actions/download-fine-tuned-model-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Segmind `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/segmind/actions/download-fine-tuned-model-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/segmind/actions/download-fine-tuned-model-file/run', {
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
      "expiresAt": "string",
      "fileUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expiresAt` | string |  |
| `fileUrl` | string |  |

## Native endpoint

Through the native Segmind API, this operation is `GET /finetune/request/file/download` (base URL `https://api.segmind.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-fine-tuned-model-file.md) for the provider-specific parameters and requirements.

