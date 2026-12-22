# Meetstream AI: List Transcriptions

Retrieves bot transcriptions from Meetstream AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-transcriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meetstream AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-transcriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-transcriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | string | yes | The bot identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": "string",
      "transcriptions": [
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
| `botId` | string | Bot identifier. |
| `transcriptions` | array<object> | Transcription jobs attached to the bot. |

## Native endpoint

Through the native Meetstream AI API, this operation is `GET /bots/:bot_id/transcriptions` (base URL `https://api.meetstream.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transcriptions.md) for the provider-specific parameters and requirements.

