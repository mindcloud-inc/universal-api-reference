# Push by Techulus: Send Notification to Device Group



```
POST https://connect.mindcloud.co/v2/universal/apps/pushByTechulus/actions/send-notification-to-device-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Push by Techulus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushByTechulus/actions/send-notification-to-device-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "title": "string",
    "body": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushByTechulus/actions/send-notification-to-device-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "title": "string",
      "body": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | Device group ID. |
| `title` | string | yes | Notification title. |
| `body` | string | yes | Notification body text. |
| `sound` | string | no | Optional notification sound. |
| `channel` | string | no | Optional notification channel. Default: `feed`. |
| `link` | string | no | Optional URL opened by the notification. |
| `image` | string | no | Optional image URL. |
| `timeSensitive` | boolean | no | Deliver immediately on iOS even during Do Not Disturb. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responses": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responses` | array<object> | Provider response collection returned by Push. |
| `success` | boolean | Whether the Push API accepted the device-group notification request. |

## Native endpoint

Through the native Push by Techulus API, this operation is `POST /api/v1/notify/group/:groupId` (base URL `https://push.techulus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-notification-to-device-group.md) for the provider-specific parameters and requirements.

