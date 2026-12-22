# SMS Connexion: Get OTP Status

Retrieves an OTP status from SMS Connexion.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-otp-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-otp-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "otpId": "7e8c4d09-0ab2-4676-9d03-62460c3f92cc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-otp-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "otpId": "7e8c4d09-0ab2-4676-9d03-62460c3f92cc"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `otpId` | string | yes | OTP UUID returned by Create OTP. Example: `7e8c4d09-0ab2-4676-9d03-62460c3f92cc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attempts": 1,
      "cost": 1,
      "countryIso": "string",
      "dateCreated": "string",
      "dateExpires": "string",
      "maxAttempts": 1,
      "otpId": "string",
      "parts": 1,
      "phoneNumber": "string",
      "status": "string",
      "trackId": "string",
      "ttl": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attempts` | number |  |
| `cost` | number |  |
| `countryIso` | string |  |
| `dateCreated` | string |  |
| `dateExpires` | string |  |
| `maxAttempts` | number |  |
| `otpId` | string |  |
| `parts` | number |  |
| `phoneNumber` | string |  |
| `status` | string |  |
| `trackId` | string |  |
| `ttl` | number |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /otp/:otpId` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-otp-status.md) for the provider-specific parameters and requirements.

