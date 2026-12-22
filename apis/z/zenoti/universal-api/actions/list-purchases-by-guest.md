# Zenoti: List Purchases By Guest



```
POST https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-purchases-by-guest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenoti `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-purchases-by-guest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guestId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-purchases-by-guest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guestId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guestId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balanceQuantity": 1,
      "center": {
        "id": "string",
        "name": "Ava Chen"
      },
      "discount": 1,
      "id": "string",
      "invoice": {
        "id": "string",
        "invoiceItemId": "string",
        "invoiceNumber": "string",
        "receiptNumber": "string",
        "source": 1,
        "status": "string"
      },
      "name": "Ava Chen",
      "paymentType": "string",
      "price": 1,
      "pricePaid": 1,
      "promotion": "string",
      "quantity": 1,
      "saleBy": "Ava Chen",
      "saleDate": "2026-05-07T12:00:00.000Z",
      "taxes": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balanceQuantity` | number |  |
| `center.id` | string |  |
| `center.name` | string |  |
| `discount` | number |  |
| `id` | string |  |
| `invoice.id` | string |  |
| `invoice.invoiceItemId` | string |  |
| `invoice.invoiceNumber` | string |  |
| `invoice.receiptNumber` | string |  |
| `invoice.source` | number |  |
| `invoice.status` | string |  |
| `name` | string |  |
| `paymentType` | string |  |
| `price` | number |  |
| `pricePaid` | number |  |
| `promotion` | string |  |
| `quantity` | number |  |
| `saleBy` | string |  |
| `saleDate` | date |  |
| `taxes` | number |  |

## Native endpoint

Through the native Zenoti API, this operation is `GET guests/:guestId/products` (base URL `https://api.zenoti.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-purchases-by-guest.md) for the provider-specific parameters and requirements.

