# Hedy: List Session Highlights

Retrieves highlights for a Hedy session.

```
POST https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-session-highlights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hedy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-session-highlights/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-session-highlights/run', {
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
| `format` | string | no | Set to zapier to receive a flat array response suitable for Zapier triggers. |
| `sessionId` | string | yes | Unique identifier of the session. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiInsight": "string",
      "cleanedQuote": "string",
      "id": "string",
      "mainIdea": "string",
      "rawQuote": "string",
      "sessionId": "string",
      "timeIndex": 1,
      "timestamp": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiInsight` | string |  |
| `cleanedQuote` | string |  |
| `id` | string |  |
| `mainIdea` | string |  |
| `rawQuote` | string |  |
| `sessionId` | string |  |
| `timeIndex` | number |  |
| `timestamp` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Hedy API, this operation is `GET https://api.hedy.bot/sessions/:sessionId/highlights` (base URL `https://api.hedy.bot`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-session-highlights.md) for the provider-specific parameters and requirements.

