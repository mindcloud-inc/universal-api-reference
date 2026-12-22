# Landrr: Verify API Key

Retrieves API key verification details from Landrr.

```
POST https://connect.mindcloud.co/v2/universal/apps/landrr/actions/verify-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landrr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landrr/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landrr/actions/verify-api-key/run', {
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
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Landrr account email. |
| `id` | string | Landrr user ID. |
| `name` | string | Landrr account name. |
| `status` | number | HTTP status returned by the auth check. |

## Native endpoint

Through the native Landrr API, this operation is `GET /api/auth` (base URL `https://api.landrrapp.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-api-key.md) for the provider-specific parameters and requirements.

