# Shopkit: Update Orders in Bulk

Updates existing orders in bulk in Shopkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-orders-in-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-orders-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-orders-in-bulk/run', {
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
      "code": 1,
      "id": 1,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `id` | number |  |
| `message` | string |  |

## Native endpoint

Through the native Shopkit API, this operation is `PUT /order/bulk` (base URL `https://api.shopk.it/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-orders-in-bulk.md) for the provider-specific parameters and requirements.

