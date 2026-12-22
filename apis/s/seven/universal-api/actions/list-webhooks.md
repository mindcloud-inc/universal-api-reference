# Seven: List Webhooks

Retrieves webhooks from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-webhooks/run', {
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
      "code": "string",
      "hooks": {
        "created": "2026-05-07T12:00:00.000Z",
        "enabled": true,
        "event_filter": "string",
        "event_type": "string",
        "headers": "string",
        "id": "string",
        "request_method": "string",
        "target_url": "https://example.com"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `hooks` | array<object> |  |
| `hooks.created` | date |  |
| `hooks.enabled` | boolean |  |
| `hooks.event_filter` | string |  |
| `hooks.event_type` | string |  |
| `hooks.headers` | string |  |
| `hooks.id` | string |  |
| `hooks.request_method` | string |  |
| `hooks.target_url` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Seven API, this operation is `GET /hooks` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

