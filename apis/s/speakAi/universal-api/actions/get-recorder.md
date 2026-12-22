# Speak Ai: Get Recorder

Retrieves recorder details from Speak Ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-recorder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speak Ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-recorder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recorderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-recorder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recorderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recorderId` | string | yes | Speak Ai recorder identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domain": "string",
      "folderId": "string",
      "isActive": true,
      "isAutoAnalyze": true,
      "maxDuration": 1,
      "meta": {
        "client": {
          "email": true,
          "name": true
        },
        "fontFamily": "string",
        "primaryColor": "string",
        "type": {
          "audio": true,
          "screenShare": true,
          "upload": {
            "file": true,
            "multiple": true,
            "text": true,
            "url": true
          },
          "video": true
        }
      },
      "minDuration": 1,
      "name": "Ava Chen",
      "notification": {
        "client": true,
        "upload": true
      },
      "password": "string",
      "privacyMode": "string",
      "recorderId": "string",
      "sourceLanguage": "string",
      "token": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `domain` | string |  |
| `folderId` | string |  |
| `isActive` | boolean |  |
| `isAutoAnalyze` | boolean |  |
| `maxDuration` | number |  |
| `meta.client.email` | boolean |  |
| `meta.client.name` | boolean |  |
| `meta.fontFamily` | string |  |
| `meta.primaryColor` | string |  |
| `meta.type.audio` | boolean |  |
| `meta.type.screenShare` | boolean |  |
| `meta.type.upload.file` | boolean |  |
| `meta.type.upload.multiple` | boolean |  |
| `meta.type.upload.text` | boolean |  |
| `meta.type.upload.url` | boolean |  |
| `meta.type.video` | boolean |  |
| `minDuration` | number |  |
| `name` | string |  |
| `notification.client` | boolean |  |
| `notification.upload` | boolean |  |
| `password` | string |  |
| `privacyMode` | string |  |
| `recorderId` | string |  |
| `sourceLanguage` | string |  |
| `token` | string |  |
| `updatedAt` | date |  |
| `userId` | string |  |

## Native endpoint

Through the native Speak Ai API, this operation is `GET /recorder/:recorderId` (base URL `https://api.speakai.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recorder.md) for the provider-specific parameters and requirements.

