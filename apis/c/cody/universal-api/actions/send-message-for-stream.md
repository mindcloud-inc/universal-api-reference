# Cody: Send Message for Stream



```
POST https://connect.mindcloud.co/v2/universal/apps/cody/actions/send-message-for-stream/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cody `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cody/actions/send-message-for-stream/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cody/actions/send-message-for-stream/run', {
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
| `content` | string | no | Message content, up to 2000 characters. |
| `conversationId` | string | no | Id of the conversation to send the message to. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `redirect` | boolean | no | When true, Cody redirects to the SSE stream URL instead of returning it in JSON. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "streamUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `streamUrl` | string | Stream endpoint URL returned when redirect is false. |

## Native endpoint

Through the native Cody API, this operation is `POST /messages/stream` (base URL `https://getcody.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-message-for-stream.md) for the provider-specific parameters and requirements.

