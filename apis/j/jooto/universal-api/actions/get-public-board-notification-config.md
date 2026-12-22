# Jooto: Get Public Board Notification Config

Retrieves notification settings for a public Jooto board.

```
POST https://connect.mindcloud.co/v2/universal/apps/jooto/actions/get-public-board-notification-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jooto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jooto/actions/get-public-board-notification-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jooto/actions/get-public-board-notification-config/run', {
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
      "enabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | boolean | Whether the board notification configuration is enabled. |

## Native endpoint

Through the native Jooto API, this operation is `GET /api/public/v1/boards/:id/notification_config` (base URL `https://app.jooto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-board-notification-config.md) for the provider-specific parameters and requirements.

