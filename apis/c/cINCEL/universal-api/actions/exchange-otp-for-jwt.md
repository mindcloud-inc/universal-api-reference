# CINCEL: Exchange OTP For JWT



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/exchange-otp-for-jwt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/exchange-otp-for-jwt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/exchange-otp-for-jwt/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CINCEL API returns.

## Native endpoint

Through the native CINCEL API, this operation is `GET /tokens/jwt` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/exchange-otp-for-jwt.md) for the provider-specific parameters and requirements.

