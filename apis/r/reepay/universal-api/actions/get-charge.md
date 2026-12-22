# Reepay: Get Charge

Retrieves a charge from Reepay.

```
POST https://connect.mindcloud.co/v2/universal/apps/reepay/actions/get-charge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reepay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/get-charge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reepay/actions/get-charge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | Charge handle from Reepay. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customer": "string",
      "handle": "string",
      "order_lines": [
        {
          "amount": 1,
          "ordertext": "string",
          "quantity": 1,
          "vat": 1
        }
      ],
      "refunded_amount": 1,
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `created` | date |  |
| `currency` | string |  |
| `customer` | string |  |
| `handle` | string |  |
| `order_lines[].amount` | number |  |
| `order_lines[].ordertext` | string |  |
| `order_lines[].quantity` | number |  |
| `order_lines[].vat` | number |  |
| `refunded_amount` | number |  |
| `state` | string |  |

## Native endpoint

Through the native Reepay API, this operation is `GET /v1/charge/:handle` (base URL `https://api.frisbii.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-charge.md) for the provider-specific parameters and requirements.

