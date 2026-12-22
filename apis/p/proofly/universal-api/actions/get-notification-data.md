# Proofly: Get Notification Data

Retrieves notification data from your Proofly account.

```
POST https://connect.mindcloud.co/v2/universal/apps/proofly/actions/get-notification-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Proofly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proofly/actions/get-notification-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "notificationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proofly/actions/get-notification-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "notificationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `notificationId` | string | yes | The notification ID from Get Campaign. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "date": "2026-05-07T12:00:00.000Z",
      "ip": "string",
      "location": {},
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Notification payload data |
| `date` | date | Event timestamp |
| `ip` | string | Source IP address |
| `location` | object | Source location |
| `type` | string | Notification event type |
| `url` | string | Source URL |

## Native endpoint

Through the native Proofly API, this operation is `GET /data/:notificationId` (base URL `https://proofly.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notification-data.md) for the provider-specific parameters and requirements.

