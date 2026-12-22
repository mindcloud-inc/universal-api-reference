# RO App: Update Estimate Item



```
POST https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/update-estimate-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RO App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/update-estimate-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "estimateId": "string",
    "itemId": "string",
    "discount.type": "string",
    "discount.percentage": 1,
    "discount.amount": 1,
    "discount.sponsor": "string",
    "warranty.period": "string",
    "warranty.periodUnits": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/update-estimate-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "estimateId": "string",
      "itemId": "string",
      "discount.type": "string",
      "discount.percentage": 1,
      "discount.amount": 1,
      "discount.sponsor": "string",
      "warranty.period": "string",
      "warranty.periodUnits": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `estimateId` | string | yes | Estimate ID |
| `itemId` | string | yes | Estimate Item ID |
| `assigneeId` | number | no | Assigned Employee ID |
| `quantity` | number | no | Quantity |
| `price` | number | no | Price per unit |
| `cost` | number | no | Unit cost |
| `discount` | object | no |  |
| `discount.type` | string | yes | Discount type. "percentage" — percent, "value" — absolute value. |
| `discount.percentage` | number | yes | Percentage value |
| `discount.amount` | number | yes |  |
| `discount.sponsor` | string | yes | "staff" — Employee wages calculation is based on the amount after discount. This way the company discount decreases the piecework employee wages. "company" — Employee commissions will be calculated from amount before discount. This way the company discount won't affect the employee commissions. |
| `warranty` | object | no |  |
| `warranty.period` | string | yes | Warranty period |
| `warranty.periodUnits` | string | yes | Warranty unit of measure |
| `taxIds[]` | array<number> | no | Array of Tax ID |
| `comment` | string | no | Comment text |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignee_id": 1,
      "comment": "string",
      "cost": 1,
      "discount": {
        "amount": 1,
        "percentage": 1,
        "sponsor": "string",
        "type": "string"
      },
      "entity_id": 1,
      "price": 1,
      "quantity": 1,
      "tax_ids": [
        1
      ],
      "warranty": {
        "period": "string",
        "periodUnits": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignee_id` | number |  |
| `comment` | string |  |
| `cost` | number |  |
| `discount` | object |  |
| `discount.amount` | number |  |
| `discount.percentage` | number |  |
| `discount.sponsor` | string |  |
| `discount.type` | string |  |
| `entity_id` | number |  |
| `price` | number |  |
| `quantity` | number |  |
| `tax_ids` | array<number> |  |
| `warranty` | object |  |
| `warranty.period` | string |  |
| `warranty.periodUnits` | string |  |

## Native endpoint

Through the native RO App API, this operation is `PATCH /estimates/:estimate_id/items/:item_id` (base URL `https://api.roapp.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-estimate-item.md) for the provider-specific parameters and requirements.

