# eBay: Create a Selling Policy

Retrieve a specific list of seller policies (i.e. fulfillment, payment & return policies)

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/create-seller-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/create-seller-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "policy": "string",
    "marketplaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/create-seller-policy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "policy": "string",
      "marketplaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | A seller-defined name for this return business policy. Names must be unique for policies assigned to the same marketplace. |
| `policy` | list<string> | yes | Specify which type of policies to create. Accepted values are: payment_policy, return_policy, fulfillment_policy, and custom_policy. |
| `marketplaceId` | string | yes | The eBay marketplace_id to retrieve the specified policies from. |
| `description` | string | no | A seller-defined description of the return business policy. This description is only for the seller's use, and is not exposed on any eBay pages. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryTypes": [
        {
          "name": "Ava Chen"
        }
      ],
      "description": "string",
      "internationalOverride": {
        "returnMethod": "string",
        "returnPeriod": {
          "unit": "string",
          "value": 1
        },
        "returnsAccepted": true,
        "returnShippingCostPayer": "string"
      },
      "marketplaceId": "string",
      "name": "Ava Chen",
      "refundMethod": "string",
      "returnMethod": "string",
      "returnPeriod": {
        "unit": "string",
        "value": 1
      },
      "returnPolicyId": "string",
      "returnsAccepted": true,
      "returnShippingCostPayer": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryTypes[].name` | string |  |
| `description` | string |  |
| `internationalOverride.returnMethod` | string |  |
| `internationalOverride.returnPeriod.unit` | string |  |
| `internationalOverride.returnPeriod.value` | number |  |
| `internationalOverride.returnsAccepted` | boolean |  |
| `internationalOverride.returnShippingCostPayer` | string |  |
| `marketplaceId` | string |  |
| `name` | string |  |
| `refundMethod` | string |  |
| `returnMethod` | string |  |
| `returnPeriod.unit` | string |  |
| `returnPeriod.value` | number |  |
| `returnPolicyId` | string |  |
| `returnsAccepted` | boolean |  |
| `returnShippingCostPayer` | string |  |

## Native endpoint

Through the native eBay API, this operation is `POST sell/account/v1/:policy` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-seller-policy.md) for the provider-specific parameters and requirements.

