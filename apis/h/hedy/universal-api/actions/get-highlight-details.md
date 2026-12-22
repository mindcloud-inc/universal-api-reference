# Hedy: Get Highlight Details

Retrieves a highlight from Hedy.

```
POST https://connect.mindcloud.co/v2/universal/apps/hedy/actions/get-highlight-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hedy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hedy/actions/get-highlight-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "highlightId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hedy/actions/get-highlight-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "highlightId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `highlightId` | string | yes | Unique identifier of the highlight. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiInsight": "string",
      "cleanedQuote": "string",
      "highlightId": "string",
      "mainIdea": "string",
      "rawQuote": "string",
      "sessionId": "string",
      "timeIndex": 1,
      "timestamp": "2026-05-07T12:00:00.000Z",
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
| `highlightId` | string |  |
| `mainIdea` | string |  |
| `rawQuote` | string |  |
| `sessionId` | string |  |
| `timeIndex` | number |  |
| `timestamp` | date |  |
| `title` | string |  |

## Native endpoint

Through the native Hedy API, this operation is `GET https://api.hedy.bot/highlights/:highlightId` (base URL `https://api.hedy.bot`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-highlight-details.md) for the provider-specific parameters and requirements.

