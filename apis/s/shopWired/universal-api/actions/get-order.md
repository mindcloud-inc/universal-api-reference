# ShopWired: Get an order by ID

Retrieves an order from ShopWired by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShopWired `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/get-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/get-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The unique identifier of the order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "billingAddress": {
        "emailAddress": "ava@example.com"
      },
      "created": "string",
      "id": 1,
      "reference": 1,
      "status": {
        "id": 1,
        "name": "Ava Chen"
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `billingAddress.emailAddress` | string |  |
| `created` | string |  |
| `id` | number |  |
| `reference` | number |  |
| `status.id` | number |  |
| `status.name` | string |  |
| `total` | number |  |

## Native endpoint

Through the native ShopWired API, this operation is `GET /orders/{id}` (base URL `https://api.ecommerceapi.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

