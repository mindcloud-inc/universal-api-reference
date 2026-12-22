# Cryptolens: Get Resellers

Retrieves resellers from Cryptolens.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-resellers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptolens `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-resellers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-resellers/run', {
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
      "created": "string",
      "description": "string",
      "email": "ava@example.com",
      "id": 1,
      "inviteId": 1,
      "metadata": {},
      "name": "Ava Chen",
      "phone": "string",
      "resellerUserId": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string | Get Resellers response field `created` from Cryptolens docs example. |
| `description` | string | Get Resellers response field `description` from Cryptolens docs example. |
| `email` | string | Get Resellers response field `email` from Cryptolens docs example. |
| `id` | number | Get Resellers response field `id` from Cryptolens docs example. |
| `inviteId` | number | Get Resellers response field `inviteId` from Cryptolens docs example. |
| `metadata` | object | Get Resellers response field `metadata` from Cryptolens docs example. |
| `name` | string | Get Resellers response field `name` from Cryptolens docs example. |
| `phone` | string | Get Resellers response field `phone` from Cryptolens docs example. |
| `resellerUserId` | number | Get Resellers response field `resellerUserId` from Cryptolens docs example. |
| `url` | string | Get Resellers response field `url` from Cryptolens docs example. |

## Native endpoint

Through the native Cryptolens API, this operation is `GET /api/reseller/GetResellers` (base URL `https://api.cryptolens.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-resellers.md) for the provider-specific parameters and requirements.

