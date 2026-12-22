# Zydon: Get Warehouse

Retrieves warehouse details from Zydon.

```
POST https://connect.mindcloud.co/v2/universal/apps/zydon/actions/get-warehouse/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zydon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zydon/actions/get-warehouse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zydon/actions/get-warehouse/run', {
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
      "active": true,
      "city": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the warehouse is active. |
| `city` | string | Warehouse city. |
| `id` | string | Warehouse identifier. |
| `name` | string | Warehouse name. |

## Native endpoint

Through the native Zydon API, this operation is `GET /warehouses/{id}` (base URL `https://api.zydon.com.br/api/sales`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-warehouse.md) for the provider-specific parameters and requirements.

