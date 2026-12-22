# Florm: Get Demo Token

Retrieves a demo access token from Florm.

```
POST https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-demo-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Florm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-demo-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-demo-token/run', {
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
      "accessToken": "string",
      "expiresAccessToken": 1,
      "expiresRefreshToken": 1,
      "refreshToken": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessToken` | string | Demo access token. |
| `expiresAccessToken` | number | Minutes until the demo access token expires. |
| `expiresRefreshToken` | number | Minutes until the demo refresh token expires. |
| `refreshToken` | string | Demo refresh token. |

## Native endpoint

Through the native Florm API, this operation is `PUT /v1/auth/magic-links/demo` (base URL `https://api.florm.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-demo-token.md) for the provider-specific parameters and requirements.

