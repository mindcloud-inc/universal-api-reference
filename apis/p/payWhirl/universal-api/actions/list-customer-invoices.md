# PayWhirl: List Customer Invoices

Retrieves a customer's invoices from PayWhirl.

```
POST https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/list-customer-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PayWhirl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/list-customer-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/list-customer-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `all` | number | no | Set to 1 to return all invoices instead of only upcoming invoices. |
| `customerId` | number | yes | The PayWhirl customer ID. |
| `subscriptionId` | number | no | Filter invoices by subscription ID. |
| `trackingNumber` | string | no | Filter invoices by tracking number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountDue": 1,
      "cardId": 1,
      "chargeId": 1,
      "createdAt": "string",
      "currency": "string",
      "customerId": 1,
      "deletedAt": "string",
      "id": 1,
      "items": [
        {
          "amount": 1,
          "description": "string",
          "id": 1,
          "quantity": 1
        }
      ],
      "nextPaymentAttempt": 1,
      "paid": 1,
      "periodEnd": 1,
      "periodStart": 1,
      "promoCode": "string",
      "status": "string",
      "subscriptionId": 1,
      "subtotal": 1,
      "trackingNumber": "string",
      "updatedAt": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountDue` | number |  |
| `cardId` | number |  |
| `chargeId` | number |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `customerId` | number |  |
| `deletedAt` | string |  |
| `id` | number |  |
| `items[].amount` | number |  |
| `items[].description` | string |  |
| `items[].id` | number |  |
| `items[].quantity` | number |  |
| `nextPaymentAttempt` | number |  |
| `paid` | number |  |
| `periodEnd` | number |  |
| `periodStart` | number |  |
| `promoCode` | string |  |
| `status` | string |  |
| `subscriptionId` | number |  |
| `subtotal` | number |  |
| `trackingNumber` | string |  |
| `updatedAt` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native PayWhirl API, this operation is `GET /invoices/{customer_id}` (base URL `https://api.paywhirl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-invoices.md) for the provider-specific parameters and requirements.

