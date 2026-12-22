# Veedea: Get Auth Token

Retrieves an auth token from Veedea.

```
POST https://connect.mindcloud.co/v2/universal/apps/veedea/actions/get-auth-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veedea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veedea/actions/get-auth-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veedea/actions/get-auth-token/run', {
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
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "status": 1,
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Account email returned by the authentication endpoint. |
| `id` | string | Veedea account ID returned by the authentication endpoint. |
| `name` | string | Account name returned by the authentication endpoint. |
| `status` | number | HTTP-style status code returned in the Veedea auth payload. |
| `token` | string | Auth token used by subsequent Veedea API requests. |

## Native endpoint

Through the native Veedea API, this operation is `GET /auth` (base URL `https://veedea.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-auth-token.md) for the provider-specific parameters and requirements.

