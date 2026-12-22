# Pachca: Get token info



```
POST https://connect.mindcloud.co/v2/universal/apps/pachca/actions/get-token-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pachca `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachca/actions/get-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachca/actions/get-token-info/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "expires_in": 1,
      "id": 1,
      "last_used_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "revoked_at": "2026-05-07T12:00:00.000Z",
      "scopes": [
        "string"
      ],
      "token": "string",
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Token creation timestamp |
| `expires_in` | number | Seconds until expiration |
| `id` | number | Token ID |
| `last_used_at` | date | Last used timestamp |
| `name` | string | Token name |
| `revoked_at` | date | Token revocation timestamp |
| `scopes` | array<string> | Scopes granted to the token |
| `token` | string | Masked token value returned by Pachca |
| `user_id` | number | Pachca user ID associated with the token |

## Native endpoint

Through the native Pachca API, this operation is `GET /oauth/token/info` (base URL `https://api.pachca.com/api/shared/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-token-info.md) for the provider-specific parameters and requirements.

