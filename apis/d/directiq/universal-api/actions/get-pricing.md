# DirectIQ: Get pricing

Retrieves current pricing details from DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-pricing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "name": "Ava Chen",
      "subscriptionPlanPrices": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `name` | string |  |
| `subscriptionPlanPrices[]` | array<object> |  |
| `subscriptionPlanPrices[].numberOfContacts` | number |  |
| `subscriptionPlanPrices[].price` | number |  |
| `subscriptionPlanPrices[].priceAnnual` | number |  |
| `subscriptionPlanPrices[].priceAnnualTry` | number |  |
| `subscriptionPlanPrices[].priceTry` | number |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /core/pricing` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pricing.md) for the provider-specific parameters and requirements.

