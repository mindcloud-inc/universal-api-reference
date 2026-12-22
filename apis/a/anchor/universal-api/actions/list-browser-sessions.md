# Anchor: List Browser Sessions

Retrieves browser sessions from Anchor.

```
POST https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-browser-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anchor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-browser-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-browser-sessions/run', {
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
      "page": 1,
      "sessions": [
        {
          "created_at": "string",
          "headless": true,
          "id": "string",
          "recording": true,
          "status": "string"
        }
      ],
      "total": 1,
      "total_pages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | number |  |
| `sessions[].created_at` | string |  |
| `sessions[].headless` | boolean |  |
| `sessions[].id` | string |  |
| `sessions[].recording` | boolean |  |
| `sessions[].status` | string |  |
| `total` | number |  |
| `total_pages` | number |  |

## Native endpoint

Through the native Anchor API, this operation is `GET /v1/sessions` (base URL `https://api.anchorbrowser.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-browser-sessions.md) for the provider-specific parameters and requirements.

