# Ticket Tailor: Get Discount

Retrieves a discount from Ticket Tailor.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-discount/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticket Tailor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-discount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "discountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-discount/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "discountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `discountId` | string | yes | Ticket Tailor discount ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookingFee": 1,
      "bookingFeePercent": 1,
      "code": "string",
      "expires": {
        "date": "string",
        "formatted": "string",
        "iso": "string",
        "time": "string",
        "timezone": "string",
        "unix": 1
      },
      "id": "string",
      "maxRedemptions": 1,
      "name": "Ava Chen",
      "object": "string",
      "price": 1,
      "pricePercent": 1,
      "products": [
        "string"
      ],
      "ticketTypes": [
        "string"
      ],
      "timesRedeemed": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookingFee` | number | Booking fee amount in cents. Could be null. |
| `bookingFeePercent` | number | Percent of the booking fee. Could be null. |
| `code` | string | Discount code |
| `expires` | object | Discount code's expiry date |
| `expires.date` | string | ISO-8601 date for the start of the event |
| `expires.formatted` | string | A formatted date string for the start of the event |
| `expires.iso` | string | ISO-8601 date and time for the start of the event |
| `expires.time` | string | Time for the start of the event |
| `expires.timezone` | string | Timezone offset for the start of the event |
| `expires.unix` | number | Unix timestamp for the start of the event |
| `id` | string | A unique identifier for the discount |
| `maxRedemptions` | number | The maximum number of times this discount can be used. |
| `name` | string | A descriptive name given to the discount |
| `object` | string |  |
| `price` | number | Price in cents. Could be null. |
| `pricePercent` | number | Percent of the price. Could be null. |
| `products` | array<string> | An array of associated products. |
| `ticketTypes` | array<string> | An array of associated ticket types. |
| `timesRedeemed` | number | The number of times that the discount was used |
| `type` | string | Type of discount. Either a fixed amount or a percentage |

## Native endpoint

Through the native Ticket Tailor API, this operation is `GET /v1/discounts/:discount_id` (base URL `https://api.tickettailor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-discount.md) for the provider-specific parameters and requirements.

