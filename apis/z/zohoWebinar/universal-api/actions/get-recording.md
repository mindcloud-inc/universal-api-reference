# Zoho Webinar: Get Recording

Retrieves recording details from Zoho Webinar.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-recording/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Webinar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-recording/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "{{credentials.organizationId}}",
    "webinarKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-recording/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "{{credentials.organizationId}}",
      "webinarKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Default: `{{credentials.organizationId}}`. |
| `webinarKey` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creatorZuid": 1,
      "downloadUrl": "https://example.com",
      "duration": 1,
      "endTime": "string",
      "endTimeMillis": "string",
      "erecordingId": "string",
      "fileSize": "string",
      "isSummaryGenerated": true,
      "isTranscriptGenerated": true,
      "playUrl": "https://example.com",
      "processingState": "string",
      "resourceName": "Ava Chen",
      "shareOption": 1,
      "shareUrl": "https://example.com",
      "startTime": "string",
      "startTimeMillis": "string",
      "status": "string",
      "summaryDownloadUrl": "https://example.com",
      "transcriptionDownloadUrl": "https://example.com",
      "uploadedTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creatorZuid` | number |  |
| `downloadUrl` | string |  |
| `duration` | number |  |
| `endTime` | string |  |
| `endTimeMillis` | string |  |
| `erecordingId` | string |  |
| `fileSize` | string |  |
| `isSummaryGenerated` | boolean |  |
| `isTranscriptGenerated` | boolean |  |
| `playUrl` | string |  |
| `processingState` | string |  |
| `resourceName` | string |  |
| `shareOption` | number |  |
| `shareUrl` | string |  |
| `startTime` | string |  |
| `startTimeMillis` | string |  |
| `status` | string |  |
| `summaryDownloadUrl` | string |  |
| `transcriptionDownloadUrl` | string |  |
| `uploadedTime` | number |  |

## Native endpoint

Through the native Zoho Webinar API, this operation is `GET /api/v2/:organizationId/recordings/:webinarKey.json` (base URL `https://webinar.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recording.md) for the provider-specific parameters and requirements.

