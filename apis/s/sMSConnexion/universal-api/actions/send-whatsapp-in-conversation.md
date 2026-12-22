# SMS Connexion: Send WhatsApp In Conversation

Sends a WhatsApp reply in SMS Connexion.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/send-whatsapp-in-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/send-whatsapp-in-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/send-whatsapp-in-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
      "cost": 1,
      "countryIso": "string",
      "createdAt": "string",
      "data": {},
      "dlrCallbackUrl": "https://example.com",
      "from": "string",
      "info": {},
      "msgId": "string",
      "parts": 1,
      "phoneNumbersByCountry": {},
      "scheduled": true,
      "status": "string",
      "text": "string",
      "to": "string",
      "totalCost": 1,
      "totalInvalid": 1,
      "totalParts": 1,
      "totalPhoneNumbers": 1,
      "totalValid": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string |  |
| `cost` | number |  |
| `countryIso` | string |  |
| `createdAt` | string |  |
| `data` | object |  |
| `dlrCallbackUrl` | string |  |
| `from` | string |  |
| `info` | object |  |
| `msgId` | string |  |
| `parts` | number |  |
| `phoneNumbersByCountry` | object |  |
| `scheduled` | boolean |  |
| `status` | string |  |
| `text` | string |  |
| `to` | string |  |
| `totalCost` | number |  |
| `totalInvalid` | number |  |
| `totalParts` | number |  |
| `totalPhoneNumbers` | number |  |
| `totalValid` | number |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `POST /conversations/:conversationId/whatsapp` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-whatsapp-in-conversation.md) for the provider-specific parameters and requirements.

