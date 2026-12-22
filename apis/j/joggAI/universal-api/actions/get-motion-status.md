# JoggAI: Get Motion Status



```
POST https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-motion-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JoggAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-motion-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "motionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-motion-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "motionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `motionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarId": 1,
      "errorMsg": "string",
      "motionId": "string",
      "motionPreviewUrl": "https://example.com",
      "name": "Ava Chen",
      "status": "string",
      "voiceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarId` | number | Animated avatar ID |
| `errorMsg` | string | Provider error message |
| `motionId` | string | Motion request ID |
| `motionPreviewUrl` | string | Motion preview URL |
| `name` | string | Avatar name |
| `status` | string | Motion status |
| `voiceId` | string | Voice ID |

## Native endpoint

Through the native JoggAI API, this operation is `GET /v2/photo_avatar` (base URL `https://api.jogg.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-motion-status.md) for the provider-specific parameters and requirements.

