# Bulldog-WP: Get chat by WID

Retrieves a chat from Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-chat-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-chat-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatWid": "string",
    "deviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-chat-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatWid": "string",
      "deviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatWid` | string | yes | WhatsApp chat ID. |
| `deviceId` | string | yes | WhatsApp number device ID from Bulldog WP. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "kind": "string",
      "lid": "string",
      "name": "Ava Chen",
      "owner": {},
      "prevStatusUpdatedAt": "2026-05-07T12:00:00.000Z",
      "status": 1,
      "statusUpdatedAt": "2026-05-07T12:00:00.000Z",
      "statusUpdatedBy": {},
      "waStatus": "string",
      "wid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date |  |
| `expiresAt` | date |  |
| `kind` | string |  |
| `lid` | string |  |
| `name` | string |  |
| `owner` | object |  |
| `prevStatusUpdatedAt` | date |  |
| `status` | number |  |
| `statusUpdatedAt` | date |  |
| `statusUpdatedBy` | object |  |
| `waStatus` | string |  |
| `wid` | string |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `GET /chat/{deviceId}/chats/{chatWid}` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device-chat-details.md) for the provider-specific parameters and requirements.

