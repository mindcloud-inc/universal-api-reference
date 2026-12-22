# Speak Ai: Get Media Status

Retrieves media status details from Speak Ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-media-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speak Ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-media-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-media-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaId` | string | yes | Speak Ai media identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aws": {
        "isArchived": true
      },
      "companyId": "string",
      "count": {
        "characterCount": 1,
        "characterCountWithoutSpace": 1,
        "wordCount": 1
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "downloadUrl": "https://example.com",
      "duration": {
        "end": "string",
        "inSecond": 1,
        "start": "string"
      },
      "folderId": "string",
      "isFavorite": true,
      "mediaId": "string",
      "mediaType": "string",
      "mediaUrl": "https://example.com",
      "name": "Ava Chen",
      "originalCreatedAt": "2026-05-07T12:00:00.000Z",
      "processingProgress": "string",
      "publishedUrl": "https://example.com",
      "remark": "string",
      "sourceLanguage": "string",
      "sourceUrl": "https://example.com",
      "state": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uploadType": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aws.isArchived` | boolean |  |
| `companyId` | string |  |
| `count.characterCount` | number |  |
| `count.characterCountWithoutSpace` | number |  |
| `count.wordCount` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `downloadUrl` | string |  |
| `duration.end` | string |  |
| `duration.inSecond` | number |  |
| `duration.start` | string |  |
| `folderId` | string |  |
| `isFavorite` | boolean |  |
| `mediaId` | string |  |
| `mediaType` | string |  |
| `mediaUrl` | string |  |
| `name` | string |  |
| `originalCreatedAt` | date |  |
| `processingProgress` | string |  |
| `publishedUrl` | string |  |
| `remark` | string |  |
| `sourceLanguage` | string |  |
| `sourceUrl` | string |  |
| `state` | string |  |
| `updatedAt` | date |  |
| `uploadType` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Speak Ai API, this operation is `GET /media/status/:mediaId` (base URL `https://api.speakai.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-media-status.md) for the provider-specific parameters and requirements.

