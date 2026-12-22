# Infobip: Get 2FA Applications



```
POST https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get2fa-applications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infobip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get2fa-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get2fa-applications/run', {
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
      "applicationId": "string",
      "configuration": {
        "allowMultiplePinVerifications": true,
        "pinAttempts": 1,
        "pinTimeToLive": "string",
        "sendPinPerApplicationLimit": "string",
        "sendPinPerPhoneNumberLimit": "string",
        "verifyPinLimit": "string"
      },
      "enabled": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationId` | string |  |
| `configuration` | object |  |
| `configuration.allowMultiplePinVerifications` | boolean |  |
| `configuration.pinAttempts` | number |  |
| `configuration.pinTimeToLive` | string |  |
| `configuration.sendPinPerApplicationLimit` | string |  |
| `configuration.sendPinPerPhoneNumberLimit` | string |  |
| `configuration.verifyPinLimit` | string |  |
| `enabled` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Infobip API, this operation is `GET /2fa/2/applications` (base URL `https://rkpzwe.api.infobip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get2fa-applications.md) for the provider-specific parameters and requirements.

