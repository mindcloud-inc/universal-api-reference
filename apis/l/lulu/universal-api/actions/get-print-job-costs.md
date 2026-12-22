# Lulu: Get Print Job Costs

Retrieves costs for a print job from Lulu.

```
POST https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-print-job-costs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lulu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-print-job-costs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "job_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-print-job-costs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "job_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Lulu print job ID. Default: `job_123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "fulfillmentCost": {},
      "lineItemCosts": [
        [
          {}
        ]
      ],
      "shippingCost": {},
      "totalCostExclTax": "string",
      "totalCostInclTax": "string",
      "totalDiscountAmount": "string",
      "totalTax": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `fulfillmentCost` | object |  |
| `lineItemCosts[]` | array<object> |  |
| `lineItemCosts[].lineItemExternalId` | string |  |
| `lineItemCosts[].lineItemId` | number |  |
| `shippingCost` | object |  |
| `totalCostExclTax` | string |  |
| `totalCostInclTax` | string |  |
| `totalDiscountAmount` | string |  |
| `totalTax` | string |  |

## Native endpoint

Through the native Lulu API, this operation is `GET /print-jobs/{id}/costs/` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-print-job-costs.md) for the provider-specific parameters and requirements.

