# Gupshup: Send Authentication Template Message

Sends an authentication template WhatsApp message through Gupshup.

```
POST https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/send-authentication-template-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gupshup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/send-authentication-template-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/send-authentication-template-message/run', {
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
      "messageId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `messageId` | string | Gupshup unique message identifier for the submitted template message. |
| `status` | string | Submission status returned by Gupshup. |

## Native endpoint

Through the native Gupshup API, this operation is `POST /wa/api/v1/template/msg` (base URL `https://api.gupshup.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-authentication-template-message.md) for the provider-specific parameters and requirements.

