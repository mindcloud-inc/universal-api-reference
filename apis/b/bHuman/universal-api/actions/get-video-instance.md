# BHuman: Get Video Instance

Retrieves an AI Studio video instance from BHuman.

```
POST https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/get-video-instance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BHuman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/get-video-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/get-video-instance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The BHuman video instance ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "result": [
        {
          "actorId": "string",
          "colorMode": {},
          "createdAt": "2026-05-07T12:00:00.000Z",
          "folderId": "string",
          "greetings": "string",
          "id": "string",
          "industry": 1,
          "mode": 1,
          "name": "Ava Chen",
          "processedVideoId": {},
          "productId": {},
          "textToVideo": true,
          "thumbnail": "string",
          "trainingUrl": {},
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "useCase": "string",
          "userId": "string",
          "variableTimingConfig": {},
          "videoDistanceExecutionName": {},
          "videoDistanceStatus": {},
          "videoId": "string",
          "videoPercentOfFace": {},
          "videosPreviewFlag": {},
          "voiceConfig": {}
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
| `code` | number |  |
| `result[].actorId` | string |  |
| `result[].colorMode` | object |  |
| `result[].createdAt` | date |  |
| `result[].folderId` | string |  |
| `result[].greetings` | string |  |
| `result[].id` | string |  |
| `result[].industry` | number |  |
| `result[].mode` | number |  |
| `result[].name` | string |  |
| `result[].processedVideoId` | object |  |
| `result[].productId` | object |  |
| `result[].textToVideo` | boolean |  |
| `result[].thumbnail` | string |  |
| `result[].trainingUrl` | object |  |
| `result[].updatedAt` | date |  |
| `result[].useCase` | string |  |
| `result[].userId` | string |  |
| `result[].variableTimingConfig` | object |  |
| `result[].videoDistanceExecutionName` | object |  |
| `result[].videoDistanceStatus` | object |  |
| `result[].videoId` | string |  |
| `result[].videoPercentOfFace` | object |  |
| `result[].videosPreviewFlag` | object |  |
| `result[].voiceConfig` | object |  |

## Native endpoint

Through the native BHuman API, this operation is `GET /ai_studio/video_instance` (base URL `https://studio.bhuman.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-instance.md) for the provider-specific parameters and requirements.

