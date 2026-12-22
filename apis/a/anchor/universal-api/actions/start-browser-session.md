# Anchor: Start Browser Session

Creates a browser session in Anchor.

```
POST https://connect.mindcloud.co/v2/universal/apps/anchor/actions/start-browser-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anchor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anchor/actions/start-browser-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anchor/actions/start-browser-session/run', {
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
      "cdp_url": "https://example.com",
      "id": "string",
      "live_view_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cdp_url` | string |  |
| `id` | string |  |
| `live_view_url` | string |  |

## Native endpoint

Through the native Anchor API, this operation is `POST /v1/sessions` (base URL `https://api.anchorbrowser.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-browser-session.md) for the provider-specific parameters and requirements.

