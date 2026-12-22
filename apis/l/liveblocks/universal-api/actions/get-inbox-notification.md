# Liveblocks: Get Inbox Notification

Retrieves an inbox notification from Liveblocks.

```
POST https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-inbox-notification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Liveblocks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-inbox-notification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-inbox-notification/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | no | ID of the user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activityData": {},
      "id": "string",
      "kind": "string",
      "notifiedAt": "string",
      "readAt": "string",
      "roomId": "string",
      "subjectId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityData` | object |  |
| `id` | string |  |
| `kind` | string |  |
| `notifiedAt` | string |  |
| `readAt` | string |  |
| `roomId` | string |  |
| `subjectId` | string |  |

## Native endpoint

Through the native Liveblocks API, this operation is `GET /users/:userId/inbox-notifications/:inboxNotificationId` (base URL `https://api.liveblocks.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inbox-notification.md) for the provider-specific parameters and requirements.

