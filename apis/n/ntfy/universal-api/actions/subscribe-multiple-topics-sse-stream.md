# ntfy: Subscribe Multiple Topics SSE Stream

Subscribes to multiple ntfy topics as an SSE stream.

```
POST https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/subscribe-multiple-topics-sse-stream/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ntfy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/subscribe-multiple-topics-sse-stream/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/subscribe-multiple-topics-sse-stream/run', {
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
      "data": "string",
      "event": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | SSE data payload emitted by ntfy. |
| `event` | string | SSE event name emitted by ntfy. |

## Native endpoint

Through the native ntfy API, this operation is `GET /:topics/sse` (base URL `https://ntfy.sh`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/subscribe-multiple-topics-sse-stream.md) for the provider-specific parameters and requirements.

