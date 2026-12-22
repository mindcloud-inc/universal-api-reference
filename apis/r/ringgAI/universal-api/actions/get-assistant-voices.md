# Ringg AI: Get Assistant Voices

Retrieves assistant voices from Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-assistant-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-assistant-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-assistant-voices/run', {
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
| `language` | string | no | Filter voices by language (e.g., 'en-US', 'hi-IN'). Multiple languages can be comma-separated. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "voices": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "gender": "string",
          "id": "string",
          "imageUrl": "https://example.com",
          "languages": [
            "string"
          ],
          "name": "Ava Chen",
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "voicePreviews": {
            "enUs": "string"
          }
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
| `voices` | array<object> |  |
| `voices[].createdAt` | date |  |
| `voices[].gender` | string |  |
| `voices[].id` | string |  |
| `voices[].imageUrl` | string |  |
| `voices[].languages` | array<string> |  |
| `voices[].name` | string |  |
| `voices[].updatedAt` | date |  |
| `voices[].voicePreviews` | object |  |
| `voices[].voicePreviews.enUs` | string |  |

## Native endpoint

Through the native Ringg AI API, this operation is `GET /agent/voices` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-assistant-voices.md) for the provider-specific parameters and requirements.

