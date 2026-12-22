# Speak Ai: List Recorders

Retrieves recorders from Speak Ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/list-recorders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speak Ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/list-recorders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/list-recorders/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterName` | string | no | Filter recorders by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recorderList": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "folderId": "string",
          "isActive": true,
          "name": "Ava Chen",
          "privacyMode": "string",
          "recorderId": "string",
          "sourceLanguage": "string",
          "token": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recorderList[].createdAt` | date |  |
| `recorderList[].description` | string |  |
| `recorderList[].folderId` | string |  |
| `recorderList[].isActive` | boolean |  |
| `recorderList[].name` | string |  |
| `recorderList[].privacyMode` | string |  |
| `recorderList[].recorderId` | string |  |
| `recorderList[].sourceLanguage` | string |  |
| `recorderList[].token` | string |  |
| `recorderList[].updatedAt` | date |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Speak Ai API, this operation is `GET /recorder` (base URL `https://api.speakai.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recorders.md) for the provider-specific parameters and requirements.

