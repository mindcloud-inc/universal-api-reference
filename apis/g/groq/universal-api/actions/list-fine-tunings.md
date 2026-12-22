# Groq: List Fine Tunings

Retrieves fine-tuning jobs from Groq.

```
POST https://connect.mindcloud.co/v2/universal/apps/groq/actions/list-fine-tunings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Groq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/groq/actions/list-fine-tunings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/groq/actions/list-fine-tunings/run', {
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
      "baseModel": "string",
      "createdAt": 1,
      "fineTunedModel": "string",
      "id": "string",
      "inputFileId": "string",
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
| `baseModel` | string |  |
| `createdAt` | number |  |
| `fineTunedModel` | string |  |
| `id` | string |  |
| `inputFileId` | string |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Groq API, this operation is `GET /v1/fine_tunings` (base URL `https://api.groq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fine-tunings.md) for the provider-specific parameters and requirements.

