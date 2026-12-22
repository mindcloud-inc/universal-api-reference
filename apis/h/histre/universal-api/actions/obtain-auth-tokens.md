# Histre: Obtain Auth Tokens

Obtains authentication tokens from Histre for API access.

```
POST https://connect.mindcloud.co/v2/universal/apps/histre/actions/obtain-auth-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Histre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/histre/actions/obtain-auth-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/histre/actions/obtain-auth-tokens/run', {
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
      "access": "string",
      "refresh": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access` | string | Short-lived JWT access token returned by Histre login. |
| `refresh` | string | Refresh token returned by Histre login. |

## Native endpoint

Through the native Histre API, this operation is `POST /api/v1/auth_token/` (base URL `https://histre.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/obtain-auth-tokens.md) for the provider-specific parameters and requirements.

