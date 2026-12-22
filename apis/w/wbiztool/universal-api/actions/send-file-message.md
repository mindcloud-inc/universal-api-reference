# Wbiztool: Send File Message

Creates a WhatsApp file message in Wbiztool.

```
POST https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/send-file-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wbiztool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/send-file-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://example.com",
    "message": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/send-file-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileUrl": "https://example.com",
      "message": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone` | string | no | Recipient phone number with or without country code. |
| `groupName` | string | no | WhatsApp group name to message instead of a direct phone number. |
| `countryCode` | string | no | Country code for the recipient phone number. |
| `fileUrl` | string | yes | Public file URL to include with the message. |
| `fileName` | string | no | Optional display name for the attached file. |
| `message` | string | yes | Caption text to send with the file. |
| `webhookUrl` | string | no | Optional webhook URL to receive message events. |
| `expireAfterSeconds` | number | no | Expire the message if it has not been sent before this many seconds. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "msgId": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `msgId` | number |  |
| `status` | number |  |

## Native endpoint

Through the native Wbiztool API, this operation is `POST /send_msg/` (base URL `https://wbiztool.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-file-message.md) for the provider-specific parameters and requirements.

