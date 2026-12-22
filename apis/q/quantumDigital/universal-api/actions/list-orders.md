# Quantum Digital: List Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantum Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-orders/run', {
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
      "orders": [
        {}
      ],
      "paging": {},
      "rowEnd": 1,
      "rowStart": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orders` | array<object> | Order records returned by Quantum Digital. |
| `paging` | object | Paging metadata returned by the provider. |
| `rowEnd` | number | Zero-based row index where the page ends. |
| `rowStart` | number | Zero-based row index where the page starts. |
| `totalCount` | number | Total number of orders across the result set. |

## Native endpoint

Through the native Quantum Digital API, this operation is `GET /v1/orders` (base URL `https://api.quantumdigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

