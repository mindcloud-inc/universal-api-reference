# Whop: List Payments

Retrieves payments from Whop for a company.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-payments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-payments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | The unique identifier of the company to list payments for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cardBrand": "string",
      "cardLast4": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "id": "string",
      "paidAt": "2026-05-07T12:00:00.000Z",
      "paymentMethodType": "string",
      "product": {
        "id": "string",
        "title": "string"
      },
      "refundable": true,
      "retryable": true,
      "status": "string",
      "substatus": "string",
      "total": 1,
      "user": {
        "id": "string",
        "name": "Ava Chen",
        "username": "Ava Chen"
      },
      "voidable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cardBrand` | string |  |
| `cardLast4` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `id` | string |  |
| `paidAt` | date |  |
| `paymentMethodType` | string |  |
| `product` | object |  |
| `product.id` | string |  |
| `product.title` | string |  |
| `refundable` | boolean |  |
| `retryable` | boolean |  |
| `status` | string |  |
| `substatus` | string |  |
| `total` | number |  |
| `user` | object |  |
| `user.id` | string |  |
| `user.name` | string |  |
| `user.username` | string |  |
| `voidable` | boolean |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/payments` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payments.md) for the provider-specific parameters and requirements.

