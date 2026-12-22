# Easyship: Get Shipping Rule

Retrieves a shipping rule from Easyship.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyship/actions/get-shipping-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easyship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyship/actions/get-shipping-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shippingRuleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyship/actions/get-shipping-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shippingRuleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shippingRuleId` | string | yes | The Easyship shipping rule ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessible": true,
      "actions": [
        [
          {}
        ]
      ],
      "active": true,
      "checkoutRestrictive": true,
      "conditions": [
        [
          {}
        ]
      ],
      "createdAt": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "priority": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessible` | boolean |  |
| `actions[]` | array<object> |  |
| `actions[].id` | string |  |
| `actions[].type` | string |  |
| `active` | boolean |  |
| `checkoutRestrictive` | boolean |  |
| `conditions[]` | array<object> |  |
| `conditions[].id` | string |  |
| `conditions[].type` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `priority` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Easyship API, this operation is `GET /shipping_rules/:shipping_rule_id` (base URL `https://public-api.easyship.com/2024-09`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipping-rule.md) for the provider-specific parameters and requirements.

