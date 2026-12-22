# CometAPI: xAI Get Video Result

Retrieves an xAI video result from CometAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cometAPI/actions/xai-get-video-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CometAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cometAPI/actions/xai-get-video-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cometAPI/actions/xai-get-video-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | xAI request identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "request_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `request_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native CometAPI API, this operation is `GET /grok/v1/videos/:request_id` (base URL `https://api.cometapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/xai-get-video-result.md) for the provider-specific parameters and requirements.

