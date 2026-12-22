# Pushpad: Get Notification

Retrieves a Pushpad notification and its stats.

```
POST https://connect.mindcloud.co/v2/universal/apps/pushpad/actions/get-notification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pushpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushpad/actions/get-notification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "notificationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushpad/actions/get-notification/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "notificationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `notificationId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        "string"
      ],
      "badgeUrl": "https://example.com",
      "body": "string",
      "createdAt": "string",
      "customData": "string",
      "customMetrics": [
        "string"
      ],
      "iconUrl": "https://example.com",
      "id": 1,
      "projectId": 1,
      "requireInteraction": true,
      "scheduled": true,
      "sendAt": "string",
      "silent": true,
      "starred": true,
      "tags": [
        "string"
      ],
      "targetUrl": "https://example.com",
      "title": "string",
      "ttl": 1,
      "uids": [
        "string"
      ],
      "urgent": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array |  |
| `badgeUrl` | string |  |
| `body` | string |  |
| `createdAt` | string |  |
| `customData` | string |  |
| `customMetrics` | array |  |
| `iconUrl` | string |  |
| `id` | number |  |
| `projectId` | number |  |
| `requireInteraction` | boolean |  |
| `scheduled` | boolean |  |
| `sendAt` | string |  |
| `silent` | boolean |  |
| `starred` | boolean |  |
| `tags` | array<string> |  |
| `targetUrl` | string |  |
| `title` | string |  |
| `ttl` | number |  |
| `uids` | array<string> |  |
| `urgent` | boolean |  |

## Native endpoint

Through the native Pushpad API, this operation is `GET /notifications/:notification_id` (base URL `https://pushpad.xyz/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notification.md) for the provider-specific parameters and requirements.

