# RO App: Get Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RO App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | number | yes | Invoice ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "client": {
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen"
      },
      "createdAt": 1,
      "dueDate": 1,
      "id": 1,
      "idLabel": "string",
      "issueDate": 1,
      "managerId": 1,
      "payer": {
        "id": 1,
        "name": "Ava Chen"
      },
      "paymentType": 1,
      "products": [
        {
          "amount": 1,
          "id": 1,
          "price": 1,
          "title": "string"
        }
      ],
      "status": 1,
      "statusFull": {
        "color": "string",
        "id": 1,
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client` | object |  |
| `client.email` | string |  |
| `client.id` | number |  |
| `client.name` | string |  |
| `createdAt` | number |  |
| `dueDate` | number |  |
| `id` | number |  |
| `idLabel` | string |  |
| `issueDate` | number |  |
| `managerId` | number |  |
| `payer` | object |  |
| `payer.id` | number |  |
| `payer.name` | string |  |
| `paymentType` | number |  |
| `products` | array<object> |  |
| `products[].amount` | number |  |
| `products[].id` | number |  |
| `products[].price` | number |  |
| `products[].title` | string |  |
| `status` | number |  |
| `statusFull` | object |  |
| `statusFull.color` | string |  |
| `statusFull.id` | number |  |
| `statusFull.name` | string |  |

## Native endpoint

Through the native RO App API, this operation is `GET /invoices/:invoice_id` (base URL `https://api.roapp.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

