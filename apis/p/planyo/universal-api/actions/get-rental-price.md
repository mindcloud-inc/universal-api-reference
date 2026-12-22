# Planyo: Get Rental Price

Retrieves a rental price from Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-rental-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-rental-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceId": 1,
    "startTime": "string",
    "endTime": "string",
    "quantity": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-rental-price/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceId": 1,
      "startTime": "string",
      "endTime": "string",
      "quantity": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceId` | number | yes |  |
| `startTime` | string | yes |  |
| `endTime` | string | yes |  |
| `quantity` | number | yes |  |
| `adminMode` | boolean | no |  |
| `shoppingCartPosition` | number | no |  |
| `shoppingCartResourceQuantity` | number | no |  |
| `shoppingCartResourceHours` | number | no |  |
| `shoppingCartTotalPrice` | number | no |  |
| `wantsShare` | string | no |  |
| `userId` | number | no |  |
| `userEmail` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "pricingLogAppliedRules": [
        {}
      ],
      "pricingLogProducts": [
        {}
      ],
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `pricingLogAppliedRules` | array<object> |  |
| `pricingLogProducts` | array<object> |  |
| `total` | string |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rental-price.md) for the provider-specific parameters and requirements.

