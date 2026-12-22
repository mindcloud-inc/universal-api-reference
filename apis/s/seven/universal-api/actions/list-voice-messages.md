# Seven: List Voice Messages

Retrieves voice messages from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-voice-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-voice-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-voice-messages/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": "string",
      "error": "string",
      "from": "string",
      "id": "string",
      "price": "string",
      "status": "string",
      "text": "string",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "to": "string",
      "xml": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | string |  |
| `error` | string |  |
| `from` | string |  |
| `id` | string |  |
| `price` | string |  |
| `status` | string |  |
| `text` | string |  |
| `timestamp` | date |  |
| `to` | string |  |
| `xml` | boolean |  |

## Native endpoint

Through the native Seven API, this operation is `GET /journal/voice` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voice-messages.md) for the provider-specific parameters and requirements.

