# Hedy: Get Session Details

Retrieves a session from Hedy.

```
POST https://connect.mindcloud.co/v2/universal/apps/hedy/actions/get-session-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hedy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hedy/actions/get-session-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hedy/actions/get-session-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | yes | Unique identifier of the session. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cleanedAt": "2026-05-07T12:00:00.000Z",
      "cleanedTranscript": "string",
      "conversations": "string",
      "duration": 1,
      "endTime": "2026-05-07T12:00:00.000Z",
      "highlights": [
        {}
      ],
      "meetingMinutes": "string",
      "recap": "string",
      "sessionId": "string",
      "startTime": "2026-05-07T12:00:00.000Z",
      "title": "string",
      "transcript": "string",
      "userTodos": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cleanedAt` | date |  |
| `cleanedTranscript` | string |  |
| `conversations` | string |  |
| `duration` | number |  |
| `endTime` | date |  |
| `highlights` | array<object> |  |
| `meetingMinutes` | string |  |
| `recap` | string |  |
| `sessionId` | string |  |
| `startTime` | date |  |
| `title` | string |  |
| `transcript` | string |  |
| `userTodos` | array<object> |  |

## Native endpoint

Through the native Hedy API, this operation is `GET https://api.hedy.bot/sessions/:sessionId` (base URL `https://api.hedy.bot`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session-details.md) for the provider-specific parameters and requirements.

