# Brevo: Get WhatsApp Campaign Config



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-whats-app-campaign-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-whats-app-campaign-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-whats-app-campaign-config/run', {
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
      "businessStatus": "string",
      "phoneNumberNameStatus": "Ava Chen",
      "phoneNumberQuality": "string",
      "sendingLimit": "string",
      "whatsappBusinessAccountID": 1,
      "whatsappBusinessAccountStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessStatus` | string | The business verification status. |
| `phoneNumberNameStatus` | string | The phone number name status. |
| `phoneNumberQuality` | string | The phone number quality. |
| `sendingLimit` | string | The WhatsApp sending tier. |
| `whatsappBusinessAccountID` | number | The WhatsApp business account id. |
| `whatsappBusinessAccountStatus` | string | The WhatsApp business account status. |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/whatsappCampaigns/config` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whats-app-campaign-config.md) for the provider-specific parameters and requirements.

