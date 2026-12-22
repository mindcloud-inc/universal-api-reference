# WhatsScale: Check WhatsApp Number

Checks whether a phone number uses WhatsApp via WhatsScale.

```
POST https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/check-whats-app-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhatsScale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/check-whats-app-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone": "string",
    "session": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/check-whats-app-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phone": "string",
      "session": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone` | string | yes | Phone number to check. |
| `session` | string | yes | Session name from /api/sessions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chatId": "string",
      "numberExists": true,
      "phone": "string",
      "phoneFormatted": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatId` | string |  |
| `numberExists` | boolean |  |
| `phone` | string |  |
| `phoneFormatted` | string |  |

## Native endpoint

Through the native WhatsScale API, this operation is `POST /api/checkWhatsapp` (base URL `https://proxy.whatsscale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-whats-app-number.md) for the provider-specific parameters and requirements.

