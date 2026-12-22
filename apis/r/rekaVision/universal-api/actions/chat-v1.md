# Reka Vision: Chat (V1)

Retrieves video QA responses from Reka Vision.

```
POST https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/chat-v1/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reka Vision `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/chat-v1/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/chat-v1/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | string | yes |  |
| `messages[]` | array<object> | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | no |  |
| `stream` | boolean | no |  |
| `applyTemporalPrefiltering` | boolean | no |  |
| `includeDemoVideos` | boolean | no |  |
| `useMapReduceSummarization` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chatResponse": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatResponse` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Reka Vision API, this operation is `POST /v1/qa/chat` (base URL `https://vision-agent.api.reka.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/chat-v1.md) for the provider-specific parameters and requirements.

