# GoAffPro: List Orders

Retrieves a list of affiliate orders from GoAffPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoAffPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `affiliateId` | string | no | Only return orders for this affiliate ID. |
| `customerEmail` | string | no | Only return orders for this customer email address. |
| `fields[]` | array<string> | yes | Fields to include in returned orders. |
| `status` | string | no | Only return orders with this status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliateId": 1,
      "commission": 1,
      "created": "string",
      "id": 1,
      "status": "string",
      "subtotal": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateId` | number |  |
| `commission` | number |  |
| `created` | string |  |
| `id` | number | Order ID |
| `status` | string |  |
| `subtotal` | number |  |
| `total` | number |  |

## Native endpoint

Through the native GoAffPro API, this operation is `GET /admin/orders` (base URL `https://api.goaffpro.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

