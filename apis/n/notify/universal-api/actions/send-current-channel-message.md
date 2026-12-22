# Notify: Send Current Channel Message

Creates a new message in the current Notify channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/notify/actions/send-current-channel-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notify/actions/send-current-channel-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notify/actions/send-current-channel-message/run', {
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
| `action` | string | no | Optional URL to open when the notification is clicked. |
| `message` | string | no | The notification text to send. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | The raw response bytes. Notify returns the UTF-8 bytes for `ok` on success. |
| `type` | string | The runtime wrapper type for the raw text response. |

## Native endpoint

Through the native Notify API, this operation is `POST /{{credentials.channelToken}}` (base URL `https://notify.run`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-current-channel-message.md) for the provider-specific parameters and requirements.

