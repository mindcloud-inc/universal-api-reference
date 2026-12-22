# Pinch Payments: List Payment Links for Payer

Retrieves payment links for a payer from Pinch Payments.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/list-payment-links-for-payer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinch Payments `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/list-payment-links-for-payer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payerId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/list-payment-links-for-payer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payerId": "string"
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
| `payerId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "id": "string"
        }
      ],
      "page": 1,
      "pageSize": 1,
      "totalItems": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].id` | string |  |
| `page` | number |  |
| `pageSize` | number |  |
| `totalItems` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Pinch Payments API, this operation is `GET /payment-links/payer/[:payerId]` (base URL `https://api.getpinch.com.au/live`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payment-links-for-payer.md) for the provider-specific parameters and requirements.

