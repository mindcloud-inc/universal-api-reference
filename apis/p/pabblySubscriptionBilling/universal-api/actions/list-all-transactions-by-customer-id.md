# Pabbly Subscription Billing: List All Transactions By Customer Id



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-transactions-by-customer-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-transactions-by-customer-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-transactions-by-customer-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `customerId` | string | no |  |
| `invoiceId` | string | no |  |
| `planId` | string | no |  |
| `productId` | string | no |  |
| `status` | string | no |  |
| `subscriptionId` | string | no |  |
| `type` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customerId": "string",
      "description": "string",
      "gatewayType": "string",
      "id": "string",
      "invoiceId": "string",
      "planId": "string",
      "productId": "string",
      "referenceId": "string",
      "referenceNumber": "string",
      "status": "string",
      "statusFormatted": "string",
      "subscriptionId": "string",
      "type": "string",
      "typeFormated": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `createdAt` | date |  |
| `customerId` | string |  |
| `description` | string |  |
| `gatewayType` | string |  |
| `id` | string |  |
| `invoiceId` | string |  |
| `planId` | string |  |
| `productId` | string |  |
| `referenceId` | string |  |
| `referenceNumber` | string |  |
| `status` | string |  |
| `statusFormatted` | string |  |
| `subscriptionId` | string |  |
| `type` | string |  |
| `typeFormated` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/transactions/:customerId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-transactions-by-customer-id.md) for the provider-specific parameters and requirements.

