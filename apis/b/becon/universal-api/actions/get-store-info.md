# Becon: Get Store Info

Retrieves a specific store record from Becon.

```
POST https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-store-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Becon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-store-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-store-info/run', {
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
      "binance_address": "string",
      "created_at": "string",
      "id": 1,
      "name": "Ava Chen",
      "tag": "string",
      "xpub": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `binance_address` | string | Binance chain address when available. |
| `created_at` | string | Store creation timestamp. |
| `id` | number | Store identifier. |
| `name` | string | Store name. |
| `tag` | string | Store tag. |
| `xpub` | string | Extended public key for Bitcoin stores when available. |

## Native endpoint

Through the native Becon API, this operation is `GET /v1/stores/get_store` (base URL `https://external-api.bcon.global/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-store-info.md) for the provider-specific parameters and requirements.

