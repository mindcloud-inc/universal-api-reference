# CINCEL: Request OTP



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/request-otp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/request-otp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/request-otp/run', {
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
      "host": "string",
      "isPro": true,
      "message": "string",
      "otpExpiresAt": "2026-05-07T12:00:00.000Z",
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `host` | string | CINCEL host associated with the OTP request. |
| `isPro` | boolean | Whether the account is on a Pro tier. |
| `message` | string | Confirmation that the OTP was emailed. |
| `otpExpiresAt` | date | Timestamp when the OTP expires. |
| `statusCode` | number | HTTP-style status code returned by CINCEL. |

## Native endpoint

Through the native CINCEL API, this operation is `GET /tokens/otp` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/request-otp.md) for the provider-specific parameters and requirements.

