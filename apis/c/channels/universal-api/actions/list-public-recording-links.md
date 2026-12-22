# Channels: List Public Recording Links

Retrieves public recording links from Channels.

```
POST https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-public-recording-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-public-recording-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-public-recording-links/run', {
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
      "": [
        {
          "callId": 1,
          "link": "https://example.com"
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
| `[].callId` | number |  |
| `[].link` | string |  |

## Native endpoint

Through the native Channels API, this operation is `GET /api/v1/recordings` (base URL `https://api.channels.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-recording-links.md) for the provider-specific parameters and requirements.

