# ntfy: Subscribe Multiple Topics Raw Stream

Subscribes to multiple ntfy topics as a raw stream.

```
POST https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/subscribe-multiple-topics-raw-stream/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ntfy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/subscribe-multiple-topics-raw-stream/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ntfy/actions/subscribe-multiple-topics-raw-stream/run', {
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Raw message text line returned by the multi-topic raw stream. |

## Native endpoint

Through the native ntfy API, this operation is `GET /:topics/raw` (base URL `https://ntfy.sh`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/subscribe-multiple-topics-raw-stream.md) for the provider-specific parameters and requirements.

